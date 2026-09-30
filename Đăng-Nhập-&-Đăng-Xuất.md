# Đăng Nhập & Đăng Xuất

Các lệnh phiên làm việc ở cấp cao nhất — giống `listen` và các lệnh `sync` khác, sáu lệnh này nằm trực tiếp dưới `zalo-agent`, không thuộc nhóm lệnh nào.

| Lệnh | Mô tả |
|------|-------|
| `login [-p proxy] [-n name] [--qr-url] [-q port] [--credentials path]` | Đăng nhập bằng QR, hoặc khôi phục từ file credentials đã xuất |
| `logout [--delete-history] [--purge] [--no-remote]` | Đăng xuất trên máy này: kết thúc phiên và xóa credentials đã lưu |
| `status` | Trạng thái đăng nhập: đã đăng nhập chưa, user ID, tài khoản/proxy đang dùng |
| `whoami` | Hồ sơ Zalo đầy đủ của tài khoản đang đăng nhập (lấy trực tiếp từ server) |
| `update` | Tự cập nhật lên phiên bản mới nhất |
| `sync-mobile [--socket] [-F] [-d, --days <n>] [--from <date>] [-M] [-L, --legacy] [-w, --wait <s>]` | Khôi phục lịch sử tin nhắn từ điện thoại về cache cục bộ — **mặc định là bản khôi phục thật từ điện thoại** (xác nhận một lần trên máy); `--socket` hỏi server Zalo thay vào đó và thường không lấy được gì. `zalo-agent sync` chạy nó cùng các giai đoạn đồng bộ khác — xem [Bộ nhớ đệm & Đồng bộ](Bộ-Nhớ-Đệm-&-Đồng-Bộ) |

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
| QR hết hạn | Tự tạo QR mới và thử lại — trang trên trình duyệt tự chuyển sang mã mới |

Credentials lưu tại `~/.zalo-agent-cli/credentials/cred_<ownId>.json` với quyền `0600`. Mọi lệnh sau đó tự động đăng nhập lại từ file này.

`ZALO_API_VERSION` đặt phiên bản giao thức mà CLI khai báo với Zalo khi đăng nhập. Mặc định là `691`, đúng giá trị Zalo Web đang dùng; đặt `685` để quay về mặc định của zca-js. Giá trị phải là số nguyên dương — giá trị khác khiến việc đăng nhập thất bại ngay, trước cả khi liên hệ Zalo, chứ không lặng lẽ quay về mặc định.

## Đăng xuất

Mọi lần `logout` đều là đăng xuất thật trên máy này: lệnh yêu cầu Zalo kết thúc phiên và **xóa credentials đã lưu**, nên lệnh tiếp theo sẽ cần đăng nhập lại bằng QR. Chọn theo mức độ muốn xóa thêm:

| Lệnh | Phiên Zalo | Credentials | Cache cục bộ (`zalo.db`, `media/`) | Trong danh sách tài khoản |
|------|:---:|:---:|:---:|:---:|
| `logout` | hủy khóa phiên | **xóa** | giữ | giữ |
| `logout --no-remote` | không liên hệ Zalo | **xóa** | giữ | giữ |
| `logout --delete-history` | hủy khóa phiên | **xóa** | **xóa** | giữ |
| `logout --purge` | hủy khóa phiên | **xóa** | **xóa** | **xóa** |
| [`account remove <ownerId>`](Tài-Khoản) | hủy khóa phiên (nếu là tài khoản đang dùng) | **xóa** | **xóa** | **xóa** |

- **Đăng xuất thực sự làm gì ở phía Zalo** (đo thực tế ngày 2026-09-30): các lệnh đăng xuất của Zalo — `GET /api/login/logOut` của bản production trước, rồi `logoutV2` — chỉ hủy *khóa phiên* của máy này, không kết thúc lần đăng nhập. Khi còn giữ credentials, lệnh tiếp theo tự đăng nhập lại ngay, và điện thoại vẫn liệt kê phiên web là đang đăng nhập; vì vậy `logout` xóa luôn credentials. **Lần đăng nhập chỉ thật sự kết thúc ở phía Zalo khi bạn gỡ phiên này khỏi danh sách thiết bị đang đăng nhập trên điện thoại** — thao tác đó thu hồi ngay thông tin đăng nhập đã lưu. `logout` nói rõ điều này chứ không khẳng định lần đăng nhập đã kết thúc.
- Cache trò chuyện được giữ lại cho lần đăng nhập sau, trừ khi `--delete-history` hoặc `--purge` xóa nó. `--delete-history` tương ứng ô "Xóa lịch sử trò chuyện khi đăng xuất" của Zalo Web.
- `--no-remote` bỏ qua lệnh gửi tới Zalo; credentials vẫn bị xóa.
- Mọi dạng `logout`, cùng `account remove`, **từ chối trước khi thay đổi bất cứ thứ gì** nếu còn daemon `listen`/`mcp` đang giữ `daemon.lock` của tài khoản đó (báo kèm PID). Hãy dừng daemon trước.
- Dừng daemon không phải là đăng xuất: credentials vẫn còn, lần khởi động sau tự đăng nhập lại, và cơ chế tự lấp khoảng trống sẽ lấy bù những tin đến trong lúc đó.

## Trạng thái & hồ sơ

```bash
zalo-agent status            # Kiểm tra nhanh — còn phiên đăng nhập không?
zalo-agent whoami            # Hồ sơ đầy đủ, lấy trực tiếp
zalo-agent account devices   # Các phiên Zalo đang liên kết với tài khoản này (chỉ đọc)
```

`status` chỉ kiểm tra trên máy này; `whoami` hỏi thẳng Zalo, và thoát với mã 1 khi không lấy được hồ sơ, nên script có thể dựa vào mã thoát. `account devices` liệt kê các phiên Zalo đang liên kết với tài khoản — sau khi đăng xuất bằng CLI, phiên này vẫn còn trong danh sách cho tới khi bạn gỡ nó trên điện thoại.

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
