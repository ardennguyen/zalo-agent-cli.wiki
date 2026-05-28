# Hội Thoại (`conv`)

| Lệnh | Mô tả |
|------|-------|
| `conv recent [-n limit] [--friends-only] [--groups-only]` | Danh sách hội thoại gần đây |
| `conv pinned` | Danh sách hội thoại đã ghim |
| `conv archived` | Danh sách hội thoại đã lưu trữ |
| `conv mute <threadId> [-t 0\|1] [-d secs]` | Tắt thông báo (-1 = vĩnh viễn) |
| `conv unmute <threadId> [-t 0\|1]` | Bật lại thông báo |
| `conv read <threadId> [-t 0\|1]` | Đánh dấu đã đọc |
| `conv unread <threadId> [-t 0\|1]` | Đánh dấu chưa đọc |
| `conv hidden` | Danh sách hội thoại ẩn |
| `conv hide <threadIds...> [-t 0\|1]` | Ẩn hội thoại |
| `conv unhide <threadIds...> [-t 0\|1]` | Bỏ ẩn hội thoại |
| `conv hidden-pin <pin>` | Đặt mã PIN cho hội thoại ẩn (4 chữ số) |
| `conv hidden-pin-reset` | Đặt lại mã PIN hội thoại ẩn |
| `conv auto-delete-status` | Xem cài đặt tự động xóa |
| `conv auto-delete <threadId> <ttl> [-t 0\|1]` | Đặt thời gian tự động xóa |
| `conv delete <threadId> [-t 0\|1]` | Xóa hội thoại |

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
