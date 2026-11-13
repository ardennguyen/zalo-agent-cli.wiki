# Polls (`poll`)

> **Asks first (engine 3.0.0):** `poll lock`. Each acts only with `-y, --yes`; `--dry-run` previews, and with neither nothing is sent and the command exits 2. See [Confirmation before destructive actions](Home#confirmation-before-destructive-actions).

| Command | Description |
|---------|-------------|
| `poll create <groupId> <question> <options...>` | Create a poll |
| `poll info <pollId>` | View details and results |
| `poll vote <pollId> <optionIds...>` | Vote (IDs from `poll info`) |
| `poll unvote <pollId>` | Remove your vote |
| `poll add-option <pollId> <options...> [--vote]` | Add options; your existing votes are kept (engine 3.0.0). `--vote` also votes for them, and on a single-choice poll replaces your earlier vote |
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
| `--expire <minutes>` | Auto-close after N minutes |

```bash
zalo-agent poll create <groupId> "Lunch spot?" "Phở" "Bún bò" "Cơm tấm" --multi --expire 60
```
