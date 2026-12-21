# Vận Hành Fleet & CRM

Một tài khoản Zalo là một daemon (`mcp start` hoặc `listen`) với cổng, token và khóa riêng, nên một trăm tài khoản là một trăm daemon. Các lệnh `fleet` làm thay những việc bạn sẽ phải tự viết script: bảng cổng, một bảng trạng thái chung, khởi động và khởi động lại theo lô, việc dọn dẹp cho timer, các file cho trình giám sát, và **bộ điều khiển fleet** giúp CRM thêm, khởi động, dừng và gỡ tài khoản. Trang này cũng nói về những gì CRM dùng trên server của từng tài khoản: webhook, duyệt qua webhook, lease hiện diện và API "xuất dữ liệu của tôi".

`fleet` không cần phiên Zalo: nó đọc file và hỏi từng daemon qua kênh loopback. Trên VPS hãy chạy dưới user dịch vụ (`za fleet ...`, xem [Cài đặt VPS](Cài-Đặt-VPS)); trên máy fleet mà không có sổ tài khoản, `fleet status` sẽ báo điều đó.

> [!IMPORTANT]
> **Zalo chỉ giữ một phiên đăng nhập web cho mỗi tài khoản.** Mỗi tài khoản ở đây chính là phiên đó: khách hàng đăng nhập cùng tài khoản vào **Zalo trên trình duyệt** sẽ khiến server bị đăng xuất (`account_state: signed_out`, yêu cầu bị từ chối với `SIGNED_OUT`; thêm lại bằng QR qua bộ điều khiển). Điện thoại và ứng dụng Zalo trên máy tính chạy song song với server được. Hãy dặn người dùng: điện thoại hoặc ứng dụng máy tính, đừng dùng trình duyệt. Mỗi lần đăng nhập QR thêm một thiết bị vào danh sách trên điện thoại và đăng xuất phiên web cũ hơn: đó là chuyện bình thường.

## Danh sách lệnh

