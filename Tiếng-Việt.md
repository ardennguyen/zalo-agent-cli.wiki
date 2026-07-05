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
| `msg` | Gửi tin nhắn, hình, file, voice, video, sticker, link, thẻ chuyển khoản, QR | [Tin nhắn](Tin-Nhắn) |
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
| `listen` | Lắng nghe tin nhắn real-time, webhook, lưu JSONL | [Lắng nghe](Lắng-Nghe) |
| `account` | Đa tài khoản & proxy | [Tài khoản](Tài-Khoản) |
| **`oa`** | Zalo Official Account API v3.0 — OAuth, gửi tin nhắn, follower, tag, webhook | [Official Account](Official-Account-(VN)) |

## Hướng dẫn

- [Đa tài khoản & Proxy](Đa-Tài-Khoản-&-Proxy)
- [Cài đặt trên VPS](Cài-Đặt-VPS)
- [Thẻ chuyển khoản & QR](Thẻ-Chuyển-Khoản-&-QR)
- [Bảo mật](Bảo-Mật)

## Tính năng

- Đăng nhập QR qua HTTP server tự động (browser + terminal)
- Đa tài khoản với proxy riêng biệt (1:1)
- 90+ lệnh phủ hết tính năng Zalo
- **Zalo Official Account (OA) API v3.0** — OAuth login, gửi tin nhắn, quản lý follower, webhook
- Thẻ chuyển khoản (55+ ngân hàng VN) & QR VietQR
- Lắng nghe real-time với webhook & lưu JSONL local
- Output `--json` cho mọi lệnh — scripting & AI agents
- Credentials mã hóa tại chỗ (quyền 0600)

## Ủng hộ

Nếu tool này giúp bạn tiết kiệm thời gian, hãy mua cho chúng tôi một ly cà phê!

Quét QR tại [trang chính](https://github.com/ardennguyen/zalo-agent-cli#support-us) bằng app ngân hàng bất kỳ.
