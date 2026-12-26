# Profile (`profile`)

> **Asks first (engine 3.0.0):** `profile delete-avatar`. Each acts only with `-y, --yes`; `--dry-run` previews, and with neither nothing is sent and the command exits 2. See [Confirmation before destructive actions](Home#confirmation-before-destructive-actions).

> **From an AI agent:** every command on this page is an action of the MCP tool `zalo_profile` (engine 3.0.0), named after the subcommand with `_` for `-`. `zalo_profile` also has `usage` (this machine's storage, as [`db usage`](Database)) and `presence_resume` (see [Presence](Presence)). See [MCP Server](MCP-Server).

**14 commands.**

| Command | Description |
|---------|-------------|
| `profile me` | Show your profile |
| `profile avatar <imagePath>` | Change avatar (uploaded at 160 px, the size Zalo uses) |
| `profile bio [text]` | View or update bio; an update is read back and a mismatch reported |
| `profile update [-n name] [-d YYYY-MM-DD] [-g 0\|1]` | Update name, birthday, gender (at least one; the others keep their current values, a business account's details too). When your profile says no birthday or no gender, the command asks for it instead of making one up (engine 4.3.0) |
| `profile avatars [-c count] [-p page]` | List avatar gallery: every page unless `-c` or `-p` asks for one (an empty gallery gives empty lists with `--json`) |
| `profile full-avatar <friendId>` | Get full-size avatar URL |
| `profile avatar-url <friendIds...>` | Get avatar URLs (160 px, as Zalo asks) |
| `profile delete-avatar <photoIds...> [-y\|--dry-run]` | Delete avatar(s) from your gallery. Asks first |
| `profile reuse-avatar <photoId>` | Reuse previous avatar |
| `profile settings` | View privacy settings, plus read-only ones (engine 3.0.0, see below) |
| `profile set <setting> <value>` | Update a privacy setting |
| `profile active <on\|off>` | Set this session's presence, active or away, as Zalo does when its window gains or loses focus. This is **not** the online-status privacy setting: to hide your online status from others, use `profile set online-status 0` |
| `profile lang <vi\|en>` | Set the account language |
| `profile lost-focus` | Tell Zalo this client moved to the background (what Zalo sends when its window loses focus) |

## Privacy Settings

| Setting | Values |
|---------|--------|
| `online-status` | 0=hidden, 1=visible |
| `seen-status` | 0=hidden, 1=visible (hidden: senders do not see "Seen" when you read) |
| `birthday` | 0=hidden, 1=full, 2=partial (day/month) |
| `receive-msg` | 1=everyone, 2=friends only |
| `accept-call` | 2=friends, 3=everyone, 4=friends+contacted |
| `add-by-phone` | 0=disabled, 1=enabled |
| `add-by-qr` | 0=disabled, 1=enabled |
| `add-by-group` | 0=disabled, 1=enabled |
| `add-by-card` | 0=disabled, 1=enabled — found through a shared contact card (engine 3.0.0) |
| `recommend` | 0=disabled, 1=enabled |
| `focused-tabs` | 0=off (one list), 1=on (Focused and Other tabs), written the way Zalo writes it (engine 3.0.0) |

```bash
zalo-agent profile set online-status 0
zalo-agent profile set focused-tabs 1
```

`profile settings` (engine 3.0.0) shows these 11 settings and, read-only, whether strangers' messages show directly, two-factor authentication and quick messages (switched with [`quick-msg enable|disable`](Quick-Messages)). **Breaking:** `--json` is now `{settings, readOnly, other}` (it was Zalo's raw answer); `other` holds every key Zalo sent that is not mapped. `zalo_profile` `settings` answers the same JSON.

When your own online status is hidden, [`friend last-online`](Friends#last-online-engine-300) answers `hiddenBy: "you"` without asking Zalo, as Zalo does. Settings changed on another device reach a running `listen` as `settings_changed` with `--events settings`.
