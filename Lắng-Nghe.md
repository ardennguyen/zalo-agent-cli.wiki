# Lắng Nghe (`listen`)

Lắng nghe tin nhắn real-time với webhook và lưu trữ cục bộ.

```bash
# Lắng nghe cơ bản
zalo-agent listen

# Chỉ tin nhắn cá nhân + webhook
zalo-agent listen -f user -w https://your-n8n.com/webhook/zalo

# Lưu tin nhắn cục bộ dạng JSONL
zalo-agent listen --save ./zalo-logs

# Chế độ JSON + lưu + webhook
zalo-agent --json listen --save ./zalo-logs -w https://webhook.url

# Tự động chấp nhận lời mời kết bạn
zalo-agent listen --auto-accept
```

## Flag

| Flag | Mặc định | Mô tả |
|----|----------|-------|
| `-e, --events <types>` | `message,friend` | Loại sự kiện: `message`, `friend`, `group`, `reaction` |
| `-f, --filter <type>` | `all` | Lọc: `user` (cá nhân), `group` (nhóm), `all` |
| `-w, --webhook <url>` | — | POST mỗi sự kiện dạng JSON tới URL này |
| `--save <dir>` | — | Lưu JSONL cục bộ (mỗi thread một file) |
| `--no-self` | `false` | Bỏ qua tin nhắn của chính mình |
| `--auto-accept` | `false` | Tự động chấp nhận lời mời kết bạn |

> Mặc định của `-e` là `message,friend` — **sự kiện `group` và `reaction` chỉ được phát khi bạn yêu cầu rõ ràng.**

## Ngoài việc in ra màn hình

`listen` không chỉ đọc. Mỗi lần chạy nó còn:

- **Ghi vào cache SQLite cục bộ** — mọi tin nhắn nhận được đều vào `~/.zalo-agent-cli/accounts/<ownId>/zalo.db`. Đây là thứ giúp [`msg history`](Tin-Nhắn) trả về nhiều hơn hẳn ~20 tin mà API Zalo cho. Xem [Bộ nhớ đệm & Đồng bộ](Bộ-Nhớ-Đệm-&-Đồng-Bộ).
- **Tự tải media** — ảnh, audio, video về `accounts/<ownId>/media/`, sắp xếp theo thread, tên file có ngày và người gửi.
- **Giữ lock độc quyền** — `daemon.lock`. Chạy `listen` lần hai cho cùng tài khoản sẽ bị từ chối; `account remove` / `logout --purge` dừng lại khi lock còn giữ (báo kèm PID). Lock cũ do tiến trình bị kill để lại sẽ tự được thu hồi.
- **Báo cáo khoảng trống** — ghi lại thời điểm kết nối/mất kết nối; lúc khởi động hoặc sau reconnect, khoảng thời gian không kết nối được ghi nhận và in ra kèm đúng lệnh khắc phục: `zalo-agent sync --from <YYYY-MM-DD>`, lấy mốc từ chính đầu khoảng trống đó. Daemon **cố ý không** tự lấp: bản khôi phục cần bạn bấm "ĐỒNG BỘ NGAY" trên điện thoại, và không lần khởi động lại nào của daemon nên làm phiền bạn. **Bạn không cần dừng daemon để chạy lệnh đó** — [`zalo-agent sync`](Bộ-Nhớ-Đệm-&-Đồng-Bộ) thực hiện khôi phục ngay trên socket của daemon, nên nó vẫn tiếp tục lắng nghe. Khoảng trống vẫn ở trạng thái chờ cho tới khi một lần chạy như vậy hoàn tất.

## Lưu Trữ JSONL

Mỗi luồng hội thoại tạo một file riêng (`<threadId>.jsonl`), mỗi dòng là một đối tượng JSON chứa dữ liệu sự kiện và trường `savedAt`.

Hữu ích như bản lưu trữ dễ mang đi — còn để truy vấn thì nên dùng `zalo.db` qua `msg history`.

## `listen` và `mcp start`

Cả hai đều mở WebSocket duy nhất của tài khoản, nên **không thể chạy đồng thời cho cùng một tài khoản**.

| | `listen` | [`mcp start`](MCP-Server-(VN)) |
|---|---|---|
| Bên tiêu thụ | Webhook, file JSONL, pipeline shell | MCP client (Claude Code, Cursor…) |
| Cách nhận | Push — mỗi sự kiện một POST/dòng | Pull — agent gọi `zalo_get_messages` kèm cursor |
| Lưu trữ | Ghi mọi tin vào `zalo.db` + JSONL | Chỉ ring buffer trong bộ nhớ (mất khi restart) |
| Lọc | `-f/--filter`, `--no-self` | Glob `watchThreads` + bộ lọc nhiễu trong `mcp-config.json` |
| Gửi tin | Lệnh `msg send` riêng | Tool `zalo_send_message` |
