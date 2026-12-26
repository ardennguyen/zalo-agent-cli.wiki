# Quick Messages (`quick-msg`)

> **Asks first (engine 3.0.0):** `quick-msg remove`. Each acts only with `-y, --yes`; `--dry-run` previews, and with neither nothing is sent and the command exits 2. See [Confirmation before destructive actions](Home#confirmation-before-destructive-actions).

| Command | Description |
|---------|-------------|
| `quick-msg list` | List saved messages |
| `quick-msg add <keyword> <title> [--photo path]` | Add; `--photo` saves a picture with it (engine 4.3.0). The shortcut takes at most 20 characters and the text 2,800 (engine 4.4.0; before, 50 and 2,000), or what Zalo gives your account |
| `quick-msg update <itemId> [keyword] [title] [--photo path] [--remove-photo]` | Change what you give; the rest stays, its picture too (engine 4.3.0). `--photo` replaces the picture, `--remove-photo` takes it away |
| `quick-msg remove <itemIds...> [-y\|--dry-run]` | Remove. Asks first |
| `quick-msg enable` | Turn quick messages on for the account, as Zalo's switch does (engine 3.0.0). `--json`: `{success, enabled}` |
| `quick-msg disable` | Turn them off |

**6 commands.** From an AI agent: the MCP tool `zalo_quick_message` (engine 3.0.0), with `enable` / `disable`. `profile settings` shows the switch as `quick-messages`.

```bash
zalo-agent quick-msg add "info" "Vui lòng gửi thông tin: Tên, SĐT, Địa chỉ"
```
