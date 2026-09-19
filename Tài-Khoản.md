# Tài Khoản (`account`)

| Lệnh | Mô tả |
|------|-------|
| `account list` | Danh sách tài khoản đã đăng ký |
| `account login [-p proxy] [-n name] [--qr-url]` | Đăng nhập tài khoản mới |
| `account switch <ownerId>` | Chuyển tài khoản đang dùng |
| `account remove <ownerId>` | Xóa hoàn toàn một tài khoản: hủy phiên đăng nhập phía server (nếu đang active/đăng nhập), xóa toàn bộ thư mục dữ liệu cục bộ (db, media, sync keys, daemon.lock), xóa thông tin xác thực, và xóa khỏi danh sách tài khoản |
| `account info` | Xem tài khoản đang hoạt động |
| `account export [ownerId] [-o path]` | Xuất thông tin xác thực |
| `account devices` | Liệt kê thiết bị/phiên đang liên kết với tài khoản đang dùng (chỉ đọc) |

```bash
zalo-agent account list
#   ★  356721...  Shop A   http://user:***@proxy:8080
#      789012...  Shop B   socks5://user:***@proxy2:1080

zalo-agent account switch 789012...
```
