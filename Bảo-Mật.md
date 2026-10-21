# Bảo Mật

- Thông tin xác thực lưu tại `~/.zalo-agent-cli/credentials/` với quyền **0600** (chỉ chủ sở hữu)
- Cấu hình proxy lưu riêng biệt với thông tin xác thực
- Mật khẩu proxy **không bao giờ** hiển thị trong output — luôn được ẩn
- HTTP server QR mặc định chỉ lắng nghe trên `127.0.0.1` — nhưng `zalo-agent login --qr-url` sẽ bind `0.0.0.0` để máy khác xem được mã QR. Trang đó phục vụ một **token đăng nhập còn hiệu lực**: ai truy cập được port và quét mã sẽ chiếm được phiên. Chỉ dùng `--qr-url` trên mạng bạn tin tưởng, và chỉ trong vài giây bạn thực sự cần
- File thông tin xác thực xuất ra được tạo với quyền **0600**
- Mọi lần `logout` đều xóa credentials đã lưu, còn `logout --purge` / `account remove` xóa thêm toàn bộ thư mục dữ liệu cục bộ của tài khoản đó — tất cả đều từ chối và không thay đổi gì nếu một daemon `listen`/`mcp` vẫn đang giữ lock, để không xóa file của một process đang chạy
- **Đăng xuất không thu hồi lần đăng nhập ở phía Zalo.** Các lệnh đăng xuất của Zalo (`GET /api/login/logOut` của bản production, rồi `logoutV2`) chỉ hủy khóa phiên của máy này. Đo thực tế ngày 2026-09-30, thông tin đăng nhập đã lưu vẫn tự đăng nhập lại được ngay sau đó, nên mọi bản sao credentials — file `creds.json` đã xuất, bản sao lưu — vẫn dùng được cho tới khi phiên bị gỡ khỏi danh sách thiết bị đang đăng nhập trên điện thoại; thao tác đó thu hồi nó ngay lập tức. Hãy làm vậy mỗi khi credentials có thể đã bị lộ
- Credentials của Official Account lưu riêng tại `~/.zalo-agent/oa-credentials.json` (cũng quyền **0600**) — khác thư mục với tài khoản cá nhân (`~/.zalo-agent-cli/`)
- Webhook OA verify MAC bằng HMAC-SHA256, so sánh timing-safe; body request giới hạn 1MB
- MCP HTTP transport **không bắt buộc xác thực** — `--auth` là tùy chọn. Nếu khởi động mà không có nó, `POST /mcp` hoàn toàn mở tại địa chỉ mà `--host` chỉ định, và bất kỳ ai truy cập được port đều đọc và gửi tin nhắn dưới danh nghĩa bạn. Khi *có* `--auth <token>`, bearer token được so sánh timing-safe. `/health` là endpoint duy nhất không cần auth. Server bind `127.0.0.1` trừ khi đổi bằng `--host` — **không bao giờ bind ra ngoài loopback mà thiếu `--auth`**
- `zalo.db` và media tải về chứa nội dung tin nhắn thật ở dạng plaintext; bản **theo từng tài khoản** bị xóa bởi `logout --delete-history`, `logout --purge`, và `account remove`
- Sổ đăng ký tài khoản (`accounts.json`), thông tin xác thực và `mcp-config.json` được ghi **nguyên tử** (file tạm đổi tên đè lên đích, tạo với quyền `0600`), và thay đổi sổ đăng ký chạy dưới khóa: hai bên ghi không còn làm mất thay đổi của nhau, bên đọc không bao giờ thấy file ghi dở, và sổ đăng ký tồn tại nhưng không đọc được là một **lỗi không thay đổi gì**, không bao giờ bị coi là "không có tài khoản" (engine 2.5.6+)
- `GET /status` và `GET /metrics` nằm sau bearer token; chỉ `/health` và `/ready` (tiến trình có trả lời, socket có kết nối) là mở. Hãy đưa token cho daemon qua `ZALO_MCP_AUTH_TOKEN` thay vì `--auth` để nó không hiện trong `ps`; `fleet generate` ghi token riêng cho từng tài khoản với quyền 600 và không bao giờ in ra
- `daemon.log` ở mức debug chứa địa chỉ bên gọi và nội dung tin nhắn; mức `info` mặc định không ghi chúng

> [!NOTE]
> Hiện mọi bộ tải media đều ghi vào **cùng một** thư mục theo tài khoản, `~/.zalo-agent-cli/accounts/<ownId>/media/<threadId>/` — `listen`, `msg`, `sync-media` và `zalo_view_media` của MCP server dùng chung một code path. Vì vậy purge có xóa file đính kèm đã tải. Nếu bạn trỏ `media.downloadDir` (trong `mcp-config.json`) sang nơi khác thì nơi đó nằm ngoài thư mục tài khoản và purge sẽ **không** dọn.

## Cấu Trúc Lưu Trữ

```
~/.zalo-agent-cli/
├── accounts.json              # Danh sách tài khoản
├── mcp-config.json            # Cấu hình MCP server (tùy chọn)
├── credentials/
│   ├── cred_<ownId1>.json     # Thông tin xác thực từng tài khoản (0600)
│   └── cred_<ownId2>.json
├── accounts/
│   ├── <ownId1>/
│   │   ├── zalo.db            # Cache tin nhắn / DB đồng bộ
│   │   ├── media/<threadId>/  # Toàn bộ media đã tải — bị purge xóa
│   │   ├── sync/              # Bộ đệm tài nguyên WASM (zproto-cache/)
│   │   ├── daemon.lock        # Giữ trong khi daemon `listen`/`mcp` đang chạy
│   │   └── daemon-channel.json # Cổng IPC loopback + bearer token (0600) khi daemon đang chạy
│   └── <ownId2>/
└── qr.png                     # QR code được tạo gần nhất
```

Từng nhánh thư mục có thể tách sang vị trí riêng qua `--config-dir`, `--credentials-dir`, `--data-dir`, `--media-dir`, và `--oa-dir` (hoặc các biến môi trường `ZALO_*_DIR` tương ứng) — ví dụ đặt `credentials/` trên phân vùng mã hóa còn `media/` trên ổ dung lượng lớn.

Credentials của Official Account nằm hoàn toàn ngoài cây thư mục này, tại `~/.zalo-agent/oa-credentials.json` (trừ khi ghi đè bằng `--oa-dir` / `ZALO_OA_DIR`) — chú ý không có `-cli`. Không lệnh purge nào của tài khoản cá nhân đụng tới chúng.

