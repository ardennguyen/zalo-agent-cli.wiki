# Nhắc Nhở (`reminder`)

| Lệnh | Mô tả |
|------|-------|
| `reminder create <threadId> <title> [-t 0\|1] [--time "YYYY-MM-DD HH:mm"] [--repeat mode] [--emoji e]` | Tạo nhắc nhở |
| `reminder list <threadId> [-t 0\|1] [-n count] [-p, --page <n>]` | Danh sách nhắc nhở: mọi trang (20 mục một trang, lần lượt từng trang) trừ khi `-n` hoặc `-p` chọn một trang (`--page` từ engine 3.0.0) |
| `reminder info <reminderId>` | Chi tiết (chỉ nhóm) |
| `reminder responses <reminderId>` | Ai đã chấp nhận/từ chối |
| `reminder edit <reminderId> <threadId> <title> [-t 0\|1] [--time t] [--repeat mode] [--emoji e]` | Sửa nhắc nhở; chỉ đổi những gì bạn truyền vào, còn lại giữ nguyên thời gian, chế độ lặp và emoji của nhắc nhở (engine 3.0.0) |
| `reminder remove <reminderId> <threadId> [-t 0\|1] [-y, --yes] [--dry-run]` | Xóa nhắc nhở; chỉ thực hiện khi có `--yes`, `--dry-run` để xem trước, thiếu cả hai thì thoát với mã 2 ([xác nhận trước thao tác phá hủy](Home#xác-nhận-trước-thao-tác-phá-hủy), engine 3.0.0) |

**6 lệnh.** Từ AI agent: MCP tool `zalo_reminder` (nhắc hẹn trong DM và nhóm) và `zalo_note` (ghi chú nhóm).

Từ engine 3.0.0:

- Danh sách hiện đúng tiêu đề Zalo gửi, chỉ liệt kê nhắc hẹn (không lẫn ghi chú), kết thúc bằng danh sách rỗng thay vì báo lỗi, và phân trang bằng con trỏ của Zalo, nên không bỏ sót hay lặp lại mục nào được thêm trong lúc quét.
- Nhắc hẹn mới dùng màu mặc định của Zalo; `--emoji` mặc định là ⏰ và `--time` mặc định là bây giờ.
- Nhắc hẹn trong DM được tạo, sửa hay xóa trên thiết bị khác tới cache cục bộ ngay khi `listen` hoặc `mcp start` đang chạy (`listen --events reminder` in `reminder_created`, `reminder_updated` và `reminder_removed`).
- Id luôn là chuỗi: `reminderId` bằng 9 là `"9"`.

## Chế Độ Lặp

`none` (không lặp), `daily` (hàng ngày), `weekly` (hàng tuần), `monthly` (hàng tháng)

```bash
# Họp standup hàng ngày lúc 9 giờ sáng
zalo-agent reminder create <groupId> "Standup" -t 1 --time "2026-03-16 09:00" --repeat daily
```
