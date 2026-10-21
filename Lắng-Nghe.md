# Lắng Nghe (`listen`)

Lắng nghe tin nhắn real-time với webhook và lưu trữ cục bộ.

```bash
# Lắng nghe cơ bản
zalo-agent listen

# Chạy ngầm không chiếm cửa sổ terminal (log tại ~/.zalo-agent-cli/accounts/<ownId>/daemon.log)
zalo-agent listen -d

# Kiểm tra trạng thái hoặc dừng daemon chạy ngầm
zalo-agent listen --status
zalo-agent listen --stop

# Chỉ tin nhắn cá nhân + webhook
zalo-agent listen -f user -w https://your-n8n.com/webhook/zalo

# Lưu tin nhắn cục bộ dạng JSONL
zalo-agent listen --save ./zalo-logs

# Chế độ JSON + lưu + webhook
zalo-agent --json listen --save ./zalo-logs -w https://webhook.url

# Tự động chấp nhận lời mời kết bạn
zalo-agent listen --auto-accept

# Chỉ in ra một số loại sự kiện cụ thể
zalo-agent listen -e message,read

# Ghim listener vào một tài khoản đã đăng ký (chạy nhiều tài khoản đồng thời)
zalo-agent listen --account <ACCOUNT_ID> -w https://your-n8n.com/webhook/zalo
```

## Flag

| Flag | Mặc định | Mô tả |
|----|----------|-------|
| `--account <id>` | tài khoản đang dùng | Ghim đúng một account ID số đã đăng ký (hoặc đặt biến môi trường `ZALO_ACCOUNT`) |
| `-e, --events <types>` | `message,friend,group,reaction,read` | Loại sự kiện: `message`, `friend`, `group`, `reaction`, `read`; thêm tùy chọn (không có trong mặc định): `typing` (ai đó đang soạn tin) và `upload` (Zalo đã xử lý xong video hoặc tệp bạn tải lên; in `upload_attachment` kèm `fileId` và `fileUrl` — zca-js đã dùng chính khung này để hoàn tất việc gửi, nên đây chỉ thêm một dòng đầu ra và không cần để gửi tệp; đã thấy thực tế khi gửi một tệp qua `listen -d` đang chạy). Cả hai không được lưu |
| `-f, --filter <type>` | `all` | Lọc: `user` (cá nhân), `group` (nhóm), `all` |
| `-w, --webhook <url>` | — | POST mỗi sự kiện dạng JSON tới URL này |
| `--webhook-secret <secret>` | — | Ký mỗi webhook POST (`Authorization: Bearer` + `X-Zalo-Signature: sha256=<hmac>`, hoặc `ZALO_WEBHOOK_SECRET[_<ownId>]`; cờ được ưu tiên, cờ để trống bị từ chối, và biến môi trường an toàn hơn vì cờ lộ trong danh sách tiến trình) |
| `--save <dir>` | — | Lưu JSONL cục bộ (mỗi thread một file) |
| `--no-self` | `false` | Ẩn tin nhắn của chính mình khỏi output (vẫn được ghi vào cache) |
| `--auto-accept` | `false` | Tự động chấp nhận lời mời kết bạn |
| `--no-delivered-receipts` | `false` | Không báo "đã nhận" cho tin nhắn đến |
| `--no-self-heal` | `false` | Không tự lấy lại những tin bị lỡ khi mất kết nối |
| `-d, --daemon` | `false` | Chạy ngầm trong nền (ghi log vào `accounts/<ownId>/daemon.log`) |
| `--stop` | `false` | Dừng daemon chạy ngầm của tài khoản này một cách an toàn |
| `--status` | `false` | Xem trạng thái daemon chạy ngầm (PID, cổng channel, đường dẫn log) |

> Mặc định của `-e` là `message,friend,group,reaction,read` (cả 5 loại sự kiện). Truyền `-e` với một tập con (ví dụ `-e message,friend`) để thu hẹp output — `--events`, `--filter` và `--no-self` chỉ quyết định cái gì được in ra và chuyển tiếp, không bao giờ quyết định cái gì được lưu.

## Giao webhook và log của daemon (engine 2.5.6+)

`-w` bền vững: mỗi sự kiện được xếp hàng trên đĩa (`webhook-outbox.db`) và giao đúng thứ tự, ít nhất một lần, thử lại với thời gian chờ tăng dần khi bên nhận hỏng, và được giữ qua các lần khởi động lại. Dead-letter và tồn đọng: `zalo-agent mcp webhook status|list|retry|purge`. `ZALO_WEBHOOK_BATCH_SIZE` gộp sự kiện; bên nhận trả 2xx ngay và loại trùng theo id tin nhắn. Chi tiết ở [MCP Server](MCP-Server-(VN)).

Khi chạy nền (`-d`), `daemon.log` có dấu thời gian, mức log (`--log-level error|warn|info|debug`; các dòng theo từng sự kiện là `debug`) và xoay vòng theo dung lượng. `zalo-agent listen --status` in tình trạng daemon: socket, sự kiện gần nhất, khoảng hở, tồn đọng webhook, bộ nhớ.

## Ngoài việc in ra màn hình

`listen` không chỉ đọc. Mỗi lần chạy nó còn:

