# Tin Nhắn (`msg`)

| Lệnh | Mô tả |
|------|-------|
| `msg send <threadId> <text> [-t 0\|1] [--md] [--style specs...]` | Gửi tin nhắn văn bản |
| `msg send-image <threadId> <paths...> [-t 0\|1] [-m caption]` | Gửi hình ảnh |
| `msg send-file <threadId> <paths...> [-t 0\|1] [-m caption]` | Gửi file |
| `msg send-card <threadId> <userId> [-t 0\|1] [--phone NUM]` | Gửi danh thiếp liên hệ |
| `msg send-bank <threadId> <accountNum> -b BANK [-n name] [-t 0\|1]` | Gửi thẻ chuyển khoản |
| `msg send-qr-transfer <threadId> <accountNum> -b BANK [-a amount] [-m content] [--template tpl]` | Gửi VietQR chuyển khoản |
| `msg send-voice <threadId> <voiceUrl> [-t 0\|1] [--ttl ms]` | Gửi tin nhắn thoại từ URL |
| `msg send-link <threadId> <url> [-m caption] [-t 0\|1]` | Gửi link kèm xem trước |
| `msg send-video <threadId> <videoUrl> --thumb <url> [-m caption] [-d ms] [-W px] [-H px]` | Gửi video từ URL |
| `msg sticker <threadId> <keyword> [-t 0\|1]` | Tìm và gửi nhãn dán |
| `msg sticker-list <keyword>` | Tìm nhãn dán (trả về danh sách ID) |
| `msg sticker-detail <stickerIds...>` | Xem chi tiết nhãn dán |
| `msg sticker-category <categoryId>` | Xem danh mục nhãn dán |
| `msg react <msgId> <threadId> <emoji> [-t 0\|1]` | Thả cảm xúc tin nhắn |
| `msg delete <msgId> <threadId> [-t 0\|1]` | Xóa tin nhắn |
| `msg forward <msgId> <threadId> [-t 0\|1]` | Chuyển tiếp tin nhắn |

## Định Dạng Văn Bản

### Chế độ Markdown (`--md`)

```bash
zalo-agent msg send <threadId> "**Đậm** *Nghiêng* __Gạch dưới__ ~~Gạch ngang~~ {red:Đỏ} {big:TO}" --md
```

| Cú pháp | Kiểu |
|---------|------|
| `**text**` | Đậm |
| `*text*` | Nghiêng |
| `__text__` | Gạch dưới |
| `~~text~~` | Gạch ngang |
| `{red:text}` | Màu đỏ |
| `{orange:text}` | Màu cam |
| `{yellow:text}` | Màu vàng |
| `{green:text}` | Màu xanh lá |
| `{big:text}` | Cỡ chữ lớn |
| `{small:text}` | Cỡ chữ nhỏ |

### Định dạng thủ công (`--style`)

```bash
# Định dạng: start:len:style
zalo-agent msg send <threadId> "Hello World" --style 0:5:bold 6:5:italic
```

## Cảm Xúc

Mã cảm xúc: `:>` (haha), `/-heart` (tim), `/-strong` (thích), `:o` (wow), `:-((`(khóc), `:-h` (tức giận)

```bash
zalo-agent msg react <msgId> <threadId> "/-heart"
```
