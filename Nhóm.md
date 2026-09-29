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

> [!WARNING]
> **`group settings` ghi đè TOÀN BỘ cài đặt ở mỗi lần gọi — hãy truyền mọi flag bạn muốn giữ.**
> Không có khái niệm "để nguyên cái này". `src/commands/group.js` tính cả tám toggle bằng
> `?? false`, nên flag nào bạn bỏ qua sẽ được gửi là **tắt**. Ví dụ bên dưới sẽ tắt sáu cài đặt
> còn lại, chứ không chỉ bật hai cái được nêu.
>
> Tệ hơn nữa ở tầng dưới CLI: `updateGroupSettings` của zca-js còn hard-code
> `blocked_members: []`, `bannFeature: 0`, `dirtyMedia: 0`, `banDuration: 0` và đưa
> `setTopicOnly` về 0 ở mỗi lần gọi. Gửi danh sách chặn rỗng tới một nhóm đang có thành viên bị
> chặn là rủi ro thật cho danh sách đó — chưa xác nhận được server Zalo coi đó là "xoá danh sách"
> hay bỏ qua, nên hãy xem lệnh này là không an toàn với nhóm mà danh sách chặn còn quan trọng,
> cho tới khi có kết luận.
>
> Trong lúc chờ sửa, hãy đọc trạng thái hiện tại bằng `group info <groupId>` trước, rồi truyền
> tường minh mọi cài đặt bạn muốn giữ.
>
> **Đã sửa trong bản phát hành kế tiếp.** `group settings` giờ đọc cài đặt hiện tại của nhóm và
> chỉ thay đổi những flag bạn truyền vào, gửi lại phần còn lại đúng như Zalo báo cáo (đã merge
> vào `v2.0-dev` ở `9ff976f`, chưa phát hành). Mọi điều nói trên vẫn đúng với bản đã phát hành —
> hãy đối chiếu `zalo-agent --version` với release notes trước khi tin tưởng.

Vì bỏ qua một flag vốn đã gửi `false`, nên `--no-join-appr` tạo ra payload giống hệt việc không
truyền gì cả. Các dạng `--no-` tồn tại để dễ đọc, không phải để diễn đạt trạng thái thứ ba.

```bash
# Bật hai cái này và TẮT sáu cái còn lại — đúng hành vi ghi đè toàn bộ nói trên
zalo-agent group settings <groupId> --join-appr --sign-admin
```
