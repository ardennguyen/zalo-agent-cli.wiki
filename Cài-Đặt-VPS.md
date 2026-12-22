# Cài Đặt VPS / Không Màn Hình

Trang này đi theo mẫu triển khai VPS của engine ([`c-vps-few-accounts`](https://github.com/ardennguyen/zalo-agent-cli/tree/main/docs/config-samples/use-cases/c-vps-few-accounts)) và [`docs/deployment.vi.md`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/deployment.vi.md): một VPS Ubuntu, một user dịch vụ, mỗi tài khoản Zalo một unit systemd, một tên miền với mỗi tài khoản một tiền tố đường dẫn. Với backend CRM, host SaaS hay rất nhiều tài khoản, xem [Vận hành Fleet & CRM](Vận-Hành-Fleet-&-CRM). Dùng server MCP sau khi cài (tools, cursor, xác nhận): [MCP Server](MCP-Server-(VN)).

> [!IMPORTANT]
> **Điều cần biết về Zalo: mỗi tài khoản chỉ có một phiên đăng nhập web.** Zalo chỉ giữ **một** phiên đăng nhập web cho mỗi tài khoản, và server **chính là** phiên đó. Nếu ai đó đăng nhập cùng tài khoản vào **Zalo trên trình duyệt**, Zalo sẽ đăng xuất server: daemon vẫn chạy nhưng ở trạng thái `signed_out`, từ chối mọi yêu cầu, và tài khoản phải đăng nhập QR lại. **Điện thoại** và **ứng dụng Zalo trên máy tính** là các phiên riêng, chạy song song với server được, nên hãy dùng hai thứ đó, đừng dùng Zalo trên trình duyệt. Mỗi lần đăng nhập QR cũng thêm một thiết bị vào danh sách trên điện thoại và đăng xuất phiên web cũ hơn: đó là chuyện bình thường, không phải lỗi.

## Chọn cách triển khai

| Bạn chạy | Mẫu | Ở đâu |
|---|---|---|
| Claude Desktop / Claude Code trên máy của mình, stdio | a | [Cấu hình](Cấu-Hình) |
| MCP server HTTP trên máy bàn hoặc mạng LAN (Windows service, launchd agent) | b | [Cấu hình](Cấu-Hình) |
| **Một VPS Linux, một quản trị viên, vài tài khoản** | **c** | **trang này** |
| Tài khoản làm backend cho CRM (webhook, duyệt qua webhook, admin API, bộ điều khiển fleet) | d | [Vận hành Fleet & CRM](Vận-Hành-Fleet-&-CRM) |
| Host SaaS với mỗi tenant một khóa KMS | e | [Vận hành Fleet & CRM](Vận-Hành-Fleet-&-CRM) |

Mỗi mẫu có một bộ file đầy đủ, đã được kiểm thử, kèm README tiếng Anh và tiếng Việt trong [`docs/config-samples/use-cases/`](https://github.com/ardennguyen/zalo-agent-cli/tree/main/docs/config-samples/use-cases).

## Trước khi nâng cấp bản cài 2.5.x (engine 3.0.0)

> [!CAUTION]
> **Hãy sao lưu thư mục home 2.5.9 trước, và dừng mọi tiến trình 2.x đang dùng nó.** Lệnh 3.0 đầu tiên sẽ niêm phong (seal) thông tin đăng nhập đã lưu và mã hóa tại chỗ `zalo.db`, hàng đợi webhook và media của từng tài khoản. **Niêm phong là một chiều**: không thể hạ cấp, và một tiến trình 2.x khởi động lại sau đó sẽ lỗi khi đăng nhập (thông tin đăng nhập đã bị niêm phong) và khi mở cơ sở dữ liệu (`file is not a database`). Đừng chạy 2.x và 3.0 trên cùng một home, kể cả chỉ đọc; bản cài thử thì cho nó `--config-dir` riêng. Trên server Linux không có keyring desktop, hãy đặt key provider (bên dưới) **trước** lệnh 3.0 đầu tiên, nếu không mọi lệnh cần thông tin đăng nhập đã lưu sẽ dừng và báo lý do. Xem [Bảo mật](Bảo-Mật) và [Cơ sở dữ liệu](Cơ-Sở-Dữ-Liệu).

## Bố cục

```
internet ──443──> Caddy ──/a/<id>/*──> 127.0.0.1:3901  zalo-mcp@<ownId-1>  ─┐
                    │                  127.0.0.1:3902  zalo-mcp@<ownId-2>  ─┼─ mỗi tài khoản một socket Zalo
                    └─ /zalo/admin/*, /metrics, /status: 404                  │
quản trị ──ssh──> `za ...` (CLI chạy dưới user dịch vụ, cùng home, cùng passphrase) ┘
timer: zalo-fleet-check (5 phút) · zalo-mcp-purge (mỗi giờ) · zalo-backup (hằng đêm)
```

- **Một tên miền, mỗi tài khoản một tiền tố đường dẫn:** client của một tài khoản gọi `https://zalo.example.com/a/<ownId>/mcp` (và `/a/<ownId>/events/wait`). Caddy bỏ tiền tố đi; `ZALO_MCP_PUBLIC_URL=https://zalo.example.com/a/<ownId>` của từng tài khoản khiến mọi link server phát ra (trang nhập PIN và trang duyệt dùng một lần, link media) quay về đúng khối của nó.
- **Mỗi tài khoản một instance systemd**, `zalo-mcp@<ownId>`, cổng và **token nằm trong `/etc/zalo-mcp/accounts/<ownId>.env`**, không bao giờ trên dòng lệnh (`ps` chỉ thấy `mcp start --account <ownId>`).
- Mọi thứ daemon ghi ra nằm dưới `/home/zalo/.zalo-agent-cli` (`ReadWritePaths` duy nhất của unit). Đường dẫn của máy (`ZALO_DATA_DIR`, `ZALO_MEDIA_DIR`) đặt trong `.env` của thư mục đó (`home.env`), file mà cả unit **lẫn** mọi lệnh chạy tay đều đọc; `common.env` chứa thiết lập chung cho mọi unit (địa chỉ bind, log, jitter, proxy tin cậy, `ZALO_CONNECT_SLOTS`).
- **`za`** chạy CLI dưới user dịch vụ giống hệt cách unit chạy (cùng home, cùng `common.env`, cùng passphrase, qua `systemd-run`). Trên server, mọi bước CLI đều chạy bằng `za ...`; lệnh chạy bằng root hay bằng user của bạn sẽ mở một thư mục cấu hình khác và không thấy tài khoản nào.
- Dừng, khởi động, khởi động lại một tài khoản bằng `systemctl` hoặc `za fleet stop|start|restart` (lệnh này gọi `systemctl` khi tài khoản có unit). **Không bao giờ chạy `zalo-agent mcp start` bên cạnh một unit**: hai bản sao của cùng một phiên đăng nhập sẽ đá nhau ra.

## Từng bước

Chạy bằng user quản trị qua SSH. `<ver>` là đúng phiên bản engine bạn triển khai (ghim phiên bản; không dùng `@latest` trên server).

1. **Máy chủ.** Ubuntu 24.04, Node 26 (LTS), `sudo apt install caddy polkitd`, rồi user dịch vụ và engine:
   ```bash
   sudo adduser --system --group --home /home/zalo zalo
   sudo npm install -g @ardennguyen/zalo-agent-cli@<ver>
   command -v zalo-agent          # /usr/bin/zalo-agent; nếu khác, truyền --bin cho fleet generate
   ```
2. **Tường lửa.** Chỉ mở SSH, 80 và 443 (file mẫu `ufw.sh`). Cổng của engine và cổng QR chỉ nghe trên `127.0.0.1`.
3. **`za` và các file trong home** (`.env`, `storage.json` với `"provider": "passphrase"`, `mcp-config.json`) lấy từ thư mục mẫu, quyền 600, thuộc `zalo`.
4. **Passphrase lưu trữ** (xem [Key provider](#key-provider-passphrase-lưu-trữ)):
   ```bash
   openssl rand -base64 32                       # cất vào trình quản lý mật khẩu
   sudo install -d -m 755 /etc/zalo-mcp
   sudo -v && systemd-ask-password -n "Storage passphrase:" \
     | sudo systemd-creds encrypt --with-key=host --name=zalo-storage-passphrase - /etc/zalo-mcp/storage-passphrase.cred
   sudo chmod 600 /etc/zalo-mcp/storage-passphrase.cred
   ```
5. **Tài khoản.** Chuyển từ máy khác sang ([bên dưới](#chuyển-từ-home-259-trên-windows)) hoặc đăng nhập mỗi tài khoản một lần ([Đăng nhập trên máy không màn hình](#đăng-nhập-trên-máy-không-màn-hình)):
   ```bash
   za login
   za account list
   za account security status --all              # mọi file đã niêm phong bằng passphrase
   ```
6. **Sinh file fleet** cho các tài khoản máy này chạy, rồi cài theo đúng thứ tự lệnh in ra:
   ```bash
   za fleet generate --out /tmp/fleet --base-port 3901 --domain zalo.example.com
   ```
   Xem [`fleet generate` ghi ra những gì](#fleet-generate-ghi-ra-những-gì). Sau đó `sudo rm -r /tmp/fleet`.
7. **Khởi động.**
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now zalo-mcp@<ownId-1> zalo-mcp@<ownId-2>
   sudo systemctl enable --now zalo-mcp-purge.timer zalo-fleet-check.timer zalo-backup.timer
   journalctl -u zalo-mcp@<ownId-1> -f
   ```
8. **Client.** Token của mỗi tài khoản là `ZALO_MCP_AUTH_TOKEN` trong file env của nó (`sudo grep TOKEN /etc/zalo-mcp/accounts/<ownId>.env`). Một mục cho Claude Code:
   ```json
   { "mcpServers": { "zalo-main": { "type": "http", "url": "https://zalo.example.com/a/<ownId>/mcp",
       "headers": { "Authorization": "Bearer ${ZALO_MCP_TOKEN}" } } } }
   ```
9. **Admin token** (chỉ khi có bảng điều khiển gọi admin API): `za policy token --rotate`, và giữ token ngoài VPS. Admin API chỉ trả lời trên loopback (`ssh -L 3901:127.0.0.1:3901 admin@your-vps`, rồi `http://127.0.0.1:3901/zalo/admin/...`): Caddyfile được sinh ra trả **404 cho `/zalo/admin/*`, `/metrics` và `/status`**. Xem [Chính sách & Hạn mức](Chính-Sách-&-Hạn-Mức).

**Kiểm tra:**

```bash
curl -s https://zalo.example.com/a/<ownId>/health                                              # {"status":"ok",...}
curl -s -o /dev/null -w '%{http_code}\n' https://zalo.example.com/a/<ownId>/ready               # 200 (cả khi đang tạm ngắt)
curl -s -o /dev/null -w '%{http_code}\n' -X POST https://zalo.example.com/a/<ownId>/mcp        # 401 khi thiếu token
curl -s -o /dev/null -w '%{http_code}\n' https://zalo.example.com/a/<ownId>/zalo/admin/policy  # 404 từ internet
za fleet status                                                                                # ok hoặc idle
systemctl list-timers 'zalo-*'                                                                 # ba timer
```

## `fleet generate` ghi ra những gì

`za fleet generate --out <dir> [accounts...]` (các tùy chọn ở [Vận hành Fleet & CRM](Vận-Hành-Fleet-&-CRM#fleet-generate)) ghi ra các file sau và in các bước cài kèm đường dẫn đã dùng (`--json`: `install`):

| File | Cài vào | Là gì |
|---|---|---|
| `zalo-mcp@.service` | `/etc/systemd/system/` | mỗi tài khoản một daemon; `RestartPreventExitStatus=3 4`, `ReadWritePaths` = thư mục cấu hình (cộng thư mục dữ liệu hoặc media nếu đặt bằng `--data-dir` / `--media-dir`), `MemoryMax=600M` |
| `credentials.conf` | `zalo-mcp@.service.d/`, `zalo-mcp-purge.service.d/`, `zalo-backup.service.d/` | `LoadCredentialEncrypted=zalo-storage-passphrase:/etc/zalo-mcp/storage-passphrase.cred` (chỉ với provider passphrase) |
| `zalo-mcp-purge.service` / `.timer` | `/etc/systemd/system/` | `fleet purge --yes` mỗi giờ vào một phút ngẫu nhiên, `Persistent=true`: dọn theo hạn mức và thời hạn lưu cho các tài khoản đang dừng |
| `zalo-fleet-check.service` / `.timer` | `/etc/systemd/system/` | `fleet status --check` mỗi 5 phút; thêm `OnFailure=` để được báo |
| `zalo-backup.service` / `.timer` | `/etc/systemd/system/` | hằng đêm lúc 03:00: `db backup` và `keyring.json` của từng tài khoản, rồi thư mục cấu hình trừ cơ sở dữ liệu, media và file lúc chạy; giữ 14 ngày trong `/var/backups/zalo` |
| `common.env` | `/etc/zalo-mcp/` (600) | `ZALO_MCP_HOST=127.0.0.1`, `ZALO_MCP_CONFIRM_MODE=agent`, `ZALO_FLEET_SUPERVISOR=systemd`, `ZALO_LOG_LEVEL=info`, `ZALO_START_JITTER=30`, `ZALO_CONNECT_SLOTS=16`, và với `--domain` thì `ZALO_MCP_TRUSTED_PROXIES=127.0.0.1` |
| `accounts/<ownId>.env` | `/etc/zalo-mcp/accounts/` (600) | cổng, một **token mới** (giữ nguyên khi chạy lại; `--rotate-tokens` để đổi), và với `--domain` thì `ZALO_MCP_PUBLIC_URL=https://<domain>/a/<ownId>` |
| `home.env` | `/home/zalo/.zalo-agent-cli/.env` (600) | đường dẫn của máy, được mọi lệnh chạy dưới `zalo` đọc |
| `storage.json` | `/home/zalo/.zalo-agent-cli/` (600) | key provider (`--provider`); gộp vào file bạn đã có |
| `za` | `/usr/local/bin/` (755) | CLI chạy dưới user dịch vụ |
| `zalo-fleet-polkit.rules` | `/etc/polkit-1/rules.d/50-zalo-fleet.rules` | cho `zalo` khởi động, dừng, khởi động lại `zalo-mcp@*` và không gì khác |
| `zalo-policy-audit.logrotate` | `/etc/logrotate.d/zalo-policy-audit` | xoay vòng `policy-audit.log` hằng tuần |
| `Caddyfile` (với `--domain`) | `/etc/caddy/Caddyfile` | TLS, `/a/<ownId>/` cho từng tài khoản, `/zalo/qr/*` tới cổng QR, admin và metrics trả 404, không nén link media, timeout đọc 310 s cho `/events/wait` |
| `fleet.json` | thư mục cấu hình | bảng cổng: mỗi cổng gán một lần và không bao giờ đổi |

Token được tạo với quyền 600 và không bao giờ in ra. File mẫu `journald.conf.d/zalo.conf` (giới hạn journal 500 MB, một tháng) không được sinh: chép nó từ thư mục mẫu.

## Key provider: passphrase lưu trữ

Mọi dữ liệu lưu trên đĩa được niêm phong bằng một khóa riêng cho từng tài khoản, và khóa đó được bọc bởi một **key provider** ([Bảo mật](Bảo-Mật)). VPS không có keyring desktop, và server không bao giờ lùi về lưu dạng rõ, nên hãy chọn provider trước lệnh 3.0 đầu tiên:

- **`passphrase` (khuyến nghị cho VPS, mặc định của `fleet generate`).** Passphrase nằm trong trình quản lý mật khẩu của bạn, còn trên VPS chỉ tồn tại dưới dạng `/etc/zalo-mcp/storage-passphrase.cred`, do root mã hóa bằng khóa của máy. Mỗi lần khởi động, systemd giải mã nó vào `$CREDENTIALS_DIRECTORY`, nơi provider tự tìm thấy mà không cần thiết lập gì. Bản sao lưu mở được trên máy mới với đúng passphrase đó.
- **Vì sao không dùng provider `systemd-creds`:** provider đó cần chính user dịch vụ giải mã; trên systemd 255 (bản Ubuntu 24.04 đi kèm), chỉ root giải mã được bằng khóa của máy (`systemd-creds --user` có từ bản 256). Qua `LoadCredentialEncrypted=`, systemd (root) làm việc giải mã, nên chạy được với `User=zalo` từ systemd 250.
- **`kms`** (mỗi tenant một khóa KMS trên cloud, qua instance role): mẫu e, xem [Vận hành Fleet & CRM](Vận-Hành-Fleet-&-CRM#các-bộ-cấu-hình-mẫu).
- `fleet generate --provider passphrase|systemd-creds|kms|none` nối sẵn provider bạn chọn.

## Đăng nhập trên máy không màn hình

**Đường hầm SSH (khuyến nghị).** Trang QR chỉ nghe trên chính VPS (`127.0.0.1`):

```bash
ssh -L 18927:127.0.0.1:18927 admin@your-vps     # trên máy của bạn, giữ mở
za login                                         # trên VPS
# QR available at: http://localhost:18927/qr (this machine only)
```

Mở `http://localhost:18927/qr` và quét bằng **Zalo app > Quét mã QR**. Tài khoản có thiết bị tin cậy sẽ được hỏi thêm mã QR thứ hai sau lần quét đầu; trang tự chuyển sang mã đó. Sau đó trang báo đăng nhập thành công hay không; mã hết hạn được thay bằng nút **Lấy mã mới** (hoặc Enter trong terminal). Xem [Đăng nhập & Đăng xuất](Đăng-Nhập-&-Đăng-Xuất).

**Link công khai dùng một lần.** `za login --public-url https://zalo.example.com` in ra `https://zalo.example.com/zalo/qr/<token>`: token 128 bit, chỉ sống khi mã đang hiển thị. Caddyfile được sinh chuyển `/zalo/qr/*` tới cổng QR (18927 nếu không có `--qr-port`). Đường hầm vẫn là cách an toàn hơn.

**`--qr-url`** mở trang ra mạng dưới dạng `http://<ip-công-khai>:<cổng>/qr` (chỉ khi đó mới tra IP; thử các cổng 18927, 8080, 3000, 9000). Mã QR là token đăng nhập: ai mở được trang trước khi mã hết hạn đều đăng nhập được vào tài khoản. Nên tránh.

Sau khi đăng nhập QR, `login` đọc ô **"đồng bộ tin nhắn về thiết bị này"** trên điện thoại và, nếu ô được đánh dấu, khôi phục lịch sử ngay mà không cần chạm thêm (`--no-sync` chỉ báo cáo; `--sync-days <n>` giới hạn số ngày). Đăng nhập lại một tài khoản đã lưu trên máy này thì giữ nguyên device id, nên hàng đợi offline của Zalo cho nó vẫn còn; thiết bị mới thì bắt đầu với hàng đợi trống và được báo nên chạy `sync --from <ngày>` nào. Chi tiết: [Đăng nhập & Đăng xuất](Đăng-Nhập-&-Đăng-Xuất) và [Bộ nhớ đệm & Đồng bộ](Bộ-Nhớ-Đệm-&-Đồng-Bộ).

**Thông tin đăng nhập từ máy khác.** `zalo-agent account export --output ./creds.json --yes` (có bảo vệ: nó ghi ra phiên đăng nhập dạng rõ; thiếu `--yes` thì thoát mã 2), chép sang, `za login --credentials /path/creds.json`, rồi xóa file. Cách này chỉ chuyển phiên đăng nhập, **không chuyển lịch sử**: muốn giữ lịch sử và media thì chép cả home ([bên dưới](#chuyển-từ-home-259-trên-windows)).

## Hiện diện trên server (engine 3.0)

`mcp start --http` và `listen --daemon` mặc định chạy **theo nhu cầu (on-demand)**: socket Zalo chỉ được giữ khi có thứ cần đến nó (một lời gọi tool, một lượt chờ, một lease của CRM, một yêu cầu CLI chuyển qua daemon, `presence wake`) và tạm ngắt sau 5 phút rảnh. Tin đến trong lúc tạm ngắt được lấy lại từ hàng đợi offline của Zalo ở lần kết nối sau, webhook và lượt chờ nhận chúng lúc đó, kèm cờ `catchUp: true`. **Muốn webhook thời gian thực thì đặt `presence.mode: "always-on"`** cho tài khoản đó (`mcp-config.json` `accounts.<ownId>.presence`, `ZALO_PRESENCE_MODE_<ownId>`, hoặc chính sách lúc chạy). Tài khoản đang tạm ngắt hiện là `idle` trong `fleet status` (không bao giờ là `down`), và `/ready` vẫn trả 200.

`ZALO_CONNECT_SLOTS=16` (trong `common.env`) giới hạn số daemon trên máy được đánh thức cùng lúc (mỗi daemon giữ một suất cho tới lần bắt kịp đầu tiên, tối đa 60 s; `ZALO_CONNECT_SLOT_WAIT`, mặc định 120 s). `ZALO_START_JITTER=30` và `ZALO_LOGIN_SLOTS` rải các lần đăng nhập lúc khởi động. Còn lại: [Hiện diện](Hiện-Diện).

## Khi daemon ngừng phục vụ

| Chuyện gì xảy ra | Daemon on-demand (mặc định) | Daemon always-on |
|---|---|---|
| Một phiên khác của **cùng thông tin đăng nhập đã lưu** chiếm socket (một bản sao thứ hai của credentials này) | vẫn chạy ở trạng thái **`yielded`**, từ chối yêu cầu với `YIELDED`; đóng phiên kia, rồi `za presence resume --yes` | thoát mã **3** |
| Zalo liên tục từ chối phiên đăng nhập đã lưu (ví dụ tài khoản vừa đăng nhập vào Zalo trên trình duyệt) | vẫn chạy ở trạng thái **`signed_out`**, từ chối yêu cầu với `SIGNED_OUT`; thêm lại tài khoản bằng QR | giống vậy; `ZALO_EXIT_ON_SIGNED_OUT=1` khiến cả hai chế độ thoát mã **4** |
| Zalo bảo trì | chờ cho qua (`maintenance`) | giống vậy |

Unit giữ `RestartPreventExitStatus=3 4`: khởi động lại chỉ đá phiên kia ra lần nữa, hoặc lại bị từ chối, nên unit nằm yên, hiện trong `systemctl --failed`, và timer fleet-check báo lỗi. Đọc `journalctl -u zalo-mcp@<ownId>` trước khi khởi động lại. Mỗi lần đổi trạng thái là một sự kiện `account_state` (webhook, `/status`, `za presence status`).

## Vận hành

- **Sức khỏe:** `za fleet status` (trạng thái `ok`, `idle`, `degraded`, `starting`, `maintenance`, `relogin`, `yielded`, `kicked`, `signed_out`, `down`, `unresponsive`, `stopped`); timer kiểm tra chạy `fleet status --check`, lệnh này báo lỗi cho tài khoản yielded hoặc signed out và nói việc cần làm. `/ready` trả 503 khi đang yielded hoặc signed out. Mẫu scrape và cảnh báo: `docs/config-samples/monitoring/` (cảnh báo `ZaloSocketDown` bỏ qua tài khoản idle).
- **Hết hạn đăng nhập:** một lần đăng nhập QR kéo dài khoảng 90 ngày và Zalo không bao giờ gia hạn. `za fleet status` hiển thị cột `LOGIN ENDS` cho mỗi tài khoản; timer kiểm tra cảnh báo từ khi còn 14 ngày và **báo lỗi từ khi còn 7 ngày** với `log in again by <date>: za --account <id> login, then za fleet restart <id>`, nên tài khoản hiện trong `systemctl --failed` trước một tuần. Các daemon cũng gửi sự kiện webhook `session_expiring` khi còn 14, 7, 3 và 1 ngày, và các rule cảnh báo `ZaloSessionEndingSoon` / `ZaloSessionEndingNow` kích hoạt ở mốc 14 và 3 ngày. Gia hạn qua đường hầm SSH: `ssh -L 18927:127.0.0.1:18927 <vps>`, rồi `za --account <id> login` (giữ nguyên mã thiết bị, nên hàng đợi ngoại tuyến của Zalo vẫn còn).
- **Log:** `journalctl -u 'zalo-mcp@*'`. `ZALO_LOG_LEVEL=info`; không bao giờ `debug` trên server (nó ghi cả nội dung tin nhắn). `ZALO_LOG_FORMAT=json` hợp với công cụ gom log.
- **Sao lưu:** hằng đêm vào `/var/backups/zalo`: `<ownId>-<time>.db` (một `db backup` đã mã hóa), `<ownId>-<time>.keyring.json`, `config-<time>.tgz`; giữ 14 ngày. Hãy chép chúng ra khỏi máy. **Không file nào mở được nếu thiếu passphrase**, và passphrase không nằm trong bản sao lưu. Khôi phục: một VPS mới làm tới bước 4 với **đúng** passphrase cũ, giải nén tar cấu hình vào `/home/zalo`, chép từng `.db` vào `accounts/<ownId>/zalo.db`, rồi làm bước 6.
- **Nâng cấp:** `sudo npm install -g @ardennguyen/zalo-agent-cli@<mới>`, khởi động lại một tài khoản, kiểm tra, rồi tới tài khoản kế (self-heal lấp khoảng thời gian khởi động lại).
- **Thời hạn lưu và hạn mức:** `za --account <ownId> policy set retention.media 180d` (hoặc `retention` trong `storage.json`); daemon và timer dọn dẹp sẽ áp dụng. Xem [Chính sách & Hạn mức](Chính-Sách-&-Hạn-Mức).
- **Bên nhận webhook bị sập cũng không mất gì:** hàng đợi nằm trên đĩa (đã mã hóa) và được gửi lại (`za mcp webhook status`).

## Chuyển từ home 2.5.9 trên Windows

Chép một home **2.5.9** giữ được lịch sử, media và danh tính thiết bị của từng tài khoản (điện thoại vẫn thấy cùng một thiết bị): home 2.5.9 ở dạng rõ, và VPS niêm phong nó bằng passphrase của mình ở lần chạy đầu. Công thức đầy đủ ở [`MIGRATE.vi.md`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/use-cases/c-vps-few-accounts/MIGRATE.vi.md); tóm tắt:

1. Dựng VPS tới bước 4 (không đăng nhập trên đó). **Đừng chạy lệnh 3.0 nào trên Windows trước khi chép**: nó sẽ niêm phong các file bằng DPAPI, thứ không mở được ở máy khác. Nếu Windows đã chạy 3.0, hãy bọc lại khóa bằng đúng passphrase trước: `zalo-agent account security provider passphrase --passphrase-file <file>`.
2. **Dừng mọi thứ trên Windows** (`listen --stop`, `mcp start --stop`, các client Claude, mọi service `zalo-mcp`, các tab Zalo trên trình duyệt) và **sao lưu `%USERPROFILE%\.zalo-agent-cli`**.
3. Chỉ đóng gói `accounts.json`, các file `credentials\cred_<ownId>.json` và thư mục `accounts\<ownId>` của các tài khoản (bỏ `daemon.lock`, `daemon-channel.json`, `qr.png`), mã hóa gói (`7z -p -mhe=on` hoặc `age -p`), rồi chép sang.
4. Trên VPS: giải nén vào `/home/zalo/.zalo-agent-cli`, `chown -R zalo:zalo`, rồi `za account list`, `za account security migrate --all` (khoảng 1 s cho 20 MB; cần đĩa trống khoảng 1,1 lần cơ sở dữ liệu), `za account security status --all`, rồi bước 6.
5. Trên Windows, bỏ các phiên đăng nhập đã lưu **mà không kết thúc chúng**: `zalo-agent logout --no-remote --account <ownId> --yes` (một `logout` thường sẽ kết thúc chính phiên mà VPS đang dùng).

> [!CAUTION]
> Hai bản sao của cùng một phiên đăng nhập không bao giờ được chạy cùng lúc: chúng đá nhau ra. Mỗi tài khoản chỉ chạy ở một nơi. Zalo cũng có thể chặn hỏi một phiên đăng nhập chuyển từ mạng gia đình sang datacenter: nếu tài khoản thành `signed_out`, chạy `za login` lại trên VPS; lịch sử vẫn còn.

## Không có systemd: pm2

```bash
npm install -g pm2
pm2 start "zalo-agent listen --account <ownId> --webhook https://crm.example.com/hooks/zalo --no-self" --name zalo-listener --stop-exit-codes 3 4
pm2 startup && pm2 save
```

`listen` chạy foreground (thứ pm2 chạy) luôn ở chế độ always-on: nó in ra stdout. Với MCP server dưới pm2, giữ token trong file env (`zalo-agent --env-file /path/server.env mcp start --account <ownId>`, trong đó có `ZALO_MCP_HTTP_PORT` và `ZALO_MCP_AUTH_TOKEN`), không bao giờ `--auth <token>` trên dòng lệnh. `--stop-exit-codes 3 4` tương ứng với `RestartPreventExitStatus` của unit.

## Khôi phục lịch sử trên máy không màn hình

[`za sync`](Bộ-Nhớ-Đệm-&-Đồng-Bộ) nạp vào `zalo.db` các tin nhắn có từ trước khi server chạy. Khôi phục qua điện thoại cần chạm xác nhận trên điện thoại, trừ khi ô đồng bộ đã được đánh dấu lúc đăng nhập; hãy chạy khi chủ điện thoại đang chờ lời nhắc. **Cứ để daemon chạy**: `sync` thực hiện các giai đoạn trên chính socket của daemon, nên tin nhắn trực tiếp vẫn tiếp tục được ghi lại.

```bash
za sync --from 2026-09-01
```

> [!WARNING]
> **Đừng** dừng daemon quanh một lần sync. Thời gian dừng mở ra một khoảng trống mới, đúng thứ mà sync định lấp.

## Listener webhook của OA

```bash
pm2 start "zalo-agent oa listen -p 3000 -s <OA_SECRET>" --name zalo-oa
```

Webhook OA cần URL HTTPS trên tên miền đã xác minh: đặt reverse proxy phía trước. **Access token OA hết hạn sau khoảng 25 giờ.** Lời gọi đến sau thời điểm đó tự làm mới token một lần bằng refresh token đã lưu; listener không gọi API nào thì giữ cặp token luôn mới bằng cron (`0 */12 * * * zalo-agent oa refresh --oa-id default`). Xem [Official Account](Official-Account-(VN)).

## Cổng

| Cổng | Dùng cho | Mở ra ngoài |
|------|---------|---------|
| 443, 80 | Caddy | có |
| 3901, 3902, … (`fleet ports`; mặc định bắt đầu từ 3900) | mỗi tài khoản một MCP server HTTP | không, `127.0.0.1` sau Caddy |
| 3899 | bộ điều khiển fleet (`fleet serve`) | không, loopback hoặc một admin host |
| 18927 (hoặc `--qr-port`; với `--qr-url` 18927 / 8080 / 3000 / 9000) | trang đăng nhập QR | không: đường hầm SSH, hoặc `/zalo/qr/*` qua Caddy |
| 3456 | callback OAuth của OA | khi `oa login` đang chạy |
| 3000 | listener webhook OA (mặc định) | sau proxy |

Xem thêm: [Cấu hình](Cấu-Hình), [Bảo mật](Bảo-Mật), [Hiện diện](Hiện-Diện), [Vận hành Fleet & CRM](Vận-Hành-Fleet-&-CRM), [Đa tài khoản & Proxy](Đa-Tài-Khoản-&-Proxy).
