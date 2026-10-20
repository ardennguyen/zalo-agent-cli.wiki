# Conversations (`conv`)

| Command | Description |
|---------|-------------|
| `conv recent [-n limit] [--friends-only] [--groups-only]` | List recent conversations (`-n` is per type), with a READ column — see below |
| `conv pinned` | List pinned |
| `conv pin <threadId> [-t 0\|1]` | Pin a conversation to the top of the list |
| `conv unpin <threadId> [-t 0\|1]` | Unpin |
| `conv archived` | List archived |
| `conv archive <threadId> [-t 0\|1]` | Move a conversation to Zalo's Other tab ("Khác") |
| `conv unarchive <threadId> [-t 0\|1]` | Move it back to Focused ("Ưu tiên") |
| `conv mute <threadId> [-t 0\|1] [-d secs]` | Mute (-1 = forever) |
| `conv unmute <threadId> [-t 0\|1]` | Unmute |
| `conv read <threadId> [-t 0\|1]` | Mark as read, as Zalo Web does — see below |
| `conv unread <threadId> [-t 0\|1]` | Mark as unread |
| `conv hidden` | List hidden conversations |
| `conv hide <threadIds...> [-t 0\|1]` | Hide conversation(s) |
| `conv unhide <threadIds...> [-t 0\|1]` | Unhide conversation(s) |
| `conv hidden-pin <pin>` | Set PIN for hidden convs (4 digits) |
| `conv hidden-pin-reset` | Reset hidden convs PIN |
| `conv auto-delete-status` | View auto-delete settings |
| `conv auto-delete <threadId> <ttl> [-t 0\|1]` | Set auto-delete |
| `conv delete <threadId> [-t 0\|1]` | Delete conversation |
| `conv forget [threadId] [--orphans] [--dry-run]` | Delete this machine's local copy of a conversation — see below |
| `conv muted` | List the conversations and groups you have muted |

## How far you have read (`conv recent`)

From the local cache, `conv recent` shows how far **the account itself** has read each conversation on Zalo, on any device — the phone, Zalo Web, `conv read` — as the [listener](Listener) (`listen` or `mcp start`) last heard it:

| READ | Meaning |
|------|---------|
| `read` | No cached message from others after the newest one read |
| `3 unread` | Three cached messages from others came after it |
| `marked unread` | Marked unread by hand |
| `3 unread, marked` | Both |
| `-` | Nothing heard yet for this conversation |

With `--json`, each conversation carries `readState: {lastReadMsgId, lastReadAt, unreadAfter, markedUnread}`, or `null`. `unreadAfter` counts only **cached** messages, so it is a floor. When the cache is empty, `conv recent` falls back to a live list from Zalo, which has no read state.

## Marking read (`conv read`)

`conv read` marks a conversation read the two ways Zalo Web does: it clears the manual unread mark (undoing `conv unread`), and it sends a **seen** receipt for the newest cached incoming message it can identify. The seen receipt is refused (exit 1) when the newest 50 cached rows hold no incoming message it can use; the unread mark has been cleared by then. `--json` reports the two parts separately.

This is the only command that sends a seen receipt — the listener never does.

## Forgetting the local copy (`conv forget`)

`conv forget <threadId>` deletes **this machine's** copy of a conversation: its messages, reactions, board items, reminders, cloud index and downloaded media. **Zalo is never contacted** — nothing is deleted on the server or on any other device. `--orphans` forgets every conversation the account no longer has — a dispersed group, a deleted chat, a group you left or were removed from — instead of a named one, and `--dry-run` reports what would go without removing it.

## Auto-Delete TTL Values

| Value | Duration |
|-------|----------|
| `off` | Disabled |
| `1d` | 1 day |
| `7d` | 7 days |
| `14d` | 14 days |

```bash
zalo-agent conv auto-delete <threadId> 7d
```
