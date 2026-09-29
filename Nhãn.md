# Nhãn (`label`)

| Lệnh | Mô tả |
|------|-------|
| `label list` | Danh sách tất cả nhãn |
| `label update <json>` | Thay toàn bộ nhãn bằng payload JSON |

## Payload của `label update`

`update` **thay thế toàn bộ danh sách**, không phải cập nhật từng phần — bạn gửi gì thì đó trở thành toàn bộ bộ nhãn. Hãy đọc trạng thái hiện tại trước, sửa, rồi gửi lại:

```bash
# 1. Đọc nhãn hiện tại (kèm số version)
zalo-agent label list --json

# 2. Gửi lại toàn bộ bộ nhãn đã sửa
zalo-agent label update '{"labelData":[{"id":1,"text":"Khách VIP","color":"#FF9500"}],"version":7}'
```

| Trường | Mô tả |
|--------|-------|
| `labelData` | Mảng object nhãn, đúng định dạng mà `label list` trả về |
| `version` | Số version lấy từ `label list` — Zalo từ chối nếu version cũ |

JSON sai định dạng được bắt và báo `Invalid JSON: …` trước khi gọi mạng, nên gõ nhầm không tốn gì.

> [!WARNING]
> Bỏ sót một nhãn trong `labelData` đồng nghĩa với xóa nhãn đó. Luôn bắt đầu từ output của `label list`.
