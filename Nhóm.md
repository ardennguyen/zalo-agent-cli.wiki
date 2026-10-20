# Nhóm (`group`)

> **Từ AI agent:** MCP tool `zalo_group` lo `group leave` (có `silent`), `info`, `create`, `add-member` và `remove-member`; `zalo_get_group_members` liệt kê thành viên, `zalo_note` / `zalo_poll` lo ghi chú và bình chọn. Xem [MCP Server](MCP-Server-(VN)). Các phần còn lại của trang này chỉ dùng được qua CLI.

| Lệnh | Mô tả |
|------|-------|
| `group list [-q text]` | Danh sách tất cả nhóm; `-q/--query` lọc theo tên (không phân biệt hoa/thường và dấu) |
| `group create <name> <memberIds...>` | Tạo nhóm |
| `group history <groupId> [-n count]` | Tin nhắn gần đây, mới nhất trước — chỉ các tin kể từ lần đăng nhập này (xem bên dưới) |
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
| `group settings <groupId> [flags]` | Thay đổi những cài đặt bạn chỉ định; các cài đặt khác giữ nguyên |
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
| `group leave <groupId> [-s]` | Rời nhóm; `-s/--silent` rời mà thành viên thường không thấy thông báo; chủ nhóm vẫn thấy (chủ nhóm rời thì quyền được chuyển trước, nên hãy chuyển quyền trước để việc rời im lặng) |
| `group join <link>` | Tham gia qua link |
| `group disperse <groupId>` | Giải tán nhóm (không thể hoàn tác!) |
| `group link-preview <link> [-p page]` | Thông tin nhóm từ link mời, trước khi vào (không tham gia; `link-info` là link của nhóm của bạn) |
| `group invite-info <groupId> [--member-page n] [--member-count n]` | Một lời mời đang chờ: nhóm, người mời, thời hạn (xem `invite-boxes`) |

## Lịch sử nhóm

`group history <groupId>` đọc kho tin nhắn đám mây của Zalo, giống Zalo Web khi mở một nhóm, và in các tin mới nhất trước (mặc định 20; dùng `-n` để lấy nhiều hơn). **Lệnh chỉ lấy được tới lần đăng nhập này** (đo thực tế ngày 2026-09-30): Zalo giữ lại mọi tin cũ hơn, và khi đó output sẽ nói rõ — `filtered: true` và `hasMore: false` trong `--json`. Phần bị giữ lại không thể lấy bằng lệnh này: [`zalo-agent sync`](Bộ-Nhớ-Đệm-&-Đồng-Bộ) khôi phục lịch sử cũ hơn từ điện thoại, rồi `msg history <groupId> -t 1` đọc nó từ cache. Bản thân `group history` không đọc cũng không ghi gì vào cache cục bộ.

## Flag cài đặt

Mỗi flag đều có dạng `--no-` để tắt cài đặt đó.

| Flag | Khi bật |
|------|---------|
| `--block-name` | Thành viên không được đổi tên hay ảnh đại diện nhóm |
| `--sign-admin` | Làm nổi bật tin nhắn của quản trị viên |
| `--msg-history` | Thành viên mới được đọc lịch sử tin nhắn |
| `--join-appr` | Tham gia nhóm cần được duyệt |
| `--lock-post` | Thành viên không được tạo ghi chú hay nhắc hẹn |
| `--lock-poll` | Thành viên không được tạo bình chọn |
| `--lock-msg` | Thành viên không được gửi tin nhắn |
| `--lock-view-member` | Ẩn danh sách thành viên đầy đủ (chỉ cho cộng đồng) |
| `--topic-only` | Chỉ trưởng nhóm và quản trị viên được ghim tin nhắn, ghi chú và bình chọn |

**Chỉ những flag bạn truyền vào mới thay đổi.** `group settings` đọc cài đặt hiện tại của nhóm trước, rồi gửi lại mọi thứ bạn không nhắc tới đúng như Zalo báo cáo, kể cả các trường cấm media riêng của Zalo. Flag nào đã ở đúng giá trị yêu cầu thì chỉ được báo lại chứ không gửi, và nếu không có gì thay đổi thì lệnh không gửi request nào. Lệnh từ chối, không gửi gì, khi không có flag nào hoặc khi không đọc được cài đặt hiện tại.

Sau khi thay đổi, lệnh **đọc lại nhóm** và báo đúng những gì Zalo đang lưu. Cài đặt nào Zalo tự đổi theo sẽ được liệt kê là tác dụng phụ — đo thực tế ngày 2026-09-30, bật duyệt thành viên thì `addMemberOnly` cũng được bật, còn tắt thì cả hai cùng tắt — và thay đổi nào đã yêu cầu mà không có hiệu lực thì được cảnh báo và thoát với mã 1. `--json` trả về `changed`, `unchanged`, `sideEffects` và `notApplied`.

```bash
# Bật hai cài đặt này; mọi cài đặt khác giữ nguyên
zalo-agent group settings <groupId> --join-appr --sign-admin
```

> [!WARNING]
> **Trước 2.0.0, `group settings` ghi đè TOÀN BỘ cài đặt ở mỗi lần gọi.** Toggle nào bạn bỏ qua
> sẽ được gửi là **tắt**, và request còn mang theo một danh sách chặn rỗng — rủi ro thật cho danh
> sách chặn của nhóm. Với bản cũ hơn (`zalo-agent --version`), hãy đọc trạng thái hiện tại bằng
> `group info <groupId>` trước rồi truyền tường minh mọi cài đặt muốn giữ — hoặc nâng cấp.
