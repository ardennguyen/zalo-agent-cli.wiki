# Đa Tài Khoản & Proxy

Mỗi tài khoản Zalo có thể gắn với một proxy riêng (ánh xạ 1:1).

```bash
# Đăng nhập với proxy
zalo-agent account login --proxy "http://user:pass@proxy:8080" --name "Shop A"

# Tài khoản khác, proxy khác
zalo-agent account login --proxy "http://user:pass@proxy2:8080" --name "Shop B"

# Danh sách tài khoản (mật khẩu luôn được ẩn)
zalo-agent account list

# Chuyển tài khoản mặc định
zalo-agent account switch <ownerId>
```

Proxy của tài khoản được dùng cho mọi việc tài khoản đó làm: đăng nhập, các yêu cầu, socket trực tiếp, khôi phục lịch sử và tải media. Xem [Tài khoản](Tài-Khoản) cho mọi lệnh `account`.

## Chạy Nhiều Tài Khoản Đồng Thời

`account switch` đổi tài khoản mặc định trong `accounts.json`. Khi chạy nhiều tài khoản cùng lúc (nhiều daemon `listen`, nhiều MCP server, hoặc nhiều script CLI song song), hãy truyền `--account <ownerId>` (hoặc đặt `ZALO_ACCOUNT=<ownerId>`) để ghim từng tiến trình vào đúng một tài khoản đã đăng ký mà không đụng tới `accounts.json`:

```bash
# Chạy đồng thời hai listener độc lập
zalo-agent listen --account <ACCOUNT_A> -w https://crm.example.com/webhook/a
zalo-agent listen --account <ACCOUNT_B> -w https://crm.example.com/webhook/b

# Gửi lệnh lẻ tới đúng tài khoản (tự đi qua daemon của tài khoản đó nếu đang chạy)
zalo-agent --account <ACCOUNT_A> msg send <THREAD_ID> "Từ Shop A"
```

**Hai MCP server trên hai cổng khác nhau.** Giữ cổng và token trong biến môi trường, không bao giờ `--auth <token>` trên dòng lệnh (`ps` và lịch sử shell sẽ thấy nó). Một file `.env` có thể chứa cả hai, với hậu tố theo tài khoản:

```bash
# ~/.zalo-agent-cli/.env (quyền 600)
ZALO_MCP_HTTP_PORT_<ACCOUNT_A>=3847
ZALO_MCP_AUTH_TOKEN_<ACCOUNT_A>=<64 ký tự hex>
ZALO_MCP_HTTP_PORT_<ACCOUNT_B>=3848
ZALO_MCP_AUTH_TOKEN_<ACCOUNT_B>=<64 ký tự hex khác>
```

```bash
zalo-agent mcp start --account <ACCOUNT_A>
zalo-agent mcp start --account <ACCOUNT_B>
```

Hoặc mỗi tài khoản một file env với `--env-file <path>` (bố cục mà `fleet generate` ghi ra: `/etc/zalo-mcp/accounts/<ownId>.env`). Tạo token bằng `openssl rand -hex 32`. Xem [Cấu hình](Cấu-Hình).

> Mỗi tài khoản chỉ chạy ở **một** nơi. `listen` và `mcp start` không thể cùng giữ một tài khoản (Zalo chỉ cho một socket cho mỗi phiên đăng nhập), và hai bản sao của cùng một phiên đăng nhập trên hai máy sẽ đá nhau ra. Các tài khoản khác nhau thì chạy song song thoải mái.

## Vận Hành Nhiều Tài Khoản

Từ vài tài khoản trở lên, hãy dùng các lệnh `fleet`: bảng cổng (`fleet ports`), một bảng trạng thái (`fleet status`, `--check` cho timer), `fleet start|stop|restart` theo lô và điều khiển unit systemd khi tài khoản có unit, `fleet purge` cho timer dọn theo hạn mức và thời hạn lưu, `fleet generate` cho unit systemd, file env có token riêng cho từng tài khoản, lệnh `za`, các timer và Caddyfile, và `fleet serve`, bộ điều khiển fleet mà CRM dùng để thêm tài khoản bằng QR và khởi động, dừng hay gỡ tài khoản. Tất cả ở [Vận hành Fleet & CRM](Vận-Hành-Fleet-&-CRM); dựng VPS từng bước ở [Cài đặt VPS](Cài-Đặt-VPS).

Rải tải lúc khởi động khi nhiều tài khoản trên một máy: `ZALO_START_JITTER=30` (chờ ngẫu nhiên trước mỗi lần đăng nhập), `ZALO_LOGIN_SLOTS=3` (tối đa ba tài khoản đăng nhập cùng lúc) và, với [hiện diện](Hiện-Diện) on-demand, `ZALO_CONNECT_SLOTS=16` (tối đa 16 tài khoản được đánh thức cùng lúc).

## Lưu Ý Quan Trọng

- **Zalo chỉ giữ một phiên đăng nhập web cho mỗi tài khoản.** CLI hoặc server chính là phiên đó: đăng nhập cùng tài khoản vào Zalo trên trình duyệt sẽ đăng xuất nó. Hãy dùng điện thoại hoặc ứng dụng Zalo trên máy tính song song.
- **Device id.** Lần đăng nhập QR đầu tiên của một tài khoản trên máy này nhận một device id (imei) mới; **đăng nhập lại** bằng QR một tài khoản đã lưu ở đây thì giữ nguyên nó, nên hàng đợi offline của Zalo cho tài khoản vẫn còn. Mỗi thiết bị mới thêm một mục vào danh sách thiết bị trên điện thoại, và phiên web cũ hơn bị đăng xuất: đó là chuyện bình thường. Xem [Đăng nhập & Đăng xuất](Đăng-Nhập-&-Đăng-Xuất).
- Dùng **1 proxy riêng cho mỗi tài khoản**: dùng chung proxy dễ khiến cả hai tài khoản bị gắn cờ.
- Hỗ trợ: proxy `http://` và `https://` (HTTP CONNECT). URL `socks5://` bị từ chối khi đăng nhập.
- Mật khẩu proxy **không bao giờ** hiển thị: luôn được che thành `***`.
