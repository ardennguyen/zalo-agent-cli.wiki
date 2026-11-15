# Chính sách & Hạn mức

> English: [Policy & Quotas](Policy-&-Quotas). Engine 3.0.0. Mỗi cài đặt còn đặt được trong tệp hay biến môi trường nào: [Cấu hình](Cấu-Hình).

Máy chủ đang chạy đọc các tệp của nó (`mcp-config.json`, `storage.json`) và biến môi trường một lần, lúc khởi động. **Chính sách chạy** (runtime policy) nằm trên các lớp đó và được đọc lại ở mỗi lần gọi tool, nên người vận hành, console hay CRM có thể đổi cách máy chủ hoạt động **ngay khi nó đang chạy**: ai xác nhận thao tác phá hủy, agent thấy gì của chat ẩn, media được trao thế nào, webhook gửi về đâu, hạn mức dung lượng và thời gian lưu giữ, nhóm đã rời sẽ ra sao, và hiện diện theo nhu cầu.

Chính sách do người vận hành đổi, không bao giờ do chính agent mà nó quản: không có MCP tool nào cho nó (`policy` là nhóm lệnh chỉ có trên CLI), và admin API dùng thông tin xác thực riêng, từ chối thông tin của agent.

## Các lớp

Thấp nhất trước; lớp cao hơn thắng theo từng khóa:

| Lớp | Ở đâu |
|---|---|
| mặc định có sẵn | mã nguồn |
| tệp | `mcp-config.json` (cùng khối `accounts.<ownId>` và `<accountDir>/mcp-config.json`), `storage.json` |
| môi trường | `.env`, `--env-file`, `EnvironmentFile=` của systemd |
| **chính sách: tenant** | `<CONFIG_DIR>/tenants/<tenantId>.json`, cho các tài khoản thuộc tenant (nhiều tenant thì áp theo thứ tự id) |
| **chính sách: người dùng** | `<CONFIG_DIR>/users/<userId>.json`, cho các tài khoản người dùng đó sở hữu |
| **chính sách: tài khoản** | `<accountDir>/policy.json` (mặc định `~/.zalo-agent-cli/accounts/<ownId>/policy.json`) |

Mỗi tệp chính sách có dạng `{rev, updatedAt, updatedBy, policy}`, được **niêm phong** bằng khóa khởi động của thư mục chứa nó (mở được mà không cần đăng nhập Zalo; tệp của tenant và người dùng dùng chung `keyring.json` của thư mục mình), và mang một số phiên bản `rev` tăng lên sau mỗi thay đổi.

## Tenant, người dùng và tài khoản

Một triển khai là **tenant > người dùng > tài khoản**, đặt tên bằng các id không mang nghĩa do CRM cấp: chữ cái, chữ số, `-` và `_`, tối đa 64 ký tự, bắt đầu bằng chữ cái hoặc chữ số. Đừng bao giờ dùng tên người hay địa chỉ e-mail làm id.

- Một người dùng thuộc **đúng một tenant** và sở hữu các tài khoản; **mỗi tài khoản có đúng một người dùng sở hữu**. Người khác tiếp cận tài khoản qua CRM.
- Tài khoản của một tenant là tài khoản của các người dùng thuộc nó cộng với danh sách cũ `quota.tenant.accounts`. Hạn mức và giới hạn luôn-kết-nối tính cho chủ sở hữu.
- Lệnh ghi khiến một tài khoản nằm dưới hai người dùng, hoặc dưới hai tenant (qua người dùng hay qua danh sách cũ), bị từ chối với **`409 MEMBERSHIP`**.

## Các khóa chính sách

Mọi khóa chính sách nhận. Tác dụng có hiệu lực từ lần gọi kế tiếp, không cần khởi động lại.

