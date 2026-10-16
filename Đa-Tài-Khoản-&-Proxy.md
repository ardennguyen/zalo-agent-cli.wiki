# Đa Tài Khoản & Proxy

Mỗi tài khoản Zalo có thể liên kết với một proxy riêng (ánh xạ 1:1).

```bash
# Đăng nhập với proxy
zalo-agent account login --proxy "http://user:pass@proxy:8080" --name "Shop A"

# Tài khoản khác, proxy khác
zalo-agent account login --proxy "socks5://user:pass@proxy2:1080" --name "Shop B"

# Danh sách tài khoản (mật khẩu luôn được ẩn)
zalo-agent account list

# Chuyển tài khoản mặc định
zalo-agent account switch <ownerId>
```

## Chạy Nhiều Tài Khoản Đồng Thời

`account switch` thay đổi tài khoản mặc định trong `accounts.json`. Khi cần chạy nhiều tài khoản cùng lúc (nhiều daemon `listen`, nhiều MCP server, hoặc các script CLI chạy song song), hãy truyền `--account <ownerId>` (hoặc biến môi trường `ZALO_ACCOUNT=<ownerId>`) để ghim từng tiến trình vào đúng tài khoản đã đăng ký mà không ghi đè `accounts.json`:

```bash
# Chạy đồng thời hai listener độc lập
zalo-agent listen --account <ACCOUNT_A> -w https://your-crm/webhook/a
zalo-agent listen --account <ACCOUNT_B> -w https://your-crm/webhook/b

# Hoặc chạy hai MCP server trên hai cổng khác nhau
zalo-agent mcp start --account <ACCOUNT_A> --http 3847 --auth <TOKEN_A>
zalo-agent mcp start --account <ACCOUNT_B> --http 3848 --auth <TOKEN_B>

# Gửi lệnh lẻ tới đúng tài khoản (tự động đi qua daemon của tài khoản đó nếu đang chạy)
zalo-agent --account <ACCOUNT_A> msg send <THREAD_ID> "Tin từ Shop A"
```

## Lưu Ý Quan Trọng

- Zalo áp dụng quy tắc **1 tài khoản = 1 thiết bị** (IMEI). Mỗi lần đăng nhập QR tự tạo IMEI duy nhất.
- Dùng **1 proxy riêng cho mỗi tài khoản** — dùng chung proxy có nguy cơ bị khóa cả hai tài khoản.
- Hỗ trợ: `http://`, `https://`, `socks5://`
- Mật khẩu proxy **không bao giờ** hiển thị — luôn được ẩn bằng `***`.

