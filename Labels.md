# Labels (`label`)

> **Asks first (engine 3.0.0):** A `label update` that removes a label. Each acts only with `-y, --yes`; `--dry-run` previews, and with neither nothing is sent and the command exits 2. See [Confirmation before destructive actions](Home#confirmation-before-destructive-actions).

| Command | Description |
|---------|-------------|
| `label list` | List all labels |
| `label update <json> [-y\|--dry-run]` | Replace labels with a raw JSON payload. Asks first when a label would be removed |

**2 commands.** From an AI agent: the MCP tool `zalo_label`, whose `assign` / `unassign` put a label on a conversation and take an optional `threadType` (`"dm"` or `"group"`) per thread (engine 3.0.0).

From engine 3.0.0:

- **A `label update` that leaves a label out asks first** (`--yes`, `--dry-run`); the command reads the current list to know.
- A label on a group is stored the way Zalo stores it (`g<groupId>`), so it shows in Zalo. A label an earlier version put on a group did not show; assign it again.
- On accounts Zalo has moved to its newer label service, changes go through it, and a label list changed elsewhere since it was read is refused with a clear message instead of being overwritten.
- An empty answer gives an empty list with `--json`.

## `label update` payload

`update` is a **whole-list replace**, not a patch — whatever you pass becomes the complete label set. Read the current state first, edit it, then send it back:

```bash
# 1. Read the current labels (and the version number)
zalo-agent label list --json

# 2. Send back the full, edited set
zalo-agent label update '{"labelData":[{"id":1,"text":"Khách VIP","color":"#FF9500"}],"version":7}'
```

| Field | Description |
|-------|-------------|
| `labelData` | Array of label objects, exactly as `label list` returns them |
| `version` | The version number from `label list` — Zalo rejects a stale one |

Malformed JSON is caught and reported as `Invalid JSON: …` before any network call, so a typo costs nothing.

> [!WARNING]
> Omitting a label from `labelData` deletes it. Always start from the output of `label list`.
