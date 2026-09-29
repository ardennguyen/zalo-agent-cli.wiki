# Auto-Reply (`auto-reply`)

| Command | Description |
|---------|-------------|
| `auto-reply list` | List all rules |
| `auto-reply create <content> [flags]` | Create |
| `auto-reply update <id> <content> [flags]` | Update (same flags as `create`) |
| `auto-reply delete <id>` | Delete |

## Flags

`create` and `update` take the same set:

| Flag | Default | Description |
|------|---------|-------------|
| `--enable` / `--no-enable` | enabled | Whether the rule is active |
| `--start <ms>` | now | Window start, epoch milliseconds |
| `--end <ms>` | start + 1 year | Window end, epoch milliseconds |
| `--scope <n>` | `0` | Who the rule applies to — see below |
| `--uids <ids...>` | — | Restrict the rule to specific user IDs, **regardless of `--scope`** |

> [!IMPORTANT]
> Zalo treats `startTime`/`endTime` as a **real active window**, not an optional hint. It rejects `0` outright with `Tham số không hợp lệ`, so `0` is not "always" — it is invalid. The CLI therefore substitutes a live window whenever you omit the flag (or pass anything ≤ 0): `--start` becomes now, and `--end` becomes one year after the start. A rule you create today stops replying a year from today unless you set `--end` yourself.

## Scope

| Value | Description |
|-------|-------------|
| `0` | All conversations |
| `1` | Friends only |
| `2` | Strangers only |

```bash
# Create auto-reply for lunch break
NOW=$(date +%s)000
END=$(($(date +%s)+5400))000
zalo-agent auto-reply create "Đang nghỉ trưa, sẽ trả lời sau 13h30" --start $NOW --end $END
```
