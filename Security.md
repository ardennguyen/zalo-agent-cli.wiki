# Security

- Credentials stored at `~/.zalo-agent-cli/credentials/` with **0600** permissions (owner-only)
- Proxy config stored separately from credentials
- Proxy passwords **never** shown in output — always masked
- QR HTTP server binds to `127.0.0.1` only
- Exported credential files created with **0600** permissions
- `account remove` (and `logout --purge`) invalidate the server-side session first (when removing the active/logged-in account, via the same reverse-engineered `logoutV2()` call `logout` uses), then wipe that account's entire local data directory — refusing if a `listen` daemon still holds its lock, so a running process's files are never deleted out from under it

## Storage Layout

```
~/.zalo-agent-cli/
├── accounts.json              # Account registry
├── credentials/
│   ├── cred_<ownId1>.json     # Per-account credentials (0600)
│   └── cred_<ownId2>.json
├── accounts/
│   ├── <ownId1>/
│   │   ├── zalo.db            # Message cache / sync DB
│   │   ├── media/             # Downloaded media
│   │   ├── sync/              # RSA sync keys + legacy sync dumps
│   │   └── daemon.lock        # Held while a `listen` daemon is running
│   └── <ownId2>/
└── qr.png                     # Last generated QR
```
