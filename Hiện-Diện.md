# Hiện diện (socket theo nhu cầu)

Mỗi tài khoản Zalo chỉ có **một** socket trực tiếp. Một daemon (`mcp start`, `listen`) giữ socket cả ngày thì chiếm phiên web duy nhất của tài khoản mà chẳng phục vụ ai, và trên một máy chủ chạy nhiều tài khoản thì tài khoản nào cũng kết nối suốt. Từ engine 3.0.0, daemon chạy trên máy chủ **chỉ giữ socket khi có việc cần tới nó**, và nhả ra (tạm nghỉ, *park*) khi không còn việc gì. Đó là *hiện diện theo nhu cầu* (on-demand presence).

> **Lưu ý về Zalo.** Zalo chỉ giữ **một phiên đăng nhập web cho mỗi tài khoản**. Đăng nhập tài khoản vào Zalo trên trình duyệt (quét QR) sẽ đăng xuất máy chủ: daemon chuyển sang `signed_out` và bạn phải thêm lại tài khoản bằng QR. Muốn theo dõi tin nhắn song song với máy chủ, hãy dùng **điện thoại** hoặc **ứng dụng Zalo trên máy tính** — đó là các phiên đăng nhập riêng, chạy cùng lúc với máy chủ được. Mỗi lần đăng nhập bằng QR sẽ thêm một thiết bị vào danh sách trên điện thoại và đăng xuất mục web cũ hơn; điều đó là bình thường.

## Daemon nào chạy theo nhu cầu

| Daemon | Chế độ mặc định | Lý do |
|--------|-----------------|-------|
| `mcp start --http` (cả `-d`) | **on-demand** | Client đến rồi đi (CRM, agent từ xa) |
| `listen -d` / `listen --daemon` | **on-demand** | Chạy nền |
| `mcp start` qua stdio | always-on (bắt buộc) | Server sống cùng client của nó |
| `listen` chạy trên terminal | always-on (bắt buộc) | In sự kiện ra stdout ngay khi chúng đến |

Các trường hợp bắt buộc bỏ qua mọi cài đặt. Với hai trường hợp còn lại, `presence.mode: "always-on"` cho lại cách chạy trước 3.0 (socket luôn kết nối).

> **Muốn real-time thì dùng always-on.** Trong lúc socket tạm nghỉ, không có gì đến trực tiếp: tin gửi trong khoảng đó được lấy lại từ hàng đợi offline của Zalo ở lần kết nối kế tiếp, rồi mới được giao tới webhook, lệnh chờ và buffer MCP, kèm cờ **`catchUp: true`**. Một `listen -d` có webhook, hoặc một `mcp start --http` phải đẩy từng tin ngay khi nó đến, nên chạy **always-on** (`ZALO_PRESENCE_MODE=always-on`, hoặc qua policy), hoặc ít nhất đặt `presence.catchUpEvery`.

## Điều gì giữ socket

Mọi thứ cần socket đều mở một **hold** (lượt giữ) và đóng nó khi xong. Còn hold nào mở thì socket còn được giữ; một hold mở ra lúc đang tạm nghỉ sẽ **đánh thức** socket.

| Hold | Do ai mở |
|------|----------|
| tool | Một lời gọi MCP tool (xem các nhóm bên dưới) |
| wait | `zalo_wait_for_message`, `GET /events/wait`, `mcp wait` (trong lúc chờ; `presence.waitHoldsSocket`) |
| lease | Một lease của CRM (`POST /zalo/presence/leases`) |
| channel | Một lệnh CLI chuyển sang daemon qua kênh loopback: tải tệp lên, một giai đoạn của `sync`, … |
| stage | Một giai đoạn đồng bộ chạy trong daemon |
| start | Lần lấy bù lúc khởi động (`presence.connectOnStart`) |
| pulse | Lấy bù định kỳ (`presence.catchUpEvery`, mặc định tắt) |
| manual | `presence wake` |

**Tạm nghỉ.** Sau `presence.idleTimeout` (5 phút) không có hold nào, và không bao giờ sớm hơn `presence.minConnected` (60 giây) kể từ lúc socket lên, socket được chủ động đóng lại. Daemon vẫn chạy: lock, phiên, cổng HTTP, kênh daemon và API vẫn còn nguyên. Xác nhận "đã nhận" được gửi hết trước, và không bao giờ tạm nghỉ giữa chừng một giai đoạn đồng bộ.

