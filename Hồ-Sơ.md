# Hồ Sơ (`profile`)

| Lệnh | Mô tả |
|------|-------|
| `profile me` | Xem hồ sơ của bạn |
| `profile avatar <imagePath>` | Đổi ảnh đại diện |
| `profile bio [text]` | Xem hoặc cập nhật tiểu sử |
| `profile update [-n name] [-d YYYY-MM-DD] [-g 0\|1]` | Cập nhật tên, ngày sinh, giới tính |
| `profile avatars [-c count] [-p page]` | Danh sách bộ sưu tập ảnh đại diện |
| `profile full-avatar <friendId>` | Lấy URL ảnh đại diện đầy đủ |
| `profile avatar-url <friendIds...>` | Lấy URL ảnh đại diện |
| `profile delete-avatar <photoIds...>` | Xóa ảnh đại diện |
| `profile reuse-avatar <photoId>` | Dùng lại ảnh đại diện cũ |
| `profile settings` | Xem cài đặt quyền riêng tư |
| `profile set <setting> <value>` | Cập nhật cài đặt quyền riêng tư |
| `profile active <on\|off>` | Bật hoặc tắt trạng thái đang hoạt động |
| `profile lang <vi\|en>` | Đặt ngôn ngữ tài khoản |
| `profile lost-focus` | Báo Zalo rằng ứng dụng đã chuyển xuống nền (Zalo Web gửi khi tab mất focus) |

## Cài Đặt Quyền Riêng Tư

| Cài đặt | Giá trị |
|---------|---------|
| `online-status` | 0=ẩn, 1=hiện |
| `seen-status` | 0=ẩn, 1=hiện |
| `birthday` | 0=ẩn, 1=đầy đủ, 2=một phần |
| `receive-msg` | 1=tất cả mọi người, 2=chỉ bạn bè |
| `accept-call` | 2=bạn bè, 3=tất cả, 4=bạn bè+đã liên hệ |
| `add-by-phone` | 0=tắt, 1=bật |
| `add-by-qr` | 0=tắt, 1=bật |
| `add-by-group` | 0=tắt, 1=bật |
| `recommend` | 0=tắt, 1=bật |

```bash
zalo-agent profile set online-status 0
```