| Khóa | Giá trị | Ghi chú |
|---|---|---|
| `confirmMode` | `agent`, `human`, `off` | ai xác nhận thao tác MCP phá hủy ([MCP Server](MCP-Server-(VN))) |
| `hiddenChats` | `exclude`, `contentless`, `include` | agent thấy gì của chat ẩn; đổi khóa này thu hồi link media vào các chat vừa bị ẩn |
| `allowPinArgument` | `true` / `false` | nhận PIN chat ẩn làm đầu vào của tool (sẽ nằm trong log của client) |
| `approval.secret` | `auto`, `pin`, `password`, `none` | trang duyệt hỏi thêm gì ngoài một cú bấm |
| `approval.deliver` | `result`, `webhook`, `both` | link của trang duyệt hoặc trang PIN được gửi đi đâu |
| `media.deliver` | `inline`, `link`, `tempfile`, hoặc theo loại (`photo=inline,video=link` hay `{"photo": "inline"}`) | `zalo_view_media` trả media theo cách nào |
| `media.inlineMaxBytes` | số nguyên ≥ 1 | media lớn nhất được gửi inline (5 MB) |
| `media.allowDeliver` | danh sách gồm `inline`, `link`, `tempfile` | một lời gọi được phép xin cách nào |
| `media.linkTtl`, `media.tempfileTtl` | thời lượng ≥ 1 giây (`10m`) | |
| `media.linkAuth` | `auto`, `bearer`, `capability` | đổi khóa này thu hồi mọi link media đang mở |
| `media.linkRateLimit` | số nguyên ≥ 1 | số request mỗi phút cho một địa chỉ client |
| `media.capability.maxClients`, `media.capability.ttl` | ≥ 1; thời lượng ≥ 1 giây | đổi khóa này thu hồi mọi link media đang mở |
| `media.autoOpen` | `true` / `false` | |
| `webhook` | một URL `http(s)` | việc gửi chuyển sang nơi nhận mới; sự kiện đang xếp hàng vẫn còn |
| `webhookBatchSize` | 1–100 | |
| `webhookMaxAge` | thời lượng ≥ 1 phút | |
| `quota.account.limit` | số byte, `"2GB"` (1 GB = 1024³), hoặc `"unlimited"` | giới hạn thấp hơn được kiểm tra ngay |
| `quota.tenant.limit`, `quota.tenant.accounts` | một dung lượng; danh sách id tài khoản | **chỉ trong chính sách tenant** |
| `quota.graceDays` | 0–3650 | |
| `quota.warnAt` | một tỉ lệ lớn hơn 0, tối đa 1 | |
| `quota.purgeOrder` | `media-first` | thứ tự duy nhất |
| `quota.minFree` | số byte, `"2GB"`, hoặc `0` để tắt | phần đĩa chừa trống khi tải (engine 3.0.2) |
| `retention.messages`, `retention.media` | `keep` hoặc `<N>d` | |
| `retention.outboxDead` | `<N>d` | |
| `retention.purgeEvery` | thời lượng ≥ 1 phút | |
| `groups.onLeave` | `purge`, `keep` | đọc ở mỗi lần rời nhóm ([bên dưới](#rời-nhóm)) |
| `presence.mode` | `on-demand`, `always-on` | [Hiện diện](Hiện-Diện) |
| `presence.idleTimeout` | thời lượng ≥ 30 giây | |
| `presence.minConnected`, `presence.warmWait` | thời lượng ≥ 1 giây | |
| `presence.maxWakesPerHour` | 1–1000 | |
| `presence.connectOnStart`, `presence.waitHoldsSocket` | `true` / `false` | |
| `presence.catchUpEvery` | `off` hoặc thời lượng ≥ 5 phút | |
| `presence.maxLeases` | 1–1024 | |
| `presence.leaseTtl`, `presence.leaseTtlMax` | thời lượng ≥ 15 giây | |
| `presence.onKick` | `yield`, `exit` | |
| `presence.alwaysOn.maxPerUser` | 0–10000 | **chỉ trong chính sách tenant hoặc người dùng** (mặc định 1) |
| `presence.alwaysOn.maxPerTenant` | 0–1000000 | **chỉ trong chính sách tenant** (mặc định không giới hạn) |

Giá trị được chuẩn hóa (`"BEARER"` lưu thành `"bearer"`). Khóa không có trong bảng bị từ chối vì không biết.

**Giới hạn luôn-kết-nối hạ tài khoản cũ nhất.** Khi một lệnh ghi đẩy người dùng hay tenant vượt giới hạn, hoặc giới hạn bị hạ xuống, tài khoản bật luôn-kết-nối sớm nhất bị đặt về `on-demand` bằng một lệnh ghi cấp tài khoản ký tên `presence-cap`; phản hồi liệt kê nó trong `demoted`, và `policy set` in cảnh báo. Việc kiểm tra chạy dưới một khóa của máy, và chỉ tính các tài khoản trên máy này.

### Các khóa máy chủ đang chạy không nhận

Những khóa này chỉ được đọc khi khởi động, hoặc là bí mật, thứ không bao giờ nằm trong chính sách. Đổi một khóa như vậy bị từ chối với **`restartRequired`** (admin API trả `422`): hãy đặt nó trong `mcp-config.json`, `storage.json` hoặc `.env` rồi khởi động lại.

| Loại | Khóa |
|---|---|
| mạng và danh tính | `httpPort`, `host`, `publicUrl`, `tls`, `oauth`, `trustedProxies`, `admin` |
| bí mật | `webhookSecret` |
| lưu trữ | `media.downloadDir`, `provider`, `dkeyLayer`, `dpapi`, `kms`, `passphrase`, `systemdCreds`, `keychain`, `secretService`, `env` |
| cấu trúc | `accounts` (tệp chính sách vốn đã theo từng tài khoản) |

## Các lệnh `policy`

Chỉ có trên CLI và chạy cục bộ: không cần đăng nhập Zalo. Không có `--tenant` hay `--user` thì lệnh tác động lên tài khoản đang hoạt động (hoặc `--account <ownId>`).

| Lệnh | Tác dụng |
|---|---|
| `policy get [key] [--tenant <id> \| --user <id>] [--effective]` | Chính sách và `rev` của nó (kèm `updatedAt`, `updatedBy`, các tenant và người dùng sở hữu của tài khoản); có `key` (`media.linkAuth`) thì chỉ giá trị đó. `--effective`: chính sách của tài khoản đã gộp chính sách của tenant và chủ sở hữu, đúng như máy chủ đọc. Với người dùng còn hiện `tenant` và `accounts` |
| `policy set <key> <value> [--tenant <id> \| --user <id>] [--if-match <rev>]` | Đặt một khóa. Giá trị được đọc như JSON nếu phân tích được (`5`, `true`, `{"photo":"inline"}`), không thì như văn bản. Với người dùng, `tenant <tenantId>` và `accounts <ownId,ownId>` đặt tư cách thành viên |
| `policy unset <key> [--tenant <id> \| --user <id>] [--if-match <rev>]` | Bỏ một khóa: các tệp, biến môi trường và giá trị mặc định lại có hiệu lực. `unset accounts --user <id>` làm rỗng danh sách của người dùng; không thể bỏ `tenant` của người dùng (hãy đặt tenant khác) |
| `policy token [--rotate]` | Thông tin xác thực riêng của admin API: đã có hay chưa; `--rotate` tạo token mới, hiện **một lần** (chỉ giữ SHA-256 của nó, niêm phong trong `<CONFIG_DIR>/admin/admin-token.json`), và token cũ ngừng hoạt động ngay |

Một thay đổi đi tới đâu:

- Thay đổi của **tài khoản** đi qua daemon đang chạy của tài khoản đó, qua kênh loopback, và có hiệu lực **ngay**; không có daemon thì tệp được ghi và lần khởi động sau sẽ đọc (`No daemon runs for this account: the next start reads it.`).
- Thay đổi của **tenant** đi qua daemon của tài khoản đang hoạt động khi có; mọi daemon khác có tài khoản thuộc tenant nhận được qua trình theo dõi tệp.
- Thay đổi của **người dùng** được ghi vào tệp của người dùng; daemon của các tài khoản của họ nhận theo cùng cách.
- `--if-match <rev>`: chỉ ghi nếu chính sách vẫn ở rev đó. Nếu không, không gì được ghi, lệnh thoát mã 1 và nói `The policy is at rev <n>: read it again (policy get) and repeat.`
- Khóa bị từ chối thì lệnh thoát mã 1 và nêu tên khóa; khóa chỉ đổi được khi khởi động lại thì có thêm `restartRequired: <keys> (set in mcp-config.json, storage.json or .env, then restart)`.
- Đổi `groups.onLeave` sẽ in một ghi chú về tác dụng của nó với các nhóm đã rời trước đó.

```bash
zalo-agent policy get --effective
zalo-agent policy set confirmMode human
zalo-agent policy set media.deliver "photo=inline,video=link"
zalo-agent policy set quota.account.limit 2GB --if-match 7
zalo-agent policy set presence.alwaysOn.maxPerUser 2 --tenant tenant-eu   # id tenant, không phải tên công ty
zalo-agent policy set tenant tenant-eu --user u-1042
zalo-agent policy set accounts <ownId>,<ownId2> --user u-1042
zalo-agent policy unset retention.media
zalo-agent policy token --rotate
```

(`tenant-eu` và `u-1042` thay cho các id không mang nghĩa mà CRM của bạn dùng.)

## Thả tệp trực tiếp

Công cụ quản lý cấu hình có thể ghi thẳng một tệp chính sách, dạng **JSON thường** (`{"policy": {...}}`), ghi nguyên khối. Daemon đang chạy nhận ra trong vòng một giây, kiểm tra và niêm phong nó với rev kế tiếp. Tệp không hợp lệ bị chuyển thành **`policy.json.rejected`** (`<tệp>.rejected` với tệp tenant hay người dùng), được ghi log, và chính sách hợp lệ gần nhất vẫn giữ nguyên. Daemon từ chối khởi động với một tệp chính sách nó không dùng được.

## Nhật ký kiểm tra

Mọi thay đổi và mọi lần từ chối, từ bất kỳ nguồn ghi nào, là một dòng JSON trong **`<CONFIG_DIR>/policy-audit.log`**: khi nào, ai (`cli`, `admin-api <token|mtls> <ip>`, `file` cho tệp thả trực tiếp, `presence-cap`), tệp nào, khóa nào, rev cũ và mới. Không bao giờ ghi giá trị (URL webhook có thể chứa token) và không bao giờ ghi thông tin xác thực. Việc dùng token của agent trên admin API được ghi là `agentCredentialRefused`. `fleet generate` tạo sẵn quy tắc logrotate cho tệp này (`zalo-policy-audit.logrotate`).

## Admin API

Gắn tại `/zalo/admin` trên **máy chủ MCP HTTP** (`mcp start --http`), trước bước kiểm tra bearer của agent. `listen` không phục vụ API này. Bộ điều khiển fleet (`fleet serve`) phục vụ cùng các route chính sách cho cả máy, cộng với các route tài khoản của nó: xem [Vận hành Fleet & CRM](Vận-Hành-Fleet-&-CRM).

**Thông tin xác thực riêng**, một trong hai:

- token admin: tạo bằng `zalo-agent policy token --rotate`, hoặc đọc lúc khởi động từ một tệp do bộ cung cấp của bạn điền (`ZALO_MCP_ADMIN_TOKEN_FILE` / `admin.tokenFile`, tối thiểu 16 ký tự: một systemd credential, một mount giải mã bằng KMS), hoặc `ZALO_MCP_ADMIN_TOKEN` (chỉ cho phát triển). Gửi dạng `Authorization: Bearer <admin token>`;
- chứng chỉ client do `ZALO_MCP_ADMIN_CLIENT_CA` / `admin.clientCa` ký (mTLS; cần `--cert`/`--key`).

Bearer token của agent, client secret của OAuth và access token do máy chủ ký đều bị **từ chối** (`401`), kể cả khi token admin được đặt trùng giá trị, nên agent không bao giờ tự đổi được giới hạn của chính nó. Không có thông tin xác thực admin thì API không tồn tại (`404`).

**Không bao giờ công khai nó.** Các mẫu proxy trả `404` cho `/zalo/admin/*`: hãy gọi qua loopback, qua đường hầm SSH (`ssh -L 3847:127.0.0.1:3847 <host>`) hoặc VPN, hoặc qua một host admin riêng mà chỉ địa chỉ của console tới được (trường hợp d). Client mẫu: [`clients/admin-policy.sh`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/clients/admin-policy.sh).

| Phương thức và đường dẫn | Tác dụng |
|---|---|
| `GET\|PUT\|PATCH /zalo/admin/policy` | tài khoản của máy chủ này |
| `GET\|PUT\|PATCH /zalo/admin/policy/<ownId>` | một tài khoản khác trên máy này |
| `GET\|PUT\|PATCH /zalo/admin/policy/tenants/<tenantId>` | một tenant |
| `GET\|PUT\|PATCH /zalo/admin/policy/users/<userId>` | một người dùng: body `{tenant?, accounts?, policy?}` |
| `GET /zalo/admin/usage` | dung lượng của tài khoản này: `{accounts: [{accountId, usage, quota, retention, lastPurge}]}` (`usage` tính bằng byte: `db`, `media`, `outbox`, `total`; `quota` có `level`, `overSince`, `purgeAt`) |
| `GET /zalo/admin/presence/always-on` | các tài khoản luôn-kết-nối theo người dùng và theo tenant có giới hạn, so với giới hạn |
| `GET /zalo/admin/presence` | hiện diện của máy chủ này: chế độ, trạng thái, các lượt giữ (chỉ số đếm) |
| `POST /zalo/admin/presence/resume` | lấy lại tài khoản sau khi đã nhường ([Hiện diện](Hiện-Diện)) |
| `POST\|GET\|DELETE /zalo/admin/export/<ownId>[/…]` | các tác vụ "xuất dữ liệu của tôi" và link tải có hạn ([Vận hành Fleet & CRM](Vận-Hành-Fleet-&-CRM)) |

- **`PATCH`** là JSON merge patch (`null` xóa một khóa); **`PUT`** thay toàn bộ chính sách. Body là chính sách, hoặc `{"policy": {...}}`.
- **`If-Match: "<rev>"`** biến lệnh ghi thành có điều kiện: rev khác thì trả `412` kèm `rev` hiện tại, và không gì thay đổi. Mọi phản hồi đều có `ETag: "<rev>"` và `Cache-Control: no-store`.
- Phản hồi có dạng `{target, rev, updatedAt, updatedBy, policy}`; với tài khoản thêm `tenants`, `owner` và `effective` (các cài đặt đang có hiệu lực: chế độ xác nhận, chat ẩn, duyệt, media, webhook, hiện diện, hạn mức, lưu giữ); với người dùng thêm `tenant` và `accounts`; lệnh ghi có thêm `changed` và, khi giới hạn luôn-kết-nối đã hạ một tài khoản, `demoted`.

| Mã | Khi nào |
|---|---|
| `400` | body không phải đối tượng JSON, hoặc một khóa không có hay sai giá trị (`errors: [{key, error}]`) |
| `401` | không có thông tin xác thực admin, hoặc dùng thông tin của agent (`WWW-Authenticate: Bearer realm="zalo-admin"`) |
| `404` | API chưa bật, hoặc không có route đó |
| `405` | phương thức route không nhận (`Allow` cho biết route nhận gì) |
| `409` | `MEMBERSHIP` (một tài khoản dưới hai người dùng hay hai tenant); với `/presence/resume`, phía hiện diện từ chối |
| `412` | `If-Match` ghi một rev khác |
| `422` | `restartRequired` liệt kê các khóa máy chủ đang chạy không nhận |
| `501` | máy chủ này không đo dung lượng hoặc không tạo bản xuất |
| `503` | đang bận (một nguồn ghi khác đang giữ khóa) |

```bash
TOKEN_FILE=/run/secrets/zalo-admin-token   # không bao giờ là ZALO_MCP_AUTH_TOKEN của agent
curl -s -H "Authorization: Bearer $(cat $TOKEN_FILE)" http://127.0.0.1:3847/zalo/admin/policy -D - | grep -i etag
curl -s -X PATCH -H "Authorization: Bearer $(cat $TOKEN_FILE)" -H 'Content-Type: application/json' \
  -H 'If-Match: "7"' -d '{"confirmMode":"human","quota":{"account":{"limit":"2GB"}}}' \
  http://127.0.0.1:3847/zalo/admin/policy
```

## Hạn mức dung lượng

Hạn mức hoạt động như cách zCloud xử lý một gói đã hết hạn: dữ liệu được giữ trong một thời gian ân hạn, chỉ sau đó mới bị xóa, cũ nhất trước. Daemon giữ tài khoản (`listen` hoặc `mcp start`) đo dung lượng mỗi `retention.purgeEvery`: số trang đang dùng của cơ sở dữ liệu tin nhắn, thư mục media và outbox của webhook.

| Khóa | Mặc định | Ý nghĩa |
|---|---|---|
| `quota.account.limit` | không có | số byte, `"2GB"`, hoặc `"unlimited"` (thắng giới hạn của lớp thấp hơn) |
| `quota.tenant.limit`, `quota.tenant.accounts` | không có | một giới hạn chung cho các tài khoản của tenant (chính sách tenant) |
| `quota.graceDays` | `45` | số ngày giữ lại sau khi vượt, trước khi xóa |
| `quota.warnAt` | `0.8` | tỉ lệ của giới hạn mà tại đó gửi `warn` |
| `quota.purgeOrder` | `media-first` | tệp media cũ nhất trước, rồi tới tin nhắn cũ nhất |
| `quota.minFree` | `2GB` | dung lượng trống luôn chừa lại trên ổ đĩa; `0` để tắt (engine 3.0.2) |

Đặt chúng trong `storage.json` (`quota`, hoặc `accounts.<ownId>.quota`) hoặc trong chính sách.

**Vượt giới hạn, bộ nhớ đệm vẫn tiếp tục ghi.** Daemon gửi sự kiện **`storage_quota`**: `{event: "storage_quota", accountId, scope: "account"|"tenant", tenantId?, level, usedBytes, limitBytes, overSince, purgeAt}`.

| `level` | Khi nào |
|---|---|
| `warn` | dung lượng vượt `quota.warnAt` của giới hạn |
| `over` | dung lượng vượt giới hạn: đồng hồ ân hạn bắt đầu chạy (`overSince`, `purgeAt`) |
| `grace_ending` | 7 ngày và 1 ngày trước khi xóa (`daysLeft`) |
| `purged` | đã xóa xong (`freedBytes`, `media`, `messages`) |
| `ok` | đã về dưới giới hạn (nâng giới hạn, gia hạn): đồng hồ ân hạn được xóa |

Các sự kiện này đi tới webhook, `listen` in ra, và `mcp start` còn trao chúng cho các client MCP dưới dạng **sự kiện hệ thống** (`system: true`, `type: "storage_quota"`, `level`, `usedBytes`, `limitBytes`, `purgeAt` và một `text` dễ đọc) trong `zalo_get_messages`, `zalo_wait_for_message` và `GET /events/wait`, cho lượt đọc hay lượt chờ không nêu thread nào. Không phải client MCP nào cũng là agent: người dùng đứng sau client cũng thấy cảnh báo.

**Sau `quota.graceDays`**, việc xóa bỏ media cũ nhất, rồi tin nhắn cũ nhất, cùng mục tìm kiếm, cảm xúc và row MAC của chúng (`secure_delete` ghi đè các trang, WAL được checkpoint), cho đến khi dung lượng về bằng hoặc dưới giới hạn; mỗi tài khoản của tenant nhường phần vượt theo tỉ lệ dung lượng của mình. Tệp cơ sở dữ liệu giữ nguyên kích thước (SQLite dùng lại các trang đã giải phóng); dung lượng tính theo số trang đang dùng.

**Tenant trải trên nhiều máy.** Mỗi máy chỉ cộng các tài khoản nó chạy. Thành viên có daemon đang dừng được đo ở mỗi lần kiểm tra theo đúng cách daemon đo (đọc cơ sở dữ liệu của nó ở chế độ chỉ đọc bằng khóa của chính nó, từ một bản sao tạm, cộng thư mục media); khi cơ sở dữ liệu không mở được thì dùng kích thước tệp, và log nói rõ là cách nào. Không gì trong thư mục của nó bị ghi. Với tenant trải trên nhiều máy, console là nguồn sự thật: nó đọc `/zalo/admin/usage` và các sự kiện, rồi đẩy giới hạn theo từng tài khoản xuống.

**Chừa chỗ trước khi tải (engine 3.0.2).** Việc tải media (`sync-media`, bước media của `sync`, lần tải sau khi khôi phục, `zalo_view_media`) kiểm tra trước mỗi file rằng ổ đĩa vẫn chừa đủ `quota.minFree` và tài khoản vẫn dưới giới hạn. Hết chỗ thì dừng, nói rõ lý do và để phần còn lại ở trạng thái chờ; lần khôi phục sau khi đăng nhập QR bị bỏ qua, và lệnh đăng nhập ghi rõ lệnh `sync` để chạy sau. `ZALO_STORAGE_MIN_FREE` thắng chính sách và `storage.json` — xem [Cấu hình](Cấu-Hình#chừa-chỗ-trước-khi-tải-quotaminfree).

## Thời gian lưu giữ

Quy tắc theo tuổi, do cùng một lượt xóa áp dụng trên cùng lịch:

| Khóa | Mặc định | Ý nghĩa |
|---|---|---|
| `retention.messages` | `keep` | hoặc `<N>d`: tin nhắn từ N ngày tuổi trở lên bị xóa |
| `retention.media` | `keep` | hoặc `<N>d`: tệp media của các tin từ N ngày tuổi trở lên bị xóa (tin nhắn vẫn giữ) |
| `retention.outboxDead` | `30d` | các lượt gửi webhook đã chết bị xóa sau khoảng này |
| `retention.purgeEvery` | `6h` | daemon kiểm tra bao lâu một lần (tối thiểu `1m`) |

Thấp nhất trước: mặc định, `storage.json` (cấp trên cùng, rồi `accounts.<ownId>`), `ZALO_RETENTION_MESSAGES[_<ownId>]` / `ZALO_RETENTION_MEDIA[_<ownId>]`, rồi chính sách.

**Mức sàn.** Mỗi lượt xóa nâng mức sàn lưu giữ của cơ sở dữ liệu: không nguồn ghi nào (listener, khôi phục bằng `sync`, `msg history`, kéo từ cloud) lưu lại một tin có thời điểm bằng hoặc trước mức đó, nên những gì đã xóa không quay lại.

## Chạy việc xóa

Việc xóa **chỉ xóa** và chỉ chạy trong tiến trình đang giữ `daemon.lock` của tài khoản.

| Ở đâu | Cách |
|---|---|
| daemon | theo lịch riêng, mỗi `retention.purgeEvery` |
| `zalo-agent db usage` | dung lượng của tài khoản (cơ sở dữ liệu, media, outbox), quy tắc hạn mức và lưu giữ, và trạng thái ([Cơ sở dữ liệu](Cơ-Sở-Dữ-Liệu)) |
| `zalo-agent db purge --dry-run` / `--yes` | đếm những gì đến hạn / xóa ngay; đi qua daemon đang chạy khi có daemon giữ tài khoản. Có xác nhận: không có cờ nào thì thoát mã 2 |
| `zalo-agent fleet purge [accounts...] --dry-run` / `--yes` | cho timer hoặc cron: xóa cho mọi tài khoản trên máy **không có daemon đang chạy** (dưới khóa của nó, để thời gian ân hạn và quy tắc theo tuổi của tài khoản đang dừng vẫn hết hạn đúng); daemon đang chạy được để yên khi lần kiểm tra gần nhất còn trong `purgeEvery` × 2, và được yêu cầu qua kênh của nó khi bị trễ. Mỗi lượt ghi `lastPass` vào `quota-state.json`. `fleet generate` tạo `zalo-mcp-purge.service` và `.timer` (mỗi giờ) — [Vận hành Fleet & CRM](Vận-Hành-Fleet-&-CRM) |

**Xem ở đâu.** `db usage` (`--json`), `account status` (phần `storage`), `zalo_read` `account-status`, MCP **`zalo_profile` `usage`** (giống `db usage`), và `GET /zalo/admin/usage` của admin API.

## Rời nhóm

`groups.onLeave` quyết định lịch sử cục bộ của một nhóm ra sao khi tài khoản rời nhóm, bị xóa hoặc bị chặn khỏi nhóm, hoặc nhóm bị giải tán: `purge` (mặc định, như ứng dụng Zalo: xóa ngay) hoặc `keep` (giữ lại và liệt kê với cờ `gone: true`; gửi tin vào đó bị từ chối). Đây là khóa chính sách **trực tiếp**, đọc đúng lúc mỗi lần rời (tenant < người dùng < tài khoản, trên `storage.json` và `ZALO_GROUPS_ON_LEAVE[_<ownId>]`).

- **`keep` → `purge`** xóa các nhóm đã giữ đến giờ ở lượt hạn mức/lưu giữ kế tiếp (hoặc `db purge`, hoặc `fleet purge` cho tài khoản đang dừng).
- **`purge` → `keep`** chỉ đổi các lần rời về sau: **lịch sử đã xóa không bao giờ quay lại.** `policy set` in một ghi chú nói rõ điều đó.

Toàn bộ việc rời nhóm làm gì: [Nhóm](Nhóm) và [Cấu hình](Cấu-Hình#rời-nhóm-groupsonleave).
