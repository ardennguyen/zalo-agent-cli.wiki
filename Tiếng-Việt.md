# zalo-agent-cli — Tiếng Việt

Công cụ CLI tự động hóa Zalo — đa tài khoản, proxy, chuyển khoản ngân hàng, thanh toán QR.

> **Cảnh báo:** API Zalo không chính thức — tài khoản có thể bị khóa. Tự chịu trách nhiệm.

## Cài đặt

```bash
npm install -g @ardennguyen/zalo-agent-cli
```

## Bắt đầu nhanh

### 1. Đăng nhập

```bash
zalo-agent login
```

Quét QR bằng **Zalo app > Quét mã QR** (không dùng camera thường). Thông tin tự động lưu tại `~/.zalo-agent-cli/`.

### 2. Tìm bạn bè

```bash
zalo-agent friend search "Phúc"
```

### 3. Lắng nghe tin nhắn (lấy thread ID)

```bash
zalo-agent listen
```

Mỗi tin nhắn đến sẽ hiện `threadId`. Dùng `--json` để lấy dạng JSON.

### 4. Gửi tin nhắn

```bash
# Gửi cho cá nhân
zalo-agent msg send <THREAD_ID> "Xin chào!"

# Gửi vào nhóm
zalo-agent msg send <THREAD_ID> "Xin chào nhóm!" -t 1
```

## Danh sách lệnh

