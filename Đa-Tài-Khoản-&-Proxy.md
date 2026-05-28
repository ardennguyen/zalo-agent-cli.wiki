# Đa Tài Khoản & Proxy

Mỗi tài khoản Zalo có thể liên kết với một proxy riêng (ánh xạ 1:1).

```bash
# Đăng nhập với proxy
zalo-agent account login --proxy "http://user:pass@proxy:8080" --name "Shop A"

# Tài khoản khác, proxy khác
zalo-agent account login --proxy "socks5://user:pass@proxy2:1080" --name "Shop B"

# Danh sách tài khoản (mật khẩu luôn được ẩn)
zalo-agent account list

# Chuyển tài khoản
zalo-agent account switch <ownerId>
```

## Lưu Ý Quan Trọng

- Zalo áp dụng quy tắc **1 tài khoản = 1 thiết bị** (IMEI). Mỗi lần đăng nhập QR tự tạo IMEI duy nhất.
- Dùng **1 proxy riêng cho mỗi tài khoản** — dùng chung proxy có nguy cơ bị khóa cả hai tài khoản.
- Hỗ trợ: `http://`, `https://`, `socks5://`
- Mật khẩu proxy **không bao giờ** hiển thị — luôn được ẩn bằng `***`.
