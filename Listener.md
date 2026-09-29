# Listener (`listen`)

Real-time message listener with webhook and local storage.

```bash
# Basic listen
zalo-agent listen

# DM only + webhook
zalo-agent listen -f user -w https://your-n8n.com/webhook/zalo

# Save messages locally as JSONL
zalo-agent listen --save ./zalo-logs

# JSON mode + save + webhook
zalo-agent --json listen --save ./zalo-logs -w https://webhook.url

# Auto-accept friend requests
zalo-agent listen --auto-accept
```

## Flags

| Flag | Default | Description |
|------|---------|-------------|
| `-e, --events <types>` | `message,friend` | Event types: `message`, `friend`, `group`, `reaction` |
| `-f, --filter <type>` | `all` | Message filter: `user` (DM only), `group`, `all` |
| `-w, --webhook <url>` | — | POST each event as JSON to this URL |
| `--save <dir>` | — | Save JSONL locally (one file per thread) |
| `--no-self` | `false` | Exclude own messages |
| `--auto-accept` | `false` | Auto-accept friend requests |

> The default for `-e` is `message,friend` — **`group` and `reaction` events are not emitted unless you ask for them explicitly.**

## What it does besides printing

`listen` is not read-only. On every run it also:

- **Writes to the local SQLite cache** — every received message goes into `~/.zalo-agent-cli/accounts/<ownId>/zalo.db`. This is what lets [`msg history`](Messages) return far more than the ~20 messages the Zalo API hands back. See [Local Cache & Sync](Local-Cache-&-Sync).
- **Auto-downloads media** — images, audio and video land in `accounts/<ownId>/media/`, organized per thread with date and sender in the filename.
- **Holds an exclusive lock** — `daemon.lock`. A second `listen` for the same account is refused, and `account remove` / `logout --purge` abort while it's held (reporting the PID). A stale lock from a killed process is reclaimed automatically.
- **Reports gaps** — connect/disconnect times are recorded, and on startup or after a reconnect the window it was not connected for is filed and printed, together with the exact command that closes it: `zalo-agent sync --from <YYYY-MM-DD>`, dated from the gap's own start. It deliberately does **not** back the gap up on its own: the restore needs a tap on "ĐỒNG BỘ NGAY" on your phone, and no daemon restart should buzz you unprompted. **You do not need to stop the daemon to run it** — [`zalo-agent sync`](Local-Cache-&-Sync) performs the restore on the daemon's own socket, so it keeps listening throughout. The gap stays listed as pending until such a run completes.

## JSONL Storage

One file per thread (`<threadId>.jsonl`), each line is a JSON object with event data + `savedAt` timestamp.

Useful as a portable archive — for querying, prefer `zalo.db` via `msg history`.

## `listen` vs `mcp start`

Both open the account's single WebSocket, so **they cannot run at the same time for one account**.

| | `listen` | [`mcp start`](MCP-Server) |
|---|---|---|
| Consumer | Webhook endpoint, JSONL files, shell pipeline | An MCP client (Claude Code, Cursor, …) |
| Delivery | Push — one POST/line per event | Pull — agent calls `zalo_get_messages` with a cursor |
| Persistence | Writes every message to `zalo.db` + JSONL | In-memory ring buffer only (lost on restart) |
| Filtering | `-f/--filter`, `--no-self` | `watchThreads` globs + noise filter in `mcp-config.json` |
| Sending | Separate `msg send` command | `zalo_send_message` tool |
