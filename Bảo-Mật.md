# Bảo Mật

- Thông tin xác thực lưu tại `~/.zalo-agent-cli/credentials/` với quyền **0600** (chỉ chủ sở hữu)
- Cấu hình proxy lưu riêng biệt với thông tin xác thực
- Mật khẩu proxy **không bao giờ** hiển thị trong output — luôn được ẩn
- HTTP server QR chỉ lắng nghe trên `127.0.0.1`
- File thông tin xác thực xuất ra được tạo với quyền **0600**
- `account remove` (và `logout --purge`) hủy phiên phía server trước (khi xóa tài khoản đang active/đăng nhập, dùng cùng lệnh `logoutV2()` mà `logout` dùng), sau đó xóa toàn bộ thư mục dữ liệu cục bộ của tài khoản đó — sẽ từ chối nếu một daemon `listen` vẫn đang giữ lock, để không xóa file của một process đang chạy

## Cấu Trúc Lưu Trữ

```
~/.zalo-agent-cli/
├── accounts.json              # Danh sách tài khoản
├── credentials/
│   ├── cred_<ownId1>.json     # Thông tin xác thực từng tài khoản (0600)
│   └── cred_<ownId2>.json
├── accounts/
│   ├── <ownId1>/
│   │   ├── zalo.db            # Cache tin nhắn / DB đồng bộ
│   │   ├── media/              # Media đã tải về
│   │   ├── sync/                # RSA sync keys + dữ liệu sync cũ
│   │   └── daemon.lock          # Giữ trong khi daemon `listen` đang chạy
│   └── <ownId2>/
└── qr.png                     # QR code được tạo gần nhất
```