**Đánh thức.** Hold kế tiếp mở một socket mới trên cùng phiên (không đăng nhập lại) và chạy bước lấy bù từ hàng đợi offline của Zalo, như ở mọi lần kết nối.

**Chống dao động (hysteresis).** Quá `presence.maxWakesPerHour` (12) lần đánh thức trong một giờ trượt thì thời gian chờ tạm nghỉ tăng gấp đôi cho mỗi lần vượt, tối đa một giờ; một giờ yên ắng sẽ đưa nó về như cũ.

**Khởi động.** Với `presence.connectOnStart` (mặc định bật), daemon kết nối một lần lúc khởi động, lấy bù, rồi tạm nghỉ.

### Khoảng tạm nghỉ là khoảng trống có kế hoạch

Khoảng thời gian tạm nghỉ được ghi thành một khoảng trống với lý do **`idle`**. Đó là khoảng trống có kế hoạch: bước lấy bù ở lần kết nối kế tiếp đóng nó từ hàng đợi offline của Zalo, và health, `fleet status` cùng các cảnh báo khoảng trống không báo động về nó. Phần hàng đợi không còn giữ sẽ thành khoảng trống thật, **`idle-evicted`**, được in kèm lệnh `zalo-agent sync --from <ngày>` để khôi phục từ điện thoại. Xem [Bộ nhớ đệm & Đồng bộ](Bộ-Nhớ-Đệm-&-Đồng-Bộ).

**`--no-self-heal` bị từ chối khi chạy on-demand** ngay lúc khởi động (bước lấy bù là cách duy nhất để lấy lại khoảng tạm nghỉ). Với always-on thì vẫn dùng được. Một policy chuyển daemon đang chạy `--no-self-heal` sang on-demand sẽ bị từ chối và ghi log; daemon vẫn always-on.

## MCP tool trong lúc socket đang thức dậy

Mỗi MCP tool thuộc một nhóm, quyết định lời gọi làm gì khi socket đang tạm nghỉ hoặc đang thức dậy:

| Nhóm | Tool | Khi đang thức dậy |
|------|------|-------------------|
| none | Gửi văn bản, link, thẻ; tra cứu; mọi request thông thường (đa số tool) | Chạy ngay; việc đánh thức chạy song song |
| fresh | `zalo_get_messages`, `zalo_get_history`, `zalo_search_messages`, `zalo_list_conversations`, `zalo_coverage` | Chờ tối đa `presence.warmWait` (10 giây) cho kết nối và bước lấy bù, rồi vẫn trả lời, kèm khối `presence: {state, catchUp, coveredUntil}` nếu còn đang thức dậy |
| socket | `zalo_sync`, `zalo_forward_message`, `zalo_send_message` có tệp hoặc video | Chờ tối đa `warmWait`, rồi báo lỗi có thể thử lại **`WARMING`** kèm `retryAfterSec` (2–30 giây) |
| wait | `zalo_wait_for_message` | Giữ socket trong lúc chờ |

Lệnh CLI đi qua kênh daemon được xử lý như nhóm **socket**. Mọi nhóm đều bị từ chối khi tài khoản đang **yielded** (`YIELDED`) hoặc **signed out** (`SIGNED_OUT`); lời gọi duy nhất được cho qua là `zalo_profile` `presence_resume`. Lời từ chối có dạng `Error: <MÃ>: <việc cần làm>`.

## Các lệnh `presence`

Cả bốn lệnh nói chuyện với daemon đang chạy của tài khoản qua kênh loopback; không lệnh nào tự mở socket. `--account <id>` chọn tài khoản (flag toàn cục). Daemon always-on sẽ nói rõ: `status` báo `always-on`, còn `wake` / `park` / `resume` thoát với mã 1 (không có gì để làm).

| Lệnh | Mô tả |
|------|-------|
| `presence status` | Chế độ, trạng thái (`parked`, `waking`, `connected`, `parking`, `yielded`, `signed-out`), các hold đang mở theo loại, lúc sẽ tạm nghỉ (`idleAt`), thời gian chờ đang áp dụng, số lần đánh thức trong giờ qua, `lastWakeMs`, `lastCatchUpMs`, thời gian kết nối và thời gian chờ đã đo, số lease. Không có daemon: `running: false` |
| `presence wake` | Mở socket ngay (một hold thủ công ngắn; tạm nghỉ lại sau thời gian chờ) |
| `presence park` | Đóng socket ngay (không sớm hơn `minConnected`, và không khi còn hold khác; `parked: false` nghĩa là chưa đóng) |
| `presence resume -y, --yes` | Lấy lại tài khoản sau khi đã nhường. **Có bảo vệ:** thiếu `--yes` thì không làm gì và thoát với mã 2; `--dry-run` cho xem sẽ làm gì |

