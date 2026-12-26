# Tài Khoản (`account`)

> **Hỏi trước:** `account remove`, `account export`. Mỗi lệnh chỉ thực hiện khi có `-y, --yes`; `--dry-run` để xem trước, thiếu cả hai thì không gửi gì và lệnh thoát với mã 2. Xem [Xác nhận trước thao tác phá hủy](Home#xác-nhận-trước-thao-tác-phá-hủy).

| Lệnh | Mô tả |
|------|-------|
| `account list` | Danh sách tài khoản đã đăng ký (proxy luôn được che) |
| `account login [-p proxy] [-n name] [--qr-url] [--public-url <url>]` | Đăng nhập tài khoản mới, cùng luồng QR với [`login`](Đăng-Nhập-&-Đăng-Xuất) (khi mã hết hạn: xem [Khi mã hết hạn](Đăng-Nhập-&-Đăng-Xuất#khi-mã-hết-hạn-engine-300)). `--public-url` in trang QR thành link dùng một lần `https://<host>/zalo/qr/<token>` cho reverse proxy |
| `account switch <ownerId>` | Chuyển tài khoản đang dùng (một phần id hoặc tên cũng được nếu không nhập nhằng), kết nối lại với proxy riêng của tài khoản đó |
| `account remove <ownerId> [--yes] [--dry-run]` | Xóa hoàn toàn một tài khoản: nếu là tài khoản đang dùng thì trước hết đăng xuất thiết bị ở phía Zalo, đúng như `logout`, rồi xóa toàn bộ thư mục dữ liệu cục bộ (cơ sở dữ liệu, media, keyring, sync keys, danh tính thiết bị đồng hành, daemon.lock), xóa thông tin xác thực và xóa khỏi danh sách tài khoản. Từ chối khi daemon `listen`/`mcp` đang giữ tài khoản. Zalo vẫn liệt kê mục thiết bị đồng hành trên điện thoại cho tới khi bạn gỡ nó ở đó — xem [Đăng nhập & Đăng xuất](Đăng-Nhập-&-Đăng-Xuất) |
| `account info` | Xem tài khoản đang dùng (`{"active": null}` với `--json` khi không có) |
| `account export [ownerId] [-o path] [--yes] [--dry-run]` | Ghi thông tin đăng nhập ra file JSON (quyền 0600, mặc định `./zalo-creds.json`) để chuyển sang máy khác. Thông tin đăng nhập được niêm phong khi lưu trữ; đây là cách chủ động duy nhất để ghi nó ra dạng văn bản thuần, nên hãy coi file này là một phiên đăng nhập còn sống. `--json`: `{exported, ownId, file}`, không bao giờ có credentials |
| `account devices` | Liệt kê dễ đọc các thiết bị đang liên kết với tài khoản đang dùng, và đánh dấu thiết bị nào là CLI này (chỉ đọc) |
| `account status` | Các gói dịch vụ của tài khoản: gói zBusiness và hạn mức, gói zCloud, đăng ký, dung lượng và ngày hết hạn, cùng bản tóm tắt các mục zCloud đã lập chỉ mục trên máy này. Chỉ đọc, không mở socket; `--json` cho báo cáo đầy đủ |
| `account security status [ownerId] [--all]` | Các file của tài khoản được bảo vệ thế nào khi lưu trữ. Xem [bên dưới](#mã-hóa-khi-lưu-trữ-account-security-engine-300) |
| `account security migrate [ownerId] [--all]` | Niêm phong và mã hóa ngay mọi thứ còn ở dạng văn bản thuần |
| `account security rekey [ownerId]` | Tạo khóa mới cho tài khoản; niêm phong lại mọi thứ dưới khóa mới |
| `account security provider <name> [ownerId] [tùy chọn]` | Chuyển khóa của tài khoản sang key provider khác |

## Đăng nhập thêm tài khoản: cùng thiết bị hay thiết bị mới

Mỗi lần `login` và `account login` đều cho biết đã dùng device id nào:

- `Device: the same device id as this account's last login here, …` — đăng nhập QR lại giữ nguyên device id của tài khoản qua các lần đăng xuất và đăng nhập, như Zalo vẫn làm, nên hàng đợi offline của Zalo cho thiết bị đó được giữ sang lần `listen` / `mcp start` kế tiếp.
- `Device: a new device id for this account (…)` — lần đăng nhập đầu tiên, đăng nhập sau `logout` (lệnh này xóa thông tin đăng nhập đã lưu) hoặc `account remove`, hoặc thông tin đã lưu không đọc được. Zalo giữ hàng đợi offline theo từng thiết bị, nên không có gì từ trước lần đăng nhập này đến được từ đó: lệnh nêu `zalo-agent sync --from <date>` để khôi phục khoảng trống từ điện thoại.

`--json` có `newDevice` và `device` trong `login_success`. Mỗi lần đăng nhập QR cũng thêm (hoặc làm mới) một mục thiết bị trên điện thoại và đăng xuất mục web cũ hơn; điều đó là bình thường. Zalo chỉ giữ **một phiên đăng nhập web cho mỗi tài khoản**: đăng nhập cùng tài khoản vào Zalo trên trình duyệt sẽ đăng xuất CLI, còn điện thoại và ứng dụng Zalo trên máy tính thì dùng song song được. Xem thêm [Đăng nhập & Đăng xuất](Đăng-Nhập-&-Đăng-Xuất).

## `account status`

```bash
zalo-agent account status          # Gói zBusiness và hạn mức, gói zCloud, dung lượng và ngày hết hạn
zalo-agent account status --json   # Báo cáo đầy đủ, cho chương trình đọc
```

`limits` (engine 4.4.0) cho biết Zalo cho phép tài khoản này những gì: thời gian thu hồi, các mức tự xóa, tin nhắn nhanh, khảo sát, chuyển tiếp, file, ảnh gốc, ghim, lời mời và các con số của gói zBusiness. Mỗi mục là `{value, source}`: `zalo` là con số Zalo cấp cho chính tài khoản, `default` là con số mặc định khi thông tin đăng nhập không có, còn `null` nghĩa là tùy theo gói chưa biết được. Các lệnh kiểm tra theo đúng những con số này trước khi gửi.

- **zBusiness:** gói gắn trên hồ sơ (tên, ngày hết hạn, số ngày còn lại, đã hết hạn hay chưa) và hạn mức của gói đó, đọc từ chính bảng của server.
- **zCloud:** gói (`free`, `paid`, `grace` — 30 ngày sau khi hết hạn, trước khi dữ liệu bị xóa —, `after-grace`, hoặc `unknown`), với gói trả phí thì thêm thông tin đăng ký (hạng, số tháng, tự gia hạn, các mốc ngày), dung lượng đã dùng và còn trống so với hạn mức, chia theo từng dịch vụ, những gì đang được sao lưu, và chỉ mục zCloud trên máy này chứa bao nhiêu so với số server đếm được.
- **Máy này** (`storage` trong `--json`): dung lượng cơ sở dữ liệu, media và hàng đợi webhook, hạn mức của tài khoản và trạng thái của nó (`ok`, `warn`, `over`, ngày sẽ dọn), và các quy tắc lưu giữ. Cùng số liệu với [`db usage`](Cơ-Sở-Dữ-Liệu#db-usage-và-db-purge); hạn mức được giải thích ở [Chính sách & Hạn mức](Chính-Sách-&-Hạn-Mức).
- Phần nào đọc lỗi thì được nêu tên trong `problems` và chỉ mất đúng phần đó. Khóa xem cloud, email của bản sao lưu khóa, id và giá của gói đăng ký không bao giờ được in ra. Lệnh không ghi gì.
- Cùng báo cáo đó là read `account-status`: `zalo-agent read run account-status`, hoặc MCP tool `zalo_read` với `name: "account-status"` (xem [Đọc & Ghi](Đọc-&-Ghi)).

## Mã hóa khi lưu trữ (`account security`, engine 3.0.0)

Thông tin đăng nhập, danh tính thiết bị, cơ sở dữ liệu tin nhắn, hàng đợi webhook và media đã tải được niêm phong dưới một keyring riêng của tài khoản (`accounts/<ownId>/keyring.json`), bản thân keyring được một key provider của máy bảo vệ. Những gì được niêm phong, các provider và lưu ý khi nâng cấp nằm ở [Bảo mật](Bảo-Mật). Các lệnh dưới đây chăm sóc nó; mọi lệnh trừ `status` đều từ chối khi daemon `listen` / `mcp start` đang giữ tài khoản.

| Lệnh | Tác dụng |
|------|----------|
| `account security status [ownerId] [--all]` | Keyring (phiên bản, ngày tháng, id khóa), provider và các tùy chọn không bí mật của nó, lớp dkey (đã cấu hình / đang hoạt động), từng file bí mật là `sealed` / `plaintext` / `absent` / `damaged`, cơ sở dữ liệu và hàng đợi webhook là `encrypted` / `plaintext` / `locked` / `unreadable` / `absent`, và số đếm media (`sealed`, `plaintext`, `unreadable`, `staleKey`). Không bao giờ in vật liệu khóa. Mặc định là tài khoản đang dùng; `--all` cho mọi tài khoản |
| `account security migrate [ownerId] [--all]` | Niêm phong mọi file bí mật còn ở dạng văn bản thuần, mã hóa `zalo.db` và `webhook-outbox.db` còn ở dạng văn bản thuần (chép, mã hóa, kiểm tra, tráo vào; bản cũ bị ghi đè và xóa), niêm phong mọi file media còn ở dạng văn bản thuần, và áp dụng thiết lập lớp dkey. Lệnh đầu tiên mở cache cũng tự làm điều này; lệnh này làm trước, hoặc cho các tài khoản ít dùng. Chạy lại nhiều lần vẫn an toàn |
| `account security rekey [ownerId]` | Master key, boot key và data key mới: niêm phong lại mọi file, mã hóa lại cơ sở dữ liệu và hàng đợi tại chỗ, bọc lại khóa của từng file media trong header của nó (không mã hóa lại media), chuyển row MAC sang khóa mới. Khóa cũ được giữ ở trạng thái `retired` tới khi xong hết, nên rekey bị ngắt thì chạy lại là xong. `--json` có thêm `databases` và `media` |
| `account security provider <name> [ownerId] [--scope CurrentUser\|LocalMachine] [--backend aws\|gcp\|azure\|vault] [--key <id>] [--with-key auto\|host\|tpm2\|host+tpm2] [--passphrase-file <path>]` | Bọc lại master key của keyring cho provider khác (`dpapi`, `keychain`, `secret-service`, `systemd-creds`, `kms`, `passphrase`, `env`) cho tài khoản được nêu, hoặc mọi tài khoản có keyring, và đặt nó làm mặc định cho tài khoản mới trong `storage.json`. Tùy chọn đi kèm một tài khoản cụ thể (`--key` của một tenant) được ghi dưới `accounts.<ownId>` trong `storage.json` và không đụng tới mặc định. Không đụng tới các file đã niêm phong |

```bash
zalo-agent account security status --all
zalo-agent account security migrate --all                     # sau khi nâng cấp từ 2.5.x (sao lưu home 2.5.9 trước)
zalo-agent account security provider passphrase --passphrase-file /root/new-passphrase   # trước khi chuyển sang máy khác
zalo-agent account security provider kms <ownId> --backend aws --key <tenant-key-arn>     # mỗi tenant một khóa
```

> [!WARNING]
> Niêm phong là một chiều: không có lệnh nào đưa về văn bản thuần, và 2.x không đọc được file đã niêm phong. Hãy sao lưu home 2.5.9 trước lệnh 3.0 đầu tiên, và luôn giữ `keyring.json` trong mọi bản sao lưu cùng `credentials/` và `zalo.db` — thiếu nó thì không mở được cái nào. Xem [Bảo mật](Bảo-Mật#nâng-cấp-từ-25x-điều-gì-xảy-ra-với-file-của-bạn).

## Ví dụ

```bash
zalo-agent account list
#   ★  <ownId-A>  Shop A   http://user:***@proxy:8080
#      <ownId-B>  Shop B   http://user:***@proxy2:8080

# Chuyển tài khoản mặc định trong accounts.json
zalo-agent account switch <ACCOUNT_ID>

# Hoặc ghim một tài khoản cụ thể cho từng lệnh / daemon mà không đổi accounts.json
zalo-agent --account <ACCOUNT_ID> msg send <THREAD_ID> "Xin chào!"
ZALO_ACCOUNT=<ACCOUNT_ID> zalo-agent listen

# Chuyển một phiên đăng nhập sang máy khác (file này chính là phiên đăng nhập)
zalo-agent account export <ACCOUNT_ID> -o creds.json --yes
```
