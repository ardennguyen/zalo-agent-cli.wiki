# Tin Nhắn (`msg`)

| Lệnh | Mô tả |
|------|-------|
| `msg send <threadId> <text> [-t 0\|1] [--md] [--style specs...] [--mention specs...] [--quote msgId] [--react icon] [--urgency important\|urgent]` | Gửi tin nhắn văn bản |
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
| `msg react <msgId> <threadId> <emoji> [-t 0\|1] [-c cliMsgId]` | Thả cảm xúc tin nhắn (không có `-c` thì `cliMsgId` được lấy từ cache cục bộ; cả hai đều không có thì bị từ chối) |
| `msg delete <msgId> <threadId> [-t 0\|1] [-c cliMsgId] [--everyone]` | Xóa tin nhắn chỉ ở phía mình; `--everyone` xóa tin của người khác trong nhóm bằng quyền quản trị |
| `msg undo <msgId> <threadId> [-t 0\|1] [-c cliMsgId]` | Thu hồi tin nhắn cho cả hai phía (giống thu hồi trên app Zalo); không có `-c` thì `cliMsgId` được lấy từ cache cục bộ |
| `msg forward <msgId> <threadId> [-t 0\|1]` | Chuyển tiếp một tin **đã có trong cache** (xem bên dưới) |
| `msg pin <msgId> [threadId] [-t 0\|1]` | Ghim một tin văn bản đã có trong cache lên đầu hội thoại |
| `msg unpin <msgId> [threadId] [-t 0\|1]` | Bỏ ghim tin nhắn |
| `msg history <threadId> [-t 0\|1] [-n limit] [--scan n] [--from-msg-id id] [--timeout ms] [--no-cache]` | Lấy lịch sử tin nhắn (đọc cache cục bộ trước; nếu không thì lấy trực tiếp — nhóm hỏi kho tin nhắn đám mây của Zalo rồi fallback sang WebSocket, DM dùng WebSocket) |
| `msg typing <threadId> [-t 0\|1]` | Hiện "đang soạn tin…" trong hội thoại |
| `msg report <threadId> -r <sensitive\|annoy\|fraud\|other> [-c text] [-t 0\|1]` | Báo cáo người dùng (`-t 0`) hoặc nhóm (`-t 1`) lên Zalo; `-c` bắt buộc với `other`, các lý do khác không nhận `-c` |
| `msg link-preview <url>` | Xem trước liên kết như Zalo hiển thị (tiêu đề, mô tả, ảnh nhỏ) |
| `msg scan-url <url>` | Hỏi Zalo xem URL có an toàn không |

Mọi lệnh con `msg` nhận thread đều chấp nhận **`me`** cho My Documents ("Cloud của tôi"), khung chat lưu trữ của riêng bạn. `me` được chuyển thành id riêng của khung chat đó, dạng thread 1-1; truyền uid của chính bạn cũng có tác dụng tương tự, kèm một thông báo. `me` đi cùng `-t 1` sẽ bị từ chối.

## Lịch Sử Tin Nhắn

| Flag | Mặc định | Mô tả |
|------|----------|-------|
| `-t, --type <n>` | `0` | `0` = cá nhân, `1` = nhóm |
| `-n, --limit <n>` | `50` | Số tin gần nhất tối đa |
| `--scan <n>` | `2000` | Số tin thô tối đa được quét (chỉ đường WebSocket) |
| `--from-msg-id <id>` | — | ID tin làm mốc để quét ngược về trước |
| `--timeout <ms>` | `15000` | Thời gian chờ phản hồi |
| `--no-cache` | `false` | Bỏ qua cache, lấy trực tiếp và thêm những tin `zalo.db` chưa có (không bao giờ sửa dòng đã lưu) |

