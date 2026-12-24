# Tin Nhắn (`msg`)

> **Hỏi trước (engine 3.0.0):** `msg undo` và `msg delete`. Mỗi lệnh chỉ thực hiện khi có `-y, --yes`; `--dry-run` để xem trước, thiếu cả hai thì không gửi gì và lệnh thoát với mã 2. Xem [Xác nhận trước thao tác phá hủy](Home#xác-nhận-trước-thao-tác-phá-hủy).

| Lệnh | Mô tả |
|------|-------|
| `msg send <threadId> <text> [-t 0\|1] [--md\|--markdown] [--style specs...] [--mention specs...] [--quote msgId] [--react icon] [--urgency important\|urgent]` | Gửi tin nhắn văn bản |
| `msg send-image <threadId> <paths...> [-t 0\|1] [-m caption] [--upload-timeout ms]` | Gửi hình ảnh, đã xóa EXIF và siêu dữ liệu khác (vị trí, máy ảnh) trước khi tải lên như Zalo vẫn làm (engine 3.0.1) (jpg/jpeg/png/webp/gif hiện ngay trong khung chat; định dạng khác đến dưới dạng file) |
| `msg send-file <threadId> <paths...> [-t 0\|1] [-m caption] [--upload-timeout ms]` | Gửi file (docx, pdf, zip, …). Được giao cho daemon `listen` / `mcp start` đang chạy nếu có; `--upload-timeout` (mặc định 120000) là thời gian chờ Zalo xác nhận tải lên |
| `msg send-card <threadId> <userId> [-t 0\|1] [--phone NUM]` | Gửi danh thiếp liên hệ |
| `msg send-bank <threadId> <accountNum> -b BANK [-n name] [-t 0\|1]` | Gửi thẻ chuyển khoản |
| `msg send-qr-transfer <threadId> <accountNum> -b BANK [-a amount] [-m content] [--template tpl] [-t 0\|1]` | Gửi VietQR chuyển khoản |
| `msg send-voice <threadId> <url\|file> [-t 0\|1] [--ttl ms] [--upload-timeout s]` | Gửi tin nhắn thoại từ URL hoặc tệp `.aac`/`.m4a` trên máy (tải lên trước; engine 3.9.2) |
| `msg send-link <threadId> <url> [-m caption] [-t 0\|1]` | Gửi link kèm xem trước |
| `msg send-video <threadId> <videoUrlOrFile> --thumb <urlOrFile> [-t 0\|1] [-m caption] [-d ms] [-W px] [-H px] [--upload-timeout ms]` | Gửi video từ URL hoặc, từ engine 3.0.0, từ tệp cục bộ: tệp được tải lên theo từng phần (qua socket của daemon đang chạy nếu có), ảnh `--thumb` cục bộ được tải lên như một ảnh, và tin đến nơi dưới dạng video, như Zalo gửi. `-W`/`-H` mặc định 1280×720 |
| `msg sticker <threadId> <keyword> [-t 0\|1]` | Tìm và gửi nhãn dán |
| `msg sticker <threadId> --id <stickerId> [-t 0\|1]` | Gửi đúng một nhãn dán (engine 4.1.0) |
| `msg sticker-list <keyword>` | Tìm nhãn dán (trả về danh sách ID) |
| `msg sticker-detail <stickerIds...>` | Xem chi tiết nhãn dán |
| `msg sticker-category <categoryId>` | Xem danh mục nhãn dán |
| `msg react <msgId> <threadId> <emoji> [-t 0\|1] [-c cliMsgId]` | Thả cảm xúc tin nhắn (không có `-c` thì `cliMsgId` được lấy từ cache cục bộ; cả hai đều không có thì bị từ chối) |
| `msg delete <msgId> <threadId> [-t 0\|1] [-c cliMsgId] [--uid-from id] [--everyone] [-y\|--dry-run]` | Xóa tin nhắn chỉ ở phía mình; `--everyone` xóa tin của người khác trong nhóm bằng quyền quản trị. Hỏi trước |
| `msg undo <msgId> <threadId> [-t 0\|1] [-c cliMsgId] [-y\|--dry-run]` | Thu hồi tin nhắn cho cả hai phía (giống thu hồi trên app Zalo); không có `-c` thì `cliMsgId` được lấy từ cache cục bộ. Quá thời hạn thu hồi thì lệnh báo `The recall window for this message has passed`. Hỏi trước |
| `msg forward <msgId> <threadId> [-t 0\|1]` | Chuyển tiếp một tin **đã có trong cache** (xem bên dưới) |
| `msg pin <msgId> [threadId] [-t 0\|1]` | Ghim một tin văn bản đã có trong cache lên đầu hội thoại |
| `msg unpin <msgId> [threadId] [-t 0\|1]` | Bỏ ghim tin nhắn |
| `msg history <threadId> [-t 0\|1] [-n limit] [--scan [n]] [--from-msg-id id] [--timeout ms] [--no-cache] [--since date] [--until date] [--last period] [--include-hidden] [--pin-stdin]` | Lấy lịch sử tin nhắn, mặc định lấy tất cả (engine 3.0.0): đọc cache cục bộ trước; nếu không thì nhóm lật kho tin nhắn đám mây của Zalo lùi đến hết rồi fallback sang WebSocket; DM chỉ đọc cache trừ khi có `--scan` (**thay đổi không tương thích** ở 3.0.0). Có khoảng thời gian thì in mọi tin trong cache thuộc khoảng đó, từ cũ đến mới (engine 3.0.0, xem bên dưới) |
| `msg search <query> [-t thread] [--from sender\|me] [--since date] [--until date] [--last period] [--type types] [-n limit] [--cursor c] [--context n] [--exact]` | Tìm trong cache tin nhắn cục bộ, bỏ qua dấu và chữ hoa/thường; không cần đăng nhập, không dùng mạng (engine 3.0.0, xem bên dưới) |
| `msg media <msgId> [--out file] [--stdout] [--deliver tempfile\|link\|inline] [--open]` | Lấy ảnh, tin thoại, video hoặc file trong cache, đã giải mã (engine 3.0.0, xem bên dưới) |
| `msg typing <threadId> [-t 0\|1]` | Hiện "đang soạn tin…" trong hội thoại. Không bao giờ gửi cho người lạ trong hội thoại 1-1 khi đã biết danh sách bạn bè (xem bên dưới) |
| `msg seen <threadId> [msgIds...] [-t 0\|1] [--read]` | Cần `--read` (engine 3.8.0; không có thì không gửi gì và cuộc trò chuyện vẫn chưa đọc). Đánh dấu đã xem các tin đến trong cache được chọn (hoặc tin mới nhất), không đụng tới dấu chưa đọc (engine 3.0.0, xem bên dưới) |
| `msg report <threadId> -r <sensitive\|annoy\|fraud\|other> [-c text] [-t 0\|1]` | Báo cáo người dùng (`-t 0`) hoặc nhóm (`-t 1`) lên Zalo; `-c` bắt buộc với `other`, các lý do khác không nhận `-c` |
| `msg link-preview <url>` | Xem trước liên kết như Zalo hiển thị (tiêu đề, mô tả, ảnh nhỏ) |
| `msg scan-url <url>` | Hỏi Zalo xem URL có an toàn không |

**27 lệnh.**

Mọi lệnh con `msg` nhận thread đều chấp nhận **`me`** cho My Documents ("Cloud của tôi"), khung chat lưu trữ của riêng bạn. `me` được chuyển thành id riêng của khung chat đó, dạng thread 1-1; truyền uid của chính bạn cũng có tác dụng tương tự, kèm một thông báo. `me` đi cùng `-t 1` sẽ bị từ chối.

**Nhóm mà tài khoản đã rời bị từ chối trước khi gửi bất cứ thứ gì** (engine 3.0.0). `msg send` và các lệnh gửi khác kiểm tra cache cục bộ trước: khi tài khoản đã rời nhóm, bị mời ra hoặc bị chặn khỏi nhóm, hay nhóm đã giải tán, lệnh thoát mã 1 với `Group <id> is gone: … Nothing was sent.` Nếu tài khoản được thêm lại vào nhóm, tin nhắn tiếp theo hoặc sự kiện tham gia nhóm sẽ xóa trạng thái này. Xem [Nhóm](Nhóm#rời-nhóm-thì-lịch-sử-cục-bộ-bị-xóa-engine-300).

**Người được gọi bằng biệt danh bạn đặt trước tiên** (engine 3.0.0): `msg history`, `msg search` và `--json` của chúng gọi mỗi người gửi bằng biệt danh chủ tài khoản đã đặt, rồi tới tên liên hệ (engine 3.4.2), rồi tên Zalo, rồi tên hiển thị, rồi uid, như Zalo hiển thị. `senderName` mang giá trị đó; `senderAlias` và `senderZaloName` nằm bên cạnh với giá trị gốc (`senderZaloName` là tên mà tin nhắn mang theo). Xem [Bạn bè](Bạn-Bè#tên-biệt-danh-trước-engine-300).

## Lịch Sử Tin Nhắn

| Flag | Mặc định | Mô tả |
|------|----------|-------|
| `-t, --type <n>` | `0` | `0` = cá nhân, `1` = nhóm |
| `-n, --limit <n>` | tất cả | Chỉ N tin gần nhất (engine 3.0.0; trước đây 50) |
| `--scan [n]` | tắt (chỉ `--scan`: `2000`) | Quét thêm luồng tin cũ của socket, tối đa n tin thô. Nếu không, DM chỉ đọc cache (engine 3.0.0, **thay đổi không tương thích**: Zalo không giữ lịch sử 1-1 trên server); nhóm vẫn fallback sang quét khi kho tin lỗi hoặc rỗng |
| `--from-msg-id <id>` | — | ID tin làm mốc để quét ngược về trước |
| `--timeout <ms>` | `15000` | Thời gian chờ phản hồi |
| `--no-cache` | `false` | Bỏ qua cache, lấy trực tiếp và thêm những tin `zalo.db` chưa có (không bao giờ sửa dòng đã lưu) |
| `--since <date>`, `--until <date>` | — | Một khoảng thời gian (engine 3.0.0): `YYYY-MM-DD` là trọn ngày đó theo giờ máy, hoặc ngày kèm giờ |
| `--last <period>` | — | `12h`, `7d`, `2w`, `3m`, `1y` tính tới bây giờ, thay cho `--since` (engine 3.0.0) |
| `--include-hidden` | tắt | Hiện một hội thoại ẩn: hỏi mã PIN hội thoại ẩn tại một dấu nhắc không hiện ký tự. Không có flag này thì hội thoại ẩn bị từ chối (thoát mã 2, `{error, hidden: true, pinRequired: true}`) |
| `--pin-stdin` | tắt | Đọc mã PIN đó từ đầu vào chuẩn (PIN không bao giờ là tham số dòng lệnh) |

Tin có media đã tải về hiện `[Media: zalo-agent msg media <msgId>]` ở đầu ra văn bản và `mediaCached: true` trong `--json` (engine 3.0.0). Trường `localPath` của bản 2.x không còn nữa: file trong cache đã được mã hóa, nên hãy đọc chúng bằng [`msg media`](#media-trong-cache-msg-media-engine-300).

Lịch sử được đọc từ cache SQLite riêng của tài khoản, do [`listen`](Lắng-Nghe) và `mcp start` ghi vào — xem [Bộ nhớ đệm & Đồng bộ](Bộ-Nhớ-Đệm-&-Đồng-Bộ). Daemon đang chạy tự lấy bù những gì bị lỡ trong lúc mất kết nối; với phần nó không lấy lại được, và với lịch sử cũ hơn, hãy chạy [`zalo-agent sync`](Bộ-Nhớ-Đệm-&-Đồng-Bộ) và xác nhận thông báo trên điện thoại — đó là cách khôi phục lịch sử mà cache chưa từng thấy. Phần lấy trực tiếp chỉ đi được tới lần đăng nhập này (với nhóm, `filtered: true` trong `--json` cho biết Zalo đã giữ lại các tin cũ hơn). Những tin lấy về mà cache chưa có sẽ được thêm vào — do chính daemon ghi khi có daemon đang chạy, vì nó là tiến trình duy nhất được ghi vào cache của tài khoản.

### Lịch sử theo khoảng thời gian (engine 3.0.0)

```bash
zalo-agent msg history <threadId> --since 2026-10-01 --until 2026-10-07   # một tuần, từ cũ đến mới
zalo-agent msg history <groupId> -t 1 --last 7d                            # bảy ngày gần nhất
```

Có `--since`, `--until` hoặc `--last` thì `msg history` in **mọi tin trong cache của hội thoại thuộc khoảng đó, từ cũ đến mới**, không phân trang. `-n` chỉ giới hạn số tin khi bạn truyền vào (`hasMore` trong `--json` cho biết giới hạn đó đã bỏ sót tin). Lệnh chỉ đọc cache cục bộ: server Zalo không có gì cũ hơn lần đăng nhập hiện tại, nên muốn có lịch sử cũ hơn thì chạy [`zalo-agent sync`](Bộ-Nhớ-Đệm-&-Đồng-Bộ) trước để khôi phục.

## Tìm trong cache: `msg search`

`msg search` (engine 3.0.0) tìm trong `zalo.db` giống cách chính Zalo tìm. Lệnh không cần đăng nhập và không dùng mạng, nên chạy được khi offline và song song với daemon đang chạy.

```bash
zalo-agent msg search duoc                         # tìm ra "được": bỏ qua dấu và chữ hoa/thường
zalo-agent msg search "báo giá" --exact            # dấu cũng phải khớp (chữ hoa/thường thì vẫn không)
zalo-agent msg search hop --last 3m --type text    # ba tháng gần nhất, chỉ tin văn bản
zalo-agent msg search hop -t <threadId> --from me  # trong một hội thoại, chỉ tin bạn gửi
zalo-agent msg search invoice --type files,links   # file và link được so khớp theo tiêu đề
```

| Flag | Mặc định | Mô tả |
|------|----------|-------|
| `-t, --thread <id>` | tất cả | Chỉ trong hội thoại này |
| `--from <userId\|me>` | bất kỳ ai | Chỉ người gửi này; `me` là tài khoản đang dùng |
| `--since <date>`, `--until <date>` | — | `YYYY-MM-DD`, giờ địa phương, tính trọn ngày |
| `--last <period>` | — | `7d`, `2w`, `3m`, `1y`, thay cho `--since` |
| `--type <types>` | tất cả | Danh sách cách nhau bởi dấu phẩy: `text`, `photo`, `video`, `file`, `link`, `sticker`…; bí danh `media`, `files`, `links` |
| `-n, --limit <n>` | tất cả | Số kết quả mỗi trang; không có thì trả mọi kết quả, không phân trang (engine 3.0.0; trước đây 20) |
| `--cursor <cursor>` | — | Trang kế tiếp, lấy từ dòng cuối của trang trước |
| `--context <n>` | `0` | Hiện *n* tin trước và sau mỗi kết quả (tối đa 10) |
| `--exact` | tắt | Dấu phải khớp |

Kết quả xếp mới nhất trước. Mỗi kết quả hiện tên hội thoại và một đoạn xem trước có tô sáng chỗ khớp; khi còn kết quả, dòng cuối cho `--cursor` của trang kế tiếp, và tin mới đến trong lúc đó không làm lệch được trang. Bên dưới kết quả là số kết quả theo từng loại và một dòng về độ phủ: cache lưu ngược về tới đâu, bản khôi phục từ điện thoại đã xong chưa, và lệnh `sync --from` để lấp khoảng trống còn chờ. Từ khóa bị cắt còn 100 ký tự. `--json` trả về tất cả dưới dạng dữ liệu.

Hội thoại ẩn bị bỏ ra khỏi kết quả và số đếm. Kết quả có media đã tải về thì ghi `mediaCached: true`.

Lần tìm đầu tiên sau khi nâng cấp sẽ chuẩn bị chỉ mục tìm kiếm một lần (khoảng 20 giây cho 400.000 tin, có dòng báo tiến độ); trong lúc đó mọi lần tìm vẫn cho kết quả đúng, và từ khoảng lần thứ năm thì trả lời trong chưa tới một giây. Chỉ mục làm `zalo.db` lớn thêm khoảng 15%. MCP tool `zalo_search_messages` tìm theo cùng cách này.

## Media trong cache: `msg media` (engine 3.0.0)

Từ engine 3.0.0, media tải về được mã hóa trên đĩa (xem [Bảo mật](Bảo-Mật)), nên trình xem ảnh hay script không còn mở trực tiếp các file trong thư mục media được nữa. `msg media` lấy lại một ảnh, tin thoại, video hoặc file trong cache, đã giải mã. Lệnh chỉ đọc cache: không cần đăng nhập.

```bash
zalo-agent msg media <msgId>                    # một bản sao riêng, tự xóa sau 10 phút
zalo-agent msg media <msgId> --open             # như trên, rồi mở bằng trình xem của máy
zalo-agent msg media <msgId> --out photo.jpg    # ghi bản rõ ra file (tạo với quyền 0600)
zalo-agent msg media <msgId> --stdout > a.bin   # đẩy byte ra đầu ra chuẩn, để nối ống
zalo-agent msg media <msgId> --deliver link     # một link 10 phút do daemon đang chạy phục vụ
zalo-agent --json msg media <msgId> --deliver inline   # {data: <base64>, mimeType}
```

| Flag | Mô tả |
|------|-------|
| (không có), `--deliver tempfile` | Một bản sao đã giải mã, riêng tư, trong `<config-dir>/tmp/media/` (thư mục 0700, file 0600). Lệnh in đường dẫn kèm thời điểm bản sao bị xóa (`media.tempfileTtl`, 10 phút) |
| `--out <file>` | Ghi bản rõ ra file đó |
| `--stdout` | Ghi byte ra đầu ra chuẩn |
| `--deliver link` | Xin `listen` / `mcp start` đang chạy một link (`/zalo/media/<token>`, 10 phút). Với `mcp start --http`, link nằm trên cổng MCP và `publicUrl`, và link kiểu `bearer` cần thêm token của server; nếu không thì nằm trên một listener `127.0.0.1`. Không có daemon thì lệnh thoát với mã 1 và nói rõ |
| `--deliver inline` | Kèm `--json`: `{data: <base64>, mimeType}`, cho ảnh hoặc tin thoại tới `media.inlineMaxBytes` (5 MB) |
| `--open` | Mở bản sao bằng trình xem của máy |

Chỉ dùng một trong `--out`, `--stdout` hoặc `--deliver`. Tin có media chưa được tải về thì lệnh thoát với mã 1 và đưa lệnh `sync-media -T <threadId>` để tải; tin trong hội thoại ẩn bị từ chối, và dòng cache không qua được kiểm tra toàn vẹn (row MAC) cũng vậy. `--json`: `{msgId, threadId, mediaType, delivery, path|url, mimeType, size, expiresAt}`. Bản tương ứng bên MCP là `zalo_view_media`; quy tắc giao media (`media.*`) nằm ở [Cấu hình](Cấu-Hình).

## Đang soạn tin và đã xem (engine 3.0.0)

- **`msg typing`** không bao giờ báo cho người lạ biết bạn đang soạn tin, giống Zalo: hội thoại 1-1 với người không phải bạn bè bị từ chối (thoát mã 1, không gửi gì) khi đã biết danh sách bạn bè (MCP server tải danh sách này lúc khởi động). Lệnh chạy một lần thì chưa có danh sách, nên vẫn gửi và nói là không kiểm tra được (`friendCheck: "unknown"` kèm `note`). `--json`: `{success, threadId, threadType, friendCheck: "friend"|"unknown"|"group", note?}`.
- **`msg seen <threadId> [msgIds...] --read`** (engine 3.8.0: không có `--read` thì không gửi gì, báo cuộc trò chuyện vẫn chưa đọc và thoát mã 0) gửi một xác nhận đã xem cho các tin đến (incoming) có trong cache được nêu tên (tối đa 50), hoặc khi không nêu tin nào thì cho tin đến mới nhất trong cache. Lệnh không đụng tới dấu chưa đọc thủ công. Người gửi thấy "Đã xem" trừ khi bạn ẩn trạng thái đã xem (`profile set seen-status 0`), và Zalo cũng dời vị trí đã đọc của chính bạn lên tới các tin đó. Tin không có trong cache, thuộc hội thoại khác, là tin của chính bạn, không có `cliMsgId`, được mã hóa đầu-cuối hoặc được sync khôi phục với id người gửi đã mã hóa thì không được gửi, và được liệt kê trong `notSent` kèm lý do. `--json`: `{success, threadId, threadType, sent, msgIds, notSent, guessed, senderReceipt, note}`; thoát mã 1 khi không gửi được tin nào. Muốn đánh dấu đã đọc cả hội thoại, dùng [`conv read`](Hội-Thoại#đánh-dấu-đã-đọc-engine-300).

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

### Tin nhắn dài (engine 2.5.8+; mọi hệ chữ từ 2.5.9)

Zalo từ chối một tin quá lớn (văn bản thuần quá 3000 ký tự, hoặc tin có định dạng mà chữ cộng dữ liệu style vượt khoảng 3 KB; một chữ Hán, Nhật, Hàn, Thái hay Hindi là 3 byte, một chữ Kirin hay Ả Rập là 2, mỗi gạch đầu dòng hay chữ đậm thêm dữ liệu style). Zalo cũng không gửi tin như vậy: Zalo cắt văn bản rồi gửi lần lượt các phần. `msg send` làm đúng như thế: văn bản quá 3000 byte được cắt ở dòng mới, không có thì ở cuối câu hoặc dấu cách (cả dấu câu của các chữ viết khác như `。` `।` `؟` `។`; từ engine 2.5.9), không bao giờ cắt giữa một ký tự (emoji, lá cờ, âm tiết Thái hay Devanagari cùng dấu của nó) hay `@mention`, và các phần được gửi cách nhau 300 ms. `--urgency` và `--quote` chỉ áp dụng cho phần đầu; nếu Zalo từ chối một phần thì các phần sau không được gửi và thông báo lỗi nêu đã gửi được mấy phần. Văn bản vừa một tin được gửi nguyên văn. Với `--json`, kết quả có thêm `splitInto` và `parts[]` (`msgId`, `cliMsgId` của từng phần).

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
> `msg send` không ghi vào `zalo.db`, và việc lấy lịch sử nhóm có thể không trả về
> tin nào trong cùng ngày. Vì vậy `send` rồi `send --quote <msgId đó>`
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
về (từ engine 3.0.0 bản trong cache được mã hóa: một bản đã giải mã được tải lên và
xóa ngay khi lệnh gửi xong). Chú thích của tin gốc bị bỏ đi, và tin nào không thể dựng lại đúng thì bị từ chối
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

## ID theo từng tài khoản (engine 3.5.0)

Zalo cấp cho cùng một người một user id khác trên mỗi tài khoản, nên lệnh nhận một người hoặc một hội thoại từ chối id tài khoản này chưa từng thấy, sau khi đăng nhập và trước khi gửi gì: thoát mã `1` với `UNKNOWN_TO_ACCOUNT: …` (với `--json`: `{"error", "code": "UNKNOWN_TO_ACCOUNT", "unknownIds"}`), kèm cách tìm người đó trên tài khoản này. "Đã biết" là bạn bè, hội thoại đã lưu, người gửi một tin trong cache, danh bạ hoặc biệt danh, nhóm của tài khoản hoặc thành viên của nhóm đó (mỗi lần đọc nhóm và mỗi sự kiện nhóm đều ghi lại, engine 3.5.1), hoặc id tài khoản này vừa trả về (`friend find`, `friend find-username`, `friend find-phones`, `friend sent-requests`). Vì vậy `friend find 0901234567` rồi `msg send <id vừa in ra> "…"` chạy được. `--allow-unknown` bỏ qua kiểm tra. Áp dụng cho: `msg send` (hội thoại, mention `@[uid]`, `--mention`), `send-image`, `send-file`, `send-card`, `send-bank`, `send-qr-transfer`, `sticker`, `send-voice`, `send-link`, `send-video`, `react`, `forward`, `history`, `typing`, và từ engine 3.5.1 `msg search` (`--thread`, `--from`).

## Giới hạn đã biết

- Gửi **tệp cục bộ** bằng `msg send-video` là tính năng mới ở engine 3.0.0; gửi bằng URL là cách đã dùng lâu. Nếu tải tệp cục bộ lên thất bại, hãy đưa video lên một nơi truy cập được rồi gửi URL của nó.
