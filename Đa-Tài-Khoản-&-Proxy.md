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

## Vận Hành Nhiều Tài Khoản (engine 2.5.6+)

Một tài khoản là một daemon, nên một trăm tài khoản là một trăm daemon, mỗi cái có port, token và unit riêng. `zalo-agent fleet` làm những việc người vận hành thường phải tự viết script:

```bash
zalo-agent fleet generate --out ./fleet --domain crm.example.com   # systemd unit, file env kèm token tự sinh, bảng port, Caddyfile
zalo-agent fleet status                                            # một bảng: trạng thái, socket, sự kiện gần nhất, hàng đợi webhook, khoảng hở, bộ nhớ
zalo-agent fleet status --check                                    # thoát mã 1 trừ khi mọi tài khoản đều đang chạy (cho cron)
zalo-agent fleet start --batch 5 --stagger 15 --env-dir /etc/zalo-mcp/accounts   # theo từng lô xáo trộn, nghỉ giữa các lô
zalo-agent fleet restart --unhealthy                               # chỉ các daemon đang chết hoặc không trả lời
zalo-agent fleet ports                                             # port của từng tài khoản, gán một lần và không bao giờ đổi
```

`fleet` không cần phiên Zalo: nó đọc file và hỏi từng daemon qua kênh loopback. Token được sinh với quyền 600 và không bao giờ in ra. Khởi động lại không sửa được bên nhận webhook, nên `--unhealthy` để yên phần tồn đọng, và `fleet restart` trần không khởi động lại gì cả. Để rải việc khởi động lại mà không cần trình giám sát, `ZALO_START_JITTER=30` chờ ngẫu nhiên 0–30 giây trước mỗi lần đăng nhập và `ZALO_LOGIN_SLOTS=3` chỉ cho tối đa ba daemon trên máy đăng nhập cùng lúc. Hàng trăm tài khoản cần mỗi tài khoản một proxy; xem [Cài đặt VPS](Cài-Đặt-VPS).

## Lưu Ý Quan Trọng

- Zalo áp dụng quy tắc **1 tài khoản = 1 thiết bị** (IMEI). Mỗi lần đăng nhập QR tự tạo IMEI duy nhất.
- Dùng **1 proxy riêng cho mỗi tài khoản** — dùng chung proxy có nguy cơ bị khóa cả hai tài khoản.
- Hỗ trợ: `http://`, `https://`, `socks5://`
- Mật khẩu proxy **không bao giờ** hiển thị — luôn được ẩn bằng `***`.

