# Nhắc Nhở (`reminder`)

| Lệnh | Mô tả |
|------|-------|
| `reminder create <threadId> <title> [-t 0\|1] [--time "YYYY-MM-DD HH:mm"] [--repeat mode] [--days list] [--only-me] [--emoji e]` | Tạo nhắc nhở |
| `reminder list <threadId> [-t 0\|1] [-n count] [-p, --page <n>]` | Danh sách nhắc nhở: mọi trang (20 mục một trang, lần lượt từng trang) trừ khi `-n` hoặc `-p` chọn một trang (`--page` từ engine 3.0.0) |
| `reminder info <reminderId>` | Chi tiết (chỉ nhóm) |
| `reminder responses <reminderId>` | Ai đã chấp nhận/từ chối |
| `reminder answer <reminderId> <groupId> <accept\|reject\|none>` | Trả lời có tham gia một nhắc hẹn của nhóm hay không; `none` rút lại câu trả lời. Cả nhóm thấy câu trả lời (engine 4.3.0) |
| `reminder edit <reminderId> <threadId> <title> [-t 0\|1] [--time t] [--repeat mode] [--days list] [--only-me\|--no-only-me] [--emoji e]` | Sửa nhắc nhở; chỉ đổi những gì bạn truyền vào, còn lại giữ nguyên thời gian, chế độ lặp và emoji của nhắc nhở (engine 3.0.0), cùng các ngày lặp và "chỉ mình tôi" (engine 4.3.0) |
| `reminder remove <reminderId> <threadId> [-t 0\|1] [-y, --yes] [--dry-run]` | Xóa nhắc nhở; chỉ thực hiện khi có `--yes`, `--dry-run` để xem trước, thiếu cả hai thì thoát với mã 2 ([xác nhận trước thao tác phá hủy](Home#xác-nhận-trước-thao-tác-phá-hủy), engine 3.0.0) |

**7 lệnh.** Từ AI agent: MCP tool `zalo_reminder` (nhắc hẹn trong DM và nhóm) và `zalo_note` (ghi chú nhóm).

Từ engine 3.0.0:

- Danh sách hiện đúng tiêu đề Zalo gửi, chỉ liệt kê nhắc hẹn (không lẫn ghi chú), kết thúc bằng danh sách rỗng thay vì báo lỗi, và phân trang bằng con trỏ của Zalo, nên không bỏ sót hay lặp lại mục nào được thêm trong lúc quét.
- Nhắc hẹn mới dùng màu mặc định của Zalo; `--emoji` mặc định là ⏰ và `--time` mặc định là bây giờ.
- Nhắc hẹn trong DM được tạo, sửa hay xóa trên thiết bị khác tới cache cục bộ ngay khi `listen` hoặc `mcp start` đang chạy (`listen --events reminder` in `reminder_created`, `reminder_updated` và `reminder_removed`).
- Id luôn là chuỗi: `reminderId` bằng 9 là `"9"`.

Từ engine 4.3.0:

- **Nhắc hẹn chỉ cho mình bạn**: `--only-me` chỉ nhắc bạn, người khác trong hội thoại không thấy. `reminder edit --no-only-me` mở lại cho mọi người.
- **Nhắc hẹn đến giờ** là một sự kiện: `listen --events reminder` in `reminder_due` cho cả hội thoại 1-1 và nhóm, kèm `when` (`in_1_day`, `in_30_minutes` hoặc `now`).
- `reminder list` hiện các ngày lặp và "chỉ mình tôi"; khi Zalo từ chối thì lệnh báo lỗi thay vì trả danh sách rỗng.

## Chế Độ Lặp

`none` (không lặp), `daily` (hàng ngày), `weekly` (hàng tuần), `monthly` (hàng tháng), và từ engine 4.3.0 `yearly` (hàng năm).

Nhắc hẹn hàng tuần có thể chọn ngày (engine 4.3.0): `--days mo,we,fr` (thứ Hai, thứ Tư, thứ Sáu). Có `--days` thì được bỏ `--repeat`; đi cùng kiểu lặp khác thì bị từ chối.

```bash
# Họp standup hàng ngày lúc 9 giờ sáng
zalo-agent reminder create <groupId> "Standup" -t 1 --time "2026-03-16 09:00" --repeat daily

# Thứ Hai, thứ Tư, thứ Sáu hàng tuần, chỉ nhắc mình bạn (engine 4.3.0)
zalo-agent reminder create <groupId> "Báo cáo" -t 1 --time "2026-03-16 17:00" --days mo,we,fr --only-me
```
