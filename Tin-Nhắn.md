# Tin Nhắn (`msg`)

| Lệnh | Mô tả |
|------|-------|
| `msg send <threadId> <text> [-t 0\|1] [--md] [--style specs...] [--mention specs...] [--react icon]` | Gửi tin nhắn văn bản |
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
| `msg react <msgId> <threadId> <emoji> [-t 0\|1] [-c cliMsgId]` | Thả cảm xúc tin nhắn (cần `-c` để cảm xúc thực sự hiển thị) |
| `msg delete <msgId> <threadId> [-t 0\|1]` | Xóa tin nhắn (chỉ phía mình gửi) |
| `msg undo <msgId> <threadId> -c cliMsgId [-t 0\|1]` | Thu hồi tin nhắn cho cả hai phía (giống thu hồi trên app Zalo); bắt buộc có `-c` |
| `msg forward <msgId> <threadId> [-t 0\|1]` | Chuyển tiếp tin nhắn |
| `msg history <threadId> [-t 0\|1] [-n limit] [--scan n] [--from-msg-id id] [--timeout ms] [--no-cache]` | Lấy lịch sử tin nhắn (REST + fallback WebSocket cho nhóm, WebSocket cho DM; dùng cache cục bộ trừ khi có `--no-cache`) |

## Lịch Sử Tin Nhắn

| Flag | Mặc định | Mô tả |
|------|----------|-------|
| `-t, --type <n>` | `0` | `0` = cá nhân, `1` = nhóm |
| `-n, --limit <n>` | `50` | Số tin gần nhất tối đa |
| `--scan <n>` | `2000` | Số tin thô tối đa được quét (chỉ đường WebSocket) |
| `--from-msg-id <id>` | — | ID tin làm mốc để quét ngược về trước |
| `--timeout <ms>` | `15000` | Thời gian chờ phản hồi |
| `--no-cache` | `false` | Bỏ qua cache, lấy trực tiếp và ghi phần mới vào `zalo.db` |

Lịch sử được đọc từ cache SQLite riêng của tài khoản, do [`listen`](Lắng-Nghe) ghi vào — xem [Bộ nhớ đệm & Đồng bộ](Bộ-Nhớ-Đệm-&-Đồng-Bộ). Nếu thiếu tin do listener đã tắt, hãy chạy [`sync-mobile --transfer`](Bộ-Nhớ-Đệm-&-Đồng-Bộ) trước và xác nhận thông báo trên điện thoại — đó là cách khôi phục lịch sử mà cache chưa từng thấy.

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

## Nhắc Tên (Mention)

Viết `@[userId]` ngay trong nội dung tin nhắn. Nó sẽ được thay bằng
`@Tên Hiển Thị` và vị trí của mention được tính tự động. `@[-1]` là `@All`.

```bash
zalo-agent msg send <threadId> "@[-1] vui lòng xem" -t 1
zalo-agent msg send <threadId> "nhờ @[USER_ID] xem giúp" -t 1
```

Tên được lấy từ bộ nhớ đệm cục bộ (bảng `contacts`, rồi đến tên người gửi gần nhất
mà `listen` đã lưu). Thành viên nhóm chưa từng nhắn tin sẽ được tra cứu một lần từ
Zalo rồi ghi nhớ lại, nên lần gửi sau không cần gọi nữa. Nếu không tra cứu được thì
mention dùng chính userId — vẫn hợp lệ, chỉ là không có tên.

Mention chỉ áp dụng cho nhóm (`-t 1`); với tin nhắn 1-1 chúng bị bỏ qua và lệnh sẽ
cảnh báo.

### Vì sao không nên tự đếm vị trí

`--mention "pos:userId:len"` vẫn dùng được, nhưng `pos` và `len` là **offset theo
đơn vị mã UTF-16 trong chuỗi tin nhắn, không phải offset theo byte**:

