# Đăng Nhập & Đăng Xuất

> **Hỏi trước (engine 3.0.0):** `logout`. Lệnh chỉ thực hiện khi có `-y, --yes`; `--dry-run` để xem trước, thiếu cả hai thì không gửi gì và lệnh thoát với mã 2. Xem [Xác nhận trước thao tác phá hủy](Home#xác-nhận-trước-thao-tác-phá-hủy).

> [!IMPORTANT]
> **Những điều về Zalo nên biết trước khi đăng nhập**
> - **Zalo chỉ cho MỘT phiên đăng nhập web cho mỗi tài khoản, và CLI này chính là phiên đó.** Đăng nhập cùng tài khoản vào Zalo trên trình duyệt sẽ đăng xuất CLI hoặc server. Muốn đọc và trả lời song song với server, hãy dùng **điện thoại** hoặc **ứng dụng Zalo trên máy tính**: đó là các phiên đăng nhập riêng, chạy cùng lúc được với server.
> - **Mỗi lần đăng nhập bằng QR thêm một mục thiết bị trên điện thoại và đăng xuất mục web cũ hơn.** Thấy một mục mới trong danh sách thiết bị trên điện thoại, còn mục trước bị đăng xuất, là chuyện bình thường, không phải bị tấn công.
> - Một lần đăng nhập kéo dài khoảng 90 ngày và Zalo không bao giờ gia hạn: hãy chuẩn bị đăng nhập QR lại trước khi hết hạn (`whoami` cho biết ngày).

Các lệnh phiên làm việc ở cấp cao nhất — giống `listen` và các lệnh `sync` khác, các lệnh này nằm trực tiếp dưới `zalo-agent`, không thuộc nhóm lệnh nào (`sync-mobile` được mô tả ở [Bộ nhớ đệm & Đồng bộ](Bộ-Nhớ-Đệm-&-Đồng-Bộ)).

| Lệnh | Mô tả |
|------|-------|
| `login [-p, --proxy <url>] [-n, --name <label>] [--qr-url] [-q, --qr-port <port>] [--public-url <url>] [--credentials <path>] [--sync \| --no-sync] [--sync-days <n>] [--verbose] [--no-cloud-key] [--session-only]` | Đăng nhập bằng QR, hoặc từ file credentials đã xuất. Sau khi đăng nhập bằng QR, lệnh đọc ô "đồng bộ tin nhắn về thiết bị này" trên điện thoại và khôi phục lịch sử nếu ô đó được đánh dấu (engine 3.0.0); tài khoản có zCloud còn nhận khóa zCloud (engine 3.0.2) |
| `logout [--keep-session] [--purge] [--delete-history] [--no-remote] [-y, --yes] [--dry-run]` | Đăng xuất thiết bị này ở phía Zalo, như Zalo làm, và xóa credentials đã lưu (engine 3.0.0). Có hỏi trước |
| `status` | Trạng thái đăng nhập, chỉ xem trên máy này: đã đăng nhập chưa, user ID, tài khoản/proxy đang dùng |
| `whoami` | Hồ sơ Zalo đầy đủ của tài khoản đang đăng nhập (hỏi trực tiếp Zalo), và ngày lần đăng nhập đã lưu hết hạn |
| `update` | Tự cập nhật lên phiên bản mới nhất |
| `sync-mobile …` | Khôi phục lịch sử tin nhắn từ điện thoại — xem [Bộ nhớ đệm & Đồng bộ](Bộ-Nhớ-Đệm-&-Đồng-Bộ#zalo-agent-sync-mobile--chỉ-khôi-phục-tin-nhắn) |
| [`account login [-p <url>] [-n <label>] [--qr-url] [--public-url <url>]`](Tài-Khoản) | Thêm tài khoản khác bằng QR (cùng luồng QR và cùng quy tắc mã thiết bị; lệnh này không đọc ô "đồng bộ tin nhắn") |

## Đăng nhập

```bash
zalo-agent login                                   # QR trên terminal + trình duyệt, rồi kiểm tra ô "đồng bộ tin nhắn"
zalo-agent login --qr-port 8080                    # Chọn port ưu tiên cho QR server
zalo-agent login --no-sync                         # Chỉ báo ô "đồng bộ tin nhắn" có được đánh dấu không; không khôi phục gì
zalo-agent login --sync-days 30                    # Nếu ô được đánh dấu: chỉ khôi phục 30 ngày gần nhất
zalo-agent login --verbose                         # Liệt kê thêm các hàng đợi điều khiển đã đọc để tìm ô đó (không bao giờ in khóa)
zalo-agent login --no-cloud-key                    # Không lấy khóa zCloud sau khi đăng nhập
zalo-agent login --session-only                    # Dừng ngay khi đã lưu phiên; daemon của tài khoản làm phần còn lại
zalo-agent login --public-url https://zalo.example.com   # Trang QR tại https://zalo.example.com/zalo/qr/<token dùng một lần>
zalo-agent login --credentials ./creds.json        # Headless — không cần QR
zalo-agent login -p "http://user:pass@host:8080" -n "Shop A"
```

Quét bằng **Zalo app → Quét mã QR**, không dùng camera thường. QR cũng hiển thị trên trình duyệt tại `http://localhost:18927/qr` trên chính máy chạy lệnh: trang chỉ nghe trên máy đó, và trên VPS lệnh in sẵn lệnh SSH tunnel để mở được trang. `--qr-url` mở trang ra mạng, còn `--public-url <url>` in một trang dùng một lần đặt sau reverse proxy (xem bên dưới và [Cài đặt VPS](Cài-Đặt-VPS)). Server thử lần lượt 18927 → 8080 → 3000 → 9000 và lấy port trống đầu tiên.

### Đăng nhập QR chính thức (engine 3.0.0)

Việc đăng nhập bằng QR đi đúng trình tự đăng nhập của chính Zalo. Với tài khoản đã có thiết bị tin cậy, sau lần quét đầu Zalo yêu cầu **quét thêm một mã QR thứ hai**: hãy quét mã mới đó. Khi xong, CLI hiện trong danh sách thiết bị liên kết trên điện thoại dưới dạng một thiết bị đồng hành, và `account devices` đánh dấu mục đó là CLI này. Mỗi lần đăng nhập QR sau trên cùng máy thêm một mục mới và đăng xuất mục cũ, nhưng giữ nguyên mã thiết bị, nên tin nhắn Zalo xếp hàng cho thiết bị này trong lúc vắng mặt vẫn được giao.

`ZALO_QR_FLOW=legacy` và luồng cũ mà nó chọn đã bị bỏ (engine 3.0.0): luồng chính thức là cách đăng nhập QR duy nhất, và mọi giá trị khác `official` (mặc định) đều bị từ chối trước khi liên hệ Zalo.

### Các trạng thái trong luồng QR

| Sự kiện | CLI làm gì |
|---------|------------|
| Tạo QR | In QR (terminal + URL trình duyệt), lưu `~/.zalo-agent-cli/qr.png` |
| Đã quét | In tên và avatar của tài khoản vừa quét, chờ bạn xác nhận trên điện thoại |
| Từ chối trên điện thoại | Báo lỗi ngay "Login declined on phone" — **không** treo tới khi mã hết hạn; trang trên trình duyệt cũng báo "Đăng nhập thất bại" |
| QR thứ hai (engine 3.0.0) | Với tài khoản có thiết bị tin cậy, mã QR được thay bằng mã mới để quét thêm một lần; trang trên trình duyệt cũng báo như vậy (`--json`: `event: "qr"` kèm `layer: 2`) |
| Đăng nhập xong hoặc thất bại (engine 3.0.0) | Trang trên trình duyệt báo "Đã đăng nhập thành công", hoặc "Đăng nhập thất bại" kèm lý do, rồi tự đóng |
| Dòng thiết bị (engine 3.0.0) | `Device: the same device id …` hoặc `Device: a new device id …` — xem [Mã thiết bị qua các lần đăng nhập lại](#mã-thiết-bị-qua-các-lần-đăng-nhập-lại-engine-300) |
| Kiểm tra "đồng bộ tin nhắn" (engine 3.0.0) | Cho biết ô đó trên điện thoại có được đánh dấu không và lệnh đã làm gì — xem [Ô "đồng bộ tin nhắn"](#ô-đồng-bộ-tin-nhắn-engine-300) |
| QR hết hạn (engine 3.0.0) | Ở terminal, chờ bạn yêu cầu mã mới; khi không có ai để hỏi, tự hiện mã mới, tối đa 5 mã — xem bên dưới |

### Khi mã hết hạn (engine 3.0.0)

Mỗi mã dùng được khoảng 100 giây. Sau đó CLI làm gì tùy vào việc có người ở đó để yêu cầu mã mới hay không, giống Zalo:

- **Ở terminal:** trang làm mờ mã, hiện "Mã QR đã hết hạn" cùng nút **Lấy mã mới**; nhấn Enter trong terminal cũng có tác dụng tương tự. Nếu sau 5 phút không ai yêu cầu, lệnh đăng nhập kết thúc.
- **Với `--json` hoặc không có terminal** (một agent, `login --qr-url &` chạy nền, một dịch vụ): lần lượt hiện tối đa 5 mã, rồi lệnh kết thúc với `Login timed out: …` và mã thoát 1. Hãy chạy lại lệnh đăng nhập.

`account login` dùng cùng luồng này, nên không còn chờ mãi khi mã đã hết hạn.

### Trang QR sau reverse proxy: `--public-url` (engine 3.0.0)

`login --public-url https://zalo.example.com` (hoặc `ZALO_MCP_PUBLIC_URL`, hoặc `publicUrl` trong `mcp-config.json`) in ra `https://zalo.example.com/zalo/qr/<token>` (ảnh ở `…/qr.png`) thay cho địa chỉ localhost. Trang được phục vụ trên port QR, dành cho proxy chuyển `/zalo/qr/` về đó (các mẫu proxy cho internet đã làm sẵn). Token là 128 bit ngẫu nhiên, sống trong lúc mã còn trên màn hình và hết khi đăng nhập xong; mọi phản hồi đều `no-store`, kèm CSP chặt, `X-Frame-Options: DENY` và không gửi referrer. URL phải là `https` (`http` chỉ cho `localhost`), có thể kèm đường dẫn gốc, và URL không hợp lệ làm lệnh đăng nhập dừng kèm lý do. Không có public URL thì trang vẫn ở `http://localhost:18927/qr`. `account login` cũng nhận `--public-url`; tài khoản thêm qua fleet controller lấy trang từ đó — xem [Vận hành Fleet & CRM](Vận-Hành-Fleet-&-CRM).

### Thông tin đăng nhập được giữ ở đâu (engine 3.0.0)

Thông tin đăng nhập được lưu tại `~/.zalo-agent-cli/credentials/cred_<ownId>.json` (`0600`) và **được niêm phong**: mã hóa AES-256-GCM bằng khóa riêng của tài khoản trong `accounts/<ownId>/keyring.json`, và khóa này lại được key provider của máy bọc thêm một lớp (DPAPI trên Windows, login keychain trên macOS, keyring của desktop trên Linux; server thì đặt `passphrase`, `systemd-creds` hoặc `kms`). Mọi lệnh sau đó đăng nhập từ file này. File chép sang máy khác hoặc user khác là vô dụng, nên hãy để `keyring.json` chung bản sao lưu với credentials. Server Linux không có keyring desktop và chưa cấu hình provider sẽ từ chối lưu và nêu tên các provider: không bao giờ có chuyện lưu dạng plaintext thay thế. Xem [Bảo mật](Bảo-Mật).

`account export --yes` vẫn cố ý xuất thông tin đăng nhập ra dạng không niêm phong, để dùng với `login --credentials` trên máy khác — xem [Tài khoản](Tài-Khoản).

### Mã thiết bị qua các lần đăng nhập lại (engine 3.0.0)

Zalo giữ **hàng đợi offline** — những gì đến trong lúc không có client nào kết nối — **theo từng mã thiết bị**. Zalo giữ một mã thiết bị qua các lần đăng xuất và đăng nhập, và `login` cũng làm vậy:

| Sau "Logged in" | Khi nào | Nghĩa là |
|---|---|---|
| `Device: the same device id as this account's last login here …` | Thông tin đăng nhập đã lưu của tài khoản vẫn còn trên máy (đăng nhập QR lại) | User agent và mã thiết bị cũ được dùng lại, nên hàng đợi của Zalo cho thiết bị này được giữ sang lần `listen` / `mcp start` kế tiếp |
| `Device: a new device id for this account (<lý do>) …` | Lần đăng nhập đầu trên máy này, đăng nhập sau `logout` (lệnh này xóa thông tin đã lưu), thông tin đã lưu không đọc được, hoặc một tài khoản khác | Không gì từ trước lần đăng nhập này lấy được từ hàng đợi của Zalo. Chỉ việc khôi phục từ điện thoại mới đưa phần lịch sử đó về: đánh dấu "đồng bộ tin nhắn" trên điện thoại khi quét QR, hoặc chạy lệnh `zalo-agent sync --from <ngày>` được in ra (bấm xác nhận một lần trên điện thoại) |

Với `--json`, `login_success` có `newDevice` (`true`/`false`) và `device` (`same-device`, `first-login`, `unreadable`, `no-device-id` hoặc `device-changed`). Đăng nhập bằng `--credentials` và `account login` cũng in dòng này.

Với mã thiết bị mới, lần `listen` / `mcp start` kế tiếp giữ khoảng thời gian trước lần đăng nhập thành một khoảng trống `new-device` đang chờ, kèm lệnh `sync --from` để lấp, thay vì báo là đã bắt kịp — xem [Bộ nhớ đệm & Đồng bộ](Bộ-Nhớ-Đệm-&-Đồng-Bộ#tự-động-lấp-khoảng-trống).

### Ô "đồng bộ tin nhắn" (engine 3.0.0)

Màn hình xác nhận QR trên điện thoại có ô **"đồng bộ tin nhắn về thiết bị này"**. Sau mỗi lần đăng nhập bằng QR, `login` đọc câu trả lời của điện thoại (một control trong các hàng đợi điều khiển của tài khoản, đọc như Zalo đọc: từ con trỏ `listen` đã lưu, từng trang một, rồi từ đầu) và cho biết kết quả:

| Điện thoại | `login` làm gì | `status` trong `--json` |
|-------|-------------------|---|
| Đã đánh dấu | Khôi phục lịch sử ngay bằng khóa ngắn hạn điện thoại gửi; điện thoại **không** hỏi bấm "ĐỒNG BỘ NGAY" (đánh dấu chính là đồng ý). `--sync-days <n>` giới hạn trong *n* ngày gần nhất | `restored` |
| Đã đánh dấu, kèm `--no-sync` | Không khôi phục gì, in sẵn lệnh để chạy sau | `declined` |
| Không đánh dấu, cùng mã thiết bị | Không cần khôi phục: hàng đợi được giữ nguyên | `same-device` |
| Không đánh dấu, mã thiết bị mới | Không bắt đầu gì và in lệnh khôi phục phần lần đăng nhập này còn thiếu: `zalo-agent sync --from <ngày>` (cần bấm trên điện thoại) | `none` |
| Đã đánh dấu, nhưng khóa đã quá hai phút khi socket kết nối xong | Như không đánh dấu | `late` |
| Chỉ có lời đề nghị dành cho ứng dụng Zalo trên máy tính | Như không đánh dấu | `other-client` |
| Một daemon `listen`/`mcp` đang giữ tài khoản | Không đọc gì (socket thứ hai sẽ tranh với daemon); in lệnh `sync`, lệnh này chạy trên socket của daemon | `daemon-running` |
| Không còn chỗ: ổ đĩa sắp xuống dưới `quota.minFree` (mặc định 2 GB) hoặc tài khoản đã chạm hạn mức (engine 3.0.2) | Không khôi phục gì, dù có đánh dấu hay không; in lệnh `sync` để chạy khi đã có chỗ | `no-room` |
| Không mở được socket | In lệnh `sync` | `unknown` |
| Khôi phục thất bại | Báo lỗi; hãy chạy `zalo-agent sync` | `failed` |

Với `--json`, kết quả là một sự kiện `login_auto_sync` (`status`, kèm `command` khi có). `--verbose` liệt kê thêm các hàng đợi điều khiển đã đọc và mọi control đã thấy (act type, act, `pc`, có khóa hay không, tuổi; không bao giờ in khóa), nằm trong `pulls` và `controls` khi dùng `--json`. `--sync` là cách viết cũ của hành vi mặc định, giữ lại cho script. Không daemon nào tự khởi động việc khôi phục này.

### Khóa zCloud (engine 3.0.2)

Sau khi đăng nhập QR, tài khoản có gói zCloud (hoặc còn tệp lưu trong zCloud) nhận khóa zCloud từ điện thoại, không cần bấm xác nhận trên điện thoại. Khóa được niêm phong dưới khóa dữ liệu của tài khoản và không bao giờ được in ra; từ đó `cloud get`, `sync-media --from-zcloud` và `zalo_view_media` tự mở các tệp lưu trong zCloud. Lấy khóa sẽ đăng ký engine này làm thiết bị mã hóa đầu cuối của tài khoản, ở vị trí web. Tài khoản đã lưu khóa, hoặc không có gì trong zCloud, thì không bị động tới. Lỗi chỉ là cảnh báo, không bao giờ làm hỏng lần đăng nhập: `zalo-agent cloud key setup --confirm` lấy khóa sau. `--no-cloud-key` bỏ qua bước này. **Daemon `listen` / `mcp start` đang chạy cũng tự lấy khóa (engine 3.17.0)**, như Zalo: ở mỗi lần bắt đầu phiên khi chưa lưu khóa và tài khoản có gói zCloud hoặc còn tệp trong zCloud (lần thử lỗi thì chờ 6 giờ), và khi zCloud báo vừa thiết lập gói (lấy lại cả khi đã có khóa) hoặc đổi sang gói trả phí, nên tài khoản mua gói sau khi đăng nhập vẫn có khóa mà không cần đăng nhập lại. Điện thoại từ chối thì không hỏi lại cho tới sự kiện gói kế tiếp hoặc `cloud key setup`; mỗi lần xin là một dòng trong `daemon.log`. `cloud key setup --confirm` cũng chạy được khi daemon đang chạy (engine 3.17.0): daemon chạy nó trên socket của chính mình (`--json`: `viaDaemon: true`). Với `--json` có thêm sự kiện `cloud_key_stored` hoặc `cloud_key_failed`. Xem [Bộ nhớ đệm & Đồng bộ](Bộ-Nhớ-Đệm-&-Đồng-Bộ#zcloud-sync-cloud-và-cloud-engine-300).

**`--session-only` (engine 3.4.1).** Lệnh đăng nhập kết thúc ngay khi đã lưu phiên: không mở socket chat, không giữ khóa daemon. Lựa chọn của bạn (`--no-sync`, `--sync-days`, `--no-cloud-key`) được lưu trong thư mục tài khoản, và daemon của tài khoản (`listen` hoặc `mcp start`) làm cả hai bước trên socket của nó khi kết nối: đọc lựa chọn "đồng bộ tin nhắn" và chỉ khôi phục bằng khóa của điện thoại khi bạn đã tick (không cần chạm lần nữa; nếu khóa đã quá cũ thì không bắt đầu gì và ghi log lệnh `zalo-agent sync` cần chạy), rồi lấy khóa zCloud. Mỗi bước chỉ chạy một lần. Luồng thêm bằng QR của `fleet serve` đăng nhập theo cách này.

`ZALO_API_VERSION` đặt phiên bản giao thức mà CLI khai báo với Zalo khi đăng nhập. Để trống thì engine tự theo phiên bản hiện tại của Zalo (engine 3.17.0): nó đọc phiên bản mà trang chat công khai của Zalo khai báo (không cookie, tối đa 6 giờ một lần, chạy nền, không bao giờ giữ lần đăng nhập), lưu trong `<config dir>/zalo-web-version.json` và dùng từ phiên kế tiếp, không bao giờ thấp hơn `699` có sẵn; `ZALO_API_VERSION_AUTO=0` tắt việc đọc này. Chỉ đặt một giá trị cũ hơn như `685` khi cần thử cách Zalo trả lời một client cũ. Giá trị phải là số nguyên dương — giá trị khác khiến việc đăng nhập thất bại ngay, trước cả khi liên hệ Zalo, chứ không lặng lẽ quay về mặc định.

## Đăng xuất

Mọi lần `logout` đều là đăng xuất thật trên máy này: lệnh **đăng xuất thiết bị ở phía Zalo** theo đúng cách Zalo làm (engine 3.0.0) và **xóa credentials đã lưu**, nên lệnh tiếp theo sẽ cần đăng nhập lại bằng QR. Lệnh chỉ thực hiện khi có `--yes` (`--dry-run` cho biết lệnh sẽ làm gì). Chọn theo mức độ muốn xóa thêm:

| Lệnh | Phiên Zalo | Credentials | Cache cục bộ (`zalo.db`, `media/`) | Trong danh sách tài khoản |
|------|:---:|:---:|:---:|:---:|
| `logout --yes` | đăng xuất thiết bị | **xóa** | giữ | giữ |
| `logout --keep-session --yes` | chỉ hủy khóa phiên | **xóa** | giữ | giữ |
| `logout --no-remote --yes` | không liên hệ Zalo | **xóa** | giữ | giữ |
| `logout --delete-history --yes` | đăng xuất thiết bị | **xóa** | **xóa** | giữ |
| `logout --purge --yes` | đăng xuất thiết bị | **xóa** | **xóa** | **xóa** |
| [`account remove <ownerId> --yes`](Tài-Khoản) | đăng xuất thiết bị (nếu là tài khoản đang dùng) | **xóa** | **xóa** | **xóa** |

- **Đăng xuất làm gì ở phía Zalo** (engine 3.0.0): lệnh thực hiện sáu lời gọi mà Zalo gửi khi bạn đăng xuất, rồi thử đăng nhập lại một lần bằng thông tin đã lưu. Chỉ khi Zalo từ chối lần thử đó, lệnh mới in "đã đăng xuất"; nếu thông tin đăng nhập vẫn dùng được, lệnh cảnh báo và chỉ tới danh sách thiết bị đang đăng nhập trên điện thoại, còn nếu không kiểm tra được thì lệnh báo là chưa xác minh.
- **`--keep-session`** giữ cách làm trước bản 3.0: chỉ hủy *khóa phiên* của máy này, không kết thúc lần đăng nhập, nên thông tin đăng nhập đã lưu vẫn còn hiệu lực ở phía Zalo. Sau khi đăng xuất bằng `--keep-session`, lần đăng nhập chỉ thật sự kết thúc ở phía Zalo khi bạn gỡ phiên này khỏi danh sách thiết bị đang đăng nhập trên điện thoại.
- **Mục thiết bị đồng hành vẫn nằm trên điện thoại.** `logout` và `logout --delete-history` giữ lại danh tính thiết bị đồng hành của CLI, nên lần đăng nhập QR sau giữ nguyên mã thiết bị (và hàng đợi ngoại tuyến của Zalo cho nó); điện thoại vẫn hiện một mục mới và đăng xuất mục cũ. `logout --purge` và `account remove` xóa danh tính này cùng thư mục của tài khoản, và báo rõ điều đó; Zalo vẫn liệt kê mục đó cho tới khi bạn gỡ nó trên điện thoại.
- **Đăng xuất cũng kết thúc mã thiết bị.** Lần đăng nhập QR sau `logout` nhận mã thiết bị mới, nên hàng đợi offline của nó bắt đầu trống: hãy đánh dấu "đồng bộ tin nhắn" khi quét QR, hoặc chạy lệnh `sync --from` được in ra. Muốn khởi động lại server mà không mất hàng đợi, hãy dừng daemon thay vì đăng xuất.
- Cache trò chuyện được giữ lại cho lần đăng nhập sau, trừ khi `--delete-history` hoặc `--purge` xóa nó. `--delete-history` tương ứng ô "Xóa lịch sử trò chuyện khi đăng xuất" của Zalo. Thư mục `media.downloadDir` tùy chỉnh nằm ngoài thư mục tài khoản thì không bao giờ bị xóa: hãy tự xóa bằng tay.
- `--no-remote` bỏ qua mọi lời gọi tới Zalo; credentials vẫn bị xóa.
- Mọi dạng `logout`, cùng `account remove`, **từ chối trước khi thay đổi bất cứ thứ gì** nếu còn daemon `listen`/`mcp` đang giữ `daemon.lock` của tài khoản đó (daemon on-demand đang tạm ngắt socket vẫn giữ lock), báo kèm PID và thoát với mã 1. Hãy dừng daemon trước.
- Với `--json`, lệnh in ra những gì đã kết thúc và đã xóa (`{loggedOut, account, remote, …}`, thêm `purged` và `localDataDeleted` khi dùng `--purge`).
- Dừng daemon không phải là đăng xuất: credentials vẫn còn, lần khởi động sau tự đăng nhập lại trên cùng mã thiết bị, và cơ chế tự lấp khoảng trống lấy bù từ hàng đợi offline của Zalo những tin đến trong lúc đó.

## Khi daemon mất phiên đăng nhập (engine 3.0.0)

Một server `listen --daemon` hoặc `mcp start --http` giữ phiên đăng nhập web duy nhất của tài khoản. Khi có thứ khác chiếm phiên đó:

| Chuyện gì xảy ra | Daemon on-demand (mặc định) | Daemon always-on |
|---|---|---|
| **Một phiên khác của cùng lần đăng nhập chiếm socket** (một bản sao khác của credentials này, một tab thứ hai; mã đóng 3000) | Vẫn chạy ở trạng thái **yielded** (nhường): phát sự kiện `account_state` `yielded`, và mọi lời gọi tool, lần chờ và yêu cầu từ CLI đều bị từ chối với `YIELDED`. Không gì tự lấy lại tài khoản: hãy chạy `zalo-agent presence resume --yes` (hoặc qua admin API) khi phiên kia đã đóng | Thoát với mã **3** (unit systemd đi kèm không khởi động lại) |
| **Zalo liên tục từ chối thông tin đăng nhập đã lưu** (tài khoản đã đăng nhập vào Zalo trên trình duyệt, hoặc thiết bị bị đăng xuất trên điện thoại) | Vẫn chạy ở trạng thái **signed out** (đã bị đăng xuất): phát sự kiện `account_state` `signed_out`, mọi yêu cầu bị từ chối với `SIGNED_OUT` ("thêm lại tài khoản bằng QR"); API, trạng thái và chức năng thêm lại bằng QR của fleet controller vẫn hoạt động | Như bên trái; với `ZALO_EXIT_ON_SIGNED_OUT=1` thì thoát với mã **4** thay vào đó |

Để thoát khỏi `signed_out`: đăng nhập lại bằng QR (`zalo-agent login`, hoặc chức năng thêm bằng QR của fleet controller, chức năng này tự khởi động lại daemon), rồi khởi động lại daemon (`zalo-agent fleet restart <ownId>`, hoặc qua service) để nó dùng lần đăng nhập mới. Xem [Hiện diện](Hiện-Diện) về chế độ on-demand, `yielded` và `signed_out`, và [Lắng nghe](Lắng-Nghe) về các mã thoát của daemon.

**Trước khi phiên đăng nhập hết hạn (engine 3.0.0).** Phiên đăng nhập đã lưu kéo dài khoảng 90 ngày kể từ lần đăng nhập QR và không bao giờ được gia hạn, nên daemon báo trước cho bạn thay vì bất ngờ chuyển sang `signed_out`. `login` và mỗi lần daemon khởi động đều in ra ngày hết hạn; `mcp start --status` và `/health` cảnh báo từ khi còn 14 ngày (tài khoản hiện `degraded`). Cả `listen` lẫn `mcp start` đều gửi sự kiện `session_expiring` `{event, accountId, expiresAt, daysLeft, expired, threshold, command, at}` một lần cho mỗi mốc vượt qua (còn 14, 7, 3 và 1 ngày, rồi `threshold: 0` khi đã hết hạn), kiểm tra lúc khởi động và mỗi giờ từ cookie đã lưu, không gửi gì tới Zalo, và được ghi nhớ qua các lần khởi động lại trong `session-notice.json` ở thư mục tài khoản. `command` là cách xử lý: `zalo-agent --account <id> login`, rồi khởi động lại daemon (đăng nhập lại giữ nguyên mã thiết bị, nên hàng đợi ngoại tuyến của Zalo vẫn còn); một lần đăng nhập QR mới dời ngày hết hạn và các mốc được tính lại từ đầu. Với fleet, `fleet status` cũng hiển thị điều này: xem [Vận hành Fleet & CRM](Vận-Hành-Fleet-&-CRM).

**Gia hạn từ máy chủ đang chạy (engine 3.0.1).** Máy chủ `mcp start --http` có địa chỉ công khai (`publicUrl` / `ZALO_MCP_PUBLIC_URL`) tự gia hạn đăng nhập, chỉ với một lần quét và không cần khởi động lại. Từ 7 ngày trước khi hết hạn (`session.renew.daysBefore`) nó mở một trang đăng nhập QR dùng một lần tại `<publicUrl>/zalo/qr/<token>` và đưa vào `session_expiring` dưới tên `renewUrl` (đến `renewExpiresAt`, 24 giờ; sau đó một liên kết mới và thêm một sự kiện). Mở liên kết trên thiết bị bất kỳ: trang hiện một mã mới và tài khoản được gia hạn; quét bằng điện thoại của tài khoản đó rồi xác nhận. Máy chủ giữ mã thiết bị, lưu lần đăng nhập mới đã niêm phong, chuyển sang nó ngay tại chỗ (kể cả khi đang `signed_out`), gửi `session_renewed` `{event, accountId, expiresAt, daysLeft, deviceKept, at}`, và liên kết hết hiệu lực. Lần quét bằng tài khoản khác bị từ chối và không lưu gì. `zalo-agent session renew [--account <id>] [--fresh]` in ra một liên kết bất kỳ lúc nào. Không có địa chỉ công khai thì sự kiện mang `renewHint`; `listen` không mở liên kết. Thiết lập: [Cấu hình](Cấu-Hình).

## Trạng thái & hồ sơ

```bash
zalo-agent status            # Kiểm tra nhanh — trên máy này có lưu phiên đăng nhập không?
zalo-agent whoami            # Hồ sơ đầy đủ, lấy trực tiếp, kèm ngày lần đăng nhập đã lưu hết hạn
zalo-agent account devices   # Các thiết bị Zalo đang liên kết với tài khoản; CLI này được đánh dấu (chỉ đọc)
zalo-agent account status    # Gói zBusiness, gói và dung lượng zCloud, dung lượng lưu trữ trên máy này (chỉ đọc)
```

`status` chỉ kiểm tra trên máy này, nên vẫn báo đã đăng nhập dù Zalo đã thu hồi phiên (ví dụ sau khi đăng nhập Zalo trên trình duyệt); `whoami` hỏi thẳng Zalo, và thoát với mã 1 khi không lấy được hồ sơ, nên script có thể dựa vào mã thoát. Không thao tác nào trong Zalo gia hạn được lần đăng nhập đã lưu (nó kéo dài khoảng 90 ngày kể từ lần đăng nhập QR), nên `whoami` cho biết trước ngày hết hạn, và daemon đang chạy cảnh báo từ 14 ngày trước đó. `account devices` liệt kê các thiết bị Zalo đang liên kết với tài khoản — sau khi đăng xuất mặc định, hãy kiểm tra mục của CLI này đã biến mất; đăng xuất bằng `--keep-session` thì mục đó vẫn còn trong danh sách cho tới khi bạn gỡ nó trên điện thoại.

## Cập nhật

```bash
zalo-agent update    # chạy: npm install -g @ardennguyen/zalo-agent-cli@latest
```

Ngoài ra còn có kiểm tra phiên bản chạy nền trước mọi lệnh (trừ chính `update`). Kiểm tra này bị bỏ qua khi stdout không phải TTY (chạy trong pipe/script), khi dùng `--json`, hoặc khi đặt biến môi trường `ZALO_AGENT_NO_UPDATE_CHECK`.

> **Nâng cấp từ 2.x:** hãy sao lưu `~/.zalo-agent-cli` và dừng mọi tiến trình 2.x trước. Lệnh 3.0 đầu tiên sẽ niêm phong thông tin đăng nhập và mã hóa `zalo.db` tại chỗ, và không có đường quay lại plaintext — xem [Bảo mật](Bảo-Mật).

## Xem thêm

- [Cài đặt VPS](Cài-Đặt-VPS) — trang QR qua SSH tunnel hoặc public URL, xuất/nhập credentials
- [Hiện diện](Hiện-Diện) — daemon on-demand, `yielded`, `signed_out`, `presence resume`
- [Bộ nhớ đệm & Đồng bộ](Bộ-Nhớ-Đệm-&-Đồng-Bộ) — `sync`, khôi phục từ điện thoại, khoảng trống dữ liệu
- [Đa tài khoản & Proxy](Đa-Tài-Khoản-&-Proxy) — mỗi tài khoản một proxy riêng
- [Tài khoản](Tài-Khoản) — chuyển, xuất, xóa tài khoản
- [Bảo mật](Bảo-Mật) — file được niêm phong, key provider, cấu trúc lưu trữ
