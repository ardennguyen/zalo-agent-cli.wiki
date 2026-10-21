# Cài Đặt VPS / Không Màn Hình

## Phương án A: QR qua trình duyệt (khuyến nghị)

```bash
zalo-agent login
# Kết quả: QR available at http://your-vps-ip:18927/qr
```

Mở URL trên trình duyệt, quét bằng **Zalo app > Quét mã QR**.

> Server tự phát hiện IP công khai và thử các cổng 18927, 8080, 3000, 9000.
> Đảm bảo ít nhất một cổng được mở trong tường lửa.

## Phương án B: Xuất/nhập thông tin xác thực

```bash
# Trên máy cục bộ
zalo-agent login
zalo-agent account export --output ./creds.json

# Chuyển lên server
scp ./creds.json user@server:~/

# Trên server (không cần quét QR)
zalo-agent login --credentials ~/creds.json
```

Đặt `chmod 600 creds.json`, không bao giờ commit vào git, và xóa khỏi server sau khi đăng nhập thành công — file này chứa session token còn hiệu lực.

## Chạy dịch vụ trên VPS

### Listener (chuyển tiếp webhook)

```bash
npm install -g pm2
pm2 start "zalo-agent listen --webhook https://your-n8n/webhook/zalo --no-self" --name zalo-listener
# Khi chạy nhiều tài khoản trên một VPS, ghim từng tiến trình bằng --account <ACCOUNT_ID>:
# pm2 start "zalo-agent listen --account <ACCOUNT_ID> --webhook https://your-n8n/webhook/zalo --no-self" --name zalo-listener-a
pm2 startup && pm2 save
```

### MCP server (AI agent từ xa)

```bash
zalo-agent mcp start --http 3847 --auth "$(openssl rand -hex 32)" --host 0.0.0.0
```

> `listen` và `mcp start` **không chạy đồng thời được trên cùng một tài khoản** — Zalo chỉ cho một WebSocket mỗi tài khoản. Tuy nhiên, nhiều tài khoản khác nhau **có thể** chạy đồng thời trên cùng một máy bằng cách truyền `--account <ACCOUNT_ID>` (và cổng `--http` riêng cho mỗi MCP server).
> Không bao giờ bind `--host 0.0.0.0` mà thiếu `--auth`. Xem [MCP Server (VN)](MCP-Server-(VN)) và [Bảo mật](Bảo-Mật).

### OA webhook listener

```bash
pm2 start "zalo-agent oa listen -p 3000 -s <OA_SECRET>" --name zalo-oa
```

Webhook OA cần URL HTTPS trên domain đã xác thực — đặt reverse proxy (nginx, Caddy, Cloudflare) phía trước. Xem [Official Account (VN)](Official-Account-(VN)).

> [!IMPORTANT]
> **Access token OA hết hạn sau ~25 giờ.** Listener chạy dài ngày sẽ bắt đầu báo lỗi `-216` sau khoảng một ngày. Hãy đặt cron làm mới:
> ```bash
> 0 */12 * * * zalo-agent oa refresh --oa-id default >/dev/null 2>&1
> ```

## Khôi phục lịch sử trên máy headless

[`zalo-agent sync`](Bộ-Nhớ-Đệm-&-Đồng-Bộ) nạp vào `zalo.db` những tin nhắn có trước khi listener chạy. Nó cần ai đó bấm xác nhận **trên điện thoại** sở hữu tài khoản, nên chạy qua SSH vẫn được nhưng không thể chạy không người trông: hãy chạy khi chủ máy đang sẵn sàng bấm.

**Cứ để daemon chạy.** Daemon `listen` (hoặc `mcp start`) công bố một sync channel, và `sync` thực hiện việc khôi phục ngay trên socket của daemon đó — nó vẫn tiếp tục nhận tin nhắn mới trong suốt quá trình.

```bash
zalo-agent sync --from 2026-09-01   # xác nhận "ĐỒNG BỘ NGAY" trên điện thoại
```

> [!WARNING]
> **Không** dừng listener khi chạy sync. Công thức cũ `pm2 stop` → sync → `pm2 start` giờ gây hại: khoảng thời gian daemon tắt sẽ tạo ra một khoảng trống dữ liệu mới — đúng thứ mà lệnh sync định lấp.

## Nhiều tài khoản và giám sát (engine 2.5.6+)

- **File cho trình giám sát:** `zalo-agent fleet generate --out <dir>` ghi systemd template unit (`zalo-mcp@<ownId>`), file env kèm token tự sinh cho từng tài khoản, và Caddyfile. Xem [Đa tài khoản & Proxy](Đa-Tài-Khoản-&-Proxy) và [Cấu hình](Cấu-Hình).
- **Giám sát:** `GET /ready` (200 chỉ khi socket Zalo đang kết nối), `/status` và `/metrics` (Prometheus, sau token), `zalo-agent fleet status --check`. Mẫu scrape và cảnh báo: `docs/config-samples/monitoring/`.
- **Log:** `ZALO_LOG_LEVEL=info` (mặc định) giữ `daemon.log` của một daemon bận ở mức thay đổi trạng thái; xoay vòng ở 50 MB (`ZALO_LOG_MAX_SIZE`, `ZALO_LOG_KEEP`), và `ZALO_LOG_FORMAT=json` hợp với công cụ thu log.
- **Bên nhận webhook chết không làm mất gì:** webhook được xếp hàng trên đĩa và thử lại (`zalo-agent mcp webhook status`).

## Tường lửa

| Port | Dùng cho |
|------|----------|
| 18927 / 8080 / 3000 / 9000 | HTTP server hiển thị QR đăng nhập (lấy port trống đầu tiên; đổi bằng `--qr-port`) |
| 3847 | MCP HTTP transport (mặc định) |
| 3456 | OAuth callback server của OA |
| 3000 | OA webhook listener (mặc định) |

Xem thêm: [Cấu hình](Cấu-Hình) — `.env`, `mcp-config.json`, systemd và reverse proxy sao chép dùng ngay cho từng mô hình.
