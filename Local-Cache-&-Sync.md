# Local Cache & Sync

Since v2.0, `zalo-agent` keeps a per-account SQLite cache of your messages. It's what lets `msg history` return more than the ~20 recent messages the Zalo API hands back, and what `zalo-agent sync` fills with the history your phone holds.

## Where it lives

```
~/.zalo-agent-cli/accounts/<ownId>/
├── zalo.db        # SQLite (WAL mode) — messages, threads, contacts, sync bookkeeping
├── media/<threadId>/  # All downloaded media, named <YYYY-MM-DD-HH-MM>_<msgId tail>_<name>.<ext>
├── sync/          # WASM assets cache (zproto-cache/)
└── daemon.lock    # Held while a `listen` or `mcp start` daemon is running
```

> [!NOTE]
> **One media directory, shared by every downloader.** `listen`, `msg`, `sync-media` and the [MCP server](MCP-Server)'s `zalo_view_media` all go through the same code path and land in the per-account tree above, bucketed by `threadId`. `mcp-config.json`'s `media.downloadDir` overrides it — and anything you point it at outside the account directory is **not** removed by `logout --purge` or `account remove`.

`zalo.db` tables:

| Table | Contents |
|-------|----------|
| `messages` | `msgId`, `threadId`, `senderId`, `senderName`, `text`, `timestamp`, `type`, `raw_data`, `localPath`, `has_attachment` |
| `threads` | `threadId`, `type`, `name`, `lastUpdate`, `sync_timestamp` |
| `contacts` | `userId`, `name`, `phone` |
| `conv_state` | Per conversation: pinned and unread marks, and how far the account itself has read it on Zalo (`lastReadMsgId`, `lastReadTs`) |
| `sync_state` | Key/value bookkeeping: `lastConnectedAt`, `lastDisconnectedAt`, `lastFullSyncAt`, … |
| `sync_gaps` | Time windows where messages may have been missed (`fromTs`, `toTs`, `reason`, `status`) — mirrors Zalo Web's own "MissingMessageRange" concept |

`reactions`, `board_items`, `reminders` and `cloud_items` hold reactions, notes/pinned messages/polls, reminders and the zCloud index, filled by the listener and the other `sync` stages.

## What fills the cache

**`zalo-agent listen` and `zalo-agent mcp start`** — every message either daemon receives is written to `zalo.db`, and any image/audio/video attachment is downloaded into `media/`. After a dropped connection they catch up on their own from Zalo's offline queue (see [Automatic gap repair](#automatic-gap-repair)). This is the main way the cache grows. See [Listener](Listener).

**`zalo-agent sync`** — the restore. It pulls your history off your **phone** and writes it into `zalo.db`, together with the rest of the message state.

**`msg history`** — when the cache holds fewer messages than you asked for, or with `--no-cache`, its live fetch adds what it got and the cache lacked. It never changes a row already cached.

Nothing else writes messages. `msg send` stores nothing, so a message you just sent reaches the cache only when a running daemon sees its echo.

### `zalo-agent sync` — one run for everything

```bash
zalo-agent sync                      # Messages from the phone (one confirm), reactions, pins, boards, media
zalo-agent sync --from 2026-09-01    # ...restoring messages only from that date on
zalo-agent sync --no-messages        # Everything except the message restore — no phone prompt
zalo-agent sync --plan               # Print which stages would run, in what order and why; sends nothing
```

`sync` pulls every kind of message state in stages of one process: the message restore from your phone (the **only** phone prompt, at most once per run), the reaction backlog, pinned and unread conversations, notes/pinned messages/polls/reminders, the zCloud index, and last the attachments. Each stage can be skipped (`--no-messages`, `--no-reactions`, `--no-conv-state`, `--no-boards`, `--no-cloud`, `--no-media`). The run ends with one line per stage — `ok`, `partial`, `skipped`, `unavailable`, `unconfirmed` or `failed` — and exits 1 only if a stage failed. The single-stage commands remain for re-running one part: `sync-mobile` (messages), `sync-reactions`, `sync-boards`, `sync-cloud` and `sync-media`.

### `zalo-agent sync-mobile` — the message restore on its own

```bash
zalo-agent sync-mobile                     # Restore full history from the phone (one confirm)
zalo-agent sync-mobile --days 30           # ...only the last 30 days — far fewer conversations, much faster
zalo-agent sync-mobile --force             # ...ignoring the "already synced recently" debounce
zalo-agent sync-mobile --messages-only     # ...without downloading the attachments afterwards
zalo-agent sync-mobile --socket            # Best-effort server probe — usually empty, no phone contact
```

