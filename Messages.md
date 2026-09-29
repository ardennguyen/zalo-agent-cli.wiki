# Messages (`msg`)

| Command | Description |
|---------|-------------|
| `msg send <threadId> <text> [-t 0\|1] [--md] [--style specs...] [--mention specs...] [--react icon]` | Send text message |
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
| `msg react <msgId> <threadId> <emoji> [-t 0\|1] [-c cliMsgId]` | React to a message (`-c` needed for the reaction to actually appear) |
| `msg delete <msgId> <threadId> [-t 0\|1]` | Delete a message you sent (self-side only) |
| `msg undo <msgId> <threadId> -c cliMsgId [-t 0\|1]` | Recall/undo a message for both sides (Zalo-app-style recall); `-c` is required |
| `msg forward <msgId> <threadId> [-t 0\|1]` | Forward a message |
| `msg history <threadId> [-t 0\|1] [-n limit] [--scan n] [--from-msg-id id] [--timeout ms] [--no-cache]` | Fetch message history (REST + WebSocket fallback for groups, WebSocket for DMs; uses local cache unless `--no-cache`) |

## Message History

| Flag | Default | Description |
|------|---------|-------------|
| `-t, --type <n>` | `0` | `0` = DM, `1` = group |
| `-n, --limit <n>` | `50` | Max most-recent messages to return |
| `--scan <n>` | `2000` | Max raw global messages to scan (WebSocket path only) |
| `--from-msg-id <id>` | — | Anchor message ID to scan older messages from |
| `--timeout <ms>` | `15000` | How long to wait for a response |
| `--no-cache` | `false` | Skip the cache, fetch live, and write anything new back to `zalo.db` |

History is served from the per-account SQLite cache that [`listen`](Listener) populates — see [Local Cache & Sync](Local-Cache-&-Sync). If messages are missing because the listener was offline, run [`sync-mobile --transfer`](Local-Cache-&-Sync) first and confirm the prompt on your phone — that restores history the cache never saw.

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

### Manual style (`--style`)

```bash
# Format: start:len:style
zalo-agent msg send <threadId> "Hello World" --style 0:5:bold 6:5:italic
```

## Mentions

Write `@[userId]` in the message body. It expands to `@Display Name` and the
mention offsets are computed for you. `@[-1]` is `@All`.

```bash
zalo-agent msg send <threadId> "@[-1] please review" -t 1
zalo-agent msg send <threadId> "nhờ @[USER_ID] xem giúp" -t 1
```

The name comes from the local cache (`contacts`, then the most recent sender name
the listener stored). A group member the cache has never seen speak is looked up
once against Zalo and remembered, so the next send costs nothing. If that lookup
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

A message restored by `sync-mobile --transfer` carries an opaque sender id, so its
quote may show no author; re-fetch that thread with `msg history` first.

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
zalo-agent msg react <msgId> <threadId> "/-heart" -c <cliMsgId>
```

`-c/--cli-msg-id` matters: without it the API is called with `cliMsgId` defaulted to `msgId`, which often doesn't register visibly. Get the real one from `listen --json` or `send --json` output — `msg send --json` reports the clientId that actually went on the wire, and `msg delete`/`msg undo` look it up in the local cache on their own.

> **Git Bash / MSYS on Windows:** export `MSYS2_ARG_CONV_EXCL="*"` first. Every
> `/`-prefixed reaction code is otherwise rewritten into a Windows path before the
> CLI sees it — `/-strong` arrives as `C:/Program Files/Git/-strong` and Zalo answers
> `Tham số không hợp lệ` (code 114). Applies to `msg send --react` too.

`send` can also auto-react to the message it just sent via `--react <icon>`.
