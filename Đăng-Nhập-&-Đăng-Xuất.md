# Đăng Nhập & Đăng Xuất

Các lệnh phiên làm việc ở cấp cao nhất — nằm trực tiếp dưới `zalo-agent`, không thuộc nhóm lệnh nào.

| Lệnh | Mô tả |
|------|-------|
| `login [-p proxy] [-n name] [--qr-url] [-q port] [--credentials path]` | Đăng nhập bằng QR, hoặc khôi phục từ file credentials đã xuất |
| `logout [--delete-history] [--purge] [--no-remote]` | Đăng xuất, tương ứng với hộp thoại đăng xuất của Zalo Web |
| `status` | Trạng thái đăng nhập: đã đăng nhập chưa, user ID, tài khoản/proxy đang dùng |
| `whoami` | Hồ sơ Zalo đầy đủ của tài khoản đang đăng nhập (lấy trực tiếp từ server) |
| `update` | Tự cập nhật lên phiên bản mới nhất |
| `sync-mobile [-t, --transfer] [-F] [-L, --legacy] [-w, --wait <s>]` | Khôi phục lịch sử tin nhắn về cache cục bộ. **`--transfer` là bản khôi phục thật, lấy từ điện thoại** (xác nhận một lần trên máy); không có nó thì chỉ là probe phía server và thường không lấy được gì — xem [Bộ nhớ đệm & Đồng bộ](Bộ-Nhớ-Đệm-&-Đồng-Bộ) |

## Đăng nhập

```bash
zalo-agent login                                   # QR trên terminal + trình duyệt
zalo-agent login --qr-port 8080                    # Chọn port ưu tiên cho QR server
zalo-agent login --credentials ./creds.json        # Headless — không cần QR
zalo-agent login -p "http://user:pass@host:8080" -n "Shop A"
```

Quét bằng **Zalo app → Quét mã QR**, không dùng camera thường. QR cũng hiển thị trên trình duyệt tại `http://<host>:18927/qr`; server thử lần lượt 18927 → 8080 → 3000 → 9000 và lấy port trống đầu tiên.

### Các trạng thái trong luồng QR

| Sự kiện | CLI làm gì |
|---------|------------|
| Tạo QR | In QR (terminal + URL trình duyệt), lưu `~/.zalo-agent-cli/qr.png` |
| Đã quét | In tên và avatar của tài khoản vừa quét, chờ bạn xác nhận trên điện thoại |
| Từ chối trên điện thoại | Báo lỗi ngay "Login declined on phone" — **không** treo tới hết 60s |
| QR hết hạn | Tự tạo QR mới và thử lại |

Credentials lưu tại `~/.zalo-agent-cli/credentials/cred_<ownId>.json` với quyền `0600`. Mọi lệnh sau đó tự động đăng nhập lại từ file này.

## Đăng xuất

`logout` mô phỏng hộp thoại đăng xuất của Zalo Web. Chọn theo mức độ muốn xóa:

| Lệnh | Phiên phía server | Credentials | Cache cục bộ (`zalo.db`, `media/`) | Trong danh sách tài khoản |
|------|:---:|:---:|:---:|:---:|
| `logout` | hủy | giữ | giữ | giữ |
| `logout --no-remote` | vẫn còn hiệu lực (chỉ local) | giữ | giữ | giữ |
| `logout --delete-history` | hủy | giữ | **xóa** | giữ |
| `logout --purge` | hủy | **xóa** | **xóa** | **xóa** |
| [`account remove <ownerId>`](Tài-Khoản) | hủy (nếu đang active) | **xóa** | **xóa** | **xóa** |

- `logout` mặc định hủy phiên **thật sự phía server** — request có xác thực sau đó sẽ lỗi 600. `--no-remote` quay lại hành vi cũ (chỉ local), cookie vẫn còn hiệu lực vô thời hạn.
- `--delete-history` tương ứng ô "Xóa lịch sử trò chuyện khi đăng xuất" của Zalo Web.
- `--purge` và `account remove` **hủy bỏ** nếu còn daemon `listen` đang giữ `daemon.lock` của tài khoản đó (báo kèm PID). Hãy dừng daemon trước.

## Trạng thái & hồ sơ

```bash
zalo-agent status            # Kiểm tra nhanh — còn phiên đăng nhập không?
zalo-agent whoami            # Hồ sơ đầy đủ, lấy trực tiếp
zalo-agent account devices   # Các phiên Zalo đang liên kết với tài khoản này (chỉ đọc)
```

`account devices` là cách xác nhận việc đăng xuất đã có hiệu lực phía server.

## Cập nhật

```bash
zalo-agent update    # chạy: npm install -g @ardennguyen/zalo-agent-cli@latest
```

Ngoài ra còn có kiểm tra phiên bản chạy nền trước mọi lệnh (trừ chính `update`). Kiểm tra này bị bỏ qua khi stdout không phải TTY (chạy trong pipe/script), khi dùng `--json`, hoặc khi đặt biến môi trường `ZALO_AGENT_NO_UPDATE_CHECK`.

## Xem thêm

- [Cài đặt VPS](Cài-Đặt-VPS) — QR qua trình duyệt, xuất/nhập credentials
- [Đa tài khoản & Proxy](Đa-Tài-Khoản-&-Proxy) — mỗi tài khoản một proxy riêng
- [Tài khoản](Tài-Khoản) — chuyển, xuất, xóa tài khoản
- [Bảo mật](Bảo-Mật) — cấu trúc lưu trữ và quyền file
