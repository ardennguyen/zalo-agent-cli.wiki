# Nhóm (`group`)

| Lệnh | Mô tả |
|------|-------|
| `group list [-q text]` | Danh sách tất cả nhóm; `-q/--query` lọc theo tên (không phân biệt hoa/thường và dấu) |
| `group create <name> <memberIds...>` | Tạo nhóm |
| `group history <groupId> [-n count]` | Xem lịch sử trò chuyện |
| `group info <groupId>` | Thông tin chi tiết nhóm |
| `group members <groupId>` | Danh sách thành viên |
| `group members-info <userIds...>` | Thông tin chi tiết thành viên |
| `group add-member <groupId> <userIds...>` | Thêm thành viên |
| `group remove-member <groupId> <userIds...>` | Xóa thành viên |
| `group rename <groupId> <name>` | Đổi tên nhóm |
| `group avatar <groupId> <imagePath>` | Đổi ảnh đại diện nhóm |
| `group add-admin <groupId> <userIds...>` | Thêm quản trị viên |
| `group remove-admin <groupId> <userIds...>` | Xóa quyền quản trị viên |
| `group transfer-owner <groupId> <userId>` | Chuyển quyền trưởng nhóm |
| `group block-member <groupId> <userIds...>` | Chặn thành viên |
| `group unblock-member <groupId> <userIds...>` | Bỏ chặn thành viên |
| `group blocked <groupId> [-c count] [-p page]` | Danh sách bị chặn |
| `group settings <groupId> [flags]` | Cập nhật cài đặt nhóm |
| `group pending <groupId>` | Danh sách chờ duyệt (quản trị viên) |
| `group approve <groupId> <userIds...>` | Duyệt yêu cầu tham gia (quản trị viên) |
| `group reject-member <groupId> <userIds...>` | Từ chối yêu cầu tham gia (quản trị viên) |
| `group enable-link <groupId>` | Bật link mời |
| `group disable-link <groupId>` | Tắt link mời |
| `group link-info <groupId>` | Xem thông tin link mời |
| `group note-create <groupId> <title> [--pin]` | Tạo ghi chú nhóm |
| `group note-edit <groupId> <noteId> <title> [--pin]` | Sửa ghi chú nhóm |
| `group invite-boxes` | Danh sách lời mời đã nhận |
| `group join-invite <groupId>` | Chấp nhận lời mời vào nhóm |
| `group delete-invite <groupIds...> [--block]` | Xóa lời mời |
| `group invite-to <userId> <groupIds...>` | Mời người dùng vào nhóm |
| `group upgrade-community <groupId>` | Nâng cấp lên cộng đồng |
| `group leave <groupId>` | Rời nhóm |
| `group join <link>` | Tham gia qua link |
| `group disperse <groupId>` | Giải tán nhóm (không thể hoàn tác!) |

## Flag cài đặt

`--block-name`, `--sign-admin`, `--msg-history`, `--join-appr`, `--lock-post`, `--lock-poll`, `--lock-msg`, `--lock-view-member`

Thêm tiền tố `--no-` để tắt (ví dụ: `--no-join-appr`).

```bash
# Yêu cầu duyệt thành viên + hiển thị nhãn quản trị viên
zalo-agent group settings <groupId> --join-appr --sign-admin
```
