# Friends (`friend`)

> **Asks first (engine 3.0.0):** `friend remove`, `block`, `reject` and `undo-request`. Each acts only with `-y, --yes`; `--dry-run` previews, and with neither nothing is sent and the command exits 2. See [Confirmation before destructive actions](Home#confirmation-before-destructive-actions).

> **From an AI agent:** every command on this page is an action of the MCP tool `zalo_friend`, named after the subcommand with `_` for `-` (status, requests, the friend list and nicknames; from engine 3.0.0 also `online`, `close`, `last_online`, `remove`, `block`, `unblock`, `block_feed`, `find_phones`, `qr`, `common_groups` and `biz`; from engine 4.3.0 `blocked` and `suggestions`). See [MCP Server](MCP-Server).

**27 commands.**

| Command | Description |
|---------|-------------|
| `friend list` | List all friends, most recent interaction first. An empty list prints `[]` with `--json` |
| `friend search <name>` | Search friends by display name, Zalo name or the alias you gave them (get thread_id). A match through an alias carries an `alias` field |
| `friend online` | List online friends, moving on to the next profile host after an HTTP error (engine 3.0.0). When Zalo does not answer, the command says so and points at `last-online` and `listen --events online` |
| `friend find <query>` | Find by phone or ID (not limited to friends). A leading `0` in a phone number becomes `84` whatever the session language (engine 3.0.0); a search refused for Zalo's search limit says so |
| `friend info <userId>` | Get user profile, with the **mutual groups** (count and names, as Zalo shows them; friends and strangers alike; groups in hidden chats left out; engine 3.0.0) |
| `friend add <userId> [-m msg] [--source where] [--group groupId]` | Send friend request. `--source` says where you met them: `chat` (the default), `group`, `card`, `phone`, `phonebook`, `username`, `qr` or `suggestion`; `--group` names the group (engine 4.3.0). Someone who had already asked you becomes a friend at once, and `--json` says `nowFriends: true` |
| `friend accept <userId>` | Accept request |
| `friend remove <userId> [-y\|--dry-run]` | Remove friend. Asks first |
| `friend block <userId> [-y\|--dry-run]` | Block user. Asks first |
| `friend unblock <userId>` | Unblock user |
| `friend blocked [--details]` | List the people you blocked; `--details` adds their picture (engine 4.3.0) |
| `friend last-online <userId> [--ask-anyway] [--cached] [--oa]` | When a user was last online, as Zalo reads it (engine 3.0.0, see below) |
| `friend find-username <username>` | Find by Zalo username |
| `friend alias <friendId> <alias>` | Set nickname |
| `friend alias-list [-c count] [-p page]` | List all aliases: every page, read to its real end, unless `-c` or `-p` asks for one page (100 a page) |
| `friend alias-remove <friendId>` | Remove alias |
| `friend reject <userId> [-y\|--dry-run]` | Reject friend request. Asks first |
| `friend undo-request <userId> [-y\|--dry-run]` | Cancel a request you sent. Past Zalo's limit on taking requests back it says to try again in 24 hours. Asks first |
| `friend sent-requests` | List sent requests still pending; `No sent friend requests` (`{}` with `--json`) when none are open. `--json` gives each one's `source`: where the request came from (engine 4.3.0) |
| `friend request-status <userId>` | Check request status |
| `friend close` | List close friends. Retired by Zalo (it answers 404), and the command says so |
| `friend recommendations` | Friend recommendations & received requests, with `source` in `--json` (engine 4.3.0) |
| `friend find-phones <phones...>` | Find users by phone numbers, at most 30 a call (engine 4.4.0) |
| `friend qr <userIds...>` | QR code image URL of one or more users (see Notes) |
| `friend common-groups <friendIds...>` | Groups you share with each user: a count and each group's name (engine 3.0.0; hidden-chat groups left out) |
| `friend biz <friendId>` | A user's business account details (category, address, website, email) |
| `friend block-feed <userId> [--unblock]` | Stop a user from seeing **your** posts; `--unblock` lets them again. Their posts stay in your feed (this page said the opposite before engine 4.3.0; the command itself did not change) |

## Names: alias first (engine 3.0.0)

Every output names a person by **the alias the account owner set for them**, as Zalo does, then **their contact name** (engine 3.4.2), then their Zalo name, then their display name, then the uid. This covers `listen` lines, JSONL and webhooks, the MCP buffer and every `zalo_*` reply, `msg history` / `msg search`, `conv` lists, `friend` and `group` commands, mentions, quoted messages (`replyTo`), reactions, typing and group events.

- **The contact name** (engine 3.4.2) is the profile's `displayName` when it differs from its `zaloName`: the name the account knows the person by (with no alias, typically the name the owner's phone contacts give them), which is the name Zalo shows the owner. Friend lists and profile reads keep these names in the account's database (`user_contact_names`), so a message from that friend, a mention or a member list names them the same way without a request, and a stored 1-1 title follows a contact name that changed. A `displayName` equal to the alias is never taken as a contact name.
- The existing name field carries that value (`senderName`, `dName`, `displayName`, `dpn`, `inviterName`); **`senderAlias` / `alias`** (the alias or `null`) and **`senderZaloName` / `zaloName`** (the name before the alias; on a message, the name it carried) are added beside it.
- **Changed meaning:** `senderName` used to be the name a message carried. That name is now `senderZaloName`; `senderName` is alias first.
- A 1-1 conversation is titled by the alias when shown; a group's title never is. Stored messages are not rewritten.
- **Alias changes reach a running daemon within seconds.** `listen` and `mcp start` read the alias list at start, again right after Zalo's `alias` notice (an alias set, changed or removed on any device; `listen` emits `alias_change`) and every 30 minutes. They keep the snapshot in the cache for one-shot commands (`msg search`, `conv recent`, mentions) and retitle the 1-1s whose alias changed. A direct message no longer costs a full alias-list read.
- When the account's own name changes on another device, the daemon rereads it (`profile_change`).

