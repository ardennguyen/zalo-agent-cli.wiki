# Trả Lời Tự Động (`auto-reply`)

| Lệnh | Mô tả |
|------|-------|
| `auto-reply list` | Danh sách tất cả quy tắc |
| `auto-reply create <content> [flags]` | Tạo quy tắc |
| `auto-reply update <id> <content> [flags]` | Cập nhật quy tắc (cùng bộ flag với `create`) |
| `auto-reply delete <id>` | Xóa quy tắc |

## Flag

`create` và `update` dùng chung bộ flag:

| Flag | Mặc định | Mô tả |
|------|----------|-------|
| `--enable` / `--no-enable` | bật | Quy tắc có đang hoạt động hay không |
| `--start <ms>` | hiện tại | Mốc bắt đầu, epoch milliseconds |
| `--end <ms>` | mốc bắt đầu + 1 năm | Mốc kết thúc, epoch milliseconds |
| `--scope <n>` | `0` | Áp dụng cho ai — xem bảng dưới |
| `--uids <ids...>` | — | Giới hạn quy tắc cho các user ID cụ thể, **bất kể `--scope`** |

> [!IMPORTANT]
> Zalo coi `startTime`/`endTime` là **khoảng thời gian hiệu lực thật sự**, không phải tham số tùy chọn. Truyền `0` sẽ bị từ chối thẳng với lỗi `Tham số không hợp lệ` — nên `0` không có nghĩa là "luôn luôn", mà là giá trị không hợp lệ. Vì vậy CLI tự điền một khoảng thời gian thật khi bạn bỏ trống flag (hoặc truyền giá trị ≤ 0): `--start` thành thời điểm hiện tại, `--end` thành một năm sau mốc bắt đầu. Quy tắc bạn tạo hôm nay sẽ ngừng trả lời sau đúng một năm, trừ khi bạn tự đặt `--end`.

## Phạm Vi

| Giá trị | Mô tả |
|---------|-------|
| `0` | Tất cả hội thoại |
| `1` | Chỉ bạn bè |
| `2` | Chỉ người lạ |

```bash
# Tạo trả lời tự động cho giờ nghỉ trưa
NOW=$(date +%s)000
END=$(($(date +%s)+5400))000
zalo-agent auto-reply create "Đang nghỉ trưa, sẽ trả lời sau 13h30" --start $NOW --end $END
```
