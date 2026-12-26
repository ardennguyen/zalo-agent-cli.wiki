# Groups (`group`)

> **Asks first (engine 3.0.0):** `group leave`, `remove-member`, `remove-admin`, `transfer-owner`, `block-member`, `disable-link`, `disperse`, `note-remove` (engine 4.3.0) and `group settings --no-join-appr`. Each acts only with `-y, --yes`; `--dry-run` previews, and with neither nothing is sent and the command exits 2. See [Confirmation before destructive actions](Home#confirmation-before-destructive-actions).

> **From an AI agent:** every command on this page is an action of the MCP tool `zalo_group`, named after the subcommand with `_` for `-` (from engine 3.0.0 the whole `group` group: admins, owner, blocked members, settings, join requests, invite links and invitations, `disperse`, `avatar`, `members_info`); `zalo_get_group_members` lists members, and `zalo_note` / `zalo_poll` cover notes and polls. See [MCP Server](MCP-Server).

| Command | Description |
|---------|-------------|
| `group list [-q text]` | List all groups; `-q/--query` filters by name (case- and accent-insensitive) |
| `group create <name> <memberIds...>` | Create group. An empty name is refused (`A group name must not be empty`), and your own id is left out of the member list. Whoever could not be added is named, with the reason (engine 4.3.0) |
| `group history <groupId> [-n count]` | Recent messages, newest first — only those since this login (see below) |
| `group info <groupId>` | Group details. A group Zalo answers as disbanded is recorded as gone (see below) |
| `group members <groupId> [--details]` | List members, with the alias you set beside each uid (engine 3.0.0). `--details` adds each one's names, picture and role: owner, admin or member (engine 4.3.0). A disbanded group is recorded as gone |
| `group members-info <userIds...>` | Detailed member info |
| `group add-member <groupId> <userIds...>` | Add members, at most 50 a call (engine 4.4.0). Whoever could not be added is named, with the reason (engine 4.3.0) |
| `group remove-member <groupId> <userIds...> [-y\|--dry-run]` | Remove members. Asks first |
| `group rename <groupId> <name>` | Rename. An empty name is refused |
| `group avatar <groupId> <imagePath>` | Change avatar |
| `group add-admin <groupId> <userIds...>` | Promote to admin |
| `group remove-admin <groupId> <userIds...> [-y\|--dry-run]` | Demote admin. Asks first |
| `group transfer-owner <groupId> <userId> [-y\|--dry-run]` | Transfer ownership. Asks first |
| `group block-member <groupId> <userIds...> [-y\|--dry-run]` | Block members. Asks first |
| `group unblock-member <groupId> <userIds...>` | Unblock members |
| `group blocked <groupId> [-c count] [-p page]` | List blocked: every page unless `-c` or `-p` asks for one |
| `group settings <groupId> [flags] [-y\|--dry-run]` | Change the settings you name; the rest keep their values. Turning join approval off (`--no-join-appr`) asks first |
| `group pending <groupId>` | List pending requests (admin) |
| `group approve <groupId> <userIds...>` | Approve pending (admin) |
| `group reject-member <groupId> <userIds...>` | Reject pending (admin) |
| `group enable-link <groupId>` | Enable invite link |
| `group disable-link <groupId> [-y\|--dry-run]` | Disable invite link. Asks first |
| `group link-info <groupId>` | Get invite link details |
| `group note-create <groupId> <title> [--pin]` | Create note |
| `group note-edit <groupId> <noteId> <title> [--pin]` | Edit note |
| `group note-remove <groupId> <noteId> [-y\|--dry-run]` | Delete a note for everyone in the group. Asks first (engine 4.3.0) |
| `group pin-item <groupId> <itemId> [-k note\|poll\|reminder]` | Pin a note (the default), poll or reminder to the top of the group; for a message use [`msg pin`](Messages#pinning-messages) (engine 4.3.0) |
| `group unpin-item <groupId> <itemId> [-k note\|poll\|reminder]` | Unpin it (engine 4.3.0) |
| `group invite-boxes [-p n]` | List received invitations: every page unless `-p` asks for one (engine 4.3.0) |
| `group join-invite <groupId>` | Accept an invitation. Says whether you are in or an admin still has to approve; `--json`: `{groupId, status}` with `joined` or `waiting_approval` (engine 4.4.0) |
| `group delete-invite <groupIds...> [--block]` | Delete invitations |
| `group invite-to <userId> <groupIds...>` | Invite a user to groups, at most 10 a call (engine 4.4.0) |
| `group upgrade-community <groupId>` | Upgrade to Community |
| `group leave <groupId> [-s] [--new-owner <userId>\|--random-owner] [-y\|--dry-run]` | Leave group: only you leave (`disperse` deletes it for everyone). `-s/--silent` leaves without the usual notice to ordinary members; the group's owner still sees it. **If you own the group and others are still in it, say who owns it next**, as Zalo asks (engine 3.0.0): `--new-owner <userId>` hands it to that member first, then leaves; `--random-owner` leaves and Zalo picks a member. Without either, nothing is sent. Asks first. The group's local history is deleted on success (see below) |
| `group join <link>` | Join via link |
| `group disperse <groupId> [-y\|--dry-run]` | Disband the group: it is deleted for **every member** (irreversible!). **Owner only** (engine 3.0.0: anyone else is refused before anything is sent). Asks first, saying how many other members lose it. The group's local history is deleted on success (see below) |
| `group link-preview <link> [-p, --member-page n]` | A group's details from its invite link, before joining, with every member page unless `-p` names one (does not join; `link-info` is your own group's link) |
| `group invite-info <groupId> [--member-page n] [--member-count n]` | A pending invitation: the group, who invited you, when it expires (see `invite-boxes`); every member page unless `--member-page` names one |

**38 commands.** Member and group lookups go in batches, so a long id list no longer risks an overlong request; avatars come at 160 px, the size Zalo asks for (engine 3.0.0).

## Leaving a group deletes its local history (engine 3.0.0)

When the account **leaves** a group, is **removed** or **blocked** from it, or the group is **disbanded**, the group's local history is deleted at once, as Zalo does: its messages (with their search entries and integrity records; deleted pages are zeroed), reactions, pins and notes, reminders, the cloud index, the conversation state and its downloaded media: the whole folder `media/<threadId>/`, thumbnails and a message's second and later attachments included (engine 3.17.0; in a shared `--media-dir` / `media.downloadDir` root only the files sealed for this account), except a file another conversation points at. Media and export links into it are revoked. **Breaking:** 2.x kept a left group's history and only flagged it.

- **A delete marker stays**, so a phone restore (`sync`), `msg history`, the offline catch-up or a cloud pull never brings the older messages back.
- **`group leave` and `group disperse` act on the local copy on Zalo's success, with no listener running.** They still ask first (`--yes`); their `--json` reply adds `localHistory: {mode, leftAt, purged}` (`purged` is `null` when kept; `error` when this machine has no cache for the account).
- **Being removed, blocked or disbanded is noticed** by a running `listen` / `mcp start`, and by `group info`, `group members` and `sync`'s group fetch: a group listed by Zalo as removed, or answered as gone or not-a-member when asked alone, is recorded as gone.
- **The phone's "Block adding back to this group" option is not available here.** Zalo offers only the silent option when leaving, and so do `group leave` and `zalo_group` `leave`. If you left with that option on the phone, members can bring you back only through the group's invite link; that join is noticed like any other and the group's history starts again from the join.
- Each exit is a **`group_gone`** event (`reason`: `leave`, `removed`, `blocked` or `disbanded`; `leftAt`; `mode`; purged counts, ids only) to `listen`'s output, JSONL and webhook and to the MCP webhook and live buffer. It replaces 2.x's `thread_gone`. See [Listener](Listener).
- While a group is gone, its later group events are ignored until a join that names the account (Zalo's own rule), so a late or replayed notice cannot bring it back. Sends to it are refused with the reason (see [Messages](Messages)).

**`groups.onLeave: "keep"`** keeps the history instead: the group stays readable and is listed flagged (`gone: true`, `leftAt`, `goneReason`) in `conv recent` (`[gone: <reason>]`), `zalo_list_conversations`, `zalo_list_threads` and `zalo_search_threads`, and sends to it are refused. Set it in `storage.json` (`groups.onLeave`, or `accounts.<ownId>.groups.onLeave` for one account), in `ZALO_GROUPS_ON_LEAVE` (or `ZALO_GROUPS_ON_LEAVE_<ownId>`), or in the runtime policy (live; tenant < user < account; read at each exit, see [Policy & Quotas](Policy-&-Quotas)). The default is `purge`. Switching keep → purge purges the kept groups on the next quota/retention pass (or `fleet purge`); switching purge → keep changes later exits only: purged history never comes back.

```bash
zalo-agent group leave <groupId> --dry-run        # what would happen, nothing sent
zalo-agent --json group leave <groupId> --yes     # leaves; localHistory says what was removed here
```

## Group history

`group history <groupId>` reads Zalo's cloud-message store, as Zalo does when a group is opened, and prints the newest messages first (every message the store serves; `-n` caps the count; engine 3.0.0). **It reaches back only to this login**: Zalo withholds anything older, and the output then says so — `filtered: true` and `hasMore: false` in `--json`. What is withheld cannot be fetched here: [`zalo-agent sync`](Local-Cache-&-Sync) restores older history from the phone, and `msg history <groupId> -t 1` reads it from the cache. `group history` itself neither reads nor writes the local cache. Each message names its sender alias first (engine 3.0.0).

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

After a change it **reads the group back** and reports what Zalo actually holds. A setting Zalo changed on its own is listed as a side effect (turning join approval on also sets `addMemberOnly`, and turning it off clears both), and a requested change that did not stick is a warning and exit 1, with `--json` leading with `error`. `--json` reports `changed`, `unchanged`, `sideEffects` and `notApplied`.

```bash
# Turns these two on; every other setting stays as it is
zalo-agent group settings <groupId> --join-appr --sign-admin
```

## Ids per account (engine 3.5.1)

Every `group` command that takes a group or a person refuses an id this account has never seen (`UNKNOWN_TO_ACCOUNT`, exit `1`; `--allow-unknown` skips it), as `msg send` does ([[Messages]]). A member of one of the account's groups counts as known even if they never wrote: every group read (`group members`, `group info`, `group list`, `conv recent`, a sync) and every group event records the members it names. For a member a command names (`remove-member`, `add-admin`, `remove-admin`, `transfer-owner`, `block-member`, `leave --new-owner`), the group's own member list is read on a miss; a list Zalo answers short of its own count refuses nothing. Only the group is checked for `unblock-member`, `approve` and `reject-member`; the ids of an invitation or a link (`join`, `join-invite`, `invite-info`, `delete-invite`, `link-preview`) are not checked.

## Notes

- **Versions before 2.0.0** sent every `group settings` toggle you left out as **off**, together with an empty blocked-members list. On such a version (`zalo-agent --version`), read the current state with `group info <groupId>` first and pass every setting you want kept, or upgrade.
