# Bảo Mật

Từ engine 3.0.0, mọi file chứa bí mật hoặc nội dung tin nhắn đều **được mã hóa trên đĩa**: thông tin đăng nhập đã lưu, cơ sở dữ liệu tin nhắn, hàng đợi webhook và media đã tải về. Trang này nói rõ cái gì được mã hóa, khóa được giữ thế nào, nên dùng nhà cung cấp khóa (key provider) nào ở đâu, làm sao để media, hội thoại ẩn và việc phê duyệt không lọt tới agent, cách sao lưu và chuyển một bản cài sang máy khác, và phải làm gì khi bị lộ. Các lệnh nằm ở [Tài khoản](Tài-Khoản#mã-hóa-khi-lưu-trữ-account-security-engine-300) (`account security …`) và [Cơ sở dữ liệu](Cơ-Sở-Dữ-Liệu) (`db …`); vận hành server xem [Cài đặt VPS](Cài-Đặt-VPS).

> [!WARNING]
> **Nâng cấp từ 2.5.x: hãy sao lưu trước, thay đổi này là một chiều.** Dừng mọi tiến trình 2.x dùng chung thư mục home (dịch vụ `zalo-mcp`, tác vụ `sync-media` theo lịch, bot đọc `zalo.db`) và **chép nguyên thư mục `~/.zalo-agent-cli`** trước khi lệnh 3.0 đầu tiên chạy. Lệnh đó niêm phong (seal) thông tin đăng nhập và mã hóa `zalo.db` của từng tài khoản ngay tại chỗ; không giữ lại bản văn bản thuần nào và không có đường quay về dạng văn bản thuần, nên bản chép bạn tạo là cách duy nhất để quay lại 2.x. Không bao giờ chạy 2.x và 3.0 trên cùng một home, kể cả chỉ đọc; bản cài thử nghiệm hãy dùng `--config-dir` riêng. Tiến trình 2.x khởi động sau đó sẽ lỗi khi đăng nhập (credentials đã niêm phong) và khi mở cơ sở dữ liệu (`file is not a database`). Trên server Linux không có keyring desktop, hãy đặt key provider **trước khi** nâng cấp (xem [Chọn key provider](#chọn-key-provider)).

## Tóm tắt

- **Niêm phong khi lưu trữ** (engine 3.0.0): thông tin đăng nhập, danh tính thiết bị, phiên khôi phục từ điện thoại, bản chép lời tin nhắn thoại, cơ sở dữ liệu tin nhắn (`zalo.db`, SQLCipher), hàng đợi webhook, media đã tải, các file chính sách runtime và hash mật khẩu người phê duyệt. Mỗi tài khoản một keyring, được bọc bởi một key provider của máy. File bị chép sang máy khác hoặc sang người dùng khác là vô dụng.
- **Đóng khi lỗi (fail closed):** thiếu provider, sai khóa hay file bị sửa thì lệnh dừng và báo lý do; không bao giờ lùi về dạng văn bản thuần.
- **Phát hiện chỉnh sửa:** mỗi dòng tin nhắn trong cache mang một MAC; `db verify` kiểm tra tất cả.
- **Media không tự rời khỏi máy ở dạng giải mã:** `zalo_view_media` / `msg media` trao nó dạng inline, dạng link ngắn hạn hoặc bản sao riêng tư ngắn hạn.
- **PIN và phê duyệt không bao giờ đi qua agent:** PIN hội thoại ẩn và việc phê duyệt `confirmMode: "human"` được nhập trên một trang dùng một lần của server.
- **Quản trị là riêng:** admin API của chính sách runtime dùng credential riêng; token của agent luôn bị từ chối ở đó.
- **HTTP server thực tế cần token:** khởi động không có token thì nó cảnh báo và phục vụ bất kỳ ai tới được port. Đưa token qua `ZALO_MCP_AUTH_TOKEN` hoặc file env, không bao giờ đặt trên dòng lệnh, nơi `ps` nhìn thấy.

## Những gì được niêm phong (engine 3.0.0)

| File | Chứa | Khóa |
|---|---|---|
| `credentials/cred_<ownId>.json` | thông tin đăng nhập đã lưu: cookie, imei, user agent (đọc được là chiếm được tài khoản) | boot |
| `accounts/<ownId>/trusted-device.json` | khóa riêng và bí mật liên kết của thiết bị mà CLI trở thành khi đăng nhập QR chính thức | boot |
| `accounts/<ownId>/sync/open-sessions.json` | id phiên của điện thoại trong một lần khôi phục lịch sử | data |
| `accounts/<ownId>/voice-text.json` | văn bản của tin nhắn thoại đã chép lời | data |
| `accounts/<ownId>/hidden-threads.json`, `approver-secret.json` | id các hội thoại ẩn (không có PIN); hash scrypt có salt của mật khẩu người phê duyệt | boot |
| `accounts/<ownId>/policy.json`, `users/<userId>.json`, `tenants/<tenantId>.json` | [chính sách runtime](Chính-Sách-&-Hạn-Mức) | boot |
| `accounts/<ownId>/zalo.db` (+ `-wal`) | tin nhắn, hội thoại, danh bạ, chỉ mục tìm kiếm | SQLCipher v4, một khóa con của data key |
| `accounts/<ownId>/webhook-outbox.db` | sự kiện webhook đang chờ gửi hoặc bị bên nhận từ chối (có nội dung tin nhắn) | SQLCipher v4, khóa con riêng |
| `accounts/<ownId>/media/…` (và `--media-dir`, `ZALO_MEDIA_DIR`, `media.downloadDir`), `_conversations.json` | ảnh, tin thoại, video, file đã tải | khóa riêng từng file, bọc dưới khóa con media |

- **File nhỏ** là một container niêm phong (AES-256-GCM, header được xác thực cùng bản mã), nên sửa một byte, hay chép đè file của tài khoản khác hoặc loại file khác, đều không mở được.
- **Cơ sở dữ liệu tin nhắn** là SQLCipher v4 (AES-256 kèm HMAC cho từng trang) với `secure_delete` bật, nên dòng bị xóa được ghi đè. `sqlite3`, `better-sqlite3`, DB Browser for SQLite và mọi bot mở file trực tiếp giờ đều nhận `file is not a database`: hãy đọc qua MCP tool, `msg history` / `msg search --json`, hoặc [`db query`](Cơ-Sở-Dữ-Liệu). Bảng tạm và thao tác sắp xếp nằm trong bộ nhớ, nên không có trang giải mã nào rơi ra file tạm.
- **Media đã tải** là container AES-256-GCM chia khúc (khúc 64 KiB dưới một khóa ngẫu nhiên riêng cho từng file, header gắn vào mọi khúc). Tên file không đổi, đọc được bất kỳ đoạn byte nào mà không phải giải mã phần còn lại, và thư mục media nằm ngoài thư mục tài khoản sẽ không đọc được nữa khi tài khoản bị xóa (crypto-shred). Trình xem ảnh của hệ điều hành và script không mở được các file này nữa: hãy dùng `zalo_view_media` hoặc `msg media`.
- **Không niêm phong:** `daemon.log` (ở mức `debug` có nội dung tin nhắn: giữ mức `info`), `mcp-config.json` và file `accounts/<ownId>.env` của fleet (cấu hình do người vận hành viết: giữ bí mật trong systemd credentials hoặc trình quản lý bí mật), `daemon-channel.json` (token loopback tạo lại mỗi lần khởi động, quyền 0600), các bộ đếm và mốc thời gian (`kicked.json`, `hidden-pin-lockout.json`, …), và `~/.zalo-agent/oa-credentials.json` của Official Account (API riêng, quyền 0600).

### Phát hiện chỉnh sửa: row MAC

Mỗi dòng tin nhắn trong cache mang một HMAC (16 byte) của id, hội thoại, người gửi, thời gian, loại, nội dung, dữ liệu thô và trạng thái, ký bằng khóa `row-mac` của tài khoản (không bao giờ được xuất ra), và được trigger SQL duy trì cho mọi tiến trình ghi. Người có khóa cơ sở dữ liệu (một bản sao lưu đã khôi phục, một công cụ SQLCipher) đọc được các dòng nhưng không thể thêm hay sửa tin nhắn mà không bị lộ.

- Các thao tác tác động lên một tin nhắn trong cache (trích dẫn, chuyển tiếp, xóa, thu hồi, thả cảm xúc, ghim, `msg media` / `zalo_view_media`) từ chối dòng không khớp: `failed its integrity check`. `"rowMac": {"verifyOnRead": "off"}` trong `storage.json` tắt bước kiểm tra này (mặc định `actions`).
- `zalo-agent db verify` kiểm tra mọi dòng (khoảng 7 giây cho 400.000 tin nhắn) và thoát với mã 1 nếu có phát hiện. Các lệnh đọc hàng loạt (lịch sử, tìm kiếm) không kiểm tra.
- Các dòng đã cache trước 3.0.0 được gắn MAC một lần, bởi lệnh đầu tiên mở cache (khoảng 50.000 dòng mỗi giây). Mỗi tin nhắn ghi thêm tốn khoảng 20 µs.

## Cách sắp xếp khóa

```
key provider (DPAPI / keychain / Secret Service / systemd-creds / KMS / passphrase / env)
  └─ master key                       accounts/<ownId>/keyring.json
       ├─ boot key                    thứ mà đăng nhập cần: thông tin đăng nhập, danh tính thiết bị
       └─ data key                    mọi thứ còn lại (khóa con cho database, outbox, media, row-mac)
            └─ lớp dkey (tùy chọn)    bọc thêm dưới khóa sinh từ dkey của lần đăng nhập
```

- **Mỗi tài khoản một keyring**, trong thư mục của tài khoản. `account remove` và `logout --purge` xóa nó, nên mọi bản niêm phong còn sót trong bản sao lưu hay ảnh đĩa đều thành rác.
- **Khóa chỉ được lưu ở dạng đã bọc.** `account security status` hiện id khóa và ngày tháng, không bao giờ hiện vật liệu khóa.
- **Chi phí:** provider chạy một lần cho mỗi tiến trình, mỗi tài khoản (mở bọc DPAPI mất khoảng 0,4 giây); các file sau chỉ tốn micro giây. Daemon trả chi phí này một lần lúc khởi động.

## Chọn key provider

Mặc định được chọn theo nền tảng. Đổi trong `<config-dir>/storage.json` (hoặc `ZALO_STORAGE_PROVIDER`), rồi chạy `account security provider <name>` để chuyển các keyring đang có. File `storage.json` mẫu nằm trong [`docs/config-samples/storage/`](https://github.com/ardennguyen/zalo-agent-cli/tree/main/docs/config-samples/storage) của engine (`windows.json`, `windows-service.json`, `macos.json`, `linux-server.json`, `linux-vps-passphrase.json`, `saas-kms.json`).

| Nơi chạy | Provider | Ghi chú |
|---|---|---|
| Windows desktop | `dpapi` (mặc định, CurrentUser) | Gắn với người dùng Windows và với máy |
| Dịch vụ Windows | `dpapi`, CurrentUser, dưới một tài khoản dịch vụ riêng | Đăng nhập (hoặc chạy `account security provider dpapi`) **dưới chính tài khoản đó**, nếu không dịch vụ không mở được thứ người dùng khác đã niêm phong. Chỉ dùng `--scope LocalMachine` khi nhiều danh tính phải dùng chung file |
| macOS | `keychain` (mặc định) | Một khóa ngẫu nhiên trong login keychain; lần đầu có thể hỏi cho phép truy cập |
| Linux desktop | `secret-service` (mặc định khi có session bus và `secret-tool`) | GNOME Keyring / KWallet |
| **Linux VPS (khuyến nghị)** | `passphrase` | scrypt từ một passphrase. systemd trao nó cho dịch vụ: `fleet generate --provider passphrase` ghi drop-in `credentials.conf` với `LoadCredentialEncrypted=zalo-storage-passphrase:/etc/zalo-mcp/storage-passphrase.cred`, và provider đọc nó từ `$CREDENTIALS_DIRECTORY` mà không cần cấu hình gì. Chạy được với `User=zalo` trên systemd 250 trở lên. **Mang đi được:** giữ passphrase trong trình quản lý mật khẩu là bản sao lưu mở được trên máy mới. Xem [Cài đặt VPS](Cài-Đặt-VPS) |
| Linux server chạy root, hoặc systemd 256+ | `systemd-creds` | Host key và/hoặc TPM2 (`"systemdCreds": {"withKey": "tpm2"}`). Với `User=<svc>` trên systemd 255 (Ubuntu 24.04) thì không dùng được (chỉ root dùng được host key); cần `"user": true` và systemd 256. Gắn với máy |
| Cloud, SaaS | `kms` | AWS KMS, Google Cloud KMS, Azure Key Vault, HashiCorp Vault transit, qua danh tính của máy. Cài SDK cạnh CLI (`@aws-sdk/client-kms`, `@google-cloud/kms`, hoặc `@azure/identity @azure/keyvault-keys`; Vault không cần). Mỗi tenant một khóa; vô hiệu hóa khóa là crypto-shred. Xem [Giới hạn đã biết](#giới-hạn-đã-biết) |
| Trường hợp khác | `env` | Khóa (32 byte ngẫu nhiên, base64) trong `ZALO_STORAGE_KEY`. Chỉ khi đặt rõ ràng, và mỗi lần khởi động đều cảnh báo: khóa chỉ an toàn bằng môi trường chứa nó |

Server Linux không có keyring desktop và chưa cấu hình provider sẽ **từ chối** và nêu tên các lựa chọn trên: không bao giờ lùi về lưu văn bản thuần.

`storage.json` (không chứa bí mật):

```json
{
  "provider": "kms",
  "kms": { "backend": "aws", "key": "arn:aws:kms:<region>:<account>:key/<id>", "region": "<region>" },
  "dkeyLayer": false,
  "rowMac": { "verifyOnRead": "actions" },
  "accounts": { "<ownId>": { "dkeyLayer": true, "kms": { "key": "arn:aws:kms:<region>:<account>:key/<tenant-key>" } } }
}
```

- **Mỗi tenant một khóa:** phần provider dưới `accounts.<ownId>` là thiết lập riêng của tài khoản đó. Nó thắng cấp cao nhất và biến môi trường, và mọi tiến trình đều đọc nó (daemon, `za`, các unit purge và backup). `account security provider kms <ownId> --key <id>` ghi vào đó và không đụng tới mặc định. Keyring cũng ghi lại khóa KMS đang bọc nó và luôn được mở bằng chính khóa đó, nên đổi mặc định không bao giờ khóa mất một tài khoản.
- **Biến môi trường** (thắng cấp cao nhất của file; phần `accounts.<ownId>` thắng chúng): `ZALO_STORAGE_PROVIDER`, `ZALO_STORAGE_DKEY_LAYER` (`1`/`0`), `ZALO_DPAPI_SCOPE`, `ZALO_SYSTEMD_CREDS_WITH_KEY`, `ZALO_KMS_BACKEND`, `ZALO_KMS_KEY`, `ZALO_STORAGE_PASSPHRASE_FILE`, `ZALO_STORAGE_KEY` (chỉ provider env); với Vault: `VAULT_ADDR`, `VAULT_TOKEN` (hoặc `"kms": {"tokenFile": …}`), `VAULT_NAMESPACE`.

### Lớp dkey (tùy chọn, mặc định tắt)

Với `"dkeyLayer": true` (hoặc `ZALO_STORAGE_DKEY_LAYER=1`), data key của tài khoản được bọc thêm dưới một khóa sinh từ `dkey` mà Zalo trả về ở mỗi lần đăng nhập (giống cách ứng dụng Zalo bảo vệ cơ sở dữ liệu của mình). Khi đó một ổ đĩa bị chép, kể cả kèm bí mật của provider, cũng không đọc được gì nếu không đăng nhập Zalo. Cái giá: dữ liệu cục bộ chỉ mở được sau khi đăng nhập, nên lệnh chạy một lần đọc cache sẽ đăng nhập trước, và báo dữ liệu đang khóa khi không tới được Zalo. Thông tin đăng nhập và danh tính thiết bị vẫn chỉ nằm dưới boot key (chúng phải mở được trước khi đăng nhập). dkey là hằng số của tài khoản do Zalo giữ: đăng xuất một thiết bị không làm nó đổi. Thiết lập có hiệu lực ở lần đăng nhập sau hoặc khi chạy `account security migrate`.

## Nâng cấp từ 2.5.x: điều gì xảy ra với file của bạn

- **File đã lưu:** lệnh 3.0 đầu tiên đọc một file văn bản thuần sẽ niêm phong nó (ghi bản niêm phong, đọc lại kiểm tra, rồi đổi tên đè lên bản cũ); mỗi lần đăng nhập niêm phong phần còn lại của tài khoản.
- **Cơ sở dữ liệu tin nhắn:** lệnh 3.0 đầu tiên mở cache sẽ mã hóa `zalo.db` của 2.x tại chỗ, một lần: một bản sao được mã hóa và kiểm tra (integrity check, số dòng của mọi bảng), tráo vào, và chỉ sau đó bản văn bản thuần mới bị ghi đè và xóa. Khoảng 1 giây cho mỗi 20 MB, cần dung lượng trống khoảng 1,1 lần cơ sở dữ liệu, và từ chối khi tiến trình khác đang giữ tài khoản (`daemon.lock`) hoặc, trên Windows, đang mở file. Nếu bị sập giữa chừng, lần mở sau sẽ làm nốt hoặc hoàn tác.
- **Hàng đợi webhook:** hàng đợi rỗng được tạo lại ở dạng mã hóa; hàng đợi còn tồn được chép, mã hóa và kiểm tra, nên không mất sự kiện nào đang chờ.
- **Media:** mỗi file của 2.x được niêm phong tại chỗ khi được đọc lần đầu, khi chạy `account security migrate`, hoặc chạy nền bởi `listen` / `mcp start` đang chạy (theo từng lô nhỏ, nhường lại vòng lặp sự kiện, nên socket không bao giờ bị nghẽn). Khoảng 40 MB/giây. Trong thư mục media dùng chung cho nhiều tài khoản, chỉ những file mà tin nhắn của tài khoản này trỏ tới mới được niêm phong dưới khóa của nó.
- **Không có đường lùi:** 2.x không đọc được kết quả. Cách duy nhất để quay lại là bản chép bạn tạo trước khi nâng cấp (xem cảnh báo ở đầu trang).
- Để làm hết trước, hoặc cho các tài khoản ít dùng: `zalo-agent account security migrate --all`. `account security status` cho biết còn lại gì.

## Các lệnh `account security`

| Lệnh | Tác dụng |
|---|---|
| `account security status [ownerId] [--all]` | Provider, lớp dkey, phiên bản và ngày tháng của keyring, từng file bí mật là `sealed` / `plaintext` / `absent` / `damaged`, database và outbox là `encrypted` / `plaintext` / `locked` / `unreadable` / `absent`, số đếm media (`sealed`, `plaintext`, `unreadable`, `staleKey`). Không bao giờ in vật liệu khóa |
| `account security migrate [ownerId] [--all]` | Niêm phong mọi thứ còn ở dạng văn bản thuần, mã hóa database và outbox, niêm phong media, áp dụng thiết lập dkey. Chạy lại nhiều lần vẫn an toàn |
| `account security rekey [ownerId]` | Tạo khóa mới; niêm phong lại mọi file, mã hóa lại database và outbox tại chỗ, bọc lại khóa của từng file media (không mã hóa lại media), chuyển row MAC sang khóa mới. Khóa cũ được giữ ở trạng thái `retired` cho tới khi xong hết: rekey bị ngắt thì chạy lại là xong |
| `account security provider <name> [ownerId] [--scope …] [--backend …] [--key <id>] [--with-key …] [--passphrase-file <path>]` | Bọc lại khóa cho provider khác và đặt nó làm mặc định; khi nêu tên một tài khoản, tùy chọn của nó (`--key` của một tenant) chỉ giữ cho tài khoản đó |

Mọi lệnh trừ `status` đều từ chối khi daemon `listen` / `mcp start` đang giữ tài khoản. Chi tiết ở [Tài khoản](Tài-Khoản#mã-hóa-khi-lưu-trữ-account-security-engine-300).

## Trao media và link media (engine 3.0.0)

Đọc lại media không bao giờ giải mã cache tại chỗ. `zalo_view_media` và `msg media <msgId>` trao một file theo một trong ba cách (`media.deliver` theo từng loại, hoặc tham số `deliver` của lời gọi):

| Cách trao | Điều xảy ra | Mặc định cho |
|---|---|---|
| `inline` | Byte nằm luôn trong câu trả lời (nội dung ảnh hoặc âm thanh của MCP; base64 với `msg media --deliver inline --json`), không ghi gì ra đĩa. Tối đa `media.inlineMaxBytes` (5 MB) | ảnh, GIF, hình vẽ tay, sticker, tin thoại |
| `link` | `/zalo/media/<token>` trên port của server (hoặc một listener `127.0.0.1` khi chạy stdio), giải mã từng đoạn byte khi gửi; tua video được | video, file |
| `tempfile` | Một bản giải mã trong thư mục riêng (`<config-dir>/tmp/media/`, 0700/0600), xóa sau `media.tempfileTtl` (10 phút), khi thoát hoặc bởi lượt dọn; chỉ cho bên gọi trên cùng máy | — |

`media.allowDeliver` giới hạn những gì một lời gọi được yêu cầu (CRM có thể cấm `tempfile`, vì trong những phút đó nó là văn bản thuần trên đĩa). Media của hội thoại ẩn bị từ chối.

**Ai được tải link** (`media.linkAuth`, `ZALO_MCP_MEDIA_LINK_AUTH[_<ownId>]`):

- `bearer`: request phải kèm thêm `Authorization` của chính server (token của agent hoặc token OAuth).
- `capability`: chỉ cần link, nhưng mỗi link chỉ phục vụ tối đa **3 địa chỉ client trong 15 phút** từ ngoài máy này (`media.capability.maxClients` / `.ttl`).
- `auto` (mặc định): `bearer` khi `publicUrl` là một host khác, ngược lại là `capability`.

Mỗi link sống 10 phút (`media.linkTtl`), chỉ nằm trong bộ nhớ, và **hết hiệu lực khi đăng xuất hoặc bị đá ra, khi hội thoại của nó bị ẩn, khi rekey, khi đổi chính sách link và khi khởi động lại** (`410 Gone`). Mỗi địa chỉ client được 60 request mỗi phút và 10 token lạ mỗi phút, quá thì `429` (`media.linkRateLimit`). Câu trả lời có `no-store`, `nosniff`, `no-referrer` và CSP `default-src 'none'; sandbox`; loại file ngoài danh sách cho phép sẽ được tải về dạng tệp đính kèm. Log truy cập che token. Sau reverse proxy, hãy đặt `trustedProxies` (`ZALO_MCP_TRUSTED_PROXIES`) để giới hạn theo client nhìn thấy client thật, và đừng nén `/zalo/media/` ở proxy.

## Hội thoại ẩn và PIN (engine 3.0.0)

- Hội thoại ẩn bị loại khỏi mọi danh sách, tìm kiếm, lịch sử, output của `listen`, webhook và buffer MCP, và khỏi `db query` / `db export`, trừ khi được mở khóa. MCP server làm theo `hiddenChats` (`exclude` mặc định, `contentless`, `include`).
- **PIN không bao giờ tới agent hay vào log.** CLI hỏi PIN ở một dấu nhắc không hiện ký tự (hoặc đọc `--pin-stdin`; không bao giờ là tham số: `conv hidden-pin 1234` bị từ chối). MCP server đưa ra một **trang nhập bảo mật** dùng một lần (`/zalo/secure/<token>`, dựng từ `publicUrl`) để chủ tài khoản gõ PIN, rồi lời gọi được lặp lại kèm `ticket`; client khai báo elicitation dạng URL thì được gửi thẳng trang đó.
- PIN được kiểm tra trong bộ nhớ với hash của Zalo và không bao giờ được lưu. **Sai PIN 6 lần thì bắt đầu thời gian chờ tăng dần** (`hidden-pin-lockout.json`, chỉ có số đếm và mốc thời gian).
- `allowPinArgument` (`ZALO_MCP_ALLOW_PIN_ARGUMENT`, mặc định `false`) cho phép tool nhận PIN làm tham số: chỉ dành cho client không phải AI, vì tham số nằm lại trong log của client và ngữ cảnh của mô hình.
- `conv hidden-pin-reset` xóa lịch sử của mọi hội thoại ẩn, như Zalo làm trên thiết bị yêu cầu (cần xác nhận).

## Phê duyệt mà agent không tự cho mình được (engine 3.0.0)

Với `confirmMode: "human"`, một thao tác cần xác nhận được một người phê duyệt, không bao giờ bằng `confirm: true` của bên gọi:

- Chạy stdio với elicitation dạng form thì client hỏi người dùng; các trường hợp khác (và luôn luôn qua HTTP) câu trả lời mang một **trang phê duyệt** dùng một lần (`secureUrl`, `ticketExpiresAt` 5 phút, `retryWith.ticket`). Khi đã phê duyệt, chính lời gọi đó kèm `ticket` được thực hiện, một lần (gắn với tài khoản, thao tác và đối tượng của nó).
- **`approval.secret`** (`ZALO_MCP_APPROVAL_SECRET[_<ownId>]`) bắt trang hỏi thêm thứ chỉ người đó có, nên agent mở được link nó chuyển tiếp vẫn không tự phê duyệt được: `password` (mật khẩu người phê duyệt đặt bằng `zalo-agent mcp approver set`, gõ hai lần ở dấu nhắc ẩn hoặc qua `--stdin`, ít nhất 8 ký tự, chỉ lưu hash scrypt có salt; `mcp approver status` / `remove`), `pin` (PIN hội thoại ẩn), `none` (bấm là duyệt: yếu hơn) hoặc `auto` (mặc định: dùng mật khẩu người phê duyệt khi đã đặt và link đi qua agent). Sai 6 lần thì áp dụng thời gian chờ như với PIN.
- **`approval.deliver`** (`ZALO_MCP_APPROVAL_DELIVER[_<ownId>]`) giữ link tránh xa agent: `result` (mặc định), `webhook` (POST tới webhook MCP dưới dạng sự kiện `approval_requested` có chữ ký; kết quả tool chỉ mang một `ticket` để nhận kết quả, không dựng lại được trang từ nó) hoặc `both`. Trang nhập PIN cũng theo thiết lập này.
- `mcp start` cảnh báo một lần khi `confirmMode` là `human` mà link đi tới agent không kèm bí mật nào.

## HTTP server, admin API và link công khai

- **Token:** `mcp start --http` phục vụ `POST /mcp`, `/status`, `/metrics` và `/events/wait` sau `Authorization: Bearer <token>` (hoặc OAuth). Khởi động không có gì thì nó in `WARNING: no --auth token` và phục vụ bất kỳ ai tới được port: luôn đặt token. Đặt nó trong `ZALO_MCP_AUTH_TOKEN` hoặc file env của tài khoản (`fleet generate` ghi một token cho mỗi tài khoản với quyền 600 và không bao giờ in ra), không bao giờ `--auth <token>` trên dòng lệnh, nơi `ps` nhìn thấy. Chỉ `/health` và `/ready` là mở. Server bind `127.0.0.1` trừ khi `--host` nói khác.
- **`publicUrl`** (`--public-url`, `ZALO_MCP_PUBLIC_URL[_<ownId>]`): địa chỉ duy nhất mà mọi link server trao ra được dựng từ đó (trang bảo mật, trang phê duyệt, link media, trang đăng nhập QR). Phải là `https` (`http` chỉ với localhost). Link không bao giờ được dựng từ header `Host` của request.
- **Admin API** (`/zalo/admin/policy…`, `/zalo/admin/usage`, `/zalo/admin/export/…`, `/zalo/admin/accounts…` của fleet controller) dùng **credential riêng**: admin token từ `zalo-agent policy token --rotate` (in ra một lần, chỉ giữ SHA-256, niêm phong), `ZALO_MCP_ADMIN_TOKEN_FILE` / `admin.tokenFile`, hoặc chứng chỉ client (`ZALO_MCP_ADMIN_CLIENT_CA`, mTLS). Token bearer và OAuth của agent luôn bị từ chối ở đó, nên agent không bao giờ tự đổi giới hạn của chính mình. Không có admin credential thì admin API không tồn tại. **Các mẫu proxy và Caddyfile được sinh ra trả `404` cho `/zalo/admin/*`, `/metrics` và `/status`**: hãy gọi admin API qua loopback, SSH tunnel hoặc VPN, hoặc qua một host quản trị riêng. Xem [Chính sách & Hạn mức](Chính-Sách-&-Hạn-Mức) và [Vận hành Fleet & CRM](Vận-Hành-Fleet-&-CRM).
- **Trang đăng nhập QR:** không có `--qr-url` thì nó chỉ lắng nghe trên máy này (từ VPS hãy vào qua SSH tunnel). `--qr-url` bind `0.0.0.0`; trang phục vụ một **token đăng nhập còn hiệu lực**, ai tới được port và quét mã sẽ chiếm phiên: chỉ dùng trên mạng tin cậy, trong vài giây cần thiết. Với `--public-url` nó là link dùng một lần `https://<host>/zalo/qr/<token>` (token 128 bit, `no-store`, CSP chặt, `X-Frame-Options: DENY`). Xem [Đăng nhập & Đăng xuất](Đăng-Nhập-&-Đăng-Xuất).

## Sao lưu, xuất dữ liệu và chuyển bản cài

- **Sao lưu keyring cùng dữ liệu.** Giữ `accounts/<ownId>/keyring.json` trong cùng bản sao lưu với `credentials/` và `zalo.db`: thiếu nó thì không mở được cái nào, và đăng nhập QR lại là đường duy nhất. Thiếu provider (cùng người dùng Windows với DPAPI, cùng máy với systemd-creds, cùng khóa KMS, cùng passphrase) cũng không mở được.
- **`zalo-agent db backup --out <file>`** ghi một bản sao mã hóa đã kiểm tra của cơ sở dữ liệu, an toàn khi daemon đang chạy (`sqlite3 .backup` không còn mở được nó). Bản này giữ cả hội thoại ẩn (nó là ảnh khôi phục). `zalo-backup.timer` của fleet làm việc này hằng đêm cho từng tài khoản. Xem [Cơ sở dữ liệu](Cơ-Sở-Dữ-Liệu).
- **Xuất dữ liệu cho chủ tài khoản.** `db export --out <file>` ghi một bản sao không có hội thoại ẩn (trừ khi `--include-hidden` kèm PIN). `--password` / `--password-stdin` mã hóa nó dưới mật khẩu người dùng chọn (scrypt, rồi AES-256-GCM; mở được ở bất kỳ đâu bằng mật khẩu đó, không cần keyring), `--plaintext --yes` ghi ở dạng đã giải mã (ai đọc được file là đọc được mọi tin nhắn). API xuất dữ liệu của admin cho CRM làm điều tương tự dưới dạng link tải (`encryption: "password"`, hoặc `"plaintext"` kèm `confirm: true`). Mật khẩu không bao giờ được lưu hay ghi log.
- **`account export --yes`** cố ý ghi thông tin đăng nhập ra dạng văn bản thuần như trước: đó là cách chủ động để chuyển một phiên đăng nhập. Hãy coi file đó chính là phiên đăng nhập (quyền 0600). Thiếu `--yes` thì không ghi gì và thoát với mã 2.
- **Chuyển sang máy khác.** Home của 2.x chuyển nguyên trạng được nếu chép trước khi bất kỳ lệnh 3.0 nào chạy trên đó. Home của 3.0 dưới DPAPI, keychain hoặc systemd-creds chỉ mở được ở nơi tạo ra nó: trước hết bọc lại bằng `account security provider passphrase --passphrase-file <file>`, rồi mới chép; dưới passphrase hoặc khóa KMS truy cập được thì chuyển nguyên trạng. Sau đó chạy `account security migrate --all` trên máy mới. Dừng tài khoản trên máy cũ trước và không bao giờ chạy lại nó ở đó: hai bản sao của một phiên đăng nhập sẽ đá nhau ra. Từ Windows 2.5.9 sang VPS từng bước: [MIGRATE.md](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/use-cases/c-vps-few-accounts/MIGRATE.md) của engine.
- **Purge** (hạn mức và thời hạn lưu giữ, `db purge`, `fleet purge`) xóa với `secure_delete` và checkpoint WAL. SSD, hệ thống file copy-on-write, bản sao lưu và snapshot vẫn có thể giữ block cũ: hãy dùng mã hóa ổ đĩa bên dưới.

## Bảo vệ được gì, và không bảo vệ được gì

Mã hóa khi lưu trữ bảo vệ khi bị mất ổ đĩa hoặc ảnh đĩa laptop, lộ bản sao lưu, file bị chép khỏi máy, và trước người dùng khác (không phải admin) trên cùng máy; nó cũng biến "xóa tài khoản" thành "dữ liệu không đọc được ở bất kỳ đâu". Nó **không** bảo vệ khi chính người dùng mà dịch vụ chạy dưới quyền bị chiếm quyền lúc đang chạy: bất cứ thứ gì chạy dưới người dùng đó đều có thể xin khóa từ provider giống như CLI (admin và root cũng vậy). Hãy dùng kèm một tài khoản dịch vụ riêng (không bao giờ root hay Administrator, `UMask=0077`), quyền tối thiểu, mã hóa ổ đĩa, vá lỗi và giám sát.

## Khi bị lộ

1. **Thu hồi thiết bị trên điện thoại** (Zalo → Cài đặt → Tài khoản và bảo mật → thiết bị đã đăng nhập). Việc này chấm dứt phiên đăng nhập ở phía Zalo; không gì trên server làm được điều đó.
2. `zalo-agent logout --purge --yes` (hoặc `account remove --yes`) trên mọi máy từng giữ tài khoản: credentials, dữ liệu và keyring bị xóa.
3. Nếu máy vẫn tiếp tục dùng: đăng nhập QR mới, rồi `account security rekey`, và `account security provider` sang bí mật provider mới nếu bí mật cũ có thể đã lộ (khóa KMS mới, passphrase mới).
4. Đổi phần còn lại: bearer token MCP, admin token (`policy token --rotate`), secret của webhook, token OA.

## Các lớp bảo vệ khác

- Credentials, danh tính thiết bị và file credentials xuất ra được ghi với quyền **0600**; mật khẩu proxy luôn được che trong output, và cấu hình proxy lưu tách khỏi credentials.
- **`logout` đăng xuất thiết bị ở phía Zalo** (engine 3.0.0): lệnh thực hiện các lời gọi mà ứng dụng Zalo gửi khi đăng xuất, rồi thử đăng nhập lại một lần bằng thông tin đã lưu và chỉ báo "đã đăng xuất" khi Zalo từ chối, nên mọi bản sao credentials cũng hết dùng được theo. `logout --keep-session` chỉ hủy khóa phiên của máy này (phiên đăng nhập vẫn còn). Khi credentials có thể đã lộ, hãy dùng `logout` thường hoặc gỡ phiên trên điện thoại.
- Đăng nhập QR chính thức biến CLI thành một thiết bị đồng hành tin cậy (`trusted-device.json`, là bí mật). `logout` giữ nó để lần đăng nhập sau giữ nguyên mã thiết bị (điện thoại vẫn hiện một mục mới và đăng xuất mục cũ); `logout --purge` và `account remove` xóa nó.
- Mọi lần `logout` đều xóa credentials đã lưu; `logout --purge` / `account remove` xóa thêm thư mục dữ liệu và keyring của tài khoản. Tất cả đều từ chối, không thay đổi gì, khi daemon `listen` / `mcp` đang giữ tài khoản.
- Sổ đăng ký tài khoản, credentials và `mcp-config.json` được ghi nguyên tử dưới khóa; sổ đăng ký không đọc được là lỗi không thay đổi gì, không bao giờ bị coi là "không có tài khoản" (engine 2.5.6+).
- Webhook được ký (HMAC-SHA256); chữ ký webhook OA (`sha256(app_id + body + timestamp + OA secret key)`, theo tài liệu của Zalo) được so sánh thời gian hằng định, body giới hạn 1 MB.
- `daemon.log` ở mức `debug` chứa địa chỉ bên gọi và nội dung tin nhắn; mức `info` mặc định không ghi chúng.

## Cấu trúc lưu trữ

```
~/.zalo-agent-cli/
├── accounts.json               # Sổ đăng ký tài khoản
├── storage.json                # Key provider, lớp dkey, rowMac (không có bí mật)
├── mcp-config.json             # Cấu hình MCP server (tùy chọn)
├── policy-audit.log            # Thay đổi chính sách runtime (khóa và rev, không có giá trị)
├── admin/admin-token.json      # Hash của admin token (niêm phong)
├── users/ · tenants/           # Chính sách runtime theo user / tenant (niêm phong)
├── credentials/
│   └── cred_<ownId>.json       # Thông tin đăng nhập (niêm phong, 0600)
├── accounts/
│   └── <ownId>/
│       ├── keyring.json        # Khóa của tài khoản, bọc bởi provider — hãy sao lưu
│       ├── zalo.db             # Cache tin nhắn (SQLCipher)
│       ├── webhook-outbox.db   # Hàng đợi webhook (SQLCipher)
│       ├── media/<threadId>/   # Media đã tải (niêm phong)
│       ├── policy.json         # Chính sách runtime (niêm phong)
│       ├── trusted-device.json # Danh tính thiết bị đồng hành (niêm phong, 0600)
│       ├── sync/               # Phiên khôi phục (niêm phong), tài nguyên giao thức
│       ├── exports/            # File xuất của admin API cho tới khi được tải hoặc hết hạn
│       ├── kicked.json         # Do daemon để lại khi thoát vì bị đá ra
│       ├── daemon.lock         # Được giữ khi daemon listen/mcp đang chạy
│       └── daemon-channel.json # Endpoint loopback + token (0600) khi daemon chạy
├── tmp/media/                  # Bản giải mã ngắn hạn (0700)
└── qr.png                      # Mã QR tạo gần nhất
```

Mỗi nhánh có thể dời đi bằng `--config-dir`, `--credentials-dir`, `--data-dir`, `--media-dir` và `--oa-dir` (hoặc biến `ZALO_*_DIR` tương ứng); thư mục media nằm ngoài thư mục tài khoản vẫn được niêm phong dưới khóa của tài khoản. Credentials của Official Account nằm ở `~/.zalo-agent/oa-credentials.json` (không có `-cli`); không lệnh purge nào của tài khoản cá nhân đụng tới nó.

## Giới hạn đã biết

- Các backend cloud của provider `kms` (AWS KMS, Google Cloud KMS, Azure Key Vault, Vault transit) được bộ kiểm thử offline kiểm với các dịch vụ thay thế; hãy thử khóa KMS của bạn trên một tài khoản thử nghiệm trước khi dựa vào nó.
