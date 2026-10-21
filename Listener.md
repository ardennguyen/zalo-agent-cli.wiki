# Listener (`listen`)

Real-time message listener with webhook and local storage.

```bash
# Basic listen
zalo-agent listen

# Start detached in background (logs to ~/.zalo-agent-cli/accounts/<ownId>/daemon.log)
zalo-agent listen -d

# Check background daemon status or stop it gracefully
zalo-agent listen --status
zalo-agent listen --stop

# DM only + webhook
zalo-agent listen -f user -w https://your-n8n.com/webhook/zalo

# Save messages locally as JSONL
zalo-agent listen --save ./zalo-logs

# JSON mode + save + webhook
zalo-agent --json listen --save ./zalo-logs -w https://webhook.url

# Auto-accept friend requests
zalo-agent listen --auto-accept

# Narrow output to specific event types only
zalo-agent listen -e message,read

# Pin listener to a specific registered account (run multiple accounts concurrently)
zalo-agent listen --account <ACCOUNT_ID> -w https://your-n8n.com/webhook/zalo
```

## Flags

| Flag | Default | Description |
|------|---------|-------------|
| `--account <id>` | active account | Pin an exact registered numeric account ID (or set `ZALO_ACCOUNT`) |
| `-e, --events <types>` | `message,friend,group,reaction,read` | Event types: `message`, `friend`, `group`, `reaction`, `read`; opt-in extras (never in the default): `typing` (someone is typing) and `upload` (Zalo finished processing a video or file you uploaded; prints `upload_attachment` with `fileId` and `fileUrl` — zca-js already uses this frame to complete the send, so it only adds an output line, and it is not needed to send files; seen live when a file was sent through a running `listen -d`). Neither is stored |
| `-f, --filter <type>` | `all` | Message filter: `user` (DM only), `group`, `all` |
| `-w, --webhook <url>` | — | POST each event as JSON to this URL |
| `--webhook-secret <secret>` | — | Sign webhook POSTs (`Authorization: Bearer` + `X-Zalo-Signature: sha256=<hmac>`, or `ZALO_WEBHOOK_SECRET[_<ownId>]`; the flag wins, an empty flag is refused, and the environment variable is safer because a flag is visible in the process list) |
| `--save <dir>` | — | Save JSONL locally (one file per thread) |
| `--no-self` | `false` | Hide your own messages from the output (they are still cached) |
| `--auto-accept` | `false` | Auto-accept friend requests |
| `--no-delivered-receipts` | `false` | Do not acknowledge received messages as delivered |
| `--no-self-heal` | `false` | Do not catch up on what a dropped connection missed |
| `-d, --daemon` | `false` | Run detached in the background (logs to `accounts/<ownId>/daemon.log`) |
| `--stop` | `false` | Gracefully stop the running background daemon for this account |
| `--status` | `false` | Show background daemon status (PID, channel port, log path) |

> The default for `-e` is `message,friend,group,reaction,read` (all five event types). Pass `-e` with a subset (e.g., `-e message,friend`) to narrow what is printed and forwarded — `--events`, `--filter` and `--no-self` choose what is printed and forwarded, never what is stored.

## Webhook delivery and daemon logs (engine 2.5.6+)

`-w` is durable: each event is queued on disk (`webhook-outbox.db`) and delivered in order, at least once, retried with growing waits while the receiver is down, and kept across restarts. Dead letters and the backlog: `zalo-agent mcp webhook status|list|retry|purge`. `ZALO_WEBHOOK_BATCH_SIZE` batches events; the receiver answers 2xx at once and de-duplicates on the message id. See [MCP Server](MCP-Server) for the details.

As a background daemon (`-d`) its `daemon.log` has timestamps, a level (`--log-level error|warn|info|debug`; the per-event lines are `debug`) and size rotation. `zalo-agent listen --status` prints the daemon's health: socket, last event, gaps, webhook backlog, memory.

## What it does besides printing

`listen` is not read-only. On every run it also:

