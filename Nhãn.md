# Nhãn (`label`)

> **Hỏi trước (engine 3.0.0):** `label update` khi xóa một nhãn. Mỗi lệnh chỉ thực hiện khi có `-y, --yes`; `--dry-run` để xem trước, thiếu cả hai thì không gửi gì và lệnh thoát với mã 2. Xem [Xác nhận trước thao tác phá hủy](Home#xác-nhận-trước-thao-tác-phá-hủy).

| Lệnh | Mô tả |
|------|-------|
| `label list` | Danh sách tất cả nhãn |
| `label update <json> [-y\|--dry-run]` | Thay toàn bộ nhãn bằng payload JSON. Hỏi trước khi có nhãn bị xóa |

**2 lệnh.** Từ AI agent: MCP tool `zalo_label`, có `assign` / `unassign` để gắn nhãn cho hội thoại, nhận thêm `threadType` (`"dm"` hoặc `"group"`) tùy chọn cho mỗi thread (engine 3.0.0).

Từ engine 3.0.0:

- **`label update` bỏ sót một nhãn thì hỏi trước** (`--yes`, `--dry-run`); lệnh đọc danh sách hiện tại để biết.
- Nhãn gắn cho nhóm được lưu đúng cách Zalo lưu (`g<groupId>`), nên hiện ra trong Zalo. Nhãn mà bản cũ gắn cho nhóm thì không hiện; hãy gắn lại.
- Với tài khoản đã được Zalo chuyển sang dịch vụ nhãn mới, thay đổi đi qua dịch vụ đó, và danh sách nhãn đã bị đổi ở nơi khác từ lúc đọc thì bị từ chối kèm thông báo rõ ràng, thay vì bị ghi đè.
- Câu trả lời rỗng cho danh sách rỗng khi có `--json`.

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
