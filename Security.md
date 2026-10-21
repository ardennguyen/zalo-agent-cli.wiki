# Security

- Credentials stored at `~/.zalo-agent-cli/credentials/` with **0600** permissions (owner-only)
- Proxy config stored separately from credentials
- Proxy passwords **never** shown in output — always masked
- QR HTTP server binds to `127.0.0.1` by default — but `zalo-agent login --qr-url` binds `0.0.0.0` so the QR is reachable from another machine. That page serves a **live login token**: anyone who can reach the port and scan it takes over the session. Only pass `--qr-url` on a network you trust, and only for the seconds you need it
- Exported credential files created with **0600** permissions
- Every `logout` deletes the saved credentials, and `logout --purge` / `account remove` also wipe that account's entire local data directory — all of them refusing, with nothing changed, while a `listen`/`mcp` daemon holds its lock, so a running process's files are never deleted out from under it
- **A logout does not revoke the login at Zalo.** Zalo's logout calls (the production `GET /api/login/logOut`, then `logoutV2`) end only this device's session key. Measured 2026-09-30, the saved login still logged straight back in afterwards, so any copy of the credentials — an exported `creds.json`, a backup — keeps working until the session is removed from the phone's list of logged-in devices, which revoked it immediately. Do that whenever credentials may have leaked
- Official Account credentials are stored separately at `~/.zalo-agent/oa-credentials.json` (also **0600**) — a different directory from the personal account's `~/.zalo-agent-cli/`
- OA webhook MAC verification uses HMAC-SHA256 with a timing-safe comparison; request bodies are capped at 1MB
- MCP HTTP transport **does not require authentication** — `--auth` is opt-in. Started without it, `POST /mcp` is wide open at whatever address `--host` gave it, and anyone who reaches the port can read and send messages as you. When `--auth <token>` *is* given, the bearer token is compared timing-safe and `/health` stays the only unauthenticated endpoint. The server binds `127.0.0.1` unless `--host` says otherwise — **never bind a non-loopback address without `--auth`**
- `zalo.db` and downloaded media hold real message content in plaintext; the **per-account** copies are wiped by `logout --delete-history`, `logout --purge`, and `account remove`
- The account registry (`accounts.json`), credentials and `mcp-config.json` are written **atomically** (a temp file renamed over the target, created at mode `0600`), and registry changes run under a lock: two writers no longer lose each other's change, a reader never sees a half-written file, and a registry that exists but cannot be read is an **error that changes nothing**, never "no accounts" (engine 2.5.6+)
- `GET /status` and `GET /metrics` are behind the bearer token; only `/health` and `/ready` (process answers, socket up) are open. Give the token to the daemon as `ZALO_MCP_AUTH_TOKEN`, not `--auth`, so it stays out of `ps`; `fleet generate` writes per-account tokens at mode 600 and never prints them
- Debug-level `daemon.log` carries caller addresses and message text; the default `info` level leaves them out

> [!NOTE]
> Every downloader now writes under the **same per-account** directory, `~/.zalo-agent-cli/accounts/<ownId>/media/<threadId>/` — `listen`, `msg`, `sync-media` and the MCP server's `zalo_view_media` all go through one code path. So a purge does remove downloaded attachments. If you point `media.downloadDir` (in `mcp-config.json`) somewhere else, that location is outside the account directory and a purge will **not** clear it.

## Storage Layout

```
~/.zalo-agent-cli/
├── accounts.json              # Account registry
├── mcp-config.json            # Optional MCP server config
├── credentials/
│   ├── cred_<ownId1>.json     # Per-account credentials (0600)
│   └── cred_<ownId2>.json
├── accounts/
│   ├── <ownId1>/
│   │   ├── zalo.db            # Message cache / sync DB
│   │   ├── media/<threadId>/  # All downloaded media — wiped by purge
│   │   ├── sync/              # WASM assets cache (zproto-cache/)
│   │   ├── daemon.lock        # Held while a `listen`/`mcp` daemon is running
│   │   └── daemon-channel.json # Loopback IPC endpoint + bearer token (0600) while daemon is up
│   └── <ownId2>/
└── qr.png                     # Last generated QR
```

Each subtree can be relocated independently via `--config-dir`, `--credentials-dir`, `--data-dir`, `--media-dir`, and `--oa-dir` (or the matching `ZALO_*_DIR` environment variables) — for example, keeping `credentials/` on an encrypted volume while placing `media/` on bulk storage.

Official Account credentials live entirely outside this tree, at `~/.zalo-agent/oa-credentials.json` (unless overridden by `--oa-dir` / `ZALO_OA_DIR`) — note the missing `-cli`. Nothing in the personal-account purge path touches them.

