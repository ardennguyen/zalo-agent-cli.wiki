# Local Cache & Sync

`zalo-agent` keeps a per-account cache of your messages. It's what lets `msg history` return more than the ~20 recent messages the Zalo API hands back, and what `zalo-agent sync` fills with the history your phone holds. Since engine 3.0.0 the cache, its media and the webhook outbox are **encrypted at rest**: read them through the CLI and the MCP tools, never by opening the files.

> [!IMPORTANT]
> **Upgrading from 2.x:** stop every 2.x process that uses the same home and **back up `~/.zalo-agent-cli` first**. The first 3.0 command that opens the cache encrypts a 2.x plaintext `zalo.db` in place, once, and there is no way back (2.x cannot read the result). See [Security](Security).

## Where it lives

```
~/.zalo-agent-cli/accounts/<ownId>/
├── zalo.db            # SQLCipher v4 (AES-256, an HMAC per page), WAL mode — messages, threads, contacts, sync bookkeeping
├── keyring.json       # The account's keys, wrapped by the machine's key provider — without it nothing here opens
├── webhook-outbox.db  # Queued and dead-lettered webhook events, encrypted like zalo.db
├── media/<threadId>/  # Downloaded media, each file sealed (AES-256-GCM per file); _conversations.json sealed too
├── sync/              # The restore's phone sessions (sealed); an older zproto-cache/ (the assets now live in <config dir>/sync-assets/)
└── daemon.lock        # Held while a `listen` or `mcp start` daemon is running (parked or not)
```