| Nhóm lệnh | Mô tả | Docs |
|------------|--------|------|
| *(cấp cao nhất)* | `login`, `logout`, `status`, `whoami`, `update`, `sync-mobile`, `session renew` | [Đăng nhập & Đăng xuất](Đăng-Nhập-&-Đăng-Xuất) |
| *(cấp cao nhất)* | `sync`, `sync-media`, `sync-reactions`, `sync-boards`, `sync-cloud` — khôi phục lịch sử từ điện thoại và đồng bộ vào cache cục bộ | [Bộ nhớ đệm & Đồng bộ](Bộ-Nhớ-Đệm-&-Đồng-Bộ) |
| `msg` | Gửi tin nhắn, hình, file, voice, video, sticker, link, thẻ chuyển khoản, QR, đã xem, lịch sử, tìm kiếm trong cache, lấy media đã mã hóa (`msg media`) | [Tin nhắn](Tin-Nhắn) |
| `friend` | Danh sách, tìm, thêm, xóa, chặn, biệt danh, lần online cuối, gợi ý | [Bạn bè](Bạn-Bè) |
| `group` | Tạo, đổi tên, thành viên, cài đặt, link, ghi chú, lời mời, rời nhóm | [Nhóm](Nhóm) |
| `conv` | Tắt thông báo, ghim, lưu trữ, đánh dấu đã đọc, hội thoại ẩn có PIN, tự xóa, chặn chia sẻ | [Hội thoại](Hội-Thoại) |
| `profile` | Xem/cập nhật hồ sơ, ảnh đại diện, quyền riêng tư, cài đặt | [Hồ sơ](Hồ-Sơ) |
| `poll` | Tạo, bỏ phiếu, đóng khảo sát | [Khảo sát](Khảo-Sát) |
| `reminder` | Tạo, sửa, xóa nhắc nhở | [Nhắc nhở](Nhắc-Nhở) |
| `auto-reply` | Quản lý trả lời tự động | [Trả lời tự động](Trả-Lời-Tự-Động) |
| `quick-msg` | Tin nhắn nhanh đã lưu, bật/tắt | [Tin nhắn nhanh](Tin-Nhắn-Nhanh) |
| `label` | Nhãn hội thoại | [Nhãn](Nhãn) |
| `catalog` | Danh mục sản phẩm Zalo Shop | [zBusiness](zBusiness) |
| `bank` | Tài khoản ngân hàng đã lưu, danh sách ngân hàng được hỗ trợ | [Ngân hàng](Ngân-Hàng) |
| `listen` | Lắng nghe tin nhắn real-time, webhook, lưu JSONL, ghi vào cache cục bộ | [Lắng nghe](Lắng-Nghe) |
| `account` | Đa tài khoản & proxy, thiết bị liên kết, gói dịch vụ, dung lượng, mã hóa (`account security`), xuất, xóa tài khoản | [Tài khoản](Tài-Khoản) |
| `cloud` | Chỉ mục zCloud: báo cáo (`ls`, `plan`), tải một mục (`get`) và dọn dẹp (`apply`, cần `--yes`) | [Bộ nhớ đệm & Đồng bộ](Bộ-Nhớ-Đệm-&-Đồng-Bộ) |
| `db` | Cache tin nhắn đã mã hóa: truy vấn chỉ đọc, sao lưu, xuất, kiểm tra toàn vẹn, dung lượng, dọn dẹp | [Cơ sở dữ liệu](Cơ-Sở-Dữ-Liệu) |
| `read`, `write` | Các lời gọi đọc và ghi khác của Zalo | [Đọc & Ghi](Đọc-&-Ghi) |
| `mcp` | MCP server (`start`, `wait`, `mark-read`, `approver`, `agents`, `webhook`) — 39 tool cho AI agent + CLI zero-polling | [MCP Server](MCP-Server-(VN)) |
| `presence` | Socket theo nhu cầu của daemon: `status`, `wake`, `park`, `resume` | [Hiện diện](Hiện-Diện) |
| `policy` | Chính sách runtime và token admin: `get`, `set`, `unset`, `token` | [Chính sách & Hạn mức](Chính-Sách-&-Hạn-Mức) |
| `fleet` | Nhiều tài khoản trên một máy: `ports`, `status`, `start`, `stop`, `restart`, `purge`, `generate`, `serve` | [Vận hành Fleet & CRM](Vận-Hành-Fleet-&-CRM) |
| **`oa`** | Zalo Official Account API — OAuth, tin tư vấn, người dùng, tag, bài viết, nhóm chat GMF, gọi thoại, webhook | [Official Account](Official-Account-(VN)) |
| **`zbs`** | ZBS Template Message — template, gửi tin qua SĐT hoặc UID, trạng thái, quota | [Official Account](Official-Account-(VN)) |
| **`social`** | Social API — người dùng Zalo đăng nhập vào ứng dụng của bạn; đọc ID, tên, ảnh đại diện | [Official Account](Official-Account-(VN)#social-api-social) |
| **`bot`** | Zalo Bot API — gửi tin dưới tên bot, long polling, webhook, nhiều bot theo tên; kênh bot trong daemon của tài khoản (engine 3.7.0) | [Zalo Bot](Zalo-Bot-(VN)) |

## Hướng dẫn

- [Đa tài khoản & Proxy](Đa-Tài-Khoản-&-Proxy)
- [Cài đặt trên VPS](Cài-Đặt-VPS)
- [Vận hành Fleet & CRM](Vận-Hành-Fleet-&-CRM)
- [Cấu hình](Cấu-Hình)
- [Chính sách & Hạn mức](Chính-Sách-&-Hạn-Mức)
- [Hiện diện](Hiện-Diện)
- [Thẻ chuyển khoản & QR](Thẻ-Chuyển-Khoản-&-QR)
- [Bộ nhớ đệm & Đồng bộ](Bộ-Nhớ-Đệm-&-Đồng-Bộ)
- [Cơ sở dữ liệu](Cơ-Sở-Dữ-Liệu)
- [Bảo mật](Bảo-Mật)

## Điều cần biết về Zalo

- Mỗi tài khoản Zalo chỉ có **một** phiên đăng nhập web, và CLI chính là phiên đó: đăng nhập tài khoản vào Zalo trên trình duyệt sẽ đăng xuất CLI / server. Dùng **điện thoại** hoặc **ứng dụng Zalo trên máy tính** song song với server.
- Mỗi lần đăng nhập QR thêm một thiết bị vào danh sách trên điện thoại và đăng xuất phiên web cũ hơn — đó là chuyện bình thường.

## Tính năng

- Đăng nhập QR qua HTTP server tự động (browser + terminal), báo ngay khi bị từ chối trên điện thoại; theo đúng trình tự đăng nhập chính thức của Zalo, CLI hiện trong danh sách thiết bị liên kết trên điện thoại (engine 3.0.0). Đăng nhập lại trên cùng máy giữ nguyên mã thiết bị, và `login` tự khôi phục lịch sử khi bạn đã tích ô "đồng bộ tin nhắn" trên điện thoại
- Đa tài khoản với proxy riêng biệt (1:1), device fingerprint riêng cho từng tài khoản; chạy song song nhiều tài khoản live (`--account <ID>`)
- **349 lệnh** (240 lệnh tài khoản cá nhân + 109 lệnh OA, ZBS, Social API và Zalo Bot) phủ hết tính năng Zalo cá nhân cùng API chính thức
- **Zalo Official Account (OA) API và ZBS Template Message** — OAuth login, tin tư vấn, người dùng, tag, bài viết, nhóm chat GMF, gọi thoại, tin template, webhook
- **MCP server** (stdio + HTTP/HTTPS + OAuth 2.0) — 39 tool cho Claude Code, Gemini và các MCP client: mọi lệnh của CLI đều có thao tác MCP tương ứng (trừ một danh sách ngắn chỉ dành cho CLI), thao tác phá hủy cần xác nhận theo `confirmMode`
- **Mã hóa dữ liệu cục bộ** (engine 3.0.0) — credentials, `zalo.db` (SQLCipher), outbox webhook và media đã tải đều được mã hóa bằng khóa của từng tài khoản, khóa đó lại được bảo vệ bởi key provider của máy (DPAPI, keychain, keyring, systemd-creds, passphrase, KMS); mỗi tin nhắn trong cache có mã chống sửa (row MAC)
- **Bộ nhớ đệm cục bộ** — `listen` và `mcp start` ghi mọi tin nhắn vào `zalo.db` và tự lấy bù khi mất kết nối, `sync` khôi phục toàn bộ lịch sử từ điện thoại; đọc qua MCP tool, `--json` hoặc nhóm lệnh `db`
- **Hội thoại ẩn có PIN** — bị loại khỏi mọi danh sách, tìm kiếm, webhook và MCP tool trừ khi mở khóa; PIN không bao giờ tới agent hay log
- **Daemon theo nhu cầu** (engine 3.0.0) — chỉ giữ socket khi có việc, nhường khi phiên khác chiếm tài khoản, ở lại `signed_out` khi đăng nhập bị từ chối; `presence.mode: "always-on"` để nhận real time
- **Chính sách runtime, hạn mức dung lượng, thời hạn lưu** — thay đổi khi server đang chạy, qua `policy` hoặc admin API
- **Vận hành trên VPS** — `fleet generate` sinh unit systemd, timer, `za`, Caddy; `fleet serve` cho CRM thêm tài khoản bằng QR, xuất dữ liệu, giữ socket bằng lease
- Media tải về được mã hóa; lấy ra bằng `msg media` hoặc `zalo_view_media` (gửi inline, qua link có hạn hoặc bản sao tạm)
- Thẻ chuyển khoản (55+ ngân hàng VN) & QR VietQR
- Lắng nghe real-time với webhook & lưu JSONL local
- `logout` đăng xuất thiết bị ở phía Zalo và xóa credentials đã lưu (engine 3.0.0; `--keep-session` chỉ hủy khóa phiên như trước); `--purge` / `account remove` xóa sạch dữ liệu cục bộ
- Output `--json` cho mọi lệnh — scripting & AI agents; lỗi thoát mã 1, cần xác nhận thoát mã 2
