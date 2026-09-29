# Local Cache & Sync

Since v2.0, `zalo-agent` keeps a per-account SQLite cache of your messages. It's what lets `msg history` return more than the ~20 recent messages the Zalo API hands back, and what `sync-mobile` fills in after downtime.

## Where it lives

```
~/.zalo-agent-cli/accounts/<ownId>/
├── zalo.db        # SQLite (WAL mode) — messages, threads, contacts, sync bookkeeping
├── media/<threadId>/  # All downloaded media, named <YYYY-MM-DD-HH-MM>_<msgId tail>_<name>.<ext>
├── sync/          # RSA sync keys
└── daemon.lock    # Held while a `listen` daemon is running
```

> [!NOTE]
> **One media directory, shared by every downloader.** `listen`, `msg`, `sync-media` and the [MCP server](MCP-Server)'s `zalo_view_media` all go through the same code path and land in the per-account tree above, bucketed by `threadId`. `mcp-config.json`'s `media.downloadDir` overrides it — and anything you point it at outside the account directory is **not** removed by `logout --purge` or `account remove`.

`zalo.db` tables:

| Table | Contents |
|-------|----------|
| `messages` | `msgId`, `threadId`, `senderId`, `senderName`, `text`, `timestamp`, `type`, `raw_data`, `localPath`, `has_attachment` |
| `threads` | `threadId`, `type`, `name`, `lastUpdate`, `sync_timestamp` |
| `contacts` | `userId`, `name`, `phone` |
| `sync_state` | Key/value bookkeeping: `lastConnectedAt`, `lastDisconnectedAt`, `lastFullSyncAt`, … |
| `sync_gaps` | Time windows where messages may have been missed (`fromTs`, `toTs`, `reason`, `status`) — mirrors Zalo Web's own "MissingMessageRange" concept |

## What fills the cache

**`zalo-agent listen`** — every message it receives is written to `zalo.db`, and any image/audio/video attachment is downloaded into `media/`. This is the main way the cache grows. See [Listener](Listener).

**`zalo-agent sync-mobile --transfer`** — the real restore. It pulls your history off your **phone** and writes it into `zalo.db`.

```bash
zalo-agent sync-mobile --transfer            # Restore full history from the phone (one confirm)
zalo-agent sync-mobile --transfer --days 30  # ...only the last 30 days — far fewer conversations, much faster
zalo-agent sync-mobile --transfer --force    # ...ignoring the "already synced recently" debounce
zalo-agent sync-mobile                       # Best-effort server probe — usually empty, no phone contact
zalo-agent sync-mobile --wait 60             # Allow longer than the 30s default
zalo-agent sync-mobile --legacy              # Retired endpoint — one attempt, recovers nothing
```

| Flag | Default | What it does |
|------|---------|--------------|
| `-t, --transfer` | off | **The real restore.** Phone-backed history over transfer-sync-v2 |
| `-F, --force` | off | Skip the "already synced within the last hour" debounce |
| `-d, --days <n>` | full history | Restore only the last *n* days. Requires `--transfer` |
| `-L, --legacy` | off | Try the retired `pull_mobile_msg` endpoint once |
| `-w, --wait <s>` | `30` | Bound each phase (`--transfer` floors this at 180s for the phone confirmation) |

### Choosing a window with `--days`

By default `--transfer` restores **everything since 2024-01-01** — that floor is what lets the CLI beat the 14/30-day window Zalo Web asks for. On a busy account that is ~1500 conversations and around 50 message rounds, and it takes a while.

`--days <n>` bounds the request instead:

```bash
zalo-agent sync-mobile --transfer --days 7    # last week
zalo-agent sync-mobile --transfer --days 90   # last quarter
```

- The window applies to the **conversation round as well as the message rounds**, so a short window returns fewer conversations, sends fewer shards and finishes much sooner — it is not just a per-conversation cut.
- `n` must be a whole number ≥ 1. A value reaching further back than 2024-01-01 is simply the default.
- It needs `--transfer`; on any other path the window would be a silent no-op, so the CLI refuses it rather than ignoring it.
- The "already synced recently" debounce knows how far back the last run reached. `--days 7` followed by a full restore ten minutes later still runs — you are asking for data you do not have. The reverse (a full restore, then `--days 7`) is still skipped as redundant.
- If nothing happened inside the window, the run says so plainly instead of blaming the phone prompt.

### How `--transfer` works

