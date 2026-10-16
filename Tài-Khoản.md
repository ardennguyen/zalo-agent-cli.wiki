# Tài Khoản (`account`)

| Lệnh | Mô tả |
|------|-------|
| `account list` | Danh sách tài khoản đã đăng ký |
| `account login [-p proxy] [-n name] [--qr-url]` | Đăng nhập tài khoản mới |
| `account switch <ownerId>` | Chuyển tài khoản đang dùng |
| `account remove <ownerId>` | Xóa hoàn toàn một tài khoản: yêu cầu Zalo kết thúc phiên (nếu là tài khoản đang dùng), xóa toàn bộ thư mục dữ liệu cục bộ (db, media, sync keys, daemon.lock), xóa thông tin xác thực, và xóa khỏi danh sách tài khoản. Từ chối chạy khi daemon `listen`/`mcp` đang giữ tài khoản đó. Lần đăng nhập chỉ thật sự kết thúc ở phía Zalo khi gỡ phiên khỏi danh sách thiết bị đang đăng nhập trên điện thoại — xem [Đăng nhập & Đăng xuất](Đăng-Nhập-&-Đăng-Xuất) |
| `account info` | Xem tài khoản đang hoạt động |
| `account export [ownerId] [-o path]` | Xuất thông tin xác thực |
| `account devices` | Liệt kê thiết bị/phiên đang liên kết với tài khoản đang dùng (chỉ đọc) |

```bash
zalo-agent account list
#   ★  356721...  Shop A   http://user:***@proxy:8080
#      789012...  Shop B   socks5://user:***@proxy2:1080

# Chuyển tài khoản mặc định trong accounts.json
zalo-agent account switch <ACCOUNT_ID>

# Hoặc ghim một tài khoản cụ thể cho từng lệnh / daemon mà không đổi accounts.json
zalo-agent --account <ACCOUNT_ID> msg send <THREAD_ID> "Xin chào!"
ZALO_ACCOUNT=<ACCOUNT_ID> zalo-agent listen
```

