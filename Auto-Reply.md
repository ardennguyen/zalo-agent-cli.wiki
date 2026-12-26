# Auto-Reply (`auto-reply`)

> **Asks first (engine 3.0.0):** `auto-reply delete`. Each acts only with `-y, --yes`; `--dry-run` previews, and with neither nothing is sent and the command exits 2. See [Confirmation before destructive actions](Home#confirmation-before-destructive-actions).

> [!WARNING]
> **Check rules you made with a version before 4.3.0.** Those versions named two audiences wrongly: number `1` was called friends and is strangers; number `2` was called strangers and is only the friends chosen with `--uids`. The MCP tool `zalo_auto_reply` sent the same wrong numbers for its words `friends` and `strangers`. So a rule meant for friends may be answering strangers, and one meant for strangers may be answering no one. An `auto-reply update` also turned the rule on again, for everyone and for a year, unless you gave those flags. Run `auto-reply list`: its `audience` says in words who each rule answers. Put a wrong one right with `auto-reply update <id> --scope friends` (or `strangers`).

| Command | Description |
|---------|-------------|
| `auto-reply list` | List all rules, each with its `audience` in words (engine 4.3.0; an empty answer gives an empty list with `--json`) |
| `auto-reply create <content> [flags]` | Create |
| `auto-reply update <id> [content] [flags]` | Change what you give, with the same flags as `create`; the rule is read first and the rest stays: text, on or off, window, days, audience (engine 4.3.0) |
| `auto-reply delete <id> [-y\|--dry-run]` | Delete. Asks first |

**4 commands.** From an AI agent: the MCP tool `zalo_auto_reply` (engine 3.0.0).

## Flags

`create` and `update` take the same set. The defaults are for `create`; `update` keeps what the rule has:

| Flag | Default | Description |
|------|---------|-------------|
| `--enable` / `--no-enable` | enabled | Whether the rule is active |
| `--start <ms>` | now | Window start, epoch milliseconds |
| `--end <ms>` | start + 1 year | Window end, epoch milliseconds; it must be after the start |
| `--scope <who>` | `all` (`friends_include` when only `--uids` is given) | Who the rule answers, a word or Zalo's number — see below |
| `--uids <ids...>` | — | The friends chosen, for `friends_include` or `friends_except`; refused with any other scope (engine 4.3.0; before, dropped). At most 50 people (engine 4.4.0) |

> [!IMPORTANT]
> Zalo treats `startTime`/`endTime` as a **real active window**, not an optional hint. It rejects `0` outright with `Tham số không hợp lệ`, so `0` is not "always" — it is invalid. The CLI therefore substitutes a live window whenever you omit the flag (or pass anything ≤ 0): `--start` becomes now, and `--end` becomes one year after the start. A rule you create today stops replying a year from today unless you set `--end` yourself.

## Scope

The words are new in engine 4.3.0; the numbers are Zalo's own.

| Word | Number | Who gets the reply |
|------|--------|--------------------|
| `all` | `0` | Everyone |
| `strangers` | `1` | Only people who are not friends |
| `friends_include` | `2` | Only the friends in `--uids` (required) |
| `friends_except` | `3` | Every friend but those in `--uids` (required with the word) |
| `friends` | `3` | Every friend: `3` with nobody left out |

```bash
# Create auto-reply for lunch break
NOW=$(date +%s)000
END=$(($(date +%s)+5400))000
zalo-agent auto-reply create "Đang nghỉ trưa, sẽ trả lời sau 13h30" --start $NOW --end $END

# For strangers only (engine 4.3.0)
zalo-agent auto-reply create "Xin chào, mình sẽ trả lời sớm" --scope strangers
```
