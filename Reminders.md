# Reminders (`reminder`)

| Command | Description |
|---------|-------------|
| `reminder create <threadId> <title> [-t 0\|1] [--time "YYYY-MM-DD HH:mm"] [--repeat mode] [--emoji e]` | Create |
| `reminder list <threadId> [-t 0\|1] [-n count] [-p, --page <n>]` | List reminders: every page (20 a page, one request at a time) unless `-n` or `-p` asks for one (`--page` from engine 3.0.0) |
| `reminder info <reminderId>` | Details (group only) |
| `reminder responses <reminderId>` | Who accepted/rejected |
| `reminder edit <reminderId> <threadId> <title> [-t 0\|1] [--time t] [--repeat mode] [--emoji e]` | Edit; only what you pass changes, and the reminder otherwise keeps its own time, repeat and emoji (engine 3.0.0) |
| `reminder remove <reminderId> <threadId> [-t 0\|1] [-y, --yes] [--dry-run]` | Remove; acts only with `--yes`, `--dry-run` previews, and with neither it exits 2 ([confirmation guard](Home#confirmation-before-destructive-actions), engine 3.0.0) |

**6 commands.** From an AI agent: the MCP tool `zalo_reminder` (DM and group reminders) and `zalo_note` (group notes).

From engine 3.0.0:

- Lists show the title Zalo sends, list only reminders (no notes), end with an empty list instead of an error, and page with Zalo's cursor, so nothing added during a scan is skipped or repeated.
- New reminders get Zalo's default color; `--emoji` defaults to ⏰ and `--time` to now.
- A DM reminder created, edited or deleted on another device reaches the local cache at once while `listen` or `mcp start` runs (`listen --events reminder` prints `reminder_created`, `reminder_updated` and `reminder_removed`).
- Ids are strings everywhere: a `reminderId` of 9 is `"9"`.

## Repeat Modes

`none`, `daily`, `weekly`, `monthly`

```bash
# Daily standup at 9 AM
zalo-agent reminder create <groupId> "Standup" -t 1 --time "2026-03-16 09:00" --repeat daily
```
