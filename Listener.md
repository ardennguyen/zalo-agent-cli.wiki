# Listener (`listen`)

Real-time listener: prints Zalo events, posts them to a webhook, saves them as JSONL, and writes every message to the encrypted local cache.

```bash
# Basic listen (foreground: always connected, prints as events arrive)
zalo-agent listen

# Start detached in the background (logs to ~/.zalo-agent-cli/accounts/<ownId>/daemon.log)
zalo-agent listen -d

# Check the background daemon (health, presence, account state) or stop it gracefully
zalo-agent listen --status
zalo-agent listen --stop

# DM only + webhook (the secret comes from ZALO_WEBHOOK_SECRET, not the command line)
zalo-agent listen -f user -w https://n8n.example.com/webhook/zalo

# Save events locally as JSONL
zalo-agent listen --save ./zalo-logs

# JSON mode + save + webhook
zalo-agent --json listen --save ./zalo-logs -w https://hooks.example.com/zalo

# Auto-accept friend requests
zalo-agent listen --auto-accept

# Narrow output to some event types, plus opt-in ones
zalo-agent listen -e message,read,typing,online

# Show hidden conversations too (asks for the hidden-chat PIN; foreground only)
zalo-agent listen --include-hidden

# A background daemon that pushes every event the moment it arrives (see "Presence")
ZALO_PRESENCE_MODE=always-on zalo-agent listen -d -w https://hooks.example.com/zalo

# Pin the listener to a registered account (run several accounts at once)
zalo-agent listen --account <ownId> -w https://hooks.example.com/zalo
```

## Flags

