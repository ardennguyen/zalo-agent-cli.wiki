# zalo-agent-cli

> [English version below](#english)

Công cụ CLI tự động hóa Zalo — đa tài khoản, proxy, chuyển khoản ngân hàng, thanh toán QR.

> Tài liệu này được đối chiếu với **engine 2.5.9** (2026-10-29). Ghi chú `(engine X.Y.Z)` trên một dòng tính năng là phiên bản tính năng đó xuất hiện.

## Bắt Đầu Nhanh

```bash
npm install -g @ardennguyen/zalo-agent-cli
zalo-agent login                           # 1. Đăng nhập qua QR
zalo-agent friend search "Tên"            # 2. Tìm bạn bè
zalo-agent listen                          # 3. Lắng nghe để lấy threadId
zalo-agent msg send <THREAD_ID> "Xin chào!"  # 4. Gửi tin nhắn
```

## Danh Sách Lệnh

Tổng cộng **222 lệnh**, cộng thêm **25 MCP tool**.

| Nhóm | Số lệnh | Mô tả |
|------|---------|-------|
| [Đăng nhập & Đăng xuất](Đăng-Nhập-&-Đăng-Xuất) | 6 | `login`, `logout`, `status`, `whoami`, `update`, `sync-mobile` |
| [Tin nhắn](Tin-Nhắn) | 24 | Văn bản, hình ảnh, file, thoại, video, nhãn dán, link, thẻ chuyển khoản, QR, thu hồi, ghim, lịch sử |
| [Bạn bè](Bạn-Bè) | 26 | Danh sách, tìm, thêm, xóa, chặn, biệt danh, gợi ý |
| [Nhóm](Nhóm) | 35 | Tạo, đổi tên, thành viên, cài đặt, link, ghi chú, lời mời |
| [Hội thoại](Hội-Thoại) | 21 | Tắt thông báo, ghim, lưu trữ, đánh dấu đã đọc, ẩn, tự xóa, xóa bản sao cục bộ |
| [Tài khoản](Tài-Khoản) | 7 | Đa tài khoản & proxy, thiết bị liên kết, xóa tài khoản |
| [Hồ sơ](Hồ-Sơ) | 14 | Xem/cập nhật hồ sơ, bộ sưu tập ảnh đại diện, quyền riêng tư |
| [Khảo sát](Khảo-Sát) | 7 | Tạo, bỏ phiếu, đóng khảo sát |
| [Nhắc nhở](Nhắc-Nhở) | 6 | Tạo, sửa, xóa nhắc nhở |
| [Trả lời tự động](Trả-Lời-Tự-Động) | 4 | Quy tắc trả lời tự động |
| [Tin nhắn nhanh](Tin-Nhắn-Nhanh) | 4 | Tin nhắn nhanh đã lưu |
| [Nhãn](Nhãn) | 2 | Nhãn hội thoại |
| [zBusiness](zBusiness) | 10 |
| [Ngân hàng](Ngân-Hàng) | 5 | Tài khoản ngân hàng đã lưu, danh sách ngân hàng được hỗ trợ | Danh mục sản phẩm & cửa hàng zBusiness |
| [Lắng nghe](Lắng-Nghe) | 1 | Lắng nghe real-time với webhook, ghi vào cache cục bộ, tự lấp khoảng trống khi mất kết nối |
| [Bộ nhớ đệm & Đồng bộ](Bộ-Nhớ-Đệm-&-Đồng-Bộ) | 5 | `sync`, `sync-media`, `sync-reactions`, `sync-boards`, `sync-cloud` |
| [MCP Server](MCP-Server-(VN)) | 7 | `mcp start`, `wait`, `mark-read`, `webhook status/list/retry/purge` — 25 tool cho AI agent, webhook bền vững, health/metrics |
| [Đa tài khoản & Proxy](Đa-Tài-Khoản-&-Proxy) | 6 | `fleet ports/status/start/stop/restart/generate` — vận hành nhiều tài khoản trên một máy |
| [**`oa`** Official Account](Official-Account-(VN)) | 32 | OAuth login, gửi tin nhắn, follower, tag, bài viết, cửa hàng, webhook |

## Hướng Dẫn

- [Đa tài khoản & Proxy](Đa-Tài-Khoản-&-Proxy)
- [Cài đặt VPS](Cài-Đặt-VPS)
- [Cấu hình `.env` / `mcp-config.json` (máy, LAN, internet, CRM)](Cấu-Hình)
- [Thẻ chuyển khoản & QR](Thẻ-Chuyển-Khoản-&-QR)
- [Bộ nhớ đệm & Đồng bộ](Bộ-Nhớ-Đệm-&-Đồng-Bộ)
- [Bảo mật](Bảo-Mật)

## Flag toàn cục

| Flag | Mô tả |
|----|-------|
| `--account <id>` | Ghim đúng một account ID số đã đăng ký cho tiến trình này mà không ghi đè `accounts.json` (hoặc đặt biến môi trường `ZALO_ACCOUNT`) |
| `--env-file <path>` | Nạp biến môi trường từ file `.env` chỉ định (mặc định `<CONFIG_DIR>/.env`, hoặc biến `ZALO_ENV_FILE`) |
| `--config-dir <path>` | Ghi đè thư mục cấu hình gốc (hoặc `ZALO_CONFIG_DIR`) |
| `--credentials-dir <path>` | Ghi đè thư mục chứa credentials cá nhân (hoặc `ZALO_CREDENTIALS_DIR`) |
| `--data-dir <path>` | Ghi đè thư mục dữ liệu từng tài khoản (`zalo.db`, `sync/`, `daemon.lock`) (hoặc `ZALO_DATA_DIR`) |
| `--media-dir <path>` | Ghi đè thư mục lưu media tải về (hoặc `ZALO_MEDIA_DIR`) |
| `--oa-dir <path>` | Ghi đè thư mục chứa credentials Official Account (hoặc `ZALO_OA_DIR`) |
| `--json` | Xuất kết quả dạng JSON (máy đọc được) |
| `-V, --version` | Hiển thị phiên bản |
| `-h, --help` | Hiển thị trợ giúp |

> `-t 0` = Cá nhân (mặc định), `-t 1` = Nhóm — dùng cho tất cả lệnh liên quan đến thread.

## Giấy phép

zalo-agent-cli © 2026 Arden Nguyen Duc Huy được cấp phép theo [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Xem [LICENSE](https://github.com/ardennguyen/zalo-agent-cli/blob/main/LICENSE) và [NOTICE](https://github.com/ardennguyen/zalo-agent-cli/blob/main/NOTICE). Điều khoản đầy đủ và cảnh báo rủi ro nằm trong [DISCLAIMER.md](https://github.com/ardennguyen/zalo-agent-cli/blob/main/DISCLAIMER.md). Giấy phép này áp dụng từ phiên bản 2.0.1.

- **Miễn phí cho mục đích phi thương mại**: cá nhân, học thuật, nghiên cứu. **Không cấp phép cho mục đích thương mại** — ví dụ dùng trong sản phẩm thương mại, để cung cấp dịch vụ có thu phí, hoặc trong hoạt động kinh doanh của một công ty. Muốn xin giấy phép thương mại, hãy [mở một issue](https://github.com/ardennguyen/zalo-agent-cli/issues).
- **Ghi công**: khi chia sẻ dự án này hoặc một phần của nó (nguyên bản hay đã sửa đổi, kể cả bên trong dự án khác), hãy ghi công theo mẫu trong [NOTICE](https://github.com/ardennguyen/zalo-agent-cli/blob/main/NOTICE), nêu rõ bạn có sửa đổi hay không, và dẫn link giấy phép.
- **Chia sẻ tương tự (ShareAlike)**: bản sửa đổi được chia sẻ phải dùng CC BY-NC-SA 4.0 (hoặc phiên bản mới hơn, hoặc giấy phép tương thích do Creative Commons liệt kê).
- Các phần dẫn xuất từ phần mềm MIT — [zalo-agent-cli của PhucMPham](https://github.com/PhucMPham/zalo-agent-cli) và bản vá của [zca-js](https://github.com/RFS-ADRENO/zca-js) được đóng gói kèm — vẫn thuộc giấy phép MIT; xem [NOTICE](https://github.com/ardennguyen/zalo-agent-cli/blob/main/NOTICE).
- Các phiên bản phát hành trước thay đổi này (2.0.0 trở về trước) được phát hành theo giấy phép MIT và giữ nguyên các điều khoản đó.

---

## English

CLI tool for Zalo automation — multi-account, proxy support, bank transfers, QR payments.

> Documented against **engine 2.5.9** (2026-10-29). An `(engine X.Y.Z)` note on a feature line is the version that feature appeared in.

### Quick Start

```bash
npm install -g @ardennguyen/zalo-agent-cli
zalo-agent login                           # 1. Login via QR
zalo-agent friend search "Name"            # 2. Find a friend
zalo-agent listen                          # 3. Listen for threadId
zalo-agent msg send <THREAD_ID> "Hello!"   # 4. Send a message
```

### Command Reference

**222 commands**, plus **25 MCP tools**.

| Group | Commands | Description |
|-------|----------|-------------|
| [Login & Logout](Login-&-Logout) | 6 | `login`, `logout`, `status`, `whoami`, `update`, `sync-mobile` |
| [Messages](Messages) | 24 | Text, images, files, voice, video, stickers, links, bank cards, QR, recall, pin, history |
| [Friends](Friends) | 26 | List, find, add, remove, block, alias, recommendations |
| [Groups](Groups) | 35 | Create, rename, members, settings, links, notes, invites |
| [Conversations](Conversations) | 21 | Mute, pin, archive, mark read, hidden, auto-delete, forget the local copy |
| [Accounts](Accounts) | 7 | Multi-account & proxy, linked devices, account removal |
| [Profile](Profile) | 14 | View/update profile, avatar gallery, privacy |
| [Polls](Polls) | 7 | Create, vote, lock polls |
| [Reminders](Reminders) | 6 | Create, edit, remove reminders |
| [Auto-Reply](Auto-Reply) | 4 | Auto-reply rules |
| [Quick Messages](Quick-Messages) | 4 | Saved quick messages |
| [Labels](Labels) | 2 | Conversation labels |
| [Catalog](Catalog) | 10 |
| [Bank](Bank) | 5 | Saved bank accounts, supported banks | Zalo Shop catalogs & products |
| [Listener](Listener) | 1 | Real-time listener with webhook, writes to the local cache, heals its own gaps |
| [Local Cache & Sync](Local-Cache-&-Sync) | 5 | `sync`, `sync-media`, `sync-reactions`, `sync-boards`, `sync-cloud` |
| [MCP Server](MCP-Server) | 7 | `mcp start`, `wait`, `mark-read`, `webhook status/list/retry/purge` — 25 tools for AI agents, durable webhook, health and metrics |
| [Multi-Account & Proxy](Multi-Account-&-Proxy) | 6 | `fleet ports/status/start/stop/restart/generate` — run many accounts on one machine |
| [**`oa`** Official Account](Official-Account) | 32 | OAuth login, messaging, followers, tags, articles, store, webhook |

### Guides

- [Multi-Account & Proxy](Multi-Account-&-Proxy)
- [VPS / Headless Setup](VPS-Setup)
- [Configuration: `.env` / `mcp-config.json` for local, LAN, internet and CRM](Configuration)
- [Bank Card & QR Payments](Bank-Card-&-QR-Payments)
- [Local Cache & Sync](Local-Cache-&-Sync)
- [Security](Security)

### Global Flags

| Flag | Description |
|------|-------------|
| `--account <id>` | Pin an exact registered numeric account ID for this process without mutating `accounts.json` (or set `ZALO_ACCOUNT`) |
| `--env-file <path>` | Load environment variables from a custom `.env` file (default `<CONFIG_DIR>/.env`, or `ZALO_ENV_FILE`) |
| `--config-dir <path>` | Override base config directory (or `ZALO_CONFIG_DIR`) |
| `--credentials-dir <path>` | Override personal credentials directory (or `ZALO_CREDENTIALS_DIR`) |
| `--data-dir <path>` | Override per-account data directory (`zalo.db`, `sync/`, `daemon.lock`) (or `ZALO_DATA_DIR`) |
| `--media-dir <path>` | Override downloaded media directory (or `ZALO_MEDIA_DIR`) |
| `--oa-dir <path>` | Override Official Account credentials directory (or `ZALO_OA_DIR`) |
| `--json` | Output results as JSON (machine-readable) |
| `-V, --version` | Show version |
| `-h, --help` | Show help |

> `-t 0` = User (default), `-t 1` = Group — used across all thread-related commands.

### License

zalo-agent-cli © 2026 Arden Nguyen Duc Huy is licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). See [LICENSE](https://github.com/ardennguyen/zalo-agent-cli/blob/main/LICENSE) and [NOTICE](https://github.com/ardennguyen/zalo-agent-cli/blob/main/NOTICE). See [DISCLAIMER.md](https://github.com/ardennguyen/zalo-agent-cli/blob/main/DISCLAIMER.md) for full terms and risk warnings. This license applies from version 2.0.1.

- **Free for non-commercial use** (personal, academic, research). **Commercial use is not licensed** — for example in a commercial product, to provide paid services, or in a company's business operations. To request a commercial license, [open an issue](https://github.com/ardennguyen/zalo-agent-cli/issues).
- **Credit required:** if you share this project or any part of it, as-is or modified (including inside another project), credit it as shown in [NOTICE](https://github.com/ardennguyen/zalo-agent-cli/blob/main/NOTICE), say whether you made changes, and link to the license.
- **ShareAlike:** shared modifications must be released under CC BY-NC-SA 4.0 (or a later version, or a compatible license listed by Creative Commons).
- Portions derived from MIT-licensed software — [zalo-agent-cli by PhucMPham](https://github.com/PhucMPham/zalo-agent-cli) and the patched [zca-js](https://github.com/RFS-ADRENO/zca-js) shipped inside the package — remain under the MIT License; see [NOTICE](https://github.com/ardennguyen/zalo-agent-cli/blob/main/NOTICE).
- Versions published before this change (2.0.0 and earlier) were released under the MIT License and keep those terms.
