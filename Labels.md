# Labels (`label`)

| Command | Description |
|---------|-------------|
| `label list` | List all labels |
| `label update <json>` | Replace labels with a raw JSON payload |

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
