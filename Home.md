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

| Nhóm | Số lệnh | Mô tả |
|------|---------|-------|
| [Tin nhắn](Tin-Nhắn) | 18 | Văn bản, hình ảnh, file, thoại, video, nhãn dán, link, thẻ chuyển khoản, QR, thu hồi, lịch sử |
| [Bạn bè](Bạn-Bè) | 22 | Danh sách, tìm, thêm, xóa, chặn, biệt danh, gợi ý |
| [Nhóm](Nhóm) | 33 | Tạo, đổi tên, thành viên, cài đặt, link, ghi chú, lời mời |
| [Hội thoại](Hội-Thoại) | 15 | Tắt thông báo, ghim, lưu trữ, ẩn, tự xóa |
| [Hồ sơ](Hồ-Sơ) | 11 | Xem/cập nhật hồ sơ, bộ sưu tập ảnh đại diện, quyền riêng tư |
| [Khảo sát](Khảo-Sát) | 7 | Tạo, bỏ phiếu, đóng khảo sát |
| [Nhắc nhở](Nhắc-Nhở) | 6 | Tạo, sửa, xóa nhắc nhở |
| [Trả lời tự động](Trả-Lời-Tự-Động) | 4 | Quy tắc trả lời tự động |
| [Tin nhắn nhanh](Tin-Nhắn-Nhanh) | 4 | Tin nhắn nhanh đã lưu |
| [Nhãn](Nhãn) | 2 | Nhãn hội thoại |
| [zBusiness](zBusiness) | 9 | Danh mục sản phẩm & cửa hàng zBusiness |
| [Lắng nghe](Lắng-Nghe) | 1 | Lắng nghe real-time với webhook |
| [Tài khoản](Tài-Khoản) | 7 | Đa tài khoản & proxy |
| [**`oa`** Official Account](Official-Account-(VN)) | 20+ | OAuth login, gửi tin nhắn, quản lý follower, tag, webhook |

## Hướng Dẫn

- [Đa tài khoản & Proxy](Đa-Tài-Khoản-&-Proxy)
- [Cài đặt VPS](Cài-Đặt-VPS)
- [Thẻ chuyển khoản & QR](Thẻ-Chuyển-Khoản-&-QR)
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

| Group | Commands | Description |
|-------|----------|-------------|
| [Messages](Messages) | 18 | Text, images, files, voice, video, stickers, links, bank cards, QR, recall, history |
| [Friends](Friends) | 22 | List, find, add, remove, block, alias, recommendations |
| [Groups](Groups) | 33 | Create, rename, members, settings, links, notes, invites |
| [Conversations](Conversations) | 15 | Mute, pin, archive, hidden, auto-delete |
| [Profile](Profile) | 11 | View/update profile, avatar gallery, privacy |
| [Polls](Polls) | 7 | Create, vote, lock polls |
| [Reminders](Reminders) | 6 | Create, edit, remove reminders |
| [Auto-Reply](Auto-Reply) | 4 | Auto-reply rules |
| [Quick Messages](Quick-Messages) | 4 | Saved quick messages |
| [Labels](Labels) | 2 | Conversation labels |
| [Catalog](Catalog) | 9 | Zalo Shop catalogs & products |
| [Listener](Listener) | 1 | Real-time listener with webhook |
| [Accounts](Accounts) | 7 | Multi-account & proxy |
| [**`oa`** Official Account](Official-Account) | 20+ | OAuth login, messaging, follower management, tags, webhook |

### Guides

- [Multi-Account & Proxy](Multi-Account-&-Proxy)
- [VPS / Headless Setup](VPS-Setup)
- [Bank Card & QR Payments](Bank-Card-&-QR-Payments)
- [Security](Security)

### Global Flags

| Flag | Description |
|------|-------------|
| `--json` | Output results as JSON (machine-readable) |
| `-V, --version` | Show version |
| `-h, --help` | Show help |

> `-t 0` = User (default), `-t 1` = Group — used across all thread-related commands.
