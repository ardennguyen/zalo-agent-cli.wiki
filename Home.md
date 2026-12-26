# zalo-agent-cli

> [English version below](#english)

Công cụ CLI tự động hóa Zalo — đa tài khoản, proxy, chuyển khoản ngân hàng, thanh toán QR, MCP server cho AI agent và vận hành nhiều tài khoản trên VPS.

Engine là của chính dự án và đi theo giao thức Zalo hiện hành (từ 3.0.0 không còn zca-js), nên CLI theo kịp phiên bản Zalo mới nhất mà không phải chờ một thư viện bên thứ ba.

> Tài liệu này được đối chiếu với **engine 4.4.0**. Ghi chú `(engine X.Y.Z)` trên một dòng tính năng là phiên bản tính năng đó xuất hiện.

## Điều cần biết về Zalo

- **Mỗi tài khoản Zalo chỉ có MỘT phiên đăng nhập web.** CLI / server chính là phiên web đó. Đăng nhập tài khoản này vào Zalo trên trình duyệt sẽ **đăng xuất server**. Muốn đọc tin bên cạnh server, hãy dùng **điện thoại** hoặc **ứng dụng Zalo trên máy tính**: hai thứ này là phiên riêng và chạy song song được với server.
- **Mỗi lần đăng nhập QR thêm một thiết bị** vào danh sách thiết bị trên điện thoại và đăng xuất phiên web cũ hơn. Đó là chuyện bình thường, không phải lỗi. Đăng nhập lại bằng QR trên cùng máy thì giữ nguyên mã thiết bị (và hàng đợi tin offline của nó) — xem [Đăng nhập & Đăng xuất](Đăng-Nhập-&-Đăng-Xuất).
- Đây là API **không chính thức**: tài khoản có thể bị khóa. Tự chịu trách nhiệm.

## Nâng cấp từ 2.5.x lên 3.0

> **Sao lưu trước.** Lệnh 3.0 đầu tiên **mã hóa** thư mục `~/.zalo-agent-cli` của bạn (credentials, `zalo.db`, outbox webhook, media đã tải) và việc này **chỉ đi một chiều**: 2.x không đọc được nữa, không có cách quay lại ngoài bản sao lưu. Hãy dừng mọi tiến trình 2.x dùng chung thư mục đó, sao lưu nguyên thư mục **2.5.9 còn ở dạng plaintext**, rồi mới chạy 3.0. Trên server Linux không có keyring desktop, chọn key provider trước — xem [Bảo mật](Bảo-Mật).

- Đăng nhập QR theo trình tự chính thức (tài khoản có thiết bị tin cậy quét hai mã QR); `login` tự đọc ô "đồng bộ tin nhắn" trên điện thoại và khôi phục lịch sử không cần chạm thêm.
- `logout` đăng xuất thiết bị ở phía Zalo (`--keep-session` giữ cách cũ).
- Lệnh phá hủy cần `--yes` (thiếu thì không gửi gì, thoát mã 2; `--dry-run` để xem trước); thao tác MCP tương ứng cần `confirm: true` theo `confirmMode`.
- `zalo.db` được mã hóa (SQLCipher): `sqlite3` không mở được nữa — đọc qua MCP tool, `--json` hoặc nhóm lệnh [`db`](Cơ-Sở-Dữ-Liệu).
- Daemon (`mcp start --http`, `listen --daemon`) chạy **theo nhu cầu**: chỉ giữ socket khi có việc — đặt `presence.mode: "always-on"` để nhận real time. Bị phiên khác chiếm thì daemon **nhường** (`yielded`) thay vì thoát; đăng nhập bị Zalo từ chối thì ở lại `signed_out` thay vì thoát mã 4. Xem [Hiện diện](Hiện-Diện).
- Rời nhóm (tự rời, bị xóa, bị chặn, nhóm giải tán) **xóa lịch sử cục bộ** của nhóm, như Zalo vẫn làm (`groups.onLeave: "keep"` để giữ). Xem [Nhóm](Nhóm).
- Mọi output gọi người bằng **biệt danh bạn đặt** trước, rồi tới tên Zalo.
- MCP tool chỉ dùng `msgId` / `userId`, `threadType` là `"dm"` / `"group"`; mọi id là chuỗi.

## Nâng cấp từ 3.x lên 4.0

Engine 4.0.0 không đổi gì trên đĩa (không cần sao lưu hay chuyển đổi dữ liệu); những thay đổi không tương thích nằm ở MCP và phân luồng:

- Server MCP chạy trên thư viện MCP 2.x: giao thức 2026-07-28 bên cạnh 2025-11-25 và cũ hơn, trên cùng các endpoint. Client cũ vẫn chạy như trước; client 2026-07-28 còn được hỏi xác nhận ngay trong lời gọi, chạy `zalo_sync` dưới dạng task và đọc skills qua MCP. Xem [MCP Server](MCP-Server-(VN)#giao-thức-2026-07-28-skills-và-task-engine-400).
- Tool không còn nhận `callId`: agent trả lời một tin gửi `forMsgId`.
- Trong nhóm, lệnh gọi gõ tay cần nhắc (mention) tài khoản trước (`@TàiKhoản #dev …`); agent chỉ được gọi bằng từ kích hoạt của các luồng tới nó, `routing.callNames` chỉ còn cho Trợ lý; `routing.mentionCalls` mặc định là `{self: false, all: true}`. Xem [Cấu hình](Cấu-Hình#ai-gọi-ai-engine-400).
- Thư mục `skill/` không còn: tài liệu lệnh nằm trong `skills/zalo-cli/references/`; cài skills cho client AI bằng `zalo-mcp init --skills`.

## Bắt Đầu Nhanh

```bash
npm install -g @ardennguyen/zalo-agent-cli
zalo-agent login                           # 1. Đăng nhập qua QR
zalo-agent friend search "Tên"            # 2. Tìm bạn bè
zalo-agent listen                          # 3. Lắng nghe để lấy threadId
zalo-agent msg send <THREAD_ID> "Xin chào!"  # 4. Gửi tin nhắn
```

## Danh Sách Lệnh

Tổng cộng **358 lệnh** (249 lệnh tài khoản cá nhân + 109 lệnh Official Account, ZBS, Social API và Zalo Bot) trong 45 nhóm, cộng thêm **39 MCP tool**.

| Nhóm | Số lệnh | Mô tả |
|------|---------|-------|
| [Đăng nhập & Đăng xuất](Đăng-Nhập-&-Đăng-Xuất) | 7 | `login`, `logout`, `status`, `whoami`, `update`, `sync-mobile`, `session renew` (gia hạn đăng nhập từ server đang chạy) |
| [Tin nhắn](Tin-Nhắn) | 28 | Văn bản, hình ảnh, file, thoại, video, nhãn dán, link, thẻ chuyển khoản, QR, thu hồi, ghim, đã xem, lịch sử, tìm kiếm trong cache, lấy media đã mã hóa (`msg media`) |
| [Bạn bè](Bạn-Bè) | 27 | Danh sách, tìm, thêm, xóa, chặn, biệt danh, lần online cuối, gợi ý |
| [Nhóm](Nhóm) | 38 | Tạo, đổi tên, thành viên, cài đặt, link, ghi chú, lời mời, rời nhóm (xóa lịch sử cục bộ) |
| [Hội thoại](Hội-Thoại) | 22 | Tắt thông báo, ghim, lưu trữ, đánh dấu đã đọc, hội thoại ẩn có PIN, tự xóa, chặn chia sẻ, xóa bản sao cục bộ |
| [Tài khoản](Tài-Khoản) | 12 | Đa tài khoản & proxy, thiết bị liên kết, gói dịch vụ (zBusiness, zCloud), dung lượng, mã hóa (`account security`), xuất, xóa tài khoản |
| [Hồ sơ](Hồ-Sơ) | 14 | Xem/cập nhật hồ sơ, bộ sưu tập ảnh đại diện, quyền riêng tư, cài đặt |
| [Khảo sát](Khảo-Sát) | 7 | Tạo, bỏ phiếu, đóng khảo sát |
| [Nhắc nhở](Nhắc-Nhở) | 7 | Tạo, sửa, xóa nhắc nhở |
| [Trả lời tự động](Trả-Lời-Tự-Động) | 4 | Quy tắc trả lời tự động |
| [Tin nhắn nhanh](Tin-Nhắn-Nhanh) | 6 | Tin nhắn nhanh đã lưu, bật/tắt |
| [Nhãn](Nhãn) | 8 | Nhãn hội thoại |
| [zBusiness](zBusiness) | 11 | Danh mục sản phẩm & cửa hàng zBusiness |
| [Ngân hàng](Ngân-Hàng) | 5 | Tài khoản ngân hàng đã lưu, danh sách ngân hàng được hỗ trợ |
| [Lắng nghe](Lắng-Nghe) | 1 | Lắng nghe real-time với webhook, ghi vào cache cục bộ, tự lấp khoảng trống khi mất kết nối |
| [Bộ nhớ đệm & Đồng bộ](Bộ-Nhớ-Đệm-&-Đồng-Bộ) | 13 | `sync`, `sync-media`, `sync-reactions`, `sync-boards`, `sync-cloud`, `cloud ls`, `cloud plan`, `cloud get`, `cloud apply`, `cloud key status/devices/setup/forget` |
| [Cơ sở dữ liệu](Cơ-Sở-Dữ-Liệu) | 6 | `db query`, `backup`, `export`, `verify`, `usage`, `purge` — cache tin nhắn đã mã hóa |
| [Đọc & Ghi](Đọc-&-Ghi) | 4 | `read list/run`, `write list/run` — các lời gọi khác của Zalo |
| [MCP Server](MCP-Server-(VN)) | 9 | `mcp start`, `wait`, `mark-read`, `approver`, `agents`, `webhook status/list/retry/purge` — 39 tool cho AI agent, webhook bền vững, health/metrics |
| [Hiện diện](Hiện-Diện) | 4 | `presence status/wake/park/resume` — socket theo nhu cầu của daemon |
| [Chính sách & Hạn mức](Chính-Sách-&-Hạn-Mức) | 4 | `policy get/set/unset/token` — chính sách runtime, admin API, hạn mức dung lượng, thời hạn lưu |
| [Vận hành Fleet & CRM](Vận-Hành-Fleet-&-CRM) | 8 | `fleet ports/status/start/stop/restart/purge/generate/serve` — nhiều tài khoản trên một máy, bộ điều khiển cho CRM |
| [**`oa`** Official Account](Official-Account-(VN)) | 70 | OAuth login, tin tư vấn, người dùng, tag, bài viết, nhóm chat GMF, gọi thoại, webhook |
| [**`zbs`** ZBS Template Message](Official-Account-(VN)#zbs-template-message) | 18 | Template, gửi tin qua SĐT (hash, RSA, journey) hoặc UID, trạng thái, quota, chất lượng |
| [**`social`** Social API](Official-Account-(VN)#social-api-social) | 6 | Người dùng Zalo đăng nhập vào ứng dụng của bạn (OAuth v4, PKCE, DPoP); đọc ID, tên, ảnh đại diện |
| [**`bot`** Zalo Bot](Zalo-Bot-(VN)) | 15 | Gửi tin dưới tên Zalo Bot (văn bản, ảnh, tệp, thoại AAC, sticker), long polling, webhook; nhiều bot theo tên, token được niêm phong; kênh bot trong daemon của tài khoản (engine 3.7.0) |

## Hướng Dẫn

- [Đa tài khoản & Proxy](Đa-Tài-Khoản-&-Proxy)
- [Cài đặt VPS](Cài-Đặt-VPS) — một tên miền, key provider passphrase, `za`, timer, chuyển tài khoản từ máy cũ
- [Vận hành Fleet & CRM](Vận-Hành-Fleet-&-CRM) — các bộ cấu hình mẫu theo trường hợp sử dụng (a–e)
- [Cấu hình `.env` / `mcp-config.json` / `storage.json` (máy, LAN, internet, CRM)](Cấu-Hình)
- [Chính sách & Hạn mức](Chính-Sách-&-Hạn-Mức)
- [Hiện diện (socket theo nhu cầu)](Hiện-Diện)
- [Bảo mật & mã hóa dữ liệu](Bảo-Mật)
- [Cơ sở dữ liệu](Cơ-Sở-Dữ-Liệu)
- [Thẻ chuyển khoản & QR](Thẻ-Chuyển-Khoản-&-QR)
- [Bộ nhớ đệm & Đồng bộ](Bộ-Nhớ-Đệm-&-Đồng-Bộ)

## Flag toàn cục

| Flag | Mô tả |
|----|-------|
| `--account <id>` | Ghim đúng một account ID số đã đăng ký cho tiến trình này mà không ghi đè `accounts.json` (hoặc đặt biến môi trường `ZALO_ACCOUNT`) |
| `--env-file <path>` | Nạp biến môi trường từ file `.env` chỉ định (mặc định `<CONFIG_DIR>/.env`, hoặc biến `ZALO_ENV_FILE`) |
| `--config-dir <path>` | Ghi đè thư mục cấu hình gốc (hoặc `ZALO_CONFIG_DIR`) |
| `--credentials-dir <path>` | Ghi đè thư mục chứa credentials cá nhân (hoặc `ZALO_CREDENTIALS_DIR`) |
| `--data-dir <path>` | Ghi đè thư mục dữ liệu từng tài khoản (`zalo.db`, `sync/`, `daemon.lock`) (hoặc `ZALO_DATA_DIR`) |
| `--media-dir <path>` | Ghi đè thư mục lưu media tải về (hoặc `ZALO_MEDIA_DIR`) |
| `--oa-dir <path>` | Ghi đè thư mục chứa credentials Official Account (hoặc `ZALO_OA_DIR`) |
| `--json` | Xuất kết quả dạng JSON (máy đọc được) |
| `-V, --version` | Hiển thị phiên bản |
| `-h, --help` | Hiển thị trợ giúp |

> `-t 0` = Cá nhân (mặc định), `-t 1` = Nhóm — dùng cho tất cả lệnh liên quan đến thread.

## Mã thoát

| Mã | Ý nghĩa |
|----|---------|
| 0 | Thành công |
| 1 | Thất bại (từ 3.0.0; trước đó phần lớn lệnh lỗi vẫn thoát 0). Với `--json`, stdout luôn là một object hoặc array, lỗi nằm ở `.error` |
| 2 | Cần xác nhận: lệnh phá hủy chạy thiếu `--yes` (không gửi gì) |
| 3 | Daemon bị phiên khác đá ra — chỉ khi `presence.mode: "always-on"` hoặc `presence.onKick: "exit"`; daemon theo nhu cầu thì ở lại trạng thái `yielded` |
| 4 | Zalo liên tục từ chối thông tin đăng nhập đã lưu — chỉ khi đặt `ZALO_EXIT_ON_SIGNED_OUT=1`; mặc định daemon ở lại trạng thái `signed_out` |

## Xác nhận trước thao tác phá hủy

Từ engine 3.0.0, các lệnh mà Zalo hỏi trước khi làm chỉ thực hiện khi có **`-y, --yes`**: `msg undo`/`delete`, `group leave`/`remove-member`/`remove-admin`/`transfer-owner`/`block-member`/`disable-link`/`disperse`/`note-remove` (engine 4.3.0), `group settings --no-join-appr`, `friend remove`/`block`/`reject`/`undo-request`, `conv delete`/`hidden-pin-reset`/`unhide`/`forget`, `poll lock`, `reminder remove`, `label update` khi xóa một nhãn, `catalog delete`/`delete-product`, `bank remove`, `auto-reply delete`, `quick-msg remove`, `profile delete-avatar`, `cloud apply`, `write run`, `logout`, `account remove`, `account export`, `db export --plaintext`, `db purge`, `fleet purge`, `presence resume` và `mcp webhook purge`.

| Cách chạy | Kết quả |
|-----------|---------|
| `--yes` | Thực hiện |
| `--dry-run` | Nói lệnh sẽ làm gì, không gửi gì, thoát với mã 0 |
| Không có cả hai | Không gửi gì, nói lệnh sẽ làm gì và **thoát với mã 2** (lỗi thường là mã 1). Với `--json`: `{"error": "Not done: confirmation needed: …", "confirmationRequired": true, …}` |

Script chạy các lệnh này cần thêm `--yes`. Qua MCP, các thao tác tương ứng nhận `confirm` và `dryRun`, và `confirmMode` của server quyết định ai xác nhận (`agent`, `human` qua trang duyệt một lần, hoặc `off`) — xem [MCP Server](MCP-Server-(VN)) và [Cấu hình](Cấu-Hình).

## Giấy phép

zalo-agent-cli © 2026 Arden Nguyen Duc Huy được cấp phép theo [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Xem [LICENSE](https://github.com/ardennguyen/zalo-agent-cli/blob/main/LICENSE) và [NOTICE](https://github.com/ardennguyen/zalo-agent-cli/blob/main/NOTICE). Điều khoản đầy đủ và cảnh báo rủi ro nằm trong [DISCLAIMER.md](https://github.com/ardennguyen/zalo-agent-cli/blob/main/DISCLAIMER.md). Giấy phép này áp dụng từ phiên bản 2.0.1.

- **Miễn phí cho mục đích phi thương mại**: cá nhân, học thuật, nghiên cứu. **Không cấp phép cho mục đích thương mại** — ví dụ dùng trong sản phẩm thương mại, để cung cấp dịch vụ có thu phí, hoặc trong hoạt động kinh doanh của một công ty. Muốn xin giấy phép thương mại, hãy [mở một issue](https://github.com/ardennguyen/zalo-agent-cli/issues).
- **Ghi công**: khi chia sẻ dự án này hoặc một phần của nó (nguyên bản hay đã sửa đổi, kể cả bên trong dự án khác), hãy ghi công theo mẫu trong [NOTICE](https://github.com/ardennguyen/zalo-agent-cli/blob/main/NOTICE), nêu rõ bạn có sửa đổi hay không, và dẫn link giấy phép.
- **Chia sẻ tương tự (ShareAlike)**: bản sửa đổi được chia sẻ phải dùng CC BY-NC-SA 4.0 (hoặc phiên bản mới hơn, hoặc giấy phép tương thích do Creative Commons liệt kê).
- Các phần dẫn xuất từ [zalo-agent-cli của PhucMPham](https://github.com/PhucMPham/zalo-agent-cli), phần mềm theo giấy phép MIT, vẫn thuộc giấy phép MIT. Các phiên bản trước 3.0.0 phụ thuộc vào [zca-js](https://github.com/RFS-ADRENO/zca-js) (MIT); từ 3.0.0 trở đi không còn mã zca-js nào. Xem [NOTICE](https://github.com/ardennguyen/zalo-agent-cli/blob/main/NOTICE).
- Các phiên bản phát hành trước thay đổi này (2.0.0 trở về trước) được phát hành theo giấy phép MIT và giữ nguyên các điều khoản đó.

---

## English

CLI tool for Zalo automation — multi-account, proxy support, bank transfers, QR payments, an MCP server for AI agents, and many accounts run from one VPS.

The engine is the project's own and follows Zalo's current protocol (no zca-js since 3.0.0), so the CLI keeps up with the latest Zalo version without waiting for a third-party library.

> Documented against **engine 4.4.0**. An `(engine X.Y.Z)` note on a feature line is the version that feature appeared in.

### Zalo facts

- **Zalo keeps ONE web login per account.** The CLI / server is that web login. Logging the account into Zalo in a browser **logs the server out**. To read along beside the server, use the **phone** or **Zalo's desktop app**: they are separate logins and coexist with the server.
- **Each QR login adds a device entry** on the phone and logs the older web login out. That is expected, not a fault. A QR re-login on the same machine keeps its device id (and that device's offline message queue) — see [Login & Logout](Login-&-Logout).
- This is an **unofficial** API: the account can be banned. Use at your own risk.

### Upgrading from 2.5.x to 3.0

> **Back up first.** The first 3.0 command **encrypts** your `~/.zalo-agent-cli` (credentials, `zalo.db`, the webhook outbox, downloaded media), and that is **one-way**: 2.x cannot read it any more, and the only way back is a backup. Stop every 2.x process that uses the home, back up the whole **2.5.9 plaintext home**, then run 3.0. On a Linux server without a desktop keyring, choose a key provider first — see [Security](Security).

- The QR login follows the official sequence (an account with a trusted device scans two QR codes); `login` reads the phone's "sync messages" tick and restores history with no extra tap.
- `logout` signs the device out at Zalo (`--keep-session` keeps the old behavior).
- Destructive commands need `--yes` (without it they send nothing and exit 2; `--dry-run` previews); the matching MCP actions need `confirm: true` as the server's `confirmMode` decides.
- `zalo.db` is encrypted (SQLCipher): `sqlite3` no longer opens it — read through the MCP tools, `--json` or the [`db`](Database) commands.
- Daemons (`mcp start --http`, `listen --daemon`) run **on demand**: they hold the socket only while something needs it — set `presence.mode: "always-on"` for real time. Kicked by another session, a daemon **yields** (`yielded`) instead of exiting; a login Zalo refuses leaves it up `signed_out` instead of exit 4. See [Presence](Presence).
- Leaving a group (leaving, removed, blocked, disbanded) **deletes the group's local history**, as Zalo does (`groups.onLeave: "keep"` keeps it). See [Groups](Groups).
- Every output names a person by **the alias you set** first, then their Zalo name.
- The MCP tools use only `msgId` / `userId`, with `threadType` `"dm"` / `"group"`; every id is a string.

### Upgrading from 3.x to 4.0

Engine 4.0.0 changes nothing on disk (no backup or data migration needed); its breaking changes are in MCP and routing:

- The MCP server runs on the 2.x MCP library: protocol 2026-07-28 beside 2025-11-25 and older, on the same endpoints. Older clients work as before; a 2026-07-28 client also gets confirmations in the call, `zalo_sync` as a task and skills over MCP. See [MCP Server](MCP-Server#protocol-2026-07-28-skills-and-tasks-engine-400).
- The tools no longer take `callId`: an agent answering a message sends `forMsgId`.
- In a group, a typed call needs a mention of the account first (`@Account #dev …`); an agent is called by its routes' trigger words only, and `routing.callNames` is for the Companion only; `routing.mentionCalls` defaults to `{self: false, all: true}`. See [Configuration](Configuration#who-calls-whom-engine-400).
- The `skill/` folder is gone: the command reference is `skills/zalo-cli/references/`; install the skills for an AI client with `zalo-mcp init --skills`.

### Quick Start

```bash
npm install -g @ardennguyen/zalo-agent-cli
zalo-agent login                           # 1. Login via QR
zalo-agent friend search "Name"            # 2. Find a friend
zalo-agent listen                          # 3. Listen for threadId
zalo-agent msg send <THREAD_ID> "Hello!"   # 4. Send a message
```

### Command Reference

**358 commands** (249 personal-account + 109 Official Account, ZBS, Social API and Zalo Bot) in 45 groups, plus **39 MCP tools**.

| Group | Commands | Description |
|-------|----------|-------------|
| [Login & Logout](Login-&-Logout) | 7 | `login`, `logout`, `status`, `whoami`, `update`, `sync-mobile`, `session renew` (renew the login from the running server) |
| [Messages](Messages) | 28 | Text, images, files, voice, video, stickers, links, bank cards, QR, recall, pin, seen, history, cache search, encrypted media (`msg media`) |
| [Friends](Friends) | 27 | List, find, add, remove, block, alias, last online, recommendations |
| [Groups](Groups) | 38 | Create, rename, members, settings, links, notes, invites, leave (deletes the local history) |
| [Conversations](Conversations) | 22 | Mute, pin, archive, mark read, PIN-protected hidden chats, auto-delete, block sharing, forget the local copy |
| [Accounts](Accounts) | 12 | Multi-account & proxy, linked devices, plans (zBusiness, zCloud), storage, encryption (`account security`), export, removal |
| [Profile](Profile) | 14 | View/update profile, avatar gallery, privacy, settings |
| [Polls](Polls) | 7 | Create, vote, lock polls |
| [Reminders](Reminders) | 7 | Create, edit, remove reminders |
| [Auto-Reply](Auto-Reply) | 4 | Auto-reply rules |
| [Quick Messages](Quick-Messages) | 6 | Saved quick messages, on/off |
| [Labels](Labels) | 8 | Conversation labels |
| [Catalog](Catalog) | 11 | Zalo Shop catalogs & products |
| [Bank](Bank) | 5 | Saved bank accounts, supported banks |
| [Listener](Listener) | 1 | Real-time listener with webhook, writes to the local cache, heals its own gaps |
| [Local Cache & Sync](Local-Cache-&-Sync) | 13 | `sync`, `sync-media`, `sync-reactions`, `sync-boards`, `sync-cloud`, `cloud ls`, `cloud plan`, `cloud get`, `cloud apply`, `cloud key status/devices/setup/forget` |
| [Database](Database) | 6 | `db query`, `backup`, `export`, `verify`, `usage`, `purge` — the encrypted message cache |
| [Read & Write](Read-&-Write) | 4 | `read list/run`, `write list/run` — Zalo's other calls |
| [MCP Server](MCP-Server) | 9 | `mcp start`, `wait`, `mark-read`, `approver`, `agents`, `webhook status/list/retry/purge` — 39 tools for AI agents, durable webhook, health and metrics |
| [Presence](Presence) | 4 | `presence status/wake/park/resume` — the daemon's on-demand socket |
| [Policy & Quotas](Policy-&-Quotas) | 4 | `policy get/set/unset/token` — runtime policy, admin API, storage quotas, retention |
| [Fleet & CRM](Fleet-&-CRM) | 8 | `fleet ports/status/start/stop/restart/purge/generate/serve` — many accounts on one machine, a controller for a CRM |
| [**`oa`** Official Account](Official-Account) | 70 | OAuth login, consultation messages, users, tags, articles, GMF group chats, voice calls, webhook |
| [**`zbs`** ZBS Template Message](Official-Account#zbs-template-message) | 18 | Templates, sends by phone number (hashed, RSA, journey) or UID, status, quota, quality |
| [**`social`** Social API](Official-Account#social-api-social) | 6 | A Zalo user logs in to your app (OAuth v4, PKCE, DPoP); their ID, name and avatar |
| [**`bot`** Zalo Bot](Zalo-Bot) | 15 | Send as a Zalo Bot (text, photos, files, AAC voice, stickers), long polling, webhook; several bots by name, sealed tokens; the bot channel in an account's daemon (engine 3.7.0) |

### Guides

- [Multi-Account & Proxy](Multi-Account-&-Proxy)
- [VPS / Headless Setup](VPS-Setup) — one hostname, the passphrase key provider, `za`, timers, moving accounts from an old machine
- [Fleet & CRM](Fleet-&-CRM) — the per-use-case config sets (a–e)
- [Configuration: `.env` / `mcp-config.json` / `storage.json` for local, LAN, internet and CRM](Configuration)
- [Policy & Quotas](Policy-&-Quotas)
- [Presence (the on-demand socket)](Presence)
- [Security & encryption at rest](Security)
- [Database](Database)
- [Bank Card & QR Payments](Bank-Card-&-QR-Payments)
- [Local Cache & Sync](Local-Cache-&-Sync)

### Global Flags

| Flag | Description |
|------|-------------|
| `--account <id>` | Pin an exact registered numeric account ID for this process without mutating `accounts.json` (or set `ZALO_ACCOUNT`) |
| `--env-file <path>` | Load environment variables from a custom `.env` file (default `<CONFIG_DIR>/.env`, or `ZALO_ENV_FILE`) |
| `--config-dir <path>` | Override base config directory (or `ZALO_CONFIG_DIR`) |
| `--credentials-dir <path>` | Override personal credentials directory (or `ZALO_CREDENTIALS_DIR`) |
| `--data-dir <path>` | Override per-account data directory (`zalo.db`, `sync/`, `daemon.lock`) (or `ZALO_DATA_DIR`) |
| `--media-dir <path>` | Override downloaded media directory (or `ZALO_MEDIA_DIR`) |
| `--oa-dir <path>` | Override Official Account credentials directory (or `ZALO_OA_DIR`) |
| `--json` | Output results as JSON (machine-readable) |
| `-V, --version` | Show version |
| `-h, --help` | Show help |

> `-t 0` = User (default), `-t 1` = Group — used across all thread-related commands.

### Exit codes

| Code | Meaning |
|------|---------|
| 0 | Done |
| 1 | Failed (from 3.0.0; most failed commands used to exit 0). With `--json`, stdout is always one object or array and a failure is under `.error` |
| 2 | Confirmation needed: a destructive command ran without `--yes` (nothing was sent) |
| 3 | A daemon was kicked by another session — only with `presence.mode: "always-on"` or `presence.onKick: "exit"`; an on-demand daemon stays up `yielded` |
| 4 | Zalo keeps refusing the saved login — only with `ZALO_EXIT_ON_SIGNED_OUT=1`; by default the daemon stays up `signed_out` |

### Confirmation before destructive actions

From engine 3.0.0, the commands Zalo asks about first act only with **`-y, --yes`**: `msg undo`/`delete`, `group leave`/`remove-member`/`remove-admin`/`transfer-owner`/`block-member`/`disable-link`/`disperse`/`note-remove` (engine 4.3.0), `group settings --no-join-appr`, `friend remove`/`block`/`reject`/`undo-request`, `conv delete`/`hidden-pin-reset`/`unhide`/`forget`, `poll lock`, `reminder remove`, a `label update` that removes a label, `catalog delete`/`delete-product`, `bank remove`, `auto-reply delete`, `quick-msg remove`, `profile delete-avatar`, `cloud apply`, `write run`, `logout`, `account remove`, `account export`, `db export --plaintext`, `db purge`, `fleet purge`, `presence resume` and `mcp webhook purge`.

| Run with | Result |
|----------|--------|
| `--yes` | The command acts |
| `--dry-run` | Says what it would do, sends nothing, exits 0 |
| Neither | Sends nothing, says what it would do and **exits 2** (a failure exits 1). With `--json`: `{"error": "Not done: confirmation needed: …", "confirmationRequired": true, …}` |

Scripts that run these commands add `--yes`. Over MCP the matching actions take `confirm` and `dryRun`, and the server's `confirmMode` decides who confirms (`agent`, `human` through a one-time approve page, or `off`) — see [MCP Server](MCP-Server) and [Configuration](Configuration).

### License

zalo-agent-cli © 2026 Arden Nguyen Duc Huy is licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). See [LICENSE](https://github.com/ardennguyen/zalo-agent-cli/blob/main/LICENSE) and [NOTICE](https://github.com/ardennguyen/zalo-agent-cli/blob/main/NOTICE). See [DISCLAIMER.md](https://github.com/ardennguyen/zalo-agent-cli/blob/main/DISCLAIMER.md) for full terms and risk warnings. This license applies from version 2.0.1.

- **Free for non-commercial use** (personal, academic, research). **Commercial use is not licensed** — for example in a commercial product, to provide paid services, or in a company's business operations. To request a commercial license, [open an issue](https://github.com/ardennguyen/zalo-agent-cli/issues).
- **Credit required:** if you share this project or any part of it, as-is or modified (including inside another project), credit it as shown in [NOTICE](https://github.com/ardennguyen/zalo-agent-cli/blob/main/NOTICE), say whether you made changes, and link to the license.
- **ShareAlike:** shared modifications must be released under CC BY-NC-SA 4.0 (or a later version, or a compatible license listed by Creative Commons).
- Portions derived from the MIT-licensed [zalo-agent-cli by PhucMPham](https://github.com/PhucMPham/zalo-agent-cli) remain under the MIT License. Versions before 3.0.0 depended on [zca-js](https://github.com/RFS-ADRENO/zca-js) (MIT); 3.0.0 and later contain no zca-js code. See [NOTICE](https://github.com/ardennguyen/zalo-agent-cli/blob/main/NOTICE).
- Versions published before this change (2.0.0 and earlier) were released under the MIT License and keep those terms.
