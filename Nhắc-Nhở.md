# Nhắc Nhở (`reminder`)

| Lệnh | Mô tả |
|------|-------|
| `reminder create <threadId> <title> [-t 0\|1] [--time "YYYY-MM-DD HH:mm"] [--repeat mode] [--emoji]` | Tạo nhắc nhở |
| `reminder list <threadId> [-t 0\|1] [-n count]` | Danh sách nhắc nhở |
| `reminder info <reminderId>` | Chi tiết (chỉ nhóm) |
| `reminder responses <reminderId>` | Ai đã chấp nhận/từ chối |
| `reminder edit <reminderId> <threadId> <title> [-t 0\|1] [--time] [--repeat] [--emoji]` | Sửa nhắc nhở |
| `reminder remove <reminderId> <threadId> [-t 0\|1]` | Xóa nhắc nhở |

## Chế Độ Lặp

`none` (không lặp), `daily` (hàng ngày), `weekly` (hàng tuần), `monthly` (hàng tháng)

```bash
# Họp standup hàng ngày lúc 9 giờ sáng
zalo-agent reminder create <groupId> "Standup" -t 1 --time "2026-03-16 09:00" --repeat daily
```
