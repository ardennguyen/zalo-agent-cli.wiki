# Official Account (OA)

Quản lý Zalo Official Account qua API v3.0 chính thức — **32 lệnh**. Hoàn toàn độc lập với tài khoản cá nhân (zca-js): auth khác, thư mục credentials khác, và không có rủi ro bị ban.

- Mọi lệnh `oa` đều nhận `--oa-id <id>` (mặc định `default`) cho multi-OA, và `--json`.
- Lệnh `oa` không in disclaimer API không chính thức và không auto-login tài khoản cá nhân.
- Credentials lưu tại `~/.zalo-agent/oa-credentials.json` — **khác thư mục** với tài khoản cá nhân (`~/.zalo-agent-cli/`).
- **Chưa có lệnh OA nào được expose thành [MCP tool](MCP-Server-(VN))** — AI agent phải gọi CLI, ví dụ `zalo-agent --json oa msg text <uid> "…"`.

> **Lưu ý:** Một số API cần upgrade OA tier. Xem [zalo.cloud/oa/pricing](https://zalo.cloud/oa/pricing).

## Bắt đầu nhanh

### Interactive (con người)

```bash
zalo-agent oa init
```

Wizard hướng dẫn: nhập credentials → OAuth login → chọn tunnel → webhook setup.

### Non-interactive (AI agent / CI)

```bash
zalo-agent oa init --app-id <ID> --secret <KEY> --skip-webhook
zalo-agent oa init --app-id <ID> --secret <KEY> --tunnel ngrok -p 3000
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
| `oa login --app-id <id> --secret <key> [-p port]` | OAuth login (mở browser). Callback server ở `127.0.0.1:3456`, timeout 2 phút |
| `oa login ... --callback-host <url>` | OAuth từ VPS (bind 0.0.0.0, in URL thay vì mở browser) |
| `oa refresh` | Làm mới access token (hết hạn ~25h) |
| `oa setup <token>` | Set token thủ công |
| `oa whoami` | Xem thông tin OA: tên, ID, mô tả, số follower, và — khi Zalo trả về — loại OA, gói dịch vụ (kèm hạn dùng) và liên kết ZCA |

### Flag của `oa init`

Wizard tự chuyển sang chế độ non-interactive (agent) ngay khi có `--app-id`.

| Flag | Mặc định | Mô tả |
|------|----------|-------|
| `--app-id <id>` / `--secret <key>` | — | Credentials của app; `--app-id` kích hoạt chế độ non-interactive |
| `--oa-id <id>` | `default` | Định danh OA cho multi-OA |
| `--tunnel <type>` | `ngrok` (chế độ agent) | `ngrok` \| `cloudflared` \| `none` |
| `--webhook-url <url>` | — | Dùng webhook URL có sẵn thay vì tạo tunnel |
| `--verify-code <code>` | — | Mã xác thực domain của Zalo |
| `-p, --port <port>` | `3000` | Port webhook listener cục bộ |
| `--skip-webhook` | `false` | Bỏ qua hoàn toàn bước webhook |
| `--skip-login` | `false` | Bỏ qua OAuth (dùng token đã lưu) |

## Tin nhắn

```bash
# Text (message type: cs | transaction | promotion)
zalo-agent oa msg text <user-id> "Xin chào" [-m cs]

# Ảnh
zalo-agent oa msg image <user-id> --image-url https://...
zalo-agent oa msg image <user-id> --image-id <attachment_id>

# File (cần upload trước)
zalo-agent oa msg file <user-id> <file-id>

# Danh sách
zalo-agent oa msg list <user-id> '[{"title":"A"},{"title":"B"}]'

# Kiểm tra trạng thái
zalo-agent oa msg status <message-id>
```

## Người theo dõi

```bash
zalo-agent oa follower list [--offset 0] [--count 50]
zalo-agent oa follower info <user-id>
zalo-agent oa follower update <user-id> '{"name":"..."}'
```

## Nhãn (Tag)

```bash
zalo-agent oa tag list
zalo-agent oa tag assign <user-id> <tag-name>
zalo-agent oa tag remove <tag-name>
zalo-agent oa tag untag <user-id> <tag-name>
```

## Upload media

```bash
zalo-agent oa upload image ./photo.jpg    # Trả về attachment_id
zalo-agent oa upload file ./doc.pdf       # Trả về file token
```

## Hội thoại

```bash
zalo-agent oa conv recent [--count 10]
zalo-agent oa conv history <user-id> [--count 10]
```

## Webhook Listener

```bash
# Cơ bản
zalo-agent oa listen -p 3000

# Với MAC verification
zalo-agent oa listen -p 3000 -s <SECRET>

# Lọc events
zalo-agent oa listen -e user_send_text,follow

# Đổi đường dẫn webhook (mặc định /webhook)
zalo-agent oa listen --path /zalo

# Domain verification
zalo-agent oa listen --verify-domain <CODE>

# JSON pipe
zalo-agent --json oa listen | while read -r event; do
  echo "$event" | jq '.message.text'
done
```

| Flag | Mặc định | Mô tả |
|------|----------|-------|
| `-p, --port <port>` | `3000` | Port lắng nghe |
| `-s, --secret <key>` | — | OA Secret Key để verify MAC (HMAC-SHA256, timing-safe). Không có thì in cảnh báo |
| `--no-verify` | `false` | Tắt verify MAC dù đã có secret (chỉ dùng khi dev) |
| `-e, --events <list>` | `all` | Lọc event, phân cách bằng dấu phẩy. Tên nào Zalo không công bố thì listener cảnh báo ngay khi khởi động, vì bộ lọc đó không bao giờ khớp |
| `--path <path>` | `/webhook` | Đường dẫn URL của webhook |
| `--verify-domain <code>` | — | Phục vụ `/zalo_verifier<code>.html` để xác thực domain |

**Events** — mọi event Zalo công bố:

- Theo dõi và tin đến: `follow`, `unfollow`, `user_send_text`, `user_send_image`, `user_send_file`, `user_send_audio`, `user_send_video`, `user_send_sticker`, `user_send_link`, `user_send_business_card`, `user_send_location`, `user_click_chatnow` (người dùng bấm nút "Nhắn tin" của OA)
- Vòng đời tin nhắn: `user_seen_message`, `user_received_message`, `user_reacted_message`, `oa_reacted_message`
- Tin OA gửi đi: `oa_send_text`, `oa_send_image`, `oa_send_file`, `oa_send_sticker`, `oa_send_gif`, `oa_send_list`
- Người dùng ẩn danh: `anonymous_send_text`, `anonymous_send_image`, `anonymous_send_file`, `anonymous_send_sticker`, `oa_send_anonymous_text`
- Quản lý người dùng: `update_user_info`, `user_submit_info`, `add_user_to_tag`, `remove_user_from_tag`, `remove_tag`, `user_withdraw`
- Widget: `widget_interaction_accepted`, `widget_failed_to_sync_user_external_id`
- Nhóm GMF: `create_group`, `delete_group`, `update_group_info`, `add_group_admin`, `remove_group_admin`, `user_join_group`, `user_out_group`, `user_request_join_group`, `accept_request_join_group`, `reject_request_join_group`, `user_send_group_text`
- Gọi thoại: `oa_send_consent`, `user_reply_consent`, `user_call_oa`
- Tiện ích mở rộng: `extension_purchased`
- ZBS: `change_template_status`, `change_template_quality`, `change_oa_daily_quota`, `user_feedback`, `user_click_response_button`, `event_journey_acknowledged`, `event_journey_time_out`

`user_send_gif`, `user_click_button` và `user_click_link` — từng được liệt kê ở đây trước bản 2.0.0 — không phải event của Zalo.

Listener tự trả lời `hub.challenge` (GET) của Zalo. Body tối đa 1MB. Listener **trả 200 ngay khi nhận** event rồi mới in ra, vì Zalo đòi 200 trong vòng 2 giây; quá hạn thì Zalo gửi lại sau 30 giây, 5, 15, 30 phút và 1 giờ, và cuối cùng tắt webhook, huỷ đăng ký app. Khi Zalo gửi lại một event (header `num_retry`), kết quả JSON có `_num_retry` và dòng in ra ghi rõ đó là lần gửi lại, để không xử lý nhầm thành event mới.

## Menu, Bài viết, Cửa hàng

```bash
zalo-agent oa menu '{"buttons":[...]}'                      # Cập nhật menu OA

zalo-agent oa article create '{"title":"..."}'               # Tạo bài viết (broadcast)
zalo-agent oa article list [--offset 0] [--limit 10]         # Danh sách bài viết
zalo-agent oa article detail <article-id>                    # Chi tiết bài viết

zalo-agent oa store product-create '{"name":"..."}'          # Tạo sản phẩm
zalo-agent oa store product-list [--offset 0] [--limit 10]   # Danh sách sản phẩm
zalo-agent oa store product-info <product-id>                # Chi tiết sản phẩm
zalo-agent oa store category-create '{"name":"..."}'         # Tạo danh mục
zalo-agent oa store category-list                            # Danh mục
zalo-agent oa store order-create '{"...":"..."}'             # Tạo đơn hàng
```

## Mã lỗi thường gặp

| Mã | Ý nghĩa | Cách xử lý |
|------|---------|-----|
| `-216` | Access token không hợp lệ / hết hạn | `zalo-agent oa refresh`, hoặc `oa login` lại |
| `-224` | Gói OA chưa đủ tier cho API này | Nâng cấp tại [zalo.cloud/oa/pricing](https://zalo.cloud/oa/pricing) — `oa whoami` cho biết gói hiện tại |
| `-14029` | App chưa được duyệt | Xác minh app tại [developers.zalo.me](https://developers.zalo.me) |

## Checklist tại developers.zalo.me

1. **Official Account → Callback URL**: `http://localhost:3456/callback` (hoặc `<callback-host>/callback` khi login từ VPS)
2. **Đăng ký sử dụng API → Official Account API**: bật ON
3. **Official Account → Chọn quyền**: tick đủ quyền cần dùng → Lưu
4. **Xác thực domain**: serve file verification hoặc meta tag (`oa listen --verify-domain <code>`)
5. **Webhook**: đặt URL HTTPS và bật các event cần nhận

## Cách expose webhook

| Cách | Lệnh |
|------|-------|
| **ngrok** | `oa init --tunnel ngrok` |
| **cloudflared** | `oa init --tunnel cloudflared` |
| **VPS riêng** | `oa init --webhook-url https://...` |
| **n8n** | Dùng `n8n-nodes-zalo-oa-integration` |

### Yêu cầu từ Zalo
- Domain phải được xác thực (Xác thực domain)
- Webhook URL phải HTTPS
- IP Việt Nam để nhận đầy đủ thông tin user
- Phải trả về 200 OK trong vòng 2 giây (`oa listen` tự trả ngay khi nhận event). Quá hạn thì Zalo gửi lại nhiều lần, và nếu vẫn lỗi thì tắt webhook, huỷ đăng ký app — khi đó phải đăng ký lại trong phần cài đặt app

## Credentials

Lưu tại `~/.zalo-agent/oa-credentials.json` (quyền 0600).

Quản lý nhiều OA với `--oa-id`:
```bash
zalo-agent oa login --app-id <ID1> --secret <K1> --oa-id shop1
zalo-agent oa login --app-id <ID2> --secret <K2> --oa-id shop2
zalo-agent oa whoami --oa-id shop1
```

## Bảo mật

- File credentials: chỉ owner đọc (0600)
- MAC: HMAC-SHA256 so sánh timing-safe
- Whitelist message type: `cs`, `transaction`, `promotion`
- Giới hạn body: 1MB
- OAuth callback: `127.0.0.1` (local) / `0.0.0.0` (VPS)
