# Groups (`group`)

| Command | Description |
|---------|-------------|
| `group list [-q text]` | List all groups; `-q/--query` filters by name (case- and accent-insensitive) |
| `group create <name> <memberIds...>` | Create group |
| `group history <groupId> [-n count]` | Get chat history |
| `group info <groupId>` | Group details |
| `group members <groupId>` | List members |
| `group members-info <userIds...>` | Detailed member info |
| `group add-member <groupId> <userIds...>` | Add members |
| `group remove-member <groupId> <userIds...>` | Remove members |
| `group rename <groupId> <name>` | Rename |
| `group avatar <groupId> <imagePath>` | Change avatar |
| `group add-admin <groupId> <userIds...>` | Promote to admin |
| `group remove-admin <groupId> <userIds...>` | Demote admin |
| `group transfer-owner <groupId> <userId>` | Transfer ownership |
| `group block-member <groupId> <userIds...>` | Block members |
| `group unblock-member <groupId> <userIds...>` | Unblock members |
| `group blocked <groupId> [-c count] [-p page]` | List blocked |
| `group settings <groupId> [flags]` | Update settings |
| `group pending <groupId>` | List pending requests (admin) |
| `group approve <groupId> <userIds...>` | Approve pending (admin) |
| `group reject-member <groupId> <userIds...>` | Reject pending (admin) |
| `group enable-link <groupId>` | Enable invite link |
| `group disable-link <groupId>` | Disable invite link |
| `group link-info <groupId>` | Get invite link details |
| `group note-create <groupId> <title> [--pin]` | Create note |
| `group note-edit <groupId> <noteId> <title> [--pin]` | Edit note |
| `group invite-boxes` | List received invitations |
| `group join-invite <groupId>` | Accept invitation |
| `group delete-invite <groupIds...> [--block]` | Delete invitations |
| `group invite-to <userId> <groupIds...>` | Invite user to groups |
| `group upgrade-community <groupId>` | Upgrade to Community |
| `group leave <groupId>` | Leave group |
| `group join <link>` | Join via link |
| `group disperse <groupId>` | Disperse group (irreversible!) |

## Settings Flags

`--block-name`, `--sign-admin`, `--msg-history`, `--join-appr`, `--lock-post`, `--lock-poll`, `--lock-msg`, `--lock-view-member`

Prefix with `--no-` to disable (e.g. `--no-join-appr`).

```bash
# Require approval + highlight admin messages
zalo-agent group settings <groupId> --join-appr --sign-admin
```
