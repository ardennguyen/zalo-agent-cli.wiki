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
| *(cấp cao nhất)* | `login`, `logout`, `status`, `whoami`, `update`, `sync-mobile` | [Đăng nhập & Đăng xuất](Đăng-Nhập-&-Đăng-Xuất) |
| *(cấp cao nhất)* | `sync`, `sync-media`, `sync-reactions`, `sync-boards`, `sync-cloud` — khôi phục lịch sử từ điện thoại và đồng bộ vào cache cục bộ | [Bộ nhớ đệm & Đồng bộ](Bộ-Nhớ-Đệm-&-Đồng-Bộ) |
| `msg` | Gửi tin nhắn, hình, file, voice, video, sticker, link, thẻ chuyển khoản, QR, lịch sử | [Tin nhắn](Tin-Nhắn) |
| `friend` | Danh sách, tìm, thêm, xóa, chặn, biệt danh, gợi ý | [Bạn bè](Bạn-Bè) |
| `group` | Tạo, đổi tên, thành viên, cài đặt, link, ghi chú, lời mời | [Nhóm](Nhóm) |
| `conv` | Tắt thông báo, ghim, lưu trữ, ẩn hội thoại, tự xóa | [Hội thoại](Hội-Thoại) |
| `profile` | Xem/cập nhật hồ sơ, ảnh đại diện, quyền riêng tư | [Hồ sơ](Hồ-Sơ) |
| `poll` | Tạo, bỏ phiếu, đóng khảo sát | [Khảo sát](Khảo-Sát) |
| `reminder` | Tạo, sửa, xóa nhắc nhở | [Nhắc nhở](Nhắc-Nhở) |
| `auto-reply` | Quản lý trả lời tự động | [Trả lời tự động](Trả-Lời-Tự-Động) |
| `quick-msg` | Tin nhắn nhanh đã lưu | [Tin nhắn nhanh](Tin-Nhắn-Nhanh) |
| `label` | Nhãn hội thoại | [Nhãn](Nhãn) |
| `catalog` | Danh mục sản phẩm zBusiness Pro | [zBusiness](zBusiness) |
| `listen` | Lắng nghe tin nhắn real-time, webhook, lưu JSONL, ghi vào cache cục bộ | [Lắng nghe](Lắng-Nghe) |
| `account` | Đa tài khoản & proxy, thiết bị liên kết, xóa tài khoản | [Tài khoản](Tài-Khoản) |
| `mcp` | MCP server (`start`, `wait`, `mark-read`) — 23 tool cho AI agent + CLI zero-polling | [MCP Server](MCP-Server-(VN)) |
| **`oa`** | Zalo Official Account API v3.0 — OAuth, gửi tin nhắn, follower, tag, bài viết, cửa hàng, webhook | [Official Account](Official-Account-(VN)) |

## Hướng dẫn

- [Đa tài khoản & Proxy](Đa-Tài-Khoản-&-Proxy)
- [Cài đặt trên VPS](Cài-Đặt-VPS)
- [Thẻ chuyển khoản & QR](Thẻ-Chuyển-Khoản-&-QR)
- [Bộ nhớ đệm & Đồng bộ](Bộ-Nhớ-Đệm-&-Đồng-Bộ)
- [Bảo mật](Bảo-Mật)

## Tính năng

- Đăng nhập QR qua HTTP server tự động (browser + terminal), báo ngay khi bị từ chối trên điện thoại
- Đa tài khoản với proxy riêng biệt (1:1), device fingerprint riêng cho từng tài khoản; chạy song song nhiều tài khoản live (`--account <ID>`)
- **192 lệnh** phủ hết tính năng Zalo cá nhân
- **Zalo Official Account (OA) API v3.0** — OAuth login, gửi tin nhắn, follower, tag, bài viết, cửa hàng, webhook
- **MCP server** (stdio + HTTP/HTTPS + OAuth 2.0) — 23 tool cho Claude Code, Gemini và các MCP client: đọc, chờ tin nhắn đến (`zalo_wait_for_message`), gửi (văn bản, link preview, danh thiếp, vào My Documents, đánh dấu Quan trọng/Khẩn cấp), tìm kiếm tin nhắn trong cache, tra cứu người dùng, gắn/gỡ nhãn hội thoại (`zalo_label`), thả cảm xúc, thu hồi, chuyển tiếp, xóa tin, nhắc hẹn, ghi chú/ghim tin, bình chọn, xem thành viên nhóm, liệt kê hội thoại gần đây và kiểm tra độ đầy đủ của cache
- **Bộ nhớ đệm cục bộ (SQLite)** — `listen` và `mcp start` ghi mọi tin nhắn vào `zalo.db` và tự lấy bù khi mất kết nối, `sync` khôi phục toàn bộ lịch sử từ điện thoại vào `zalo.db` (giải mã transfer-sync-v2; xác nhận một lần trên điện thoại)
- Tự động tải media — `listen`, `msg`, `mcp start` và các lệnh sync lưu chung vào `~/.zalo-agent-cli/accounts/<id>/media/<threadId>/` (MCP server có thể ghi đè bằng `media.downloadDir`)
- Thẻ chuyển khoản (55+ ngân hàng VN) & QR VietQR
- Lắng nghe real-time với webhook & lưu JSONL local
- `logout` kết thúc phiên và xóa credentials đã lưu (lần đăng nhập chỉ bị thu hồi hẳn khi gỡ phiên khỏi danh sách thiết bị trên điện thoại); `--purge` / `account remove` xóa sạch dữ liệu cục bộ
- Output `--json` cho mọi lệnh — scripting & AI agents
- Credentials lưu cục bộ với quyền 0600