The phone-backed restore is the default. `-t/--transfer`, which earlier builds needed to select it, is still accepted and ignored, so scripts that pass it keep working.

| Flag | Default | What it does |
|------|---------|--------------|
| `-t, --transfer` | — | Accepted and ignored — the restore is already the default |
| `--socket` | off | Ask Zalo's servers instead of your phone (see below) |
| `-F, --force` | off | Skip the "already synced within the last hour" debounce |
| `-d, --days <n>` | full history | Restore only the last *n* days |
| `--from <YYYY-MM-DD>` | full history | Restore from this date on; overrides `--days` |
| `-M, --messages-only` | off | Do not download the restored messages' attachments |
| `-w, --wait <s>` | `30` | Bound each phase (the restore floors this at 180s for the phone confirmation) |
| `--shard-size <n>` | `30` | Conversations per message batch (1–30). Smaller batches come back sooner and lose less if the connection drops |

### Choosing a window with `--days` or `--from`

By default the restore asks your phone for **everything it still holds** — there is no lower bound. On a busy account that is a lot of conversations, and it takes a while.

`--days <n>` bounds the request instead, and `--from <YYYY-MM-DD>` sets an explicit start date (overriding `--days`). Both work on `sync` too:

```bash
zalo-agent sync-mobile --days 7            # last week
zalo-agent sync-mobile --from 2026-01-01   # everything since New Year
```

- The window applies to the **conversation round as well as the message rounds**, so a short window returns fewer conversations, sends fewer shards and finishes much sooner — it is not just a per-conversation cut.
- `n` must be a whole number ≥ 1. A `--from` date in the future, before Zalo existed, or unparseable falls back to full history rather than to a silently narrow window.
- Both shape the phone-backed restore, so passing either with `--socket` is refused rather than ignored. The same goes for `--messages-only` and `--shard-size`.
- The "already synced recently" debounce knows how far back the last run reached. `--days 7` followed by a full restore ten minutes later still runs — you are asking for data you do not have. The reverse (a full restore, then `--days 7`) is still skipped as redundant.
- If nothing happened inside the window, the run says so plainly instead of blaming the phone prompt.

### How the restore works

**Your phone is the data source**, which is why it must show a prompt — a run that leaves the phone silent has not synced anything. The flow, all over the one Zalo WebSocket:

1. A **conversation round** (socket cmd 590) wakes your phone. It shows a sync request — tap **"ĐỒNG BỘ NGAY"**. That one tap covers the whole run.
2. **Message rounds** follow, sharded into batches of ≤30 conversations (the server's cap). They inherit the confirmation, so you are not asked again.
3. Each batch is fetched, decrypted with Zalo's `libzproto` WASM (downloaded and cached from Zalo's CDN on first run), Zstd-decompressed and protobuf-decoded.
4. Each opaque conversation id is mapped to its real numeric `threadId` and name via your friend and group lists, then written through the same code path `listen` uses.
5. Sessions are disposed (cmd 591), clearing the sync banner on the phone.

The stream carries media **links**, not files, so once the messages are stored the run downloads their attachments too. Interrupting that is safe — `sync-media` resumes from whatever is still missing — and `--messages-only` skips it.

Expect output like:

```
Restored 8214 message(s) from 143 conversation(s) into the local cache.
Threads resolved to real ids/names: 139; unresolved (non-friend or OA): 4.
```

Conversations with people who aren't your friends, and Official Accounts, may stay keyed by their opaque id — there's no local name to map them to.

### With `--socket`

`--socket` opens the WebSocket and asks Zalo's **servers** for old messages (cmd 510/511) instead of your phone. **Measured 2026-09-20: Zalo answers with an empty set**, so it normally recovers nothing. It is kept as a cheap probe, not a restore, and your phone is never contacted. It refuses to run while a `listen`/`mcp` daemon is up — use `zalo-agent sync` then.

### Rules that apply to every run

- The restore needs a socket and writes to `zalo.db`. If a `listen`/`mcp` daemon is running, **you do not need to stop it** — the restore runs on that daemon's socket and it keeps capturing messages the whole time. With no daemon running it takes `daemon.lock` itself. Either way your phone still shows the confirmation prompt.
- Zalo allows one web session per account, so running this signs a browser Zalo Web session out.
- Without `--force`, a local debounce short-circuits to "already synced N ago" when a successful sync completed within the last hour and no gap is pending — deliberately, so the restore doesn't re-ping your phone. The same behavior as clicking Sync twice in Zalo Web.

## Automatic gap repair

