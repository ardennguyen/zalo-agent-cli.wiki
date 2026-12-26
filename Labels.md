# Labels (`label`)

> **Asks first (engine 3.0.0):** `label delete`, and a `label update` that removes a label. Each acts only with `-y, --yes`; `--dry-run` previews, and with neither nothing is sent and the command exits 2. See [Confirmation before destructive actions](Home#confirmation-before-destructive-actions).

| Command | Description |
|---------|-------------|
| `label list` | List all labels |
| `label create <text> [--color <hex>] [--emoji <emoji>]` | Create one label (1 to 30 characters). A name another label already has, ignoring case and diacritics, is refused. Default color: the first palette color no label uses |
| `label rename <idOrText> [newText] [--color <hex>] [--emoji <emoji>]` | Change a label given by id or name: its name, and from engine 4.3.0 its color and emoji (`--emoji ''` for none). What you do not give stays, and so do its conversations |
| `label assign <idOrText> <threadIds...> [-t 0\|1]` | Put a label on one or more conversations, all of the same type (engine 4.3.0) |
| `label unassign <idOrText> <threadIds...> [-t 0\|1]` | Take it off (engine 4.3.0) |
| `label reorder <idsOrTexts...>` | Put the labels in this order (engine 4.3.0) |
| `label delete <idOrText> [-y\|--dry-run]` | Delete a label given by id or name; its conversations stay, untagged. Asks first |
| `label update <json> [-y\|--dry-run]` | Replace labels with a raw JSON payload. Asks first when a label would be removed |

**8 commands.** From an AI agent: the MCP tool `zalo_label`, with the actions `create` (`labelText`, `color`, `emoji`), `rename` (`labelId` or `labelText`; `newText`, and from engine 4.3.0 `color`, `emoji`) and `delete` (`labelId` or `labelText`; `confirm`, `dryRun`), and `assign` / `unassign` put a label on a conversation and take an optional `threadType` (`"dm"` or `"group"`) per thread (engine 3.0.0).

**`create`, `rename` and `delete` change one label** (engine 3.6.3) and leave the rest of the list as it is: each reads the list and its version, changes that one entry and sends the list back with that version. When the list changed meanwhile (another device), it reads again and retries once, then fails with a clear message. `--json` replies with the label (`labelId`, `text`, `color`, `emoji`) and the new version.

From engine 3.0.0:

- **A `label update` that leaves a label out asks first** (`--yes`, `--dry-run`); the command reads the current list to know.
- A label on a group is stored the way Zalo stores it (`g<groupId>`), so it shows in Zalo. A label an earlier version put on a group did not show; assign it again.
- On accounts Zalo has moved to its newer label service, changes go through it, and a label list changed elsewhere since it was read is refused with a clear message instead of being overwritten.
- An empty answer gives an empty list with `--json`.

## `label update` payload

To add, rename or delete one label, use `create`, `rename` or `delete` above. `update` is a **whole-list replace**, not a patch — whatever you pass becomes the complete label set. Read the current state first, edit it, then send it back:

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