```bash
zalo-agent presence status
zalo-agent --json presence status
zalo-agent presence wake
zalo-agent presence resume --dry-run
zalo-agent presence resume --yes
```

## Yielded: một phiên khác của cùng lần đăng nhập đã lấy socket

**Bị đá ra** (kick) là khi Zalo đóng socket vì một phiên khác của **cùng một lần đăng nhập** đã lấy nó (một bản sao thứ hai của thông tin đăng nhập này, một tab thứ hai của cùng trình duyệt; mã đóng 3000). Hai client cùng tự kết nối lại sẽ đá nhau ra mãi mãi, nên không có gì tự kết nối lại.

- **On-demand** (mặc định `presence.onKick: "yield"`): daemon **vẫn chạy** ở trạng thái **`yielded`**. Nó gửi sự kiện `account_state` `yielded` (webhook, buffer MCP, output của `listen`, `/status`, `presence status`) và từ chối mọi lời gọi tool, lease, lệnh chờ và yêu cầu CLI với mã **`YIELDED`** kèm việc cần làm.
- **Always-on**, hoặc `presence.onKick: "exit"`: daemon thoát với **mã 3** như trước (báo `kicked` ngay trước đó), để lại `kicked.json` cho `fleet status`.

Chỉ người dùng mới lấy lại được tài khoản đã nhường, sau khi đóng phiên kia:

| Ở đâu | Cách làm |
|-------|----------|
| CLI | `zalo-agent presence resume --yes` |
| Admin API (MCP server của tài khoản) | `POST /zalo/admin/presence/resume` |
| Fleet controller | `POST /zalo/admin/accounts/<ownId>/presence/resume` |
| MCP | `zalo_profile` action `presence_resume` (hỏi trước: `confirm` / `dryRun`, theo `confirmMode`) |

## Signed out: Zalo từ chối thông tin đăng nhập đã lưu

Khi Zalo liên tục từ chối thông tin đăng nhập đã lưu (thường gặp nhất: tài khoản đã được quét QR đăng nhập vào Zalo trên một trình duyệt ở đâu đó, chiếm mất phiên web duy nhất), daemon nhả socket, **không bao giờ thử lại**, và vẫn chạy ở trạng thái **`signed_out`**: mọi yêu cầu bị từ chối với **`SIGNED_OUT`** ("hãy thêm lại tài khoản bằng QR"), còn API, trạng thái và chức năng thêm lại bằng QR của fleet controller vẫn hoạt động. Áp dụng cho cả hai chế độ. Thêm lại tài khoản bằng `zalo-agent login` (hoặc QR của fleet controller) rồi khởi động lại daemon.

`ZALO_EXIT_ON_SIGNED_OUT[_<ownId>]=1` khiến daemon thoát với mã **4** thay vào đó. `RestartPreventExitStatus=3 4` của unit systemd đi kèm vẫn giữ nguyên.

## Cài đặt

Các khóa presence có **hiệu lực ngay**: thay đổi policy áp dụng tức thì (chuyển sang always-on thì giữ socket ngay; chuyển sang on-demand thì bắt đầu đếm thời gian chờ). Thứ tự ưu tiên, thấp trước: mặc định có sẵn < khối `presence` trong `mcp-config.json` < `accounts.<ownId>.presence` < biến môi trường < [runtime policy](Chính-Sách-&-Hạn-Mức) (tenant < user < account).

