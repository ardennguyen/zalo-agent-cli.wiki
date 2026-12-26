# Sổ tay cấu hình — `.env`, `mcp-config.json` và các mô hình triển khai nên dùng

> **Trạng thái:** đã đối chiếu với `zalo-agent-cli` `3.0.0`. Mọi tệp nêu ở đây đều có sẵn để sao chép trong [`docs/config-samples/`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/), và `tests/unit/config-samples.test.js` buộc từng tệp khớp với mã nguồn: mọi khóa `mcp-config.json` đều là khóa trình nạp thực sự gộp, mọi biến môi trường đều được một tệp nguồn đọc, và bộ nhận CRM xác minh được chữ ký do chính bộ gửi webhook tạo ra. Bản tiếng Anh: [Configuration](Configuration).

> Trang này là bản wiki của `docs/configuration.vi.md` trong engine. Mọi khóa của chính sách chạy, các lệnh `policy`, admin API, hạn mức dung lượng và thời gian lưu giữ, viết đầy đủ: [Chính sách & Hạn mức](Chính-Sách-&-Hạn-Mức). Hiện diện theo nhu cầu: [Hiện diện](Hiện-Diện). Bộ cung cấp khóa và mã hóa dữ liệu trên đĩa: [Bảo mật](Bảo-Mật). Chạy nhiều tài khoản bằng `fleet`: [Vận hành Fleet & CRM](Vận-Hành-Fleet-&-CRM). Các MCP tool, cursor và endpoint của server MCP: [MCP Server](MCP-Server-(VN)).

Hai loại tệp cấu hình một máy chủ, trả lời hai câu hỏi khác nhau:

| Tệp | Chứa | Định dạng |
|---|---|---|
| `.env` | **Tiến trình chạy ở đâu và thế nào**: thư mục lưu trữ, host, port, token, TLS, URL và khóa webhook. Mọi thứ theo máy, theo tài khoản, và mọi thứ bí mật | các dòng `TEN=giá_trị` |
| `mcp-config.json` | **Máy chủ theo dõi gì và hành xử ra sao**: thread nào, kích thước bộ đệm, thông báo, các consumer OAuth, ghi đè theo tài khoản | JSON |

Bí mật đặt trong `.env` (quyền `0600`), không đặt trong `mcp-config.json`, và không bao giờ đặt trên dòng lệnh: **cờ dòng lệnh hiện cho mọi người dùng trên máy trong `ps`**, biến môi trường thì không.

---

## 1. Mỗi tệp nằm ở đâu và ai đọc nó

