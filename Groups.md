# Groups (`group`)

> **From an AI agent:** the MCP tool `zalo_group` covers `group leave` (with `silent`), `info`, `create`, `add-member` and `remove-member`; `zalo_get_group_members` lists members, and `zalo_note` / `zalo_poll` cover notes and polls. See [MCP Server](MCP-Server). Everything else on this page is CLI-only.

| Command | Description |
|---------|-------------|
| `group list [-q text]` | List all groups; `-q/--query` filters by name (case- and accent-insensitive) |
| `group create <name> <memberIds...>` | Create group |
| `group history <groupId> [-n count]` | Recent messages, newest first — only those since this login (see below) |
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
| `group settings <groupId> [flags]` | Change the settings you name; the rest keep their values |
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
| `group leave <groupId> [-s]` | Leave group; `-s/--silent` leaves without the usual notice to ordinary members; the group's owner still sees it (an owner who leaves hands ownership over first, so transfer it beforehand to keep the leave quiet) |
| `group join <link>` | Join via link |
| `group disperse <groupId>` | Disperse group (irreversible!) |
| `group link-preview <link> [-p page]` | A group's details from its invite link, before joining (does not join; `link-info` is your own group's link) |
| `group invite-info <groupId> [--member-page n] [--member-count n]` | A pending invitation: the group, who invited you, when it expires (see `invite-boxes`) |

## Group history

`group history <groupId>` reads Zalo's cloud-message store, as Zalo Web does when a group is opened, and prints the newest messages first (default 20; `-n` for more). **It reaches back only to this login** (measured 2026-09-30): Zalo withholds anything older, and the output then says so — `filtered: true` and `hasMore: false` in `--json`. What is withheld cannot be fetched here: [`zalo-agent sync`](Local-Cache-&-Sync) restores older history from the phone, and `msg history <groupId> -t 1` reads it from the cache. `group history` itself neither reads nor writes the local cache.

## Settings Flags

Each flag has a `--no-` form that turns the setting off.

| Flag | When on |
|------|---------|
| `--block-name` | Members cannot change the group name or avatar |
| `--sign-admin` | Admin messages are highlighted |
| `--msg-history` | New members can read the message history |
| `--join-appr` | Joining needs approval |
| `--lock-post` | Members cannot create notes or reminders |
| `--lock-poll` | Members cannot create polls |
| `--lock-msg` | Members cannot send messages |
| `--lock-view-member` | The full member list is hidden (community only) |
| `--topic-only` | Only the owner and admins can pin messages, notes and polls |

**Only the flags you pass change.** `group settings` reads the group's current settings first and sends everything you did not name back exactly as Zalo reported it, including Zalo's own media-ban fields. A flag already at the requested value is reported instead of sent, and when nothing would change no request is made at all. It refuses, sending nothing, when no flag is given or when the current settings cannot be read.

After a change it **reads the group back** and reports what Zalo actually holds. A setting Zalo changed on its own is listed as a side effect — measured 2026-09-30, turning join approval on also set `addMemberOnly`, and turning it off cleared both — and a requested change that did not stick is a warning and exit 1. `--json` reports `changed`, `unchanged`, `sideEffects` and `notApplied`.

```bash
# Turns these two on; every other setting stays as it is
zalo-agent group settings <groupId> --join-appr --sign-admin
```

> [!WARNING]
> **Before 2.0.0, `group settings` rewrote every setting on every call.** Each toggle you left out
> was sent as **off**, and the request also carried an empty blocked-members list, a real risk to
> a group's block list. On an older version (`zalo-agent --version`), read the current state with
> `group info <groupId>` first and pass every setting you want kept — or upgrade.
