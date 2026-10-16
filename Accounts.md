# Accounts (`account`)

| Command | Description |
|---------|-------------|
| `account list` | List registered accounts |
| `account login [-p proxy] [-n name] [--qr-url]` | Login new account |
| `account switch <ownerId>` | Switch active account |
| `account remove <ownerId>` | Fully remove an account: asks Zalo to end its session (if it is the active one), wipes its local data directory (db, media, sync keys, daemon.lock), deletes credentials, drops it from the registry. Refuses while a `listen`/`mcp` daemon holds the account. The login itself ends at Zalo only from the phone's list of logged-in devices — see [Login & Logout](Login-&-Logout) |
| `account info` | Show active account |
| `account export [ownerId] [-o path]` | Export credentials |
| `account devices` | List devices/sessions linked to the active account (read-only) |

```bash
zalo-agent account list
#   ★  356721...  Shop A   http://user:***@proxy:8080
#      789012...  Shop B   socks5://user:***@proxy2:1080

# Switch the default active account in accounts.json
zalo-agent account switch <ACCOUNT_ID>

# Or pin an exact account for a single command / daemon without changing accounts.json
zalo-agent --account <ACCOUNT_ID> msg send <THREAD_ID> "Hello!"
ZALO_ACCOUNT=<ACCOUNT_ID> zalo-agent listen
```

