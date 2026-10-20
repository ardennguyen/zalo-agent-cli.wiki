# Profile (`profile`)

| Command | Description |
|---------|-------------|
| `profile me` | Show your profile |
| `profile avatar <imagePath>` | Change avatar |
| `profile bio [text]` | View or update bio |
| `profile update [-n name] [-d YYYY-MM-DD] [-g 0\|1]` | Update name, birthday, gender |
| `profile avatars [-c count] [-p page]` | List avatar gallery |
| `profile full-avatar <friendId>` | Get full-size avatar URL |
| `profile avatar-url <friendIds...>` | Get avatar URLs |
| `profile delete-avatar <photoIds...>` | Delete avatar(s) |
| `profile reuse-avatar <photoId>` | Reuse previous avatar |
| `profile settings` | View privacy settings |
| `profile set <setting> <value>` | Update a privacy setting |
| `profile active <on\|off>` | Turn your online (active) status on or off |
| `profile lang <vi\|en>` | Set the account language |
| `profile lost-focus` | Tell Zalo this client moved to the background (what Zalo Web sends when its tab loses focus) |

## Privacy Settings

| Setting | Values |
|---------|--------|
| `online-status` | 0=hidden, 1=visible |
| `seen-status` | 0=hidden, 1=visible |
| `birthday` | 0=hidden, 1=full, 2=partial |
| `receive-msg` | 1=everyone, 2=friends only |
| `accept-call` | 2=friends, 3=everyone, 4=friends+contacted |
| `add-by-phone` | 0=disabled, 1=enabled |
| `add-by-qr` | 0=disabled, 1=enabled |
| `add-by-group` | 0=disabled, 1=enabled |
| `recommend` | 0=disabled, 1=enabled |

```bash
zalo-agent profile set online-status 0
```
