# Lắng Nghe (`listen`)

Lắng nghe real-time: in các sự kiện Zalo, gửi chúng tới webhook, lưu thành JSONL, và ghi mọi tin nhắn vào cache cục bộ đã mã hóa.

```bash
# Lắng nghe cơ bản (chạy trên terminal: luôn kết nối, in ngay khi có sự kiện)
zalo-agent listen

# Chạy ngầm trong nền (log tại ~/.zalo-agent-cli/accounts/<ownId>/daemon.log)
zalo-agent listen -d

# Kiểm tra daemon chạy nền (health, hiện diện, trạng thái tài khoản) hoặc dừng nó
zalo-agent listen --status
zalo-agent listen --stop

# Chỉ tin nhắn cá nhân + webhook (secret lấy từ ZALO_WEBHOOK_SECRET, không đặt trên dòng lệnh)
zalo-agent listen -f user -w https://n8n.example.com/webhook/zalo

# Lưu sự kiện cục bộ dạng JSONL
zalo-agent listen --save ./zalo-logs

# Chế độ JSON + lưu + webhook
zalo-agent --json listen --save ./zalo-logs -w https://hooks.example.com/zalo

# Tự động chấp nhận lời mời kết bạn
zalo-agent listen --auto-accept

# Chỉ in một số loại sự kiện, kèm vài loại tùy chọn
zalo-agent listen -e message,read,typing,online

# Hiện cả hội thoại ẩn (hỏi mã PIN hội thoại ẩn; chỉ khi chạy trên terminal)
zalo-agent listen --include-hidden

# Daemon chạy nền đẩy từng sự kiện ngay khi nó đến (xem "Hiện diện")
ZALO_PRESENCE_MODE=always-on zalo-agent listen -d -w https://hooks.example.com/zalo

# Ghim listener vào một tài khoản đã đăng ký (chạy nhiều tài khoản cùng lúc)
zalo-agent listen --account <ownId> -w https://hooks.example.com/zalo
```

## Flag

