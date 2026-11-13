# Trả Lời Tự Động (`auto-reply`)

> **Hỏi trước (engine 3.0.0):** `auto-reply delete`. Mỗi lệnh chỉ thực hiện khi có `-y, --yes`; `--dry-run` để xem trước, thiếu cả hai thì không gửi gì và lệnh thoát với mã 2. Xem [Xác nhận trước thao tác phá hủy](Home#xác-nhận-trước-thao-tác-phá-hủy).

| Lệnh | Mô tả |
|------|-------|
| `auto-reply list` | Danh sách tất cả quy tắc (câu trả lời rỗng cho danh sách rỗng khi có `--json`) |
| `auto-reply create <content> [flags]` | Tạo quy tắc |
| `auto-reply update <id> <content> [flags]` | Cập nhật quy tắc (cùng bộ flag với `create`). Thiếu `--enable`/`--no-enable` thì quy tắc được lưu ở trạng thái bật, còn khoảng thời gian và phạm vi trở về mặc định nếu không truyền |
| `auto-reply delete <id> [-y\|--dry-run]` | Xóa quy tắc. Hỏi trước |

**4 lệnh.** Từ AI agent: MCP tool `zalo_auto_reply` (engine 3.0.0).

## Flag

`create` và `update` dùng chung bộ flag:

| Flag | Mặc định | Mô tả |
|------|----------|-------|
| `--enable` / `--no-enable` | bật | Quy tắc có đang hoạt động hay không |
| `--start <ms>` | hiện tại | Mốc bắt đầu, epoch milliseconds |
| `--end <ms>` | mốc bắt đầu + 1 năm | Mốc kết thúc, epoch milliseconds |
| `--scope <n>` | `0` | Áp dụng cho ai — xem bảng dưới |
| `--uids <ids...>` | — | Những người mà quy tắc theo phạm vi "người được chọn" trả lời. Chỉ được gửi khi `--scope 2` hoặc `3`; với phạm vi khác thì bị bỏ, còn `--scope 2` hoặc `3` mà không có `--uids` thì gửi danh sách rỗng, như Zalo (engine 3.0.0) |

> [!IMPORTANT]
> Zalo coi `startTime`/`endTime` là **khoảng thời gian hiệu lực thật sự**, không phải tham số tùy chọn. Truyền `0` sẽ bị từ chối thẳng với lỗi `Tham số không hợp lệ` — nên `0` không có nghĩa là "luôn luôn", mà là giá trị không hợp lệ. Vì vậy CLI tự điền một khoảng thời gian thật khi bạn bỏ trống flag (hoặc truyền giá trị ≤ 0): `--start` thành thời điểm hiện tại, `--end` thành một năm sau mốc bắt đầu. Quy tắc bạn tạo hôm nay sẽ ngừng trả lời sau đúng một năm, trừ khi bạn tự đặt `--end`.

## Phạm Vi

| Giá trị | Mô tả |
|---------|-------|
| `0` | Tất cả hội thoại |
| `1` | Chỉ bạn bè |
| `2` | Chỉ người lạ; `--uids` được gửi cùng phạm vi này |
| `3` | Một phạm vi cũng mang theo `--uids` (engine 3.0.0 gửi danh sách kèm theo) |

```bash
# Tạo trả lời tự động cho giờ nghỉ trưa
NOW=$(date +%s)000
END=$(($(date +%s)+5400))000
zalo-agent auto-reply create "Đang nghỉ trưa, sẽ trả lời sau 13h30" --start $NOW --end $END
```
