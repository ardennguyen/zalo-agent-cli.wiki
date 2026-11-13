# Tin Nhắn Nhanh (`quick-msg`)

> **Hỏi trước (engine 3.0.0):** `quick-msg remove`. Mỗi lệnh chỉ thực hiện khi có `-y, --yes`; `--dry-run` để xem trước, thiếu cả hai thì không gửi gì và lệnh thoát với mã 2. Xem [Xác nhận trước thao tác phá hủy](Home#xác-nhận-trước-thao-tác-phá-hủy).

| Lệnh | Mô tả |
|------|-------|
| `quick-msg list` | Danh sách tin nhắn đã lưu |
| `quick-msg add <keyword> <title>` | Thêm tin nhắn nhanh |
| `quick-msg update <itemId> <keyword> <title>` | Cập nhật tin nhắn nhanh |
| `quick-msg remove <itemIds...> [-y\|--dry-run]` | Xóa tin nhắn nhanh. Hỏi trước |
| `quick-msg enable` | Bật tính năng tin nhắn nhanh cho tài khoản, giống công tắc của Zalo (engine 3.0.0). `--json`: `{success, enabled}` |
| `quick-msg disable` | Tắt tính năng này |

**6 lệnh.** Từ AI agent: MCP tool `zalo_quick_message` (engine 3.0.0), có `enable` / `disable`. `profile settings` hiện công tắc này là `quick-messages`.

```bash
zalo-agent quick-msg add "info" "Vui lòng gửi thông tin: Tên, SĐT, Địa chỉ"
```