`friend alias` and `friend alias-remove` take effect at once in a running daemon's replies; over MCP, `zalo_friend` `alias` (an empty `alias` removes it) and `alias_list` do the same.

## Last online (engine 3.0.0)

`friend last-online` follows Zalo's own rules:

| Case | Answer |
|------|--------|
| Your own online status is hidden (`profile set online-status 0`) | Zalo shows no one's and asks nothing; so does this: `hiddenBy: "you"`. `--ask-anyway` asks Zalo regardless |
| The user hides theirs | `hiddenBy: "them"` |
| An Official Account | Asked as one (the profile is read first; `--oa` skips that lookup) |
| `--cached` | Sends nothing: answers from the last-online times a running `listen` or `mcp start` keeps from Zalo's presence pushes |

`--json`: `{userId, lastOnline, hiddenBy, …}` (Zalo's raw answer is under `data`); `zalo_friend` `last_online` takes `askAnyway`, `cached` and `isOA` and answers the same JSON.

## Ids per account (engine 3.5.0)

Zalo gives the same person a different user id on each account, so a command that takes a person or a conversation refuses an id this account has never seen, after login and before anything is sent: it exits `1` with `UNKNOWN_TO_ACCOUNT: …` (with `--json`: `{"error", "code": "UNKNOWN_TO_ACCOUNT", "unknownIds"}`), and says how to find the person on this account. Known means a friend, a stored conversation, a cached message's author, the contact book or aliases, one of the account's groups or a member of one (every group read and group event records them, engine 3.5.1), or an id this account just handed out (`friend find`, `friend find-username`, `friend find-phones`, `friend sent-requests`). So `friend find 0901234567` followed by `msg send <the id it printed> "…"` works. `--allow-unknown` skips the check. Checked here: `friend info`, `add`, `remove`, `block`, `unblock`, `last-online`, `alias`, `alias-remove`, `undo-request`, `request-status`, `qr`, `common-groups`, `biz`, `block-feed` (`accept` and `reject` answer a request Zalo delivered, and are not checked).

## Examples

```bash
# Find someone by phone
zalo-agent friend find 0901234567

# Set a nickname: every output names them by it from now on
zalo-agent friend alias <friendId> "Boss"

# Check who sent you requests
zalo-agent friend recommendations

# Remove a friend (asks first)
zalo-agent friend remove <userId> --dry-run
zalo-agent friend remove <userId> --yes
```

## Notes

- `friend qr` returns a QR for your own id; Zalo may return none for another user.
- `friend online` and `friend close` depend on Zalo endpoints that can answer 404; both commands say so when that happens.