| Flag | Default | Description |
|------|---------|-------------|
| `--account <id>` | active account | Pin an exact registered numeric account ID (or set `ZALO_ACCOUNT`) |
| `-e, --events <types>` | `message,friend,group,reaction,read` | Comma list of event types to print and forward. See [Events](#events) for what each type covers and the opt-in ones (`typing`, `upload`, `catalog`, `reminder`, `devices`, `online`, `settings`, `conversation`, `quick-message`, `auto-reply`, `receipt`) |
| `-f, --filter <type>` | `all` | Message filter: `user` (DM only), `group`, `all` |
| `-w, --webhook <url>` | — | POST each event as JSON to this URL (durable queue, below) |
| `--webhook-secret <secret>` | — | Sign webhook POSTs (`Authorization: Bearer <secret>` + `X-Zalo-Signature: sha256=<hmac>`). Prefer `ZALO_WEBHOOK_SECRET[_<ownId>]`: a flag is visible in the process list. The flag wins; an empty flag is refused |
| `--save <dir>` | — | Save events as JSONL (one file per thread) |
| `--no-self` | — | Hide your own messages from the output (they are still cached) |
| `--auto-accept` | — | Auto-accept incoming friend requests |
| `--no-delivered-receipts` | — | Do not acknowledge received messages, or reactions (engine 4.3.0), as delivered |
| `--no-self-heal` | — | Do not catch up on what a dropped or parked socket missed. **Refused with on-demand presence** (a background daemon's default): run it in the foreground or always-on |
| `--log-level <level>` | `info` | `error`, `warn`, `info` or `debug` for `daemon.log` (and stderr in the foreground). Or `ZALO_LOG_LEVEL[_<ownId>]`; `ZALO_LOG_FORMAT=json`, `ZALO_LOG_MAX_SIZE` (default `50m`) and `ZALO_LOG_KEEP` (default 3) for rotation |
| `--include-hidden` | — | Show events of hidden conversations too: asks for the hidden-chat PIN at start, at a prompt that does not echo. **Foreground only** (a background daemon cannot ask) |
| `--hidden-contentless` | — | Report an event in a hidden conversation as `{event, hidden: true}`, with no thread id or content |
| `--pin-stdin` | — | Read the PIN for `--include-hidden` from standard input |
| `-d, --daemon` | — | Run detached in the background (logs to `accounts/<ownId>/daemon.log`); runs **on-demand** by default |
| `--stop` | — | Gracefully stop the account's background daemon |
| `--status` | — | Show the background daemon: PID, channel port, log path, and its health (socket, presence, account state, gaps, webhook backlog, memory, login end date) |

> `--events`, `--filter`, `--no-self` and the hidden-chat flags choose what is **printed and forwarded**, never what is **stored**: messages, reactions, recalls, read marks, reminders and group events go into the cache whatever they say.

## Events

Each event is one JSON object (with `--json`, one per line on stdout; with `-w`, one POST with `accountId` added; with `--save`, one JSONL line when it has a `threadId`). Every id is a string.

| `-e` type | Events |
|-----------|--------|
| `message` (default) | `message` (incoming and your own; `catchUp: true` when it came back from the offline queue), `deleted_for_me` (a "delete for me" from another device: `msgId`, `applied`), `deleted_for_everyone` (deleted for the whole conversation, by a group owner or admin for example: also `removedBy`; engine 4.4.0) |
| `friend` (default) | `friend_request`, `friend_added`, `friend_removed`, `undo_request`, `reject_request`, `seen_request`, `blocked`, `unblocked` (each with `threadId`, `isSelf`, `name`, `data`, `act`). More names from engine 4.3.0, see [below](#friend-and-group-events-changed-in-430) |
| `group` (default) | `group_<type>` (`group_join`, `group_leave`, `group_update`, …: `threadId`, `isSelf`, `act`, `data` with members named; more names from engine 4.3.0, see [below](#friend-and-group-events-changed-in-430)), `board_changed` (a note, pin or poll changed: run `sync-boards`) |
| `reaction` (default) | `reaction` (`removing`, `changed`, `senderName` / `senderAlias` / `senderZaloName`, `data`) |
| `read` (default) | `read` and `unread_mark`: a conversation read, or its unread mark set or cleared, on any device, with the socket `cmd` that brought it |
| `typing` | `typing` (`action` is `typing`, or `fsending` when the peer is sending a file; your own devices' typing never shows, as in Zalo). Not stored |
| `upload` | `upload_attachment` (Zalo finished processing a video or file you uploaded: `fileId`, `fileUrl`). Only an extra output line; sends do not need it. Not stored |
| `catalog` | `catalog_changed` (a product or catalog added, edited or deleted on another device; nothing is cached) |
| `reminder` | `reminder_created`, `reminder_updated`, `reminder_removed` (a DM reminder made, edited or deleted elsewhere; the cache follows whatever `-e` says), and `reminder_due` when one falls due, in a 1-1 or a group: `when` is `in_1_day`, `in_30_minutes` or `now` (engine 4.3.0) |
| `devices` | `devices_changed` (the linked-device list changed: see `account devices`; a stderr line is logged every time) |
| `online` | `online_status` (a user's last-online time as Zalo pushes it; kept for `friend last-online --cached` whatever `-e` says) |
| `settings` | `settings_changed` (your own settings changed on another device: which setting and its new value); from engine 4.3.0 also `bank_accounts_changed`, `oa_block_changed` (`blocked`, `userIds`) and `stickers_changed` |
| `conversation` | Changed on another device: `mute_changed` (`threadId`, `muted`, `until`), `archived_changed` (moved to or back from Other: `archived`, `threads`), `auto_delete_changed` (`threadId`, `ttl` in ms, `0` = off), `labels_changed` (see `label list`); from engine 4.3.0 also `block_sharing_changed` (`threadId`, `blocked`) and `poll_changed` |
| `quick-message` | `quick_messages_changed` (a quick message created, edited or deleted on another device: `act`, `quickMessageIds`; see `quick-msg list`) |
| `auto-reply` | `auto_reply_changed` (the rules changed on another device; read them with `auto-reply list`; engine 4.3.0) |
| `receipt` | `receipt`: how far a person read, or was sent, a conversation: `threadId`, `isGroup`, `userId`, `status` (`delivered`, `seen`), `upToMsgId` (engine 4.3.0) |

`catalog_changed`, `reminder_*`, `devices_changed` and `settings_changed` carry the control's own data as `control`.

> **Not yet seen on a live account** (engine 4.3.0): `bank_accounts_changed`, `oa_block_changed`, `stickers_changed`, `block_sharing_changed` and `poll_changed`. Their fields are the ones Zalo names; treat them as best effort.

### Friend and group events: changed in 4.3.0

**Check scripts that read these events.**

- **`threadId` of `friend_request`, `undo_request` and `reject_request` is now always the other person**, and `isSelf` says who acted. Before, a request you received carried your own account's id there.
- **Friend events that used to print as `friend_unknown` have names**: `request_sent`, `call_blocked`, `call_unblocked`, `close_friend_added`, `close_friend_removed`, `friend_list_changed`, `pinned`, `unpinned`, `pins_reordered`, `pins_changed`, `phone_number_searched`, `phone_number_search_reminder`.
- **Group events that used to print as `group_unknown` have names**: `group_join_accept`, `group_invite_multi`, `group_remove_multi`, `group_group_type`, `group_update_status`, `group_new_group_invitation`, `group_update_group_invitation`, `group_remove_group_invitation`, `group_add_media`, `group_remove_media`, `group_suggest_groupboard`, `group_force_sync`.
- Friend and group events carry `act`, Zalo's own name of the change, so one that is still unknown can be told apart.
- Friend, group and control events read back after a reconnect carry `catchUp: true`, as messages do.

**Always reported, whatever `-e` says** (to stdout, JSONL and the webhook):

| Event | When |
|-------|------|
| `undo` | A message was recalled: `msgId` is the recalled message, `applied` whether the cache dropped its text and media. A recall must never be opt-in |
| `account_state` | The account's state changed: `idle`, `connecting`, `connected`, `kicked`, `yielded`, `login_needed`, `signed_out`, `maintenance` (see [Presence](Presence#account_state-events)) |
| `conversation_gone` | A conversation stopped being the account's (engine 3.8.1): `threadId`, `threadType`, `reason` (`deleted`, `disbanded`, `left`, `removed`), `at` (ISO). Ids only; said once, a group exit before any purge |
| `group_gone` | The account left a group, was removed or blocked from it, or it was disbanded: `threadId`, `reason` (`leave`, `removed`, `blocked`, `disbanded`), `leftAt`, `mode` (`purge` or `keep`, from `groups.onLeave`), `purged` counts. Replaces 2.x's `thread_gone`. See [Groups](Groups) |
| `queue_overflow` | Zalo dropped part of its offline queue: `fromTs`, `toTs`, `queues`, `direct`, `groups`, `pending`, `command` (ids and counts only). Groups are repaired from Zalo's group message store; a 1-1 overflow stays a pending gap |
| `storage_quota` | Storage over a quota: `level` `warn`, `over`, `grace_ending`, `purged` or `ok`, with `usedBytes`, `limitBytes`, `purgeAt`. See [Policy & Quotas](Policy-&-Quotas) |
| `session_expiring` | The saved login ends soon (it lasts about 90 days from the QR login and Zalo never renews it): once per threshold, 14, 7, 3 and 1 days left, then `threshold: 0` when it has ended; `expiresAt`, `daysLeft`, `expired`, `command` (`zalo-agent --account <id> login`). See [Login & Logout](Login-&-Logout) |

### Names: the owner's alias first (engine 3.0.0)

Every event names a person the way Zalo shows them to you: **the alias you set for them**, then their contact name (engine 3.4.2: the name Zalo shows you for them, often from your phone contacts; see [Friends](Friends#names-alias-first-engine-300)), then their Zalo name, then their display name, then the uid. A `message` carries `senderName` (alias first; also in `dName`), with **`senderAlias`** (your alias, or `null`) and **`senderZaloName`** (the name the message carried) beside it. Reactions, typing, friend and group events name people the same way. Human lines name the sender: `← [GR] [<threadId>] <name>: text  (msgId: …)`, `Friend request from <name> (<uid>)`, `Reaction ❤ on <msgId> in <threadId> by <name> (<uid>)`.

The daemon reads your alias list at start, again within seconds of an alias set, changed or removed on any device, and every 30 minutes, and keeps it in the account's database for one-shot commands. When your own name changes on another device it rereads it.

### Hidden conversations

Hidden chats stay hidden, as in Zalo: events in them are left out of the output, JSONL and webhook. `--hidden-contentless` reports each as a bare `{event, hidden: true}`; `--include-hidden` (foreground, with the PIN) shows them in full. The hidden list follows changes made on other devices. Storage is not affected. See [Conversations](Conversations).

## Presence: when the daemon holds the socket (engine 3.0.0)

- **`listen` in the foreground is always connected**: it prints events as they arrive.
- **`listen -d` runs on-demand by default**: after the start-up catch-up it **parks** the socket once nothing needs it for `presence.idleTimeout` (5 min), and wakes it when something does (a CLI request routed to the daemon, such as an upload or a `sync` stage; `presence wake`; a `presence.catchUpEvery` pulse). What arrives while parked comes back from Zalo's offline queue at the next connect and is then printed and posted with **`catchUp: true`**.
- **For a webhook that must get each event at once, run always-on**: `ZALO_PRESENCE_MODE=always-on` (or `ZALO_PRESENCE_MODE_<ownId>`), or `zalo-agent policy set presence.mode always-on`. `listen` reads the environment and the runtime policy, not `mcp-config.json`.
- `--no-self-heal` with on-demand is refused at start.

The startup lines say which: `Presence: on-demand: parks after 300s with no demand, never within 60s of a connect`. Details, commands (`presence status|wake|park|resume`) and settings: [Presence](Presence).

## Webhook delivery and daemon logs

`-w` is durable: each event is queued on disk (`webhook-outbox.db`, encrypted like the message database since engine 3.0.0) and delivered in order, at least once, retried with growing waits while the receiver is down, and kept across restarts. Dead letters and the backlog: `zalo-agent mcp webhook status|list|retry|purge` (`purge` is guarded: `--yes`). `ZALO_WEBHOOK_BATCH_SIZE` batches events; the receiver answers 2xx at once and de-duplicates on the message id. See [MCP Server](MCP-Server).

As a background daemon (`-d`) its `daemon.log` has timestamps, a level (the per-event lines are `debug`) and size rotation. `zalo-agent listen --status` prints the daemon's health. From engine 3.8.0 the log holds no private content at any level: an event line says the event, its conversation and message id, and message text, names, phone numbers, emails and file names are written as `‹private N chars›` (a timed support view: the policy key `logging.supportContent`, see [Configuration](Configuration); while it is in force the per-message lines are written at `info`, engine 3.10.0). The listener's own event output in a terminal is unchanged.

## Staying connected, and when it stops

`listen` and `mcp start` keep their socket by Zalo's own rules, with the same code:

- A ping whose echo does not come within 5 s is asked again, and only then is the socket closed and retried. Every close is retried by Zalo's own per-code table (its delays, then the next endpoint, then a slow back-off that never ends).
- A network that is down is checked every 10 s rather than hammered (`ZALO_NET_PROBE` is what it asks: a URL, or `off`), and a machine that slept is noticed. While Zalo is in maintenance the daemon waits instead of retrying.
- A new login is made only when Zalo refused the session or no usable socket came up after 8 tries.
- A **planned park** (on-demand presence) is not a drop: nothing is retried, and no new login is made.

**When another session takes the socket (a kick).** Zalo closes the socket because another session of the same login took it (a second copy of these credentials, a second tab of one browser). Reconnecting would only start a contest, so nothing reconnects on its own:

| Mode | What happens |
|------|--------------|
| `listen -d` on-demand (default) | The daemon **stays up** in `yielded`: an `account_state` `yielded` event, and every CLI request routed to it is refused with `YIELDED`. Close the other session, then **`zalo-agent presence resume --yes`** |
| Foreground `listen`, or always-on, or `presence.onKick: "exit"` | The daemon asks Zalo why (at most 5 s, logged as `Zalo says why: …`), leaves `kicked.json` in the account folder, releases its lock and **exits with code 3**. [`fleet status`](Fleet-&-CRM) shows the account as `kicked` until it connects again |

**When Zalo keeps refusing the saved login (signed out).** Most often the account was QR-logged into Zalo in a browser elsewhere: Zalo keeps one web login per account. The daemon lets the socket go, never retries, prints `Zalo keeps refusing the saved login … Add the account again by QR`, and **stays up** in `signed_out` (an `account_state` event; requests refused with `SIGNED_OUT`). Log in again with `zalo-agent login`, then restart it. **`ZALO_EXIT_ON_SIGNED_OUT=1`** keeps the old behavior, **exit code 4**.

- A service manager must not restart on 3 or 4: the shipped systemd unit has `RestartPreventExitStatus=3 4` (see [VPS Setup](VPS-Setup)).
- `--status` shows `idle` (parked), `kicked`, `maintenance` and `relogin` as socket states, and warns from 14 days before the saved login ends, when a new QR login is due.

> **Zalo facts.** Zalo keeps one web login per account: logging this account into Zalo in a browser signs the listener out. Use the phone or Zalo's desktop app beside it; they coexist. Each QR login adds a device entry on the phone and logs the older one out, which is expected.

## What it does besides printing

`listen` is not read-only. On every run it also:

- **Writes to the local cache** — every received message goes into `~/.zalo-agent-cli/accounts/<ownId>/zalo.db`, an encrypted (SQLCipher) database since engine 3.0.0. Read it with [`msg history`](Messages), `msg search`, the MCP tools or [`db query`](Database), never with `sqlite3`. See [Local Cache & Sync](Local-Cache-&-Sync).
- **Auto-downloads media** — images, audio and video land in `accounts/<ownId>/media/<threadId>/`, one folder per conversation (named by thread ID, never its name), **encrypted** since engine 3.0.0: open them with `zalo-agent msg media <msgId>` or `zalo_view_media`. A photo Zalo serves as JPEG XL is fetched as its JPEG twin, and a photo that has only an HD or a thumbnail link is fetched from that link. Media downloaded by 2.x is sealed in the background (50 files every 30 s), in small steps that never block the socket.
- **Holds an exclusive lock** — `daemon.lock`, shared with `mcp start`. A second `listen` (or an `mcp start`) for the same account is refused, and `logout` (every form) and `account remove` fail while it is held, reporting the PID. A stale lock from a killed process is reclaimed automatically.
- **Acknowledges messages as delivered** — every received message Zalo can identify, your own echoes included, is acknowledged as delivered (`deliveredv2`), as Zalo does, batched per conversation. Best-effort: a failure goes to stderr and never affects storage or output. Reactions received are acknowledged too, every half hour (engine 4.3.0); if Zalo refuses that, it stops until the next start. `--no-delivered-receipts` turns both off. **Seen receipts are never sent automatically** — only [`conv read`](Conversations) and `msg seen` send one.
- **Keeps up with what you read elsewhere** — when the account reads a conversation anywhere (the phone, another device, `conv read`), the listener stores how far that conversation has been read; the mark only moves forward. An unread mark set or cleared on another device is stored too. [`conv recent`](Conversations) shows this in its READ column, and the [MCP server](MCP-Server) as `readState` / `readOnZalo`.
- **Keeps your aliases and own name current** — see [Names](#names-the-owners-alias-first-engine-300).
- **Follows other devices** — DM reminders created, edited or deleted elsewhere are written to (or removed from) the cache at once; hidden-chat changes update the hidden list; last-online pushes are kept for `friend last-online --cached`.
- **Records gaps, then heals them itself** — the window the socket was not connected for is filed as a gap. Then, as Zalo does on every connect, the daemon asks Zalo's offline message queues on its own socket for everything after the newest message it stored, and writes what comes back without touching anything already cached (printed as `[catch-up]`, flagged `catchUp: true`). No phone tap is involved. A gap is resolved only for the window that catch-up covered:
  - **`idle`** — a parked window (on-demand presence); planned, closed by the next catch-up, never warned about.
  - **`idle-evicted`** — the part of a parked window the queue no longer held: a real gap.
  - **`new-device`** — Zalo keeps the offline queue **per device**. Coverage never starts before the time this device id came into use (`deviceSince`, or Zalo's `first_time_login_device`), so after a QR login with a **new** device id the window before it stays pending. A QR re-login on this machine keeps the device id, and its queue (see [Login & Logout](Login-&-Logout)).
  - **Queue overflow** — when Zalo says it dropped part of the group queue, self-heal reads the message store of your groups (most recently active first, every group, in batches of 50 as Zalo's own repair reads them, each paged back to where the loss began; engine 3.0.0), stores what the cache lacks, and closes the group gap when every group reached back far enough. A `queue_overflow` event says so either way.

  Whatever stays pending is printed with the exact command that restores it: `zalo-agent sync --from <YYYY-MM-DD>`. That run is the phone-backed restore — it needs a tap on "ĐỒNG BỘ NGAY" on the phone, so the daemon never starts it on its own. **You do not need to stop the daemon to run it**: [`zalo-agent sync`](Local-Cache-&-Sync) runs on the daemon's own socket (waking a parked one). `--no-self-heal` turns the catch-up off (always-on only); gaps are then only recorded and reported.
- **Replays what happened while it was away** — after the message queues, the same step replays the control events missed meanwhile (group and friend events, pins and unread marks made on another device, transcribed voice messages, alias changes), as if they had just arrived. A group you left meanwhile is purged (or flagged, with `groups.onLeave: "keep"`), and a late or replayed group event never brings it back.
- **Runs the storage jobs** — as the process holding the account's lock, it applies the retention rules and storage quotas on their timer and answers `db purge` over its channel; it re-measures the account's storage once its figure is older than 10 minutes (engine 3.17.0). See [Policy & Quotas](Policy-&-Quotas).
- **Fetches the zCloud key on its own** (engine 3.17.0), as Zalo does: at each session start while no key is stored and the account has a zCloud plan or files in zCloud, and on zCloud's plan events; no phone prompt. See [Login & Logout](Login-&-Logout).

## JSONL Storage

One file per thread (`<threadId>.jsonl`); each line is the event object plus `savedAt`. Account-level events with no `threadId` (`account_state`, `storage_quota`, `queue_overflow`) are not saved there.

The files are written **as plain JSON**, outside the encrypted cache: keep the folder private. For querying, prefer the cache via `msg history` / `msg search`.

## `listen` vs `mcp start`

Both hold the account's single WebSocket, so **they cannot run at the same time for one account**.

| | `listen` | [`mcp start`](MCP-Server) |
|---|---|---|
| Consumer | Webhook endpoint, JSONL files, shell pipeline | An MCP client (Claude Code, Cursor, a CRM, …) |
| Delivery | Push — one POST/line per event | Pull — `zalo_get_messages` / `zalo_wait_for_message` with a cursor (plus an optional webhook) |
| Presence | Foreground: always-on. `-d`: on-demand (env / policy) | stdio: always-on. `--http`: on-demand (`mcp-config.json`, env, policy) |
| Persistence | Writes every message to `zalo.db` (+ JSONL with `--save`) | Writes to the same `zalo.db`, plus an in-memory buffer for polling |
| Filtering | `-e`, `-f/--filter`, `--no-self` | `watchThreads` globs + noise filter in `mcp-config.json` — they filter the buffer, not the cache |
| Hidden chats | `--include-hidden` (PIN), `--hidden-contentless` | `hiddenChats` policy: `exclude`, `contentless`, `include` |
| Gap self-heal, delivered receipts | On by default (`--no-self-heal`, `--no-delivered-receipts`) | The same, with the same flags |
| Lock | Holds `daemon.lock` | Holds `daemon.lock` too |
| Sending | Separate `msg send` command (routed to the daemon when it needs the socket) | `zalo_send_message` tool |

## Notes

- `reminder_created` and `reminder_updated` are mapped from Zalo's reminder controls but have seen less live use than `reminder_removed`; treat their payload fields as best-effort.
