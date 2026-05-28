# Accounts (`account`)

| Command | Description |
|---------|-------------|
| `account list` | List registered accounts |
| `account login [-p proxy] [-n name] [--qr-url]` | Login new account |
| `account switch <ownerId>` | Switch active account |
| `account remove <ownerId>` | Remove account + credentials |
| `account info` | Show active account |
| `account export [ownerId] [-o path]` | Export credentials |

```bash
zalo-agent account list
#   ★  356721...  Shop A   http://user:***@proxy:8080
#      789012...  Shop B   socks5://user:***@proxy2:1080

zalo-agent account switch 789012...
```