**Your phone is the data source**, which is why it must show a prompt — a run that leaves the phone silent has not synced anything. The flow, all over the one Zalo WebSocket:

1. A **conversation round** (socket cmd 590) wakes your phone. It shows a sync request — tap **"ĐỒNG BỘ NGAY"**. That one tap covers the whole run.
2. **Message rounds** follow, sharded into batches of ≤30 conversations (the server's cap). They inherit the confirmation, so you are not asked again.
3. Each batch is fetched, decrypted with Zalo's `libzproto` WASM (downloaded and cached from Zalo's CDN on first run), Zstd-decompressed and protobuf-decoded.
4. Each opaque conversation id is mapped to its real numeric `threadId` and name via your friend and group lists, then written through the same code path `listen` uses.
5. Sessions are disposed (cmd 591), clearing the sync banner on the phone.

Expect output like:

```
Restored 8214 message(s) from 143 conversation(s) into the local cache.
Threads resolved to real ids/names: 139; unresolved (non-friend or OA): 4.
```

Conversations with people who aren't your friends, and Official Accounts, may stay keyed by their opaque id — there's no local name to map them to.

### Without `--transfer`

The default path opens the WebSocket and asks Zalo's **servers** for old messages (cmd 510/511). **Measured 2026-09-20: Zalo answers with an empty set**, so it normally recovers nothing. It is kept as a cheap probe, not a restore. Your phone is never contacted on this path.

The old phone-to-PC transfer (`pull_mobile_msg`) has been **retired by Zalo** — still reachable as `--legacy`, makes exactly one attempt, pings your phone, and will almost certainly find nothing.

### Rules that apply to every path

- It needs a socket and writes to `zalo.db`. If a `listen`/`mcp` daemon is running, **you do not need to stop it** — the sync runs on that daemon's socket and it keeps capturing messages the whole time. With no daemon running it takes `daemon.lock` itself. Either way your phone still shows the confirmation prompt.
- Zalo allows one web session per account, so running this signs a browser Zalo Web session out.
- Without `--force`, a local debounce short-circuits to "already synced N ago" when a successful sync completed within the last hour and no gap is pending — deliberately, so `--transfer` doesn't re-ping your phone. The same behavior as clicking Sync twice in Zalo Web.

## Automatic gap backfill

`listen` records connect and disconnect timestamps in `sync_state`. On startup, and after every reconnect, if the last known-connected time is more than ~30 seconds old it automatically attempts a backfill.

> [!WARNING]
> **That automatic path still calls the retired endpoint and recovers nothing today.** It reports `legacy-retired` and moves on. Pointing it at `--transfer` is open work. After real downtime, run `zalo-agent sync-mobile --transfer` by hand and confirm the prompt on your phone.

## Reading from the cache

```bash
zalo-agent msg history <threadId> -n 50            # Served from zalo.db
zalo-agent msg history <threadId> -n 50 --no-cache # Force a live fetch and amend the db
zalo-agent msg history <groupId> -t 1 -n 100       # Group history
```

| Flag | Default | Description |
|------|---------|-------------|
| `-t, --type <n>` | `0` | `0` = DM, `1` = group |
| `-n, --limit <n>` | `50` | Max most-recent messages to return |
| `--scan <n>` | `2000` | Max raw global messages to scan (WebSocket path only) |
| `--from-msg-id <id>` | — | Anchor message ID to scan older messages from |
| `--timeout <ms>` | `15000` | How long to wait for a response |
| `--no-cache` | `false` | Skip the cache, fetch live, and write anything new back to the db |

Groups try the REST API first and fall back to WebSocket; DMs use WebSocket.

## One writer per account

`daemon.lock` guarantees only one process writes to an account's `zalo.db`:

- A second `zalo-agent listen` for the same account is refused.
- `account remove` and `logout --purge` abort while the lock is held, reporting the holder's PID.
- A stale lock left behind by a killed process is detected (dead PID) and reclaimed automatically.

## Deleting the cache

```bash
zalo-agent logout --delete-history   # Delete zalo.db + media, keep credentials
zalo-agent logout --purge            # Delete everything for this account
zalo-agent account remove <ownerId>  # Same, for a specific account
```

See [Login & Logout](Login-&-Logout) for the full comparison.

## See also

- [Listener](Listener) — the daemon that populates the cache
- [Messages](Messages) — `msg history` in context
- [Security](Security) — storage layout and permissions
- [MCP Server](MCP-Server) — note that the MCP buffer is **in-memory only** and separate from `zalo.db`
