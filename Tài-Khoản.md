# Tài Khoản (`account`)

| Lệnh | Mô tả |
|------|-------|
| `account list` | Danh sách tài khoản đã đăng ký |
| `account login [-p proxy] [-n name] [--qr-url]` | Đăng nhập tài khoản mới |
| `account switch <ownerId>` | Chuyển tài khoản đang dùng |
| `account remove <ownerId>` | Xóa tài khoản và thông tin xác thực |
| `account info` | Xem tài khoản đang hoạt động |
| `account export [ownerId] [-o path]` | Xuất thông tin xác thực |

```bash
zalo-agent account list
#   ★  356721...  Shop A   http://user:***@proxy:8080
#      789012...  Shop B   socks5://user:***@proxy2:1080

zalo-agent account switch 789012...
```