| Lệnh | Mô tả |
|---------|-------------|
| `fleet ports [--base <port>]` | Xem cổng daemon của từng tài khoản, gán cổng cho tài khoản chưa có. Lưu trong `fleet.json` ở thư mục cấu hình: mỗi cổng gán một lần và không bao giờ đổi. `--base` là cổng đầu của bảng mới (mặc định 3900), bị bỏ qua khi cổng đã được gán |
| `fleet status [accounts...] [--check] [--down-for <seconds>]` | Một bảng cho mọi tài khoản: daemon, socket, sự kiện gần nhất, hàng đợi webhook, khoảng trống, bộ nhớ và một [trạng thái](#các-trạng-thái-của-fleet-status). `--check` thoát mã 1 trừ khi mọi tài khoản đều `ok`, `idle` hoặc `degraded` và phiên đăng nhập đã lưu còn hơn 7 ngày (cho timer hay cron). `--down-for` là thời gian socket được phép rớt trước khi tính là `down` (mặc định 180) |
| `fleet start [accounts...] [--listen] [--batch <n>] [--stagger <seconds>] [--env-dir <dir>] [--dry-run] [--take-back]` | `--take-back` (chỉ tài khoản được nêu tên; engine 3.11.0) xóa lần bị đá của tài khoản trước, để daemon đăng nhập lại: tài khoản bị đá, nhường hoặc bị đăng xuất khi daemon chạy lần trước nếu không sẽ khởi động mà không có kết nối Zalo nào, các Zalo Bot của nó trả lời bằng một thông báo. Khởi động các daemon chưa chạy, theo lô xáo trộn (mặc định 5) với khoảng nghỉ giữa các lô (mặc định 15 s). `--listen` khởi động daemon `listen` (chỉ webhook, không cổng HTTP) thay vì MCP server. `--env-dir` nạp `<dir>/<ownId>.env` vào từng daemon **được spawn** (token, cổng, webhook); unit systemd tự đọc file của nó |
| `fleet stop [accounts...]` | Dừng daemon của các tài khoản này (tất cả nếu không nêu tên), mỗi daemon tắt êm; tài khoản chạy bằng unit systemd được dừng bằng `systemctl stop` |
| `fleet restart [accounts...] [--unhealthy] [--all] [--down-for <seconds>] [--listen] [--batch <n>] [--stagger <seconds>] [--env-dir <dir>] [--dry-run] [--take-back]` | `--take-back` (chỉ tài khoản được nêu tên; engine 3.11.0) xóa lần bị đá trước, để chúng đăng nhập lại (không có nó, tài khoản bị đá khởi động lại mà không có kết nối Zalo nào; `--unhealthy` không bao giờ chọn tài khoản `kicked`). Dừng và khởi động theo lô. Nêu tên tài khoản, hoặc `--unhealthy` (chỉ `down` hay `unresponsive`: hàng đợi webhook tồn đọng thì để yên, khởi động lại không sửa được bên nhận), hoặc `--all`. `fleet restart` trơn không khởi động lại gì. `--listen` dành cho tài khoản không xác định được loại |
| `fleet purge [accounts...] [--dry-run] [--yes]` | Dọn theo hạn mức và thời hạn lưu ([Chính sách & Hạn mức](Chính-Sách-&-Hạn-Mức)) cho mọi tài khoản **không có daemon đang chạy**, dưới `daemon.lock` của tài khoản; daemon đang chạy thì để yên nếu lần kiểm tra cuối còn trong `retention.purgeEvery` × 2, và được nhờ chạy qua kênh của nó khi bị trễ. **Có bảo vệ**: thiếu `--yes` thì thoát mã 2; `--dry-run` đếm những gì tới hạn. Mỗi lượt ghi `lastPass` vào `quota-state.json` |
| `fleet generate --out <dir> [accounts...] [tùy chọn]` | Ghi các unit và timer systemd, file env có token sinh sẵn, `storage.json` và drop-in credential của key provider, `za`, luật polkit, file logrotate và, với `--domain`, một Caddyfile. [Bên dưới](#fleet-generate) |
| `fleet serve [--http <port>] [--host <addr>] [--env-dir <dir>] [--listen] [--public-url <url>] [--domain <host>]` | **Bộ điều khiển fleet**: một admin API quản lý vòng đời tài khoản cho mỗi host. [Bên dưới](#bộ-điều-khiển-fleet-fleet-serve) |

### Ai chạy daemon: systemd hay spawn (engine 3.0)

`fleet start|stop|restart` hỏi, cho từng tài khoản, xem unit `zalo-mcp@<ownId>` của nó có được nạp và đang chạy, đang khởi động, đang dừng, bị giữ ở trạng thái `failed` hay được enable không. Nếu có, chúng điều khiển **systemd** (`systemctl start|stop|restart`); nếu không, chúng tự spawn hoặc dừng daemon. Daemon khởi động bên cạnh một unit đang chạy sẽ tranh `daemon.lock` với unit, còn tiến trình bị dừng dưới `Restart=always` sẽ quay lại sau 15 s, nên các lệnh không bao giờ làm hai việc đó. `ZALO_FLEET_SUPERVISOR=systemd|spawn` quyết định cho mọi tài khoản (`common.env` được sinh ra đặt `systemd`). `systemctl` bị từ chối là một lỗi (thoát mã 1) kèm dòng `sudo systemctl` cần chạy; `--json` cho biết `supervisor` của từng tài khoản. Luật polkit được sinh cho phép user dịch vụ điều khiển `zalo-mcp@*` và không gì khác.

**Dừng qua fleet controller thì được giữ** (engine 3.16.0). `POST /zalo/admin/accounts/<ownId>/stop` trả `held: true`: cho tới `start` hoặc `restart` của nó, hoặc `fleet start|restart <ownId>` có nêu tên tài khoản, không gì tự khởi động lại nó: không phải sự kiện Zalo Bot (`bots/wake` trả `409 BOT_IDLE`, `reason: "stopped"`), không phải bộ đối chiếu lease, không phải `fleet start` không nêu tên hay `fleet restart --unhealthy|--all`, và không phải unit của nó sau khi khởi động lại máy (daemon thoát mã 6, unit giữ ở trạng thái dừng mà không đánh dấu `failed`; chạy lại `fleet generate` trên máy cài trước 3.16.0). `GET /zalo/admin/accounts` hiện `held`.

### Rải tải

Cả fleet khởi động lại cùng lúc là thời điểm nặng nhất của mỗi daemon (mỗi lần khởi động đều đăng nhập và tải danh sách bạn bè, nhóm). Trong từng daemon:

| Biến | Tác dụng |
|---|---|
| `ZALO_START_JITTER` | chờ ngẫu nhiên 0–N giây trước khi đăng nhập (0–600, mặc định 0; `common.env` được sinh: 30) |
| `ZALO_LOGIN_SLOTS` | tối đa N daemon trên máy đăng nhập cùng lúc (0–64, mặc định 0 = không giới hạn); `ZALO_LOGIN_SLOT_WAIT` (mặc định 900 s) trước khi cứ thế chạy |
| `ZALO_CONNECT_SLOTS` | hiện diện on-demand: tối đa N daemon đánh thức socket đang tạm ngắt cùng lúc (0–64, mặc định 0; mẫu fleet 16); mỗi suất giữ tới lần bắt kịp đầu tiên, tối đa 60 s; `ZALO_CONNECT_SLOT_WAIT` (mặc định 120 s) |

Hàng trăm tài khoản còn cần mỗi tài khoản một proxy; xem [Đa tài khoản & Proxy](Đa-Tài-Khoản-&-Proxy).

### Các trạng thái của `fleet status`

| Trạng thái | Ý nghĩa |
|---|---|
| `ok` | đang phục vụ, không cảnh báo |
| `idle` | socket đang tạm ngắt theo [hiện diện](Hiện-Diện) on-demand và sẽ thức dậy khi cần: không bao giờ là `down` (engine 3.0) |
| `degraded` | socket đang lên nhưng có cảnh báo: hàng đợi webhook tồn đọng, thư chết (dead letter), khoảng trống chưa lấp |
| `starting` | daemon có trả lời; socket chưa lên, hoặc rớt chưa đủ lâu để tính |
| `maintenance` | đang chờ Zalo bảo trì xong (không cần làm gì) |
| `relogin` | Zalo từ chối phiên; đang đăng nhập lại (tạm thời) |
| `yielded` | on-demand: một phiên khác của cùng lần đăng nhập đã lấy socket; daemon vẫn chạy và từ chối yêu cầu cho tới khi `presence resume --yes` (engine 3.0) |
| `kicked` | một phiên khác đã chiếm tài khoản. Daemon đã thoát vì bị đá vẫn hiện `kicked` nhờ file `kicked.json` nó để lại, cho tới khi tài khoản kết nối lại hoặc đăng nhập thành công; `--json` cho biết cách, lúc nào và lý do Zalo đưa ra. Khởi động lại chỉ đá phiên kia ra lần nữa |
| `signed_out` | Zalo liên tục từ chối phiên đăng nhập đã lưu; daemon vẫn chạy và từ chối yêu cầu cho tới khi tài khoản được thêm lại bằng QR (engine 3.0). Khi Zalo từ chối ngay lúc daemon khởi động cũng vậy, cổng vẫn mở (engine 3.16.1; trước đó daemon thoát mã 1 và unit khởi động lại nó liên tục) |
| `locked` | Zalo đã khóa hoặc hạn chế tài khoản (lần đăng nhập nhận mã 210 hoặc 212); daemon vẫn chạy, không kết nối Zalo và từ chối yêu cầu với `ACCOUNT_LOCKED` cho tới khi chủ tài khoản nhờ bộ phận hỗ trợ của Zalo mở khóa rồi thêm lại bằng QR (engine 3.16.2) |
| `down` | socket rớt ít nhất `--down-for` giây |
| `unresponsive` | có daemon giữ khóa nhưng không trả lời trên kênh của nó |
| `stopped` | không có daemon nào chạy cho tài khoản |

`--check` chỉ cho qua `ok`, `idle` và `degraded`, và in một dòng cho mỗi tài khoản không đạt, kèm trạng thái và việc cần làm; khởi động lại không giúp được `yielded` lẫn `signed_out`. Xem [Hiện diện](Hiện-Diện).

**Hết hạn đăng nhập (engine 3.0.0).** Cột `LOGIN ENDS` của bảng cho biết lần đăng nhập QR của mỗi tài khoản còn bao lâu (`45d`, `10d!` từ khi còn 14 ngày, `ended`), và `--json` có `session: {expiresAt, daysLeft, expired}` cho mỗi tài khoản, đọc từ daemon đang chạy hoặc từ dấu mốc mà daemon để lại cho tài khoản đã dừng (không cần khóa). `--check` cũng thất bại khi một tài khoản còn 7 ngày trở xuống hoặc đã hết hạn, kèm một dòng như `<id>: session ends <date> (N day(s) left) - log in again by <date>: za --account <id> login, then za fleet restart <id> (or the fleet controller's QR add)`; còn 8 đến 14 ngày thì in một dòng cảnh báo nhưng không làm kiểm tra thất bại. Vì vậy `zalo-fleet-check.timer` đi kèm sẽ đưa tài khoản vào `systemctl --failed` và gọi hook `OnFailure=` trước một tuần. `GET /zalo/admin/accounts` của controller có cùng đối tượng `session`, và SSE cùng `ZALO_FLEET_WEBHOOK` của nó gửi sự kiện `session_expiring` một lần cho mỗi mốc (còn 14, 7, 3, 1 ngày, rồi khi hết hạn; ghi nhớ trong `<config dir>/fleet-session-notices.json`). Mỗi daemon đang chạy cũng gửi `session_expiring` ở cùng các mốc đó tới webhook, log và buffer MCP của chính nó. Gia hạn bằng lệnh thêm QR của controller (`POST /zalo/admin/accounts/qr {userId}`, tự khởi động lại daemon, `restarted: "relogin"`). Prometheus: `zalo_session_days_left`, với các rule `ZaloSessionEndingSoon` (14 ngày) và `ZaloSessionEndingNow` (3 ngày) trong `docs/config-samples/monitoring/alert-rules.yml`.

**Liên kết gia hạn (engine 3.0.1).** Daemon của chính mỗi tài khoản có thể gia hạn đăng nhập mà không cần controller và không cần khởi động lại. Khi đặt `ZALO_MCP_PUBLIC_URL=https://<host>/a/<ownId>` (như `fleet generate --domain` ghi ra), từ 7 ngày trước khi hết hạn daemon mở một trang đăng nhập QR dùng một lần tại `https://<host>/a/<ownId>/zalo/qr/<token>` (`handle_path /a/<ownId>/*` của Caddy bỏ tiền tố, nên daemon thấy `/zalo/qr/<token>`) và gửi nó trong `session_expiring` của tài khoản đó dưới tên `renewUrl` và `renewExpiresAt`; mỗi ngày một liên kết mới cho đến khi được gia hạn. Hãy để bên nhận webhook chuyển nó cho chủ tài khoản. Họ mở nó, thấy tài khoản được gia hạn và một mã mới, rồi quét bằng **điện thoại của đúng tài khoản đó**: daemon lưu lần đăng nhập mới (giữ mã thiết bị), chuyển sang nó ngay tại chỗ, gửi `session_renewed` và liên kết hết hiệu lực. Lần quét bằng tài khoản khác (ví dụ tài khoản còn lại trên cùng host) bị từ chối và không thay đổi gì. `fleet status` hiện `renewing` ở cột LOGIN ENDS khi có liên kết đang mở, và `--check` chỉ tới nó. Bằng tay: `za --account <id> session renew` in ra một liên kết (`--fresh` để lấy liên kết mới). Thiết lập: `session.renew` `{enabled, daysBefore, linkTtl}` ([Cấu hình](Cấu-Hình)), `ZALO_SESSION_RENEW[_<ownId>]=off`, `ZALO_SESSION_RENEW_DAYS[_<ownId>]`.

## `fleet generate`

```bash
za fleet generate --out /tmp/fleet --base-port 3901 --domain zalo.example.com
```

| Tùy chọn | Mặc định | Tác dụng |
|---|---|---|
| `--out <dir>` | bắt buộc | ghi vào đâu |
| `[accounts...]` | mọi tài khoản | các tài khoản máy này chạy |
| `--base-port <port>` | 3900 | cổng đầu của bảng mới |
| `--user <name>` / `--home <dir>` | `zalo` / `/home/zalo` | user Unix chạy các unit, và home của nó |
| `--bin <path>` | `/usr/bin/zalo-agent` | file chạy của engine |
| `--etc-dir <dir>` | `/etc/zalo-mcp` | file env và credential passphrase đã mã hóa |
| `--backup-dir <dir>` | `/var/backups/zalo` | nơi bản sao lưu hằng đêm được ghi |
| `--provider <name>` | `passphrase` | key provider cần nối: `passphrase` (passphrase qua `LoadCredentialEncrypted=`), `systemd-creds`, `kms` hoặc `none` |
| `--domain <host>` | không | thêm Caddyfile phục vụ mọi tài khoản ở `https://<host>/a/<ownId>/`, `ZALO_MCP_PUBLIC_URL=https://<host>/a/<ownId>` cho từng tài khoản, `ZALO_MCP_TRUSTED_PROXIES=127.0.0.1` trong `common.env`, và `/zalo/qr/*` tới cổng QR |
| `--force` | tắt | ghi đè file đã có (file env của tài khoản giữ token) |
| `--rotate-tokens` | tắt | cấp token mới cho mọi tài khoản |

`--data-dir` / `--media-dir` toàn cục (hoặc `ZALO_DATA_DIR` / `ZALO_MEDIA_DIR`) của lần chạy được ghi vào `home.env` và `ReadWritePaths` của các unit. Chỉ nhận đường dẫn Linux tuyệt đối. Lệnh in các bước cài theo thứ tự (`--json`: `install`). Danh sách file ở [Cài đặt VPS](Cài-Đặt-VPS#fleet-generate-ghi-ra-những-gì). Caddyfile được sinh và mọi mẫu proxy trả **404 cho `/zalo/admin/*`, `/metrics` và `/status`**: hãy gọi admin API qua loopback, đường hầm SSH, VPN, hoặc một admin host riêng.

## Bộ điều khiển fleet (`fleet serve`)

Tài khoản đang dừng thì không có tiến trình, tài khoản mới thì chưa có server, nên server của từng tài khoản không thể quản lý vòng đời. Bộ điều khiển là **một tiến trình cho mỗi host**: nó **không giữ khóa tài khoản và không mở socket Zalo**, điều khiển unit systemd hoặc daemon được spawn, chuyển tiếp tới kênh của daemon đang chạy, và chạy CLI cho việc đăng xuất hay gỡ tài khoản, nên mọi cơ chế bảo vệ của các lệnh đó vẫn áp dụng.

| Tùy chọn / biến | Mặc định | Tác dụng |
|---|---|---|
| `--http <port>` / `ZALO_FLEET_CONTROLLER_PORT` | 3899 | cổng |
| `--host <addr>` | `127.0.0.1` | địa chỉ bind; đặt proxy TLS phía trước nếu CRM ở máy khác |
| `--env-dir <dir>` | không | file env của từng tài khoản: môi trường của daemon được spawn, và nơi việc thêm bằng QR ghi file của tài khoản mới (thư mục phải thuộc user dịch vụ) |
| `--listen` | tắt | daemon được spawn là `listen` thay vì `mcp start --http` |
| `--public-url <url>` / `ZALO_MCP_PUBLIC_URL` | không | địa chỉ CRM gọi tới bộ điều khiển: link của các trang QR |
| `--domain <host>` / `ZALO_FLEET_DOMAIN` | không | host proxy của `fleet generate --domain`: file env của tài khoản thêm bằng QR có `ZALO_MCP_PUBLIC_URL=https://<host>/a/<ownId>` (và `ZALO_MCP_TRUSTED_PROXIES=127.0.0.1` khi môi trường của bộ điều khiển không tin proxy nào; nó cảnh báo lúc khởi động) |
| `ZALO_FLEET_SUPERVISOR` | tự động | `systemd` khi có `/run/systemd/system`, ngược lại `spawn` |
| `ZALO_FLEET_QR_FLOWS` | 4 | số lượt thêm bằng QR cùng lúc (vượt thì 429) |
| `ZALO_FLEET_WEBHOOK`, `ZALO_FLEET_WEBHOOK_SECRET` | không | webhook quản trị: mọi sự kiện `account_state`, `session_expiring` và QR, có chữ ký (`X-Zalo-Signature: sha256=<HMAC>`) |

**Chỉ nhận thông tin xác thực admin.** Mọi route nằm dưới `/zalo/admin` và nhận admin token (`ZALO_MCP_ADMIN_TOKEN_FILE`, hoặc token niêm phong từ `za policy token --rotate`) hoặc chứng chỉ client admin; bearer token của agent bị từ chối, kể cả khi admin token được đặt trùng giá trị. Unit mẫu là `zalo-fleet-controller.service` (kèm drop-in passphrase: thêm bằng QR sẽ niêm phong phiên đăng nhập mới). `GET /health` trả `{"status":"ok","kind":"fleet-controller"}`.

| Route | Làm gì |
|---|---|
| `GET /zalo/admin/accounts` | mọi tài khoản: trạng thái, chế độ hiện diện, user, cổng, pid; `name` và `phone` Zalo của chính tài khoản (`null` khi daemon chưa đọc được) (engine 3.1.1) |
| `POST /zalo/admin/accounts/<ownId>/start` · `stop` · `restart` | điều khiển unit hoặc tiến trình của nó |
| `POST /zalo/admin/accounts/<ownId>/presence/wake` · `park` | chuyển tới daemon (hiện diện on-demand) |
| `POST /zalo/admin/accounts/<ownId>/presence/resume` | chuyển tới daemon: lấy lại tài khoản sau khi **nhường (yield)**, khi người dùng đã đóng phiên kia của cùng phiên đăng nhập |
| `POST /zalo/admin/accounts/<ownId>/logout` | **có bảo vệ**: kết thúc phiên của máy này cho tài khoản và xóa phiên đăng nhập đã lưu (lịch sử vẫn còn) |
| `DELETE /zalo/admin/accounts/<ownId>` | **có bảo vệ**: dừng daemon, `account remove` (credentials, cơ sở dữ liệu, media, khóa: crypto-shred), giải phóng cổng và file env |
| `POST /zalo/admin/accounts/<ownId>/jobs` `{kind, days?, dryRun?, force?, stages?, retryDead?, allHistory?, fromZcloud?}` | bắt đầu một tác vụ bảo trì, chạy như `zalo-agent --account <ownId> …`: `sync` (mọi giai đoạn; bước khôi phục tin nhắn hỏi điện thoại của chủ tài khoản), `sync-quick` (`sync --no-messages`, không hỏi điện thoại), `sync-media` (media còn thiếu) hoặc `purge` (`db purge`; `dryRun` chỉ đếm) (engine 3.2.0), hoặc `cloud-key` (`cloud key setup --confirm`: lấy lại khóa zCloud, trên socket của daemon khi daemon đang chạy; không có tùy chọn, không hỏi điện thoại; engine 3.17.0). **Tùy chọn** (engine 3.17.0): `sync` nhận `force` (`--force`: khôi phục tin nhắn cả khi không thiếu gì) và `stages` (chỉ chạy các giai đoạn đó, trong `messages`, `reactions`, `conv-state`, `boards`, `cloud`, `media`; chỉ hỏi điện thoại khi có `messages`, và `force` cần nó); `sync-media` nhận `retryDead` (`--retry-dead`), `allHistory` (`--all-history`) và `fromZcloud` (`--from-zcloud`). Tùy chọn không hợp với loại tác vụ bị từ chối `400 INVALID_JOB_OPTIONS`; các tùy chọn đã gửi được giữ trong `params` của tác vụ. Mỗi tài khoản một tác vụ (`409 JOB_RUNNING`), tối đa `ZALO_FLEET_JOBS` (2) trên máy (`429 JOBS_BUSY`) |
| `GET /zalo/admin/accounts/<ownId>/jobs` · `/jobs/<jobId>` · `POST .../jobs/<jobId>/cancel` | các tác vụ gần đây của tài khoản với `state`, `exitCode`, `result` (`--json` của lệnh) và phần cuối thông báo lỗi; cancel ngắt tác vụ đang chạy (chạy lại sẽ tiếp tục). Giữ trong bộ nhớ (engine 3.2.0) |
| `GET /zalo/admin/host` | CPU và tải của máy, bộ nhớ và swap, cùng CPU (theo một nhân, kể từ lần gọi trước) và bộ nhớ thường trú của bộ điều khiển và từng daemon, cho console làm mới vài giây một lần (engine 3.2.1) |
| `GET /zalo/admin/events` | Server-Sent Events: `account_state` của mọi tài khoản (hỏi mỗi 5 s; `stopped` cho tài khoản không có tiến trình), `session_expiring` một lần cho mỗi mốc, và sự kiện `job` khi một tác vụ bắt đầu và kết thúc |
| `POST /zalo/admin/accounts/qr` và các route con | [thêm bằng QR](#thêm-tài-khoản-bằng-qr-từ-crm) |
| `/zalo/admin/policy/...`, `GET /zalo/admin/presence/always-on` | chính sách lúc chạy ở cấp host (user, tenant, tài khoản) và giới hạn always-on: [Chính sách & Hạn mức](Chính-Sách-&-Hạn-Mức) |

**Thao tác có bảo vệ cần hai lần gọi.** Lần đầu trả `409` với `confirmationRequired: true`, việc nó sẽ làm, và một `confirmToken` dùng một lần (2 phút); gọi lại kèm header `X-Confirm: <confirmToken>`. Token chỉ dùng được một lần và chỉ cho đúng thao tác và tài khoản đó.

### Thêm tài khoản bằng QR từ CRM

```
POST /zalo/admin/accounts/qr   {"userId": "<crm-user>", "presence": "on-demand", "start": true, "proxy": null}
→ 202 {flowId, pageUrl, eventsUrl, imageUrl, expiresAt}
```

- `pageUrl` là `<publicUrl>/zalo/qr/<token dùng một lần>`: đưa cho người sẽ quét. Proxy chuyển `/zalo/qr/` tới bộ điều khiển.
- `GET /zalo/admin/accounts/qr/<flowId>/events` (SSE): `qr`, `scanned`, `expired`, rồi `done {ownId, port, started, restarted?, publicUrl}` hoặc `failed {reason}`. Chỉ có id: tên hiện trên điện thoại không bao giờ xuất hiện.
- `GET .../accounts/qr/<flowId>/image`: ảnh PNG hiện tại (thông tin xác thực admin, `no-store`). `DELETE .../accounts/qr/<flowId>` hủy; một lượt dù sao cũng kết thúc sau 15 phút.
- Mỗi lượt là một tiến trình con `zalo-agent login --session-only` riêng (đúng lệnh login người dùng chạy, kết thúc ngay khi đã lưu phiên: không mở socket chat, không giữ khóa daemon), mỗi lượt một trang riêng, nên hai lần đăng nhập không bao giờ dùng chung trang. Tài khoản chỉ được khởi động sau khi tiến trình con đó đã thoát (engine 3.4.1: chờ tối đa 10 giây, rồi dừng nó), và daemon của tài khoản sau đó tôn trọng lựa chọn "đồng bộ tin nhắn" trên điện thoại và lấy khóa zCloud khi kết nối.
- **Khi xong**, bộ điều khiển gán cổng, ghi `<env-dir>/<ownId>.env` với token mới (chỉ khi file mới) và địa chỉ công khai, thêm tài khoản vào user, đặt `presence` (giới hạn always-on được áp dụng) và khởi động nếu được yêu cầu. Quét một tài khoản mà daemon đang chạy sẽ đá daemon đó ra; bộ điều khiển chủ động khởi động lại nó và báo `restarted: "relogin"`. Thêm khối `/a/<ownId>/` của tài khoản mới vào Caddyfile và reload Caddy.

## CRM dùng gì trên server của từng tài khoản

MCP server HTTP của từng tài khoản (`zalo-mcp@<ownId>`, sau `https://<host>/a/<ownId>/`) là giao diện của CRM với tài khoản đó:

| Nhu cầu | Cách làm | Thêm |
|---|---|---|
| Đẩy tin nhắn đến | `ZALO_WEBHOOK_URL` và một `ZALO_WEBHOOK_SECRET` **riêng** cho từng tài khoản, trong file env của nó. Xếp hàng trong outbox mã hóa trên đĩa và gửi lại; ký `X-Zalo-Signature: sha256=<HMAC của body gốc>`; kiểm chữ ký trên body gốc, trả 2xx ngay, khử trùng lặp theo `accountId` + `msgId`. Cũng mang `group_gone`, `queue_overflow`, `storage_quota`, `account_state`, `session_expiring` và `approval_requested` | [MCP Server](MCP-Server-(VN)), [Lắng nghe](Lắng-Nghe) |
| Gửi và đọc | JSON-RPC qua `POST /mcp` với bearer token của tài khoản | [MCP Server](MCP-Server-(VN)) |
| Duyệt tách khỏi agent | `ZALO_MCP_APPROVAL_DELIVER=webhook` (`approval.deliver`): link trang duyệt và trang PIN đi tới webhook dưới dạng `approval_requested`, không bao giờ vào kết quả tool | [MCP Server](MCP-Server-(VN)) |
| Giữ socket khi có người đang mở hộp thư | **lease hiện diện**, bên dưới | [Hiện diện](Hiện-Diện) |
| Chính sách, mức dùng, hạn mức | admin API trên cùng server, thông tin xác thực admin | [Chính sách & Hạn mức](Chính-Sách-&-Hạn-Mức) |
| "Xuất dữ liệu của tôi" | API xuất dữ liệu, bên dưới | [Cơ sở dữ liệu](Cơ-Sở-Dữ-Liệu) |

### Lease hiện diện

Với hiện diện on-demand (mặc định của server), CRM giữ tài khoản kết nối trong lúc có người làm việc với nó:

| Lời gọi | Tác dụng |
|---|---|
| `POST /zalo/presence/leases {holder, ttlSec?}` | `201 {leaseId, expiresAt, state}` và đánh thức socket |
| `PUT /zalo/presence/leases/<leaseId> {ttlSec?}` | gia hạn (mỗi TTL/3); `404` khi đã hết hạn: tạo lease mới |
| `DELETE /zalo/presence/leases/<leaseId>` | `204`, trả lease |
| `GET /zalo/presence` | chế độ, trạng thái, số đếm (không bao giờ có holder) |

Sau bearer token agent của tài khoản. `holder` là id mờ của bạn (`[A-Za-z0-9_-]{1,64}`), không bao giờ được ghi log hay trả về. TTL mặc định 90 s, trong khoảng 15–600 s; tối đa 64 lease mỗi tài khoản (`429`); chỉ nằm trong bộ nhớ, nên khởi động lại sẽ mất hết. Tài khoản đang yielded hoặc signed out từ chối lease (`409`, `YIELDED` / `SIGNED_OUT`). Chi tiết: [Hiện diện](Hiện-Diện).

### Xuất dữ liệu của tôi (CRM)

Trên admin API của từng tài khoản (thông tin xác thực riêng, không bao giờ là của agent):

| Route | Làm gì |
|---|---|
| `POST /zalo/admin/export/<ownId>` | bắt đầu một job: `{encryption, password?, confirm?, includeHidden?, grant?, pin?}` → `202` kèm job và header `Location` |
| `GET /zalo/admin/export/<ownId>` | danh sách job |
| `GET /zalo/admin/export/<ownId>/<jobId>` | một job: `state`, `bytes`, `messages`, `hiddenChats`, và khi `ready` thì có `download {url, expiresAt, auth, fileName}` |
| `DELETE /zalo/admin/export/<ownId>/<jobId>` | thu hồi link và xóa file |
| `POST /zalo/admin/export/<ownId>/hidden-access` | link trang an toàn để chủ tài khoản nhập PIN, và grant dùng một lần mà nó mở khóa |

- **Mã hóa chọn theo từng lần xuất:** `"password"` (mật khẩu của người dùng trong body; scrypt và AES-256-GCM, tham số nằm ở đầu file; không bao giờ lưu hay ghi log), hoặc `"plaintext"` kèm `confirm: true` (thiếu nó: `409`, `confirmationRequired`, như `--yes` của CLI).
- **Hội thoại ẩn bị loại ra** trừ khi `includeHidden: true` kèm hoặc một **grant** (`POST .../hidden-access` trả link trang cho chủ tài khoản; chủ tài khoản gõ PIN trên trang của engine, nên PIN không bao giờ tới CRM; grant dùng được một lần, cho một lần xuất, trong 2 phút), hoặc **PIN trong body JSON** qua https hoặc từ chính máy này (bị từ chối qua http thường từ nơi khác, và trong URL), được kiểm một lần với cơ chế khóa tạm của hội thoại ẩn. Hội thoại ẩn trong file được đánh dấu trong `export_hidden_threads`; PIN thì không bao giờ.
- **Giao file** bằng link tải có hạn theo luật của link media (bearer hoặc capability theo `media.linkAuth`, byte range, `no-store`, dạng tệp đính kèm, `media.linkTtl`). File bị xóa khi đã tải trọn, khi link hết hạn hoặc bị thu hồi (đăng xuất, bị đá, đổi khóa, đổi chính sách link, một hội thoại bị ẩn sau khi xuất), khi `DELETE`, và khi server tắt. Mỗi lúc chỉ dựng một bản xuất (`409 BUSY`).
- Cùng loại file từ CLI: `db export --password` / `--password-stdin` ([Cơ sở dữ liệu](Cơ-Sở-Dữ-Liệu)).

## Các bộ cấu hình mẫu

Các bộ cấu hình đầy đủ, đã kiểm thử, trong [`docs/config-samples/use-cases/`](https://github.com/ardennguyen/zalo-agent-cli/tree/main/docs/config-samples/use-cases), mỗi bộ có README tiếng Anh và tiếng Việt. Mọi file dùng chung đều giống hệt từng byte với khối dựng gốc hoặc với đầu ra của `fleet generate`.

| Bộ | Dành cho | Có thêm gì |
|---|---|---|
| [a-desktop-stdio](https://github.com/ardennguyen/zalo-agent-cli/tree/main/docs/config-samples/use-cases/a-desktop-stdio) | một người, Claude Desktop / Claude Code qua stdio trên Windows hoặc macOS | mục cấu hình client, `mcp-config.json` và `storage.json` tùy chọn; không nghe trên mạng; stdio luôn always-on |
| [b-desktop-lan-http](https://github.com/ardennguyen/zalo-agent-cli/tree/main/docs/config-samples/use-cases/b-desktop-lan-http) | mỗi tài khoản một MCP server HTTP trên máy bàn hoặc LAN | file env loopback và LAN, một Windows service (WinSW) và một launchd agent cho macOS |
| [c-vps-few-accounts](https://github.com/ardennguyen/zalo-agent-cli/tree/main/docs/config-samples/use-cases/c-vps-few-accounts) | một VPS, một quản trị viên, vài tài khoản | bộ của `fleet generate`: unit, timer, provider passphrase, `za`, Caddy, ufw, journald; `MIGRATE.md` để chuyển từ home 2.5.9 trên Windows. Xem [Cài đặt VPS](Cài-Đặt-VPS) |
| [d-crm-backend](https://github.com/ardennguyen/zalo-agent-cli/tree/main/docs/config-samples/use-cases/d-crm-backend) | tài khoản làm backend cho CRM | c, cộng webhook riêng từng tài khoản, duyệt qua webhook, admin token, unit bộ điều khiển fleet, một admin host chỉ địa chỉ của CRM gọi được, và client CRM (bộ nhận webhook bằng Node và Python, script gửi tin, script bảng điều khiển chính sách) |
| [e-saas-kms](https://github.com/ardennguyen/zalo-agent-cli/tree/main/docs/config-samples/use-cases/e-saas-kms) | host SaaS, nhiều khách hàng | c với provider `kms`: mỗi tenant một khóa KMS trong `storage.json` (`accounts.<ownId>.kms.key`, đặt bằng `account security provider kms <ownId> --key <id>`), một file chính sách tenant |

## Giới hạn đã biết

- Bộ `e-saas-kms` là bản thiết kế để bắt đầu: hãy kiểm backend KMS với dịch vụ cloud của chính bạn trước khi dựa vào nó.

Xem thêm: [Cài đặt VPS](Cài-Đặt-VPS), [Hiện diện](Hiện-Diện), [Chính sách & Hạn mức](Chính-Sách-&-Hạn-Mức), [Đa tài khoản & Proxy](Đa-Tài-Khoản-&-Proxy), [Bảo mật](Bảo-Mật).