| Flag | Mặc định | Mô tả |
|----|----------|-------|
| `--account <id>` | tài khoản đang dùng | Ghim đúng một account ID số đã đăng ký (hoặc đặt biến môi trường `ZALO_ACCOUNT`) |
| `-e, --events <types>` | `message,friend,group,reaction,read` | Danh sách loại sự kiện (phân tách bằng dấu phẩy) được in và chuyển tiếp. Xem [Sự kiện](#sự-kiện) để biết mỗi loại gồm gì và các loại tùy chọn (`typing`, `upload`, `catalog`, `reminder`, `devices`, `online`, `settings`, `conversation`, `quick-message`, `auto-reply`, `receipt`) |
| `-f, --filter <type>` | `all` | Lọc tin nhắn: `user` (cá nhân), `group` (nhóm), `all` |
| `-w, --webhook <url>` | — | POST mỗi sự kiện dạng JSON tới URL này (hàng đợi bền vững, xem bên dưới) |
| `--webhook-secret <secret>` | — | Ký mỗi webhook POST (`Authorization: Bearer <secret>` + `X-Zalo-Signature: sha256=<hmac>`). Nên dùng `ZALO_WEBHOOK_SECRET[_<ownId>]`: flag lộ trong danh sách tiến trình. Flag được ưu tiên; flag để trống bị từ chối |
| `--save <dir>` | — | Lưu sự kiện dạng JSONL (mỗi thread một file) |
| `--no-self` | — | Ẩn tin nhắn của chính mình khỏi output (vẫn được ghi vào cache) |
| `--auto-accept` | — | Tự động chấp nhận lời mời kết bạn |
| `--no-delivered-receipts` | — | Không báo "đã nhận" cho tin nhắn đến và cảm xúc nhận được (engine 4.3.0) |
| `--no-self-heal` | — | Không lấy bù những gì socket bị rớt hoặc đang tạm nghỉ đã lỡ. **Bị từ chối khi chạy hiện diện theo nhu cầu** (mặc định của daemon chạy nền): hãy chạy trên terminal hoặc always-on |
| `--log-level <level>` | `info` | `error`, `warn`, `info` hoặc `debug` cho `daemon.log` (và stderr khi chạy trên terminal). Hoặc `ZALO_LOG_LEVEL[_<ownId>]`; `ZALO_LOG_FORMAT=json`, `ZALO_LOG_MAX_SIZE` (mặc định `50m`) và `ZALO_LOG_KEEP` (mặc định 3) để xoay vòng log |
| `--include-hidden` | — | Hiện cả sự kiện của hội thoại ẩn: hỏi mã PIN hội thoại ẩn lúc khởi động, ở dấu nhắc không hiện ký tự. **Chỉ khi chạy trên terminal** (daemon chạy nền không hỏi được) |
| `--hidden-contentless` | — | Báo sự kiện trong hội thoại ẩn dưới dạng `{event, hidden: true}`, không có thread id hay nội dung |
| `--pin-stdin` | — | Đọc mã PIN cho `--include-hidden` từ standard input |
| `-d, --daemon` | — | Chạy ngầm trong nền (ghi log vào `accounts/<ownId>/daemon.log`); mặc định chạy **on-demand** |
| `--stop` | — | Dừng an toàn daemon chạy nền của tài khoản |
| `--status` | — | Xem daemon chạy nền: PID, cổng channel, đường dẫn log, và tình trạng (socket, hiện diện, trạng thái tài khoản, khoảng trống, tồn đọng webhook, bộ nhớ, ngày hết hạn đăng nhập) |

> `--events`, `--filter`, `--no-self` và các flag hội thoại ẩn chỉ quyết định cái gì được **in ra và chuyển tiếp**, không bao giờ quyết định cái gì được **lưu**: tin nhắn, cảm xúc, thu hồi, dấu đã đọc, nhắc hẹn và sự kiện nhóm đều vào cache bất kể các flag đó.

## Sự kiện

Mỗi sự kiện là một đối tượng JSON (với `--json`, mỗi dòng stdout một sự kiện; với `-w`, mỗi sự kiện một POST, có thêm `accountId`; với `--save`, một dòng JSONL nếu có `threadId`). Mọi id đều là chuỗi.

| Loại `-e` | Sự kiện |
|-----------|---------|
| `message` (mặc định) | `message` (tin đến và tin của chính bạn; có `catchUp: true` khi được lấy lại từ hàng đợi offline), `deleted_for_me` ("xóa ở phía tôi" từ thiết bị khác: `msgId`, `applied`), `deleted_for_everyone` (tin bị xóa cho cả cuộc trò chuyện, ví dụ do trưởng hoặc phó nhóm: có thêm `removedBy`; engine 4.4.0) |
| `friend` (mặc định) | `friend_request`, `friend_added`, `friend_removed`, `undo_request`, `reject_request`, `seen_request`, `blocked`, `unblocked` (mỗi sự kiện có `threadId`, `isSelf`, `name`, `data`, `act`). Thêm nhiều tên từ engine 4.3.0, xem [bên dưới](#sự-kiện-bạn-bè-và-nhóm-đổi-ở-430) |
| `group` (mặc định) | `group_<type>` (`group_join`, `group_leave`, `group_update`, …: `threadId`, `isSelf`, `act`, `data` có tên thành viên; thêm nhiều tên từ engine 4.3.0, xem [bên dưới](#sự-kiện-bạn-bè-và-nhóm-đổi-ở-430)), `board_changed` (ghi chú, ghim hoặc bình chọn thay đổi: chạy `sync-boards`) |
| `reaction` (mặc định) | `reaction` (`removing`, `changed`, `senderName` / `senderAlias` / `senderZaloName`, `data`) |
| `read` (mặc định) | `read` và `unread_mark`: một hội thoại được đọc, hoặc dấu "chưa đọc" được bật/tắt, trên bất kỳ thiết bị nào, kèm `cmd` của socket đã mang nó tới |
| `typing` | `typing` (`action` là `typing`, hoặc `fsending` khi bên kia đang gửi tệp; việc soạn tin trên các thiết bị của chính bạn không bao giờ hiện, giống Zalo). Không lưu |
| `upload` | `upload_attachment` (Zalo đã xử lý xong video hoặc tệp bạn tải lên: `fileId`, `fileUrl`). Chỉ thêm một dòng output; việc gửi không cần nó. Không lưu |
| `catalog` | `catalog_changed` (sản phẩm hoặc danh mục được thêm, sửa, xóa trên thiết bị khác; không lưu cache) |
| `reminder` | `reminder_created`, `reminder_updated`, `reminder_removed` (nhắc hẹn 1-1 được tạo, sửa hoặc xóa ở nơi khác; cache luôn cập nhật theo, bất kể `-e`), và `reminder_due` khi một nhắc hẹn đến giờ, trong hội thoại 1-1 hoặc nhóm: `when` là `in_1_day`, `in_30_minutes` hoặc `now` (engine 4.3.0) |
| `devices` | `devices_changed` (danh sách thiết bị liên kết thay đổi: xem `account devices`; mỗi lần đều ghi một dòng ra stderr) |
| `online` | `online_status` (thời điểm online gần nhất của một người, như Zalo đẩy về; luôn được giữ cho `friend last-online --cached` bất kể `-e`) |
| `settings` | `settings_changed` (cài đặt của chính bạn đổi trên thiết bị khác: cài đặt nào và giá trị mới); từ engine 4.3.0 có thêm `bank_accounts_changed`, `oa_block_changed` (`blocked`, `userIds`) và `stickers_changed` |
| `conversation` | Thay đổi trên thiết bị khác: `mute_changed` (`threadId`, `muted`, `until`), `archived_changed` (chuyển vào hoặc ra khỏi mục Khác: `archived`, `threads`), `auto_delete_changed` (`threadId`, `ttl` tính bằng ms, `0` = tắt), `labels_changed` (xem `label list`); từ engine 4.3.0 có thêm `block_sharing_changed` (`threadId`, `blocked`) và `poll_changed` |
| `quick-message` | `quick_messages_changed` (tin nhắn nhanh được tạo, sửa hoặc xóa trên thiết bị khác: `act`, `quickMessageIds`; xem `quick-msg list`) |
| `auto-reply` | `auto_reply_changed` (quy tắc trả lời tự động đổi trên thiết bị khác; đọc lại bằng `auto-reply list`; engine 4.3.0) |
| `receipt` | `receipt`: một người đã xem, hoặc đã nhận, hội thoại tới đâu: `threadId`, `isGroup`, `userId`, `status` (`delivered`, `seen`), `upToMsgId` (engine 4.3.0) |

`catalog_changed`, `reminder_*`, `devices_changed` và `settings_changed` mang dữ liệu gốc của control trong `control`.

> **Chưa thấy trên tài khoản thật** (engine 4.3.0): `bank_accounts_changed`, `oa_block_changed`, `stickers_changed`, `block_sharing_changed` và `poll_changed`. Các trường của chúng lấy theo tên Zalo đặt; đừng coi là chắc chắn.

### Sự kiện bạn bè và nhóm: đổi ở 4.3.0

**Hãy kiểm tra các script đang đọc những sự kiện này.**

- **`threadId` của `friend_request`, `undo_request` và `reject_request` giờ luôn là người kia**, còn `isSelf` cho biết ai là người thực hiện. Trước đây, với lời mời bạn nhận được, trường này lại là id của chính tài khoản bạn.
- **Các sự kiện bạn bè trước đây in ra là `friend_unknown` nay có tên**: `request_sent`, `call_blocked`, `call_unblocked`, `close_friend_added`, `close_friend_removed`, `friend_list_changed`, `pinned`, `unpinned`, `pins_reordered`, `pins_changed`, `phone_number_searched`, `phone_number_search_reminder`.
- **Các sự kiện nhóm trước đây in ra là `group_unknown` nay có tên**: `group_join_accept`, `group_invite_multi`, `group_remove_multi`, `group_group_type`, `group_update_status`, `group_new_group_invitation`, `group_update_group_invitation`, `group_remove_group_invitation`, `group_add_media`, `group_remove_media`, `group_suggest_groupboard`, `group_force_sync`.
- Sự kiện bạn bè và nhóm có thêm `act`, tên mà chính Zalo đặt cho thay đổi đó, để phân biệt được những sự kiện vẫn chưa có tên.
- Sự kiện bạn bè, nhóm và điều khiển được đọc bù sau khi kết nối lại mang `catchUp: true`, giống tin nhắn.

**Luôn được báo, bất kể `-e`** (ra stdout, JSONL và webhook):

| Sự kiện | Khi nào |
|---------|---------|
| `undo` | Một tin bị thu hồi: `msgId` là tin bị thu hồi, `applied` cho biết cache đã bỏ nội dung và media của nó chưa. Thu hồi không bao giờ là tùy chọn |
| `account_state` | Trạng thái tài khoản thay đổi: `idle`, `connecting`, `connected`, `kicked`, `yielded`, `login_needed`, `signed_out`, `maintenance` (xem [Hiện diện](Hiện-Diện#sự-kiện-account_state)) |
| `conversation_gone` | Một cuộc trò chuyện không còn là của tài khoản (engine 3.8.1): `threadId`, `threadType`, `reason` (`deleted`, `disbanded`, `left`, `removed`), `at` (ISO). Chỉ có id; báo một lần, rời nhóm thì báo trước khi dọn |
| `group_gone` | Tài khoản rời nhóm, bị xóa hoặc bị chặn khỏi nhóm, hoặc nhóm bị giải tán: `threadId`, `reason` (`leave`, `removed`, `blocked`, `disbanded`), `leftAt`, `mode` (`purge` hoặc `keep`, theo `groups.onLeave`), số lượng đã xóa trong `purged`. Thay cho `thread_gone` của 2.x. Xem [Nhóm](Nhóm) |
| `queue_overflow` | Zalo bỏ mất một phần hàng đợi offline: `fromTs`, `toTs`, `queues`, `direct`, `groups`, `pending`, `command` (chỉ id và số đếm). Nhóm được sửa từ kho tin nhắn nhóm của Zalo; tràn hàng đợi 1-1 vẫn là khoảng trống đang chờ |
| `storage_quota` | Dung lượng vượt hạn mức: `level` là `warn`, `over`, `grace_ending`, `purged` hoặc `ok`, kèm `usedBytes`, `limitBytes`, `purgeAt`. Xem [Chính sách & Hạn mức](Chính-Sách-&-Hạn-Mức) |
| `session_expiring` | Phiên đăng nhập đã lưu sắp hết hạn (kéo dài khoảng 90 ngày từ lần đăng nhập QR, Zalo không gia hạn): một lần cho mỗi mốc, còn 14, 7, 3 và 1 ngày, rồi `threshold: 0` khi đã hết hạn; `expiresAt`, `daysLeft`, `expired`, `command` (`zalo-agent --account <id> login`). Xem [Đăng nhập & Đăng xuất](Đăng-Nhập-&-Đăng-Xuất) |

### Tên: ưu tiên biệt danh của chủ tài khoản (engine 3.0.0)

Mọi sự kiện gọi tên một người theo cách Zalo hiển thị cho bạn: **biệt danh bạn đặt cho họ**, rồi tên liên hệ (engine 3.4.2: tên Zalo hiển thị cho bạn về họ, thường lấy từ danh bạ điện thoại; xem [Bạn bè](Bạn-Bè#tên-biệt-danh-trước-engine-300)), rồi tên Zalo, rồi tên hiển thị, rồi uid. Một `message` có `senderName` (ưu tiên biệt danh; cũng nằm trong `dName`), kèm **`senderAlias`** (biệt danh của bạn, hoặc `null`) và **`senderZaloName`** (tên mà tin nhắn mang theo). Cảm xúc, đang soạn tin, sự kiện bạn bè và nhóm cũng gọi tên như vậy. Dòng dành cho người đọc ghi tên người gửi: `← [GR] [<threadId>] <tên>: nội dung  (msgId: …)`, `Friend request from <tên> (<uid>)`, `Reaction ❤ on <msgId> in <threadId> by <tên> (<uid>)`.

Daemon đọc danh sách biệt danh lúc khởi động, đọc lại trong vài giây sau khi một biệt danh được đặt, đổi hoặc xóa trên bất kỳ thiết bị nào, và mỗi 30 phút; danh sách được giữ trong cơ sở dữ liệu của tài khoản cho các lệnh chạy một lần. Khi tên của chính bạn đổi trên thiết bị khác, nó đọc lại tên đó.

### Hội thoại ẩn

Hội thoại ẩn vẫn ẩn, giống Zalo: sự kiện trong đó bị loại khỏi output, JSONL và webhook. `--hidden-contentless` báo mỗi sự kiện dưới dạng `{event, hidden: true}`; `--include-hidden` (chạy trên terminal, cần PIN) hiện đầy đủ. Danh sách hội thoại ẩn cập nhật theo thay đổi trên thiết bị khác. Việc lưu trữ không bị ảnh hưởng. Xem [Hội thoại](Hội-Thoại).

## Hiện diện: khi nào daemon giữ socket (engine 3.0.0)

- **`listen` chạy trên terminal luôn kết nối**: in sự kiện ngay khi chúng đến.
- **`listen -d` mặc định chạy on-demand**: sau lần lấy bù lúc khởi động, nó **tạm nghỉ** socket khi không còn việc gì cần tới trong `presence.idleTimeout` (5 phút), và đánh thức socket khi có việc (một yêu cầu CLI chuyển sang daemon như tải tệp lên hay một giai đoạn `sync`; `presence wake`; một nhịp `presence.catchUpEvery`). Những gì đến trong lúc tạm nghỉ được lấy lại từ hàng đợi offline của Zalo ở lần kết nối kế tiếp, rồi mới được in và gửi đi kèm **`catchUp: true`**.
- **Webhook cần nhận từng sự kiện ngay lập tức thì chạy always-on**: `ZALO_PRESENCE_MODE=always-on` (hoặc `ZALO_PRESENCE_MODE_<ownId>`), hoặc `zalo-agent policy set presence.mode always-on`. `listen` đọc biến môi trường và runtime policy, không đọc `mcp-config.json`.
- `--no-self-heal` cùng với on-demand bị từ chối ngay lúc khởi động.

Các dòng khởi động cho biết chế độ: `Presence: on-demand: parks after 300s with no demand, never within 60s of a connect`. Chi tiết, các lệnh (`presence status|wake|park|resume`) và cài đặt: [Hiện diện](Hiện-Diện).

## Giao webhook và log của daemon

`-w` bền vững: mỗi sự kiện được xếp hàng trên đĩa (`webhook-outbox.db`, được mã hóa như cơ sở dữ liệu tin nhắn từ engine 3.0.0) và giao đúng thứ tự, ít nhất một lần, thử lại với thời gian chờ tăng dần khi bên nhận hỏng, và được giữ qua các lần khởi động lại. Dead-letter và tồn đọng: `zalo-agent mcp webhook status|list|retry|purge` (`purge` có bảo vệ: `--yes`). `ZALO_WEBHOOK_BATCH_SIZE` gộp sự kiện; bên nhận trả 2xx ngay và loại trùng theo id tin nhắn. Chi tiết ở [MCP Server](MCP-Server-(VN)).

Khi chạy nền (`-d`), `daemon.log` có dấu thời gian, mức log (các dòng theo từng sự kiện là `debug`) và xoay vòng theo dung lượng. `zalo-agent listen --status` in tình trạng của daemon. Từ engine 3.8.0 log không chứa nội dung riêng tư ở mọi mức: dòng sự kiện nêu sự kiện, id hội thoại và id tin, còn nội dung tin nhắn, tên, số điện thoại, email và tên tệp được ghi thành `‹private N chars›` (quyền xem có thời hạn để hỗ trợ: khóa chính sách `logging.supportContent`, xem [Cấu hình](Cấu-Hình); trong thời gian quyền còn hiệu lực, các dòng theo từng tin được ghi ở mức `info`, engine 3.10.0). Đầu ra sự kiện của listener trên terminal không đổi.

## Giữ kết nối, và khi nào nó dừng

`listen` và `mcp start` giữ socket theo đúng quy tắc của Zalo, bằng cùng một đoạn code:

- Một lần ping không nhận được hồi âm trong 5 giây thì được hỏi lại, và chỉ khi đó socket mới bị đóng rồi thử lại. Mỗi lần đóng được thử lại theo chính bảng quy tắc theo mã đóng của Zalo (các khoảng chờ của nó, rồi endpoint kế tiếp, rồi giãn dần mà không bao giờ dừng).
- Khi mất mạng, daemon kiểm tra lại mỗi 10 giây chứ không dồn dập (`ZALO_NET_PROBE` là thứ nó hỏi: một URL, hoặc `off`), và nhận ra khi máy vừa ngủ dậy. Trong lúc Zalo bảo trì, daemon chờ thay vì thử lại.
- Daemon chỉ đăng nhập lại khi Zalo từ chối phiên, hoặc sau 8 lần thử mà không có socket nào dùng được.
- Một lần **tạm nghỉ có kế hoạch** (hiện diện theo nhu cầu) không phải là rớt kết nối: không thử lại gì, không đăng nhập lại.

**Khi một phiên khác lấy socket (bị đá ra).** Zalo đóng socket vì một phiên khác của cùng lần đăng nhập đã lấy nó (một bản sao thứ hai của thông tin đăng nhập này, một tab thứ hai của cùng trình duyệt). Tự kết nối lại chỉ gây giành giật, nên không có gì tự kết nối lại:

| Chế độ | Điều gì xảy ra |
|--------|----------------|
| `listen -d` on-demand (mặc định) | Daemon **vẫn chạy** ở trạng thái `yielded`: có sự kiện `account_state` `yielded`, và mọi yêu cầu CLI chuyển tới nó bị từ chối với `YIELDED`. Đóng phiên kia, rồi chạy **`zalo-agent presence resume --yes`** |
| `listen` trên terminal, hoặc always-on, hoặc `presence.onKick: "exit"` | Daemon hỏi Zalo lý do (tối đa 5 giây, ghi log `Zalo says why: …`), để lại `kicked.json` trong thư mục tài khoản, nhả lock và **thoát với mã 3**. [`fleet status`](Vận-Hành-Fleet-&-CRM) hiện tài khoản là `kicked` cho tới khi nó kết nối lại |

**Khi Zalo liên tục từ chối thông tin đăng nhập đã lưu (signed out).** Thường là do tài khoản đã được quét QR đăng nhập vào Zalo trên một trình duyệt ở nơi khác: Zalo chỉ giữ một phiên đăng nhập web cho mỗi tài khoản. Daemon nhả socket, không bao giờ thử lại, in `Zalo keeps refusing the saved login … Add the account again by QR`, và **vẫn chạy** ở trạng thái `signed_out` (có sự kiện `account_state`; yêu cầu bị từ chối với `SIGNED_OUT`). Đăng nhập lại bằng `zalo-agent login`, rồi khởi động lại daemon. **`ZALO_EXIT_ON_SIGNED_OUT=1`** giữ cách cũ, **thoát với mã 4**.

- Trình quản lý dịch vụ không được khởi động lại khi gặp mã 3 hoặc 4: unit systemd đi kèm có `RestartPreventExitStatus=3 4` (xem [Cài đặt VPS](Cài-Đặt-VPS)).
- `--status` hiện `idle` (tạm nghỉ), `kicked`, `maintenance` và `relogin` như các trạng thái của socket, và cảnh báo từ 14 ngày trước khi lần đăng nhập đã lưu hết hạn, lúc cần đăng nhập lại bằng QR.

> **Lưu ý về Zalo.** Zalo chỉ giữ một phiên đăng nhập web cho mỗi tài khoản: đăng nhập tài khoản này vào Zalo trên trình duyệt sẽ đăng xuất listener. Hãy dùng điện thoại hoặc ứng dụng Zalo trên máy tính song song; chúng chạy cùng lúc được. Mỗi lần đăng nhập bằng QR thêm một thiết bị vào danh sách trên điện thoại và đăng xuất mục cũ hơn; điều đó là bình thường.

## Ngoài việc in ra màn hình

`listen` không chỉ đọc. Mỗi lần chạy nó còn:

- **Ghi vào cache cục bộ** — mọi tin nhắn nhận được đều vào `~/.zalo-agent-cli/accounts/<ownId>/zalo.db`, cơ sở dữ liệu đã mã hóa (SQLCipher) từ engine 3.0.0. Đọc nó bằng [`msg history`](Tin-Nhắn), `msg search`, các MCP tool hoặc [`db query`](Cơ-Sở-Dữ-Liệu), không bao giờ bằng `sqlite3`. Xem [Bộ nhớ đệm & Đồng bộ](Bộ-Nhớ-Đệm-&-Đồng-Bộ).
- **Tự tải media** — ảnh, audio, video về `accounts/<ownId>/media/<threadId>/`, mỗi hội thoại một thư mục (đặt theo ID của thread, không theo tên), **được mã hóa** từ engine 3.0.0: mở bằng `zalo-agent msg media <msgId>` hoặc `zalo_view_media`. Ảnh Zalo phục vụ dạng JPEG XL được tải về bản JPEG tương ứng, còn ảnh chỉ có link HD hoặc link ảnh thu nhỏ thì được tải từ link đó. Media do 2.x tải về được mã hóa dần trong nền (50 file mỗi 30 giây), từng bước nhỏ không bao giờ làm nghẽn socket.
- **Giữ lock độc quyền** — `daemon.lock`, dùng chung với `mcp start`. Chạy `listen` lần hai (hoặc `mcp start`) cho cùng tài khoản sẽ bị từ chối; `logout` (mọi dạng) và `account remove` thất bại khi lock còn giữ (báo kèm PID). Lock cũ do tiến trình bị kill để lại sẽ tự được thu hồi.
- **Báo "đã nhận" cho tin nhắn đến** — mọi tin nhắn đến mà Zalo nhận diện được, kể cả bản sao tin của chính bạn, đều được báo đã nhận (`deliveredv2`) giống Zalo, gộp theo từng hội thoại. Nếu gửi thất bại, lỗi chỉ được in ra stderr và không bao giờ ảnh hưởng tới việc lưu hay output. Cảm xúc nhận được cũng được báo đã nhận, mỗi nửa giờ một lần (engine 4.3.0); nếu Zalo từ chối thì việc này dừng tới lần khởi động sau. `--no-delivered-receipts` tắt cả hai. **Xác nhận "đã xem" không bao giờ được gửi tự động** — chỉ [`conv read`](Hội-Thoại) và `msg seen` mới gửi.
- **Cập nhật những gì bạn đã đọc ở nơi khác** — khi tài khoản đọc một hội thoại ở bất kỳ đâu (điện thoại, thiết bị khác, `conv read`), listener lưu lại hội thoại đó đã được đọc tới đâu; mốc này chỉ tiến chứ không lùi. Dấu "chưa đọc" được bật hay tắt trên thiết bị khác cũng được lưu. [`conv recent`](Hội-Thoại) hiển thị ở cột READ, còn [MCP server](MCP-Server-(VN)) trả về dưới dạng `readState` / `readOnZalo`.
- **Cập nhật biệt danh và tên của chính bạn** — xem [Tên](#tên-ưu-tiên-biệt-danh-của-chủ-tài-khoản-engine-300).
- **Theo kịp các thiết bị khác** — nhắc hẹn 1-1 được tạo, sửa hoặc xóa ở nơi khác được ghi vào (hoặc xóa khỏi) cache ngay; thay đổi về hội thoại ẩn cập nhật danh sách ẩn; thời điểm online được giữ cho `friend last-online --cached`.
- **Ghi nhận khoảng trống rồi tự lấp** — khoảng thời gian socket không kết nối được ghi thành khoảng trống. Sau đó, giống Zalo ở mỗi lần kết nối, daemon hỏi hàng đợi tin nhắn offline của Zalo ngay trên socket của mình để lấy mọi tin đến sau tin mới nhất đã lưu, và ghi phần lấy về mà không đụng tới tin đã có trong cache (in với nhãn `[catch-up]`, kèm cờ `catchUp: true`). Không cần bấm gì trên điện thoại. Khoảng trống chỉ được đóng đúng phần mà lần lấy bù đó phủ được:
  - **`idle`** — khoảng tạm nghỉ (hiện diện theo nhu cầu); có kế hoạch, được lần lấy bù kế tiếp đóng lại, không bao giờ bị cảnh báo.
  - **`idle-evicted`** — phần của khoảng tạm nghỉ mà hàng đợi không còn giữ: một khoảng trống thật.
  - **`new-device`** — Zalo giữ hàng đợi offline **theo từng thiết bị**. Phạm vi lấy bù không bao giờ bắt đầu trước thời điểm id thiết bị này được dùng (`deviceSince`, hoặc `first_time_login_device` của Zalo), nên sau một lần đăng nhập QR với id thiết bị **mới**, khoảng thời gian trước đó vẫn còn chờ. Đăng nhập lại bằng QR trên máy này giữ nguyên id thiết bị, cùng với hàng đợi của nó (xem [Đăng nhập & Đăng xuất](Đăng-Nhập-&-Đăng-Xuất)).
  - **Tràn hàng đợi** — khi Zalo báo đã bỏ một phần hàng đợi nhóm, bước tự lấp đọc kho tin nhắn của các nhóm bạn tham gia (nhóm hoạt động gần nhất trước, mọi nhóm, theo từng đợt 50 nhóm như cách Zalo tự sửa, mỗi nhóm đọc lùi tới lúc bắt đầu mất; engine 3.0.0), lưu những gì cache còn thiếu, và đóng khoảng trống của nhóm khi mọi nhóm đã đọc lùi đủ xa. Dù thế nào cũng có một sự kiện `queue_overflow`.

  Phần còn chờ được in ra kèm đúng lệnh khôi phục: `zalo-agent sync --from <YYYY-MM-DD>`. Lệnh đó là bản khôi phục từ điện thoại — cần bấm "ĐỒNG BỘ NGAY" trên điện thoại, nên daemon không bao giờ tự chạy nó. **Bạn không cần dừng daemon để chạy lệnh đó**: [`zalo-agent sync`](Bộ-Nhớ-Đệm-&-Đồng-Bộ) chạy ngay trên socket của daemon (đánh thức socket đang tạm nghỉ). `--no-self-heal` tắt việc lấy bù (chỉ với always-on); khi đó khoảng trống chỉ được ghi nhận và báo cáo.
- **Phát lại những gì đã xảy ra khi vắng mặt** — sau hàng đợi tin nhắn, cùng bước đó phát lại các sự kiện điều khiển bị lỡ (sự kiện nhóm và bạn bè, ghim và dấu "chưa đọc" đặt trên thiết bị khác, tin nhắn thoại đã được chuyển thành chữ, thay đổi biệt danh), như thể chúng vừa mới đến. Nhóm bạn đã rời trong lúc đó sẽ bị xóa lịch sử (hoặc chỉ được đánh dấu, với `groups.onLeave: "keep"`), và một sự kiện nhóm đến muộn hay được phát lại không bao giờ đưa nó trở lại.
- **Chạy các tác vụ lưu trữ** — là tiến trình giữ lock của tài khoản, nó áp dụng quy tắc lưu giữ và hạn mức dung lượng theo lịch, và trả lời `db purge` qua kênh của nó; nó đo lại dung lượng của tài khoản khi con số đã cũ hơn 10 phút (engine 3.17.0). Xem [Chính sách & Hạn mức](Chính-Sách-&-Hạn-Mức).
- **Tự lấy khóa zCloud** (engine 3.17.0), như Zalo: ở mỗi lần bắt đầu phiên khi chưa lưu khóa và tài khoản có gói zCloud hoặc còn tệp trong zCloud, và khi có sự kiện gói zCloud; không hỏi điện thoại. Xem [Đăng nhập & Đăng xuất](Đăng-Nhập-&-Đăng-Xuất).

## Lưu Trữ JSONL

Mỗi thread một file (`<threadId>.jsonl`); mỗi dòng là đối tượng sự kiện cộng thêm `savedAt`. Các sự kiện cấp tài khoản không có `threadId` (`account_state`, `storage_quota`, `queue_overflow`) không được lưu ở đây.

Các file được ghi **dưới dạng JSON thường**, nằm ngoài cache đã mã hóa: hãy giữ thư mục đó ở chế độ riêng tư. Để truy vấn, nên dùng cache qua `msg history` / `msg search`.

## `listen` và `mcp start`

Cả hai đều giữ WebSocket duy nhất của tài khoản, nên **không thể chạy đồng thời cho cùng một tài khoản**.

| | `listen` | [`mcp start`](MCP-Server-(VN)) |
|---|---|---|
| Bên tiêu thụ | Webhook, file JSONL, pipeline shell | MCP client (Claude Code, Cursor, CRM…) |
| Cách nhận | Push — mỗi sự kiện một POST/dòng | Pull — `zalo_get_messages` / `zalo_wait_for_message` kèm cursor (cộng webhook tùy chọn) |
| Hiện diện | Trên terminal: always-on. `-d`: on-demand (biến môi trường / policy) | stdio: always-on. `--http`: on-demand (`mcp-config.json`, biến môi trường, policy) |
| Lưu trữ | Ghi mọi tin vào `zalo.db` (+ JSONL khi có `--save`) | Ghi vào cùng `zalo.db` đó, cộng một buffer trong bộ nhớ để polling |
| Lọc | `-e`, `-f/--filter`, `--no-self` | Glob `watchThreads` + bộ lọc nhiễu trong `mcp-config.json` — chỉ lọc buffer, không lọc cache |
| Hội thoại ẩn | `--include-hidden` (PIN), `--hidden-contentless` | Policy `hiddenChats`: `exclude`, `contentless`, `include` |
| Tự lấp khoảng trống, báo "đã nhận" | Bật mặc định (`--no-self-heal`, `--no-delivered-receipts`) | Giống hệt, cùng các flag đó |
| Lock | Giữ `daemon.lock` | Cũng giữ `daemon.lock` |
| Gửi tin | Lệnh `msg send` riêng (chuyển sang daemon khi cần socket) | Tool `zalo_send_message` |

## Ghi chú

- `reminder_created` và `reminder_updated` được ánh xạ từ các control nhắc hẹn của Zalo nhưng ít được dùng thực tế hơn `reminder_removed`; hãy coi các trường dữ liệu của chúng là ở mức cố gắng tốt nhất.