Lịch sử được đọc từ cache SQLite riêng của tài khoản, do [`listen`](Lắng-Nghe) và `mcp start` ghi vào — xem [Bộ nhớ đệm & Đồng bộ](Bộ-Nhớ-Đệm-&-Đồng-Bộ). Daemon đang chạy tự lấy bù những gì bị lỡ trong lúc mất kết nối; với phần nó không lấy lại được, và với lịch sử cũ hơn, hãy chạy [`zalo-agent sync`](Bộ-Nhớ-Đệm-&-Đồng-Bộ) và xác nhận thông báo trên điện thoại — đó là cách khôi phục lịch sử mà cache chưa từng thấy. Phần lấy trực tiếp chỉ đi được tới lần đăng nhập này (với nhóm, `filtered: true` trong `--json` cho biết Zalo đã giữ lại các tin cũ hơn). Những tin lấy về mà cache chưa có sẽ được thêm vào — do chính daemon ghi khi có daemon đang chạy, vì nó là tiến trình duy nhất được ghi vào cache của tài khoản.

## Mức độ khẩn (`--urgency`)

`--urgency important|urgent` đánh dấu tin nhắn giống tuỳ chọn Quan trọng/Khẩn cấp trong app. Không phân biệt hoa/thường và chỉ áp dụng cho `send`; giá trị khác bị từ chối trước khi gửi bất cứ thứ gì.

```bash
zalo-agent msg send <threadId> "Server đang sập" -t 1 --urgency urgent
```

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

### Markdown thật (`--markdown`, engine 2.5.6+)

Zalo hiển thị nguyên văn `**đậm**` và `- mục` khi gõ, vì chữ đậm, gạch đầu dòng và tiêu đề chỉ tồn tại dưới dạng các khoảng style. `--markdown` chuyển Markdown thật (không phải cú pháp `--md` ở trên, nơi `__x__` là gạch chân):

```bash
zalo-agent msg send <threadId> --markdown "# Báo cáo
- **3** đơn đã xong
- *2* đơn đang chờ
Xem [chi tiết](https://example.com)"
```

`**đậm**`/`__đậm__`, `*nghiêng*`/`_nghiêng_`, `~~gạch~~`, tiêu đề `#` (in đậm; `#` và `##` còn to hơn), gạch đầu dòng `-` `*` `+` (gạch đầu dòng thật, mục lồng nhau được thụt vào), danh sách `1.` (giữ nguyên số), `> trích dẫn`, mã, `[chữ](url)` (thành `chữ (url)`), `{red:chữ}`. Văn bản không phải Markdown (`snake_case`, `2 * 3 * 4`) được giữ nguyên. `ZALO_SEND_FORMAT=markdown` đặt nó làm mặc định cho CLI; tool MCP `zalo_send_message` mặc định đã chuyển đổi.

### Định dạng thủ công (`--style`)

```bash
# Định dạng: start:len:style
zalo-agent msg send <threadId> "Hello World" --style 0:5:bold 6:5:italic
```

### Tin nhắn dài (engine 2.5.8+)

Zalo từ chối một tin quá lớn (văn bản thuần quá 3000 ký tự, hoặc tin có định dạng mà chữ cộng dữ liệu style vượt khoảng 3 KB; một chữ Hán, Nhật, Hàn, Thái hay Hindi là 3 byte, một chữ Kirin hay Ả Rập là 2, mỗi gạch đầu dòng hay chữ đậm thêm dữ liệu style). Zalo Web không bao giờ gửi tin như vậy: nó cắt rồi gửi lần lượt các phần. `msg send` làm đúng như thế: văn bản quá 3000 byte được cắt ở dòng mới, không có thì ở cuối câu hoặc dấu cách (cả dấu câu của các chữ viết khác như `。` `।` `؟` `។`; từ engine 2.5.9), không bao giờ cắt giữa một ký tự (emoji, lá cờ, âm tiết Thái hay Devanagari cùng dấu của nó) hay `@mention`, và các phần được gửi cách nhau 300 ms. `--urgency` và `--quote` chỉ áp dụng cho phần đầu; nếu Zalo từ chối một phần thì các phần sau không được gửi và thông báo lỗi nêu đã gửi được mấy phần. Văn bản vừa một tin được gửi nguyên văn. Với `--json`, kết quả có thêm `splitInto` và `parts[]` (`msgId`, `cliMsgId` của từng phần).

