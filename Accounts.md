# Accounts (`account`)

| Command | Description |
|---------|-------------|
| `account list` | List registered accounts |
| `account login [-p proxy] [-n name] [--qr-url]` | Login new account |
| `account switch <ownerId>` | Switch active account |
| `account remove <ownerId>` | Fully remove an account: invalidates its server-side session (if active/logged-in), wipes its local data directory (db, media, sync keys, daemon.lock), deletes credentials, drops it from the registry |
| `account info` | Show active account |
| `account export [ownerId] [-o path]` | Export credentials |
| `account devices` | List devices/sessions linked to the active account (read-only) |

```bash
zalo-agent account list
#   ★  356721...  Shop A   http://user:***@proxy:8080
#      789012...  Shop B   socks5://user:***@proxy2:1080

zalo-agent account switch 789012...
```