`listen` and `mcp start` record connect and disconnect timestamps in `sync_state`. On startup, and after every reconnect, if the last known-connected time is more than ~30 seconds old, the missed window is filed in `sync_gaps` — and then **healed on the spot**, the way Zalo Web does on every connect: the daemon asks Zalo's offline message queues on its own socket for everything after the newest message it stored, and writes what comes back insert-if-absent. No phone tap is involved, and live capture continues throughout.

A gap is resolved only for the window that catch-up actually covered. Whatever it cannot reach stays pending and is printed with the one run that restores it from the phone — `zalo-agent sync --from <YYYY-MM-DD>`, dated from the gap's start — and a completed `sync` resolves it. `--no-self-heal` turns the catch-up off; gaps are then only recorded and reported. The MCP tool `zalo_coverage` lists whatever is still pending. See [Listener](Listener).

## Reading from the cache

```bash
zalo-agent msg history <threadId> -n 50            # Served from zalo.db
zalo-agent msg history <threadId> -n 50 --no-cache # Force a live fetch; caches only what the db lacked
zalo-agent msg history <groupId> -t 1 -n 100       # Group history
```

| Flag | Default | Description |
|------|---------|-------------|
| `-t, --type <n>` | `0` | `0` = DM, `1` = group |
| `-n, --limit <n>` | `50` | Max most-recent messages to return |
| `--scan <n>` | `2000` | Max raw global messages to scan (WebSocket path only) |
| `--from-msg-id <id>` | — | Anchor message ID to scan older messages from |
| `--timeout <ms>` | `15000` | How long to wait for a response |
| `--no-cache` | `false` | Skip the cache, fetch live, and add anything the db lacked (a cached row is never changed) |

Groups ask Zalo's cloud-message store first, as Zalo Web does when a group is opened, and fall back to the WebSocket; DMs use the WebSocket. **Both reach back only to this login** (measured 2026-09-30): the store withholds older messages — the JSON then carries `filtered: true` — and the WebSocket stream reaches no further. On a fresh login, older history is in the cache only once `zalo-agent sync` has restored it.

With a `listen`/`mcp` daemon running, the live fetch and the cache write run inside the daemon, on its socket, and the command only displays the result. If the daemon cannot answer, the command fails and writes nothing rather than open a second session.

## One writer per account

`daemon.lock` guarantees only one process writes to an account's `zalo.db`:

- A second `listen` or `mcp start` for the same account is refused.
- With a daemon up, `sync` and `msg history` hand their socket work and cache writes to it instead of opening a session of their own.
- `logout` (every form) and `account remove` refuse while the lock is held, reporting the holder's PID.
- A stale lock left behind by a killed process is detected (dead PID) and reclaimed automatically.

## Deleting the cache

```bash
zalo-agent logout --delete-history   # Log out, and delete zalo.db + media too
zalo-agent logout --purge            # Delete everything for this account
zalo-agent account remove <ownerId>  # Same, for a specific account
zalo-agent conv forget <threadId>    # Delete one conversation's local copy (messages, media) and stay logged in
```

Every `logout` deletes the saved credentials. See [Login & Logout](Login-&-Logout) for the full comparison. `conv forget` never contacts Zalo — see [Conversations](Conversations).

## When a daemon runs the sync

With `listen` or `mcp start` running, the socket stages (`sync`, `msg history`, and the `zalo_sync` tool) run **inside that daemon**, so their progress goes to `daemon.log` rather than to your terminal. The log shows:

- `[sync:messages] started (days=90 …)`, one line per phase with the time since the start (`+4m05s progress: batch 3/50 — …`), a `still running: +…, last progress … ago` line every minute, and `finished in …` or `failed after …: <message> (code N)`. Live messages that arrive meanwhile are summarized, not listed.
- `event loop was blocked for 6.2s while the messages stage was running`: the process was too busy to answer the socket. A close 1006 can follow.
- Every `Disconnected` / `Connection closed` line ends with how long the socket had been up and which stage was running.
- If the restore loses its socket, the stage waits up to 2 minutes for the daemon to reconnect and re-requests the batches that never arrived (up to 3 times per restore; Zalo may ask for one more tap on the phone). If the daemon does not come back, the stage ends with what it has and the log says so; `sync --from <date>` does the rest.
- Name lookups Zalo refuses are logged with Zalo's own code and message, retried with a growing wait, and stopped when the refusal persists; the names not fetched stay as ids until a later restore. `ZALO_SYNC_NAME_REFRESH_MAX` (default 500) caps how many non-friend DM names one restore refreshes.

## See also

- [Listener](Listener) — the daemon that populates the cache
- [Messages](Messages) — `msg history` in context
- [Security](Security) — storage layout and permissions
- [MCP Server](MCP-Server) — `mcp start` writes the same `zalo.db`; only its polling buffer is in memory