## Nhắc Tên (Mention)

Viết `@[userId]` ngay trong nội dung tin nhắn. Nó sẽ được thay bằng
`@Tên Hiển Thị` và vị trí của mention được tính tự động. `@[-1]` là `@All`.

```bash
zalo-agent msg send <threadId> "@[-1] vui lòng xem" -t 1
zalo-agent msg send <threadId> "nhờ @[USER_ID] xem giúp" -t 1
```

Tên được lấy từ bộ nhớ đệm cục bộ (bảng `contacts`, rồi đến tên người gửi gần nhất
mà `listen` đã lưu). Thành viên nhóm chưa từng nhắn tin sẽ được tra cứu từ Zalo cho
lần gửi đó. `msg send` không ghi gì vào cache, nên mỗi lần gửi lại phải tra cứu, cho
tới khi listener hoặc một lần sync biết được tên. Nếu không tra cứu được thì mention
dùng chính userId — vẫn hợp lệ, chỉ là không có tên.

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

Tin được khôi phục bằng `sync` / `sync-mobile` mang id người gửi dạng mã hoá, nên
phần trích dẫn có thể không hiện tên tác giả; hãy tải lại hội thoại đó bằng
`msg history` trước.

## Chuyển Tiếp

`msg forward` chỉ làm việc với tin **đã có trong cache**. Tin văn bản được chuyển tiếp
thật sự, kèm nhãn "đã chuyển tiếp" của Zalo. Danh thiếp, sticker, link, video và tin
thoại được dựng lại từ dữ liệu đã lưu; còn ảnh, file, GIF và hình vẽ tay được tải lên
lại từ bản sao cục bộ, nên sẽ bị từ chối nếu `sync-media` chưa tải file đính kèm đó
về. Chú thích của tin gốc bị bỏ đi, và tin nào không thể dựng lại đúng thì bị từ chối
thay vì gửi dưới dạng văn bản thường. `<threadId>` có thể là `me`.

## Ghim Tin Nhắn

`msg pin <msgId> [threadId]` ghim một tin văn bản lên đầu hội thoại, giống trong app.
Tin phải có sẵn trong cache — lệnh ghim mang theo `cliMsgId`, người gửi và nội dung
của tin — và `[threadId]` mặc định là hội thoại mà tin được lưu trong đó. `msg unpin`
tìm tin ghim trong danh sách ghim trực tiếp của hội thoại, nên tin không cần có trong
cache, nhưng khi đó bắt buộc phải có `[threadId]`; lệnh từ chối nếu tin đó thật ra
không được ghim.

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
zalo-agent msg react <msgId> <threadId> "/-heart"
```

`-c/--cli-msg-id` là cliMsgId của tin nhắn. Nếu bỏ trống, `msg react` tra cứu nó trong bộ nhớ đệm cục bộ theo msgId — dòng đã lưu phải thuộc đúng `<threadId>`. Nếu cả hai đều không có, **cảm xúc bị từ chối (mã thoát 1) và không có gì được gửi**: Zalo vẫn nhận một cảm xúc chỉ kèm msgId nhưng không bao giờ hiển thị nó. Daemon `listen`/`mcp` đang chạy sẽ lưu tin ngay khi chúng đến, còn `sync` khôi phục các tin cũ hơn; `msg send --json` cũng trả về đúng clientId đã được gửi lên, và `msg delete`/`msg undo` tra cứu giá trị này trong cache theo cùng cách.

> **Git Bash / MSYS trên Windows:** hãy export `MSYS2_ARG_CONV_EXCL="*"` trước. Nếu
> không, mọi mã cảm xúc bắt đầu bằng `/` sẽ bị đổi thành đường dẫn Windows trước khi
> CLI nhận được — `/-strong` đến API dưới dạng `C:/Program Files/Git/-strong` và Zalo
> trả về `Tham số không hợp lệ` (mã 114). Áp dụng cho cả `msg send --react`.

`send` cũng có thể tự thả cảm xúc lên tin vừa gửi qua `--react <icon>`.
