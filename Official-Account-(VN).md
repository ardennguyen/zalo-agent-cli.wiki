# Official Account (OA) và ZBS

Quản lý Zalo Official Account qua các API chính thức của Zalo — **94 lệnh**: 70 lệnh `oa` (OA OpenAPI v2.0/v3.0), 18 lệnh `zbs` (ZBS Template Message) và 6 lệnh `social` ([Social API](#social-api-social)). Zalo Bot (`bot …`, 15 lệnh, engine 3.7.0) có trang riêng: [Zalo Bot](Zalo-Bot-(VN)). Hoàn toàn độc lập với tài khoản cá nhân: auth khác, thư mục credentials khác, và không có rủi ro bị ban. `zbs` dùng chung lần đăng nhập của OA.

- Mọi lệnh `oa` và `zbs` đều nhận `--oa-id <id>` (mặc định `default`) cho multi-OA, và `--json`. Ngoại lệ là `oa listen`: lệnh này đọc app id đã lưu của OA `default` (dùng `--app-id` cho app khác).
- Lệnh `oa`/`zbs` không in disclaimer API không chính thức và không auto-login tài khoản cá nhân.
- Credentials lưu tại `~/.zalo-agent/oa-credentials.json` — **khác thư mục** với tài khoản cá nhân (`~/.zalo-agent-cli/`).
- **Qua MCP**, tool [`zalo_official`](MCP-Server-(VN)) chạy các lệnh này theo tên lệnh CLI, ví dụ `{"command": "oa msg text", "args": ["<uid>", "…"]}`. Các lệnh đăng nhập (`oa login`, `oa setup`, `oa init`, `social setup`, `social login`) và `oa listen` vẫn chỉ chạy trên CLI.
- Token hết hạn (`-216`/`-220`, ZBS `-124`) được tự làm mới một lần bằng refresh token đã lưu, rồi lệnh gọi được thử lại một lần.

> **Lưu ý:** Một số API cần OA đã xác thực hoặc gói OA trả phí. Xem [zalo.cloud/oa/pricing](https://zalo.cloud/oa/pricing).

## Bắt đầu nhanh

### Interactive (con người)

```bash
zalo-agent oa init
```

Wizard hướng dẫn: nhập credentials → OAuth login → chọn tunnel → webhook setup.

### Non-interactive (AI agent / CI)

```bash
zalo-agent oa init --app-id <ID> --secret <KEY> --skip-webhook
zalo-agent oa init --app-id <ID> --secret <KEY> --tunnel ngrok -p 3000 --oa-secret <OA_SECRET_KEY>
zalo-agent oa init --app-id <ID> --secret <KEY> --webhook-url https://server.com/webhook
```

### VPS (headless server)

```bash
zalo-agent oa login --app-id <ID> --secret <KEY> --callback-host https://your-vps.com
# Copy URL auth → mở trên browser local → VPS nhận token
```

---

## Xác thực

| Lệnh | Mô tả |
|-------|--------|
| `oa init` | Setup wizard (interactive + non-interactive) |
| `oa login --app-id <id> --secret <key> [-p port]` | OAuth v4 login với PKCE (`code_challenge` + `state`). Mở browser; callback server mặc định ở `127.0.0.1:3456`, timeout 2 phút |
| `oa login ... --callback-host <url>` | OAuth từ VPS (bind 0.0.0.0, in URL thay vì mở browser) |
| `oa refresh` | Làm mới access token (~25h). Refresh token chỉ dùng được một lần, nên việc làm mới chạy dưới khóa file và lưu cặp token mới trước |
| `oa setup <token>` | Set token thủ công (không làm mới được) |
| `oa whoami` | Thông tin OA: tên, ID, mô tả, xác thực, loại OA, danh mục, số follower, gói dịch vụ (hạn dùng), liên kết Zalo Cloud Account |

### Flag của `oa init`

Wizard tự chuyển sang chế độ non-interactive (agent) ngay khi có `--app-id`.

| Flag | Mặc định | Mô tả |
|------|----------|-------|
| `--app-id <id>` / `--secret <key>` | — | Credentials của app; `--app-id` kích hoạt chế độ non-interactive |
| `--oa-id <id>` | `default` | Định danh OA cho multi-OA |
| `--tunnel <type>` | `ngrok` (chế độ agent) | `ngrok` \| `cloudflared` \| `none` |
| `--webhook-url <url>` | — | Dùng webhook URL có sẵn thay vì tạo tunnel |
| `--verify-file <path>` | — | Xác thực domain: file HTML tải từ Zalo, listener của wizard phục vụ nguyên vẹn |
| `--verify-meta <tag>` | — | Xác thực domain: thẻ `<meta …>` Zalo hiển thị, dán nguyên thẻ |
| `--oa-secret <key>` | — | OA Secret Key (phần cài đặt Webhook của app): listener của wizard kiểm tra chữ ký từng event |
| `-p, --port <port>` | `3000` | Port cho webhook listener cục bộ |
| `--skip-webhook` | `false` | Bỏ qua hoàn toàn bước webhook |
| `--skip-login` | `false` | Bỏ qua OAuth (dùng token đã lưu) |

## Tin nhắn

`oa msg` chỉ gửi tin Tư vấn (CS). Zalo đã dừng tin Giao dịch và tin Truyền thông trên OA API từ 01/03/2026: giờ chúng là tin template ZBS ([bên dưới](#zbs-template-message)).

```bash
zalo-agent oa msg text <user-id> "Xin chào" [--quote <message-id>]
zalo-agent oa msg image <user-id> --url https://... [--caption "..."]
zalo-agent oa msg image <user-id> --attachment-id <id>          # hoặc --file ./photo.jpg (tự upload trước)
zalo-agent oa msg gif <user-id> --file ./anim.gif --width 320 --height 240
zalo-agent oa msg file <user-id> --token <token>                # hoặc --file ./doc.pdf
zalo-agent oa msg sticker <user-id> <sticker-id>
zalo-agent oa msg request-info <user-id> --title "..." --subtitle "..." --image-url https://...
zalo-agent oa msg react <user-id> <message-id> like             # heart, remove, hoặc các mã Zalo công bố
zalo-agent oa msg anonymous <anonymous-id> --conversation <id> --text "..."
zalo-agent oa msg user-quota <user-id>
zalo-agent oa quota [--owner OA|APP] [--product cs|transaction] [--type sub_quota|purchase_quota|reward_quota]
```

Text và chú thích tối đa 2000 ký tự; ảnh jpg/png ≤ 1 MB; GIF và file ≤ 5 MB.

## Upload media

```bash
zalo-agent oa upload image ./photo.jpg    # attachment_id
zalo-agent oa upload file ./doc.pdf       # token (PDF/DOC/DOCX/CSV)
zalo-agent oa upload gif ./anim.gif       # attachment_id
```

Zalo giữ file upload 7 ngày và cho phép 5000 lượt upload mỗi tháng.

## Hội thoại

```bash
zalo-agent oa conv recent [--offset 0] [--count 10] [--all] [--max <n>]
zalo-agent oa conv history <user-id> [--offset 0] [--count 10] [--all] [--max <n>]
```

`--count` là 1–10 tin mỗi lần gọi; `--all` đi qua mọi trang từ `--offset`, và `--max` dừng sau chừng đó tin.

## Người dùng, trường thông tin, tag

```bash
zalo-agent oa follower list [--count 50] [--tag <name>] [--last-interaction L7D] [--followers-only | --non-followers] [--all]
zalo-agent oa follower info <user-id>
zalo-agent oa follower update <user-id> --name "..." --phone 0901234567 [--alias "..."] [--external-id <id>]
zalo-agent oa follower update <user-id> --data '{"shared_info":{"address":"..."}}'
zalo-agent oa follower custom-info <user-id>
zalo-agent oa follower custom-update <user-id> '{"custom_info":{"tier":"gold"}}'
zalo-agent oa follower delete-info <user-id> --yes

zalo-agent oa userfield list
zalo-agent oa userfield create <key> <name> --type text
zalo-agent oa userfield update <key> --name "..."
zalo-agent oa userfield delete <key> --yes

zalo-agent oa tag list
zalo-agent oa tag assign <user-id> <tag-name>
zalo-agent oa tag untag <user-id> <tag-name>
zalo-agent oa tag remove <tag-name> --yes
```

`follower list` trả về user id, 50 mỗi trang, tối đa 10.000 người dùng. `follower update` đặt các trường `shared_info` bằng flag theo tên (`--name`, `--phone`, `--address`, `--city-id`, `--district-id`, `--dob`), cùng alias và external id.

## Form quảng cáo và mua sản phẩm

```bash
zalo-agent oa form get <form-id> --from 2026-11-01 --to 2026-11-13
zalo-agent oa purchase create-order --product-id <id>             # giá + token dùng một lần, chưa trừ tiền
zalo-agent oa purchase confirm-order <order-id> <token> --yes     # thanh toán, trong vòng 5 phút
```

## Bài viết

```bash
zalo-agent oa article create @article.json          # chờ id bài viết (--no-wait: trả token)
zalo-agent oa article verify <token>
zalo-agent oa article update <article-id> @article.json
zalo-agent oa article list [--type normal|video] [--all]
zalo-agent oa article detail <article-id>
zalo-agent oa article remove <article-id> --yes
zalo-agent oa article video-upload ./clip.mp4 --wait
zalo-agent oa article video-status <token>
```

## Nhóm chat (GMF) và gọi thoại

```bash
zalo-agent oa group quota
zalo-agent oa group create "Support" --asset-id <id> --members <user-id>,<user-id>
zalo-agent oa group send <group-id> "Xin chào"
zalo-agent oa group members <group-id> --all
zalo-agent oa group remove-members <group-id> <user-ids> --yes
zalo-agent oa group delete <group-id> --yes

zalo-agent oa call consent-request 0901234567 --reason 101 --yes   # tính phí mỗi yêu cầu
zalo-agent oa call consent-check 0901234567
zalo-agent oa call outbound <user-id> --agent <agent-id>
zalo-agent oa call inbound
zalo-agent oa call mcc-info
```

`oa group` còn có `info`, `update`, `avatar`, `update-asset`, `invite`, `pending`, `accept`, `reject`, `add-admins`, `remove-admins`, `list`, `recent` và `history`. Nhóm chat cần OA đã xác thực trên gói Advanced hoặc Premium.

## ZBS Template Message

```bash
zalo-agent zbs template list [--status enable] [--all]
zalo-agent zbs template detail <template-id>
zalo-agent zbs template sample <template-id>
zalo-agent zbs template create template.json        # kiểm tra theo quy định template của Zalo trước
zalo-agent zbs template update <template-id> template.json
zalo-agent zbs template rating <template-id> --from 2026-11-01
zalo-agent zbs template quick-reply <template-id>
zalo-agent zbs upload-image ./logo.png --kind logo

zalo-agent zbs send 0901234567 <template-id> '{"customer_name":"A"}'
zalo-agent zbs send 84901234567 <template-id> data.json --hash-phone
zalo-agent zbs send 0901234567 <template-id> data.json --dev       # gửi thử tới admin của OA
zalo-agent zbs send 0901234567 <template-id> data.json --rsa       # mã hóa bằng khóa RSA của OA
zalo-agent zbs rsa-key create
zalo-agent zbs rsa-key get
zalo-agent zbs journey token 0901234567 --type token_logistics_7
zalo-agent zbs journey check <journey-token>
zalo-agent zbs journey send 0901234567 <template-id> data.json --token <journey-token>
zalo-agent zbs uid <user-id> <template-id> data.json

zalo-agent zbs status <message-id>
zalo-agent zbs quota
zalo-agent zbs quality
```

Mỗi nhóm lệnh cần một quyền mà OA cấp cho app: template và `upload-image` cần quyền *quản lý Message Template* (tạo, sửa template và upload còn cần quyền *quản lý tài sản*); gửi tin qua số điện thoại, khóa RSA, journey, trạng thái, quota và chất lượng cần quyền *gửi tin qua số điện thoại*; `zbs uid` cần quyền *gửi tin nhắn* của OA.

## Lệnh có bảo vệ

`oa follower delete-info`, `oa userfield delete`, `oa tag remove`, `oa purchase confirm-order`, `oa call consent-request` (mỗi yêu cầu đều tính phí), `oa article remove`, `oa group remove-members` và `oa group delete` không gửi gì nếu thiếu `-y, --yes` (thoát với mã 2); `--dry-run` cho biết sẽ làm gì. Tham số hoặc tùy chọn JSON (`--data`, `<json>`, bài viết, template, `template_data`) là JSON viết trực tiếp (bắt đầu bằng `{` hoặc `[`), `@file`, hoặc đường dẫn tới file JSON.

## Webhook Listener

```bash
zalo-agent oa listen -p 3000 -s <OA_SECRET_KEY>     # Có kiểm tra chữ ký
ZALO_OA_SECRET=<OA_SECRET_KEY> zalo-agent oa listen -p 3000 # Như trên, khóa không hiện trong danh sách tiến trình
zalo-agent oa listen -e user_send_text,follow        # Lọc event
zalo-agent oa listen --path /zalo                    # Đổi đường dẫn webhook (mặc định /webhook)
zalo-agent oa listen --verify-file zalo_verifierXXXX.html   # Xác thực domain: file Zalo cung cấp
zalo-agent oa listen --verify-meta '<meta …>'              # …hoặc thẻ Zalo hiển thị
zalo-agent --json oa listen | jq '.message.text'     # JSON pipe
```

| Flag | Mặc định | Mô tả |
|------|----------|-------|
| `-p, --port <port>` | `3000` | Port lắng nghe |
| `-s, --secret <key>` | — | OA Secret Key (phần cài đặt Webhook của app) để kiểm tra `X-ZEvent-Signature`. Không có thì in cảnh báo |
| `--no-verify` | `false` | Bỏ kiểm tra chữ ký dù đã có secret (chỉ dùng khi dev) |
| `-e, --events <list>` | `all` | Lọc event, phân cách bằng dấu phẩy. Tên Zalo không công bố bị cảnh báo ngay khi khởi động, vì bộ lọc đó không bao giờ khớp |
| `--path <path>` | `/webhook` | Đường dẫn URL của webhook |
| `--app-id <id>` | app id đã lưu | Zalo App ID, để kiểm tra sự kiện không có `app_id` trong body (`extension_purchased`, `change_template_quality`, `change_oa_daily_quota`) |
| `--verify-file <path>` | — | Xác thực domain: file HTML tải từ trang "Xác thực domain" của Zalo, phục vụ nguyên vẹn đúng tên file |
| `--verify-meta <tag>` | — | Xác thực domain: thẻ `<meta …>` Zalo hiển thị, dán nguyên thẻ; đặt trong head của trang chủ |

**Chữ ký** — theo tài liệu webhook OA của Zalo: `X-ZEvent-Signature: mac=sha256(app_id + body + timestamp + OA secret key)`, một SHA-256 thường (hex) trên `app_id` của body, body thô, `timestamp` của body và OA secret key — không phải HMAC. Chữ ký sai hoặc thiếu nhận về 401.

**Events** — mọi event trong tài liệu OA và ZBS của Zalo:

- Follow và tin đến: `follow`, `unfollow`, `user_send_text`, `user_send_image`, `user_send_file`, `user_send_audio`, `user_send_video`, `user_send_sticker`, `user_send_link`, `user_send_business_card`, `user_send_location`, `user_click_chatnow` (người dùng bấm nút "Nhắn tin" của OA)
- Vòng đời tin nhắn: `user_seen_message`, `user_received_message`, `user_reacted_message`, `oa_reacted_message`
- Tin OA gửi đi: `oa_send_text`, `oa_send_image`, `oa_send_file`, `oa_send_sticker`, `oa_send_gif`, `oa_send_list`
- Người dùng ẩn danh: `anonymous_send_text`, `anonymous_send_image`, `anonymous_send_file`, `anonymous_send_sticker`, `oa_send_anonymous_text`, `oa_send_anonymous_image`, `oa_send_anonymous_file`, `oa_send_anonymous_sticker`
- Quản lý người dùng: `update_user_info`, `user_submit_info`, `add_user_to_tag`, `remove_user_from_tag`, `remove_tag`, `user_withdraw`
- Widget: `widget_interaction_accepted`, `widget_failed_to_sync_user_external_id`
- Quản lý nhóm GMF: `create_group`, `delete_group`, `update_group_info`, `add_group_admin`, `remove_group_admin`, `user_join_group`, `user_out_group`, `user_request_join_group`, `accept_request_join_group`, `reject_request_join_group`
- Tin nhắn nhóm GMF: `user_send_group_text`, `user_send_group_image`, `user_send_group_link`, `user_send_group_audio`, `user_send_group_video`, `user_send_group_business_card`, `user_send_group_sticker`, `user_send_group_gif`, `user_send_group_file`, và các event `oa_send_group_*` (`text`, `image`, `link`, `audio`, `location`, `video`, `business_card`, `sticker`, `gif`, `file`)
- Gọi thoại: `oa_send_consent`, `user_reply_consent`, `user_call_oa`, `oa_call_user`
- Extension: `extension_purchased`
- ZBS: `change_template_status`, `change_template_quality`, `change_oa_daily_quota`, `user_feedback`, `user_click_response_button`, `event_journey_acknowledged`, `event_journey_time_out`

Event `follow`/`unfollow` xác định người dùng qua `follower.id`. Body tối đa 1 MB. Listener **trả 200 ngay khi nhận** event rồi mới in ra: Zalo đòi 200 trong vòng 2 giây, gửi lại sau 30 giây, 5, 15, 30 phút và 1 giờ, và cuối cùng tắt webhook, huỷ đăng ký app. Lần gửi lại có header `num_retry` của Zalo; event khi đó có `_num_retry` trong kết quả `--json` và dòng in ra ghi rõ đó là lần gửi lại, để không xử lý nhầm thành event mới. Một GET kèm `?hub.challenge=<x>` được trả lại nguyên giá trị — tiện ích riêng của listener cho các công cụ kiểm tra webhook theo cách đó, không thuộc cơ chế webhook của Zalo.

## Đã gỡ bỏ trong 3.0.0

| Đã gỡ | Dùng thay |
|---|---|
| `oa store …` (Zalo Shop không còn trong tài liệu OA hiện tại của Zalo) | — |
| `oa menu` (Zalo không công bố API; đặt menu trong trang quản lý OA) | — |
| `oa msg list` (template danh sách chỉ có ở API tin nhắn v2 đã bị tắt) | `oa msg text`, `oa msg image`, … |
| `oa msg status` | `zbs status` |
| `-m transaction` / `-m promotion` (Zalo dừng từ 01/03/2026) | `zbs send` / `zbs uid` |

## Mã lỗi thường gặp

Lỗi từ Zalo được in dạng `OA API error <mã>: <thông báo của Zalo> (<ý nghĩa>). <Cách xử lý>` (`ZBS API error <mã>: …` với endpoint ZBS) và lệnh thoát với mã 1.

| Mã | Ý nghĩa | Cách xử lý |
|------|---------|-----|
| `-216` / `-220` | Access token không hợp lệ / hết hạn | Tự làm mới một lần; nếu không được, `zalo-agent oa refresh` hoặc `oa login` lại |
| `-32` | Vượt giới hạn tốc độ gọi API | Thử lại ở phút sau |
| `-221` | OA phải được xác thực để dùng tính năng này | Xác thực OA |
| `-223` | OA chưa cấp quyền API này cho app | Cấp quyền trong phần cài đặt OA của app |
| `-224` | Gói dịch vụ của OA không có tính năng này | Nâng cấp tại [zalo.cloud/oa/pricing](https://zalo.cloud/oa/pricing) — `oa whoami` cho biết gói hiện tại |
| `-230` | Người dùng không tương tác với OA trong 7 ngày qua | Xem chính sách gửi tin của OA |
| `-135` (ZBS) | OA không được gửi tin qua số điện thoại | Xác thực OA / dùng gói trả phí |
| `-144` (ZBS) | Đã dùng hết hạn mức gửi tin qua SĐT trong ngày | `zbs quota` |
| `http_<status>` | Endpoint trả mã HTTP không phải 2xx hoặc body không phải JSON | — |

## Checklist tại developers.zalo.me

1. **Official Account → Callback URL**: `http://localhost:3456/callback` (hoặc `<callback-host>/callback` khi login từ VPS)
2. **Đăng ký sử dụng API → Official Account API**: bật ON
3. **Official Account → Chọn quyền**: tick đủ quyền cần dùng (kể cả các nhóm quyền ZBS cho `zbs`) → Lưu
4. **Xác thực domain**: thêm bản ghi DNS TXT, hoặc phục vụ đúng thứ Zalo cung cấp (`oa listen --verify-file <file>` hoặc `--verify-meta '<meta …>'`)
5. **Webhook**: đặt URL HTTPS, bật các event cần nhận, và chép OA Secret Key để dùng cho `oa listen -s`

## Cách expose webhook

| Cách | Lệnh |
|------|-------|
| **ngrok** | `oa init --tunnel ngrok` |
| **cloudflared** | `oa init --tunnel cloudflared` |
| **VPS riêng** | `oa init --webhook-url https://...` |
| **n8n** | Dùng `n8n-nodes-zalo-oa-integration` |

### Yêu cầu của Zalo
- Domain phải được xác thực (Xác thực domain)
- Webhook URL phải HTTPS
- IP Việt Nam để nhận đầy đủ thông tin user
- Phải trả về 200 OK trong vòng 2 giây (`oa listen` tự trả ngay khi nhận event). Quá hạn thì Zalo gửi lại nhiều lần, và nếu vẫn lỗi thì tắt webhook, huỷ đăng ký app — khi đó phải đăng ký lại trong phần cài đặt app

## Social API (`social`)

Người dùng Zalo đăng nhập vào **ứng dụng của bạn** và ứng dụng đọc ID (riêng cho ứng dụng), tên và ảnh đại diện của họ (Social API của Zalo: OAuth v4 với PKCE và `state`, rồi `graph.zalo.me`). Độc lập với tài khoản cá nhân và với OA: đăng nhập ứng dụng riêng theo `--profile` (mặc định `default`) trong `~/.zalo-agent/social-credentials.json` (0600). Callback URL của ứng dụng (developers.zalo.me → ứng dụng → Đăng nhập → Web) phải là `http://localhost:<port>/callback` hoặc `<callback-host>/callback`. Mọi lệnh gọi đều kèm `appsecret_proof`. Access token sống 1 giờ và tự làm mới (một lần, khi gặp lỗi 452, tuần tự); phiên đăng nhập kéo dài tối đa 30 ngày, vì token làm mới giữ nguyên thời gian còn lại của token cũ. Lỗi từ Zalo in dạng `Social API error <mã>: <thông báo> (<ý nghĩa theo bảng mã lỗi Social>)`; `-501` nghĩa là lệnh gọi đến từ IP ngoài Việt Nam. Không có công cụ MCP.

```bash
zalo-agent social setup --app-id <app-id> --secret <app-secret>
zalo-agent social login --dpop          # mở browser; chờ ở http://localhost:3457/callback
zalo-agent social me --picture large
zalo-agent social status
```

| Lệnh | Mô tả |
|------|-------|
| `setup --app-id <id> --secret <key> [--profile <name>]` | Lưu App ID và secret key của ứng dụng. |
| `login [--app-id <id>] [--secret <key>] [-p, --port <port>] [--callback-host <host>] [--dpop] [--profile <name>]` | Mở trang cấp quyền của Zalo (`oauth.zaloapp.com/v4/permission`, PKCE và `state`), chờ callback trên 127.0.0.1 (0.0.0.0 khi có `--callback-host`), kiểm tra `state`, đổi code lấy token bằng verifier, lưu token rồi hiện người dùng. Cổng mặc định 3457. `--dpop` gắn token với một cặp khóa P-256 mới (DPoP, ES256): mọi lệnh gọi và lần làm mới sau đều kèm bằng chứng ký bằng khóa đó, nên token bị lộ một mình là vô dụng. |
| `refresh [--profile <name>]` | Làm mới access token ngay (refresh token chỉ dùng một lần; chạy tuần tự dưới khóa). Bị từ chối, không gửi gì, khi phiên đăng nhập 30 ngày đã hết. |
| `me [--fields <list>] [--picture small\|normal\|large] [--profile <name>]` | `GET graph.zalo.me/v2.0/me`: `id` (ID của người dùng trong riêng ứng dụng này), `name`, `picture` (nhỏ nhất nếu không có `--picture`), và `is_sensitive` khi được hỏi (người dùng cần xử lý dữ liệu theo quy định riêng của pháp luật). Trường khác bị từ chối trước khi gửi. |
| `status [--profile <name>]` | Có người dùng đăng nhập không, khi nào access token và phiên đăng nhập hết hạn, DPoP bật hay tắt. Không bao giờ hiện token. |
| `logout [--profile <name>]` | Xóa token và khóa DPoP của người dùng trên máy này; App ID và secret vẫn giữ. |

## Credentials

Lưu tại `~/.zalo-agent/oa-credentials.json` (quyền 0600; `--oa-dir <dir>` hoặc `ZALO_OA_DIR` để đổi chỗ). `oa` và `zbs` đọc chung file này: `appId`, `secretKey`, `accessToken`, `refreshToken`, `expiresIn`, `expiresAt`.

> **Không được niêm phong.** Cơ chế mã hóa lúc lưu trữ mà engine 3.0 áp dụng cho các file của tài khoản cá nhân (xem [Bảo mật](Bảo-Mật)) không bao gồm `oa-credentials.json`, file chứa app secret và token. Hãy để thư mục OA trên ổ đĩa đã mã hóa, chỉ tài khoản dịch vụ đọc được. `--secret` trên dòng lệnh thì người dùng khác trên máy thấy được trong danh sách tiến trình: hãy chạy `oa init` / `oa login` từ một shell tương tác, không phải từ script dùng chung.

Quản lý nhiều OA với `--oa-id`:
```bash
zalo-agent oa login --app-id <ID1> --secret <K1> --oa-id shop1
zalo-agent oa login --app-id <ID2> --secret <K2> --oa-id shop2
zalo-agent oa whoami --oa-id shop1
zalo-agent zbs quota --oa-id shop2
```

## Bảo mật

- File credentials: chỉ owner đọc (0600), engine không mã hóa
- Access token nằm trong header `access_token`, không bao giờ trên URL
- Chữ ký webhook: `sha256(app_id + body + timestamp + OA secret key)`, so sánh thời gian hằng định
- Lệnh xóa dữ liệu hoặc trả tiền cần `--yes`
- Giới hạn body: 1 MB
- OAuth: PKCE kèm `state`; callback ở `127.0.0.1` (local) / `0.0.0.0` (VPS)
