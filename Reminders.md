# Reminders (`reminder`)

| Command | Description |
|---------|-------------|
| `reminder create <threadId> <title> [-t 0\|1] [--time "YYYY-MM-DD HH:mm"] [--repeat mode] [--days list] [--only-me] [--emoji e]` | Create |
| `reminder list <threadId> [-t 0\|1] [-n count] [-p, --page <n>]` | List reminders: every page (20 a page, one request at a time) unless `-n` or `-p` asks for one (`--page` from engine 3.0.0) |
| `reminder info <reminderId>` | Details (group only) |
| `reminder responses <reminderId>` | Who accepted/rejected |
| `reminder answer <reminderId> <groupId> <accept\|reject\|none>` | Say whether you will take part in a group's reminder; `none` takes the answer back. The group sees it (engine 4.3.0) |
| `reminder edit <reminderId> <threadId> <title> [-t 0\|1] [--time t] [--repeat mode] [--days list] [--only-me\|--no-only-me] [--emoji e]` | Edit; only what you pass changes, and the reminder otherwise keeps its own time, repeat and emoji (engine 3.0.0), and its days and "only me" (engine 4.3.0) |
| `reminder remove <reminderId> <threadId> [-t 0\|1] [-y, --yes] [--dry-run]` | Remove; acts only with `--yes`, `--dry-run` previews, and with neither it exits 2 ([confirmation guard](Home#confirmation-before-destructive-actions), engine 3.0.0) |

**7 commands.** From an AI agent: the MCP tool `zalo_reminder` (DM and group reminders) and `zalo_note` (group notes).

From engine 3.0.0:

- Lists show the title Zalo sends, list only reminders (no notes), end with an empty list instead of an error, and page with Zalo's cursor, so nothing added during a scan is skipped or repeated.
- New reminders get Zalo's default color; `--emoji` defaults to ⏰ and `--time` to now.
- A DM reminder created, edited or deleted on another device reaches the local cache at once while `listen` or `mcp start` runs (`listen --events reminder` prints `reminder_created`, `reminder_updated` and `reminder_removed`).
- Ids are strings everywhere: a `reminderId` of 9 is `"9"`.

From engine 4.3.0:

- **A reminder can be yours alone**: `--only-me` reminds only you, and nobody else in the chat sees it. `reminder edit --no-only-me` opens it to everyone.
- **A reminder that falls due** is an event: `listen --events reminder` prints `reminder_due` for 1-1 chats and groups, with `when` (`in_1_day`, `in_30_minutes` or `now`).
- `reminder list` shows the days and "only me", and a refusal by Zalo is an error instead of an empty list.

## Repeat Modes

`none`, `daily`, `weekly`, `monthly`, and from engine 4.3.0 `yearly`.

A weekly reminder can name its days (engine 4.3.0): `--days mo,we,fr`. With `--days`, `--repeat` may be left out; with any other repeat they are refused.

```bash
# Daily standup at 9 AM
zalo-agent reminder create <groupId> "Standup" -t 1 --time "2026-03-16 09:00" --repeat daily

# Every Monday, Wednesday and Friday, for you alone (engine 4.3.0)
zalo-agent reminder create <groupId> "Report" -t 1 --time "2026-03-16 17:00" --days mo,we,fr --only-me
```
