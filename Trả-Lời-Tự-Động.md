# Trả Lời Tự Động (`auto-reply`)

> **Hỏi trước (engine 3.0.0):** `auto-reply delete`. Mỗi lệnh chỉ thực hiện khi có `-y, --yes`; `--dry-run` để xem trước, thiếu cả hai thì không gửi gì và lệnh thoát với mã 2. Xem [Xác nhận trước thao tác phá hủy](Home#xác-nhận-trước-thao-tác-phá-hủy).

> [!WARNING]
> **Hãy kiểm tra các quy tắc tạo bằng bản trước 4.3.0.** Các bản đó gọi sai tên hai nhóm người nhận: số `1` được ghi là bạn bè nhưng thật ra là người lạ; số `2` được ghi là người lạ nhưng thật ra là chỉ những người bạn chọn bằng `--uids`. MCP tool `zalo_auto_reply` cũng gửi sai số như vậy cho hai từ `friends` và `strangers`. Vì thế quy tắc định dành cho bạn bè có thể đang trả lời người lạ, còn quy tắc định dành cho người lạ có thể không trả lời ai. Ngoài ra, `auto-reply update` còn bật lại quy tắc, cho tất cả mọi người và trong một năm, nếu bạn không truyền các flag đó. Hãy chạy `auto-reply list`: trường `audience` nói rõ mỗi quy tắc trả lời ai. Sửa quy tắc sai bằng `auto-reply update <id> --scope friends` (hoặc `strangers`).

| Lệnh | Mô tả |
|------|-------|
| `auto-reply list` | Danh sách tất cả quy tắc, kèm `audience` nói rõ trả lời ai (engine 4.3.0; câu trả lời rỗng cho danh sách rỗng khi có `--json`) |
| `auto-reply create <content> [flags]` | Tạo quy tắc |
| `auto-reply update <id> [content] [flags]` | Chỉ đổi phần bạn truyền vào, cùng bộ flag với `create`; quy tắc được đọc trước và phần còn lại giữ nguyên: nội dung, bật hay tắt, khoảng thời gian, các ngày, người nhận (engine 4.3.0) |
| `auto-reply delete <id> [-y\|--dry-run]` | Xóa quy tắc. Hỏi trước |

**4 lệnh.** Từ AI agent: MCP tool `zalo_auto_reply` (engine 3.0.0).

## Flag

`create` và `update` dùng chung bộ flag. Giá trị mặc định là của `create`; `update` giữ nguyên những gì quy tắc đang có:

| Flag | Mặc định | Mô tả |
|------|----------|-------|
| `--enable` / `--no-enable` | bật | Quy tắc có đang hoạt động hay không |
| `--start <ms>` | hiện tại | Mốc bắt đầu, epoch milliseconds |
| `--end <ms>` | mốc bắt đầu + 1 năm | Mốc kết thúc, epoch milliseconds; phải sau mốc bắt đầu |
| `--scope <who>` | `all` (`friends_include` khi chỉ có `--uids`) | Trả lời ai, bằng từ hoặc số của Zalo — xem bảng dưới |
| `--uids <ids...>` | — | Những người bạn được chọn, cho `friends_include` hoặc `friends_except`; với phạm vi khác thì bị từ chối (engine 4.3.0; trước đây bị bỏ qua). Tối đa 50 người (engine 4.4.0) |

> [!IMPORTANT]
> Zalo coi `startTime`/`endTime` là **khoảng thời gian hiệu lực thật sự**, không phải tham số tùy chọn. Truyền `0` sẽ bị từ chối thẳng với lỗi `Tham số không hợp lệ` — nên `0` không có nghĩa là "luôn luôn", mà là giá trị không hợp lệ. Vì vậy CLI tự điền một khoảng thời gian thật khi bạn bỏ trống flag (hoặc truyền giá trị ≤ 0): `--start` thành thời điểm hiện tại, `--end` thành một năm sau mốc bắt đầu. Quy tắc bạn tạo hôm nay sẽ ngừng trả lời sau đúng một năm, trừ khi bạn tự đặt `--end`.

## Phạm Vi

Các từ là mới ở engine 4.3.0; các số là của Zalo.

| Từ | Số | Ai được trả lời |
|----|----|-----------------|
| `all` | `0` | Tất cả mọi người |
| `strangers` | `1` | Chỉ người chưa kết bạn |
| `friends_include` | `2` | Chỉ những người bạn trong `--uids` (bắt buộc) |
| `friends_except` | `3` | Mọi bạn bè trừ những người trong `--uids` (bắt buộc khi dùng từ này) |
| `friends` | `3` | Mọi bạn bè: số `3` mà không loại ai |

```bash
# Tạo trả lời tự động cho giờ nghỉ trưa
NOW=$(date +%s)000
END=$(($(date +%s)+5400))000
zalo-agent auto-reply create "Đang nghỉ trưa, sẽ trả lời sau 13h30" --start $NOW --end $END

# Chỉ trả lời người lạ (engine 4.3.0)
zalo-agent auto-reply create "Xin chào, mình sẽ trả lời sớm" --scope strangers
```
