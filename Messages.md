# Messages (`msg`)

| Command | Description |
|---------|-------------|
| `msg send <threadId> <text> [-t 0\|1] [--md] [--style specs...] [--mention specs...] [--quote msgId] [--react icon] [--urgency important\|urgent]` | Send text message |
| `msg send-image <threadId> <paths...> [-t 0\|1] [-m caption]` | Send images |
| `msg send-file <threadId> <paths...> [-t 0\|1] [-m caption]` | Send files |
| `msg send-card <threadId> <userId> [-t 0\|1] [--phone NUM]` | Send contact card |
| `msg send-bank <threadId> <accountNum> -b BANK [-n name] [-t 0\|1]` | Send bank card |
| `msg send-qr-transfer <threadId> <accountNum> -b BANK [-a amount] [-m content] [--template tpl]` | Send VietQR transfer |
| `msg send-voice <threadId> <voiceUrl> [-t 0\|1] [--ttl ms]` | Send voice from URL |
| `msg send-link <threadId> <url> [-m caption] [-t 0\|1]` | Send link with preview |
| `msg send-video <threadId> <videoUrl> --thumb <url> [-m caption] [-d ms] [-W px] [-H px]` | Send video from URL |
| `msg sticker <threadId> <keyword> [-t 0\|1]` | Search and send sticker |
| `msg sticker-list <keyword>` | Search stickers (returns IDs) |
| `msg sticker-detail <stickerIds...>` | Get sticker details |
| `msg sticker-category <categoryId>` | Get sticker category |
| `msg react <msgId> <threadId> <emoji> [-t 0\|1] [-c cliMsgId]` | React to a message (the `cliMsgId` comes from the local cache when `-c` is omitted; refused when neither has it) |
| `msg delete <msgId> <threadId> [-t 0\|1] [-c cliMsgId] [--everyone]` | Delete a message from your own view only; `--everyone` is a moderator delete of someone else's message in a group |
| `msg undo <msgId> <threadId> [-t 0\|1] [-c cliMsgId]` | Recall/undo a message for both sides (Zalo-app-style recall); the `cliMsgId` comes from the local cache when `-c` is omitted |
| `msg forward <msgId> <threadId> [-t 0\|1]` | Forward a **cached** message (see below) |
| `msg pin <msgId> [threadId] [-t 0\|1]` | Pin a cached text message to the top of its conversation |
| `msg unpin <msgId> [threadId] [-t 0\|1]` | Unpin a message |
| `msg history <threadId> [-t 0\|1] [-n limit] [--scan n] [--from-msg-id id] [--timeout ms] [--no-cache]` | Fetch message history (from the local cache first; otherwise live — groups ask Zalo's cloud-message store and fall back to WebSocket, DMs use WebSocket) |
| `msg typing <threadId> [-t 0\|1]` | Show the "typing…" indicator in a conversation |
| `msg report <threadId> -r <sensitive\|annoy\|fraud\|other> [-c text] [-t 0\|1]` | Report a user (`-t 0`) or a group (`-t 1`) to Zalo; `-c` is required with `other` and refused otherwise |
| `msg link-preview <url>` | The preview Zalo would show for a link (title, description, thumbnail) |
| `msg scan-url <url>` | Ask Zalo whether a URL is safe to open |

Every `msg` subcommand that takes a thread accepts **`me`** for My Documents ("Cloud của tôi"), your own cloud chat. It resolves to that chat's own id as a 1-1 thread; passing your own uid does the same, with a notice. `me` with `-t 1` is refused.

## Message History

| Flag | Default | Description |
|------|---------|-------------|
| `-t, --type <n>` | `0` | `0` = DM, `1` = group |
| `-n, --limit <n>` | `50` | Max most-recent messages to return |
| `--scan <n>` | `2000` | Max raw global messages to scan (WebSocket path only) |
| `--from-msg-id <id>` | — | Anchor message ID to scan older messages from |
| `--timeout <ms>` | `15000` | How long to wait for a response |
| `--no-cache` | `false` | Skip the cache, fetch live, and add anything `zalo.db` lacked (a cached row is never changed) |

History is served from the per-account SQLite cache that [`listen`](Listener) and `mcp start` populate — see [Local Cache & Sync](Local-Cache-&-Sync). A running daemon catches up by itself on what it missed while disconnected; for what it cannot reach, and for older history, run [`zalo-agent sync`](Local-Cache-&-Sync) and confirm the prompt on your phone — that restores history the cache never saw. The live fetch reaches back only to this login (for a group, `filtered: true` in `--json` says Zalo withheld older messages). Whatever it fetches that the cache lacks is added — by the daemon itself when one is running, since it is the account's one writer.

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

### Long messages (engine 2.5.8+)

Zalo refuses one oversized message (a plain text past 3000 characters, or a styled one whose text plus style data passes about 3 KB; a Chinese, Japanese, Korean, Thai or Hindi character is 3 bytes, a Cyrillic or Arabic one 2, and every bullet or bold word adds style data). Zalo Web never sends one: it cuts the text and sends the parts in order. `msg send` does the same: a text over 3000 bytes is split at a newline, else a sentence end or a space (the sentence marks of other scripts count too, such as `。` `।` `؟` `។`; from engine 2.5.9), never inside a character (an emoji, a flag, a Thai or Devanagari syllable with its marks) or an `@mention`, and the parts go out 300 ms apart. `--urgency` and `--quote` apply to the first part; if Zalo refuses a part the rest are not sent and the error says how many already went out. A text that fits is sent exactly as written. With `--json` the reply adds `splitInto` and `parts[]` (`msgId`, `cliMsgId` of each).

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

**Text messages only.** Zalo has no native quote for a sticker, photo or file, and
the command refuses those with a clear message rather than failing inside the API.

The quoted message must already be in the local cache — the payload needs its
`cliMsgId` and bubble properties, which appear in no CLI output and live only in
`zalo.db`. A running `listen`/`mcp` daemon caches messages as they arrive; `sync`
and `msg history` backfill older ones:

```bash
zalo-agent msg history <threadId> -t 1 -n 50    # then --quote one of these msgIds
```

> **You cannot quote a message you just sent unless a daemon is running.**
> `msg send` does not write to `zalo.db`, and a group's history endpoint has been
> measured returning nothing from the same day. So `send` followed by
> `send --quote <that msgId>` fails with no `listen`/`mcp` up — nothing can
> backfill it. Quote an older message, or keep a daemon running.

A message restored by `sync` / `sync-mobile` carries an opaque sender id, so its
quote may show no author; re-fetch that thread with `msg history` first.

## Forwarding

`msg forward` works on **cached** messages. Text goes out as a real forward, with
Zalo's "forwarded" badge. Cards, stickers, links, videos and voice notes are rebuilt
from the cached payload; photos, files, GIFs and doodles are re-uploaded from the
local copy, so they are refused unless `sync-media` has downloaded that attachment.
A caption on the original is dropped, and a forward that cannot be built faithfully
is refused rather than sent as plain text. `<threadId>` may be `me`.

## Pinning messages

`msg pin <msgId> [threadId]` pins a text message to the top of its conversation, as
the apps do. The message must be cached — the pin carries its `cliMsgId`, sender and
text — and `[threadId]` defaults to the conversation it was cached under. `msg unpin`
finds the pin in the conversation's live pin list, so the message need not be
cached, but `[threadId]` is then required; it refuses when the message is not
actually pinned.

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
```

`-c/--cli-msg-id` is the message's cliMsgId. Leave it off and `msg react` looks it up in the local cache by msgId — the cached row must belong to `<threadId>`. If neither has it, **the reaction is refused (exit 1) and nothing is sent**: Zalo accepts a reaction keyed on the msgId alone but never shows it. A running `listen`/`mcp` daemon caches messages as they arrive and `sync` restores older ones; `msg send --json` also reports the clientId that actually went on the wire, and `msg delete`/`msg undo` look it up in the cache the same way.

> **Git Bash / MSYS on Windows:** export `MSYS2_ARG_CONV_EXCL="*"` first. Every
> `/`-prefixed reaction code is otherwise rewritten into a Windows path before the
> CLI sees it — `/-strong` arrives as `C:/Program Files/Git/-strong` and Zalo answers
> `Tham số không hợp lệ` (code 114). Applies to `msg send --react` too.

`send` can also auto-react to the message it just sent via `--react <icon>`.
