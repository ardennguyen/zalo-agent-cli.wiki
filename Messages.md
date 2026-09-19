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
| `msg history <threadId> [-t 0\|1] [-n limit] [--from-msg-id id] [--no-cache]` | Fetch message history (REST + WebSocket fallback for groups, WebSocket for DMs; uses local cache unless `--no-cache`) |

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

`--mention` takes `pos:userId:len` specs; use `userId=-1` for `@All`:

```bash
zalo-agent msg send <threadId> "@All please review" -t 1 --mention "0:-1:4"
```

## Reactions

Codes: `:>` (haha), `/-heart` (heart), `/-strong` (like), `:o` (wow), `:-((`(cry), `:-h` (angry)

```bash
zalo-agent msg react <msgId> <threadId> "/-heart" -c <cliMsgId>
```

`send` can also auto-react to the message it just sent via `--react <icon>`.
