# Auto-Reply (`auto-reply`)

> **Asks first (engine 3.0.0):** `auto-reply delete`. Each acts only with `-y, --yes`; `--dry-run` previews, and with neither nothing is sent and the command exits 2. See [Confirmation before destructive actions](Home#confirmation-before-destructive-actions).

| Command | Description |
|---------|-------------|
| `auto-reply list` | List all rules (an empty answer gives an empty list with `--json`) |
| `auto-reply create <content> [flags]` | Create |
| `auto-reply update <id> <content> [flags]` | Update (same flags as `create`). Without `--enable`/`--no-enable` the rule is saved enabled, and the window and scope go back to the defaults unless given |
| `auto-reply delete <id> [-y\|--dry-run]` | Delete. Asks first |

**4 commands.** From an AI agent: the MCP tool `zalo_auto_reply` (engine 3.0.0).

## Flags

`create` and `update` take the same set:

| Flag | Default | Description |
|------|---------|-------------|
| `--enable` / `--no-enable` | enabled | Whether the rule is active |
| `--start <ms>` | now | Window start, epoch milliseconds |
| `--end <ms>` | start + 1 year | Window end, epoch milliseconds |
| `--scope <n>` | `0` | Who the rule applies to — see below |
| `--uids <ids...>` | — | The people a rule scoped to chosen people answers. Sent only with `--scope 2` or `3`; with any other scope it is dropped, and with `--scope 2` or `3` and no `--uids` an empty list is sent, as Zalo does (engine 3.0.0) |

> [!IMPORTANT]
> Zalo treats `startTime`/`endTime` as a **real active window**, not an optional hint. It rejects `0` outright with `Tham số không hợp lệ`, so `0` is not "always" — it is invalid. The CLI therefore substitutes a live window whenever you omit the flag (or pass anything ≤ 0): `--start` becomes now, and `--end` becomes one year after the start. A rule you create today stops replying a year from today unless you set `--end` yourself.

## Scope

| Value | Description |
|-------|-------------|
| `0` | All conversations |
| `1` | Friends only |
| `2` | Strangers only; `--uids` is sent with this scope |
| `3` | A scope that also carries `--uids` (engine 3.0.0 sends the list with it) |

```bash
# Create auto-reply for lunch break
NOW=$(date +%s)000
END=$(($(date +%s)+5400))000
zalo-agent auto-reply create "Đang nghỉ trưa, sẽ trả lời sau 13h30" --start $NOW --end $END
```