| Vị trí | Ai đọc | Dùng cho |
|---|---|---|
| `<CONFIG_DIR>/.env` — mặc định `~/.zalo-agent-cli/.env` | **mọi** lệnh `zalo-agent` / `zalo-mcp` trên máy, từ bất kỳ thư mục nào | cài đặt theo máy: thư mục dữ liệu, `ZALO_AGENT_NO_UPDATE_CHECK`, mặc định cho mọi tài khoản. [`env/config-dir.env`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/env/config-dir.env) |
| `--env-file <path>` (hoặc `ZALO_ENV_FILE`) | đúng lệnh đó | tệp riêng của một dịch vụ: `/etc/zalo-mcp/<tên>.env`, `--env-file` của container. [`env/lan-server.env`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/env/lan-server.env), [`env/internet-server.env`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/env/internet-server.env), [`env/crm-backend.env`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/env/crm-backend.env) |
| `./.env` trong thư mục làm việc | mọi `zalo-agent` chạy từ thư mục đó | nên tránh: nó lặng lẽ đổi hành vi tùy bạn `cd` đi đâu. Không đặt bí mật ở đây |
| `zalo-mcp/.env` trong thư mục của wrapper | launcher `zalo-mcp`, trước khi khởi động engine | **chỉ port**: [`env/wrapper-folder.env`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/env/wrapper-folder.env) |
| `EnvironmentFile=` của systemd, `export` trong shell, `-e` của container | tiến trình, như biến môi trường thật | cùng các tên đó; luôn thắng mọi tệp ở trên |
| `<CONFIG_DIR>/mcp-config.json` | `mcp start` (và `mcp wait` / các tool nó phục vụ) | nền chung cho mọi tài khoản trên máy |
| `mcp start --config <path>` | máy chủ đó | cấu hình thứ hai cho một dịch vụ. Phải tồn tại và là JSON hợp lệ, nếu không máy chủ **từ chối khởi động** (thiếu tệp sẽ có nghĩa "theo dõi mọi thread"). Nó thay thế tệp nền và tệp theo tài khoản bên dưới |
| khối `accounts.<ownId>` trong `mcp-config.json` | máy chủ của tài khoản đó | ghi đè theo tài khoản trong một tệp: [`mcp-config/multi-account.json`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/mcp-config/multi-account.json) |
| `<accountDir>/mcp-config.json` — `~/.zalo-agent-cli/accounts/<ownId>/` | máy chủ của tài khoản đó | tệp theo tài khoản; bị từ chối khi khởi động nếu có mà không đọc được |
| `<CONFIG_DIR>/storage.json` | mọi lệnh đọc hay ghi phiên đăng nhập đã lưu | bộ cung cấp khóa và lớp dkey bảo vệ các file đã lưu (ở cấp trên cùng, hoặc theo từng tài khoản trong `accounts.<ownId>`, ví dụ khóa KMS của một tenant trong `accounts.<ownId>.kms.key`, mà mọi lệnh đều đọc), và `rowMac.verifyOnRead` (`actions` (mặc định) hoặc `off`: thao tác có kiểm tra tin nhắn trong bộ nhớ đệm mà nó tác động với row MAC của tin đó hay không) ([security.vi.md](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/security.vi.md)); `retention.*` và `quota.*` của bộ nhớ đệm (xem [Hạn mức dung lượng và thời gian lưu giữ](#hạn-mức-dung-lượng-và-thời-gian-lưu-giữ)) và `groups.onLeave` (xem [Rời nhóm](#rời-nhóm-groupsonleave)); không chứa bí mật |

### Thứ tự ưu tiên

**Các tệp môi trường** được gộp mà không ghi đè: nguồn đầu tiên định nghĩa một tên là thắng, theo thứ tự: môi trường tiến trình thật, `--env-file`, `./.env`, `<CONFIG_DIR>/.env`. (`zalo-mcp/.env` được launcher nạp theo cùng cách: chỉ điền các tên chưa có.)

**Một cài đặt** được xác định theo từng tài khoản, cao nhất trước:

1. cờ dòng lệnh (`--http`, `--host`, `--auth`, `--webhook`, …)
2. `TEN_<ownId>` trong môi trường, ví dụ `ZALO_MCP_HTTP_PORT_<ownId>`
3. `TEN` trong môi trường
4. `mcp-config.json`, lớp sau đè lớp trước: tệp nền, rồi khối `accounts.<ownId>` của nó, rồi `<accountDir>/mcp-config.json`
5. giá trị mặc định có sẵn

[`env/multi-account.env`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/env/multi-account.env) minh họa quy tắc 2 thắng 3 trong một tệp.

### Chính sách chạy (đổi trực tiếp, không cần khởi động lại)

Trên tất cả các lớp trên là **chính sách chạy** (runtime policy): những cài đặt mà console hay người vận hành đổi trong lúc
máy chủ đang chạy. Tệp và biến môi trường chỉ được đọc một lần khi khởi động; chính sách được đọc lại ở mỗi lần gọi tool.

| Lớp (thấp nhất trước) | Ở đâu |
|---|---|
| mặc định có sẵn | mã nguồn |
| tệp | `mcp-config.json`, `storage.json` |
| môi trường | `.env`, `--env-file`, `EnvironmentFile` của systemd (chỉ để khởi động: port, địa chỉ bind, `publicUrl`, bộ cung cấp khóa, *tham chiếu* tới thông tin xác thực admin) |
| **chính sách** | theo tenant `<CONFIG_DIR>/tenants/<tenantId>.json` (cho tài khoản của các người dùng thuộc tenant và các tài khoản liệt kê trong `quota.tenant.accounts`), rồi theo người dùng `<CONFIG_DIR>/users/<userId>.json` (cho các tài khoản người đó sở hữu), rồi theo tài khoản `<accountDir>/policy.json` |

Chính sách nhận `confirmMode`, `hiddenChats`, `allowPinArgument`, `ownMyDocuments`, `clientEvents`, `preapproveVoiceToText`, `media.onOpen.*` (engine 4.1.0), `readMarks` (engine 3.8.0), `approval.*`, `media.deliver`, `media.inlineMaxBytes`,
`media.allowDeliver`, `media.linkTtl`, `media.tempfileTtl`, `media.linkAuth`, `media.linkRateLimit`,
`media.capability.*`, `media.autoOpen`, `webhook`, `webhookBatchSize`, `webhookMaxAge`, `quota.*`, `retention.*`,
`groups.onLeave`, `presence.*`, `session.renew.*`, `bots` và `botEvents` (chỉ trong chính sách riêng của tài khoản; engine 3.7.0), `logging.supportContent` (chỉ trong chính sách riêng của tài khoản; engine 3.8.0), `pages.brand` (engine 3.9.0) (`presence.alwaysOn.*` chỉ có trong chính sách của tenant hoặc người dùng;
`quota.tenant.*` chỉ có trong chính sách của tenant). Khóa chỉ đọc khi khởi động (`httpPort`, `host`, `publicUrl`, `tls`,
`oauth`, `trustedProxies`, `admin`, `media.downloadDir`, bộ cung cấp khóa và các tùy chọn của nó, `accounts`) và mọi bí
mật (`webhookSecret`) bị từ chối với `restartRequired`; khóa khác bị từ chối vì không biết. Các tệp được niêm phong bằng
khóa boot của tài khoản (của tenant và người dùng thì bằng `keyring.json` trong thư mục của chúng) và có số phiên bản
(`rev`) tăng sau mỗi lần đổi.

Ba nơi ghi, cùng một cách kiểm tra:

1. **Admin API** trên máy chủ MCP HTTP: `GET|PUT|PATCH /zalo/admin/policy` (tài khoản này),
   `/zalo/admin/policy/<ownId>`, `/zalo/admin/policy/tenants/<tenantId>`, và `GET /zalo/admin/usage`. Nó dùng **thông tin
   xác thực riêng**, không bao giờ là của agent: `Authorization: Bearer <admin token>` hoặc chứng chỉ client
   (`admin.clientCa`). Bearer token MCP, secret OAuth và access token do máy chủ ký đều bị từ chối (401), nên agent không
   bao giờ tự đổi giới hạn của chính nó. `PATCH` là JSON merge patch (`null` xóa một khóa); `PUT` thay cả chính sách.
   `If-Match: "<rev>"` làm lệnh ghi có điều kiện: rev khác thì trả `412` và không đổi gì; phản hồi có `ETag: "<rev>"` và
   các cài đặt đang có hiệu lực. `400` nêu từng khóa sai; `422` liệt kê `restartRequired`. Khi chưa đặt thông tin xác thực
   admin nào thì API không tồn tại (`404`). Cùng thông tin xác thực đó khởi chạy việc xuất dữ liệu của tài khoản máy chủ
   này (`POST /zalo/admin/export/<ownId>`, [deployment.vi.md](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/deployment.vi.md) "Xuất dữ liệu của tôi"); link tải về theo
   các cài đặt link `media.*`.
2. **`zalo-agent policy set|unset <key> [<value>] [--tenant <id>|--user <id>] [--if-match <rev>]`** (và `policy get
   [key] [--effective]`): đi qua daemon đang chạy của tài khoản (áp dụng ngay), nếu không thì ghi vào tệp cho lần khởi
   động sau.
3. **Thả tệp** bằng công cụ quản lý cấu hình: ghi tệp dạng JSON thường (`{"policy": {...}}`), ghi nguyên tử. Daemon đang
   chạy nhận trong vòng một giây, kiểm tra và niêm phong với rev kế tiếp. Tệp không hợp lệ được chuyển thành
   `policy.json.rejected` và ghi log, chính sách hợp lệ cuối cùng vẫn giữ nguyên. Daemon không khởi động với tệp chính
   sách không dùng được.

Mỗi thay đổi và mỗi lần từ chối là một dòng trong `<CONFIG_DIR>/policy-audit.log`: khi nào, ai, tệp nào, khóa nào, rev cũ
và mới. Không bao giờ ghi giá trị (URL webhook có thể chứa token) và không bao giờ ghi thông tin xác thực.

Tác dụng ngay của một thay đổi: `media.linkAuth` / `media.capability` thu hồi mọi link media đang mở; `hiddenChats` thu
hồi link vào các chat vừa bị ẩn; `webhook*` chuyển việc gửi sang nơi nhận hoặc cài đặt mới (sự kiện đang xếp hàng vẫn
còn); `quota.*` thấp hơn được kiểm tra ngay.

Mọi khóa và giá trị nó nhận, `policy get|set|unset|token` với từng tùy chọn, và mọi route cùng mã trạng thái của admin API: [Chính sách & Hạn mức](Chính-Sách-&-Hạn-Mức).

### Hạn mức dung lượng và thời gian lưu giữ

Daemon đang giữ một tài khoản (`listen` hoặc `mcp start`) đo dung lượng của nó (các trang đang dùng của cơ sở dữ liệu
tin nhắn, các file media, outbox webhook) sau mỗi `retention.purgeEvery` và áp dụng các quy tắc dưới đây. Thấp nhất
trước: mặc định, `storage.json` (cấp trên cùng, rồi `accounts.<ownId>`), `ZALO_RETENTION_MESSAGES[_<ownId>]` /
`ZALO_RETENTION_MEDIA[_<ownId>]`, rồi chính sách chạy.

| Khóa | Mặc định | Ý nghĩa |
|---|---|---|
| `quota.account.limit` | `null` (không giới hạn) | số byte, hoặc `"2GB"` (1 GB = 1024³ byte), hoặc `"unlimited"` (thắng giới hạn của lớp thấp hơn) |
| `quota.tenant.limit`, `quota.tenant.accounts` | không có | chỉ trong chính sách của tenant: một giới hạn chung cho các tài khoản được liệt kê. Trên một host, engine chỉ cộng các tài khoản nó chạy. Một tài khoản thành viên có daemon đang tắt được đo lại ở mỗi lần kiểm tra theo đúng cách daemon đo (số trang đang dùng của cơ sở dữ liệu, đọc bằng chính khóa của nó từ một bản sao tạm, cộng thư mục media), chứ không lấy con số daemon của nó để lại lần cuối; nếu cơ sở dữ liệu không mở được thì dùng kích thước file, và log của daemon ghi rõ đã dùng cách nào. Không ghi gì vào thư mục của tài khoản đó. Với tenant trải trên nhiều host thì console là nguồn sự thật (nó đọc `/zalo/admin/usage` và các sự kiện, rồi đẩy giới hạn cho từng tài khoản) |
| `quota.graceDays` | `45` | số ngày giữ lại sau khi vượt trước khi xóa |
| `quota.warnAt` | `0.8` | tỉ lệ của giới hạn thì gửi `warn` |
| `quota.purgeOrder` | `media-first` | file media cũ nhất trước, rồi tin nhắn cũ nhất |
| `quota.minFree` | `2GB` | dung lượng trống luôn chừa lại trên ổ đĩa chứa dữ liệu và media của tài khoản: số byte, hoặc `"2GB"`, hoặc `0` để tắt. `ZALO_STORAGE_MIN_FREE` thắng nó, rồi tới chính sách chạy, rồi `storage.json`. Xem [chừa chỗ trước khi tải](#chừa-chỗ-trước-khi-tải-quotaminfree) |
| `retention.messages` | `keep` | `keep`, hoặc `<N>d`: tin nhắn từ N ngày tuổi trở lên bị xóa |
| `retention.media` | `keep` | `keep`, hoặc `<N>d`: file media của tin nhắn từ N ngày tuổi trở lên bị xóa (tin nhắn vẫn giữ) |
| `retention.outboxDead` | `30d` | lượt gửi webhook đã chết bị xóa sau thời gian này |
| `retention.purgeEvery` | `6h` | daemon kiểm tra bao lâu một lần (ít nhất `1m`); `fleet purge` (chạy theo timer) yêu cầu daemon nào chưa kiểm tra trong khoảng gấp đôi thời gian này chạy ngay, và tự xóa cho tài khoản không có daemon |

**Vượt giới hạn thì vẫn tiếp tục lưu đệm.** Daemon gửi sự kiện `storage_quota` tới webhook (`listen` in ra, và
`mcp start` còn đưa chúng tới client MCP dưới dạng sự kiện hệ thống trong `zalo_get_messages` / `zalo_wait_for_message`):
`{event: "storage_quota", accountId, scope: "account"|"tenant", tenantId?, level, usedBytes, limitBytes, overSince,
purgeAt}` với `level` là `warn`, `over`, `grace_ending` (`daysLeft` 7 và 1), `purged` (`freedBytes`, `media`,
`messages`) và `ok` (đã về dưới giới hạn: nâng giới hạn hoặc gia hạn sẽ xóa đồng hồ ân hạn). Sau `quota.graceDays` nó
xóa media cũ nhất, rồi tin nhắn cũ nhất (kèm mục tìm kiếm, reaction và row MAC; các trang được `secure_delete` ghi
đè số 0 và WAL được checkpoint) cho tới khi dung lượng bằng hoặc dưới giới hạn; mỗi tài khoản của tenant nhường phần
vượt tương ứng với dung lượng của nó. Một lần xóa nâng mốc lưu giữ (retention floor) của cơ sở dữ liệu: không lần sync
hay lấy lịch sử nào lưu lại tin nhắn ở hoặc trước mốc đó. File cơ sở dữ liệu giữ nguyên kích thước (SQLite dùng lại
các trang đã giải phóng); dung lượng tính theo các trang đang dùng. `zalo-agent db usage` (và `zalo_profile` `usage` qua MCP) cho xem tất cả,
`db purge --dry-run` đếm những gì đến hạn, và `db purge --yes` chạy ngay (qua daemon nếu có daemon đang chạy).

#### Chừa chỗ trước khi tải (`quota.minFree`)

Trước một lần tải media (`sync-media`, bước media của `sync`, lần tải sau khi khôi phục, `zalo_view_media`) và trước
mỗi file được lưu, engine kiểm tra còn chỗ: ổ đĩa vẫn trống ít nhất `quota.minFree`, và tài khoản vẫn dưới
`quota.account.limit` khi có đặt giới hạn. Khi một trong hai sắp bị vượt, lần tải dừng lại và nói rõ lý do; các file
chưa lưu vẫn ở trạng thái chờ, và chạy lại đúng lệnh đó sẽ tải tiếp khi đã có chỗ (dọn bớt dung lượng, hoặc nâng giới
hạn). Lần khôi phục được đề nghị sau khi đăng nhập QR cũng bị bỏ qua như vậy khi không còn chỗ, và lệnh đăng nhập ghi
rõ lệnh `sync` để chạy sau. Đặt `quota.minFree` là `0` (hoặc `ZALO_STORAGE_MIN_FREE=0`) để tắt kiểm tra ổ đĩa.

Token admin: `zalo-agent policy token --rotate` tạo một token và hiện nó đúng một lần; chỉ SHA-256 của nó được giữ, niêm
phong trong `<CONFIG_DIR>/admin/admin-token.json`, và lần xoay mới làm token cũ hết hiệu lực ngay. Hoặc trỏ
`ZALO_MCP_ADMIN_TOKEN_FILE` (`admin.tokenFile`) tới tệp do bộ cung cấp của bạn điền (credential của systemd, mount giải
mã bằng KMS). `ZALO_MCP_ADMIN_TOKEN` chỉ dùng khi phát triển.

### Rời nhóm (`groups.onLeave`)

Khi tài khoản **rời** một nhóm, bị **xóa** hoặc bị **chặn** khỏi nhóm, hoặc nhóm bị **giải tán**, Zalo xóa
ngay lịch sử cục bộ của nhóm đó. Engine này cũng làm vậy theo mặc định:

| Giá trị | Điều gì xảy ra |
|---|---|
| `purge` (mặc định) | Ngay khi rời: tin nhắn của nhóm (kèm row MAC và mục tìm kiếm; `secure_delete` ghi đè trang bằng số 0), cảm xúc, mục bảng tin (ghim, ghi chú, bình chọn), nhắc hẹn, chỉ mục cloud và trạng thái hội thoại (ghim, đánh dấu chưa đọc, mốc đã đọc) bị xóa theo từng đợt giới hạn có nhường vòng lặp sự kiện, cùng media đã tải: các tệp mà tin của nhóm trỏ tới và mọi thứ khác trong thư mục `media/<threadId>/` của nhóm (ảnh thu nhỏ, tệp đính kèm thứ hai trở đi của một tin; trong thư mục gốc dùng chung `--media-dir` / `media.downloadDir` chỉ các tệp được niêm phong cho tài khoản này; engine 3.17.0), rồi đến chính thư mục đó, trừ tệp mà một hội thoại khác trỏ tới; link media và link export vào nhóm bị thu hồi. Nhóm biến mất khỏi `conv recent`, `zalo_list_conversations` và `zalo_search_threads`. |
| `keep` | Không xóa gì. Nhóm vẫn đọc được và được liệt kê kèm cờ: `gone: true`, `leftAt` (epoch ms), `goneReason` (`leave`, `removed`, `blocked`, `disbanded`) trong `conv recent`, `zalo_list_conversations`, `zalo_list_threads` và `zalo_search_threads`; `db export` chép các cột đó của `threads`. Gửi vào nhóm (`msg send` và các `msg send-*`, `zalo_send_message`) bị từ chối kèm lý do và ngày. Nhóm được giữ tuân theo thứ tự hạn mức/thời gian lưu giữ thông thường. |

Trong cả hai trường hợp nhóm giữ một **mốc xóa** (`threads.deleteMarkerAt`, như tombstone `deleteAllPrior` của Zalo):
không bên ghi nào -- listener, khôi phục từ điện thoại (`sync`), `msg history`, đồng bộ bù khi offline hay kéo từ cloud --
lưu lại tin nhắn của nhóm có thời điểm bằng hoặc trước mốc đó. Khi nhóm đã rời, các sự kiện nhóm sau đó bị bỏ qua cho
đến khi có một `join` nêu tên tài khoản này (quy tắc của Zalo); một tin nhắn chat có thời điểm sau khi rời, hoặc danh
sách hội thoại của một lần khôi phục có chứa nhóm, cũng chứng tỏ tài khoản đã quay lại. Vào lại nhóm không bao giờ mang
về những gì đã xóa.

Những gì được phát hiện: sự kiện `leave` / `remove_member` / `block_member` của chính mình (khi `listen` hoặc `mcp start`
đang chạy); `group leave` / `group disperse` của chính mình (và `zalo_group` `leave` / `disperse`) khi Zalo báo thành
công, **không cần listener đang chạy**, vẫn sau bước xác nhận thường lệ (`--yes`; `confirmMode` của MCP); nhóm bị giải
tán theo thông tin nhóm -- nhóm nằm trong `removedsGroup`, hoặc bị trả lỗi 161 (hoặc không phải thành viên) khi hỏi riêng
(`group info`, `group members`, `zalo_group` `info`, `zalo_get_group_members`, bộ nhớ tên hội thoại của MCP lúc khởi
động, bước lấy nhóm của `sync`). Mỗi lần rời là một sự kiện `group_gone`: `{event: "group_gone", accountId, threadId,
reason, leftAt, mode, source, purged: {messages, reactions, boardItems, reminders, cloudItems, convState, files,
filesShared, fileErrors, links}|null}` -- `listen` in ra và ghi vào JSONL và webhook, `mcp start` gửi tới webhook và bộ
đệm trực tiếp (một sự kiện hệ thống trong `zalo_get_messages` / `zalo_wait_for_message`).

**`conversation_gone`** (engine 3.8.1), cho bên tiêu thụ giữ bản sao riêng các cuộc trò chuyện của tài khoản: một sự kiện
khi một cuộc trò chuyện không còn là của tài khoản, chỉ có id: `{event: "conversation_gone", accountId, threadId,
threadType: "dm"|"group", reason: "deleted"|"disbanded"|"left"|"removed", at}` (`at` theo ISO-8601 UTC). `deleted`: cuộc
trò chuyện bị xóa (trực tiếp, trên thiết bị khác của chủ, trong hàng đợi zCloud, hoặc do chính `zalo_conversation`
`delete` của server này); cùng một lần xóa thấy lại thì không báo nữa. `disbanded`, `left`, `removed` (bị xóa hoặc bị chặn
khỏi nhóm): một lần rời nhóm, báo ngay, trước khi dọn. `mcp start` gửi tới webhook (cùng bộ nhận có ký như sự kiện tin
nhắn) và bộ đệm trực tiếp; `listen` in ra và ghi vào JSONL và webhook.

Đây là khóa chính sách runtime **áp dụng ngay** (tenant < user < account), được đọc tại thời điểm mỗi lần rời nhóm,
không cần khởi động lại. Thấp nhất trước: mặc định, `storage.json` `groups.onLeave` rồi `accounts.<ownId>.groups.onLeave`,
`ZALO_GROUPS_ON_LEAVE[_<ownId>]`, rồi chính sách. **Chuyển `keep` -> `purge`** sẽ xóa các nhóm đã giữ tới nay ở lần kiểm
tra hạn mức/thời gian lưu giữ kế tiếp (`retention.purgeEvery`; `db purge`, hoặc `fleet purge` cho tài khoản đang dừng).
**Chuyển `purge` -> `keep`** chỉ áp dụng cho các lần rời nhóm sau này: **lịch sử đã xóa không bao giờ quay lại.**
`policy set` và admin API nói rõ điều này trong phản hồi (`notes`).

### Người dùng, giới hạn luôn-kết-nối và hiện diện theo nhu cầu

Một triển khai là **tenant > người dùng > tài khoản**, bằng các id mờ do CRM cấp (chữ, số, `-`, `_`; không bao giờ là
tên hay email). Một người dùng nằm ở `<CONFIG_DIR>/users/<userId>.json` (niêm phong, có số phiên bản, như tệp của
tenant): tenant của họ (đúng một), các tài khoản họ sở hữu, và chính sách riêng. **Mỗi tài khoản có đúng một người dùng
sở hữu**; người khác truy cập qua CRM. Một lần ghi đặt một tài khoản dưới hai người dùng, hoặc dưới hai tenant (qua người
dùng, hoặc qua danh sách cũ `quota.tenant.accounts`), bị từ chối với `409 MEMBERSHIP`. Tài khoản của một tenant là tài khoản của các người dùng của nó cộng danh sách cũ, nên hạn mức tính cho người sở
hữu. Thứ tự trong chính sách: tenant < người dùng < tài khoản.

Các khóa `presence` (trong `mcp-config.json` `presence`, `accounts.<ownId>.presence`, và chính sách, áp dụng ngay):

| Khóa | Mặc định | Ý nghĩa |
|---|---|---|
| `presence.mode` | `on-demand` (`always-on` với MCP stdio và `listen` chạy tiền cảnh in ra stdout) | `on-demand`: chỉ giữ socket khi có việc cần; `always-on`: thời gian thực |
| `presence.idleTimeout` | `5m` (tối thiểu `30s`) | không có nhu cầu trong khoảng này thì socket tạm nghỉ (park) |
| `presence.minConnected` | `60s` | không bao giờ tạm nghỉ sớm hơn sau khi kết nối |
| `presence.maxWakesPerHour` | `12` | vượt quá thì thời gian chờ nhân đôi mỗi lần thức (tối đa một giờ) |
| `presence.warmWait` | `10s` | một lệnh đọc cache chờ socket đang thức bao lâu |
| `presence.connectOnStart` | `true` | bắt kịp một lần khi khởi động, rồi tạm nghỉ |
| `presence.catchUpEvery` | `off` | bắt kịp định kỳ khi đang tạm nghỉ (vd. `6h`) |
| `presence.maxLeases`, `presence.leaseTtl`, `presence.leaseTtlMax` | `64`, `90s`, `600s` | lease của CRM cho mỗi tài khoản |
| `presence.waitHoldsSocket` | `true` | một `zalo_wait_for_message` / `/events/wait` đang chờ giữ socket (một gói có thể tắt; thời gian giữ được tính) |
| `presence.onKick` | `yield` | chỉ on-demand: khi một phiên khác **của cùng lần đăng nhập** (một bản sao khác của thông tin đăng nhập này, một tab thứ hai của cùng trình duyệt) lấy socket, nhường lại và từ chối mọi yêu cầu cho đến khi người dùng xác nhận `presence resume` (`yield`), hoặc dừng daemon với mã 3 (`exit`) |
| `presence.alwaysOn.maxPerUser` | `1` | chính sách tenant hoặc người dùng: số tài khoản luôn-kết-nối mỗi người dùng |
| `presence.alwaysOn.maxPerTenant` | không | chính sách tenant: số tài khoản luôn-kết-nối mỗi tenant |

`ZALO_PRESENCE_MODE[_<ownId>]` và `ZALO_PRESENCE_IDLE_TIMEOUT[_<ownId>]` nằm giữa các tệp và chính sách.

**Giới hạn hạ tài khoản cũ nhất.** Khi một lần ghi (tài khoản, người dùng hoặc tenant) làm một người dùng hay tenant
vượt giới hạn, hoặc giới hạn bị hạ, tài khoản trở thành luôn-kết-nối sớm nhất được đặt về `on-demand` (một lần ghi chính
sách cấp tài khoản bởi `presence-cap`, một dòng nhật ký `capDemoted`, và `demoted: [...]` trong phản hồi của admin
API). Việc kiểm tra chạy dưới một khóa của máy, nên hai lần ghi đồng thời không thể cùng vượt qua. Chỉ tính các tài khoản
trên máy này.

Admin API (thông tin xác thực riêng): `GET|PUT|PATCH /zalo/admin/policy/users/<userId>` với thân
`{tenant?, accounts?, policy?}`, và `GET /zalo/admin/presence/always-on` (tài khoản luôn-kết-nối theo người dùng và
tenant có giới hạn, so với giới hạn). CLI: `zalo-agent policy get|set|unset ... --user <userId>`; thành viên được đặt
bằng `policy set tenant <tenantId> --user <id>` và `policy set accounts <ownId,ownId> --user <id>`.

**Ai chạy on-demand.** `mcp start --http` và `listen --daemon` theo `presence.mode` (mặc định on-demand); MCP stdio và
`listen` chạy tiền cảnh in ra stdout luôn là always-on dù khóa nói gì. Socket đang tạm nghỉ thức dậy khi có một lệnh gọi
công cụ MCP, một `zalo_wait_for_message` / `GET /events/wait`, một lease của CRM (`/zalo/presence/leases`), một yêu cầu
CLI chuyển qua daemon (gửi tệp, một bước `sync`, `mcp wait`) và `presence wake`; sau `idleTimeout` không có gì thì lại tạm
nghỉ. Những gì đến khi đang tạm nghỉ được lấy lại từ hàng đợi offline của Zalo ở lần kết nối kế tiếp, gắn `catchUp: true`
(cả webhook): thời gian thực là gói always-on. `--no-self-heal` cùng on-demand bị từ chối khi khởi động (bắt kịp là cách
khoảng tạm nghỉ quay lại). Thay đổi chính sách của một khóa `presence.*` áp dụng ngay.

**Công cụ khi đang thức.** Mỗi công cụ MCP có một lớp: `none` (gửi, tra cứu) chạy ngay bên cạnh lần thức; `fresh` (đọc
cache: `zalo_get_messages`, `zalo_get_history`, `zalo_search_messages`, `zalo_list_conversations`, `zalo_coverage`) chờ
tối đa `warmWait` cho kết nối và lần bắt kịp, rồi trả lời kèm khối `presence: {state, catchUp, coveredUntil}`; `socket`
(`zalo_sync`, `zalo_forward_message`, gửi kèm tệp hoặc video) chờ tối đa `warmWait`, rồi báo lỗi có thể thử lại `WARMING`
(`retryAfterSec`); `wait` (`zalo_wait_for_message`) giữ socket trong lúc chờ (`waitHoldsSocket`). Một yêu cầu CLI chuyển
qua daemon cư xử như lớp `socket`. Daemon không bao giờ tạm nghỉ giữa chừng một bước sync đang chạy.

**Đã nhường (yielded) và đã bị đăng xuất (signed out).** Zalo chỉ giữ một lần đăng nhập web cho mỗi tài khoản: đăng nhập
QR trên bất kỳ trình duyệt nào sẽ thu hồi lần trước, còn điện thoại và ứng dụng Zalo trên máy tính chạy song song với máy chủ được. **Đừng mở tài khoản trên
trình duyệt khi đã có máy chủ giữ nó**; hãy đọc và trả lời trên điện thoại hoặc ứng dụng trên máy tính. Có hai trạng thái không tự hồi phục, và trong cả hai daemon **vẫn chạy** (trạng thái, admin API, thêm lại bằng QR vẫn hoạt
động) và **từ chối** mọi lệnh gọi công cụ, lease, lệnh chờ và yêu cầu CLI:

| Trạng thái (`account_state`) | Khi nào | Từ chối | Kết thúc bằng |
|---|---|---|---|
| `yielded` | on-demand, `onKick: "yield"`: một phiên khác của cùng lần đăng nhập lấy socket (đóng 3000) | `YIELDED` | người dùng đóng phiên đó và xác nhận: `zalo-agent presence resume --yes`, `POST /zalo/admin/presence/resume`, `POST /zalo/admin/accounts/<ownId>/presence/resume` của fleet controller, hoặc MCP `zalo_profile` `presence_resume` (theo confirmMode) |
| `signed_out` (presence `signed-out`) | mọi chế độ: Zalo từ chối lần đăng nhập đã lưu ba lần (một trình duyệt khác đăng nhập Zalo bằng QR) | `SIGNED_OUT` | thêm lại tài khoản bằng QR (`zalo-agent login`, hoặc thêm bằng QR qua fleet controller, sẽ khởi động lại daemon) |

Cả hai được gửi tới webhook, bộ đệm MCP, `/status` (`socket.state` `yielded` / `signed-out`, kèm cảnh báo), `/metrics`
và `presence status`. `ZALO_EXIT_ON_SIGNED_OUT=1` khiến daemon bị đăng xuất dừng với mã 4 (unit
systemd với `RestartPreventExitStatus=3 4` vẫn giữ unit ở trạng thái dừng). Always-on vẫn dừng với mã 3 khi bị đá, trừ
khi daemon `mcp start` always-on đang chạy một Zalo Bot thì ở lại chỉ cho bot (engine 3.11.0; `kicked`, `account_state`
có detail `botsOnly: true`): socket Zalo đóng và không bao giờ tự mở lại, mọi yêu cầu cần tài khoản bị từ chối với
`KICKED`, `kicked.json` vẫn được ghi như trước, và bot trả lời bằng một thông báo ([Zalo Bot](Zalo-Bot-(VN))); khởi
động lại thì lấy lại tài khoản (`start` của fleet controller với tài khoản đó sẽ khởi động lại nó).

**Daemon khởi động sau khi bị đá vẫn đứng ngoài Zalo cho tới khi được lấy lại** (engine 3.11.0). Khi `kicked.json`
(hoặc `revoked.json`, tệp mới hơn quyết định) của tài khoản còn đó, `mcp start` không đăng nhập và không mở kết nối
Zalo nào: nó phục vụ cổng của mình, trạng thái (`kicked` hoặc `signed_out`, `account_state` có detail
`heldAtStart: true`) và các Zalo Bot của nó, mọi yêu cầu cần tài khoản bị từ chối. Lấy lại phải làm rõ ràng: `start`
hoặc `restart` của fleet controller cho tài khoản đó, `fleet start|restart --take-back <accounts>`,
`ZALO_TAKE_BACK=1`, hoặc một lần đăng nhập hay thêm bằng QR.

**Nhiều tài khoản thức cùng lúc.** `ZALO_CONNECT_SLOTS` (mặc định `0`, không giới hạn; mẫu fleet `16`) giới hạn số daemon
trên máy đang thức cùng lúc: một lần thức giữ một suất (`<CONFIG_DIR>/connect-slots/`) cho đến khi lần bắt kịp đầu tiên
xong, tối đa 60 giây; `ZALO_CONNECT_SLOT_WAIT` (giây, mặc định `120`) là thời gian một lần thức chờ suất trước khi cứ
tiếp tục. Cả hai có dạng `_<ownId>`. `/status` và `/metrics` có `lastWakeMs` / `lastCatchUpMs`
(`zalo_presence_last_wake_seconds`, `zalo_presence_last_catch_up_seconds`) và thời gian kết nối được tính.

### Mức quyền: agent được làm gì (`routing.access`)

**Mức quyền (`routing.access`, tài khoản; engine 3.9.0, 3.11.0).** Agent nào được đọc và làm gì trong một cuộc trò
chuyện chỉ do các quy tắc Hành vi của chủ cho những người ở đó quyết định, như nhau cho Trợ lý và mọi agent được phân
công. Ai trả lời một tin (từ kích hoạt, `@agent` hoặc `#agent`, trả lời tin của nó, một luồng trong bảng, luồng mặc
định, người xử lý của Zalo Bot, chuyển giao của một quy tắc Trợ lý, agent quan sát, thông báo vắng) là chuyện giao tin,
không bao giờ cho hay lấy quyền: không gì được giao, nhận, sở hữu hay ràng buộc, và không gì còn mở (engine 3.11.0; tới
3.10 một tin được phân công mở một "cuộc gọi", một lượt thuê chính là quyền). Mỗi tin agent nhận mang **quy tắc của
người gửi** (mức của người gửi, bên dưới), và lệnh tool nêu tin mà nó trả lời (**`forMsgId`**) được quyết định theo đó:
**trong cuộc trò chuyện của tin** theo mức của người gửi (tin của chủ: mức của chủ); **ở nơi khác, và việc của cả tài
khoản**, chỉ những gì quy tắc của người đó cho phép bên ngoài: chủ theo mức của chủ, người gửi `full` thì `full`, người
khác thì không gì cả (`OUTSIDE_SENDER_RULE`). Điều này đúng cả trên khóa riêng của chủ.

**Lệnh tool không nêu tin nào: mọi kết nối đã đăng nhập đều làm thay chủ** (engine 3.11.0), theo mức của chủ, ở mọi
nơi, kể cả My Documents: khóa riêng của chủ, CLI và stdio của chủ, khóa API của bất kỳ agent nào, mọi lần đăng nhập
OAuth chủ đã duyệt (trên địa chỉ của tài khoản `/mcp` hay của một agent `/mcp/a/<slug>`), khóa của Trợ lý (có hay không
có header, bên dưới) và của mọi agent được phân công. Không kết nối nào vào được nếu chủ chưa duyệt, nên lệnh không nêu
tin nào là chính chủ đang làm việc; agent trả lời tin của người khác thì nêu tin đó (`forMsgId`) và bị giới hạn theo quy
tắc của người gửi. Ngoại lệ duy nhất là agent gắn với thông tin `open` (máy chủ không đòi token: ai vào được cũng là
agent đó): nó không bao giờ có quyền của chủ và, khi không nêu tin nào, chỉ được tra cứu: đọc ở mức cả tài khoản (tên,
hồ sơ, tra cứu), và danh sách cuộc trò chuyện chỉ hiện những cuộc mà quy tắc cho những người ở đó cho phép đọc (tin
nhắn riêng: nhóm của người kia; nhóm: quy tắc của nhóm; My Documents: không gì), không kèm nội dung tin. Khi đó đọc, tìm
hay gửi trong bất kỳ cuộc trò chuyện nào, kể cả My Documents, và mọi thay đổi tài khoản đều bị từ chối
**`FOR_MSG_REQUIRED`** (hãy nêu tin bạn đang trả lời). Kết nối không gắn agent trên máy chủ như vậy là người gọi của
chính máy chủ và làm thay chủ. Gửi vào My Documents khi trả lời một tin, hoặc từ kết nối của chủ, luôn được phép (đó là
báo cho chủ).

Các mức là các nhóm Hành vi của tài khoản, theo thứ tự, nhóm đầu tiên khớp người gọi được dùng:

```json
"access": {
  "groups": [
    {"id": "me", "who": "owner", "level": "full"},
    {"id": "vip", "who": "people", "users": ["<user id>"], "phones": ["0901234567"], "level": "reply"},
    {"id": "whole", "who": "labels", "labels": [{"id": "3", "text": "Khách sỉ"}], "level": "reply"},
    {"id": "team", "who": "everyone", "where": {"kind": "threads", "threads": ["<group id>"]}, "level": "full"},
    {"id": "dms", "who": "everyone", "where": {"kind": "dm"}, "level": "reply"},
    {"id": "all", "who": "everyone", "level": "read"}
  ],
  "default": "read"
}
```

- Mỗi nhóm hỏi **ai** viết tin và **ở đâu** (3.9.0). **`who`**: `owner` (danh sách chủ bên dưới; chủ luôn nhận mức của
  nhóm owner đầu tiên có `where` chứa cuộc trò chuyện, dù nó đứng ở đâu, `full` nếu không có), `people` (`users`, và
  `phones` tra qua tài khoản như `ownerPhones`), `labels` (`labels`, mỗi nhãn `{id, text}` hoặc phần chữ: nhãn Zalo trên
  tin nhắn riêng của người gửi, dù họ viết ở đâu; khớp theo id trước, như luồng khớp nhãn), `everyone`. **`where`**
  (mặc định `{"kind": "any"}`): `any`, `dm` (mọi tin nhắn riêng), `group` (mọi nhóm), `threads` (`threads`: các cuộc trò
  chuyện liệt kê, riêng hay nhóm đều được) hoặc `labels` (`labels`: cuộc trò chuyện có một trong các nhãn đó).
  **`who: "groups"`** kèm `groups` (id cuộc trò chuyện) vẫn được đọc như `who: "everyone"` với
  `where: {"kind": "threads"}`; cách viết này **đã lỗi thời** và không nhận `where`. **`level`**: `none`, `read`,
  `reply` hoặc `full`. **`default`**: mức của người gọi không khớp nhóm nào
  (`read` nếu không đặt). Tối đa 100 nhóm; `id` gồm 1 tới 64 chữ, số, `_` hoặc `-`. **Không có khối này thì chủ là
  `full`, mọi người gọi khác là `reply`** (được trả lời trong chính cuộc trò chuyện của họ, không gì ngoài đó). Khối không hợp lệ thì đóng chặt (không nhóm nào,
  `default: read`) và được ghi log.
- **Người gọi** của một tin: người kia trong tin nhắn riêng, người gửi trong nhóm (nếu không có thì chính nhóm); là chủ
  với tin của chính tài khoản và mọi người trong danh sách chủ.
- **Danh sách chủ** (một danh sách cho phân công, mức quyền, quy tắc và bot): chính tài khoản, `routing.owners` (các user
  id Zalo khác của chủ, và `bot:<tên bot>:<id>` cho id của chủ trên một Zalo Bot của tài khoản; tối đa 200), các id tìm
  được cho `routing.ownerPhones`, và `bots.<bot>.owners` của từng bot.
- **AI trên tài khoản khác của chủ không phải là chủ** (engine 3.9.2). Tin từ một tài khoản khác của chủ (một id trong
  `routing.owners` hoặc tìm được cho `routing.ownerPhones`, không bao giờ là chính tài khoản này) mà chữ bắt đầu bằng một
  dấu AI là tin của AI: `🤖` (mọi dấu mặc định của agent `🤖 <tên>:` và dấu riêng của Companion), một dấu trong
  **`routing.aiMarks`** (tối đa 200 dấu, mỗi dấu 1 đến 40 ký tự: dấu của các agent trên các tài khoản khác của chủ) hoặc
  dấu của một agent của chính tài khoản này. Tin đó không gọi ai (`route.by: "ai"`), không bao giờ có quy tắc của chủ, dù
  bật hay tắt phân công, và tin trả lời trích nó cũng không là cuộc gọi, nên hai tài khoản của cùng một chủ trong một cuộc trò
  chuyện không bao giờ trả lời nhau. Tin chủ tự gõ không có dấu và vẫn là của chủ. `zalo_inbox` `origin` trả lời, với các
  id tin nhắn, engine này có gửi chúng không.
- **AI không bao giờ là một người, trên mọi tài khoản của hệ thống** (engine 3.9.2). Mỗi tin AI gửi qua một tài khoản
  (của một agent hay Companion qua các công cụ, một tin tự trả lời khi vắng; không bao giờ là lời nhân viên được chuyển)
  là một sự kiện phân công **`aiSent`** (các id tin nhắn, không gì khác). Fleet controller báo ngay cho mọi daemon khác
  cùng máy và nhận các tin từ máy khác qua **`POST /zalo/admin/ai-sent`** `{msgIds}` (khoá quản trị), do một control
  plane chuyển tiếp. Tin đến do AI gửi qua một tài khoản khác mang **`ai`** (`{by: "owner"}` từ một tài khoản của chủ:
  không gọi ai; `{by: "service"}` từ tài khoản của người khác: không bao giờ là chủ). **Không có chuỗi AI nói với AI:**
  AI ở đây trả lời AI của tài khoản khác một lần; tin AI tiếp theo trong cuộc trò chuyện đó không gọi ai
  (`route.by: "aiLoop"`) cho tới khi một người viết vào đó. Tin có thể là của AI chờ tối đa 8 giây để nhận báo cáo về
  lần gửi đó; báo cáo đến sau khi tin đã được quyết định vẫn được tính, và lấy lại quyền của chủ mà quy tắc người gửi
  của tin đó đã cho (`forMsgId` nêu tin đó không còn làm thay chủ; engine 3.11.0).
- **Tin trả lời là một cuộc gọi** khi nó trích tin của một agent, hoặc một tin đã gọi agent đó (từ kích hoạt, tin trả
  lời agent, tin My Documents có gắn thẻ). Tin mà một luồng trong bảng, handler của Zalo Bot hay luồng mặc định giao cho
  agent thì không gọi ai: tin trả lời trích nó được phân công như mọi tin khác (engine 3.9.2). **Tin trả lời của chính
  chủ** (từ chính tài khoản hoặc các id khác của chủ) chỉ gọi một agent khi trích một tin agent đó đã gửi (engine
  3.17.0): chủ và các agent của chủ dùng chung tài khoản, nên khi chủ trích tin của chính mình, hoặc tin của một người đã
  gọi Companion (nhắc tên chủ, một `#thẻ`), là chủ đang trả lời mọi người, không phải một cuộc gọi. Tin agent đã gửi
  được nhận ra theo `msgId`, hoặc theo `cliMsgId` khi tin được trích không có `msgId`. Tin trả lời của người khác gọi
  như trên.
- **Companion chuyển một tin cho agent khác** (engine 3.17.0): thay vì tự trả lời một tin thuộc về một agent khác của
  tài khoản (tin nối tiếp tin của agent đó, việc mà một hướng dẫn giao cho nhóm đó), Companion gọi `zalo_inbox`
  `handoff` (`threadId`, `msgId`, `to`, `reason` tùy chọn). Tin gốc vào hàng đợi của agent đó như được định tuyến cho
  nó (`route.by: "handoff"`, `route.handoff: {from, reason}`, `call.by: "handoff"`, giữ nguyên quy tắc của người gửi),
  để agent đó trả lời với tư cách của chính nó; không gì được gửi vào cuộc trò chuyện, và tin trả lời trích tin đó sau
  đó tới agent đó. Agent ngoại tuyến thì tin chờ nó, và người gửi được báo vắng mặt như với mọi tin được định tuyến
  cho nó. Chỉ kết nối của chính Companion được chuyển, khi routing bật, cho một agent khác đang bật, một tin còn trong
  bộ đệm do người khác viết, mỗi tin một lần; bị từ chối với `NOT_COMPANION`, `ROUTING_OFF`, `SELF`, `UNKNOWN_AGENT`,
  `AGENT_OFF`, `UNKNOWN_MESSAGE` hoặc `ALREADY_HANDED_OFF`.
- **Một lệnh tool cần gì**: đọc cần `read`; gửi, chuyển tiếp, thả cảm xúc, thu hồi, đang gõ và đánh dấu đã đọc cần
  `reply`; mọi thứ thay đổi tài khoản hay cuộc trò chuyện cần `full`. Bảng tin của một cuộc trò chuyện xét theo từng
  action (engine 3.16.3): `zalo_reminder` `list`, `info`, `responses`, `zalo_note` `list` và `zalo_poll` `info` cần
  `read`; `zalo_reminder` `create` (trong tin nhắn riêng hay nhóm) và `answer` (engine 4.3.0), `zalo_note` `create` và `zalo_poll` `create`,
  `vote`, `unvote`, `add_options`, `share` cần `reply`; `zalo_reminder` `edit`, `remove`, `zalo_note` `edit`,
  `remove`, `pin_item`, `unpin_item` (ba action này từ engine 4.3.0), `pin_message`, `unpin_message` và `zalo_poll` `lock` cần `full` (`remove` và `lock` còn được hỏi lại trước). Mọi tool
  và danh sách dùng cùng một quyết định: cuộc
  trò chuyện mà lệnh nêu được kiểm ở đó (tin nhắn, bình chọn hay nhắc hẹn nêu không kèm cuộc trò chuyện thì theo cuộc bộ
  nhớ đệm biết; cuộc bộ nhớ đệm không biết bị từ chối trừ khi bên gọi có quyền của chủ: `OUTSIDE_SENDER_RULE`,
  `FOR_MSG_REQUIRED` hoặc `CALLER_LEVEL`); lệnh không nêu cuộc nào là việc
  của cả tài khoản (hồ sơ, bạn bè, tra cứu); các danh sách và tìm kiếm (`zalo_list_conversations`, `zalo_list_threads`,
  `zalo_search_threads`, `zalo_search_messages`, các danh sách của `zalo_conversation`) được lọc theo những gì người gọi
  được đọc (`zalo_search_messages`, có nội dung tin trong kết quả, cần `forMsgId` với kết nối không phải của chủ: agent
  trên máy chủ không đòi token), kể cả cuộc trò chuyện Zalo Bot (`zb:`).
- **Từ chối** (không gì tới Zalo): `CALLER_LEVEL` (mức không cho phép), `OUTSIDE_SENDER_RULE` (ngoài cuộc trò chuyện
  của tin đã nêu, quy tắc của người gửi không tới), `UNKNOWN_MESSAGE` (`forMsgId` đã nêu không được biết ở đây),
  `FOR_MSG_REQUIRED` (agent trên máy chủ không đòi token không nêu tin nào mà đòi nội dung một cuộc trò chuyện, gửi tin
  hay thay đổi). Mỗi lần là một sự kiện `refusedSend` kèm `code`. `OUTSIDE_CALL` và `CALL_CLOSED` không bao giờ được
  gửi nữa từ engine 3.11.0.
- **Trên mỗi tin** agent đọc: **`call: {id: null, level, owner, group, callerId, by, forMsgId}`**, quy tắc của người gửi
  như khi tin tới agent này: `level` là mức của người gửi, `by` là cách tin tới nó (`trigger`, `rule`, `observe`,
  `absence`, `pass`, `companion`, ...), `forMsgId` là `msgId` của tin; `id` luôn là null (giữ thêm một phiên bản cho
  client cũ). Không giới hạn theo vai trò: agent quan sát, agent báo vắng và chuyển giao nhận đúng mức của người gửi
  (chuyển giao không còn nâng `read` lên `reply`). Webhook và bộ đệm mang của mọi agent dưới dạng
  **`calls: {<slug>: {...như trên}}`**. Khi tắt phân công, Trợ lý của tài khoản (agent loại `companion`, đang bật) vẫn
  nhận mọi tin kèm quy tắc của người gửi.
- **Mọi tool nhận `forMsgId` tùy chọn** (engine 3.11.0): tin mà lệnh tool trả lời, quyết định theo quy tắc của người
  gửi tin đó (ở trên), cả trên khóa riêng của chủ. Engine nhớ kết quả quy tắc của mỗi tin chỉ trong bộ nhớ, nếu không thì
  tính lại từ bộ nhớ đệm (sau khi khởi động lại chỉ tin của chính tài khoản mà không agent nào gửi mới được tính là của
  chủ). **`callId`** (3.9 tới 3.10) không còn là đầu vào của tool từ engine 4.0.0: hãy gửi `forMsgId`; chỉ
  `zalo_inbox` còn đọc nó. `zalo_inbox` `whoami` trả `calls: []` và lệnh không nêu tin nào làm thay ai (`actsFor`: `owner` với mọi kết nối đã
  đăng nhập, `rules` với agent trên máy chủ không đòi token).
- **Việc riêng của Trợ lý** (engine 3.9.1): một yêu cầu từ Trợ lý của tài khoản (agent loại `companion`) trên khóa riêng
  của nó có header **`X-Zalo-Call: none`** là việc hệ thống của runtime (tên của tài khoản và của chủ, My Documents của
  chủ, danh sách cuộc trò chuyện cho các bản tóm tắt, thông báo cho chủ, việc của chủ) và làm thay chủ. Từ engine 3.11.0
  khóa của Trợ lý làm thay chủ cả khi không có header (mọi kết nối đã đăng nhập đều vậy, khi không nêu tin nào), nên
  header không đổi gì về quyền của chủ; nó vẫn được giữ và vô hại. Header chỉ được chấp nhận từ kết nối riêng của Trợ
  lý; yêu cầu khác có header này vẫn là yêu cầu thường, và yêu cầu nêu `forMsgId` luôn được quyết định theo quy tắc của
  người gửi tin đó.
- **Không gì để đóng** (engine 3.11.0): `zalo_inbox` `calls` trả `[]` và `done` không đổi gì (cả hai còn được nhận thêm
  một phiên bản); `@end` của chủ không kết thúc gì; không có dừng an toàn, vì không gì còn mở.
- **Giữ qua khởi động lại**: trạng thái phân công (`routing-state.json`, phiên bản 3) giữ tin nào đã phân cho ai và hộp
  thư nhân viên, không gì về quyền. Trạng thái phiên bản 2 (3.9 tới 3.10) vẫn đọc được và các cuộc gọi đang mở trong đó
  bị bỏ. Trạng thái của 3.8 (phiên bản 1) vẫn đọc được: giữ tin nào đã phân cho ai và hộp thư nhân viên; bỏ các quyền
  cuộc trò chuyện vĩnh viễn, nhận việc, tạm dừng và tập trung. Tệp `owner-proofs.json` còn sót được xóa.
- Các sự kiện phân công `callOpened` và `callClosed` không còn được phát (engine 3.11.0).

### Ai gọi ai (engine 4.0.0)

Với `routing.enabled: true` engine quyết định một lần ai trả lời một tin. Trước hết là các **lệnh gọi**, rồi bảng luồng,
người xử lý của Zalo Bot và luồng mặc định. Engine 4.0.0 đổi các lệnh gọi:

- **Agent được phân công chỉ được gọi bằng từ kích hoạt của các luồng tới nó** (`word` và `words` của luồng: `@từ` ở vị
  trí gọi, `#từ` ở vị trí gọi hoặc, khi không từ nào ở vị trí gọi nêu một người xử lý, ở bất kỳ đâu ngoài ngoặc kép).
  Tên ngắn của nó (`@dev`, `#dev`) là địa chỉ MCP và không gọi ai, kể cả từ chủ, và các tên ghi cho nó trong
  `routing.callNames` không gọi ai. `routing.callNames` và `routing.callForms` chỉ áp dụng cho Trợ lý (Companion) của
  tài khoản. Trong My Documents, người xử lý `agent:<slug>` vẫn nhận các tên của agent đó. `@agents` liệt kê mỗi agent
  kèm từ kích hoạt của nó và Trợ lý kèm tên gọi của nó.
- **Trong nhóm, lệnh gọi gõ tay cần nhắc thật tới tài khoản trước.** Từ bất kỳ ai ngoài chính tài khoản (kể cả các tài
  khoản khác của chủ), từ kích hoạt, tên gọi hay `#từ` chỉ được tính khi tin mang một đoạn mention Zalo của tài khoản
  này (`@TàiKhoản #dev …`); gõ trên chính tài khoản thì chỉ cần từ kích hoạt. Lệnh gọi không được tính thì tin là tin
  không gọi ai (bảng luồng và mặc định, không bao giờ `by: "trigger"`). Tin trả lời trích tin của một người xử lý không
  cần nhắc.
- **Trong tin nhắn riêng** không cần nhắc và ai cũng gọi được: Trợ lý bằng tên gọi của nó (nó được làm gì là theo mức
  Hành vi của người gửi), một agent khi `who` của từ kích hoạt cho người gửi dùng. Tin của chính tài khoản trích tin của
  một người xử lý trong tin nhắn riêng (ngoài My Documents) là chủ trả lời người ở đó, không phải lệnh gọi.
- **`routing.mentionCalls` mặc định là `{self: false, all: true}`**: nhắc tới tài khoản không còn gọi Trợ lý trừ khi
  bật `self` ("Để trợ lý trả lời"), và @All của người khác gọi nó (nó đọc cuộc trò chuyện và có thể không nói gì). @All
  của chính chủ không bao giờ gọi. Nhắc tới tài khoản vẫn mở lệnh gọi gõ sau nó. Đặt `{"self": true, "all": false}` để
  giữ cách của 3.x.
- **Agent bị tắt chuyển tin cho Trợ lý trước**: sau danh sách `fallback` riêng của luồng, Trợ lý của tài khoản (khi đang
  bật) nhận tin, trước đích của luồng mặc định. `route.by` vẫn là `fallback` kèm `route.before`; `call.by` của Trợ lý là
  lệnh gọi vốn có của tin (`trigger`, `mention`, `reply`, …) kèm `call.before` nêu agent đó.
- **Kết nối không gắn với agent nào thấy mọi tin** khi bật phân luồng (khóa của chính chủ, CLI hay stdio của tài
  khoản), đã phân hay chưa.
- **Tên mà trợ lý của hai chủ cùng dùng thì không gọi ai.** Trong nhóm mà trợ lý của một chủ khác dùng một tên của một
  người xử lý của tài khoản này (cả hai Trợ lý đều tên "AI"), lời gọi gõ tay `@AI …`, `#AI` hay `AI, …` không gọi ai ở
  đây và tin mang `route.ambiguous: {name}`; nhắc thật tới tài khoản, tin trả lời tin của một agent và từ kích hoạt của
  luồng vẫn gọi.
- **Giọng theo người nghe: `routing.agents[i].voice` và `routing.access.groups[j].voice`** (`assistant` hoặc `me`).
  Agent nói với mọi người trừ chủ theo `voice` của nó: `assistant`, là trợ lý của chủ, có dấu của nó ở đầu
  (`🤖 <tên>:` hoặc `mark` riêng), hoặc `me`, là chính chủ, không có dấu. `voice` của một nhóm Hành vi thắng cho những
  người gửi thuộc nhóm đó; với chủ luôn là `assistant`. `call` của mỗi người xử lý mang `voice`, và tin gửi trả lời một
  tin (`forMsgId`) được gắn dấu theo giọng với người gửi đó. Agent không có `voice` giữ đúng điều `routing.marks` và
  `markDisplay` nói (cả hai vẫn được nhận, ánh xạ khi đọc).
- **Tin tiếp nối của Zalo Bot** (`bots.<name>.followUpMinutes`, mặc định 15, 0 là tắt, tối đa 120): trong cuộc trò
  chuyện của bot, tin không gọi ai đi tới agent vừa trả lời người đó ở đó trong khoảng thời gian này
  (`route.by: "followUp"`), vì Bot API không cho dữ liệu trả lời. Tên hiển thị của bot (`bots.<name>.name`) được bỏ khỏi
  lời gọi trong nhóm ("@Bot Shop #dev …" gọi `dev`). Xem [Zalo Bot](Zalo-Bot-(VN)).

### Thương hiệu trên các trang trình duyệt (`pages.brand`) (engine 3.9.0)

Các trang bảo mật dùng một lần (đồng ý cho ứng dụng kết nối, duyệt một thao tác, mã PIN trò chuyện ẩn) có phần đầu trang
mang biểu tượng và tên sản phẩm, và tên đó đứng sau tiêu đề trang. Khi chưa đặt, đó là **zalo-agent-cli** với biểu
tượng bong bóng chat, và tiêu đề là tiêu đề riêng của trang. Một hệ thống phục vụ engine dưới tên sản phẩm của mình đặt
`pages.brand` trong chính sách chạy (tenant < người dùng < tài khoản, áp dụng ngay: trang kế tiếp hiện nó):

```json
{ "pages": { "brand": { "name": "Example Desk", "mark": "<svg viewBox=\"0 0 32 32\">...</svg>", "color": "#0068ff", "colorDark": "#4d94ff" } } }
```

| Trường | Giá trị |
|---|---|
| `name` | bắt buộc: văn bản thuần, 1-40 ký tự, hiện ở đầu trang và sau tiêu đề (" · Example Desk") |
| `mark` | không bắt buộc: một tài liệu SVG (`<svg ...>...</svg>`, tối đa 16 KB) hoặc một URI `data:image/(svg+xml\|png\|webp\|jpeg\|gif)` (tối đa 48 KB). Được lưu dưới dạng URI `data:` và luôn hiện như một ảnh, nên không gì bên trong được chạy hay tải; CSP của trang khi đó cho phép `img-src data:`. Chưa đặt: biểu tượng mặc định |
| `color`, `colorDark` | không bắt buộc: `#rgb` hoặc `#rrggbb`, màu thương hiệu của đầu trang, nút và liên kết ở giao diện sáng và tối (chỉ có `color` thì dùng cho cả hai). Chưa đặt: màu xanh mặc định |

`zalo-agent policy set pages.brand '{"name":"Example Desk"}'` đặt giá trị; `policy unset pages.brand` trở về mặc
định. Giá trị không đúng các dạng trên bị từ chối, kèm tên trường sai. Trang đăng nhập QR giữ mặc định.

### Ứng dụng đã kết nối và khóa API: dùng lần cuối và tự dọn (engine 3.9.0)

- **Dùng lần cuối và tự dọn** (engine 3.9.0; hành vi cố định, không có cài đặt), cho các ứng dụng đã kết nối (grant và client OAuth, `/zalo/admin/access/<ownId>/oauth/...`) và khóa API (`/zalo/admin/access/<ownId>/api-keys`). Mỗi grant có `lastUsedAt` (lần cuối một access
  token mở `/mcp` hoặc làm mới; `null`: chưa dùng từ khi được duyệt), mỗi client và khóa API cũng có `lastUsedAt`, ghi
  nhiều nhất mỗi giờ một lần, không ghi theo từng lệnh. Daemon đang chạy dọn ngay sau khi khởi động rồi mỗi ngày: grant
  không dùng 30 ngày bị thu hồi, client tự đăng ký (`dynamic`) không còn grant nào và không dùng 30 ngày bị xóa (client
  tạo tại đây hoặc cấu hình sẵn thì không bao giờ), khóa API không dùng 90 ngày bị thu hồi trừ khi có `keep`. Mỗi mục có
  `removeAfter`, thời điểm nó bị gỡ nếu không dùng lại (`null`: không bao giờ), để console báo trước. Mỗi lần gỡ là một
  dòng trong nhật ký audit chính sách (chỉ id) và một mục trong `GET /zalo/admin/access/<ownId>/removals` (và `removals` của bản tổng hợp), mới
  nhất trước, giữ 90 ngày: `{at, kind: grant|client|apiKey, id, reason, clientId, name, agent, lastUsedAt}`, `reason` là
  `unused`, `expired` (grant có refresh token đã hết hạn: cũng là không dùng) hoặc `replaced`. Một ứng dụng đăng ký lại
  với cùng tên và cùng redirect URI, không có secret (URI http loopback với cổng bất kỳ), nhận lại client cũ của nó, và
  grant nó nhận sau đó thay thế (thu hồi) grant cũ của nó cho cùng agent (`reason: replaced`); vì vậy cùng một ứng dụng
  đăng nhập trên hai máy cho cùng agent chỉ giữ một lần đăng nhập.
- Khóa API tạo với **`keep`** (`POST .../api-keys` `{label, expiresAt?, keep?}`, hoặc `PUT .../api-keys/<keyId>` `{keep}`) không bao giờ bị gỡ vì không dùng.

### Gia hạn phiên đăng nhập đã lưu (`session.renew`)

Engine 3.0.1. Một lần đăng nhập QR kéo dài khoảng 90 ngày và Zalo không bao giờ tự gia hạn: chỉ một lần quét QR mới bằng điện thoại
của tài khoản mới gia hạn được. Một máy chủ `mcp start --http` có địa chỉ công khai (`publicUrl`, `--public-url`,
`ZALO_MCP_PUBLIC_URL[_<ownId>]`) tự lo việc này. Trong vòng `daysBefore` ngày trước khi hết hạn, nó mở một **liên kết
gia hạn**, trang đăng nhập QR dùng một lần tại `<publicUrl>/zalo/qr/<token>` trên chính cổng HTTP của nó, và đưa liên
kết vào các sự kiện `session_expiring` dưới tên `renewUrl` (kèm `renewExpiresAt`). Một liên kết sống `linkTtl`; khi hết,
một liên kết mới được mở và thêm một `session_expiring` mang nó được gửi, mặc định mỗi ngày, cho đến khi đăng nhập được
gia hạn. Sự kiện mốc 14 ngày vẫn được gửi, không kèm liên kết.

| Khóa (`session.renew.*`) | Mặc định | Ý nghĩa |
|---|---|---|
| `enabled` | `true` | `false` (hoặc `ZALO_SESSION_RENEW[_<ownId>]=off`): không mở liên kết; các sự kiện giữ như cũ |
| `daysBefore` | `7` | mở liên kết từ bấy nhiêu ngày trước khi hết hạn (1-14; `ZALO_SESSION_RENEW_DAYS[_<ownId>]`), và cả sau khi đã hết hạn |
| `linkTtl` | `"24h"` | thời gian sống của một liên kết (10m-7d) |

Các lớp: `mcp-config.json` `session.renew` < `accounts.<ownId>.session.renew` < biến môi trường < chính sách chạy
(`session.renew.*`, áp dụng ngay). `zalo-agent session renew [--account <id>] [--fresh]` mở một liên kết bằng tay.
Không có địa chỉ công khai thì không liên kết nào đến được điện thoại: sự kiện mang `renewHint` thay vào đó. `listen`
không phục vụ trang nào nên không mở liên kết.

Trang xin Zalo một mã mới khi được mở, cho biết nó gia hạn tài khoản nào (tên và id), và chỉ cần quét rồi xác nhận
trên điện thoại của tài khoản đó. Lần đăng nhập giữ device id đã lưu của tài khoản, nên hàng đợi offline của Zalo vẫn
tiếp tục. Một lần quét bằng **tài khoản khác** bị từ chối trước khi phiên của nó được mở, và trang nói rõ điều đó. Khi
thành công, máy chủ lưu lần đăng nhập mới, được niêm phong bằng keyring của tài khoản, chuyển sang nó **ngay tại chỗ**
(không khởi động lại; daemon đang `signed_out` hoặc `yielded` quay lại, daemon đang tạm nghỉ giữ nó cho lần thức kế
tiếp) và gửi `session_renewed` `{event, accountId, expiresAt, daysLeft, deviceKept, at}`; liên kết khi đó đã dùng xong.
Token là 128 bit ngẫu nhiên chỉ nằm trong bộ nhớ (khởi động lại thì mở liên kết mới, liên kết cũ chết) và không bao giờ
được ghi log; trang có `no-store`, `nosniff`, `no-referrer`, không cho nhúng khung, CSP theo nonce, tối đa 120 yêu cầu
mỗi phút (sau đó 429) và 12 lần đăng nhập QR mỗi giờ. `fleet status` hiện `renewing` ở cột LOGIN ENDS khi có liên kết
đang mở.

---

## 2. Tra cứu

### Biến môi trường

Dấu "có" ở cột `_<ownId>` nghĩa là tên đó còn tồn tại với id tài khoản nối vào cuối (quy tắc 2 ở trên).

| Biến | `_<ownId>` | Ý nghĩa | Cờ | `mcp-config.json` |
|---|:-:|---|---|---|
| `ZALO_CONFIG_DIR` |  | gốc: `accounts.json`, `mcp-config.json`, credentials. Mặc định `~/.zalo-agent-cli` | `--config-dir` |  |
| `ZALO_CREDENTIALS_DIR` |  | tệp credentials. Mặc định `<CONFIG_DIR>/credentials` | `--credentials-dir` |  |
| `ZALO_DATA_DIR` (bí danh `ZALO_DB_DIR`) |  | cơ sở dữ liệu và tệp chạy theo tài khoản. Mặc định `<CONFIG_DIR>/accounts` | `--data-dir` |  |
| `ZALO_MEDIA_DIR` |  | thư mục gốc media tải về | `--media-dir` | `media.downloadDir` (chỉ MCP server) |
| `ZALO_OA_DIR` |  | credentials Official Account. Mặc định `~/.zalo-agent` | `--oa-dir` |  |
| `ZALO_OA_APP_SECRET`, `ZALO_SOCIAL_APP_SECRET` |  | app secret cho `oa login` / `oa init`, và cho `social setup` / `social login`, khi không truyền `--secret` (cờ hiện ra trong danh sách tiến trình). Không có cả hai thì hỏi tại một dấu nhắc không hiện ký tự trong terminal | `--secret` |  |
| `ZALO_BOT_TOKEN`, `ZALO_BOT_WEBHOOK_SECRET`, `ZALO_BOT_API_BASE` |  | Zalo Bot: token mà `bot login` lưu (nếu không có thì `--token-stdin` hoặc lời nhắc không hiện ký tự; không bao giờ là cờ), secret mà `bot webhook set` đăng ký (nếu không có thì `--secret-stdin`, nếu không thì tạo mới và hiện một lần), và địa chỉ Bot API khác (Mặc định: `https://bot-api.zaloplatforms.com`; https, hoặc http trên host loopback). Token được niêm phong trong `<ZALO_OA_DIR>/bots/bots.json`. Xem [Zalo Bot](Zalo-Bot-(VN)) (engine 3.7.0) | | |
| `ZALO_ACCOUNT` |  | tài khoản cho lệnh chạy một lần | `--account` |  |
| `ZALO_ENV_FILE` |  | thêm một `.env` để nạp | `--env-file` |  |
| `ZALO_MCP_HTTP_PORT` | có | phục vụ HTTP/HTTPS trên port này thay vì stdio | `--http` | `httpPort` |
| `ZALO_MCP_HOST` | có | địa chỉ bind. Mặc định `127.0.0.1` | `--host` | `host` |
| `ZALO_MCP_AUTH_TOKEN` | có | bearer token cho `/mcp` và `/events/wait` | `--auth` (hiện trong `ps`; nên dùng biến) |  |
| `ZALO_MCP_TLS_CERT`, `ZALO_MCP_TLS_KEY` | có | phục vụ HTTPS; có cả hai hoặc không có | `--cert`, `--key` | `tls.cert`, `tls.key` |
| `ZALO_MCP_OAUTH_CLIENT_ID`, `ZALO_MCP_OAUTH_CLIENT_SECRET` | có | OAuth client chính (§3.4). Đặt secret là bật OAuth; secret chỉ xác thực client đó tại `/token` và không phải bearer token (từ 3.0.1). `--auth` không bao giờ là client secret | `--client-id`, `--client-secret` | `oauth.clientId`, `oauth.clientSecret` |
| `ZALO_MCP_OAUTH_REDIRECT_URIS` | có | các callback URL của client chính, ngăn bởi dấu phẩy (`https://claude.ai/api/mcp/auth_callback`). So khớp chính xác, trừ URL `http://127.0.0.1`, `[::1]` hoặc `localhost` khớp với mọi port; chỉ `https`, hoặc `http` trên loopback | | `oauth.redirectUris` |
| `ZALO_MCP_OAUTH_DYNAMIC_REGISTRATION` | có | `true` mở `/register` (RFC 7591) và bật OAuth: client tự đăng ký (Claude Code, MCP Inspector). Mặc định `false` | | `oauth.allowDynamicRegistration` |
| `ZALO_MCP_OAUTH_SECRETS_AS_BEARER` | có | `true` giữ hành vi 3.0.0: client secret đã cấu hình cũng dùng được làm bearer token cho `/mcp`. Mặc định `false` | | `oauth.secretsAsBearer` |
| `ZALO_MCP_PUBLIC_URL` | có | địa chỉ công khai duy nhất của server khi đứng sau reverse proxy hoặc TLS (`https://zalo.example.com`, có thể kèm base path như `https://zalo.example.com/a/<ownId>`): endpoint MCP, OAuth issuer, và link tới trang nhập bảo mật dùng một lần (`/zalo/secure/<token>`) và trang đăng nhập QR (`/zalo/qr/<token>`). Phải là `https`, trừ `http` trên `localhost`, `127.0.0.1` hoặc `[::1]`; không có query hay fragment; dấu `/` cuối bị bỏ. Giá trị sai quy tắc làm server từ chối khởi động. Không đặt: link dùng địa chỉ của chính server và chỉ metadata OAuth còn suy từ header `Host` của request | `--public-url` (`mcp start`, `login`, `account login`) | `publicUrl` |
| `ZALO_MCP_ISSUER_URL` | có | tên cũ (deprecated) của `ZALO_MCP_PUBLIC_URL`, vẫn được đọc sau mọi nguồn `publicUrl`, kèm một ghi chú mỗi tiến trình | `--issuer-url` (deprecated) | `oauth.issuerUrl` (deprecated) |
| `ZALO_WEBHOOK_URL` | có | POST mỗi tin nhắn đến tới đây | `-w`, `--webhook` | `webhook` |
| `ZALO_WEBHOOK_SECRET` | có | ký webhook (`Authorization: Bearer` + `X-Zalo-Signature: sha256=…`) | `--webhook-secret` (hiện trong `ps`) | `webhookSecret` |
| `ZALO_WEBHOOK_BATCH_SIZE` | có | số sự kiện mỗi POST webhook, 1–100. Mặc định 1: mỗi sự kiện một POST | | `webhookBatchSize` |
| `ZALO_WEBHOOK_MAX_AGE` | có | thời gian thử lại một sự kiện chưa giao được trước khi chuyển vào dead-letter (`6h`, `24h`; tối thiểu `1m`). Mặc định `24h` | | `webhookMaxAge` |
| `ZALO_MCP_CONFIRM_MODE` | có | ai xác nhận một thao tác không hoàn tác được của tool (thu hồi, xóa, rời nhóm, …): `agent` (mặc định; bên gọi gửi `confirm: true`), `human` (server tự hỏi người dùng: qua MCP form elicitation khi chạy stdio, còn lại qua một trang duyệt dùng một lần có link trong kết quả, dùng được cả qua HTTP) hoặc `off` (không hỏi; `zalo_write` vẫn cần `confirm`) | | `confirmMode` |
| `ZALO_MCP_HIDDEN_CHATS` | có | MCP server cho thấy gì về các cuộc trò chuyện ẩn: `exclude` (mặc định: bỏ khỏi mọi danh sách, tìm kiếm, lịch sử và sự kiện), `contentless` (bỏ khỏi danh sách; sự kiện trong đó chỉ đến dưới dạng `{event, hidden: true}`, không có thread id hay nội dung) hoặc `include` (hiện như mọi cuộc khác: giao chúng cho agent) | | `hiddenChats` |
| `ZALO_MCP_ALLOW_PIN_ARGUMENT` | có | `true` cho phép các tool trò chuyện ẩn nhận mã PIN qua input `pin`. Mặc định `false`: input bị ghi vào log của MCP client và ngữ cảnh của mô hình. Chỉ dành cho client không phải AI | | `allowPinArgument` |
| `ZALO_MCP_OWN_MY_DOCUMENTS` | có | `true` chuyển tin nhắn chính tài khoản gửi trong My Documents của mình (Cloud của tôi, `me`) tới agent: `zalo_get_messages`, `zalo_wait_for_message`, notifier và webhook, mỗi tin có `isSelf: true`, để chủ tài khoản trò chuyện với trợ lý ở đó. Mọi tin tự gửi khác vẫn bị bỏ, và tin trả lời của chính agent qua `zalo_send_message` không quay lại agent. Mặc định `false`: không tin tự gửi nào tới agent (engine 3.3.1) | | `ownMyDocuments` |
| `ZALO_MCP_READ_MARKS` | có | agent và add-on làm việc trên tài khoản có được tự đánh dấu đã đọc các cuộc trò chuyện trên Zalo không: `off` (mặc định) để mọi cuộc vẫn chưa đọc cho chủ tài khoản trên điện thoại và máy tính, `on` cho tài khoản tự động hoàn toàn. Dù thế nào engine cũng không tự đánh dấu đã đọc: `zalo_conversation` `read` và `seen` chỉ đánh dấu khi được gọi, và cho biết thiết lập (`readMarks`, `readMarksSource`). `zalo_mark_read` là con trỏ cục bộ, không đánh dấu gì trên Zalo. CLI không đọc biến này (`conv read` và `msg seen` cần `--read`; engine 3.8.0) | | `readMarks` |
| `ZALO_MCP_APPROVAL_SECRET` | có | trang duyệt (`confirmMode: "human"`) hỏi thêm gì ngoài một cú bấm, để một agent mở được link cũng không tự duyệt được hành động của chính nó: `pin` (mã PIN trò chuyện ẩn, có khóa tạm khi sai), `password` (mật khẩu xác nhận đặt bằng `zalo-agent mcp approver set`, chỉ lưu dạng băm scrypt có salt), `none` (bấm là duyệt: yếu hơn) hoặc `auto` (mặc định: mật khẩu xác nhận khi đã đặt và link đi qua agent, nếu không thì không hỏi gì và kết quả ghi `approverSecret: false`) | | `approval.secret` |
| `ZALO_MCP_CLIENT_EVENTS` | có | (engine 4.1.0) `true` thêm vào bộ đệm trực tiếp những gì một ứng dụng chat cần: các tin chính tài khoản gửi (`isSelf: true`) và các sự kiện `reaction`, `read_state`; từ engine 4.3.0 có thêm ai đang soạn tin và những gì đổi trên thiết bị khác, xem [Sự kiện cho ứng dụng chat](#sự-kiện-cho-ứng-dụng-chat-clientevents-engine-430). Chúng chỉ tới kết nối của chính chủ tài khoản không gắn với agent nào và `mcp wait --client-events`; agent, Trợ lý và webhook nhận đúng như trước. Mặc định `false` | | `clientEvents` |
| `ZALO_MCP_PREAPPROVE_VOICE_TO_TEXT` | có | (engine 4.1.0) `true` cho `zalo_write` `voice-to-text`, và không lệnh ghi nào khác, chạy với `confirm: true` của chính lệnh gọi mà không hỏi người. Mặc định `false` | | `preapproveVoiceToText` |
| `ZALO_MCP_APPROVAL_DELIVER` | có | link của trang duyệt hoặc trang PIN được gửi đi đâu: `result` (mặc định: trong kết quả của tool), `webhook` (chỉ gửi tới webhook MCP, dạng sự kiện `approval_requested`; kết quả của tool không có link) hoặc `both` | | `approval.deliver` |
| `ZALO_MCP_MEDIA_DELIVER` | có | cách `zalo_view_media` trả media đã lưu, cho mọi loại (`link`) hoặc theo từng loại (`photo=inline,video=link`): `inline` (nội dung image/audio của MCP), `link` (`<publicUrl>/zalo/media/<token>`) hoặc `tempfile` (bản giải mã riêng tư trên máy này). Ghi đè `media.deliver` theo từng loại; `deliver` của chính lời gọi được ưu tiên hơn | | `media.deliver` |
| `ZALO_MCP_MEDIA_LINK_AUTH` | có | ai được tải link media: `bearer` (yêu cầu kèm `Authorization` của máy chủ này: `--auth`, `ZALO_MCP_AUTH_TOKEN` hoặc token OAuth), `capability` (chỉ cần link, giới hạn `media.capability.maxClients` địa chỉ client khi ra ngoài máy này) hoặc `auto` (mặc định: `bearer` khi `publicUrl` là máy khác, ngược lại `capability`) | | `media.linkAuth` |
| `ZALO_MCP_ADMIN_TOKEN_FILE` | có | tệp chứa token của admin API (ít nhất 16 ký tự): credential của systemd, mount giải mã bằng KMS. Đọc khi khởi động. Admin API cũng nhận token niêm phong do `zalo-agent policy token --rotate` tạo | | `admin.tokenFile` |
| `ZALO_MCP_ADMIN_TOKEN` | có | chính token của admin API (khi phát triển; nên dùng tệp hoặc token niêm phong). Token của agent luôn bị từ chối ở đó, kể cả khi hai token trùng nhau | | |
| `ZALO_MCP_ADMIN_CLIENT_CA` | có | chứng chỉ CA (PEM): chứng chỉ client do CA này ký được vào admin API (mTLS). Cần `--cert`/`--key` | | `admin.clientCa` |
| `ZALO_MCP_TRUSTED_PROXIES` | có | danh sách địa chỉ reverse proxy (phân tách bằng dấu phẩy) mà `X-Forwarded-For` của nó được tin (`127.0.0.1`, hoặc `loopback`). Mặc định không có: địa chỉ client là đầu kia của kết nối | | `trustedProxies` |
| `ZALO_MCP_GROUP_CONFIRM` |  | đã lỗi thời: `0` nghĩa là chế độ `off`, `1` là `agent`; chế độ xác nhận đặt rõ được ưu tiên | | `groupConfirm` |
| `ZALO_MCP_AGENT` | không | Tên người gọi của máy chủ stdio cục bộ: là `stdio:<tên>` cho khối `routing` (chữ thường, số, `-`). Chưa đặt: `stdio` | | |
| `ZALO_SYNC_NAME_REFRESH_MAX` |  | giới hạn tùy chọn số tên DM không phải bạn bè mà một lần restore tra. Không đặt (mặc định) = tra tất cả, mỗi yêu cầu 500 id như Zalo; khi bị từ chối mã 221 thì dừng làm mới trong lần đó và tạm gác các id bị từ chối một giờ (hoặc đến `nextTs` của máy chủ) | | |
| `ZALO_SYNC_CODECS` |  | cách một lần restore giải mã và đọc dữ liệu điện thoại gửi. Không đặt (mặc định) = `own`: mọi chunk được giải mã bằng bộ giải mã riêng của engine (có kiểm tra chữ ký và tag) và đọc bằng schema protobuf riêng của engine; chunk nào bộ giải mã của engine không mở được thì được giải mã bằng module giải mã tải từ Zalo (chạy bằng bộ nạp riêng của engine sau khi đã đối chiếu import và export, glue tải về đứng chờ), và chunk nào schema không đọc được thì đọc bằng các module protobuf tải về. Khi không nạp được module, bộ giải mã của engine chạy một mình. `wasm` = module tải về giải mã mọi chunk (chạy bằng bộ nạp riêng của engine, đọc bằng schema riêng của engine). `zalo` = chỉ dùng glue và các module protobuf tải về, như trước 3.17.0. Lựa chọn được ghi một dòng `sync codecs: …` trong log của lần restore, và mỗi lần chạy có một dòng `sync decrypt: …` đếm số chunk mỗi bộ giải mã đã mở | | |
| `ZALO_SEND_FORMAT` |  | `markdown` hoặc `plain`: định dạng mặc định khi gửi tin chữ. Không đặt: `msg send` gửi nguyên văn (người gõ), `zalo_send_message` chuyển Markdown (mô hình viết). `--md`/`--markdown` hoặc `format` của tool, khi có, sẽ thắng | | |
| `ZALO_START_JITTER` | có | chờ một khoảng ngẫu nhiên tối đa chừng này giây (0–600, mặc định 0) trước khi đăng nhập, để một đội daemon khởi động lại cùng lúc không đăng nhập cùng lúc | | |
| `ZALO_CONNECT_SLOTS` | có | tối đa chừng này daemon trên máy cùng đánh thức socket đang tạm nghỉ một lúc (hiện diện on-demand; 0–64, mặc định 0, không giới hạn; mẫu fleet 16): một lần thức giữ suất cho đến khi lần bắt kịp đầu tiên xong, tối đa 60 giây. `ZALO_CONNECT_SLOT_WAIT` (giây, mặc định 120) là thời gian chờ tối đa trước khi cứ tiếp tục | | |
| `ZALO_EXIT_ON_SIGNED_OUT` | có | `1`: lần đăng nhập Zalo liên tục từ chối sẽ dừng daemon với mã 4 (`ZALO_EXIT_ON_SIGNED_OUT_<ownId>` cho riêng một tài khoản). Mặc định: daemon vẫn chạy ở trạng thái `signed_out` và từ chối yêu cầu cho đến khi tài khoản được thêm lại bằng QR | | |
| `ZALO_TAKE_BACK` | không | `1`: lần khởi động này lấy lại tài khoản bị đá ra hoặc bị đăng xuất (đăng nhập lại); không có nó, daemon khởi động khi `kicked.json` hoặc `revoked.json` của tài khoản còn đó không mở kết nối Zalo nào (start hoặc restart của fleet controller, và `fleet start\|restart --take-back`, lấy lại giúp bạn; engine 3.11.0) | | |
| `ZALO_SESSION_RENEW`, `ZALO_SESSION_RENEW_DAYS` | có | `off` tắt liên kết gia hạn; số ngày trước khi đăng nhập hết hạn thì mở liên kết (1-14, mặc định 7). Nằm giữa các tệp và chính sách chạy (xem [gia hạn phiên đăng nhập đã lưu](#gia-hạn-phiên-đăng-nhập-đã-lưu-sessionrenew)) | | `session.renew.enabled`, `session.renew.daysBefore` |
| `ZALO_PRESENCE_MODE`, `ZALO_PRESENCE_IDLE_TIMEOUT` | có | `on-demand` hoặc `always-on`; thời gian rảnh trước khi socket tạm đóng (`5m`, tối thiểu `30s`). Nằm giữa các tệp và chính sách chạy ([Hiện diện](Hiện-Diện)) | | `presence.mode`, `presence.idleTimeout` |
| `ZALO_LOGIN_SLOTS` | có | tối đa chừng này daemon trên máy cùng đăng nhập và nạp danh sách một lúc (0–64; mặc định 0, không giới hạn); phần còn lại chờ một slot. `ZALO_LOGIN_SLOT_WAIT` (giây, mặc định 900) là thời gian chờ tối đa trước khi cứ tiếp tục | | |
| `ZALO_FLEET_CONTROLLER_PORT` |  | port mà `fleet serve` dùng khi không có `--http`. Mặc định `3899` | `fleet serve --http` | |
| `ZALO_FLEET_DOMAIN` |  | tên miền proxy của `fleet generate --domain`: tài khoản thêm bằng QR qua `fleet serve` được ghi `ZALO_MCP_PUBLIC_URL=https://<host>/a/<ownId>` vào file env của nó | `fleet serve --domain` | |
| `ZALO_FLEET_QR_FLOWS` |  | số lần đăng nhập QR fleet controller chạy cùng lúc (vượt thì `429`). Mặc định `4` | | |
| `ZALO_FLEET_SUPERVISOR` |  | `systemd` hoặc `spawn`: ai khởi động, dừng và khởi động lại từng tài khoản cho `fleet start\|stop\|restart` và `fleet serve`. Không đặt: systemd với tài khoản có unit `zalo-mcp@<ownId>` đã nạp và đang chạy, lỗi hoặc được bật, còn lại thì tự spawn daemon. `common.env` do `fleet generate` tạo đặt `systemd` | | |
| `ZALO_FLEET_WEBHOOK`, `ZALO_FLEET_WEBHOOK_SECRET` |  | webhook admin của fleet controller: mọi sự kiện `account_state` và sự kiện thêm bằng QR được POST dạng JSON, ký giống webhook của daemon (`Authorization: Bearer` + `X-Zalo-Signature`) khi có secret | | |
| `ZALO_FLEET_ACCOUNTS_DIR` |  | thư mục mount chứa dữ liệu các tài khoản của máy (phải có sẵn): tài khoản thêm bằng QR qua `fleet serve` giữ dữ liệu ở `<dir>/<ownId>`, `accounts/<ownId>` trong thư mục cấu hình là liên kết tới đó, và file env của nó được ghi `ZALO_DATA_DIR=<dir>` | `fleet serve --accounts-dir` | |
| `ZALO_FLEET_JOBS` |  | số tác vụ tài khoản (đồng bộ, tải media, dọn dữ liệu, khóa zCloud) fleet controller chạy cùng lúc (vượt thì `429 JOBS_BUSY`). Mặc định `2` | | |
| `ZALO_FLEET_LEASE_FILE` |  | **chế độ thuê (leased mode)**, cho một engine trong pool có thư mục tài khoản dùng chung: tệp thuê do lease client ghi (`{"kind":"zalo-fleet-leases","v":1,"holder","at","accounts":{"<ownId>":{"token","deadline"}}}`). `fleet serve` chỉ chạy các tài khoản có lease ở đây và dừng mỗi tài khoản muộn nhất 5 giây trước hạn; mỗi daemon lấy token từ tệp, ghi `accounts/<ownId>/lease-fence.json` (token thấp hơn fence thì không bao giờ chạy) và thoát mã 5 ngay khi mất lease, token đổi, quá hạn hoặc fence cao hơn; đăng nhập bằng phiên đã lưu, start, restart hay job đều bị từ chối (`LEASE_NOT_HELD`) khi không có lease. Không đặt: không áp dụng gì | | |
| `ZALO_FLEET_LEASE_STATE_FILE` |  | chế độ thuê: nơi `fleet serve` ghi những gì đang chạy ở đây (`{"kind":"zalo-fleet-lease-state","v":1,"at","accounts":{"<ownId>":{"token","running","state"}}}`, mỗi 2 giây và mỗi khi thay đổi), để lease client báo lên | | |
| `ZALO_LOG_LEVEL` | có | `error`, `warn`, `info` (mặc định) hoặc `debug` (thêm một dòng cho mỗi HTTP request và mỗi tin nhắn). Ở mọi mức, log không chứa nội dung riêng tư: nội dung tin nhắn, tên, số điện thoại, email và tên tệp được ghi thành `‹private N chars›`, trừ khi quyền `logging.supportContent` của tài khoản đang có hiệu lực (engine 3.8.0) | `--log-level` | |
| `ZALO_LOG_FORMAT` | có | `text` (mặc định, mỗi dòng có thời gian) hoặc `json` (mỗi dòng một đối tượng) | | |
| `ZALO_LOG_MAX_SIZE`, `ZALO_LOG_KEEP` | có | xoay `daemon.log` khi đạt dung lượng này (mặc định `50m`, tối thiểu `4k`) và giữ chừng này file (mặc định 3) | | |
| `ZALO_AGENT_NO_UPDATE_CHECK` |  | giá trị bất kỳ: không bao giờ chạy kiểm tra cập nhật `npm view` | | |
| `ZALO_API_VERSION` |  | phiên bản giao thức báo cho Zalo. Để trống: phiên bản mà trang chat công khai của Zalo đang khai báo (đọc từ trang đó, tối đa 6 giờ một lần, lưu trong `zalo-web-version.json`), không thấp hơn mặc định 699 | | |
| `ZALO_API_VERSION_AUTO` |  | `0` để không đọc phiên bản từ trang web của Zalo (khi đó dùng 699 có sẵn). Mặc định bật | | |
| `ZALO_QR_FLOW` |  | cách `login` đăng nhập bằng QR. `official` là mặc định và là giá trị duy nhất: đúng trình tự đăng nhập QR của Zalo, kèm mã QR thứ hai mà tài khoản có thiết bị tin cậy phải quét, khiến client này thành một thiết bị tin cậy đi kèm. Mọi giá trị khác (kể cả `legacy`) bị từ chối trước khi liên hệ Zalo | | |
| `ZALO_NET_PROBE` |  | thứ daemon hỏi để biết mạng còn hoạt động hay không khi socket đang đứt (mỗi 10 giây): một URL, mặc định là một trang nhẹ của công cụ tìm kiếm toàn cầu, hoặc `off` để coi như mạng luôn hoạt động và không liên hệ nơi nào ngoài Zalo | | |
| `ZALO_STORAGE_PROVIDER` |  | bộ cung cấp khóa bảo vệ các file đã lưu trên đĩa: `dpapi`, `keychain`, `secret-service`, `systemd-creds`, `kms`, `passphrase`, `env`. Mặc định theo nền tảng; server Linux không có desktop keyring phải đặt. Xem [security.vi.md](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/security.vi.md) | | |
| `ZALO_RETENTION_MESSAGES`, `ZALO_RETENTION_MEDIA` | có | `keep` hoặc `<N>d`: quy tắc theo tuổi của bộ nhớ đệm, đè lên `retention.messages` / `retention.media` của `storage.json` (xem mục Hạn mức dung lượng và thời gian lưu giữ) | | |
| `ZALO_STORAGE_MIN_FREE` |  | dung lượng trống mà một lần tải chừa lại trên ổ đĩa (mặc định `2GB`, `0` để tắt), đè lên `quota.minFree` của chính sách chạy và của `storage.json` (xem mục Chừa chỗ trước khi tải) | | |
| `ZALO_SQLITE_JOURNAL` |  | kiểu nhật ký (journal) mà mọi cơ sở dữ liệu SQLite được mở: `auto` (mặc định) chọn rollback journal (`TRUNCATE`) khi thư mục tài khoản nằm trên hệ thống tệp mạng (NFS, SMB/CIFS, 9p, FUSE và các hệ thống tệp dùng chung khác), còn lại là WAL; `wal` hoặc `truncate` thì quyết định luôn. WAL ánh xạ tệp `-shm` vào bộ nhớ, và một trang đã ánh xạ của tệp mạng bị mất đi (máy chủ NFS chuyển sang bản sao) làm tiến trình chết với SIGBUS. Cơ sở dữ liệu WAL có sẵn được chuyển khi mở (checkpoint, không mất dòng nào; nếu tiến trình khác đang giữ thì chuyển ở lần mở sau); phiên bản engine cũ hơn tự đưa nó về WAL | | |
| `ZALO_GROUPS_ON_LEAVE` | có | `purge` (mặc định) hoặc `keep`: lịch sử cục bộ của nhóm đã rời, bị xóa, bị chặn hoặc bị giải tán sẽ ra sao, đè lên `groups.onLeave` của `storage.json` (xem mục Rời nhóm) | | |
| `ZALO_STORAGE_DKEY_LAYER` |  | `1` / `0`: khóa thêm mọi thứ không cần cho việc đăng nhập bằng `dkey` của lần đăng nhập. Mặc định tắt | | |
| `ZALO_DPAPI_SCOPE`, `ZALO_SYSTEMD_CREDS_WITH_KEY`, `ZALO_KMS_BACKEND`, `ZALO_KMS_KEY`, `ZALO_STORAGE_PASSPHRASE_FILE`, `ZALO_STORAGE_KEY` |  | tùy chọn của bộ cung cấp khóa đã chọn (`ZALO_STORAGE_KEY`: khóa của bộ `env`, yếu theo thiết kế) | | |

`oa listen` lấy port từ `--port` (mặc định 3000). Không có biến `ZALO_OA_WEBHOOK_PORT`. OA secret key dùng để kiểm tra chữ ký lấy từ `--secret` hoặc biến môi trường `ZALO_OA_SECRET`; với một dịch vụ nên dùng biến môi trường, vì cờ hiện ra trong danh sách tiến trình.

### Sự kiện cho ứng dụng chat (`clientEvents`, engine 4.3.0)

Khi bật `clientEvents`, ứng dụng chat còn biết những gì xảy ra trên các thiết bị khác của tài khoản và ở phía người kia. Mỗi mục là một [sự kiện hệ thống](MCP-Server-(VN)#sự-kiện-hệ-thống-trong-buffer-engine-300) cùng một dạng: `{system: true, forClient: true, type, threadId, threadType, …, text, timestamp}`, id là chuỗi, `threadId` là null khi sự kiện thuộc về tài khoản chứ không thuộc một cuộc trò chuyện.

- `catchUp: true` là thay đổi xảy ra khi máy chủ vắng mặt: hiện ra, đừng báo chuông.
- Sự kiện của chat ẩn chỉ có khi `hiddenChats: "include"`.
- `reaction` nay có `icon`, và `count` là số cảm xúc tin đó đang có. `typing` (`userId`, `action`: `typing`, hoặc `fsending` khi đang gửi file) tự hết sau 10 giây, hoặc 20 giây với file.

| `type` | Trường | Khi nào |
|---|---|---|
| `receipt` | `userId`, `status` (`delivered`, `seen`), `upToMsgId` | Ai đó đã nhận hoặc đã xem cuộc trò chuyện đến tin đó. Chỉ giữ mục mới nhất của mỗi người và trạng thái |
| `recall` | `msgIds`, `cliMsgId`, `isSelf: true` | Tài khoản thu hồi tin của mình, trên bất kỳ thiết bị nào (tin của người khác đến dạng `undo`, cho mọi bên đọc) |
| `message_deleted` | `msgIds` | Tin bị xóa chỉ ở phía tài khoản này |
| `conversation_deleted` | `upToMsgId` | Cuộc trò chuyện bị xóa ở phía tài khoản này, đến tin đó |
| `friend` | `action`, `userId`, `userIds`, `name`, `message`, `source`, `isSelf` | `action`: `added`, `removed`, `request`, `request_undone`, `request_rejected`, `requests_seen`, `blocked`, `unblocked`, `call_blocked`, `call_unblocked`, `close_added`, `close_removed`, `list_changed`. `isSelf`: chính tài khoản làm |
| `group` | `action`, `actorId`, `memberIds`, `isSelf`, và `name`, `avatar`, `settings`, `link` hoặc `pending` theo thay đổi | `action`: `joined`, `left`, `removed`, `blocked`, `admin_added`, `admin_removed`, `renamed`, `avatar`, `settings`, `link`, `join_request`, `type`, `invitations` |
| `board` | `action`, `kind`, `itemId`, `title`, `userId`, `isSelf` | `action`: `created`, `updated`, `removed`, `pinned`, `unpinned`, `reordered`, `changed` (đọc lại bảng tin), `accepted`, `declined`; `kind`: `note`, `link`, `pinned_message`, `poll`, `reminder` hoặc null |
| `reminder_due` | `reminderId`, `when` (`now`, `in_30_minutes`, `in_1_day`), `title`, `startTime` | Nhắc hẹn đến giờ |
| `conversation_state` | chỉ các trường đã đổi: `pinned` và `pinnedAt`, `archived`, `mutedUntil` (epoch ms, -1 là đến khi bật lại, null là không tắt), `labels`, `markedUnread`, `autoDeleteTtl` (ms, 0 là tắt), `blockSharing` | Cuộc trò chuyện được ghim, tắt thông báo, lưu trữ, gắn nhãn, đặt tự xóa, hoặc chặn sao chép và chuyển tiếp. Đánh dấu chưa đọc từ thiết bị khác đến qua `read_state` |
| `account_state_changed` | `what`, và `changed` (`[{setting, value}]`) với `settings` | Đọc lại danh sách đó. `what`: `settings`, `labels`, `quick_messages`, `auto_reply`, `catalog`, `devices`, `aliases`, `profile`, `bank_accounts`, `blocked_official_accounts`, `stickers`, `hidden_chats` (chỉ khi `hiddenChats: "include"`) |
| `presence` | `userId`, `lastOnline` | Lần cuối trực tuyến của một người, mỗi người tối đa một lần mỗi phút; không có khi tài khoản ẩn trạng thái của mình |
| `resync` | | Không đọc lại được hết các thay đổi lúc máy chủ vắng mặt: đọc lại bạn bè, nhóm, nhãn và cài đặt |

### Các khóa của `mcp-config.json`

| Khóa | Mặc định | Ý nghĩa |
|---|---|---|
| `watchThreads` | `["dm:*", "group:*"]` | hội thoại nào được đưa vào bộ đệm: `dm:*`, `group:*`, `dm:<id>`, `group:<id>` |
| `triggerKeywords` | `["@bot"]` | từ khóa đánh dấu tin cần chú ý |
| `limits.autoDigestThreshold` | 50 | số tin chưa đọc vượt mức này thì tool trả bản tóm tắt |
| `limits.bufferMaxAge` | `"2h"` | tin nằm trong bộ đệm live bao lâu |
| `limits.bufferMaxSize` | 500 | số tin giữ trong bộ đệm live **cho mỗi thread** |
| `media.downloadDir` | `null` | thư mục gốc media của máy chủ này (file trong đó được niêm phong bằng khóa media của tài khoản, như thư mục mặc định) |
| `media.autoOpen` | không đặt (= `true` khi stdio, `false` khi HTTP) | `zalo_view_media` mở file bằng trình xem của máy này (qua tempfile). Qua HTTP thì không bao giờ mở |
| `media.onOpen.threads` | không có (tắt) | (engine 4.1.0) các cuộc trò chuyện (id dạng chữ) mà video, tệp lớn hơn `media.onOpen.maxBytes` và tệp không rõ dung lượng ở lại trên Zalo cho tới khi tin được mở (`zalo_view_media`, hoặc `sync-media --msg <msgId>`). **Link của Zalo có hạn: tệp để lâu mới mở lần đầu có thể đã mất.** Chỉ đặt trong chính sách riêng của tài khoản |
| `media.onOpen.maxBytes` | `"30MB"` | (engine 4.1.0) tệp lớn nhất được tải khi chưa ai mở trong các cuộc trò chuyện đó |
| `media.deliver` | photo, gif, doodle, sticker, voice, audio `inline`; video, file `link` | theo từng loại: `inline`, `link` hoặc `tempfile` (xem `ZALO_MCP_MEDIA_DELIVER`). Inline lớn hơn `inlineMaxBytes`, hoặc kiểu client không hiển thị được (ảnh chỉ gửi inline khi là JPEG, PNG, GIF hoặc WebP, nên ảnh JPEG XL đi dạng link), chuyển thành link; tempfile cho client ở máy khác chuyển thành link |
| `media.inlineMaxBytes` | `5242880` | ảnh hoặc tin nhắn thoại lớn nhất gửi inline (5 MB là khoảng 6,7 MB base64 trong ngữ cảnh của model) |
| `media.allowDeliver` | `["inline","link","tempfile"]` | các cách một lời gọi, hoặc mặc định, được chọn. Máy chủ CRM có thể bỏ `tempfile` |
| `media.linkTtl` | `"10m"` | link media dùng được bao lâu |
| `media.tempfileTtl` | `"10m"` | bản giải mã được giữ bao lâu trước khi bị xóa |
| `media.linkAuth` | không đặt (= `auto`) | `auto`, `bearer` hoặc `capability` (xem `ZALO_MCP_MEDIA_LINK_AUTH`) |
| `media.linkRateLimit` | `60` | số yêu cầu mỗi phút một địa chỉ client được gửi tới link media (và 10 token lạ mỗi phút), sau đó `429` |
| `media.capability.maxClients`, `.ttl` | `3`, `"15m"` | link capability ra ngoài máy này phục vụ tối đa chừng này địa chỉ client khác nhau, mỗi địa chỉ trong chừng này thời gian kể từ yêu cầu đầu tiên (load balancer, kết nối lại trên mạng khác, các yêu cầu range của trình phát video). Nâng theo tài khoản trong `accounts.<ownId>.media.capability` |
| `uploads.inlineMaxBytes` | `"10MB"` | tổng số byte (đã giải mã) của mọi tệp `{data}` trong một lời gọi MCP (tối đa `32MB`); giới hạn thân request MCP theo nó (base64 bằng 4/3 số byte, cộng 1 MB) |
| `uploads.maxBytes` | không đặt (= giới hạn tệp Zalo của tài khoản) | một lần tải lên kho của tài khoản (`POST /zalo/files`, link tải lên của `zalo_file`, `file put`). Mặc định là tệp lớn nhất Zalo cho tài khoản này gửi, đọc từ cài đặt của chính phiên (giới hạn gửi tệp, không vượt giới hạn tải lên zCloud; 1 GB với cài đặt hiện tại, như nhau cho gói miễn phí và trả phí qua đường tải lên của engine). Giá trị đặt ở đây chỉ hạ được nó; báo cáo dung lượng hiện giá trị đang áp dụng và nguồn của nó (`sources.maxBytes`) |
| `uploads.urlMaxBytes`, `uploads.urlTimeout` | không đặt (= giới hạn tệp Zalo của tài khoản), `"60s"` | một tệp `{url}` mà máy chủ tự tải về, kiểm tra ngay khi đang tải |
| `uploads.quota` | không đặt (= hai tệp cỡ `maxBytes`, 2 GB với cài đặt hiện tại) | dung lượng tối đa kho tải lên của tài khoản (`accounts/<ownId>/uploads/`) giữ cùng lúc; vượt thì bị từ chối với `507` |
| `uploads.ttl` | `"24h"` | tệp tải lên chưa ai gửi được giữ bao lâu |
| `uploads.recordWait` | `"10m"` | tệp đã được một lần gửi dùng sẽ bị xóa ngay khi tin nhắn được ghi lại (listener đã lưu và kho media đã có tệp); nếu không bao giờ được ghi thì xóa sau chừng này thời gian. Lần gửi thất bại thì tệp được giữ để gửi lại |
| `uploads.uploadLinkTtl` | `"15m"` | link `upload_begin` của `zalo_file` chờ tệp bao lâu |
| `uploads.warnAt` | `0.8` | tỷ lệ của `uploads.quota` mà từ đó `level` của kho (trong báo cáo dung lượng) chuyển thành `warn` |
| `uploads.localPaths` | `"loopback"` | ai được ghi một đường dẫn trên máy này vào input của tool: `loopback` (client stdio, client HTTP trên cùng máy), `any` hoặc `none`. Chỉ trong tệp, không bao giờ là chính sách |
| `uploads.localPathRoots` | `[]` | các thư mục mà mọi client đều được ghi đường dẫn bên trong (thư mục một container khác chia sẻ với máy chủ). Chỉ trong tệp |
| `uploads.allowPrivateUrls` | `false` | tệp `{url}` được trỏ tới địa chỉ private, loopback hoặc link-local (một mạng LAN tự phục vụ tệp). Chỉ trong tệp |
| `trustedProxies` | `null` (không có) | các reverse proxy mà `X-Forwarded-For` được tin (xem `ZALO_MCP_TRUSTED_PROXIES`). Ghi địa chỉ proxy của bạn, nếu không giới hạn theo client chỉ thấy một client |
| `notify.enabled`, `.thread`, `.on`, `.cooldown` | tắt | báo vào một nhóm Zalo khi agent vắng mặt |
| `webhook`, `webhookSecret` | `null` | đẩy mỗi tin tới một URL, có ký (nên dùng `ZALO_WEBHOOK_SECRET`) |
| `webhookBatchSize` | `1` | số sự kiện mỗi POST webhook (1–100) |
| `webhookMaxAge` | `"24h"` | sự kiện webhook chưa giao quá thời gian này sẽ chuyển vào dead-letter |
| `httpPort`, `host` | `null` | port HTTP và địa chỉ bind |
| `tls.cert`, `tls.key` | `null` | HTTPS |
| `publicUrl` | `null` | địa chỉ công khai duy nhất của server (xem `ZALO_MCP_PUBLIC_URL`): endpoint MCP, OAuth issuer, link trang bảo mật và trang QR. Theo tài khoản: `accounts.<ownId>.publicUrl` |
| `oauth.clientId`, `.clientSecret`, `.redirectUris` | `null`, `null`, `[]` | OAuth client chính (§3.4 "OAuth cho connector từ xa"). Có secret thì là client bảo mật (confidential); không secret mà có `redirectUris` thì là client công khai (chỉ PKCE). Cả hai đều bật OAuth |
| `oauth.clients[]` | `[]` | thêm OAuth client: mỗi mục `{clientId, clientSecret?, redirectUris?}` |
| `oauth.allowDynamicRegistration` | chưa đặt (= `false`) | xem `ZALO_MCP_OAUTH_DYNAMIC_REGISTRATION` |
| `oauth.secretsAsBearer` | chưa đặt (= `false`) | xem `ZALO_MCP_OAUTH_SECRETS_AS_BEARER` |
| `oauth.accessTokenTtl`, `.refreshTokenTtl` | chưa đặt (= `1h`, `30d`) | thời hạn token OAuth; của refresh token là trượt (mỗi lần refresh tính lại từ đầu). Tối thiểu `1m` |
| `oauth.issuerUrl` | `null` | tên cũ (deprecated) của `publicUrl`, vẫn được đọc khi không nguồn `publicUrl` nào được đặt |
| `confirmMode` | chưa đặt (= `agent`) | `agent`, `human` hoặc `off`: ai xác nhận một thao tác không hoàn tác được của tool. Đặt `agent` cho AI agent; `human` để server tự hỏi người dùng |
| `clientEvents` | chưa đặt (= `false`) | (engine 4.1.0) xem `ZALO_MCP_CLIENT_EVENTS` |
| `preapproveVoiceToText` | chưa đặt (= `false`) | (engine 4.1.0) xem `ZALO_MCP_PREAPPROVE_VOICE_TO_TEXT` |
| `hiddenChats` | chưa đặt (= `exclude`) | `exclude`, `contentless` hoặc `include`: agent thấy gì về trò chuyện ẩn (xem biến ở trên) |
| `allowPinArgument` | chưa đặt (= `false`) | `true` cho các tool trò chuyện ẩn nhận PIN qua input; khi đó PIN nằm trong log của client |
| `ownMyDocuments` | chưa đặt (= `false`) | `true` chuyển tin của chủ tài khoản trong My Documents của mình tới agent, có `isSelf: true` (xem biến ở trên; engine 3.3.1) |
| `readMarks` | chưa đặt (= `"off"`) | `"on"` cho phép các cuộc trò chuyện của tài khoản được tự đánh dấu đã đọc trên Zalo (tài khoản tự động hoàn toàn); `"off"` để chúng chưa đọc cho chủ (xem biến ở trên; engine 3.8.0) |
| `bots` | chưa đặt (không bot nào chạy, không gì thay đổi) | `{<bot>: {mode, handler, owners, enabled, pollTimeout, webhookUrl, pacing, quota}, kickedNotice?: {chat, owner, ownerSignedOut, timeZone}}`: các Zalo Bot của tài khoản mà daemon chạy, và các thông báo chúng gửi khi tài khoản đang mở ở nơi khác (`kickedNotice`, mặc định tiếng Anh trung tính; engine 3.11.0; `ownerSignedOut` và `timeZone` engine 3.12.0) (mặc định: `webhook` khi bot có `webhookUrl`, nếu không thì `poll` (chỉ để phát triển và thử nghiệm: Zalo không giữ hàng đợi), `companion`, `true`, `30` (tối đa 50), `1s` mỗi cuộc trò chuyện, `10` lần mỗi giây mỗi bot, `3000` mỗi tháng); token đến qua admin API, không bao giờ ở đây. Cũng là khóa chính sách, chỉ trong chính sách riêng của tài khoản (xem [Zalo Bot](Zalo-Bot-(VN)#trong-daemon-của-tài-khoản-kênh-bot); engine 3.7.0) |
| `botEvents` | chưa đặt | `{url}`: luồng sự kiện của edge mà các bot chế độ webhook được kéo từ đó (xem [Zalo Bot](Zalo-Bot-(VN)#4-chế-độ-webhook-luồng-sự-kiện-của-edge); engine 3.7.0) |
| `routing.guidelines` | chưa đặt | chính sách của tài khoản, hoặc khối `routing` của `mcp-config.json` (engine 3.8.0): các quy tắc chủ viết cho Trợ lý cũng áp dụng cho các agent khác gắn với tài khoản, theo phạm vi (`all`, `agents`, `agent:<slug>`, `chat:<id cuộc trò chuyện>`, `group:<id nhóm quyền>`), mỗi quy tắc có công tắc `routed` (mặc định bật), các nhóm quyền của tài khoản (`owner`, `people`, `labels`, `everyone`, mỗi nhóm có `where`: `any`, `dm`, `group`, `threads` hoặc `labels`; khớp đầu tiên thắng; `who: "groups"` đã lỗi thời, được đọc là `everyone` với `where: {kind: "threads"}`; engine 3.9.0), phạm vi đối tượng `{who, where}` bên cạnh các chuỗi phạm vi (engine 3.9.0) và `instructionsMax` (mặc định 4000 ký tự). Hướng dẫn MCP của agent có mục `YOUR GUIDELINES`, hẹp nhất trước (của cuộc trò chuyện, của một người hoặc một nhãn, của nhóm quyền, của riêng agent, rồi của mọi agent hoặc cả tài khoản), nên khi cắt ở `instructionsMax` thì bỏ phần rộng nhất; quy tắc không bao giờ mở rộng quyền của người gửi, và khi hai quy tắc mâu thuẫn thì quy tắc hẹp hơn thắng (engine 3.9.0); `zalo_inbox` `guidelines` trả các quy tắc đang áp dụng; tin đã phân công có `route.guidelines` (id) và `route.guidelinesRev`. Khi người gửi là chủ tài khoản, agent được phân công nhận mọi quy tắc, bất kể `who`, `where`, nhóm quyền hay nhãn (chỉ quy tắc của agent khác, `agent:`, và của riêng Trợ lý, `routed: false`, bị để ngoài), theo ba tầng, mỗi tầng hẹp nhất trước: những gì áp dụng cho cuộc trò chuyện (thêm mọi quy tắc có `where` nêu nó), rồi những gì áp dụng cho người kia trong cuộc trò chuyện, rồi phần còn lại, nên khi cắt thì phần còn lại bị bỏ trước; người gửi khác được đối chiếu như trước (engine 3.10.0) |
| `routing.briefAgents` | chưa đặt (không agent nào) | được nhận nhưng bị bỏ qua từ engine 3.11.0: mọi agent gắn với tài khoản, trừ Trợ lý, mà quy tắc cho đọc một cuộc trò chuyện đều được đọc bản tóm tắt lịch sử trò chuyện của Trợ lý về cuộc đó bằng `zalo_inbox` `brief` (`threadId`; `forMsgId` khi trả lời một tin, chỉ bắt buộc với agent trên máy chủ không đòi token). Tới 3.10 khóa này liệt kê các agent được phép (engine 3.8.0). Câu trả lời chỉ giữ trong bộ nhớ, năm phút |
| `routing.assistant` | chưa đặt | chính sách của tài khoản, hoặc khối `routing` của `mcp-config.json` (engine 3.8.0): `{url}`, nơi nhận các lời gọi tính năng dùng chung của Trợ lý (công việc định kỳ, công việc, báo cáo, tệp workspace, quy tắc) từ các agent đã phân công, qua `zalo_inbox` `assistant`, mở cho mọi kết nối MCP trừ của chính Trợ lý (agent đã gắn, hoặc kết nối không gắn agent nào); bên nhận quyết định từng lời gọi bên gọi được làm gì, và lời gọi được ký như webhook. Mỗi lời gọi mang `actingFor`, quyết định quyền của chính engine `{owner, callId: null, forMsgId, level, group, callerId, threadId}`: nêu một tin (`forMsgId`) thì theo quy tắc của người gửi tin đó; không nêu tin nào thì là chủ với mọi kết nối đã đăng nhập, còn agent trên máy chủ không đòi token chỉ khi không nêu cuộc nào (có `threadId` thì bị từ chối `FOR_MSG_REQUIRED`) (engine 3.11.0; xem [Mức quyền](#mức-quyền-agent-được-làm-gì-routingaccess); bằng chứng của chủ ở 3.8 và `owner_access` đã bỏ từ engine 3.9.0) |
| `routing.myDocuments` | chưa đặt | chính sách của tài khoản, hoặc khối `routing` của `mcp-config.json` (engine 3.8.0): `{handler: companion \| routes \| agent:<slug>, words}`. Có khóa này, tin của chính chủ trong My Documents chỉ tới agent khi có gắn thẻ (với handler là agent, engine 3.9.0, đúng các cách gọi agent đó ở nơi khác từ engine 3.11.0: `@` ở vị trí gọi và `#` ở bất kỳ đâu ngoài ngoặc kép, với slug của nó, tên của nó (cả tên nhiều từ: `@Shop AI …`, `#Shop AI`), các `callNames` của nó hoặc một từ trong `words`, và tên hay tên gọi viết trơn khi là cả tin hoặc theo sau là `,` hoặc `:`; không phân biệt hoa thường và dấu tiếng Việt; `routing.callForms` của agent cũng áp dụng ở đây (engine 3.14.0): dạng nó không nhận thì không gọi được, tên trơn luôn gọi được; với `routes`: từ kích hoạt của một tuyến hoặc `@<agent>`); tin khác chỉ được quan sát. `route_test` của `zalo_inbox` đi đúng đường đó cho cuộc trò chuyện của chính tài khoản hoặc `me`. Chưa đặt: My Documents được phân tuyến như mọi cuộc trò chuyện |
| `routing.callNames` | chưa đặt | chính sách của tài khoản (engine 3.9.2): `{"<slug agent>": ["@AI", "Shop AI", …]}` (tối đa 50 agent, mỗi agent 20 tên), các tên khác một responder trả lời; từ engine 4.0.0 chỉ của Trợ lý của tài khoản (tên ghi cho một agent được phân công không gọi ai: agent được gọi bằng từ kích hoạt của các luồng tới nó). Mỗi tên gọi nó: `@Tên`/`#Tên` trong ba từ đầu, `#Tên` ở bất kỳ đâu ngoài ngoặc kép khi không gì ở vị trí gọi nêu một người xử lý (engine 3.10.1; trước đó chỉ ở cuối), hoặc tên trơn là cả tin nhắn hoặc theo sau là "," hay ":"; tên trơn chỉ mở đầu một câu là lời của chính người gửi. Từ chủ thì luôn được; từ người khác khi một luồng tới agent đó cho người ấy dùng từ kích hoạt của nó |
| `routing.peers` | chưa đặt | chính sách của tài khoản (engine 3.9.2): `{rank, accounts: [{phone, rank, names}]}` (tối đa 20 tài khoản, mỗi tài khoản 60 tên), các tài khoản khác của chủ trên dịch vụ. Lời gọi trong nhóm mà nhiều tài khoản sẽ nhận thì chỉ đúng một tài khoản trả lời: tài khoản gửi tin, nếu không thì tài khoản được @nhắc, nếu không thì tài khoản đầu tiên theo thứ tự trong số các tài khoản có trong nhóm; các tài khoản còn lại chuyển tin tới `nobody` (`route.by: "peer"`, hoặc `elsewhere: true` khi tắt phân công) |
| `routing.callForms` | chưa đặt (cả hai dạng) | chính sách của tài khoản (engine 3.13.0; từ engine 4.0.0 chỉ của Trợ lý): `{"<slug agent>": ["@", "#"]}` (tối đa 50 agent), các dạng gọi của slug và các `callNames` của một responder, như `forms` của từ kích hoạt một luồng: `@` ở đầu tin hoặc trong ba từ đầu, `#` ở bất kỳ đâu ngoài ngoặc kép, hoặc cả hai. Tên trơn ("AI, …") luôn gọi được. Một dấu mà responder không nhận, ở vị trí gọi, thì không gọi ai ở tài khoản này, nên trong nhóm là tin gửi cho nơi khác |
| `routing.mentionCalls` | chưa đặt (`{self: false, all: true}`; engine 4.0.0, trước đó `{self: true, all: false}`) | chính sách của tài khoản (engine 3.13.0): `{self, all}`. @All của chính chủ không bao giờ gọi; nhắc tới tài khoản vẫn mở lệnh gọi gõ sau nó (`@TàiKhoản #dev`). Một lần nhắc (mention) thật tài khoản trong nhóm (đoạn nhắc mang đúng user id của tài khoản, không phải "@Tên" gõ tay) có gọi Companion như gọi tên không (`self`), và @Tất cả có gọi không (`all`); `route.by` và `call.by` ghi `mention`. Tin trả lời trích một tin do một agent của tài khoản gửi thì tới agent đó (`by: "reply"`) kể cả khi nó cũng nhắc tài khoản (engine 3.17.0): một lời gọi rõ ràng trong tin vẫn được ưu tiên, và chỉ lần nhắc không trích tin của agent nào mới gọi Companion. Nhắc chính id của người gửi không bao giờ tính. Trong nhóm, mỗi tài khoản khi đó chỉ trả lời tin gửi tới nó: tin gửi cho nơi khác (mở đầu bằng lần nhắc một người dùng khác, một `@từ` hoặc `#từ` ở vị trí gọi không gọi responder nào của tài khoản, tên của một tài khoản khác của chủ trong `routing.peers` dạng `@` hay `#` ở bất kỳ đâu, hoặc (engine 3.14.0) tên mà trợ lý của một người dùng khác dùng trong nhóm đó, ở vị trí gọi, kể cả tên trơn: "Bot B, …") tới `nobody` (`route.by: "elsewhere"`), và mọi tin nhóm khác của chủ tới `nobody` (`route.by: "own"`). Hashtag nằm sau trong tin của khách (`#donhang`, `#sale`) vẫn đi theo các luồng và luồng mặc định. Trợ lý của một người dùng khác được biết trong một nhóm khi nó đã nhắn ở đó và tin của nó được biết là của một AI: theo tên trong dấu của nó (`🤖 <tên>:`) và tên Zalo của tài khoản nó nhắn; giữ trong bộ nhớ 30 ngày theo từng nhóm, tên của các responder của chính tài khoản này luôn được ưu tiên. Tin nhắn riêng không đổi |
| `routing.aiMarkRequired` | chưa đặt (`false`) | (engine 4.1.0) `true`: mọi văn bản một bên gọi MCP gửi đều bắt đầu bằng `🤖`. Giọng `assistant` dùng dấu của agent, giọng `me` và bên gọi không gắn với agent nào chỉ có `🤖`. Không bên gọi nào tắt được |
| `routing.unmarkedCredentials` | chưa đặt (rỗng) | (engine 4.1.0) khi bật `aiMarkRequired`: các thông tin xác thực mà con người hoặc chính dịch vụ dùng để viết (tối đa 50); văn bản của chúng giữ nguyên. Chỉ đặt trong chính sách riêng của tài khoản |
| `routing.agents[i].powers` | chưa đặt (không giới hạn) | (engine 4.2.0) một agent được tự làm gì. `work: false`: chỉ trả lời, trong các cuộc trò chuyện được chuyển tới nó. `risky`: `ask` (chủ tài khoản xác nhận từng thao tác cần xác nhận), `account` (theo `confirmMode`) hoặc danh sách loại thao tác agent được tự xác nhận. `workUntil` và `riskyUntil`: quyền hết hạn lúc nào |
| `routing.aiMarks` | chưa đặt | chính sách của tài khoản (engine 3.9.2): tối đa 200 dấu (1 đến 40 ký tự) mà các agent AI trên các tài khoản khác của chủ đặt ở đầu tin (xem [Mức quyền](#mức-quyền-agent-được-làm-gì-routingaccess)) |
| `logging.supportContent` | chưa đặt (tắt) | chỉ trong chính sách (tài khoản; engine 3.8.0): `{"until": "<ISO-8601 UTC>", "grant": "<32 hex>"}`, `until` tối đa 31 ngày tới: quyền xem có thời hạn để hỗ trợ, cho thấy nội dung riêng tư mà log daemon bình thường che đi. Mỗi dòng có nội dung bắt đầu bằng `[support-content]`; việc che tự tiếp tục khi qua `until`; `null` tắt ngay. Trong thời gian quyền còn hiệu lực, các dòng theo từng tin của `mcp start` và `listen` (mỗi tin và mỗi lần thu hồi được giao cho agent hoặc được báo) được ghi ở mức `info` thay vì `debug`, nên mức log mặc định thấy chúng; dòng của `mcp start` có id tin, loại tin và người gửi, cùng tên người gửi và nội dung theo quyền xem; dòng của tài khoản khác giữ mức cũ (engine 3.10.0) |
| `approval.secret` | không đặt (= `auto`) | `auto`, `pin`, `password` hoặc `none`: trang duyệt hỏi thêm gì ngoài một cú bấm (xem biến ở trên) |
| `approval.deliver` | không đặt (= `result`) | `result`, `webhook` hoặc `both`: link của trang dùng một lần được gửi đi đâu |
| `groupConfirm` | | đã lỗi thời: `false` nghĩa là `confirmMode: "off"` khi chưa đặt chế độ xác nhận |
| `admin.tokenFile` | `null` | xem `ZALO_MCP_ADMIN_TOKEN_FILE` |
| `admin.clientCa` | `null` | xem `ZALO_MCP_ADMIN_CLIENT_CA` |
| `presence.mode`, `.idleTimeout`, `.minConnected`, `.maxWakesPerHour`, `.warmWait`, `.connectOnStart`, `.catchUpEvery`, `.maxLeases`, `.leaseTtl`, `.leaseTtlMax`, `.waitHoldsSocket`, `.onKick` | xem [Người dùng, giới hạn luôn-kết-nối và hiện diện theo nhu cầu](#người-dùng-giới-hạn-luôn-kết-nối-và-hiện-diện-theo-nhu-cầu) | hiện diện theo nhu cầu của `mcp start --http` / `listen --daemon`; theo từng tài khoản trong `accounts.<ownId>.presence`; chính sách chạy thắng nó |
| `session.renew.enabled`, `.daysBefore`, `.linkTtl` | không đặt (= `true`, `7`, `"24h"`) | liên kết gia hạn mà máy chủ `mcp start --http` có `publicUrl` mở trước khi phiên đăng nhập đã lưu hết hạn (xem [gia hạn phiên đăng nhập đã lưu](#gia-hạn-phiên-đăng-nhập-đã-lưu-sessionrenew)) |
| `accounts.<ownId>` | | bất kỳ khóa nào ở trên, cho một tài khoản |

Khóa không có trong bảng này bị bỏ qua mà không báo. (Khóa `mode` trong các tệp cũ được chấp nhận nhưng không bao giờ được đọc.)

### Các khóa của `storage.json`

`<CONFIG_DIR>/storage.json` được **mọi** lệnh đọc, không chỉ máy chủ MCP: nó chọn cách niêm phong các tệp đã lưu, cơ sở dữ liệu tin nhắn và media, đồng thời đặt quy tắc hạn mức, lưu giữ và rời nhóm của bộ nhớ đệm cục bộ. Tệp không chứa bí mật nào. Mẫu cho từng nền tảng: [`storage/`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/storage/).

| Khóa | Mặc định | Ý nghĩa |
|---|---|---|
| `provider` | theo nền tảng: `dpapi` (Windows), `keychain` (macOS), `secret-service` (Linux desktop) | `dpapi`, `keychain`, `secret-service`, `systemd-creds`, `kms`, `passphrase` hoặc `env` (`ZALO_STORAGE_PROVIDER` được ưu tiên). Server Linux không có desktop keyring bắt buộc phải đặt; không bao giờ lùi về lưu dạng rõ. Trên VPS: `passphrase`, do systemd trao qua `LoadCredentialEncrypted=` ([Bảo mật](Bảo-Mật)) |
| `dkeyLayer` | `false` | khóa thêm mọi thứ không cần cho việc đăng nhập bằng khóa Zalo trả về ở mỗi lần đăng nhập (`ZALO_STORAGE_DKEY_LAYER`); khi đó dữ liệu cục bộ chỉ mở được sau khi đăng nhập |
| `dpapi.scope` | `CurrentUser` | hoặc `LocalMachine` (dịch vụ Windows) |
| `systemdCreds.withKey`, `systemdCreds.user` | `auto` | `host`, `tpm2`, `host+tpm2` hoặc `auto`; `user: true` cho unit có `User=` (cần systemd 256) |
| `kms.backend`, `kms.key` | | `aws`, `gcp`, `azure` hoặc `vault`, và id của khóa (`ZALO_KMS_BACKEND`, `ZALO_KMS_KEY`); SDK của dịch vụ đám mây là peer dependency tùy chọn, bạn tự cài |
| `passphrase.file` | | tệp chứa passphrase (`ZALO_STORAGE_PASSPHRASE_FILE`); dưới systemd, `$CREDENTIALS_DIRECTORY/zalo-storage-passphrase` được tự tìm thấy mà không cần đặt gì |
| `env.variable` | `ZALO_STORAGE_KEY` | biến chứa khóa của bộ `env` (yếu: bị cảnh báo ở mỗi lần khởi động) |
| `accounts.<ownId>.<mục của bộ cung cấp>`, `accounts.<ownId>.dkeyLayer` | | đặt riêng cho một tài khoản, ví dụ khóa KMS của một tenant (`accounts.<ownId>.kms.key`): thắng cả cấp trên cùng **lẫn** biến môi trường cho tài khoản đó, nên daemon, `za`, unit purge và unit sao lưu đều mở được keyring của nó. `account security provider kms <ownId> --key <id>` ghi khóa này |
| `rowMac.verifyOnRead` | `actions` | `off`: trích dẫn, chuyển tiếp, xóa, thu hồi, thả cảm xúc, ghim và `msg media` không còn kiểm tra MAC của dòng tin trong cache trước |
| `quota.*`, `retention.*` | không giới hạn, `minFree` `2GB`, `keep` | hạn mức dung lượng, phần đĩa chừa trống và quy tắc theo tuổi, đặt riêng theo tài khoản dưới `accounts.<ownId>`: [Hạn mức dung lượng và thời gian lưu giữ](#hạn-mức-dung-lượng-và-thời-gian-lưu-giữ) |
| `groups.onLeave` | `purge` | lịch sử cục bộ của nhóm đã rời sẽ ra sao, đặt riêng dưới `accounts.<ownId>.groups`: [Rời nhóm](#rời-nhóm-groupsonleave) |

`storage.json` không phải JSON hợp lệ sẽ chặn mọi lệnh cần khóa (một cài đặt có thể làm yếu lớp bảo vệ không bao giờ được đoán). Các khóa của bộ cung cấp chỉ được đọc khi khởi động: chính sách chạy từ chối chúng với `restartRequired`.

---

## 3. Các mô hình nên dùng

Mỗi mô hình nêu các tệp và lệnh. Thay `<ownId>` bằng id tài khoản lấy từ `zalo-agent account list`, và mọi `CHANGE_ME…` bằng giá trị từ `openssl rand -hex 32`.

### 3.1 Trên máy · AI agent · stdio

Cho Claude Code, Claude Desktop hoặc Cursor trên chính máy giữ tài khoản. Không port, không token: client tự khởi động máy chủ và nói chuyện qua stdin/stdout.

- Tệp: không bắt buộc. Tùy chọn [`mcp-config/local-agent.json`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/mcp-config/local-agent.json) tại `~/.zalo-agent-cli/mcp-config.json`.
- Client: [`clients/claude-code-stdio.json`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/clients/claude-code-stdio.json) (`~/.claude/settings.json`, hoặc tệp tương đương của client).
- Nhiều tài khoản: mỗi tài khoản một mục máy chủ, mỗi mục có `--account` riêng.

### 3.2 Trên máy · cùng máy · HTTP trên loopback

Cho backend, n8n hoặc container chạy cùng máy mà không dùng được stdio.

```bash
# ~/.zalo-agent-cli/server.env (quyền 0600), ví dụ server-loopback.env của trường hợp b:
#   ZALO_MCP_HTTP_PORT=3847
#   ZALO_MCP_AUTH_TOKEN=CHANGE_ME_64_HEX_CHARACTERS
zalo-agent --env-file ~/.zalo-agent-cli/server.env mcp start --account <ownId>
```

- Bind mặc định là `127.0.0.1`: không gì từ ngoài máy kết nối được. **Vẫn nên đặt token**: nếu không, bất kỳ người dùng cục bộ nào, và bất kỳ trang web nào trong trình duyệt trên máy, đều có thể chạm tới (máy chủ trả lời mọi origin).
- Container truy cập máy chủ bind loopback qua `host.docker.internal` trên Docker Desktop (Windows, macOS). Trên Linux, cho container `--add-host=host.docker.internal:host-gateway` và bind vào địa chỉ cầu Docker (`ZALO_MCP_HOST=172.17.0.1`) thay vì `0.0.0.0`.
- Lấy [`env/crm-backend.env`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/env/crm-backend.env) làm điểm xuất phát và bỏ các dòng webhook nếu không cần.

### 3.3 LAN · AI agent và CRM ở máy khác

```bash
zalo-agent --env-file /etc/zalo-mcp/lan.env mcp start --account <ownId>
```

- Tệp: [`env/lan-server.env`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/env/lan-server.env) và, nếu muốn, [`mcp-config/lan.json`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/mcp-config/lan.json).
- Bind vào địa chỉ LAN (`ZALO_MCP_HOST=192.168.1.20`), không dùng `0.0.0.0` trên máy nhiều giao diện mạng. **Token là bắt buộc**: không có token, máy chủ in `WARNING: no --auth token` và phục vụ bất kỳ ai tới được port.
- Chặn port bằng firewall theo mạng con (`ufw allow from 192.168.1.0/24 to any port 3847`).
- HTTP trên LAN tin cậy là chấp nhận được; nếu LAN dùng chung, thêm TLS bằng `ZALO_MCP_TLS_CERT` / `ZALO_MCP_TLS_KEY` (chứng chỉ từ CA riêng hoặc `mkcert`).
- Client dùng `http://192.168.1.20:3847/mcp` với `Authorization: Bearer <token>`.

### 3.4 Internet · AI agent (claude.ai connector, agent từ xa)

Giữ engine trên loopback và đặt reverse proxy TLS phía trước.

- Tệp: [`env/internet-server.env`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/env/internet-server.env), [`mcp-config/internet.json`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/mcp-config/internet.json) và một mẫu proxy: [`proxy/Caddyfile.internet`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/proxy/Caddyfile.internet) hoặc [`proxy/nginx.internet.conf`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/proxy/nginx.internet.conf).
- Proxy không được đệm phản hồi và phải cho phép đọc tối thiểu 310 giây: `/events/wait` giữ một request tới 300 giây. Cả hai mẫu đều được kiểm thử điều này.
- **Kết nối rảnh được giữ 75 giây** (engine 3.11.0; header 80 giây), ở cả máy chủ MCP lẫn fleet controller: lâu hơn thời gian một proxy nên giữ kết nối rảnh tới upstream của nó, nên proxy không bao giờ gửi request trên một socket máy chủ đang đóng (trước đây, mặc định 5 giây của Node thỉnh thoảng gây reset và một lỗi 502 mà bên gọi không thể thử lại). Giữ thời gian rảnh upstream của proxy dưới 75 giây.
- **Xác thực:** bearer token cho script và backend; OAuth 2.1 cho các connector từ xa đòi hỏi nó (bên dưới). Đặt `ZALO_MCP_PUBLIC_URL` (hoặc `publicUrl`) là địa chỉ `https://` công khai: OAuth issuer, endpoint MCP và mọi link tới trang dùng một lần đều được dựng từ đó. Nếu không, link dùng địa chỉ của chính server, còn metadata OAuth và header `WWW-Authenticate` được dựng từ header `Host` của request (`X-Forwarded-Host` / `X-Forwarded-Proto` chỉ được tin khi đến từ một proxy trong `trustedProxies`); khi OAuth bật và server nghe ngoài loopback, server từ chối khởi động nếu thiếu nó. (`ZALO_MCP_ISSUER_URL`, `--issuer-url` và `oauth.issuerUrl` là tên cũ của nó từ 2.x, vẫn dùng được.)
- HTTPS gốc (`--cert` / `--key`) không qua proxy chạy được, nhưng engine **còn cố nghe thêm port 443** bên cạnh port của bạn. Nên dùng proxy.
- Thêm những gì engine không có: danh sách IP được phép tại proxy, và log không bao giờ ghi header `Authorization`. Engine chỉ giới hạn tốc độ request ở các endpoint OAuth. Máy chủ trả `Access-Control-Allow-Origin: *` cho hầu hết origin (trừ câu trả lời `/register` có chứa client secret); xóa hoặc thay header này tại proxy nếu không muốn trình duyệt gọi.

#### OAuth cho connector từ xa (Claude.ai, Claude Desktop, Gemini)

OAuth **tắt trừ khi bạn bật** (từ 3.0.1): server chỉ có `--auth` / `ZALO_MCP_AUTH_TOKEN` phục vụ bearer token và trả `404` cho mọi route OAuth, kể cả các tài liệu discovery. OAuth bật khi có một client được cấu hình (`ZALO_MCP_OAUTH_CLIENT_SECRET`, `oauth.redirectUris`, hoặc một mục `oauth.clients[]`) hoặc khi bật đăng ký động.

**Trước lần kết nối đầu tiên**

1. Địa chỉ công khai: `ZALO_MCP_PUBLIC_URL=https://zalo.example.com`. Đó là issuer, và endpoint MCP là `<publicUrl>/mcp`. Base path cũng được (`https://zalo.example.com/a/<ownId>`): server trả lời cả các URL discovery chèn đường dẫn (`/.well-known/oauth-authorization-server/a/<ownId>`), và Caddyfile nhiều tài khoản (`fleet generate --domain`) chuyển chúng từ gốc host vào tài khoản.
2. Một secret của server để ký token: bearer token (`ZALO_MCP_AUTH_TOKEN`), nếu không có thì client secret đầu tiên. Khóa ký được dẫn xuất từ nó theo từng tài khoản, nên token của tài khoản này bị tài khoản khác từ chối. Đổi nó là đăng xuất mọi OAuth client.
3. Mật khẩu xác nhận: `zalo-agent mcp approver set --account <ownId>`. Mỗi lần kết nối mở một trang dùng một lần trên server này trong trình duyệt của người đang kết nối; trang cho biết client nào xin quyền và sẽ quay về đâu, rồi hỏi mật khẩu này (với `approval.secret: "pin"` thì hỏi PIN chat ẩn). Chỉ sau khi bấm **Approve** client mới nhận được code. Chưa đặt bí mật người duyệt thì `/authorize` từ chối và nói rõ lý do.

**Client tĩnh hay đăng ký động**

- **Client tĩnh** (khuyên dùng): bạn chọn id và secret, đưa cả hai cho connector, và liệt kê callback URL của connector. Một client: `ZALO_MCP_OAUTH_CLIENT_ID`, `ZALO_MCP_OAUTH_CLIENT_SECRET`, `ZALO_MCP_OAUTH_REDIRECT_URIS`. Nhiều hơn: `oauth.clients[]` trong `mcp-config.json`, mỗi mục `{clientId, clientSecret, redirectUris}`. Secret chỉ xác thực đúng client của nó tại `/token`: nó không phải bearer token cho `/mcp` (`oauth.secretsAsBearer: true` khôi phục hành vi 3.0.0). Client có `redirectUris` mà không có secret là client công khai.
- **Đăng ký động** (`ZALO_MCP_OAUTH_DYNAMIC_REGISTRATION=true`): connector tự đăng ký tại `/register` (RFC 7591) và nhận một client riêng, công khai trừ khi nó xin secret; secret đó ngẫu nhiên theo từng client và chỉ được lưu dạng hash. Bắt buộc có `redirect_uris`. Tối đa 100 client (client chưa từng dùng bị bỏ sau một ngày khi danh sách đầy) và 10 lần đăng ký mỗi giờ cho mỗi địa chỉ; đăng ký vẫn còn sau khi khởi động lại. Mỗi lần kết nối vẫn cần bạn duyệt.
- Redirect URI so khớp chính xác. Chỉ `https`, hoặc `http` trên `127.0.0.1`, `[::1]` hay `localhost`, nơi mọi port đều khớp (RFC 8252). `javascript:`, scheme tùy chỉnh và `http` ở nơi khác bị từ chối.

**Custom connector của Claude.ai, và Claude Desktop** (Claude Desktop dùng các connector của tài khoản Claude):

1. Trên server: `ZALO_MCP_OAUTH_CLIENT_ID=zalo-connector`, `ZALO_MCP_OAUTH_CLIENT_SECRET=<openssl rand -hex 20>`, `ZALO_MCP_OAUTH_REDIRECT_URIS=https://claude.ai/api/mcp/auth_callback,https://claude.com/api/mcp/auth_callback`; khởi động lại.
2. Trong Claude: Settings → Connectors → Add custom connector. URL `https://zalo.example.com/mcp`; trong Advanced settings, điền OAuth Client ID và Client Secret ở trên. (Nếu bật đăng ký động thì để trống cả hai.)
3. Connect. Một tab mở trang duyệt của server này: nhập mật khẩu xác nhận, bấm Approve. Claude quay lại cuộc trò chuyện đã kết nối.

**Gemini** (custom MCP connector của Gemini Enterprise, Connected Apps):

1. Trên server, một client cho Gemini với callback mà form thiết lập của nó hiển thị (của Google là `https://vertexaisearch.cloud.google.com/oauth-redirect`), ví dụ trong `oauth.clients[]`: `{"clientId": "gemini", "clientSecret": "<ngẫu nhiên>", "redirectUris": ["https://vertexaisearch.cloud.google.com/oauth-redirect"]}`.
2. Trong form của Gemini: MCP URL `https://zalo.example.com/mcp`, authorization URL `https://zalo.example.com/authorize`, token URL `https://zalo.example.com/token`, client id và secret, scope `mcp:tools` (hoặc `ACCESS_VIEW_MANAGE_MCP_CONTENT` nếu nó yêu cầu scope đó).
3. Authorize: trang duyệt mở ra; nhập mật khẩu xác nhận, bấm Approve.

**Giao thức.** Authorization code với PKCE chỉ `S256` (`plain` và thiếu challenge bị từ chối); gửi lại `redirect_uri` tại `/token`; `iss` trong câu trả lời authorization (RFC 9207); `resource` (RFC 8707) nếu có phải là `<publicUrl>/mcp`. Scope: `mcp:tools`, `offline_access`, `ACCESS_VIEW_MANAGE_MCP_CONTENT`; scope nào cũng cấp toàn bộ tool của tài khoản này, không có scope hẹp hơn. `client_credentials` dành cho client bảo mật tự hành động (một backend). Route: `/.well-known/oauth-protected-resource[/mcp]`, `/.well-known/oauth-authorization-server`, `/authorize`, `/token`, `/register` (khi bật), `/revoke`. Không có OpenID Connect (`/.well-known/openid-configuration` là `404`). `/register`, `/authorize`, `/token` và `/revoke` bị giới hạn tốc độ theo địa chỉ client (`429` kèm `Retry-After`).

**Thời hạn token và thu hồi.** Access token sống 1 giờ (`oauth.accessTokenTtl`) và mang issuer cùng audience, cả hai đều được kiểm tra. Refresh token sống 30 ngày kể từ lần dùng cuối (`oauth.refreshTokenTtl`) và được xoay vòng mỗi lần refresh; một refresh token dùng hai lần sẽ thu hồi toàn bộ kết nối đó, và connector phải được cấp quyền lại. Để kết thúc một kết nối: `POST /revoke` (RFC 7009) kèm token và thông tin xác thực của client; hoặc bỏ client khỏi cấu hình rồi khởi động lại (token của nó ngừng hoạt động ngay); hoặc, khi server đã dừng, xóa `<thư mục tài khoản>/oauth-state.json` (mọi kết nối và đăng ký OAuth). File đó (`0600`) giữ các client đã đăng ký và một bản ghi cho mỗi kết nối, chỉ có hash; authorization code nằm trong bộ nhớ và không còn sau khi khởi động lại.

**Nâng cấp từ 3.0.0.** `--auth` một mình không còn bật OAuth, và client secret OAuth không còn mặc định lấy giá trị của nó: đặt `ZALO_MCP_OAUTH_CLIENT_SECRET` (và các redirect URI của nó) để giữ connector. Đăng ký động mặc định tắt. Client secret không còn là bearer token. Token do 3.0.0 cấp không còn được chấp nhận: mọi connector phải cấp quyền lại, qua trang duyệt.
- **Các mẫu proxy định tuyến gì:** `/zalo/qr/*` tới port QR của lần đăng nhập (18927), `/zalo/secure/*` và `/zalo/media/*` tới máy chủ MCP (media không bao giờ bị nén, để byte range và tua video hoạt động), còn **`/zalo/admin/*`, `/metrics` và `/status` trả 404**: gọi admin API qua loopback (`ssh -L 3847:127.0.0.1:3847 <host>`), qua VPN, hoặc qua một host admin riêng mà chỉ địa chỉ của console tới được ([trường hợp d](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/use-cases/d-crm-backend/README.vi.md)). Đặt `ZALO_MCP_TRUSTED_PROXIES=127.0.0.1` khi chạy sau proxy, nếu không mọi client đều trông như chính proxy với giới hạn theo client của link media.

### 3.5 Backend cho CRM

CRM cần ba thứ từ một tài khoản: **nghe** tin mới, **gửi**, và **bắt kịp** sau thời gian CRM ngừng. Đó là ba cơ chế khác nhau.

**Nghe: đẩy bằng webhook.** Tệp: [`env/crm-backend.env`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/env/crm-backend.env), [`mcp-config/crm-backend.json`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/mcp-config/crm-backend.json).

- `mcp start` gửi `{event: "message", accountId, msgId, threadId, threadType, senderId, senderName, text, timestamp, type, attachment, replyTo}` cho mỗi tin qua được `watchThreads`, với `threadType` là `"dm"` hoặc `"group"`, và `event: "undo"` cho một lần thu hồi. `senderName` ưu tiên biệt danh mà chủ tài khoản đặt cho người gửi, kèm `senderAlias` và `senderZaloName` bên cạnh. `listen -w` gửi dạng khác, phong phú hơn (`{accountId, event, msgId, threadId, type, isSelf, uidFrom, dName, msgType, content, …}`) và cả sự kiện bạn bè, nhóm, reaction, đã đọc. Chọn một cách cho mỗi tài khoản.
- Mỗi lần gửi kèm `Authorization: Bearer <secret>` và `X-Zalo-Signature: sha256=<HMAC-SHA256 dạng hex của body gốc>`. Xác minh chữ ký trên **byte gốc**: [`clients/crm-webhook-receiver.mjs`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/clients/crm-webhook-receiver.mjs) (Node) và [`clients/crm_webhook_receiver.py`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/clients/crm_webhook_receiver.py) (Python) làm đúng việc đó.
- **Sự kiện trực tiếp đi trước** (engine 3.11.0). Tin được lấy lại sau khi mất kết nối (lượt bắt kịp của self-heal, khôi phục khoảng trống, tin của Zalo Bot được giữ lại khi tài khoản đang mở ở nơi khác) mang `recovered: true` bên cạnh `catchUp: true`, giữ `timestamp` gốc, và chờ trong làn thứ hai của outbox, chỉ được gửi khi không còn sự kiện trực tiếp nào chờ: hàng nghìn tin cũ tồn đọng không bao giờ giữ chân một tin mới. Cả hai làn còn nguyên sau khi khởi động lại; `mcp webhook status` đếm riêng các tin được lấy lại (`pendingRecovered`).
- **Giao nhận bền vững, đúng thứ tự, ít nhất một lần.** Mỗi sự kiện được ghi vào `webhook-outbox.db` trong thư mục tài khoản trước khi gửi, nên bên nhận hỏng, chậm (mỗi POST có 10 giây) hoặc trả khác 2xx chỉ tạo ra tồn đọng chứ không mất tin: bên gửi thử lại với thời gian chờ 1 giây nhân đôi đến 30 giây (engine 3.4.1; trước đó là 5 phút), giữ mọi sự kiện phía sau sự kiện đang lỗi để không đảo thứ tự, và tiếp tục sau khi khởi động lại hoặc bị sập. Payload bị bên nhận từ chối vì sai định dạng (400, 413, 422) được chuyển vào **dead-letter**, sự kiện chưa giao quá `ZALO_WEBHOOK_MAX_AGE` (24 giờ) cũng vậy. Theo dõi bằng `zalo-agent mcp webhook status`, xem bằng `mcp webhook list --dead`, đưa trở lại hàng đợi bằng `mcp webhook retry`.
- **Trả 2xx ngay, xử lý sau, và loại trùng theo id tin nhắn.** Ít nhất một lần nghĩa là một tin có thể đến hai lần (sập sau khi bạn trả lời nhưng trước khi bên gửi kịp ghi nhận). Mỗi POST có `X-Zalo-Attempt` và `X-Zalo-Delivery: <đầu>-<cuối>` (số thứ tự trong outbox).
- **Gộp (batch).** Với `ZALO_WEBHOOK_BATCH_SIZE=10`, tối đa mười sự kiện đang chờ đi chung một POST dạng `{"event":"batch","accountId":…,"count":N,"events":[…]}`, chữ ký tính trên toàn bộ body; một sự kiện đơn lẻ vẫn là payload thường. Các bộ nhận mẫu xử lý được cả hai. Bật khi tồn đọng hoặc nhiều tài khoản khiến một POST mỗi tin là quá nhiều.
- **Sự kiện hệ thống** đi qua cùng webhook (chỉ id và số đếm, không bao giờ có tên): `account_state` (trạng thái của tài khoản: `stopped`, `idle`, `connecting`, `connected`, `kicked`, `yielded`, `login_needed`, `signed_out`, `maintenance`; xem [hiện diện theo nhu cầu](#người-dùng-giới-hạn-luôn-kết-nối-và-hiện-diện-theo-nhu-cầu)), `storage_quota` ([hạn mức](#hạn-mức-dung-lượng-và-thời-gian-lưu-giữ)), `group_gone` ([rời nhóm](#rời-nhóm-groupsonleave)), `queue_overflow` (Zalo đã bỏ một phần hàng đợi offline: `{event, accountId, fromTs, toTs, queues, direct, groups, pending, command}`; tin nhắn nhóm được đọc lại từ kho cloud của nhóm, khoảng trống 1-1 vẫn chờ xử lý kèm lệnh `sync --from` để khôi phục), `session_expiring` (phiên đăng nhập đã lưu tự hết hạn khoảng 90 ngày sau lần đăng nhập QR và không gì gia hạn nó: `{event, accountId, expiresAt, daysLeft, expired, threshold, command, at}`, gửi một lần cho mỗi mốc vượt qua, còn 14, 7, 3 và 1 ngày, và `threshold: 0` khi đã hết hạn, được nhớ qua các lần khởi động lại; gia hạn bằng một lần đăng nhập QR, `zalo-agent --account <id> login` rồi khởi động lại daemon, hoặc thêm bằng QR qua fleet controller, vẫn giữ device id; khi đã hết hạn thì `account_state` `signed_out` theo sau; khi có `publicUrl`, từ 7 ngày trước khi hết hạn nó mang một liên kết gia hạn dùng một lần, `renewUrl` kèm `renewExpiresAt`, và được gửi lại với mỗi liên kết mới, xem [gia hạn phiên đăng nhập đã lưu](#gia-hạn-phiên-đăng-nhập-đã-lưu-sessionrenew)), `session_renewed` (điện thoại đã gia hạn đăng nhập qua liên kết đó và máy chủ đang dùng nó: `{event, accountId, expiresAt, daysLeft, deviceKept, at}`) và, với `approval.deliver: "webhook"`, `approval_requested`. Tin nhắn đến khi socket đang tạm nghỉ được gửi ở lần kết nối kế tiếp với `catchUp: true`. Hãy định tuyến theo `event` và bỏ qua sự kiện bạn không biết.

**Nghe: kéo.** `GET /events/wait?timeout=55&since=<cursor>` trả về mọi tin đang chờ trong bộ đệm (`&limit=<n>` giới hạn số tin), hoặc `{"status":"timeout"}`, kèm cursor để tiếp tục. Phản hồi có `messages` (đúng thứ tự), `count`, `hasMore` và `cursor` là của tin **cuối**, nên `since=<cursor>` tiếp tục đúng chỗ lô vừa kết thúc; `message` là tin đầu. **Thay đổi không tương thích ở 3.0.0:** trước đây mặc định là một tin mỗi lần gọi; client chỉ đọc `message` rồi đi tiếp từ `cursor` giờ sẽ bỏ sót phần còn lại của lô: hãy đọc `messages`, hoặc gửi `limit=1`. Khi có `limit`, để xả một đống tồn, gọi lại ngay khi `hasMore` còn true; `settle=200` (ms, tối đa 5000) chờ thêm chừng đó sau tin đầu tiên để một đợt tin đến dồn vào một phản hồi. `limit` và `settleMs` cũng có ở tool `zalo_wait_for_message` và ở `mcp wait --limit --settle`. Bộ đệm phía sau giữ tối đa `limits.bufferMaxSize` tin cho mỗi thread trong `limits.bufferMaxAge` (mẫu CRM nâng cả hai lên 2.000 và 6 giờ). Quá mức đó, đọc cache bằng `zalo_get_history` / `zalo_get_messages`.

**Gửi.** Một lời gọi JSON-RPC tới `POST /mcp`: [`clients/crm-send-message.sh`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/clients/crm-send-message.sh). Gửi `Accept: application/json, text/event-stream` (thiếu một trong hai, máy chủ trả 406); phản hồi là một dòng SSE `data:`, và gửi thành công trả về `{"success":true,"msgId":…,"cliMsgId":…,"threadType":"dm"}` (`threadType` là `"dm"` hoặc `"group"`, trong lời gọi cũng như trong phản hồi). `threadId` là id người dùng cho tin nhắn riêng hoặc id nhóm cho nhóm. Mỗi request `/mcp` dựng một máy chủ mới với đủ 39 tool, tốn vài mili giây CPU: ổn cho CRM, và là lý do một tài khoản chạm trần khoảng 60–170 request/giây (xem [`docs/deployment.vi.md`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/deployment.vi.md) §1.4).

**Bắt kịp.** Sau thời gian ngừng, hỏi những gì đã lỡ: `zalo_get_history` theo từng thread (đặt `since` là lúc dừng, hoặc dùng `last`, thì tool trả các tin trong khoảng đó từ cũ đến mới và phân trang bằng `nextSince`), hoặc `zalo-agent sync --from <date>` (có thể yêu cầu chủ tài khoản xác nhận trên điện thoại).

**Trò chuyện ẩn và trang nhập bảo mật.** Các cuộc trò chuyện ẩn của tài khoản bị bỏ khỏi mọi thứ CRM đọc (`hiddenChats: "exclude"`); `contentless` gửi sự kiện webhook `{event: "message", hidden: true, accountId}` không có thread id hay nội dung, như chấm chưa đọc mà Zalo hiện. Mọi thứ một người phải gõ hoặc duyệt (mã PIN trò chuyện ẩn, một lần duyệt của `confirmMode: "human"`) là một trang dùng một lần trên chính port của server, `/zalo/secure/<token>`: kết quả của tool có `secureUrl`, `ticketExpiresAt` (5 phút) và `retryWith.ticket`; CRM hiện link cho chủ tài khoản và gọi lại với `ticket` khi họ làm xong. Cho `/zalo/secure/` đi qua cùng proxy với `/mcp` và đặt `publicUrl` là địa chỉ công khai của nó (link không bao giờ được dựng từ header `Host` của request). Trang không cần bearer token (token của nó là chìa khóa), gửi `Cache-Control: no-store`, không tải gì từ nơi khác, và token bị che trong log request. Xem [`docs/deployment.vi.md`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/deployment.vi.md) §5.5.

**Duyệt ngay trong giao diện của CRM.** Với `approval.deliver: "webhook"` link không bao giờ đi qua agent: server POST `{event: "approval_requested", accountId, kind, action, wouldDo, target, secureUrl, expiresAt, approverSecret}` tới webhook (xếp hàng và ký như sự kiện tin nhắn), CRM hiện `wouldDo` và link cho một người, còn kết quả của tool chỉ có `{confirmationRequired hoặc pinRequired: true, approvalPending: true, ticket, ticketExpiresAt, deliveredTo: "webhook"}`. CRM gọi lại với `ticket` đó khi người kia làm xong; ticket không phải token của trang, nên không gì trong kết quả mở được trang. Khi link buộc phải đi qua agent, hãy đặt mật khẩu xác nhận (`zalo-agent mcp approver set`) hoặc `approval.secret: "pin"`, để trang hỏi điều chỉ người đó biết.

### 3.6 Nhiều tài khoản

Một tài khoản là một tiến trình, một WebSocket, một tệp SQLite và một port: không có chế độ nhiều tài khoản trong một tiến trình. Chạy **một instance systemd cho mỗi tài khoản** với tệp env riêng:

- [`systemd/zalo-mcp@.service`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/systemd/zalo-mcp@.service): tên instance chính là id tài khoản; token và port lấy từ `/etc/zalo-mcp/accounts/<id>.env`, nên không có gì bí mật trên dòng lệnh. Các instance giãn thời điểm khởi động ngay trong daemon (`ZALO_START_JITTER=30` trong `common.env`: mỗi lần khởi động đều đăng nhập và nạp danh sách của tài khoản; cả đàn khởi động cùng lúc là thời điểm nặng nhất) và mỗi instance bị giới hạn 600 MB (instance nhàn rỗi khoảng 100 MB). `ReadWritePaths` duy nhất của nó là thư mục cấu hình của user dịch vụ; passphrase của bộ cung cấp khóa đến từ drop-in [`systemd/credentials.conf`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/systemd/credentials.conf) (`LoadCredentialEncrypted=`).
- [`systemd/common.env`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/systemd/common.env) cho phần chung của các unit (chỉ các unit đọc: không đặt đường dẫn ở đây), [`env/account.env`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/env/account.env) cho từng tài khoản (token, port và `ZALO_MCP_PUBLIC_URL`), và [`systemd/home.env`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/systemd/home.env), tức `~/.zalo-agent-cli/.env` của user dịch vụ: mọi lệnh đều đọc nó, nên các đường dẫn của máy (`ZALO_DATA_DIR`, `ZALO_MEDIA_DIR`) đặt ở đây và lệnh CLI chạy tay mở đúng các file mà unit dùng.
- [`systemd/za`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/systemd/za): chạy CLI dưới user dịch vụ, cùng home, `common.env` và credential như các unit; [`systemd/zalo-fleet-check.*`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/systemd/zalo-fleet-check.service) (`fleet status --check` mỗi 5 phút) và [`systemd/zalo-backup.*`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/systemd/zalo-backup.service) (`db backup` mỗi đêm); [`systemd/zalo-policy-audit.logrotate`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/systemd/zalo-policy-audit.logrotate).
- [`systemd/zalo-mcp-purge.service`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/systemd/zalo-mcp-purge.service) và [`systemd/zalo-mcp-purge.timer`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/systemd/zalo-mcp-purge.timer): chạy `fleet purge --yes` mỗi giờ, để tài khoản có daemon đang dừng vẫn được xóa theo hạn mức và thời gian lưu giữ (dưới `daemon.lock` của nó), và daemon có lịch riêng bị trễ được yêu cầu chạy ngay.
- **`zalo-agent fleet generate --out <dir>`** ghi toàn bộ những thứ trên cho các tài khoản được nêu tên, hoặc mọi tài khoản đã đăng ký (unit, timer, file env với token tự sinh cho từng tài khoản, `storage.json`, drop-in, `za`, bảng port, và với `--domain` thì Caddyfile và URL công khai của từng tài khoản), rồi in các bước cài đặt; `fleet status` cho xem mọi daemon trong một bảng, `fleet start` / `restart` khởi động theo từng lô được xáo trộn, và `fleet restart --unhealthy` chỉ khởi động lại những cái đang chết (xem [`docs/deployment.vi.md`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/deployment.vi.md) §4.8).
- **`zalo-agent fleet serve`** là fleet controller cho CRM hoặc console: một admin API cho mỗi máy (`/zalo/admin/accounts`: liệt kê, khởi động, dừng, khởi động lại, presence wake/park/resume, đăng xuất và gỡ tài khoản có xác nhận, thêm tài khoản mới bằng QR, luồng SSE `account_state` ở `GET /zalo/admin/events`), chỉ nhận thông tin xác thực admin, trên `ZALO_FLEET_CONTROLLER_PORT` (mặc định 3899), cùng `ZALO_FLEET_SUPERVISOR`, `ZALO_FLEET_DOMAIN`, `ZALO_FLEET_QR_FLOWS` và `ZALO_FLEET_WEBHOOK[_SECRET]` ở bảng trên; unit mẫu [`systemd/zalo-fleet-controller.service`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/systemd/zalo-fleet-controller.service). Với hiện diện theo nhu cầu, `ZALO_CONNECT_SLOTS` (mẫu đặt 16) giữ cho nhiều tài khoản không thức cùng lúc.
- Một kế hoạch port, ví dụ `3900 + n`, ghi trong một bảng (`fleet ports` giữ bảng đó giúp bạn). Sau một tên miền: [`proxy/Caddyfile.multi-account`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/proxy/Caddyfile.multi-account) định tuyến `/a/<ownId>/…` tới đúng port; dùng bearer token, mỗi tài khoản một token.
- Cho mỗi tài khoản **proxy riêng** khi đăng nhập (`zalo-agent login --proxy …`) và dấu vân tay thiết bị riêng (tự động): hàng trăm tài khoản từ một địa chỉ là điều khiến tài khoản bị khóa.
- Cài đặt chung trong `mcp-config.json`, khác biệt theo tài khoản trong khối `accounts` của nó ([`mcp-config/multi-account.json`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/mcp-config/multi-account.json)).
- Đọc §1.4 của [`docs/deployment.vi.md`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/deployment.vi.md) trước khi vượt quá vài chục tài khoản.
- `common.env` đặt `ZALO_FLEET_SUPERVISOR=systemd` (để `fleet start`/`stop`/`restart` điều khiển các unit), `ZALO_LOG_LEVEL=info`, `ZALO_START_JITTER=30` và `ZALO_CONNECT_SLOTS=16`: các daemon chạy **theo nhu cầu** (chỉ giữ socket khi có việc cần, [Hiện diện](Hiện-Diện)), và tối đa 16 daemon thức dậy cùng lúc. `ZALO_PRESENCE_MODE=always-on` trong tệp env của một tài khoản (hoặc `presence.mode` trong chính sách chạy) cho tài khoản đó chạy thời gian thực. Quy tắc polkit của bộ điều khiển fleet: [`systemd/zalo-fleet-polkit.rules`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/systemd/zalo-fleet-polkit.rules); xem [Vận hành Fleet & CRM](Vận-Hành-Fleet-&-CRM).
- Bộ file đầy đủ theo từng trường hợp sử dụng (desktop, LAN, VPS, CRM, SaaS), mỗi bộ có README: [`config-samples/use-cases/`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/use-cases/).

### 3.7 Năm bộ mẫu theo trường hợp sử dụng

Mỗi thư mục trong [`config-samples/use-cases/`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/use-cases/) là một bộ đầy đủ: mọi tệp cần có, chỗ đặt từng tệp, và README tiếng Anh lẫn tiếng Việt. Các tệp dùng chung giống từng byte với khối gốc hoặc với đầu ra của `fleet generate` (có test kiểm tra).

| Bộ | Dành cho | Thêm gì |
|---|---|---|
| [a-desktop-stdio](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/use-cases/a-desktop-stdio/README.vi.md) | một người, Claude Desktop hoặc Claude Code trên máy Windows hoặc macOS của mình | MCP qua stdio (luôn kết nối khi client đang chạy), cấu hình client, bộ cung cấp khóa mặc định viết rõ ra |
| [b-desktop-lan-http](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/use-cases/b-desktop-lan-http/README.vi.md) | máy chủ MCP HTTP trên desktop, cho chính máy đó hoặc mạng LAN | tệp env cho loopback và LAN, dịch vụ Windows (WinSW) và launchd agent trên macOS |
| [c-vps-few-accounts](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/use-cases/c-vps-few-accounts/README.vi.md) | một VPS Linux, một quản trị viên, vài tài khoản | một tên miền với đường dẫn riêng cho từng tài khoản (`/a/<ownId>/mcp`), bộ cung cấp passphrase qua `LoadCredentialEncrypted=`, `za`, các timer purge, kiểm tra và sao lưu, Caddy, ufw, journald; [MIGRATE.vi.md](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/use-cases/c-vps-few-accounts/MIGRATE.vi.md) chuyển tài khoản từ thư mục 2.5.9 trên Windows |
| [d-crm-backend](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/use-cases/d-crm-backend/README.vi.md) | tài khoản Zalo làm backend cho CRM | c, thêm webhook cho từng tài khoản, duyệt qua webhook, bộ điều khiển fleet, và một host admin chỉ địa chỉ của CRM tới được |
| [e-saas-kms](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/use-cases/e-saas-kms/README.vi.md) | một host SaaS chạy tài khoản của nhiều khách hàng | c với bộ cung cấp `kms`, mỗi tenant một khóa KMS trong `storage.json`, một tệp chính sách tenant |

Lên từ 2.5.9 cần cẩn thận: **sao lưu `~/.zalo-agent-cli` trước và dừng mọi tiến trình 2.x đang dùng nó**. Lệnh 3.0 đầu tiên niêm phong thông tin đăng nhập đã lưu, mã hóa `zalo.db` và media ngay tại chỗ, và không có đường quay lại dạng rõ ([Bảo mật](Bảo-Mật)).

---

## 4. Danh sách kiểm tra trước khi mở một port

| Kiểm tra | Lý do |
|---|---|
| đã đặt token (`ZALO_MCP_AUTH_TOKEN`), 32+ byte ngẫu nhiên | không có token, máy chủ phục vụ bất kỳ ai tới được, và chỉ nói điều đó trong log |
| token nằm trong tệp env quyền `0600`, không nằm trong cờ | cờ hiện trong `ps` và `/proc/<pid>/cmdline`; dòng log của daemon có che, `ps` thì không |
| `ZALO_MCP_HOST` là `127.0.0.1` sau proxy, hoặc một địa chỉ LAN cụ thể | `0.0.0.0` nghe trên mọi giao diện, kể cả giao diện công khai |
| TLS kết thúc tại proxy, hoặc đã đặt `--cert`/`--key` | bearer token qua HTTP thường đọc được trên đường truyền |
| proxy không ghi `Authorization` và không đệm `/events/wait` | token lọt vào log; long-poll bị cắt theo timeout của proxy |
| `GET /health` và `GET /ready` là hai route duy nhất không cần xác thực | chúng chỉ cho biết tiến trình có trả lời không và có phục vụ được tài khoản không (`/ready` trả 200 khi socket đang kết nối hoặc tạm nghỉ, 503 khi mất kết nối, đã nhường hoặc đã bị đăng xuất), không nói gì về bản thân tài khoản. `/status` và `/metrics` nằm sau token: đừng công bố chúng qua proxy |
| mỗi tài khoản một tiến trình, không bao giờ hai cho cùng tài khoản, và không đăng nhập trên trình duyệt cho tài khoản mà máy chủ đang giữ | phiên thứ hai của cùng lần đăng nhập đóng phiên thứ nhất (mã 3000); đăng nhập Zalo trên trình duyệt bằng QR thu hồi lần đăng nhập của máy chủ (`signed_out`). Điện thoại và ứng dụng Zalo trên máy tính thì không sao |
| `/zalo/admin/*` không bao giờ ra internet, và thông tin xác thực của nó không phải của agent | admin API đổi được hạn mức và chính sách; các mẫu proxy trả 404 cho nó |
| đã đặt bộ cung cấp khóa trên server Linux (`provider` trong `storage.json`) | không có desktop keyring thì mọi lệnh cần thông tin đăng nhập đã lưu đều dừng |
| `ZALO_MCP_PUBLIC_URL` là địa chỉ `https://` công khai, `ZALO_MCP_TRUSTED_PROXIES` là proxy | link duyệt, PIN, QR và media được dựng từ nó; giới hạn theo client cần địa chỉ client thật |

## 5. Kiểm tra một mô hình đã chạy đúng

```bash
# lên rồi, và token được thực thi (mong đợi 200, 401, 401):
curl -s -o /dev/null -w '%{http_code}\n' http://HOST:PORT/health
# tài khoản phục vụ được (200 khi kết nối hoặc tạm nghỉ; 503 khi mất kết nối, đã nhường hoặc bị đăng xuất), chi tiết nằm sau token:
curl -s -o /dev/null -w '%{http_code}\n' http://HOST:PORT/ready
curl -s -H "Authorization: Bearer $TOKEN" http://HOST:PORT/status | head -c 400
curl -s -o /dev/null -w '%{http_code}\n' -X POST http://HOST:PORT/mcp
curl -s -o /dev/null -w '%{http_code}\n' -X POST http://HOST:PORT/mcp -H 'Authorization: Bearer wrong'

# các tool được phục vụ (mong đợi 39 tên):
curl -s http://HOST:PORT/mcp -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}' | grep -o '"name":"zalo_[a-z_]*"' | wc -l

# daemon, log và socket của nó:
zalo-agent mcp start --account <ownId> --status
tail -f ~/.zalo-agent-cli/accounts/<ownId>/daemon.log   # khi chạy với -d
```

## Ghi chú

- Biểu mẫu custom connector của Claude từng cắt ngắn client secret dài 64 ký tự (khi đó yêu cầu token thất bại với `invalid_client`): hãy giữ `ZALO_MCP_OAUTH_CLIENT_SECRET` từ 40 ký tự trở xuống, ví dụ `openssl rand -hex 20`.
- Bộ `e-saas-kms` là bản thiết kế để bắt đầu: hãy thử backend KMS của nó với dịch vụ KMS của chính bạn trước khi dựa vào nó.
