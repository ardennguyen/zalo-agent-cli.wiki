# Database (`db`)

Each account's message cache, `~/.zalo-agent-cli/accounts/<ownId>/zalo.db`, is **encrypted at rest** since engine 3.0.0 (SQLCipher v4, keyed from the account's keyring; see [Security](Security)). `sqlite3`, `better-sqlite3`, DB Browser for SQLite and any bot that opened the file directly now get `file is not a database`, and `sqlite3 .backup` no longer makes a usable backup. The `db` commands read it for you.

- **Local only:** no login and no socket (unless the dkey layer needs a login to open the key, or `--include-hidden` checks the PIN).
- **Safe beside a running daemon:** each command reads a consistent snapshot through the database's write-ahead log; only `purge` goes through the daemon that holds the account.
- **CLI-only:** raw SQL and a decrypted copy are an operator's tools, not an agent's. MCP agents read through `zalo_get_history` / `zalo_search_messages`; `zalo_profile` `usage` returns what `db usage` prints.

> **Asks first (engine 3.0.0):** `db export --plaintext` and `db purge` act only with `-y, --yes`; `--dry-run` previews, and with neither nothing is written and the command exits 2. See [Confirmation before destructive actions](Home#confirmation-before-destructive-actions).

| Command | Description |
|---------|-------------|
| `db query <sql> [-n, --limit <n>] [--include-hidden] [--pin-stdin]` | Run **one** read-only statement and print its rows (tab-separated; `--json`: `{columns, rows, rowCount, truncated, ms}`) |
| `db backup -o, --out <file>` | Write an **encrypted**, verified copy (opens only with this account's keyring and key provider) |
| `db export -o, --out <file> [--plaintext \| --password \| --password-stdin] [--include-hidden] [--pin-stdin] [-y, --yes] [--dry-run]` | Copy the database without the hidden chats: encrypted like `backup`, under a password you choose, or decrypted with `--plaintext` (guarded) |
| `db verify [-T, --thread <threadId>] [--since <date> \| --last <period>]` | Check every cached message against its row MAC (tamper evidence); exit 1 on any finding |
| `db usage` | The account's storage (database, media, outbox), its quota and retention rules, and its state |
| `db purge [--dry-run] [-y, --yes]` | Run the quota/retention purge now (oldest media, then oldest messages). Delete-only, no undo |

## What is in `zalo.db`

Tables include `messages`, `threads`, `contacts`, `reactions`, `conv_state`, `board_items`, `reminders`, `cloud_items`, `sync_state`, `message_macs` and `user_aliases` (`PRAGMA table_list` lists them all). The listener, `sync`, `msg history`'s fetch and the cloud walk write it; see [Local Cache & Sync](Local-Cache-&-Sync) for how it fills. Downloaded media lives beside it, sealed file by file (read it with `msg media`, see [Messages](Messages)).

## `db query`

```bash
zalo-agent db query "SELECT threadId, COUNT(*) AS n FROM messages GROUP BY threadId ORDER BY n DESC" -n 20
zalo-agent db query "PRAGMA table_info(messages)" --json
```

- Opens the database **read-only** (`query_only`). Refused before anything is prepared: a statement that does not start with `SELECT`, `WITH`, `VALUES` or `EXPLAIN`; `INSERT` / `UPDATE` / `DELETE` / `CREATE` / `DROP` / `ALTER` / `VACUUM` / `ATTACH` and the like anywhere outside a string; more than one statement; any `PRAGMA` but a few schema reads (`table_info`, `table_list`, `index_list`, `user_version`, `page_count`, …), so `PRAGMA key` / `rekey` never reach the cipher; and the functions that reach outside the database (`load_extension`, `readfile`, `writefile`, the cipher's own functions, the row-MAC function).
- Every row the statement yields unless `--limit` caps it (engine 3.0.0; it was 1000 rows by default); `truncated: true` says there were more. A blob prints as `{"$blob": "<base64>"}` under `--json`. Exit 1 on a refusal or an SQL error.

## `db backup`

```bash
zalo-agent db backup --out /var/backups/zalo/<ownId>-$(date +%F).db
```

A consistent snapshot (`VACUUM INTO`) under the same key, opened and checked (`quick_check`, the message count) before it is renamed into place at mode 0600. It never overwrites a file, and a failed copy leaves nothing behind. **It opens only with this account's `keyring.json` and key provider: back those up with it.** It keeps the hidden chats (it is the restore image; `query` and `export` leave them out of it again). The fleet's nightly `zalo-backup.timer` runs it per account (see [VPS Setup](VPS-Setup)).

## `db export`

```bash
zalo-agent db export --out mine.zaexport --password        # asked twice at a hidden prompt
printf '%s\n' "$EXPORT_PASSWORD" | zalo-agent db export --out mine.zaexport --password-stdin
zalo-agent db export --out mine.db --plaintext --yes       # decrypted: anyone who reads the file reads every message
zalo-agent db export --out mine.db                         # encrypted like backup, without the hidden chats
```

- **Hidden chats are left out** unless `--include-hidden` and the hidden-chat PIN (a prompt that does not echo, or `--pin-stdin`; never an argument). Their rows are removed from the copy, which is then rebuilt, so no freed page keeps them. `--json` says `hiddenChats: "excluded"` or `"included"`.
- Every export carries two more tables: `export_info` (format, version, time, `hiddenChats`) and `export_hidden_threads` (the hidden chats the file holds, so an import can hide them again; never the PIN or its hash).
- **`--password` / `--password-stdin`**: a decrypted copy **encrypted under a password you choose** (at least 8 characters; scrypt, then AES-256-GCM in 1 MiB chunks). It opens anywhere with that password and needs no keyring. The file format is in the engine's [docs/security.md §7](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/security.md); an import command is a follow-up. `--password-stdin` and `--pin-stdin` cannot both be given (one standard input). Not combined with `--plaintext`.
- **`--plaintext`**: decrypted, so any SQLite tool opens it. Guarded like `account export`: without `--yes` nothing is written and it exits 2; `--dry-run` says what it would write. The account's own database stays encrypted.
- The same export is offered to a CRM as an expiring download link by the admin API (`POST /zalo/admin/export/<ownId>`; see [Fleet & CRM](Fleet-&-CRM)).

## `db verify`

```bash
zalo-agent db verify                    # every cached message
zalo-agent db verify -T <threadId> --last 7d
```

Checks each message row against its **row MAC** (an HMAC under the account's `row-mac` key, kept by triggers for every writer). Prints `ok`, `changed` and `without a MAC` counts and the first 50 failing `msgId`s; `--json`: `{checked, ok, bad, missing, oldKey, orphanMacs, seal, failures, ms, clean}`. **Exit 1 when any row fails.** About 7 s for 400,000 messages. `oldKey` counts rows still under a retired key (an unfinished `account security rekey`: run it again). Rows removed by a purge take their MACs with them.

## `db usage` and `db purge`

```bash
zalo-agent db usage
zalo-agent db purge --dry-run   # what is due
zalo-agent db purge --yes       # do it now
```

- `db usage`: the database (pages in use, which a purge lowers at once; the file keeps its size), media and outbox sizes, the quota and retention rules in effect, the quota state (`ok` / `warn` / `over`, `overSince`, `purgeAt`) and the last purge. A running `listen` / `mcp start` daemon re-measures the folders on its own once its figure is older than 10 minutes (engine 3.17.0), so files written beside it (a command-line `sync-media`) are counted without the usage being opened. `account status` shows the same storage line, and MCP `zalo_profile` `usage` returns the same object.
- `db purge`: deletes what the [quota and retention rules](Policy-&-Quotas) make due, now instead of at the daemon's next check (`retention.purgeEvery`, 6h): media past `retention.media`, messages past `retention.messages`, dead webhook deliveries past `retention.outboxDead`, and, once a quota's grace period (45 days) has ended, the oldest media and then the oldest messages until usage is at or under the limit. Over a limit within the grace period nothing is purged. A purge raises the retention floor, so no later `sync` or `msg history` fetch restores what it removed. It runs in the daemon holding the account when one runs, else here under `daemon.lock`. For stopped accounts on a fleet host, `fleet purge` does the same from a timer ([Fleet & CRM](Fleet-&-CRM)).

## Hidden chats and the PIN

When the account has hidden conversations, `query` and `export` work on a snapshot with every row of those conversations removed (messages, search entries, reactions, row MACs, conversation state, boards, reminders, cloud items), so no SQL reaches them. The list of hidden chats comes from what the listener and the hidden-chat commands keep on this machine; when none is known yet, one login reads it, and when that fails the command reads nothing (exit 1). `--include-hidden` checks the PIN as `conv hidden` does (a login, Zalo's PIN hash, the same lockout: after 6 wrong PINs each try waits a growing back-off); a wrong PIN reads or writes nothing (exit 1), and with no terminal and no `--pin-stdin` it exits 2. See [Conversations](Conversations) and [Security](Security#hidden-chats-and-the-pin-engine-300).