| Khóa | Mặc định | Ý nghĩa |
|------|----------|---------|
| `presence.mode` | `on-demand` | `on-demand` hoặc `always-on` |
| `presence.idleTimeout` | `5m` | Không có nhu cầu trong khoảng này thì tạm nghỉ (tối thiểu `30s`) |
| `presence.minConnected` | `60s` | Không bao giờ tạm nghỉ sớm hơn kể từ lúc kết nối |
| `presence.maxWakesPerHour` | `12` | Vượt mức này, thời gian chờ tăng gấp đôi mỗi lần đánh thức (tối đa 1 giờ) |
| `presence.warmWait` | `10s` | Lời gọi nhóm `fresh` hoặc `socket` chờ socket thức dậy bao lâu |
| `presence.connectOnStart` | `true` | Lấy bù một lần lúc khởi động rồi tạm nghỉ |
| `presence.catchUpEvery` | `off` | Lấy bù định kỳ trong lúc tạm nghỉ (ví dụ `6h`; tối thiểu `5m`), rải đều theo từng tài khoản |
| `presence.maxLeases` | `64` | Số lease CRM tối đa mỗi tài khoản (vượt thì 429) |
| `presence.leaseTtl` | `90s` | TTL của lease khi không ghi rõ |
| `presence.leaseTtlMax` | `600s` | TTL dài nhất một lease được xin |
| `presence.waitHoldsSocket` | `true` | Lệnh chờ đang treo có giữ socket hay không |
| `presence.onKick` | `yield` | `yield` (vẫn chạy, chờ resume) hoặc `exit` (mã 3) |
| `presence.alwaysOn.maxPerUser` | `1` | Số tài khoản always-on tối đa của một user (policy tenant hoặc user) |
| `presence.alwaysOn.maxPerTenant` | không giới hạn | Số tài khoản always-on tối đa của một tenant (policy tenant) |

| Biến môi trường | Ý nghĩa |
|-----------------|---------|
| `ZALO_PRESENCE_MODE[_<ownId>]` | `on-demand` hoặc `always-on` |
| `ZALO_PRESENCE_IDLE_TIMEOUT[_<ownId>]` | Thời gian chờ tạm nghỉ (`5m`, `90s`, …) |
| `ZALO_EXIT_ON_SIGNED_OUT[_<ownId>]=1` | Thoát với mã 4 khi đăng nhập bị từ chối, thay vì ở lại `signed_out` |
| `ZALO_CONNECT_SLOTS[_<ownId>]` | Số daemon trên máy được thức dậy cùng lúc (0–64; mặc định 0, không giới hạn; bộ mẫu fleet dùng 16). Một lần đánh thức giữ một suất tới khi lấy bù xong lần đầu, tối đa 60 giây |
| `ZALO_CONNECT_SLOT_WAIT[_<ownId>]` | Số giây một lần đánh thức chờ suất trước khi vẫn tiếp tục (mặc định 120) |

> `listen -d` đọc biến môi trường và runtime policy, không đọc `mcp-config.json` (file đó dành cho `mcp start`).

```bash
# Một tài khoản always-on, các tài khoản khác on-demand
ZALO_PRESENCE_MODE_<ownId>=always-on
# Qua runtime policy (áp dụng ngay cho daemon đang chạy)
zalo-agent policy set presence.mode always-on
zalo-agent policy set presence.idleTimeout 15m
```

### Giới hạn always-on

`presence.alwaysOn.maxPerUser` (mặc định 1) và `presence.alwaysOn.maxPerTenant` giới hạn số tài khoản của một user hoặc tenant được chạy always-on. Một lần ghi policy làm vượt giới hạn, hoặc hạ giới hạn xuống, sẽ đưa tài khoản always-on **lâu nhất** về on-demand (một lần ghi ở cấp account bởi `presence-cap`, liệt kê trong `demoted` của phản hồi và trong audit log). `GET /zalo/admin/presence/always-on` liệt kê các tài khoản always-on theo user và tenant so với giới hạn. Xem [Chính sách & Hạn mức](Chính-Sách-&-Hạn-Mức).

## Lease của CRM

CRM báo "có người đang mở hộp thư này, hãy giữ tài khoản kết nối" bằng một lease trên chính MCP HTTP server của tài khoản, sau bearer token của agent (token mà `/events/wait` dùng):

| Request | Phản hồi |
|---------|----------|
| `POST /zalo/presence/leases` `{holder, ttlSec?}` | `201 {leaseId, expiresAt, state}`; đánh thức socket |
| `PUT /zalo/presence/leases/<leaseId>` `{ttlSec?}` | `200` đã gia hạn; `404` khi đã hết hạn |
| `DELETE /zalo/presence/leases/<leaseId>` | `204` đã nhả |
| `GET /zalo/presence` | Chế độ, trạng thái, **số lượng** hold và lease (không bao giờ có holder) |