- **Writes to the local SQLite cache** — every received message goes into `~/.zalo-agent-cli/accounts/<ownId>/zalo.db`. This is what lets [`msg history`](Messages) return far more than the ~20 messages the Zalo API hands back. See [Local Cache & Sync](Local-Cache-&-Sync).
- **Auto-downloads media** — images, audio and video land in `accounts/<ownId>/media/<threadId>/`: one folder per conversation, named by its thread ID (never its name, which can change), each file named by date, message id and kind or the file's own name.
- **Holds an exclusive lock** — `daemon.lock`, shared with `mcp start`. A second `listen` (or an `mcp start`) for the same account is refused, and `logout` (every form) and `account remove` refuse while it's held, reporting the PID. A stale lock from a killed process is reclaimed automatically.
- **Acknowledges messages as delivered** — every received message Zalo can identify, your own echoes included, is acknowledged as delivered (`deliveredv2`), as Zalo Web does, batched per conversation. It is best-effort: a failure goes to stderr and never affects storage or output. `--no-delivered-receipts` turns it off. **Seen receipts are never sent automatically** — only [`conv read`](Conversations) sends one.
- **Keeps up with what you read elsewhere** — when the account reads a conversation anywhere (the phone, Zalo Web, `conv read`), Zalo reports it on the socket, and the listener stores how far that conversation has been read. The mark only moves forward: the same read is reported more than once, and a late report must not undo a newer one. An unread mark set or cleared on another device is stored too. [`conv recent`](Conversations) shows this in its READ column, and the [MCP server](MCP-Server) as `readState` / `readOnZalo`. `--events read` prints each report as a `read` or `unread_mark` event carrying `cmd`, the socket cmd that brought it (for example 504, 524 or 601) — which cmd a read on the phone arrives on has not been measured yet.
- **Records gaps, then heals them itself** — connect/disconnect times are recorded, and on startup or after a reconnect the window it was not connected for is filed. Then, as Zalo Web does on every connect, it asks Zalo's offline message queues on its own socket for everything after the newest message it stored, and writes what comes back without touching anything already cached (printed as `[catch-up]`). No phone tap is involved, and live messages keep arriving meanwhile — measured 2026-09-30, a 75-minute outage came back in full with no prompt on the phone. A gap is resolved only for the window that catch-up actually covered, and a queue Zalo reports as dropped or reset is recorded as a gap of its own. Whatever stays pending is printed with the exact command that restores it: `zalo-agent sync --from <YYYY-MM-DD>`, dated from the gap's own start. That run is the phone-backed restore — it needs a tap on "ĐỒNG BỘ NGAY" on your phone, so the daemon never starts it on its own. **You do not need to stop the daemon to run it** — [`zalo-agent sync`](Local-Cache-&-Sync) performs the restore on the daemon's own socket, so it keeps listening throughout, and a completed run resolves the gap. `--no-self-heal` turns the catch-up off; gaps are then only recorded and reported.

## JSONL Storage

One file per thread (`<threadId>.jsonl`), each line is a JSON object with event data + `savedAt` timestamp.

Useful as a portable archive — for querying, prefer `zalo.db` via `msg history`.

## `listen` vs `mcp start`

Both open the account's single WebSocket, so **they cannot run at the same time for one account**.

| | `listen` | [`mcp start`](MCP-Server) |
|---|---|---|
| Consumer | Webhook endpoint, JSONL files, shell pipeline | An MCP client (Claude Code, Cursor, …) |
| Delivery | Push — one POST/line per event | Pull — agent calls `zalo_get_messages` with a cursor |
| Persistence | Writes every message to `zalo.db` (+ JSONL with `--save`) | Writes every message to the same `zalo.db`, plus an in-memory buffer for polling |
| Filtering | `-f/--filter`, `--no-self` | `watchThreads` globs + noise filter in `mcp-config.json` — they filter the buffer, not the cache |
| Gap self-heal, delivered receipts | On by default (`--no-self-heal`, `--no-delivered-receipts`) | The same, with the same flags |
| Lock | Holds `daemon.lock` | Holds `daemon.lock` too |
| Sending | Separate `msg send` command | `zalo_send_message` tool |
