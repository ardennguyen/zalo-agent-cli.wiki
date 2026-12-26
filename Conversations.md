# Conversations (`conv`)

> **Asks first (engine 3.0.0):** `conv delete`, `hidden-pin-reset`, `unhide` and `forget`. Each acts only with `-y, --yes`; `--dry-run` previews, and with neither nothing is sent and the command exits 2. See [Confirmation before destructive actions](Home#confirmation-before-destructive-actions).

> **From an AI agent:** these commands, with `msg typing`, `msg seen` and `msg report`, are actions of the MCP tool `zalo_conversation` (engine 3.0.0), named after the subcommand with `_` for `-`. See [MCP Server](MCP-Server).

**22 commands.**

| Command | Description |
|---------|-------------|
| `conv recent [-n limit] [--friends-only] [--groups-only] [--state] [--include-hidden] [--pin-stdin]` | List recent conversations: every cached one unless `-n` caps it (per type), with a READ column — see below. `--state` adds what is set on each one (engine 4.3.0). Hidden chats are left out unless `--include-hidden` |
| `conv pinned` | List pinned, in both tabs (hidden chats left out). With `--json`, those of the Other tab are also in `otherTabConvs` (engine 4.3.0) |
| `conv pin <threadId> [-t 0\|1]` | Pin a conversation to the top of its tab: an archived one is pinned in the Other tab. A tab that is full (5, or what the account allows) is refused and nothing is sent (engine 4.3.0) |
| `conv unpin <threadId> [-t 0\|1]` | Unpin |
| `conv archived [--include-hidden] [--pin-stdin]` | List archived (`{"items": []}` when empty). Hidden chats are left out unless `--include-hidden` |
| `conv archive <threadId> [-t 0\|1]` | Move a conversation to Zalo's Other tab ("Khác"). `--json` says `needSync` when the list had changed on another device, and `archived` as the list then reads (engine 4.3.0; it was `needResync`) |
| `conv unarchive <threadId> [-t 0\|1]` | Move it back to Focused ("Ưu tiên") |
| `conv mute <threadId> [-t 0\|1] [-d time]` | Mute: `1h`, `4h`, `8am` (until the next 8:00; the three from engine 4.3.0), a number of seconds, or `-1` until you unmute (the default) |
| `conv unmute <threadId> [-t 0\|1]` | Unmute |
| `conv read <threadId> [-t 0\|1] [--read] [--mark-only]` | Needs `--read` (engine 3.8.0). Mark as read, as Zalo's "Mark as read" does — see below |
| `conv unread <threadId> [-t 0\|1]` | Mark as unread, at the newest cached message, as Zalo does |
| `conv hidden [--pin-stdin]` | List hidden conversations (asks for the PIN) — see below |
| `conv hide <threadIds...> [-t 0\|1]` | Hide conversation(s). Refused when no PIN is set |
| `conv unhide <threadIds...> [-t 0\|1] [--pin-stdin] [-y\|--dry-run]` | Unhide conversation(s). Asks for the PIN, and asks first |
| `conv hidden-pin [--pin-stdin]` | Set or change the 4-digit PIN for hidden conversations. Takes no PIN argument |
| `conv hidden-pin-reset [-y\|--dry-run]` | Remove the PIN **and delete every hidden conversation's history**, as Zalo does. Asks first |
| `conv block-sharing <threadId> <on\|off> [-t 0\|1]` | Stop (or allow) a conversation's messages being forwarded or saved. Needs zBusiness Max (see [Known limits](#known-limits)) |
| `conv auto-delete-status` | View auto-delete settings |
| `conv auto-delete <threadId> <ttl> [-t 0\|1]` | Set auto-delete |
| `conv delete <threadId> [-t 0\|1] [--owner-id id] [--cli-msg-id id] [--global-msg-id id] [-y\|--dry-run]` | Delete the conversation's history for this account at Zalo — see below. Asks first |
| `conv forget [threadId] [--orphans] [--dry-run] [-y]` | Delete this machine's local copy of a conversation — see below. Asks first |
| `conv muted [--include-hidden] [--pin-stdin]` | List the conversations and groups you have muted (`{"chatEntries": [], "groupChatEntries": []}` when empty). Each says until when (`mutedUntil`) and, where set, whether mentions and reminders are silent too (`mentionsMuted`, `remindersMuted`; engine 4.3.0). Hidden chats are left out unless `--include-hidden` |

A thread type other than 0 or 1 is refused before anything is sent (`Thread type is invalid`) by `mute`, `unmute`, `unread`, `hide`, `unhide`, `auto-delete` and `delete`.

## How far you have read (`conv recent`)

From the local cache, `conv recent` shows how far **the account itself** has read each conversation on Zalo, on any device — the phone, a browser or the desktop app, `conv read` — as the [listener](Listener) (`listen` or `mcp start`) last heard it:

| READ | Meaning |
|------|---------|
| `read` | No cached message from others after the newest one read |
| `3 unread` | Three cached messages from others came after it |
| `marked unread` | Marked unread by hand |
| `3 unread, marked` | Both |
| `-` | Nothing heard yet for this conversation |

With `--json`, each conversation carries `readState: {lastReadMsgId, lastReadAt, unreadAfter, markedUnread}`, or `null`. `unreadAfter` counts only **cached** messages, so it is a floor. When the cache is empty, `conv recent` falls back to a live list from Zalo, which has no read state.

A 1-1 is titled by the alias you set for the person (engine 3.0.0, see [Friends](Friends#names-alias-first-engine-300)). A group the account left, was removed or blocked from, or that was disbanded is left out once its history was purged; kept (`groups.onLeave: "keep"`), it is listed with `[gone: <reason>]` and, with `--json`, `gone: true, leftAt, goneReason` (see [Groups](Groups#leaving-a-group-deletes-its-local-history-engine-300)).

### What is set on each conversation (`--state`, engine 4.3.0)

`conv recent --state` adds, from the cache, what the owner set on each conversation. With `--json`:

| Field | Meaning |
|-------|---------|
| `archived` | In the Other tab |
| `mutedUntil` | Epoch ms; `-1` until unmuted, `null` not muted |
| `labels` | `[{id, name, color, emoji}]` |
| `markedUnread` | Marked unread by hand |
| `autoDeleteTtl` | Auto-delete time in ms, `0` off |
| `mention` | `{msgId, kind}`: the newest unread message that names the account (`me`) or everyone (`all`) |

A running `listen` or `mcp start` reads these lists after it connects (at most every 10 minutes) and follows changes made on other devices. A field whose list was never read is left out, so "missing" means "not known", not "off".

## Marking read (engine 3.0.0)

**Needs `--read` (engine 3.8.0).** A read mark on Zalo is asked for, never a side effect: the account owner keeps track of what he has not read on his phone and computers. Without `--read` (with `--mark-only` too) nothing is sent, the chat stays unread, and the command says so and exits 0 (`--json`: `{success: true, threadId, threadType, markedRead: false, leftUnread: true, note}`). A script that marks chats read adds `--read`. Over MCP, `zalo_conversation` `read` and `seen` still mark when called, and their reply adds `readMarks` and `readMarksSource` (the policy key `readMarks`, see [Configuration](Configuration)).

`conv read --read` marks a conversation read as Zalo's **"Mark as read"** does (opening a chat in Zalo does the same):

1. One **seen** receipt naming every cached incoming message after your read position (the newest 50, oldest first). End-to-end encrypted messages are left out and counted, and so are messages restored by sync under an encrypted sender id.
2. A **reaction-seen** receipt when someone's reaction in the conversation is unread.
3. The **manual unread mark** removed, only when it is set (or not known to be clear).

**The sender sees "Seen"** unless your seen status is hidden: there is no "red dot only" read. To read without the sender seeing it, turn your seen status off first (`profile set seen-status 0`). `--mark-only` removes only the manual unread mark: the red dot goes, Zalo's real unread count stays, and nothing is marked seen.

It is refused (exit 1) when no incoming message of the conversation is cached and no read position is known. When the unread mark or the seen receipt fails, `--json` leads with `error` and the command exits 1.

`--json` (the same reply as `zalo_conversation` `read`):

```
{success, threadId, threadType, markOnly,
 seen: {sent, msgIds, watermark, skipped: {e2ee, noisedSender}, guessed, refused?, error?} | null,
 reactions: {unreadId, sent, error?} | null,
 unreadMark: {wasSet, removed, error?},
 senderReceipt: "visible" | "hidden" | null, note, error?}
```

**Breaking (3.0):** the reply was `seen.ok` / `seen.msgId` in the CLI and `seenMsgId` / `unreadMarkCleared` over MCP. Seen receipts are sent only by `conv read` and [`msg seen`](Messages#typing-and-seen-engine-300) (which marks chosen messages seen without touching the unread mark), never automatically by the listener.

## Hidden chats and the PIN (engine 3.0.0)

Hidden chats stay hidden, as in Zalo. A hidden conversation is left out of `conv recent`, `pinned`, `archived` and `muted`, `msg search`, `msg history`, `read run`, `listen` output, webhooks and every MCP list, search, history, buffer and wait, unless it is unlocked. The list is kept current from the hidden-chat notices of your other devices. `db query` and `db export` leave them out too (see [Database](Database)).

- **The PIN is never a command-line argument**, never printed, stored or logged. Commands that need it ask at a prompt that does not echo, or read it from standard input with `--pin-stdin`. Without a terminal and without `--pin-stdin` they print `{"error", "pinRequired": true, "retryWith": "--pin-stdin"}` and exit 2.
- `--include-hidden` shows hidden chats for that one command (`conv recent`, `archived`, `muted`, `msg history`, `read run`, `listen`), after the PIN.
- **Lockout:** six wrong PINs start a growing back-off (30 s, doubling, at most an hour), kept per account (counts and times only).
- `conv hidden` asks for the PIN first, as Zalo does. With no PIN set it answers `{count, hasPin: false, threads: []}` without asking; with one set, the PIN is checked even when nothing is hidden (a wrong one exits 1 and counts toward the lockout). `--json`: `{count, hasPin, threads: [{threadId, threadType, name}]}`.
- `conv hide` needs a PIN set; `conv unhide` asks for it.
- `conv hidden-pin` asks for the current PIN (when one is set), then the new one twice; `--pin-stdin` reads the same answers one per line. **Breaking:** the 2.x form `conv hidden-pin 1234` is refused, because the PIN would sit in the shell history.
- **`conv hidden-pin-reset` deletes the hidden conversations** (breaking in 3.0): removing the PIN does what Zalo does on the device that asks: every hidden conversation's history is deleted for this account, each deletion reported. `--json`: `{success, reset, deleted, conversations: [...]}`.

```bash
zalo-agent conv recent --include-hidden                 # asks for the PIN
printf '%s\n' "$PIN" | zalo-agent conv hidden --pin-stdin
```

Over MCP the PIN is typed by the owner on a one-time secure page, never sent through the agent; see [MCP Server](MCP-Server).

## Deleting a conversation (`conv delete`)

`conv delete` deletes the conversation's history for this account at Zalo, backwards from an anchor message: Zalo's delete works from the newest message it is told about, not from a thread id alone. Without the ids the anchor is the newest cached message of the thread that carries a `cliMsgId`; when none does, it refuses and says to run `msg history -t <n> <threadId>` first or pass `--owner-id` (the anchor's sender), `--cli-msg-id` and `--global-msg-id` (its `msgId`). The local rows stay, and the thread is flagged so `conv forget --orphans` finds them.

## Forgetting the local copy (`conv forget`)

`conv forget <threadId>` deletes **this machine's** copy of a conversation: its messages, reactions, board items, reminders, cloud index and downloaded media. **Zalo is never contacted** — nothing is deleted on the server or on any other device. `--orphans` forgets every conversation the account no longer has — a dispersed group, a deleted chat, a group you left or were removed from — instead of a named one, and `--dry-run` reports what would go without removing it. It asks first (`--yes`). The media goes whole (engine 3.16.0): every file of the conversation's folder `media/<threadId>/`, thumbnails included, the folder itself and its name in `_conversations.json`; a file another conversation still uses stays. The rows go first, then the files, so an interrupted forget never leaves a message pointing at a deleted file; forgetting the same conversation again removes what was left. The reply counts `messages`, `files` and `bytes`. Deleting one message still removes only that message's own file. From engine 3.0.0 a group the account leaves is purged by itself (see [Groups](Groups#leaving-a-group-deletes-its-local-history-engine-300)).

## Auto-Delete TTL Values

| Value | Duration |
|-------|----------|
| `off` | Disabled |
| `1h` | 1 hour (engine 4.3.0) |
| `1d` | 1 day |
| `7d` | 7 days |
| `14d` | 14 days |

```bash
zalo-agent conv auto-delete <threadId> 7d
```

A message the engine sends carries the conversation's time too (engine 4.3.0, see [Messages](Messages)). When the other person's Zalo is too old for auto-delete, the command says so and nothing changes.

## Ids per account (engine 3.5.1)

`conv pin`, `unpin`, `archive`, `unarchive`, `mute`, `unmute`, `read`, `unread`, `hide`, `unhide`, `block-sharing`, `auto-delete` and `delete` refuse a conversation id this account has never seen (`UNKNOWN_TO_ACCOUNT`, exit `1`; `--allow-unknown` skips it), as `msg send` does ([[Messages]]). `conv forget` is not checked: it asks Zalo nothing.

## Known limits

- `conv block-sharing` has not yet been confirmed to succeed against Zalo, even on a zBusiness Max account. `read run blocksharing-list` lists the conversations that have it on.
- The reaction-seen receipt that `conv read` sends has not yet been confirmed to clear the reaction badge on other devices.