- **Ghi vào cache SQLite cục bộ** — mọi tin nhắn nhận được đều vào `~/.zalo-agent-cli/accounts/<ownId>/zalo.db`. Đây là thứ giúp [`msg history`](Tin-Nhắn) trả về nhiều hơn hẳn ~20 tin mà API Zalo cho. Xem [Bộ nhớ đệm & Đồng bộ](Bộ-Nhớ-Đệm-&-Đồng-Bộ).
- **Tự tải media** — ảnh, audio, video về `accounts/<ownId>/media/<threadId>/`: mỗi hội thoại một thư mục, đặt theo ID của thread (không theo tên, vì tên có thể đổi); tên file gồm ngày, mã tin nhắn và loại media hoặc tên gốc của file.
- **Giữ lock độc quyền** — `daemon.lock`, dùng chung với `mcp start`. Chạy `listen` lần hai (hoặc `mcp start`) cho cùng tài khoản sẽ bị từ chối; `logout` (mọi dạng) và `account remove` từ chối chạy khi lock còn giữ (báo kèm PID). Lock cũ do tiến trình bị kill để lại sẽ tự được thu hồi.
- **Báo "đã nhận" cho tin nhắn đến** — mọi tin nhắn đến mà Zalo nhận diện được, kể cả bản sao tin của chính bạn, đều được báo đã nhận (`deliveredv2`) giống Zalo Web, gộp theo từng hội thoại. Nếu gửi thất bại, lỗi chỉ được in ra stderr và không bao giờ ảnh hưởng tới việc lưu hay output. Tắt bằng `--no-delivered-receipts`. **Xác nhận "đã xem" không bao giờ được gửi tự động** — chỉ [`conv read`](Hội-Thoại) mới gửi.
- **Cập nhật những gì bạn đã đọc ở nơi khác** — khi tài khoản đọc một hội thoại ở bất kỳ đâu (điện thoại, Zalo Web, `conv read`), Zalo báo về qua socket và listener lưu lại hội thoại đó đã được đọc tới đâu. Mốc này chỉ tiến chứ không lùi: cùng một lượt đọc được báo nhiều lần, và một báo cáo đến muộn không được ghi đè lên báo cáo mới hơn. Dấu "chưa đọc" được bật hay tắt trên thiết bị khác cũng được lưu. [`conv recent`](Hội-Thoại) hiển thị thông tin này ở cột READ, còn [MCP server](MCP-Server-(VN)) trả về dưới dạng `readState` / `readOnZalo`. `--events read` in mỗi báo cáo thành một sự kiện `read` hoặc `unread_mark`, kèm `cmd` — lệnh socket đã mang báo cáo đó tới (ví dụ 504, 524 hoặc 601); lượt đọc trên điện thoại đến qua cmd nào thì chưa được đo thực tế.
- **Ghi nhận khoảng trống rồi tự lấp** — ghi lại thời điểm kết nối/mất kết nối; lúc khởi động hoặc sau reconnect, khoảng thời gian không kết nối được ghi nhận. Sau đó, giống Zalo Web ở mỗi lần kết nối, nó hỏi hàng đợi tin nhắn offline của Zalo ngay trên socket của mình để lấy mọi tin đến sau tin mới nhất đã lưu, và ghi phần lấy về mà không đụng tới tin đã có trong cache (in ra với nhãn `[catch-up]`). Không cần bấm gì trên điện thoại, và tin mới vẫn tiếp tục đến trong lúc đó — đo thực tế ngày 2026-09-30, một lần mất kết nối 75 phút được lấy lại đầy đủ mà điện thoại không hiện lời nhắc nào. Khoảng trống chỉ được đóng đúng phần mà lần lấy bù đó phủ được; hàng đợi nào Zalo báo là đã bị bỏ hoặc đặt lại thì được ghi thành một khoảng trống riêng. Phần còn chờ được in ra kèm đúng lệnh khôi phục: `zalo-agent sync --from <YYYY-MM-DD>`, lấy mốc từ chính đầu khoảng trống đó. Lệnh đó là bản khôi phục từ điện thoại — cần bạn bấm "ĐỒNG BỘ NGAY" — nên daemon không bao giờ tự chạy nó. **Bạn không cần dừng daemon để chạy lệnh đó** — [`zalo-agent sync`](Bộ-Nhớ-Đệm-&-Đồng-Bộ) thực hiện khôi phục ngay trên socket của daemon, nên nó vẫn tiếp tục lắng nghe, và chạy xong thì khoảng trống được đóng. `--no-self-heal` tắt việc lấy bù; khi đó khoảng trống chỉ được ghi nhận và báo cáo.

## Lưu Trữ JSONL

Mỗi luồng hội thoại tạo một file riêng (`<threadId>.jsonl`), mỗi dòng là một đối tượng JSON chứa dữ liệu sự kiện và trường `savedAt`.

Hữu ích như bản lưu trữ dễ mang đi — còn để truy vấn thì nên dùng `zalo.db` qua `msg history`.

## `listen` và `mcp start`

Cả hai đều mở WebSocket duy nhất của tài khoản, nên **không thể chạy đồng thời cho cùng một tài khoản**.

| | `listen` | [`mcp start`](MCP-Server-(VN)) |
|---|---|---|
| Bên tiêu thụ | Webhook, file JSONL, pipeline shell | MCP client (Claude Code, Cursor…) |
| Cách nhận | Push — mỗi sự kiện một POST/dòng | Pull — agent gọi `zalo_get_messages` kèm cursor |
| Lưu trữ | Ghi mọi tin vào `zalo.db` (+ JSONL khi có `--save`) | Ghi mọi tin vào cùng `zalo.db` đó, cộng thêm một buffer trong bộ nhớ để polling |
| Lọc | `-f/--filter`, `--no-self` | Glob `watchThreads` + bộ lọc nhiễu trong `mcp-config.json` — chỉ lọc buffer, không lọc cache |
| Tự lấp khoảng trống, báo "đã nhận" | Bật mặc định (`--no-self-heal`, `--no-delivered-receipts`) | Giống hệt, cùng các flag đó |
| Lock | Giữ `daemon.lock` | Cũng giữ `daemon.lock` |
| Gửi tin | Lệnh `msg send` riêng | Tool `zalo_send_message` |
