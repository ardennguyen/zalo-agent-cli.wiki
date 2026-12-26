# Nhãn (`label`)

> **Hỏi trước (engine 3.0.0):** `label delete`, và `label update` khi xóa một nhãn. Mỗi lệnh chỉ thực hiện khi có `-y, --yes`; `--dry-run` để xem trước, thiếu cả hai thì không gửi gì và lệnh thoát với mã 2. Xem [Xác nhận trước thao tác phá hủy](Home#xác-nhận-trước-thao-tác-phá-hủy).

| Lệnh | Mô tả |
|------|-------|
| `label list` | Danh sách tất cả nhãn |
| `label create <text> [--color <hex>] [--emoji <emoji>]` | Tạo một nhãn (1 đến 30 ký tự). Tên đã có ở nhãn khác (không phân biệt hoa/thường và dấu) bị từ chối. Màu mặc định: màu đầu tiên trong bảng màu chưa nhãn nào dùng |
| `label rename <idOrText> [newText] [--color <hex>] [--emoji <emoji>]` | Sửa nhãn theo id hoặc tên: đổi tên, và từ engine 4.3.0 đổi cả màu và emoji (`--emoji ''` là bỏ emoji). Phần không truyền thì giữ nguyên, các hội thoại cũng vậy |
| `label assign <idOrText> <threadIds...> [-t 0\|1]` | Gắn nhãn cho một hoặc nhiều hội thoại cùng loại (engine 4.3.0) |
| `label unassign <idOrText> <threadIds...> [-t 0\|1]` | Gỡ nhãn (engine 4.3.0) |
| `label reorder <idsOrTexts...>` | Xếp các nhãn theo thứ tự này (engine 4.3.0) |
| `label delete <idOrText> [-y\|--dry-run]` | Xóa nhãn theo id hoặc tên; các hội thoại vẫn còn, chỉ không còn gắn nhãn. Hỏi trước |
| `label update <json> [-y\|--dry-run]` | Thay toàn bộ nhãn bằng payload JSON. Hỏi trước khi có nhãn bị xóa |

**8 lệnh.** Từ AI agent: MCP tool `zalo_label`, với các thao tác `create` (`labelText`, `color`, `emoji`), `rename` (`labelId` hoặc `labelText`; `newText`, và từ engine 4.3.0 `color`, `emoji`) và `delete` (`labelId` hoặc `labelText`; `confirm`, `dryRun`), cùng `assign` / `unassign` để gắn nhãn cho hội thoại, nhận thêm `threadType` (`"dm"` hoặc `"group"`) tùy chọn cho mỗi thread (engine 3.0.0).

**`create`, `rename` và `delete` chỉ đổi một nhãn** (engine 3.6.3), phần còn lại của danh sách giữ nguyên: mỗi lệnh đọc danh sách và version, sửa đúng nhãn đó rồi gửi lại với version vừa đọc. Nếu danh sách đã đổi trong lúc đó (từ thiết bị khác), lệnh đọc lại và thử thêm một lần, rồi báo lỗi rõ ràng. `--json` trả về nhãn (`labelId`, `text`, `color`, `emoji`) và version mới.

Từ engine 3.0.0:

- **`label update` bỏ sót một nhãn thì hỏi trước** (`--yes`, `--dry-run`); lệnh đọc danh sách hiện tại để biết.
- Nhãn gắn cho nhóm được lưu đúng cách Zalo lưu (`g<groupId>`), nên hiện ra trong Zalo. Nhãn mà bản cũ gắn cho nhóm thì không hiện; hãy gắn lại.
- Với tài khoản đã được Zalo chuyển sang dịch vụ nhãn mới, thay đổi đi qua dịch vụ đó, và danh sách nhãn đã bị đổi ở nơi khác từ lúc đọc thì bị từ chối kèm thông báo rõ ràng, thay vì bị ghi đè.
- Câu trả lời rỗng cho danh sách rỗng khi có `--json`.

## Payload của `label update`

Để thêm, đổi tên hoặc xóa một nhãn, dùng `create`, `rename` hoặc `delete` ở trên. `update` **thay thế toàn bộ danh sách**, không phải cập nhật từng phần — bạn gửi gì thì đó trở thành toàn bộ bộ nhãn. Hãy đọc trạng thái hiện tại trước, sửa, rồi gửi lại:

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
