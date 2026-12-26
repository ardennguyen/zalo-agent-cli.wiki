# Hồ Sơ (`profile`)

> **Hỏi trước (engine 3.0.0):** `profile delete-avatar`. Mỗi lệnh chỉ thực hiện khi có `-y, --yes`; `--dry-run` để xem trước, thiếu cả hai thì không gửi gì và lệnh thoát với mã 2. Xem [Xác nhận trước thao tác phá hủy](Home#xác-nhận-trước-thao-tác-phá-hủy).

> **Từ AI agent:** mọi lệnh trên trang này là một action của MCP tool `zalo_profile` (engine 3.0.0), đặt tên theo lệnh con với `_` thay cho `-`. `zalo_profile` còn có `usage` (dung lượng trên máy này, giống [`db usage`](Cơ-Sở-Dữ-Liệu)) và `presence_resume` (xem [Hiện diện](Hiện-Diện)). Xem [MCP Server](MCP-Server-(VN)).

**14 lệnh.**

| Lệnh | Mô tả |
|------|-------|
| `profile me` | Xem hồ sơ của bạn |
| `profile avatar <imagePath>` | Đổi ảnh đại diện (tải lên ở cỡ 160 px, đúng cỡ Zalo dùng) |
| `profile bio [text]` | Xem hoặc cập nhật tiểu sử; khi cập nhật, lệnh đọc lại và báo nếu không khớp |
| `profile update [-n name] [-d YYYY-MM-DD] [-g 0\|1]` | Cập nhật tên, ngày sinh, giới tính (ít nhất một mục; các mục còn lại giữ giá trị hiện tại, kể cả thông tin của tài khoản doanh nghiệp). Khi hồ sơ chưa có ngày sinh hoặc giới tính, lệnh yêu cầu bạn truyền vào chứ không tự điền (engine 4.3.0) |
| `profile avatars [-c count] [-p page]` | Danh sách bộ sưu tập ảnh đại diện: mọi trang trừ khi `-c` hoặc `-p` chọn một trang (danh sách rỗng khi có `--json`) |
| `profile full-avatar <friendId>` | Lấy URL ảnh đại diện đầy đủ |
| `profile avatar-url <friendIds...>` | Lấy URL ảnh đại diện (160 px, đúng cỡ Zalo yêu cầu) |
| `profile delete-avatar <photoIds...> [-y\|--dry-run]` | Xóa ảnh khỏi bộ sưu tập ảnh đại diện. Hỏi trước |
| `profile reuse-avatar <photoId>` | Dùng lại ảnh đại diện cũ |
| `profile settings` | Xem cài đặt quyền riêng tư, kèm các cài đặt chỉ đọc (engine 3.0.0, xem bên dưới) |
| `profile set <setting> <value>` | Cập nhật cài đặt quyền riêng tư |
| `profile active <on\|off>` | Đặt trạng thái hiện diện của phiên này, đang hoạt động hay vắng mặt, giống Zalo khi cửa sổ được hay mất focus. Đây **không phải** cài đặt quyền riêng tư về trạng thái online: muốn ẩn trạng thái online với người khác, dùng `profile set online-status 0` |
| `profile lang <vi\|en>` | Đặt ngôn ngữ tài khoản |
| `profile lost-focus` | Báo Zalo rằng ứng dụng đã chuyển xuống nền (Zalo gửi khi cửa sổ mất focus) |

## Cài Đặt Quyền Riêng Tư

| Cài đặt | Giá trị |
|---------|---------|
| `online-status` | 0=ẩn, 1=hiện |
| `seen-status` | 0=ẩn, 1=hiện (ẩn: người gửi không thấy "Đã xem" khi bạn đọc) |
| `birthday` | 0=ẩn, 1=đầy đủ, 2=một phần (ngày/tháng) |
| `receive-msg` | 1=tất cả mọi người, 2=chỉ bạn bè |
| `accept-call` | 2=bạn bè, 3=tất cả, 4=bạn bè+đã liên hệ |
| `add-by-phone` | 0=tắt, 1=bật |
| `add-by-qr` | 0=tắt, 1=bật |
| `add-by-group` | 0=tắt, 1=bật |
| `add-by-card` | 0=tắt, 1=bật — tìm thấy qua danh thiếp được chia sẻ (engine 3.0.0) |
| `recommend` | 0=tắt, 1=bật |
| `focused-tabs` | 0=tắt (một danh sách), 1=bật (tab Ưu tiên và Khác), ghi đúng cách Zalo ghi (engine 3.0.0) |

```bash
zalo-agent profile set online-status 0
zalo-agent profile set focused-tabs 1
```

`profile settings` (engine 3.0.0) hiện 11 cài đặt này và, ở dạng chỉ đọc, việc tin nhắn từ người lạ có hiện thẳng hay không, xác thực hai lớp và tin nhắn nhanh (bật/tắt bằng [`quick-msg enable|disable`](Tin-Nhắn-Nhanh)). **Thay đổi không tương thích:** `--json` giờ là `{settings, readOnly, other}` (trước đây là câu trả lời gốc của Zalo); `other` chứa mọi khóa Zalo gửi mà chưa được ánh xạ. `zalo_profile` `settings` trả về cùng JSON.

Khi bạn ẩn trạng thái online của chính mình, [`friend last-online`](Bạn-Bè#lần-cuối-online-engine-300) trả `hiddenBy: "you"` mà không hỏi Zalo, như Zalo. Cài đặt bị đổi trên thiết bị khác tới `listen` đang chạy dưới dạng `settings_changed` khi có `--events settings`.
