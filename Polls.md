# Polls (`poll`)

> **Asks first (engine 3.0.0):** `poll lock`. Each acts only with `-y, --yes`; `--dry-run` previews, and with neither nothing is sent and the command exits 2. See [Confirmation before destructive actions](Home#confirmation-before-destructive-actions).

| Command | Description |
|---------|-------------|
| `poll create <groupId> <question> <options...>` | Create a poll with 2 to 30 options; more are refused (engine 4.3.0). The question takes at most 200 characters, an option 120 (engine 4.4.0) |
| `poll info <pollId> [--details]` | View details and results; `--details` names who voted for what (engine 4.3.0). An anonymous poll names nobody |
| `poll vote <pollId> <optionIds...>` | Vote (IDs from `poll info`) |
| `poll unvote <pollId>` | Remove your vote |
| `poll add-option <pollId> <options...> [--vote]` | Add options; your existing votes are kept (engine 3.0.0). An option takes at most 120 characters (engine 4.4.0). `--vote` also votes for them, and on a single-choice poll replaces your earlier vote |
| `poll lock <pollId> [-y\|--dry-run]` | Close poll (no further votes). Asks first |
| `poll share <pollId>` | Share poll |

**7 commands.** From an AI agent: the MCP tool `zalo_poll`.

## Create Flags

| Flag | Description |
|------|-------------|
| `--multi` | Allow multiple choices |
| `--add-options` | Members can add options |
| `--anonymous` | Hide voters |
| `--hide-preview` | Hide results until voted |
| `--pin` | Pin the poll to the top of the group (engine 4.3.0). If only the pin fails, the poll is still created and the command says so |
| `--expire <minutes>` | Auto-close after N minutes |

```bash
zalo-agent poll create <groupId> "Lunch spot?" "Phở" "Bún bò" "Cơm tấm" --multi --expire 60
```