- `holder` là id không mang nghĩa của CRM (`A-Z a-z 0-9 _ -`, tối đa 64 ký tự), không bao giờ được ghi log hay trả về.
- TTL mặc định 90 giây, từ 15 đến 600 giây; gia hạn mỗi ttl/3. Tối đa 64 lease mỗi tài khoản (`429`).
- Lease chỉ nằm trong bộ nhớ: khởi động lại là mất, và `404` ở lần gia hạn kế tiếp báo CRM tạo lease mới.
- Tài khoản đang yielded hoặc signed out từ chối lease với `409` và `code` `YIELDED` / `SIGNED_OUT`.
- Với daemon always-on, lease vẫn được nhận nhưng không giữ gì (socket vốn đã kết nối).

Fleet controller cũng chuyển tiếp `POST /zalo/admin/accounts/<ownId>/presence/wake|park`. Xem [Vận hành Fleet & CRM](Vận-Hành-Fleet-&-CRM).

## Sự kiện `account_state`

`listen` và `mcp start` báo tình trạng của tài khoản, mỗi lần thay đổi một lần. Mọi thay đổi đều tới webhook, log và `/status`; một lần tạm nghỉ và lần đánh thức kết thúc nó (`idle`, rồi `connecting` và `connected` của nó) không vào buffer MCP, nên một `zalo_wait_for_message` hay `mcp wait` trên tài khoản đang tạm nghỉ không bị chính lần đánh thức nó gây ra trả lời:

```json
{"event": "account_state", "accountId": "<ownId>", "state": "yielded", "previous": "connected", "at": "<epoch ms>", "detail": {"presence": "on-demand"}}
```

| Trạng thái | Ý nghĩa |
|------------|---------|
| `idle` | Daemon đang chạy và socket đang tạm nghỉ; sẽ thức dậy khi cần |
| `connecting` | Đang mở socket (khởi động, đánh thức, thử lại sau khi rớt) |
| `connected` | Socket đang kết nối |
| `kicked` | Một phiên khác đã chiếm tài khoản; báo ngay trước khi thoát với mã 3 (always-on, hoặc `onKick: "exit"`) |
| `yielded` | On-demand: một phiên khác của cùng lần đăng nhập đã lấy socket; từ chối mọi yêu cầu tới khi `presence resume` |
| `login_needed` | Zalo từ chối phiên, daemon đang đăng nhập lại |
| `signed_out` | Zalo liên tục từ chối thông tin đăng nhập đã lưu; từ chối mọi yêu cầu tới khi thêm lại bằng QR |
| `maintenance` | Zalo đang bảo trì; daemon chờ |
| `stopped` | Không có tiến trình nào cho tài khoản (chỉ fleet controller báo trạng thái này) |

Sự kiện được gửi tới output, JSONL và webhook của `listen`, webhook và buffer của MCP (là sự kiện hệ thống, giống `storage_quota`), `/status` (`accountState`) và SSE `GET /events` của fleet controller. Nó chỉ mang id, không bao giờ mang tên.

## Health, readiness và metrics

Trên `mcp start --http` (xem [MCP Server](MCP-Server-(VN))); `listen --status` in cùng thông tin health:

- `GET /ready` trả **200 khi đang tạm nghỉ** (`idle`: tiến trình vẫn phục vụ và thức dậy khi cần) và **503 khi đang yielded hoặc signed out**.
- `socket.state` trong `/status` và `fleet status` hiện **`idle`** cho socket đang tạm nghỉ, không bao giờ là `down` (`fleet status --check` chấp nhận trạng thái này). `/status` có khối `presence` (chế độ, trạng thái, hold, `idleAt`, `lastWakeMs`, `lastCatchUpMs`, thời gian đã đo) và `accountState`.
- `/metrics`: `zalo_presence_state{state,mode}`, `zalo_presence_last_wake_seconds`, `zalo_presence_last_catch_up_seconds`, `zalo_presence_connected_seconds_total`, `zalo_presence_wakes_total`. Cảnh báo mẫu `ZaloSocketDown` bỏ qua các tài khoản đang idle.

## Xem thêm

- [Lắng nghe](Lắng-Nghe) — `listen`, các sự kiện và mã thoát
- [MCP Server](MCP-Server-(VN)) — tool, `/events/wait`, endpoint health
- [Vận hành Fleet & CRM](Vận-Hành-Fleet-&-CRM) — fleet controller, thêm tài khoản bằng QR, xuất dữ liệu cho CRM
- [Chính sách & Hạn mức](Chính-Sách-&-Hạn-Mức) — runtime policy đặt các khóa `presence.*`
- [Cài đặt VPS](Cài-Đặt-VPS) — unit systemd và mã thoát