```
text  "Em ko biết mở ch ạ @Trần Bích Ngọc"   { pos: 19, len: 15 }
text.slice(19, 34)              === "@Trần Bích Ngọc"   đúng
Buffer.from(text).slice(19, 34) -> "h ạ @Trần Bí…"      sai
```

Với tiếng Việt có dấu, đếm tay gần như chắc chắn làm thẻ tag phủ sai đoạn chữ. Hãy
dùng `@[userId]`, trừ khi bạn tự tính offset bằng chương trình.

## Trả Lời Trích Dẫn (Quote)

`--quote <msgId>` gửi một tin trả lời trích dẫn đúng chuẩn Zalo:

```bash
zalo-agent msg send <threadId> "đã nhận ạ" -t 1 --quote <msgId>
```

**Chỉ áp dụng cho tin nhắn văn bản.** Zalo không hỗ trợ trích dẫn sticker, hình ảnh
hay file, và lệnh sẽ báo rõ thay vì để lỗi phát sinh từ bên trong API.

Tin được trích dẫn phải có sẵn trong bộ nhớ đệm cục bộ — payload cần `cliMsgId` và
thuộc tính bong bóng chat của tin đó, vốn không xuất hiện ở bất kỳ output nào của
CLI mà chỉ nằm trong `zalo.db`. Daemon `listen`/`mcp` đang chạy sẽ lưu tin ngay khi
chúng đến; `sync` và `msg history` chỉ bổ sung các tin cũ hơn:

```bash
zalo-agent msg history <threadId> -t 1 -n 50    # rồi --quote một trong các msgId này
```

> **Không thể trích dẫn tin bạn vừa gửi nếu không có daemon đang chạy.**
> `msg send` không ghi vào `zalo.db`, và endpoint lịch sử của nhóm đã được đo là
> không trả về tin nào trong cùng ngày. Vì vậy `send` rồi `send --quote <msgId đó>`
> sẽ thất bại khi không có `listen`/`mcp` — không có gì bổ sung tin đó vào cache
> được. Hãy trích dẫn một tin cũ hơn, hoặc giữ daemon chạy.

Tin được khôi phục bằng `sync-mobile --transfer` mang id người gửi dạng mã hoá, nên
phần trích dẫn có thể không hiện tên tác giả; hãy tải lại hội thoại đó bằng
`msg history` trước.

## Cảm Xúc

| Mã | Cảm xúc | Mã | Cảm xúc |
|----|---------|----|---------|
| `:>` | Haha | `:-*` | Hôn |
| `/-heart` | Tim | `:')` | Cười ra nước mắt |
| `/-strong` | Thích | `/-weak` | Không thích |
| `:o` | Wow | `/-shit` | Phân |
| `:-((` | Khóc | | |
| `:-h` | Tức giận | | |

```bash
zalo-agent msg react <msgId> <threadId> "/-heart" -c <cliMsgId>
```

`-c/--cli-msg-id` rất quan trọng: không có nó thì API được gọi với `cliMsgId` mặc định bằng `msgId`, và cảm xúc thường không hiện ra. Lấy giá trị thật từ output của `listen --json` hoặc `send --json` — `msg send --json` trả về đúng clientId đã được gửi lên, còn `msg delete`/`msg undo` tự tra cứu giá trị này trong bộ nhớ đệm cục bộ.

> **Git Bash / MSYS trên Windows:** hãy export `MSYS2_ARG_CONV_EXCL="*"` trước. Nếu
> không, mọi mã cảm xúc bắt đầu bằng `/` sẽ bị đổi thành đường dẫn Windows trước khi
> CLI nhận được — `/-strong` đến API dưới dạng `C:/Program Files/Git/-strong` và Zalo
> trả về `Tham số không hợp lệ` (mã 114). Áp dụng cho cả `msg send --react`.

`send` cũng có thể tự thả cảm xúc lên tin vừa gửi qua `--react <icon>`.
