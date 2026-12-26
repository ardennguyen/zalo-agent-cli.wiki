# Hội Thoại (`conv`)

> **Hỏi trước (engine 3.0.0):** `conv delete`, `hidden-pin-reset`, `unhide` và `forget`. Mỗi lệnh chỉ thực hiện khi có `-y, --yes`; `--dry-run` để xem trước, thiếu cả hai thì không gửi gì và lệnh thoát với mã 2. Xem [Xác nhận trước thao tác phá hủy](Home#xác-nhận-trước-thao-tác-phá-hủy).

> **Từ AI agent:** các lệnh này, cùng `msg typing`, `msg seen` và `msg report`, là các action của MCP tool `zalo_conversation` (engine 3.0.0), đặt tên theo lệnh con với `_` thay cho `-`. Xem [MCP Server](MCP-Server-(VN)).

**22 lệnh.**

| Lệnh | Mô tả |
|------|-------|
| `conv recent [-n limit] [--friends-only] [--groups-only] [--state] [--include-hidden] [--pin-stdin]` | Danh sách hội thoại gần đây: mọi hội thoại trong cache trừ khi `-n` giới hạn (tính cho mỗi loại), kèm cột READ — xem bên dưới. `--state` thêm những gì đã đặt cho từng hội thoại (engine 4.3.0). Hội thoại ẩn bị bỏ ra trừ khi có `--include-hidden` |
| `conv pinned` | Danh sách hội thoại đã ghim ở cả hai tab (bỏ hội thoại ẩn). Với `--json`, các hội thoại ở tab "Khác" còn nằm trong `otherTabConvs` (engine 4.3.0) |
| `conv pin <threadId> [-t 0\|1]` | Ghim hội thoại lên đầu tab của nó: hội thoại đã lưu trữ được ghim trong tab "Khác". Tab đã đủ số ghim (5, hoặc mức tài khoản cho phép) thì bị từ chối và không gửi gì (engine 4.3.0) |
| `conv unpin <threadId> [-t 0\|1]` | Bỏ ghim |
| `conv archived [--include-hidden] [--pin-stdin]` | Danh sách hội thoại đã lưu trữ (`{"items": []}` khi rỗng). Hội thoại ẩn bị bỏ ra trừ khi có `--include-hidden` |
| `conv archive <threadId> [-t 0\|1]` | Chuyển hội thoại sang tab "Khác" của Zalo. `--json` có `needSync` khi danh sách đã bị đổi trên thiết bị khác, và `archived` đúng như danh sách lúc đó (engine 4.3.0; trước đây là `needResync`) |
| `conv unarchive <threadId> [-t 0\|1]` | Chuyển về lại tab "Ưu tiên" |
| `conv mute <threadId> [-t 0\|1] [-d time]` | Tắt thông báo: `1h`, `4h`, `8am` (đến 8 giờ sáng kế tiếp; ba giá trị này từ engine 4.3.0), một số giây, hoặc `-1` là đến khi bật lại (mặc định) |
| `conv unmute <threadId> [-t 0\|1]` | Bật lại thông báo |
| `conv read <threadId> [-t 0\|1] [--read] [--mark-only]` | Cần `--read` (engine 3.8.0). Đánh dấu đã đọc, giống "Đánh dấu đã đọc" của Zalo — xem bên dưới |
| `conv unread <threadId> [-t 0\|1]` | Đánh dấu chưa đọc, tại tin mới nhất trong cache, giống Zalo |
| `conv hidden [--pin-stdin]` | Danh sách hội thoại ẩn (hỏi mã PIN) — xem bên dưới |
| `conv hide <threadIds...> [-t 0\|1]` | Ẩn hội thoại. Bị từ chối khi chưa đặt PIN |
| `conv unhide <threadIds...> [-t 0\|1] [--pin-stdin] [-y\|--dry-run]` | Bỏ ẩn hội thoại. Hỏi mã PIN, và hỏi trước |
| `conv hidden-pin [--pin-stdin]` | Đặt hoặc đổi mã PIN 4 chữ số cho hội thoại ẩn. Không nhận PIN làm tham số |
| `conv hidden-pin-reset [-y\|--dry-run]` | Gỡ mã PIN **và xóa lịch sử của mọi hội thoại ẩn**, giống Zalo. Hỏi trước |
| `conv block-sharing <threadId> <on\|off> [-t 0\|1]` | Chặn (hoặc cho phép) chuyển tiếp hay lưu tin nhắn của một hội thoại. Cần zBusiness Max (xem [Giới hạn đã biết](#giới-hạn-đã-biết)) |
| `conv auto-delete-status` | Xem cài đặt tự động xóa |
| `conv auto-delete <threadId> <ttl> [-t 0\|1]` | Đặt thời gian tự động xóa |
| `conv delete <threadId> [-t 0\|1] [--owner-id id] [--cli-msg-id id] [--global-msg-id id] [-y\|--dry-run]` | Xóa lịch sử hội thoại của tài khoản này ở phía Zalo — xem bên dưới. Hỏi trước |
| `conv forget [threadId] [--orphans] [--dry-run] [-y]` | Xóa bản sao cục bộ của một hội thoại trên máy này — xem bên dưới. Hỏi trước |
| `conv muted [--include-hidden] [--pin-stdin]` | Liệt kê các hội thoại và nhóm bạn đã tắt thông báo (`{"chatEntries": [], "groupChatEntries": []}` khi rỗng). Mỗi mục cho biết tắt đến khi nào (`mutedUntil`) và, nếu có đặt, cả nhắc tên và nhắc hẹn có bị tắt không (`mentionsMuted`, `remindersMuted`; engine 4.3.0). Hội thoại ẩn bị bỏ ra trừ khi có `--include-hidden` |

Loại thread khác 0 hoặc 1 bị từ chối trước khi gửi bất cứ thứ gì (`Thread type is invalid`) ở `mute`, `unmute`, `unread`, `hide`, `unhide`, `auto-delete` và `delete`.

## Đã đọc tới đâu (`conv recent`)

Từ cache cục bộ, `conv recent` cho biết **chính tài khoản** đã đọc mỗi hội thoại tới đâu trên Zalo, ở bất kỳ thiết bị nào — điện thoại, trình duyệt hay ứng dụng máy tính, `conv read` — theo lần gần nhất [listener](Lắng-Nghe) (`listen` hoặc `mcp start`) nghe được:

| READ | Ý nghĩa |
|------|---------|
| `read` | Không có tin nào của người khác trong cache sau tin mới nhất đã đọc |
| `3 unread` | Có ba tin của người khác trong cache đến sau tin đó |
| `marked unread` | Được đánh dấu chưa đọc bằng tay |
| `3 unread, marked` | Cả hai |
| `-` | Chưa nghe được gì về hội thoại này |

Với `--json`, mỗi hội thoại có `readState: {lastReadMsgId, lastReadAt, unreadAfter, markedUnread}`, hoặc `null`. `unreadAfter` chỉ đếm các tin **có trong cache**, nên đó là con số tối thiểu. Khi cache trống, `conv recent` chuyển sang lấy danh sách trực tiếp từ Zalo, và danh sách đó không có trạng thái đã đọc.

Hội thoại 1-1 được đặt tiêu đề theo biệt danh bạn đặt cho người đó (engine 3.0.0, xem [Bạn bè](Bạn-Bè#tên-biệt-danh-trước-engine-300)). Nhóm mà tài khoản đã rời, bị mời ra hay bị chặn, hoặc đã giải tán, bị bỏ khỏi danh sách khi lịch sử đã bị xóa; nếu giữ lại (`groups.onLeave: "keep"`) thì nhóm được liệt kê kèm `[gone: <lý do>]` và, với `--json`, `gone: true, leftAt, goneReason` (xem [Nhóm](Nhóm#rời-nhóm-thì-lịch-sử-cục-bộ-bị-xóa-engine-300)).

### Những gì đã đặt cho từng hội thoại (`--state`, engine 4.3.0)

`conv recent --state` lấy từ cache và thêm những gì chủ tài khoản đã đặt cho từng hội thoại. Với `--json`:

| Trường | Ý nghĩa |
|--------|---------|
| `archived` | Đang ở tab "Khác" |
| `mutedUntil` | Epoch ms; `-1` là đến khi bật lại, `null` là không tắt thông báo |
| `labels` | `[{id, name, color, emoji}]` |
| `markedUnread` | Được đánh dấu chưa đọc bằng tay |
| `autoDeleteTtl` | Thời gian tự động xóa tính bằng ms, `0` là tắt |
| `mention` | `{msgId, kind}`: tin chưa đọc mới nhất nhắc tên tài khoản (`me`) hoặc mọi người (`all`) |

`listen` hoặc `mcp start` đang chạy đọc các danh sách này sau khi kết nối (nhiều nhất 10 phút một lần) và theo dõi thay đổi từ thiết bị khác. Trường nào mà danh sách chưa từng được đọc thì bị bỏ ra, nên "không có" nghĩa là "chưa biết", không phải "đang tắt".

## Đánh dấu đã đọc (engine 3.0.0)

**Cần `--read` (engine 3.8.0).** Đánh dấu đã đọc trên Zalo phải được yêu cầu, không bao giờ là tác dụng phụ: chủ tài khoản theo dõi những gì mình chưa đọc trên điện thoại và máy tính. Không có `--read` (kể cả với `--mark-only`) thì không gửi gì, cuộc trò chuyện vẫn chưa đọc, lệnh báo rõ và thoát mã 0 (`--json`: `{success: true, threadId, threadType, markedRead: false, leftUnread: true, note}`). Script nào cần đánh dấu đã đọc thì thêm `--read`. Qua MCP, `zalo_conversation` `read` và `seen` vẫn đánh dấu khi được gọi, và phản hồi có thêm `readMarks` và `readMarksSource` (khóa chính sách `readMarks`, xem [Cấu hình](Cấu-Hình)).

`conv read --read` đánh dấu một hội thoại là đã đọc giống **"Đánh dấu đã đọc"** của Zalo (mở một hội thoại trong Zalo cũng làm vậy):

1. Một xác nhận **đã xem** nêu mọi tin đến trong cache sau vị trí đã đọc của bạn (50 tin mới nhất, từ cũ đến mới). Tin mã hóa đầu-cuối bị bỏ ra và được đếm, các tin được sync khôi phục với id người gửi đã mã hóa cũng vậy.
2. Một xác nhận **đã xem cảm xúc** khi có cảm xúc của ai đó trong hội thoại chưa được xem.
3. **Dấu chưa đọc thủ công** được gỡ, chỉ khi đang được đặt (hoặc không biết chắc là đã gỡ).

**Người gửi thấy "Đã xem"** trừ khi bạn ẩn trạng thái đã xem: không có kiểu đọc "chỉ mất chấm đỏ". Muốn đọc mà người gửi không thấy, hãy tắt trạng thái đã xem trước (`profile set seen-status 0`). `--mark-only` chỉ gỡ dấu chưa đọc thủ công: chấm đỏ mất đi, số tin chưa đọc thật của Zalo vẫn giữ, và không tin nào được đánh dấu đã xem.

Lệnh bị từ chối (thoát mã 1) khi cache không có tin đến nào của hội thoại và không biết vị trí đã đọc. Khi việc gỡ dấu chưa đọc hoặc gửi xác nhận đã xem thất bại, `--json` bắt đầu bằng `error` và lệnh thoát mã 1.

`--json` (giống phản hồi của `zalo_conversation` `read`):

```
{success, threadId, threadType, markOnly,
 seen: {sent, msgIds, watermark, skipped: {e2ee, noisedSender}, guessed, refused?, error?} | null,
 reactions: {unreadId, sent, error?} | null,
 unreadMark: {wasSet, removed, error?},
 senderReceipt: "visible" | "hidden" | null, note, error?}
```

**Thay đổi không tương thích (3.0):** phản hồi cũ là `seen.ok` / `seen.msgId` ở CLI và `seenMsgId` / `unreadMarkCleared` qua MCP. Xác nhận đã xem chỉ được gửi bởi `conv read` và [`msg seen`](Tin-Nhắn#đang-soạn-tin-và-đã-xem-engine-300) (đánh dấu đã xem các tin được chọn mà không đụng tới dấu chưa đọc), không bao giờ tự động từ listener.

## Hội thoại ẩn và mã PIN (engine 3.0.0)

Hội thoại ẩn luôn được giữ kín, giống Zalo. Hội thoại ẩn bị bỏ ra khỏi `conv recent`, `pinned`, `archived` và `muted`, `msg search`, `msg history`, `read run`, đầu ra `listen`, webhook và mọi danh sách, tìm kiếm, lịch sử, buffer và lệnh chờ của MCP, trừ khi được mở khóa. Danh sách hội thoại ẩn được cập nhật theo thông báo ẩn hội thoại từ các thiết bị khác của bạn. `db query` và `db export` cũng bỏ chúng ra (xem [Cơ sở dữ liệu](Cơ-Sở-Dữ-Liệu)).

- **Mã PIN không bao giờ là tham số dòng lệnh**, không bao giờ được in, lưu hay ghi log. Lệnh cần PIN sẽ hỏi tại một dấu nhắc không hiện ký tự, hoặc đọc từ đầu vào chuẩn với `--pin-stdin`. Không có terminal và không có `--pin-stdin` thì lệnh in `{"error", "pinRequired": true, "retryWith": "--pin-stdin"}` và thoát mã 2.
- `--include-hidden` hiện hội thoại ẩn cho riêng lệnh đó (`conv recent`, `archived`, `muted`, `msg history`, `read run`, `listen`), sau khi nhập PIN.
- **Khóa tạm:** sáu lần nhập sai PIN sẽ bắt đầu thời gian chờ tăng dần (30 giây, gấp đôi mỗi lần, tối đa một giờ), lưu riêng cho từng tài khoản (chỉ số lần và thời điểm).
- `conv hidden` hỏi PIN trước, giống Zalo. Chưa đặt PIN thì trả `{count, hasPin: false, threads: []}` mà không hỏi; đã đặt PIN thì PIN được kiểm tra kể cả khi không có hội thoại nào bị ẩn (sai thì thoát mã 1 và tính vào lần khóa). `--json`: `{count, hasPin, threads: [{threadId, threadType, name}]}`.
- `conv hide` cần đã đặt PIN; `conv unhide` hỏi PIN.
- `conv hidden-pin` hỏi PIN hiện tại (nếu có), rồi PIN mới hai lần; `--pin-stdin` đọc các câu trả lời đó, mỗi dòng một câu. **Thay đổi không tương thích:** dạng 2.x `conv hidden-pin 1234` bị từ chối, vì PIN sẽ nằm lại trong lịch sử shell.
- **`conv hidden-pin-reset` xóa các hội thoại ẩn** (thay đổi không tương thích ở 3.0): gỡ PIN sẽ làm đúng như Zalo làm trên thiết bị yêu cầu: lịch sử của mọi hội thoại ẩn bị xóa cho tài khoản này, từng lần xóa được báo lại. `--json`: `{success, reset, deleted, conversations: [...]}`.

```bash
zalo-agent conv recent --include-hidden                 # hỏi mã PIN
printf '%s\n' "$PIN" | zalo-agent conv hidden --pin-stdin
```

Qua MCP, chủ tài khoản nhập PIN trên một trang bảo mật dùng một lần, không bao giờ đi qua agent; xem [MCP Server](MCP-Server-(VN)).

## Xóa hội thoại (`conv delete`)

`conv delete` xóa lịch sử hội thoại của tài khoản này ở phía Zalo, tính ngược từ một tin làm mốc: lệnh xóa của Zalo làm việc từ tin mới nhất được chỉ ra, không phải chỉ từ id thread. Không truyền id thì mốc là tin mới nhất trong cache của thread có `cliMsgId`; nếu không có tin nào như vậy, lệnh từ chối và bảo chạy `msg history -t <n> <threadId>` trước hoặc truyền `--owner-id` (người gửi tin mốc), `--cli-msg-id` và `--global-msg-id` (`msgId` của nó). Các dòng cục bộ vẫn còn, và thread được đánh dấu để `conv forget --orphans` tìm ra.

## Xóa bản sao cục bộ (`conv forget`)

`conv forget <threadId>` xóa **bản sao trên máy này** của một hội thoại: tin nhắn, cảm xúc, mục trên bảng tin nhóm, nhắc hẹn, chỉ mục cloud và media đã tải về. **Không liên hệ Zalo** — không có gì bị xóa trên server hay trên thiết bị nào khác. `--orphans` xóa mọi hội thoại mà tài khoản không còn nữa — nhóm đã giải tán, cuộc trò chuyện đã xóa, nhóm bạn đã rời hoặc bị mời ra — thay vì một hội thoại cụ thể, và `--dry-run` báo những gì sẽ bị xóa mà không xóa thật. Lệnh hỏi trước (`--yes`). Media bị xóa trọn (engine 3.16.0): mọi tệp trong thư mục `media/<threadId>/` của hội thoại, kể cả ảnh thu nhỏ, chính thư mục đó và tên của nó trong `_conversations.json`; tệp mà một hội thoại khác vẫn dùng thì được giữ. Các dòng dữ liệu bị xóa trước, tệp sau, nên một lần xóa bị ngắt giữa chừng không bao giờ để lại tin nhắn trỏ tới tệp đã xóa; xóa lại cùng hội thoại sẽ dọn nốt phần còn lại. Kết quả đếm `messages`, `files` và `bytes`. Xóa một tin nhắn vẫn chỉ xóa tệp của chính tin đó. Từ engine 3.0.0, nhóm mà tài khoản rời được tự động xóa (xem [Nhóm](Nhóm#rời-nhóm-thì-lịch-sử-cục-bộ-bị-xóa-engine-300)).

## Giá Trị Thời Gian Tự Động Xóa

| Giá trị | Thời gian |
|---------|-----------|
| `off` | Tắt |
| `1h` | 1 giờ (engine 4.3.0) |
| `1d` | 1 ngày |
| `7d` | 7 ngày |
| `14d` | 14 ngày |

```bash
zalo-agent conv auto-delete <threadId> 7d
```

Tin do engine gửi cũng theo thời gian này của hội thoại (engine 4.3.0, xem [Tin nhắn](Tin-Nhắn)). Khi Zalo của người kia quá cũ, chưa có tự động xóa, lệnh nói rõ và không thay đổi gì.

## ID theo từng tài khoản (engine 3.5.1)

`conv pin`, `unpin`, `archive`, `unarchive`, `mute`, `unmute`, `read`, `unread`, `hide`, `unhide`, `block-sharing`, `auto-delete` và `delete` từ chối id hội thoại tài khoản này chưa từng thấy (`UNKNOWN_TO_ACCOUNT`, thoát mã `1`; `--allow-unknown` bỏ qua), như `msg send` ([[Tin Nhắn|Tin-Nhắn]]). `conv forget` không bị kiểm tra: lệnh này không hỏi Zalo.

## Giới hạn đã biết

- `conv block-sharing` chưa được xác nhận là thành công với Zalo, kể cả trên tài khoản zBusiness Max. `read run blocksharing-list` liệt kê các hội thoại đang bật nó.
- Xác nhận đã xem cảm xúc mà `conv read` gửi chưa được xác nhận là xóa được dấu cảm xúc chưa xem trên các thiết bị khác.
