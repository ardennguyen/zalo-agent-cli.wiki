# Trả Lời Tự Động (`auto-reply`)

| Lệnh | Mô tả |
|------|-------|
| `auto-reply list` | Danh sách tất cả quy tắc |
| `auto-reply create <content> [--enable] [--start ms] [--end ms] [--scope n]` | Tạo quy tắc |
| `auto-reply update <id> <content> [--enable] [--start ms] [--end ms] [--scope n]` | Cập nhật quy tắc |
| `auto-reply delete <id>` | Xóa quy tắc |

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
