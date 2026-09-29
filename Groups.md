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

> [!WARNING]
> **`group settings` rewrites every setting on every call — pass all the flags you want kept.**
> There is no "leave this one alone". `src/commands/group.js` resolves each of the eight toggles
> with `?? false`, so any flag you omit is sent as **off**. The example below would switch the
> other six settings off, not just set the two named.
>
> It is worse than that below the CLI: zca-js's `updateGroupSettings` also hard-codes
> `blocked_members: []`, `bannFeature: 0`, `dirtyMedia: 0`, `banDuration: 0` and zeroes
> `setTopicOnly` on every call. Sending an empty blocked-members list on a group that has blocked
> members is a real risk to that list — whether Zalo's server treats it as "clear the list" or
> ignores it has not been confirmed, so treat the command as unsafe on any group whose block list
> matters until it is.
>
> Until this is fixed, read the current state with `group info <groupId>` first and pass every
> setting you want to preserve explicitly.
>
> **Fixed in the next release.** `group settings` now reads the group's current settings and
> changes only the flags you pass, sending the rest back as Zalo reported them (merged to
> `v2.0-dev` as `9ff976f`, not yet published). Everything above still applies to the released
> version — check `zalo-agent --version` against the release notes before trusting it.

Because omitting a flag already sends `false`, `--no-join-appr` produces a payload identical to
passing nothing at all. The `--no-` forms exist for readability, not to express a third state.

```bash
# Sets these two ON and the other six OFF — this is the full-rewrite behavior described above
zalo-agent group settings <groupId> --join-appr --sign-admin
```