- **`zalo.db` is SQLCipher v4**, keyed from the account's data key, with deleted rows overwritten (`secure_delete`). `sqlite3`, DB Browser for SQLite, `better-sqlite3` and any bot that opened the file directly get `file is not a database`. Use the MCP tools (`zalo_get_history`, `zalo_search_messages`), `msg history` / `msg search --json`, or the [`db` commands](Database) (`db query` for read-only SQL, `db backup`, `db export`, `db verify`). A copied `zalo.db` opens only with its `keyring.json` and the same key provider, so copying files or `sqlite3 .backup` is not a backup: use `db backup`.
- **Every message row has a MAC** (an HMAC kept by SQL triggers, keyed with a key that is never exported): a row added or changed outside the app fails its check, and quote, forward, delete, recall, react, pin and `msg media` refuse it. `db verify` checks every row.
- **Media files are sealed** (chunked AES-256-GCM under a per-file key wrapped by the account's media key); names do not change. OS viewers and scripts can no longer open them: use [`msg media <msgId>`](#media-in-the-cache-msg-media-engine-300) or `zalo_view_media`.

> [!NOTE]
> **One media directory, shared by every downloader.** `listen`, `msg`, `sync-media` and the [MCP server](MCP-Server)'s `zalo_view_media` all go through the same code path and land in the per-account tree above, bucketed by `threadId`. `--media-dir` / `ZALO_MEDIA_DIR` and `mcp-config.json`'s `media.downloadDir` override it — files there are sealed under the account's key too, become unreadable once the account is removed, and are **not** deleted by `logout --purge` or `account remove`.

`zalo.db` tables:

| Table | Contents |
|-------|----------|
| `messages` | `msgId`, `threadId`, `senderId`, `senderName`, `text`, `timestamp`, `type`, `raw_data`, `has_attachment`, `msgStatus`, and where the sealed media file is (internal: replies say `mediaCached: true` instead of a path) |
| `message_macs` | One MAC per message (`msgId`, `mac`) — the tamper evidence above |
| `messages_fts` | The accent-insensitive search index `msg search` uses |
| `threads` | `threadId`, `type`, `name`, `lastUpdate`, `sync_timestamp`; for a group you left, `leftAt`, `goneReason` and the delete marker `deleteMarkerAt` |
| `contacts` | `userId`, `name`, `phone` |
| `user_aliases` | The alias you gave each person (`userId`, `alias`), kept current by a running daemon and used by one-shot commands to name people alias-first |
| `user_contact_names` | The name Zalo shows you for each person when it differs from their Zalo name (`userId`, contact name), from friend lists and profile reads, used after the alias (engine 3.4.2) |
| `last_online` | Last-online times a running daemon heard, for `friend last-online --cached` |
| `conv_state` | Per conversation: pinned and unread marks, how far the account itself has read it on Zalo, and from engine 4.3.0 whether it is archived, muted until when, and its auto-delete time (the three columns are added by themselves) |
| `receipts` | How far each person has read, and been sent, each conversation (engine 4.3.0) |
| `sync_state` | Key/value bookkeeping: `lastConnectedAt`, `lastDisconnectedAt`, `lastFullSyncAt`, queue cursors, the retention floor, … |
| `sync_gaps` | Time windows where messages may have been missed (`fromTs`, `toTs`, `reason`, `status`) |
| `sync_ranges` | What the phone-backed restore has settled per conversation, so a stopped run carries on |

`reactions`, `board_items`, `reminders` and `cloud_items` hold reactions, notes/pinned messages/polls, reminders and the zCloud index, filled by the listener and the other `sync` stages.

From engine 4.3.0 a running daemon keeps more of this right by itself:

- After it connects it reads the pins, archived chats, mutes, labels and auto-delete times again (at most every 10 minutes), then follows changes made on other devices. [`conv recent --state`](Conversations) shows them.
- A message the other side read shows as read, and so do your earlier messages in that conversation.
- When Zalo drops part of a queue, what you read meanwhile on the phone is asked for again, so those chats do not stay unread here.
- Someone joining, being added, leaving, being removed or blocked, or becoming or ceasing to be a deputy is stored as the sentence Zalo shows, instead of `[group_event join]`. The marker stays where Zalo shows no line or a name is missing.

## What fills the cache

**`zalo-agent listen` and `zalo-agent mcp start`** — every message either daemon receives is written to `zalo.db`, and any image/audio/video attachment is downloaded (sealed) into `media/`. On every connect they catch up on their own from Zalo's offline queue (see [Automatic gap repair](#automatic-gap-repair)). This is the main way the cache grows. See [Listener](Listener). An on-demand daemon (the default for `listen --daemon` and `mcp start --http`) holds its socket only while something needs it; what arrives while it is parked comes back from the offline queue on the next connect — see [Presence](Presence).

**`zalo-agent sync`** — the restore. It pulls your history off your **phone** and writes it into `zalo.db`, together with the rest of the message state. `login` starts it on its own, without a tap, when "sync messages to this device" was ticked at the QR — see [Login & Logout](Login-&-Logout#the-sync-messages-tick-engine-300).

**`msg history`** — when the cache holds fewer messages than you asked for, or with `--no-cache`, its live fetch adds what it got and the cache lacked. It never changes a row already cached. A period (`--since`, `--until`, `--last`) reads the cache only.

**Queue overflow repair** (engine 3.0.0) — when Zalo says it dropped part of the group message queue, a daemon reads the groups' cloud message store back to the loss and stores what the cache lacks (see below).

Nothing else writes messages. `msg send` stores nothing, so a message you just sent reaches the cache only when a running daemon sees its echo. Nothing ever writes a message back that a [retention or quota purge](#retention-quotas-and-the-retention-floor) or a [group exit](#groups-you-leave-purge-and-the-delete-marker) removed.

### `zalo-agent sync` — one run for everything

```bash
zalo-agent sync                      # Messages from the phone (one confirm), reactions, pins, boards, cloud, media
zalo-agent sync --from 2026-09-01    # ...restoring messages only from that date on
zalo-agent sync --no-messages        # Everything except the message restore — no phone prompt
zalo-agent sync --plan               # Print which stages would run, in what order and where; sends nothing
zalo-agent sync --media-limit 500    # ...download at most 500 attachments this run
zalo-agent sync --full-resync        # ...forget what earlier runs settled and ask for every conversation in full
```

`sync` pulls every kind of message state in stages of one process: the message restore from your phone (the **only** phone prompt, at most once per run), the reaction backlog, pinned and unread conversations, notes/pinned messages/polls/reminders, the zCloud index, and last the attachments. The run ends with one line per stage — `ok`, `partial`, `skipped`, `unavailable`, `unconfirmed` or `failed` — and exits 1 only if a stage failed. The single-stage commands remain for re-running one part: `sync-mobile` (messages), `sync-reactions`, `sync-boards`, `sync-cloud` and `sync-media`.

| Flag | Default | What it does |
|------|---------|--------------|
| `-F, --force` | off | Restore messages even when nothing is missing since the last restore (asks the phone) |
| `-d, --days <n>` | full history | Restore only the last *n* days of messages |
| `--from <YYYY-MM-DD>` | full history | Restore messages from this date on; overrides `--days`. This is the command a pending gap names |
| `-w, --wait <s>` | `600` | How long to wait for the phone confirmation (floored at 600 s, as Zalo's own clients wait) |
| `--no-messages` | — | Skip the message restore (no phone prompt) |
| `--no-reactions` | — | Skip the reaction backlog |
| `--no-conv-state` | — | Skip pinned and unread conversations |
| `--no-boards` | — | Skip notes, pinned messages, polls and reminders |
| `--no-cloud` | — | Skip the zCloud index |
| `--no-media` | — | Skip downloading attachments |
| `--media-limit <n>` | all | Download at most *n* attachments this run, two at a time; the rest wait for `sync-media` |
| `--no-removals` | — | Do not apply un-react entries from the reaction backlog |
| `--shard-size <n>` | `30` | Conversations per message batch (1–30) |
| `--full-resync` | off | Ask the phone for every conversation in full, ignoring what earlier runs settled |
| `--plan` | — | Print which stages would run, in what order, why, and whether each runs here or in the running daemon (`rest→daemon`; `cloudViaDaemon` in `--json`), then exit. Sends nothing |

- **Media**: attachments are downloaded two at a time, as Zalo fetches them. `--media-limit <n>` caps one run; the rest stay pending, the run says how many, and `sync-media` continues from there.
- **zCloud**: the cloud stage reads the account's zCloud plan first. An account with no zCloud skips it and says so (`unavailable`, not failed), and a media file that is gone from the CDN is reported with whether the cloud still lists it. With a daemon up, the cloud walk runs inside it, never beside it.

### `zalo-agent sync-mobile` — the message restore on its own

```bash
zalo-agent sync-mobile                     # Restore full history from the phone (one confirm)
zalo-agent sync-mobile --days 30           # ...only the last 30 days — far fewer conversations, much faster
zalo-agent sync-mobile --force             # ...ignoring the "already synced recently" debounce
zalo-agent sync-mobile --messages-only     # ...without downloading the attachments afterwards
zalo-agent sync-mobile --socket            # Best-effort server probe — usually empty, no phone contact
```

The phone-backed restore is the default. `-t/--transfer`, which earlier versions needed to select it, is still accepted and ignored, so scripts that pass it keep working.

| Flag | Default | What it does |
|------|---------|--------------|
| `-t, --transfer` | — | Accepted and ignored — the restore is already the default |
| `--socket` | off | Ask Zalo's servers instead of your phone (see below) |
| `-F, --force` | off | Ask even when nothing is missing since the last run |
| `-d, --days <n>` | full history | Restore only the last *n* days |
| `--from <YYYY-MM-DD>` | full history | Restore from this date on; overrides `--days` |
| `-M, --messages-only` | off | Do not download the restored messages' attachments |
| `-w, --wait <s>` | `30` | Bound each phase (the restore floors this at 600s, ten minutes, for the phone confirmation, as Zalo's own clients wait) |
| `--shard-size <n>` | `30` | Conversations per message batch (1–30). Smaller batches come back sooner and lose less if the connection drops |
| `--full-resync` | off | Forget what earlier runs settled and ask for every conversation in full |

### Choosing a window with `--days` or `--from`

By default the restore asks your phone for **everything it still holds** — there is no lower bound. On a busy account that is a lot of conversations, and it takes a while.

`--days <n>` bounds the request instead, and `--from <YYYY-MM-DD>` sets an explicit start date (overriding `--days`). Both work on `sync` too:

```bash
zalo-agent sync-mobile --days 7            # last week
zalo-agent sync-mobile --from 2026-01-01   # everything since New Year
```

- The window applies to the **conversation round as well as the message rounds**, so a short window returns fewer conversations, sends fewer shards and finishes much sooner — it is not just a per-conversation cut.
- `n` must be a whole number ≥ 1. A `--from` date in the future, before Zalo existed, or unparseable falls back to full history rather than to a silently narrow window.
- Both shape the phone-backed restore, so passing either with `--socket` is refused rather than ignored. The same goes for `--messages-only` and `--shard-size`.
- The "already synced recently" debounce knows how far back the last run reached. `--days 7` followed by a full restore ten minutes later still runs — you are asking for data you do not have. The reverse (a full restore, then `--days 7`) is still skipped as redundant.
- If nothing happened inside the window, the run says so plainly instead of blaming the phone prompt.

### How the restore works

**Your phone is the data source**, which is why it must show a prompt — a run that leaves the phone silent has not synced anything. The flow, all over the one Zalo WebSocket:

1. A **conversation round** (socket cmd 590) wakes your phone. It shows a sync request — tap **"ĐỒNG BỘ NGAY"**. That one tap covers the whole run.
2. **Message rounds** follow, sharded into batches of ≤30 conversations (the server's cap). They inherit the confirmation, so you are not asked again. When the run asks for more than 10 conversations, a first **recent round** asks for the 10 most recent ones, 100 messages each, so your newest chats are readable within seconds (engine 3.6.0).
3. Each batch is fetched, decrypted, Zstd-decompressed and protobuf-decoded — in two worker threads, while the main thread stores (engine 3.6.0). **Since engine 3.17.0 the engine decrypts with its own decryptor** (every signature and authentication tag checked) and reads every chunk with its own protobuf schema; the decryption module Zalo serves (`libzproto`, downloaded and cached, never shipped) is the fallback, chunk by chunk, run by the engine's own loader after its imports and exports are checked, and when it cannot be loaded at all the engine's decryptor runs alone. One `sync decrypt: N chunk(s) by the built-in decryptor, M by the downloaded module` line per run (counts only) and one `sync codecs: …` line say which ran. `ZALO_SYNC_CODECS=wasm` has the module decrypt every chunk, `zalo` uses only the downloaded glue and protobuf modules ([Configuration](Configuration)).
   - **The decryption assets are cached for the whole host** (engine 3.17.0), in `<config dir>/sync-assets/<build>/`, written whole or not at all; an account's older `sync/zproto-cache/` is still read. When Zalo's chat page or a download fails, or a re-bundled page moved the pieces the engine cuts out (found by what they contain when their names change), the restore uses the newest complete cached set and says so in one log line; it fails only when nothing is cached. A page that does not answer is given up on after 30 seconds.
4. Each opaque conversation id is mapped to its real numeric `threadId` and name via your friend and group lists, then written through the same code path `listen` uses.
5. Sessions are disposed (cmd 591), together at the end of the run, clearing the sync banner on the phone.

**How fast (engine 3.6.0).** The text arrives as fast as Zalo gets it: the message requests go out as soon as the conversation list is in, and up to 4 sessions are downloaded, decoded and stored at once while the phone serves the next ones. Name lookups (people who are not your friends, group members the account has not seen) run beside the restore instead of before it: a message is stored at once and its sender's name is filled in when the lookup answers, and if Zalo is limiting lookups the names are simply filled in later. Media and zCloud never hold the text up: they come after it, and in the [MCP server](MCP-Server) a `messages` sync runs while a `media` or `cloud` one does.

**A restore runs the way Zalo runs it** (engine 3.0.0):

- The whole history in one run. Up to 30 sessions are asked for ahead of the ones being stored, and every session is released at the end of the run, all at once, as Zalo does; a session the phone leaves idle for a minute fails alone, and its conversations are asked for once more at the end.
- A dropped connection is resumed, up to three times: only the batches that never arrived are asked for again, and everything already stored is kept. Zalo may ask for one more tap on the phone; the run says so.
- **A run remembers what it settled.** A killed or partial run is finished by the next one, which asks only for the conversations that did not finish; a conversation that has moved on since is asked for only from where the last run stopped. `--full-resync` forgets all of it.
- A run that could not save everything ends as `partial`, never as success, and records no success: the "already synced recently" shortcut never hides unfinished work.
- **One unanswered request does not fail the run** (engine 3.6.1). A message request Zalo leaves unanswered is asked again as a new session, after 2 s and then 5 s; when all three go unanswered the run stops asking and ends `partial` with what it stored, and the next run asks for the rest. The conversation-list request (the one the phone asks you to confirm) is not asked again. Name lookups and note, poll and reminder reads that got no answer over a dropped connection are tried again after 1 s and 3 s, and the next board pass reads first the conversations an earlier one could not.
- **A "no" on the phone is a no**: a declined prompt fails the run and records nothing as restored.
- **Batches that arrive but do not decode are never an empty window** (engine 3.15.0). Before asking the phone for anything, the engine checks that it can run the sync protocol build Zalo serves; when it cannot, the run ends as `decode-failed`, naming what is missing. A batch that does not decode among good ones is skipped and counted (the result's `decode`: `chunks`, `failed`, `firstError`, `failedSessions`, `buildId`); when most or all of a session fails, a conversation list ends the run as `decode-failed`, and message sessions leave their conversations failed (`decode-failed`), asked for again by the next run. Such a run is never recorded as a success.
- **Ctrl+C** stops the restore cleanly: what already arrived is kept, the sessions open on the phone are released, and the result says `cancelled`. A second Ctrl+C quits at once.
- The restore uses the account's own proxy, and stops before asking the phone when Zalo has sync turned off for the account. A failure says whether the socket died or the phone never answered: they need opposite things from you.
- A restore never brings back a group you left (its delete marker) or a message a purge removed (the retention floor).

The stream carries media **links**, not files, so once the messages are stored the run downloads their attachments too. Interrupting that is safe — `sync-media` resumes from whatever is still missing — and `--messages-only` skips it.

Expect output like:

```
Restored 8214 message(s) from 143 conversation(s) into the local cache.
Threads resolved to real ids/names: 139; unresolved (non-friend or OA): 4.
```

Conversations with people who aren't your friends, and Official Accounts, may stay keyed by their opaque id — there's no local name to map them to.

### With `--socket`

`--socket` opens the WebSocket and asks Zalo's **servers** for old messages (cmd 510/511) instead of your phone. Zalo normally answers with an empty set, so it recovers nothing. It is kept as a cheap probe, not a restore, and your phone is never contacted. It refuses to run while a `listen`/`mcp` daemon is up — use `zalo-agent sync` then.

### Rules that apply to every run

- The restore needs a socket and writes to `zalo.db`. If a `listen`/`mcp` daemon is running, **you do not need to stop it** — the restore runs on that daemon's socket (a parked on-demand daemon wakes for it and stays connected until the stage ends), and it keeps capturing messages the whole time. With no daemon running it takes `daemon.lock` itself. Either way your phone still shows the confirmation prompt.
- The restore uses this account's own web login. Zalo keeps one web login per account: never have the same account open in Zalo in a browser while the CLI or server runs (the phone and the desktop app are fine) — see [Login & Logout](Login-&-Logout).
- Without `--force`, once a restore has completed, `sync` answers "already synced" and does not ask the phone unless something is missing: a coverage gap the listener recorded (it was down or dropped messages), an unfinished restore, or a wider window than before. How long ago the last restore ran does not matter (engine 3.0.3) — the same rule Zalo uses, so pressing Sync on a device that stayed online also answers "synced". It does not apply while a conversation's range is unfinished.

## Reactions and boards: `sync-reactions`, `sync-boards`

```bash
zalo-agent sync-reactions                # Reactions Zalo still holds, into the cache — no phone prompt
zalo-agent sync-boards                   # Notes, pinned messages, polls and reminders of every conversation
zalo-agent sync-boards -T <threadId>     # ...of one conversation
```

A phone restore carries no reactions, and notes, pins, polls and reminders are not part of the message stream, so these two stages fetch them separately. Neither needs a phone confirmation; `sync` runs both.

| Command | Options |
|---------|---------|
| `sync-reactions` | `-w, --wait <s>` (`15`, per page), `-p, --pages <n>` (default: until the server says there is no more), `--no-removals` (do not apply un-react entries; by default they are applied, since the backlog is an ordered log) |
| `sync-boards` | `-T, --thread <threadId>`, `-n, --limit <n>` (most recent conversations first; default: all), `-c, --concurrency <n>` (`3`), `--no-reminders`, `--no-boards` (skip notes/pins/polls) |

**The boards stage skips what the account no longer has (engine 3.8.0).** A conversation the account left, was removed from, saw disbanded or deleted is skipped without asking Zalo; one Zalo answers has no board for the account (group not found, not a member, not allowed, not a friend, blocked) is counted `gone`, not failed, and left out of later passes until it comes back (a newer message, a board change or a group event). The result gives `done`, `gone`, `skipped`, `failed` (real failures only) and `rateLimited`; the stage is `partial` only for a real failure or a rate-limit stop.

## Media: `sync-media`

```bash
zalo-agent sync-media                          # Download what is still missing — no phone, no socket
zalo-agent sync-media --media-limit 200        # ...at most 200 files this run
zalo-agent sync-media --kind photo,video --dry-run   # Plan the fetch without touching the network
zalo-agent sync-media --prune 90 --dry-run     # Cleanup: media older than 90 days (message text kept)
zalo-agent sync-media --prune-orphans --dry-run      # Media of conversations the account no longer has
```

`sync-media` fetches the attachments the cache knows about and has not downloaded. It needs no phone confirmation and no socket, so it runs beside a daemon. Two downloads run at a time by default, as Zalo fetches (`-c` changes it; a burst is what the CDN answers with 403 and 429). A photo keeps the format Zalo stores it in: one kept as JPEG XL is saved as `.jxl`, not swapped for a JPEG copy, and every picture is named by what its bytes are (engine 3.0.2). A photo with only an HD or a thumbnail link is fetched from that link. A file already downloaded is never fetched again. Every file is written sealed.

| Flag | Default | What it does |
|------|---------|--------------|
| `-T, --thread <threadId>` | all | Only this conversation |
| `-k, --kind <kinds>` | all | Comma list of `photo`, `video`, `file`, `gif`, `voice`, `audio`, `doodle` |
| `-n, --limit <n>` | all | Consider at most this many messages (engine 3.0.0; it was 500) |
| `-d, --days <n>` | — | Only attachments from the last *n* days |
| `-c, --concurrency <n>` | `2` | Parallel downloads |
| `--media-limit <n>` | all | Download at most *n* files this run; the rest stay pending |
| `-m, --max-size <mb>` | — | Skip attachments larger than this |
| `--timeout <s>` | `60` | Give up on a single download after this long |
| `--thumbs` | off | Also save thumbnails beside the full media |
| `--all-history` | off | Consider every attachment, not only those inside the window the last restore covered |
| `--include-pruned` | off | Also fetch media you pruned before (a prune is a decision, so automatic fetches skip it) |
| `--prune <days\|all>` | — | Delete downloaded media instead: attached to messages older than *n* days, or `all`. Message text is kept. The report gives the plaintext size |
| `--all` | — | With `--prune`, every downloaded file regardless of age |
| `--prune-orphans` | — | Delete downloaded media of conversations the account no longer has (dispersed or left groups, deleted chats). Text is kept; `conv forget --orphans` removes that too |
| `--dry-run` | — | Report what would be fetched or deleted, and do nothing |
| `--all-ages` | off | Kept for scripts; changes nothing since engine 3.0.2, when every file is asked for whatever its age (below) |
| `--retry-dead` | off | Ask again for links remembered as gone (engine 3.0.1). From engine 4.3.1 the link of a message sent within the last hour is not remembered that way, because Zalo's server may not have the file yet; use this flag to get back a picture an earlier version marked by mistake |
| `--from-zcloud` | off | Insist on zCloud (paid plans): the plan is checked, and the stored zCloud key or one given at run time with `--key-stdin` or `--key-prompt` (not stored) is used. Without it a stored key is still used on its own (engine 3.0.2) |

**Where each file comes from (engine 3.0.2).** No file is written off by its age. Zalo's servers keep a sent file for about **14 days** (7 days for a file over 100 MB), and zCloud keeps it longer on a paid plan. For each file: **(1)** an old file that the account's zCloud index lists comes from zCloud first, when the account's zCloud key is stored (the login stores it; see [zCloud](#zcloud-sync-cloud-and-cloud-engine-300)); **(2)** otherwise Zalo's servers are asked, whatever the file's age — on an account without zCloud they are the only source; **(3)** if they fail, zCloud is tried when the index lists the file and a key is stored. A file is counted **gone** only after Zalo's servers answer 404 and zCloud does not have it; one zCloud keeps but no key is stored for is counted **in zCloud** and stays pending. Files an earlier version sorted as gone by their age alone are looked at again once. My Cloud items are exempt from the window. A link that answers 404 or 410 is remembered (sealed, hashed) and not asked again; `--retry-dead` asks once more. A remembered link inside the servers' window whose file the zCloud index lists goes to zCloud instead, as Zalo falls back to zCloud on any server failure, and an own message restored with a sender of `0` or empty is looked up in the index under the account's id, as zCloud keys it (engine 3.17.0). `sync`'s media stage counts `dead` (known dead links skipped), `oldInCloud` (in zCloud but not fetched: no key stored), `cloudBacked` and `fromCloud`, and a stage with dead or unfetched files is `partial`, not `ok` (engine 3.17.0). The same order applies to `sync`, the automatic downloads of `listen` and `mcp start`, and `zalo_view_media`. Progress shows every file tried: `N/M files — X saved, Y failed`, and Ctrl+C stops at once, leaving the rest pending. An old file that gets no answer at all over a dropped connection is asked again after 1 s and 4 s, each time on a fresh connection; still unanswered, it stays pending (`old-no-answer`) and is never counted gone (engine 3.6.1).

**Room on the disk (engine 3.0.2).** Before the run and before each file, `sync-media` (and `sync`'s media step, the fetch after a restore, and `zalo_view_media`) checks that the disk keeps its reserve, `quota.minFree` (default 2 GB, `0` for none; `ZALO_STORAGE_MIN_FREE`), and that the account stays under its quota when one is set. Out of room, the run stops and says why; the rest stay pending, and the same command continues once there is room — see [Configuration](Configuration#room-before-downloading-quotaminfree).

For an automatic age limit on media, use the `retention.media` rule instead of a timer running `--prune` — see [Policy & Quotas](Policy-&-Quotas).

## Media in the cache: `msg media` (engine 3.0.0)

Downloaded media is encrypted, so `msg history --json`, `msg search --json` and the MCP history tools no longer return a `localPath`: a message with a downloaded file says **`mediaCached: true`**, and the text output of `msg history` shows `[Media: zalo-agent msg media <msgId>]`. To get the file:

```bash
zalo-agent msg media <msgId>                 # A private decrypted copy (deleted after 10 minutes); prints its path
zalo-agent msg media <msgId> --out photo.jpg # Write it to a file
zalo-agent msg media <msgId> --stdout > a.m4a
zalo-agent msg media <msgId> --deliver link  # A link the running listen / mcp start serves
zalo-agent msg media <msgId> --open          # Open the private copy
```

It reads the cache only (no login). A row that fails its integrity check, and a hidden chat's media, are refused. The MCP equivalent is `zalo_view_media`, which delivers inline, as a link or as a temporary file by the server's `media.deliver` policy — see [MCP Server](MCP-Server) and [Messages](Messages).

**Media downloaded by 2.x is sealed in place, once per file**: on its first read, by `account security migrate`, and in the background by a running `listen` / `mcp start` (a few files at a time, handing the socket back between files, so live traffic is not held up). `account security status` counts what is still plaintext.

## zCloud: `sync-cloud` and `cloud` (engine 3.0.0)

```bash
zalo-agent sync-cloud                  # Walk the zCloud index into zalo.db; carries on from where the last walk stopped
zalo-agent sync-cloud --full           # Walk from the top and drop local entries no page listed
zalo-agent cloud ls                    # What the local index holds, by kind and by conversation
zalo-agent cloud plan --type video --older-than 365 --larger-than 50   # What such a cleanup would cover and free
zalo-agent cloud apply --type video --older-than 365 --dry-run        # What that cleanup would delete; --yes deletes it
zalo-agent cloud get <noiseId> -o item.bin                            # Download one item
zalo-agent cloud key status                                           # Whether the zCloud key is stored (never shows it)
zalo-agent cloud key setup --confirm                                  # Fetch the zCloud key from the phone now
```

| Command | Options |
|---------|---------|
| `sync-cloud` | `-p, --pages <n>` (no default: until the server says the walk is done, engine 3.0.0), `-s, --page-size <n>` (300, as in Zalo), `-r, --resume <noiseId>`, `--full` |
| `cloud ls` | `-n, --top <n>` conversations to list (default: all) |
| `cloud plan` | `-c, --conv <threadId>` (repeatable), `-t, --type <kinds>` (`photo`, `video`, `file`, `voice`, `gif`, `other`), `--older-than <days>`, `--larger-than <mb>`, `-n, --limit <n>`, `--only-saved-locally`, `--include-groups`, `--include-my-cloud`, `-o, --out <file>` (mode 0600) |
| `cloud apply` | the `cloud plan` filters, `-y, --yes`, `--dry-run` |
| `cloud get <noiseId>` | `-o, --out <file>`, `--key-stdin`, `--key-prompt`, `--raw` |
| `cloud key status` | — |
| `cloud key devices` | — |
| `cloud key setup` | `--confirm`, `--slot <n>`, `--wait <seconds>`, `--dry-run` |
| `cloud key forget` | `--key` (the default), `--device` |

- **The index is applied, not only read.** A recall or a delete removes the item it names, a cleared conversation drops its older items, and a reset empties the index except the self chat. Each page is applied as it arrives and the place is saved, so a killed walk carries on and the next run reads only what is new. `--full` deletes local entries only once the server says the walk is complete.
- An account on the free plan with nothing in the cloud has nothing to walk: the command says so and exits 0. A running daemon also walks the index on its own when Zalo announces a change, at most once in 30 minutes, and only after you have run `sync-cloud` once; when Zalo asks for a forced verify it walks the whole queue from the top. With a daemon up, `sync-cloud` and `sync`'s cloud stage walk inside it, one at a time, never as a second walker.
- `sync-cloud` records **where** backups live; it does not download or decrypt them.
- **`cloud ls`** and **`cloud plan`** read the local index and the message cache only: they send nothing to Zalo, need no login session, and **delete nothing**. `cloud plan` is a dry run of a cleanup of that shape: how many items match, how much space they would free, and what is risky (items not saved on this machine, items other people sent, groups). End-to-end encrypted items are never included.
- **`cloud apply`** deletes what `cloud plan` lists (every match unless `-n` is given, engine 3.0.0), in pages of 60 items as Zalo's cloud manager does, one delete per message, stopping a conversation at its first failure; the way Zalo's cloud view deletes: the chat message behind each item, for this account on every device, with **no undo**. It takes the same filters as `cloud plan` and acts only with `--yes`; `--dry-run` previews and neither exits 2 ([confirmation guard](Home#confirmation-before-destructive-actions)). End-to-end encrypted items are never touched, and the local index follows at the next `sync-cloud`.
- **`cloud get <noiseId> -o <file>`** downloads one item as Zalo opens it. An encrypted item opens with the account's zCloud key: the stored one is used on its own, and `--key-stdin` (standard input) or `--key-prompt` (a prompt that does not echo) gives one at run time instead, which is not stored; without a key it refuses, and `--raw` writes the bytes as downloaded. Both of zCloud's file formats open (engine 3.0.2). A copy already in the cache is written out decrypted. CLI-only (no MCP action), because it can take a key.
- **The zCloud key (engine 3.0.2).** After a QR login, an account with a zCloud plan (or files still kept in zCloud) gets its zCloud key from the phone, with no prompt, and keeps it sealed under the account's data key; `cloud get`, `sync-media --from-zcloud` and `zalo_view_media` then open files kept in zCloud on their own. `login --no-cloud-key` skips this. For an account already logged in, `cloud key setup --confirm` fetches it (`--dry-run` shows the account's devices and what would happen). Getting the key registers this engine as the account's end-to-end-encryption device, in the web slot by default: the device shows on the account, and a browser session already using that slot may be displaced. `cloud key devices` lists the slots in use, `cloud key status` says whether a key and a device are stored (it never prints the key), and `cloud key forget` drops the stored key (`--device` drops the stored device identity instead, `--key --device` both). `devices` uses the account's socket, so stop a running `listen` / `mcp start` first; `setup --confirm` runs beside one (engine 3.17.0): the daemon registers the device and fetches the key on its own socket (`--json`: `viaDaemon: true`). A reply that does not decrypt ("bad MAC", right after a fresh registration) is asked for once more on the same device. **A running daemon also fetches the key on its own** (engine 3.17.0), as Zalo does: at each session start while no key is stored and the account has a zCloud plan or files in zCloud (a failed try waits 6 hours), and on zCloud's plan events; a phone refusal is not asked again until the next plan event or `cloud key setup`. See [Login & Logout](Login-&-Logout).
- `zalo-agent account status` shows the zCloud plan and usage — see [Accounts](Accounts).

## Searching the cache

`zalo-agent msg search <keyword>` searches `zalo.db` the way Zalo's own search does, accents and case ignored, with no login and no network. See [Messages](Messages#searching-the-cache-msg-search).

## Automatic gap repair

`listen` and `mcp start` record connect and disconnect timestamps in `sync_state`. On every connect — at start, after a drop, and after each wake of an on-demand daemon — they ask Zalo's offline message queues on their own socket for everything after the newest message stored, the way Zalo does, and write what comes back insert-if-absent. No phone tap is involved, and live capture continues throughout.

**Coverage is claimed, never assumed.** A window is covered only when every queue drained to its end; whatever the catch-up cannot reach stays a pending gap in `sync_gaps`, printed with the one run that restores it from the phone — `zalo-agent sync --from <YYYY-MM-DD>`, dated from the gap's start — and a completed `sync` resolves it. `zalo_coverage` (MCP) lists what is still pending, with that command; it is read-only.

| Gap reason | What it means | What to do |
|------------|---------------|------------|
| `startup-gap`, `reconnect-gap` | The daemon was stopped or the socket dropped; the catch-up closes what the queue still holds | Nothing, unless part of it stays pending: run the printed `sync --from` |
| `new-device` (engine 3.0.0) | The account logged in on a **new device id** (a first login, or a login after `logout`). Zalo keeps the offline queue **per device**, so nothing from before that login can come from it. Coverage never starts before the time this device id came into use, unless a phone restore finished after the login and reached back past it | Run the printed `zalo-agent sync --from <date>` (one tap), or tick "sync messages" at the next QR — see [Login & Logout](Login-&-Logout#device-id-across-re-logins-engine-300) |
| `idle` (engine 3.0.0) | A planned window while an on-demand daemon was parked. Closed from the queue on the next connect; health checks and `fleet status` do not warn about it | Nothing |
| `idle-evicted` (engine 3.0.0) | The part of a parked window the queue no longer held: a real gap | Run the printed `sync --from`; consider `presence.mode: "always-on"` for this account — see [Presence](Presence) |
| `uncovered:<reason>` | The uncovered remainder of a gap the catch-up only partly closed | Run the printed `sync --from` |

**Queue overflow is repaired for groups and announced** (engine 3.0.0). When Zalo reports that it dropped part of a message queue (`evict`, or a queue reset), the daemon reads the cloud message store of the groups the account is in — most recently active first, every group, in batches of 50, each read back to the start of the loss (engine 3.0.0; it was at most 50 groups and 200 messages each) — stores what the cache lacks (marked `group-cloud` in `raw_data.src`), and closes the group part of the gap when every group was read back to the loss. A 1-1 overflow has no such path and stays pending. Either way a **`queue_overflow`** event goes to `listen`'s output, JSONL and webhook and to `mcp start`'s log, webhook and MCP buffer (as a system event):

```json
{"event": "queue_overflow", "accountId": "<ownId>", "fromTs": 0, "toTs": 0, "queues": ["510_1"],
 "direct": false, "groups": {"checked": 12, "active": 3, "added": 40, "complete": true},
 "pending": false, "command": null, "at": 0}
```

`command` is the `zalo-agent sync --from <date>` to run when `pending` is true. A drain of 0 rows with no `evict` is a quiet queue, never an overflow.

`--no-self-heal` turns the catch-up off; gaps are then only recorded and reported. It works only with `presence.mode: "always-on"`: an on-demand daemon refuses it at start, since the catch-up is how a parked window comes back. See [Listener](Listener).

## Reading from the cache

```bash
zalo-agent msg history <threadId>                       # Every cached message, from zalo.db (-n N: the N most recent)
zalo-agent msg history <threadId> -t 1 --no-cache      # A group: page Zalo's store back until done; caches only what the db lacked
zalo-agent msg history <groupId> -t 1 -n 100            # Group history
zalo-agent msg history <threadId> --last 7d             # Every cached message of the last week, oldest first
zalo-agent msg history <threadId> --include-hidden      # A hidden chat: asks for the PIN
```

| Flag | Default | Description |
|------|---------|-------------|
| `-t, --type <n>` | `0` | `0` = DM, `1` = group |
| `-n, --limit <n>` | all | Only the most recent N messages (engine 3.0.0; it was 50) |
| `--scan [n]` | off (alone: `2000`) | Also scan the socket's old-message stream, at most n raw messages. A DM is otherwise answered from the cache only (engine 3.0.0, **breaking**: Zalo keeps no 1-1 server history); a group falls back to the scan when its store fails or is empty |
| `--from-msg-id <id>` | — | Anchor message ID to scan older messages from |
| `--timeout <ms>` | `15000` | How long to wait for a response |
| `--no-cache` | `false` | Skip the cache, fetch live, and add anything the db lacked (a cached row is never changed) |
| `--since <date>`, `--until <date>`, `--last <period>` | — | Every cached message of the period at once (`--last 7d`, `2w`, …); cache only |
| `--include-hidden` | — | Show a hidden chat: asks for the hidden-chat PIN at a prompt that does not echo |
| `--pin-stdin` | — | Read that PIN from standard input instead |

Groups ask Zalo's cloud-message store first, as Zalo does when a group is opened, and fall back to the WebSocket; DMs use the WebSocket. **Both reach back only to this login**: the store withholds older messages — the JSON then carries `filtered: true` — and the WebSocket stream reaches no further. On a fresh login, older history is in the cache only once `zalo-agent sync` has restored it.

With a `listen`/`mcp` daemon running, the live fetch and the cache write run inside the daemon, on its socket, and the command only displays the result. If the daemon cannot answer, the command fails and writes nothing rather than open a second session.

## Hidden chats

A conversation hidden behind the PIN (in Zalo or with `conv hide`) is left out of `conv recent`, `msg search`, `msg history`, `listen` output, webhooks and every MCP list, search, history, buffer and wait, as in Zalo. `--include-hidden` with the PIN shows it for one command. `db query` and `db export` leave hidden chats out as well unless given the PIN; `db backup` keeps them, encrypted. See [Conversations](Conversations) and [Database](Database).

## Groups you leave: purge and the delete marker

When the account **leaves a group, is removed or blocked from it, or the group is disbanded**, the group's local history is deleted at once, as Zalo does (engine 3.0.0; 2.x only flagged it): its messages with their search entries and MACs, reactions, pins and notes, reminders, its cloud index entries, its conversation state and the downloaded media no other conversation points at; media and export links into it are revoked. The purge runs in small chunks, so a running daemon keeps serving.

A **delete marker** stays on the group (`threads.deleteMarkerAt`), so a phone restore, `msg history`, the offline catch-up or a cloud pull never brings the older messages back. Later group events are ignored until a `join` that names the account. Each exit is a `group_gone` event (reason, `leftAt`, mode, purged counts) — see [Listener](Listener).

`groups.onLeave: "keep"` keeps the history instead: the group stays readable and is listed flagged (`gone: true`, `leftAt`, `goneReason`: `leave`, `removed`, `blocked` or `disbanded`), and sends to it are refused with the reason. Set it in `storage.json` (`groups.onLeave`, or per account), `ZALO_GROUPS_ON_LEAVE[_<ownId>]`, or the runtime policy. Switching back to `purge` deletes the kept groups at the next retention pass — see [Groups](Groups) and [Policy & Quotas](Policy-&-Quotas).

## Retention, quotas and the retention floor

An account can have a storage quota and age rules (`retention.messages`, `retention.media`), checked every few hours by the daemon holding the account, by `db purge`, or by `fleet purge` on a timer. A purge deletes the oldest media first, then the oldest messages, and **raises the database's retention floor**: a later `sync`, `msg history` fetch or catch-up never restores a message at or before it. `db usage` shows the storage, quota state and rules. See [Policy & Quotas](Policy-&-Quotas) and [Database](Database).

## One writer per account

`daemon.lock` guarantees only one process writes to an account's `zalo.db` (a quota or retention purge is run only by the process holding it):

- A second `listen` or `mcp start` for the same account is refused.
- With a daemon up, `sync` and `msg history` hand their socket work and cache writes to it instead of opening a session of their own. A parked on-demand daemon wakes for them.
- `logout` (every form) and `account remove` refuse while the lock is held, reporting the holder's PID.
- A stale lock left behind by a killed process is detected (dead PID) and reclaimed automatically.
- The first 3.0 encryption of a 2.x `zalo.db` refuses while another process holds the account (or, on Windows, has the file open).

## Deleting the cache

```bash
zalo-agent logout --delete-history --yes    # Log out, and delete zalo.db + media too
zalo-agent logout --purge --yes             # Delete everything for this account
zalo-agent account remove <ownerId> --yes   # Same, for a specific account
zalo-agent conv forget <threadId> --yes     # Delete one conversation's local copy (messages, media) and stay logged in
zalo-agent db purge --dry-run               # What the quota and retention rules would delete now
```

Every `logout` deletes the saved credentials. See [Login & Logout](Login-&-Logout) for the full comparison. `conv forget` never contacts Zalo — see [Conversations](Conversations). Deleted rows are overwritten in the file (`secure_delete`).

## When a daemon runs the sync

With `listen` or `mcp start` running, the socket stages (`sync`, `msg history`, and the `zalo_sync` tool) run **inside that daemon**, so their progress goes to `daemon.log` rather than to your terminal. The log shows:

- `[sync:messages] started (days=90 …)`, one line per phase with the time since the start (`+4m05s progress: batch 3/50 — …`), a `still running: +…, last progress … ago` line every minute, and `finished in …` or `failed after …: <message> (code N)`. Live messages that arrive meanwhile are summarized, not listed.
- `event loop was blocked for 6.2s while the messages stage was running`: the process was too busy to answer the socket. A close 1006 can follow.
- Every `Disconnected` / `Connection closed` line ends with how long the socket had been up and which stage was running.
- If the restore loses its socket, the stage waits up to 2 minutes for the daemon to reconnect and re-requests the batches that never arrived (up to 3 times per restore; Zalo may ask for one more tap on the phone). If the daemon does not come back, the stage ends with what it has and the log says so; `sync --from <date>` does the rest.
- Name lookups Zalo refuses are logged with Zalo's own code and message, retried with a growing wait, and stopped when the refusal persists; the names not fetched stay as ids until a later restore. Since engine 3.0.0 a restore refreshes every non-friend DM name, in requests of 500 as Zalo does; Zalo's 221 stops the refresh for that run (the result's `nameRefresh` says how many were left) and parks the refused ids for an hour. `ZALO_SYNC_NAME_REFRESH_MAX` is an opt-in cap (unset = all).
- A daemon that is `yielded` or `signed_out` refuses the stage (`YIELDED` / `SIGNED_OUT`) — see [Presence](Presence).

## Notes

- `cloud apply` is new in 3.0.0 and has had limited use against live accounts; try `cloud apply --dry-run` and a small `-n` first.

## See also

- [Listener](Listener) — the daemon that populates the cache
- [Presence](Presence) — on-demand daemons, parked windows, `idle` gaps
- [Database](Database) — `db query`, `db backup`, `db export`, `db verify`, `db usage`, `db purge`
- [Messages](Messages) — `msg history`, `msg search`, `msg media` in context
- [Policy & Quotas](Policy-&-Quotas) — storage quotas and retention rules
- [Security](Security) — encryption at rest, key providers, storage layout
- [MCP Server](MCP-Server) — `mcp start` writes the same `zalo.db`; only its polling buffer is in memory
