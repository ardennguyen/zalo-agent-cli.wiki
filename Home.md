# zalo-agent-cli

> [English version below](#english)

Công cụ CLI tự động hóa Zalo — đa tài khoản, proxy, chuyển khoản ngân hàng, thanh toán QR.

## Bắt Đầu Nhanh

```bash
npm install -g @ardennguyen/zalo-agent-cli
zalo-agent login                           # 1. Đăng nhập qua QR
zalo-agent friend search "Tên"            # 2. Tìm bạn bè
zalo-agent listen                          # 3. Lắng nghe để lấy threadId
zalo-agent msg send <THREAD_ID> "Xin chào!"  # 4. Gửi tin nhắn
```

## Danh Sách Lệnh

Tổng cộng **190 lệnh**, cộng thêm **12 MCP tool**.

| Nhóm | Số lệnh | Mô tả |
|------|---------|-------|
| [Đăng nhập & Đăng xuất](Đăng-Nhập-&-Đăng-Xuất) | 6 | `login`, `logout`, `status`, `whoami`, `update`, `sync-mobile` |
| [Tin nhắn](Tin-Nhắn) | 20 | Văn bản, hình ảnh, file, thoại, video, nhãn dán, link, thẻ chuyển khoản, QR, thu hồi, ghim, lịch sử |
| [Bạn bè](Bạn-Bè) | 22 | Danh sách, tìm, thêm, xóa, chặn, biệt danh, gợi ý |
| [Nhóm](Nhóm) | 33 | Tạo, đổi tên, thành viên, cài đặt, link, ghi chú, lời mời |
| [Hội thoại](Hội-Thoại) | 20 | Tắt thông báo, ghim, lưu trữ, đánh dấu đã đọc, ẩn, tự xóa, xóa bản sao cục bộ |
| [Tài khoản](Tài-Khoản) | 7 | Đa tài khoản & proxy, thiết bị liên kết, xóa tài khoản |
| [Hồ sơ](Hồ-Sơ) | 11 | Xem/cập nhật hồ sơ, bộ sưu tập ảnh đại diện, quyền riêng tư |
| [Khảo sát](Khảo-Sát) | 7 | Tạo, bỏ phiếu, đóng khảo sát |
| [Nhắc nhở](Nhắc-Nhở) | 6 | Tạo, sửa, xóa nhắc nhở |
| [Trả lời tự động](Trả-Lời-Tự-Động) | 4 | Quy tắc trả lời tự động |
| [Tin nhắn nhanh](Tin-Nhắn-Nhanh) | 4 | Tin nhắn nhanh đã lưu |
| [Nhãn](Nhãn) | 2 | Nhãn hội thoại |
| [zBusiness](zBusiness) | 9 | Danh mục sản phẩm & cửa hàng zBusiness |
| [Lắng nghe](Lắng-Nghe) | 1 | Lắng nghe real-time với webhook, ghi vào cache cục bộ, tự lấp khoảng trống khi mất kết nối |
| [Bộ nhớ đệm & Đồng bộ](Bộ-Nhớ-Đệm-&-Đồng-Bộ) | 5 | `sync`, `sync-media`, `sync-reactions`, `sync-boards`, `sync-cloud` |
| [MCP Server](MCP-Server-(VN)) | 1 | MCP server (stdio/HTTP) — 12 tool cho AI agent |
| [**`oa`** Official Account](Official-Account-(VN)) | 32 | OAuth login, gửi tin nhắn, follower, tag, bài viết, cửa hàng, webhook |

## Hướng Dẫn

- [Đa tài khoản & Proxy](Đa-Tài-Khoản-&-Proxy)
- [Cài đặt VPS](Cài-Đặt-VPS)
- [Thẻ chuyển khoản & QR](Thẻ-Chuyển-Khoản-&-QR)
- [Bộ nhớ đệm & Đồng bộ](Bộ-Nhớ-Đệm-&-Đồng-Bộ)
- [Bảo mật](Bảo-Mật)

## Flag toàn cục

| Flag | Mô tả |
|----|-------|
| `--json` | Xuất kết quả dạng JSON (máy đọc được) |
| `-V, --version` | Hiển thị phiên bản |
| `-h, --help` | Hiển thị trợ giúp |

> `-t 0` = Cá nhân (mặc định), `-t 1` = Nhóm — dùng cho tất cả lệnh liên quan đến thread.

---

## English

CLI tool for Zalo automation — multi-account, proxy support, bank transfers, QR payments.

### Quick Start

```bash
npm install -g @ardennguyen/zalo-agent-cli
zalo-agent login                           # 1. Login via QR
zalo-agent friend search "Name"            # 2. Find a friend
zalo-agent listen                          # 3. Listen for threadId
zalo-agent msg send <THREAD_ID> "Hello!"   # 4. Send a message
```

### Command Reference

**190 commands**, plus **12 MCP tools**.

| Group | Commands | Description |
|-------|----------|-------------|
| [Login & Logout](Login-&-Logout) | 6 | `login`, `logout`, `status`, `whoami`, `update`, `sync-mobile` |
| [Messages](Messages) | 20 | Text, images, files, voice, video, stickers, links, bank cards, QR, recall, pin, history |
| [Friends](Friends) | 22 | List, find, add, remove, block, alias, recommendations |
| [Groups](Groups) | 33 | Create, rename, members, settings, links, notes, invites |
| [Conversations](Conversations) | 20 | Mute, pin, archive, mark read, hidden, auto-delete, forget the local copy |
| [Accounts](Accounts) | 7 | Multi-account & proxy, linked devices, account removal |
| [Profile](Profile) | 11 | View/update profile, avatar gallery, privacy |
| [Polls](Polls) | 7 | Create, vote, lock polls |
| [Reminders](Reminders) | 6 | Create, edit, remove reminders |
| [Auto-Reply](Auto-Reply) | 4 | Auto-reply rules |
| [Quick Messages](Quick-Messages) | 4 | Saved quick messages |
| [Labels](Labels) | 2 | Conversation labels |
| [Catalog](Catalog) | 9 | Zalo Shop catalogs & products |
| [Listener](Listener) | 1 | Real-time listener with webhook, writes to the local cache, heals its own gaps |
| [Local Cache & Sync](Local-Cache-&-Sync) | 5 | `sync`, `sync-media`, `sync-reactions`, `sync-boards`, `sync-cloud` |
| [MCP Server](MCP-Server) | 1 | MCP server (stdio/HTTP) — 12 tools for AI agents |
| [**`oa`** Official Account](Official-Account) | 32 | OAuth login, messaging, followers, tags, articles, store, webhook |

### Guides

- [Multi-Account & Proxy](Multi-Account-&-Proxy)
- [VPS / Headless Setup](VPS-Setup)
- [Bank Card & QR Payments](Bank-Card-&-QR-Payments)
- [Local Cache & Sync](Local-Cache-&-Sync)
- [Security](Security)

### Global Flags

| Flag | Description |
|------|-------------|
| `--json` | Output results as JSON (machine-readable) |
| `-V, --version` | Show version |
| `-h, --help` | Show help |

> `-t 0` = User (default), `-t 1` = Group — used across all thread-related commands.
