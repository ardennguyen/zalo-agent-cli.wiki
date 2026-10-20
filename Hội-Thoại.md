# Hội Thoại (`conv`)

| Lệnh | Mô tả |
|------|-------|
| `conv recent [-n limit] [--friends-only] [--groups-only]` | Danh sách hội thoại gần đây (`-n` tính cho mỗi loại), kèm cột READ — xem bên dưới |
| `conv pinned` | Danh sách hội thoại đã ghim |
| `conv pin <threadId> [-t 0\|1]` | Ghim hội thoại lên đầu danh sách |
| `conv unpin <threadId> [-t 0\|1]` | Bỏ ghim |
| `conv archived` | Danh sách hội thoại đã lưu trữ |
| `conv archive <threadId> [-t 0\|1]` | Chuyển hội thoại sang tab "Khác" của Zalo |
| `conv unarchive <threadId> [-t 0\|1]` | Chuyển về lại tab "Ưu tiên" |
| `conv mute <threadId> [-t 0\|1] [-d secs]` | Tắt thông báo (-1 = vĩnh viễn) |
| `conv unmute <threadId> [-t 0\|1]` | Bật lại thông báo |
| `conv read <threadId> [-t 0\|1]` | Đánh dấu đã đọc, giống Zalo Web — xem bên dưới |
| `conv unread <threadId> [-t 0\|1]` | Đánh dấu chưa đọc |
| `conv hidden` | Danh sách hội thoại ẩn |
| `conv hide <threadIds...> [-t 0\|1]` | Ẩn hội thoại |
| `conv unhide <threadIds...> [-t 0\|1]` | Bỏ ẩn hội thoại |
| `conv hidden-pin <pin>` | Đặt mã PIN cho hội thoại ẩn (4 chữ số) |
| `conv hidden-pin-reset` | Đặt lại mã PIN hội thoại ẩn |
| `conv auto-delete-status` | Xem cài đặt tự động xóa |
| `conv auto-delete <threadId> <ttl> [-t 0\|1]` | Đặt thời gian tự động xóa |
| `conv delete <threadId> [-t 0\|1]` | Xóa hội thoại |
| `conv forget [threadId] [--orphans] [--dry-run]` | Xóa bản sao cục bộ của một hội thoại trên máy này — xem bên dưới |
| `conv muted` | Liệt kê các hội thoại và nhóm bạn đã tắt thông báo |

## Đã đọc tới đâu (`conv recent`)

Khi đọc từ cache cục bộ, `conv recent` cho biết **chính tài khoản** đã đọc từng hội thoại tới đâu trên Zalo, trên mọi thiết bị — điện thoại, Zalo Web, `conv read` — theo báo cáo mới nhất mà [listener](Lắng-Nghe) (`listen` hoặc `mcp start`) nhận được:

| READ | Ý nghĩa |
|------|---------|
| `read` | Không có tin nào của người khác trong cache đến sau tin mới nhất đã đọc |
| `3 unread` | Có ba tin của người khác trong cache đến sau tin đó |
| `marked unread` | Đã được đánh dấu chưa đọc bằng tay |
| `3 unread, marked` | Cả hai |
| `-` | Chưa nhận được báo cáo nào cho hội thoại này |

Với `--json`, mỗi hội thoại có `readState: {lastReadMsgId, lastReadAt, unreadAfter, markedUnread}`, hoặc `null`. `unreadAfter` chỉ đếm tin **đã có trong cache**, nên là giá trị tối thiểu. Khi cache trống, `conv recent` lấy danh sách trực tiếp từ Zalo, và danh sách đó không có trạng thái đã đọc.

## Đánh dấu đã đọc (`conv read`)

`conv read` đánh dấu đã đọc theo cả hai cách mà Zalo Web làm: xóa dấu "chưa đọc" đặt bằng tay (hoàn tác `conv unread`), và gửi xác nhận **đã xem** cho tin đến mới nhất trong cache mà nó nhận diện được. Xác nhận đã xem bị từ chối (mã thoát 1) khi 50 dòng mới nhất trong cache không có tin đến nào dùng được; lúc đó dấu chưa đọc đã được xóa rồi. `--json` báo riêng từng phần.

Đây là lệnh duy nhất gửi xác nhận đã xem — listener không bao giờ gửi.

## Xóa bản sao cục bộ (`conv forget`)

`conv forget <threadId>` xóa bản sao **trên máy này** của một hội thoại: tin nhắn, cảm xúc, board, nhắc hẹn, chỉ mục cloud và media đã tải. **Không bao giờ liên hệ Zalo** — không có gì bị xóa trên server hay trên thiết bị khác. `--orphans` xóa mọi hội thoại mà tài khoản không còn nữa — nhóm đã giải tán, hội thoại đã xóa, nhóm bạn đã rời hoặc bị mời ra — thay vì một hội thoại cụ thể, còn `--dry-run` chỉ báo những gì sẽ bị xóa mà không xóa thật.

## Giá Trị Thời Gian Tự Động Xóa

| Giá trị | Thời gian |
|---------|-----------|
| `off` | Tắt |
| `1d` | 1 ngày |
| `7d` | 7 ngày |
| `14d` | 14 ngày |

```bash
zalo-agent conv auto-delete <threadId> 7d
```
