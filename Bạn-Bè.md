# Bạn Bè (`friend`)

> **Từ AI agent:** MCP tool `zalo_friend` lo trạng thái kết bạn, lời mời đã gửi và đã nhận, gửi / chấp nhận / từ chối / huỷ lời mời và danh sách bạn bè. Xem [MCP Server](MCP-Server-(VN)). Các phần còn lại của trang này chỉ dùng được qua CLI.

| Lệnh | Mô tả |
|------|-------|
| `friend list` | Danh sách tất cả bạn bè |
| `friend search <name>` | Tìm bạn theo tên hiển thị, tên Zalo hoặc biệt danh bạn đã đặt (lấy thread_id) |
| `friend online` | Danh sách bạn đang online |
| `friend find <query>` | Tìm theo số điện thoại hoặc ID |
| `friend info <userId>` | Xem hồ sơ người dùng |
| `friend add <userId> [-m msg]` | Gửi lời mời kết bạn |
| `friend accept <userId>` | Chấp nhận lời mời |
| `friend remove <userId>` | Xóa bạn bè |
| `friend block <userId>` | Chặn người dùng |
| `friend unblock <userId>` | Bỏ chặn người dùng |
| `friend last-online <userId>` | Kiểm tra lần cuối online |
| `friend find-username <username>` | Tìm theo tên Zalo |
| `friend alias <friendId> <alias>` | Đặt biệt danh |
| `friend alias-list [-c count] [-p page]` | Danh sách tất cả biệt danh |
| `friend alias-remove <friendId>` | Xóa biệt danh |
| `friend reject <userId>` | Từ chối lời mời kết bạn |
| `friend undo-request <userId>` | Hủy lời mời đã gửi |
| `friend sent-requests` | Danh sách lời mời đã gửi |
| `friend request-status <userId>` | Kiểm tra trạng thái lời mời |
| `friend close` | Danh sách bạn thân |
| `friend recommendations` | Gợi ý kết bạn & lời mời đã nhận |
| `friend find-phones <phones...>` | Tìm người dùng theo số điện thoại |
| `friend qr <userIds...>` | Ảnh QR (URL) của một hoặc nhiều người; Zalo trả cho id của chính bạn, còn với một người bạn thì khi đo trả về rỗng |
| `friend common-groups <friendIds...>` | Các nhóm chung với từng người bạn |
| `friend biz <friendId>` | Thông tin tài khoản doanh nghiệp của một người (ngành, địa chỉ, website, email) |
| `friend block-feed <userId> [--unblock]` | Ẩn bài đăng của một người khỏi bảng tin; `--unblock` hiện lại |

## Ví Dụ

```bash
# Tìm người theo số điện thoại
zalo-agent friend find 0901234567

# Đặt biệt danh
zalo-agent friend alias <friendId> "Sếp"

# Xem ai đã gửi lời mời kết bạn
zalo-agent friend recommendations
```
