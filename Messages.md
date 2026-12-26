# Messages (`msg`)

> **Asks first (engine 3.0.0):** `msg undo` and `msg delete`. Each acts only with `-y, --yes`; `--dry-run` previews, and with neither nothing is sent and the command exits 2. See [Confirmation before destructive actions](Home#confirmation-before-destructive-actions).

| Command | Description |
|---------|-------------|
| `msg send <threadId> <text> [-t 0\|1] [--md\|--markdown] [--style specs...] [--mention specs...] [--styles json] [--mentions json] [--quote msgId] [--react icon] [--urgency important\|urgent]` | Send text message |
| `msg send-image <threadId> <paths...> [-t 0\|1] [-m caption] [--upload-timeout ms]` | Send images, with their EXIF and other embedded metadata (location, camera) removed before upload as Zalo does (engine 3.0.1) (jpg/jpeg/png/webp/gif render inline; other formats arrive as files) |
| `msg send-file <threadId> <paths...> [-t 0\|1] [-m caption] [--upload-timeout ms]` | Send files (docx, pdf, zip, …). Handed to a running `listen` / `mcp start` daemon when one is up; `--upload-timeout` (default 120000) is the wait for Zalo's upload confirmation |
| `msg send-card <threadId> <userId> [-t 0\|1] [--phone NUM]` | Send contact card |
| `msg send-bank <threadId> <accountNum> -b BANK [-n name] [-t 0\|1]` | Send bank card |
| `msg send-qr-transfer <threadId> <accountNum> -b BANK [-a amount] [-m content] [--template tpl] [-t 0\|1]` | Send VietQR transfer |
| `msg send-voice <threadId> <url\|file> [-t 0\|1] [--ttl ms] [--upload-timeout s]` | Send a voice message from a URL or a local `.aac`/`.m4a` file (uploaded first; engine 3.9.2). `--ttl` defaults to the conversation's auto-delete time, `0` for none (engine 4.3.0) |
| `msg send-link <threadId> <url> [-m caption] [-t 0\|1]` | Send link with preview |
| `msg send-video <threadId> <videoUrlOrFile> --thumb <urlOrFile> [-t 0\|1] [-m caption] [-d ms] [-W px] [-H px] [--upload-timeout ms]` | Send a video from a URL or, from engine 3.0.0, a local file: it goes up in chunks (on the running daemon's socket when one is up), a local `--thumb` image goes up as a photo, and it arrives as a video, as Zalo sends one. `-W`/`-H` default to 1280×720 |
| `msg sticker <threadId> <keyword> [-t 0\|1]` | Search and send sticker |
| `msg sticker <threadId> --id <stickerId> [-t 0\|1]` | Send one exact sticker (engine 4.1.0) |
| `msg sticker-list <keyword> [--details]` | Search stickers (returns IDs); `--details` gives `{stickerId, categoryId, type, url}` of each, at most 50 (engine 4.3.0) |
| `msg sticker-detail <stickerIds...>` | Get sticker details |
| `msg sticker-category <categoryId>` | Get sticker category |
| `msg react <msgId> <threadId> [emoji] [--remove] [-t 0\|1] [-c cliMsgId]` | React to a message (the `cliMsgId` comes from the local cache when `-c` is omitted; refused when neither has it). `--remove`, instead of a code, takes back all your own reactions on it (engine 4.3.0) |
| `msg delete <msgId> <threadId> [-t 0\|1] [-c cliMsgId] [--uid-from id] [--everyone] [-y\|--dry-run]` | Delete a message from your own view only; `--everyone` is a moderator delete of someone else's message in a group. Asks first |
| `msg undo <msgId> <threadId> [-t 0\|1] [-c cliMsgId] [-y\|--dry-run]` | Recall/undo a message for both sides (Zalo-app-style recall); the `cliMsgId` comes from the local cache when `-c` is omitted. Past the recall window it says `The recall window for this message has passed`. Asks first |
| `msg forward <msgId> <threadId> [-t 0\|1]` | Forward a **cached** message (see below) |
| `msg pin <msgId> [threadId] [-t 0\|1]` | Pin a cached message to the top of its conversation (see [Pinning](#pinning-messages)) |
| `msg unpin <msgId> [threadId] [-t 0\|1]` | Unpin a message |
| `msg pins <threadId> [-t 0\|1]` | List what is pinned in a conversation: messages, and in a group also notes, polls and reminders (engine 4.3.0) |
| `msg history <threadId> [-t 0\|1] [-n limit] [--scan [n]] [--from-msg-id id] [--timeout ms] [--no-cache] [--since date] [--until date] [--last period] [--around msgId] [--details] [--include-hidden] [--pin-stdin]` | Fetch message history, everything by default (engine 3.0.0): the local cache first; otherwise a group pages Zalo's cloud-message store back until it has no more, falling back to WebSocket; a DM is the cache only unless `--scan` (**breaking** in 3.0.0). With a period, every cached message of it, oldest first (engine 3.0.0, see below) |
| `msg search [query] [-t thread] [--from sender\|me] [--since date] [--until date] [--last period] [--type types] [-n limit] [--cursor c] [--context n] [--exact]` | Search the local message cache, accents and case ignored; no login, no network (engine 3.0.0, see below) |
| `msg media <msgId> [--out file] [--stdout] [--deliver tempfile\|link\|inline] [--open]` | Get a cached photo, voice message, video or file, decrypted (engine 3.0.0, see below) |
| `msg typing <threadId> [-t 0\|1] [--file\|--folder] [--client-id id] [--cancel]` | Show the "typing…" indicator in a conversation, or that you are sending a file or folder (engine 4.3.0). Never sent to a stranger in a 1-1 when the friend list is known (see below) |
| `msg seen <threadId> [msgIds...] [-t 0\|1] [--read]` | Needs `--read` (engine 3.8.0; without it nothing is sent and the chat stays unread). Mark chosen cached incoming messages seen (or the newest one), without touching the unread mark (engine 3.0.0, see below) |
| `msg report <threadId> -r <sensitive\|annoy\|fraud\|other> [-c text] [-t 0\|1] [--msg-id ids...] [--image paths...]` | Report a user (`-t 0`) or a group (`-t 1`) to Zalo; `-c` is required with `other` and refused otherwise. For a user, `--msg-id` adds cached messages of theirs and `--image` pictures (jpg, png, webp) as evidence (engine 4.3.0); a group's report takes neither |
| `msg link-preview <url>` | The preview Zalo would show for a link (title, description, thumbnail) |
| `msg scan-url <url>` | Ask Zalo whether a URL is safe to open |

**28 commands.**

Every `msg` subcommand that takes a thread accepts **`me`** for My Documents ("Cloud của tôi"), your own cloud chat. It resolves to that chat's own id as a 1-1 thread; passing your own uid does the same, with a notice. `me` with `-t 1` is refused.

**A group the account has left is refused before anything is sent** (engine 3.0.0). `msg send` and the other send commands check the local cache first: when the account left the group, was removed or blocked from it, or the group was disbanded, they exit 1 with `Group <id> is gone: … Nothing was sent.` If the account has been added back, the next message or the join event clears this. See [Groups](Groups#leaving-a-group-deletes-its-local-history-engine-300).

**Messages follow the conversation's auto-delete time** (engine 4.3.0). When a conversation has one set, what the engine sends there disappears after it, like a message sent from the phone; earlier versions sent messages that stayed. A change made on another device is picked up within 5 minutes, and when Zalo does not answer the question in 3 seconds the message goes out as if none were set. `conv auto-delete <threadId> off` turns it off for the conversation; `send-voice --ttl 0` for one voice message.

**A refusal says why in one stable word** (engine 4.3.0), beside Zalo's own words: `… (blocked, code 119)`. The words are `blocked`, `you_blocked_them`, `strangers_refused`, `not_allowed`, `account_deactivated`, `rate_limited`, `spam_flagged`, `banned`, `file_too_large`, `file_too_small`, `image_too_small`, `auto_reply_limit`, `active_auto_reply_limit`, `duplicate_keyword` and `size_not_supported`. Stop sending on `spam_flagged` or `banned`.

**People are named by your alias for them first** (engine 3.0.0): `msg history`, `msg search` and their `--json` name each sender by the alias the account owner set, then their contact name (engine 3.4.2), then their Zalo name, then their display name, then the uid, as Zalo does. `senderName` carries that value; `senderAlias` and `senderZaloName` sit beside it with the raw values (`senderZaloName` is the name the message carried). See [Friends](Friends#names-alias-first-engine-300).

## Message History

| Flag | Default | Description |
|------|---------|-------------|
| `-t, --type <n>` | `0` | `0` = DM, `1` = group |
| `-n, --limit <n>` | all | Only the most recent N messages (engine 3.0.0; it was 50) |
| `--scan [n]` | off (alone: `2000`) | Also scan the socket's old-message stream, at most n raw messages. A DM is otherwise answered from the cache only (engine 3.0.0, **breaking**: Zalo keeps no 1-1 server history); a group falls back to the scan when its store fails or is empty |
| `--from-msg-id <id>` | — | Anchor message ID to scan older messages from |
| `--timeout <ms>` | `15000` | How long to wait for a response |
| `--no-cache` | `false` | Skip the cache, fetch live, and add anything `zalo.db` lacked (a cached row is never changed) |
| `--since <date>`, `--until <date>` | — | A period (engine 3.0.0): `YYYY-MM-DD` is the whole local day, or a date and time |
| `--last <period>` | — | `12h`, `7d`, `2w`, `3m`, `1y` up to now, instead of `--since` (engine 3.0.0) |
| `--around <msgId>` | — | The messages on both sides of one, oldest first; `-n` counts both sides together (default 50). Only with `-n` and `--details` (engine 4.3.0) |
| `--details` | off | With `--json`: the parts a chat screen shows (engine 4.3.0, see below) |
| `--include-hidden` | off | Show a hidden conversation: asks for the hidden-chat PIN at a prompt that does not echo. Without it a hidden conversation is refused (exit 2, `{error, hidden: true, pinRequired: true}`) |
| `--pin-stdin` | off | Read that PIN from standard input instead (the PIN is never a command-line argument) |

A message whose media has been downloaded shows `[Media: zalo-agent msg media <msgId>]` in the text output and `mediaCached: true` in `--json` (engine 3.0.0). The `localPath` field of 2.x is gone: the cached files are encrypted, so read them with [`msg media`](#cached-media-msg-media-engine-300).

History is served from the per-account SQLite cache that [`listen`](Listener) and `mcp start` populate — see [Local Cache & Sync](Local-Cache-&-Sync). A running daemon catches up by itself on what it missed while disconnected; for what it cannot reach, and for older history, run [`zalo-agent sync`](Local-Cache-&-Sync) and confirm the prompt on your phone — that restores history the cache never saw. The live fetch reaches back only to this login (for a group, `filtered: true` in `--json` says Zalo withheld older messages). Whatever it fetches that the cache lacks is added — by the daemon itself when one is running, since it is the account's one writer.

### History by period (engine 3.0.0)

```bash
zalo-agent msg history <threadId> --since 2026-10-01 --until 2026-10-07   # one week, oldest first
zalo-agent msg history <groupId> -t 1 --last 7d                            # the last seven days
```

With `--since`, `--until` or `--last`, `msg history` prints **every cached message of the conversation in that period, oldest first**, with no paging. `-n` caps it only when you pass it (`hasMore` in `--json` says the cap left some out). It reads only the local cache: Zalo's server has nothing older than the current login, so restore older history with [`zalo-agent sync`](Local-Cache-&-Sync) first.

### Around one message, and with details (engine 4.3.0)

```bash
zalo-agent msg history <threadId> --around <msgId> -n 30         # both sides of a search hit or a quoted message
zalo-agent --json msg history <threadId> -n 50 --details         # what a chat screen needs
```

`--around` asks Zalo first in a group and in My Documents; a 1-1 answers from the cache. `--json` adds `around`, `hasMore` (older ones) and `hasNewer`.

With or without `--details`, each `--json` message says, when it applies: `mentions`, `album` (`{id, index, count}`), `phoneCall` (1-1 calls: missed or not, the reason, video, duration), `forwarded`, `urgency`, `expiresAt`, and `countUnread: false` for one that does not count as unread. `--details` adds `media`, `file`, `link`, `contact` or `location`, the quoted message's small picture (`replyTo.thumb`), and on your own messages `seenBy` and `deliveredTo`.

## Searching the cache: `msg search`

`msg search` (engine 3.0.0) searches `zalo.db` the way Zalo's own search does. It needs no login and no network, so it works offline and beside a running daemon.

```bash
zalo-agent msg search duoc                         # finds "được": accents and case are ignored
zalo-agent msg search "báo giá" --exact            # accents must match too (case still does not)
zalo-agent msg search hop --last 3m --type text    # the last three months, text only
zalo-agent msg search hop -t <threadId> --from me  # in one conversation, only what you sent
zalo-agent msg search invoice --type files,links   # files and links match on their titles
zalo-agent msg search --type media -t <threadId>    # no word: every photo and video of the conversation (engine 4.3.0)
```

| Flag | Default | Description |
|------|---------|-------------|
| `-t, --thread <id>` | all | Only this conversation |
| `--from <userId\|me>` | anyone | Only this sender; `me` is the active account |
| `--since <date>`, `--until <date>` | — | `YYYY-MM-DD`, local time, whole days |
| `--last <period>` | — | `7d`, `2w`, `3m`, `1y`, instead of `--since` |
| `--type <types>` | all | Comma list: `text`, `photo`, `video`, `file`, `link`, `sticker`…; aliases `media`, `files`, `links` |
| `-n, --limit <n>` | all | Results per page; without it every hit, no paging (engine 3.0.0; it was 20) |
| `--cursor <cursor>` | — | The next page, from the last line of the previous one |
| `--context <n>` | `0` | Show *n* messages before and after each hit (at most 10) |
| `--exact` | off | Accents must match |

Results come newest first. Each hit shows the conversation name and a preview with the match highlighted; when there are more, the last line gives the `--cursor` for the next page, which a message arriving meanwhile cannot shift. Under the results come the matches by type and a coverage line: how far back the cache reaches, whether a phone restore has finished, and the `sync --from` command that closes any pending gap. The keyword is cut to 100 characters. `--json` returns all of it as data.

**Without a word** (engine 4.3.0), `--type` is needed: the command lists the messages of that type, newest first, like a conversation's gallery, and `--json` gives each one's `media`, `file` or `link`. The counts by type are then left out.

Hidden conversations are left out of the hits and the counts. A hit whose media is downloaded says `mediaCached: true`.

The first search after upgrading prepares the search index once (about 20 seconds per 400,000 messages, with a progress line); every search is correct meanwhile, and from about the fifth they answer in a fraction of a second. The index adds about 15% to `zalo.db`. The MCP tool `zalo_search_messages` searches the same way.

## Cached media: `msg media` (engine 3.0.0)

Downloaded media is encrypted on disk from engine 3.0.0 (see [Security](Security)), so an image viewer or a script can no longer open the files in the media folder. `msg media` gets one cached photo, voice message, video or file back, decrypted. It reads the cache only: no login.

```bash
zalo-agent msg media <msgId>                    # a private copy, deleted after 10 minutes
zalo-agent msg media <msgId> --open             # the same, opened with this machine's viewer
zalo-agent msg media <msgId> --out photo.jpg    # the plaintext in a file (created 0600)
zalo-agent msg media <msgId> --stdout > a.bin   # the bytes on standard output, for a pipe
zalo-agent msg media <msgId> --deliver link     # a 10-minute link served by the running daemon
zalo-agent --json msg media <msgId> --deliver inline   # {data: <base64>, mimeType}
```

| Flag | Description |
|------|-------------|
| (none), `--deliver tempfile` | A private decrypted copy under `<config-dir>/tmp/media/` (folder 0700, file 0600). The path is printed with the time it is deleted (`media.tempfileTtl`, 10 minutes) |
| `--out <file>` | Write the plaintext to that file |
| `--stdout` | Write the bytes to standard output |
| `--deliver link` | Ask the running `listen` / `mcp start` for a link (`/zalo/media/<token>`, 10 minutes). Under `mcp start --http` it is on the MCP port and `publicUrl`, and a `bearer` link also needs the server's token; otherwise it is on a `127.0.0.1` listener. Without a daemon it exits 1 and says so |
| `--deliver inline` | With `--json`: `{data: <base64>, mimeType}`, for a picture or voice message up to `media.inlineMaxBytes` (5 MB) |
| `--open` | Open the copy with this machine's viewer |

Use one of `--out`, `--stdout` or `--deliver`. A message whose media is not downloaded yet exits 1 with the `sync-media -T <threadId>` command that fetches it; a message in a hidden chat is refused, and so is a cached row that fails its integrity check (row MAC). `--json`: `{msgId, threadId, mediaType, delivery, path|url, mimeType, size, expiresAt}`. The MCP twin is `zalo_view_media`; the delivery rules (`media.*`) are in [Configuration](Configuration).

## Typing and seen (engine 3.0.0)

- **`msg typing`** never tells a stranger you are typing, as Zalo never does: a 1-1 conversation with someone who is not a friend is refused (exit 1, nothing sent) when the friend list is known (the MCP server loads it at start). A one-shot command has none loaded, so it sends and says it could not check (`friendCheck: "unknown"` and a `note`). `--json`: `{success, threadId, threadType, friendCheck: "friend"|"unknown"|"group", note?}`.
- **`msg typing --file`** (or `--folder`; engine 4.3.0) shows that you are sending a file instead. It goes away after about 20 seconds or when the file arrives. `--client-id <id>` names the message it is for, and `--cancel` with the same id takes it back.
- **`msg seen <threadId> [msgIds...] --read`** (engine 3.8.0: without `--read` it sends nothing, says the chat was left unread and exits 0) sends one seen receipt for the cached incoming messages named (at most 50) or, with none named, for the newest cached incoming one. It never touches the manual unread mark. The sender sees "Seen" unless your seen status is hidden (`profile set seen-status 0`), and Zalo also moves your own read position up to them. A message that is not cached, belongs to another conversation, is your own, has no `cliMsgId`, is end-to-end encrypted or was restored by sync under an encrypted sender id is not sent, and is listed in `notSent` with the reason. `--json`: `{success, threadId, threadType, sent, msgIds, notSent, guessed, senderReceipt, note}`; exit 1 when nothing could be sent. To mark a whole conversation read, use [`conv read`](Conversations#marking-read-engine-300).

## Urgency

`--urgency important|urgent` marks the message the way the apps' Important/Urgent option does. It is case-insensitive and applies to `send` only; any other value is refused before anything is sent.

```bash
zalo-agent msg send <threadId> "Server is down" -t 1 --urgency urgent
```

## Text Formatting

### Markdown mode (`--md`)

```bash
zalo-agent msg send <threadId> "**Bold** *Italic* __Underline__ ~~Strike~~ {red:Red} {big:BIG}" --md
```

| Syntax | Style |
|--------|-------|
| `**text**` | Bold |
| `*text*` | Italic |
| `__text__` | Underline |
| `~~text~~` | Strikethrough |
| `{red:text}` | Red |
| `{orange:text}` | Orange |
| `{yellow:text}` | Yellow |
| `{green:text}` | Green |
| `{big:text}` | Large font |
| `{small:text}` | Small font |

### Real Markdown (`--markdown`, engine 2.5.6+)

Zalo shows typed `**bold**` and `- item` as typed, because bold, bullets and headings exist only as style ranges. `--markdown` converts real Markdown (not the `--md` mini-syntax above, where `__x__` is underline):

```bash
zalo-agent msg send <threadId> --markdown "# Report
- **3** orders done
- *2* waiting
See [details](https://example.com)"
```

`**bold**`/`__bold__`, `*italic*`/`_italic_`, `~~strike~~`, `#` headings (bold; `#` and `##` also big), `-` `*` `+` bullets (real bullets, nesting indents), `1.` lists (numbers kept as typed), `> quotes`, code, `[text](url)` (becomes `text (url)`), `{red:text}`. Text that is not Markdown (`snake_case`, `2 * 3 * 4`) is left alone. `ZALO_SEND_FORMAT=markdown` makes it the default for the CLI; the MCP tool `zalo_send_message` converts by default.

### Manual style (`--style`)

```bash
# Format: start:len:style
zalo-agent msg send <threadId> "Hello World" --style 0:5:bold 6:5:italic
```

### Ranges as JSON (`--styles`, `--mentions`, engine 4.3.0)

For a script or an editor that already knows the positions. Each takes JSON or the path of a JSON file, in the shape `msg history --json` prints, and the text goes out exactly as written:

```bash
zalo-agent msg send <groupId> "@An Total: 3" -t 1 \
  --mentions '[{"start":0,"len":3,"userId":"<userId>"}]' \
  --styles '[{"start":4,"len":6,"st":"b"}]'
```

| Code | Style | Code | Style |
|------|-------|------|-------|
| `b` `i` `u` `s` | Bold, italic, underline, strike | `f_13` `f_18` `f_20` | Small, large, very large |
| `c_db342e` | Red | `lst_1` | Bullet |
| `c_f27806` | Orange | `lst_2` | Numbered list |
| `c_f7b503` | Yellow | `ind_10` … `ind_50` | Indent |
| `c_15a85f` | Green | | |

Positions are UTF-16 offsets, as with `--mention`. In `--mentions`, `userId` `-1` is `@All`, and mentions work in groups only. A range outside the text, or a mention of someone who is not in the group, is refused and nothing is sent (`--allow-unknown` skips the member check). They cannot be combined with `--md`, `--markdown`, `--style` or `--mention`.

### Long messages (engine 2.5.8+; every script from 2.5.9)

Zalo refuses one oversized message (a plain text past 3000 characters, or a styled one whose text plus style data passes about 3 KB; a Chinese, Japanese, Korean, Thai or Hindi character is 3 bytes, a Cyrillic or Arabic one 2, and every bullet or bold word adds style data). Zalo does not send one either: it cuts the text and sends the parts in order. `msg send` does the same: a text over 3000 bytes is split at a newline, else a sentence end or a space (the sentence marks of other scripts count too, such as `。` `।` `؟` `។`; from engine 2.5.9), never inside a character (an emoji, a flag, a Thai or Devanagari syllable with its marks) or an `@mention`, and the parts go out 300 ms apart. `--urgency` and `--quote` apply to the first part; if Zalo refuses a part the rest are not sent and the error says how many already went out. A text that fits is sent exactly as written. With `--json` the reply adds `splitInto` and `parts[]` (`msgId`, `cliMsgId` of each).

## Mentions

Write `@[userId]` in the message body. It expands to `@Display Name` and the
mention offsets are computed for you. `@[-1]` is `@All`.

```bash
zalo-agent msg send <threadId> "@[-1] please review" -t 1
zalo-agent msg send <threadId> "nhờ @[USER_ID] xem giúp" -t 1
```

The name comes from the local cache (`contacts`, then the most recent sender name
the listener stored). A group member the cache has never seen speak is looked up
against Zalo for that send. `msg send` writes nothing to the cache, so the lookup
repeats on every send until the listener or a sync learns the name. If the lookup
can't run, the mention falls back to the userId — still valid, just untranslated.

Mentions only apply to groups (`-t 1`); on a DM they are dropped and the command
says so.

### Why not count the offsets yourself

`--mention "pos:userId:len"` still works, but `pos` and `len` are **UTF-16
code-unit offsets into the message string, not byte offsets**:

```
text  "Em ko biết mở ch ạ @Trần Bích Ngọc"   { pos: 19, len: 15 }
text.slice(19, 34)              === "@Trần Bích Ngọc"   correct
Buffer.from(text).slice(19, 34) -> "h ạ @Trần Bí…"      wrong
```

On accented Vietnamese a hand-counted offset paints the tag over the wrong span.
Use `@[userId]` unless you are computing the offsets programmatically.

## Quote-reply

`--quote <msgId>` sends a real Zalo quote-reply:

```bash
zalo-agent msg send <threadId> "đã nhận ạ" -t 1 --quote <msgId>
```

From engine 4.3.0 the quoted message can be a text, photo, GIF, doodle, voice message,
video, file, sticker, link, contact card or location; before, texts only. A call, a poll
or an event is refused, and so is a picture whose address was never cached.

The quoted message must already be in the local cache — the payload needs its
`cliMsgId` and bubble properties, which appear in no CLI output and live only in
`zalo.db`. A running `listen`/`mcp` daemon caches messages as they arrive; `sync`
and `msg history` backfill older ones:

```bash
zalo-agent msg history <threadId> -t 1 -n 50    # then --quote one of these msgIds
```

> **You cannot quote a message you just sent unless a daemon is running.**
> `msg send` does not write to `zalo.db`, and a group's history fetch may return
> nothing from the same day. So `send` followed by
> `send --quote <that msgId>` fails with no `listen`/`mcp` up — nothing can
> backfill it. Quote an older message, or keep a daemon running.

A message restored by `sync` / `sync-mobile` carries an opaque sender id, so its
quote may show no author; re-fetch that thread with `msg history` first.

## Forwarding

`msg forward` works on **cached** messages. From engine 4.3.0 every kind but a contact
goes out as Zalo's own forward: the receiver sees it as forwarded, and a message that was
itself forwarded keeps its first source. Text keeps its styles. A photo, file, GIF,
doodle, voice message, video or location goes by the address it already has, so
**nothing is uploaded and nothing has to be downloaded first** (before, photos, files,
GIFs and doodles were uploaded again and refused without a downloaded copy).

- When Zalo no longer renews a photo's, file's, GIF's or doodle's address, the copy
  `sync-media` downloaded is uploaded instead (`uploaded: true` in `--json`); without a
  copy the command fails.
- A shared contact goes out as a new contact card.
- A poll, a call or an event is refused, and so is a message whose `cliMsgId`, sender or
  conversation is not cached: it is never sent as plain text instead.
- `--json` adds `sent` (`[{msgId, cliMsgId}]`). `<threadId>` may be `me`.

## Pinning messages

`msg pin <msgId> [threadId]` pins a message to the top of its conversation, as the apps
do: a text, or from engine 4.3.0 also a photo, GIF, doodle, video, file or link. The
message must be cached — the pin carries its `cliMsgId`, sender and what it shows — and `[threadId]` defaults to the conversation it was cached under. `msg unpin`
finds the pin in the conversation's live pin list, so the message need not be
cached, but `[threadId]` is then required; it refuses when the message is not
actually pinned. `msg pins <threadId>` lists what is pinned (engine 4.3.0).

## Reactions

| Code | Reaction | Code | Reaction |
|------|----------|------|----------|
| `:>` | Haha | `:-*` | Kiss |
| `/-heart` | Heart | `:')` | Tears of joy |
| `/-strong` | Like | `/-weak` | Dislike |
| `:o` | Wow | `/-shit` | Poop |
| `:-((` | Cry | | |
| `:-h` | Angry | | |

```bash
zalo-agent msg react <msgId> <threadId> "/-heart"
zalo-agent msg react <msgId> <threadId> --remove     # take back your own reactions (engine 4.3.0)
```

`-c/--cli-msg-id` is the message's cliMsgId. Leave it off and `msg react` looks it up in the local cache by msgId — the cached row must belong to `<threadId>`. If neither has it, **the reaction is refused (exit 1) and nothing is sent**: Zalo accepts a reaction keyed on the msgId alone but never shows it. A running `listen`/`mcp` daemon caches messages as they arrive and `sync` restores older ones; `msg send --json` also reports the clientId that actually went on the wire, and `msg delete`/`msg undo` look it up in the cache the same way.

> **Git Bash / MSYS on Windows:** export `MSYS2_ARG_CONV_EXCL="*"` first. Every
> `/`-prefixed reaction code is otherwise rewritten into a Windows path before the
> CLI sees it — `/-strong` arrives as `C:/Program Files/Git/-strong` and Zalo answers
> `Tham số không hợp lệ` (code 114). Applies to `msg send --react` too.

`send` can also auto-react to the message it just sent via `--react <icon>`.

## Ids per account (engine 3.5.0)

Zalo gives the same person a different user id on each account, so a command that takes a person or a conversation refuses an id this account has never seen, after login and before anything is sent: it exits `1` with `UNKNOWN_TO_ACCOUNT: …` (with `--json`: `{"error", "code": "UNKNOWN_TO_ACCOUNT", "unknownIds"}`), and says how to find the person on this account. Known means a friend, a stored conversation, a cached message's author, the contact book or aliases, one of the account's groups or a member of one (every group read and group event records them, engine 3.5.1), or an id this account just handed out (`friend find`, `friend find-username`, `friend find-phones`, `friend sent-requests`). So `friend find 0901234567` followed by `msg send <the id it printed> "…"` works. `--allow-unknown` skips the check. Checked here: `msg send` (the thread, `@[uid]` mentions, `--mention`), `send-image`, `send-file`, `send-card`, `send-bank`, `send-qr-transfer`, `sticker`, `send-voice`, `send-link`, `send-video`, `react`, `forward`, `history`, `typing`, and since engine 3.5.1 `msg search` (`--thread`, `--from`).

## Known limits

- Sending a **local file** with `msg send-video` is new in engine 3.0.0; sending by URL is the long-established path. If a local upload fails, upload the video somewhere reachable and send its URL.
