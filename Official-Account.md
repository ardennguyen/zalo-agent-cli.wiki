# Official Account (OA)

Manage Zalo Official Account via official API v3.0 — **32 commands**. Completely independent from the personal account (zca-js): different auth, different credential directory, and no ban risk.

- Every `oa` command accepts `--oa-id <id>` (default `default`) for multi-OA, and `--json`.
- `oa` commands skip the unofficial-API disclaimer and don't auto-login the personal account.
- Credentials live in `~/.zalo-agent/oa-credentials.json` — note this is a **different** directory from the personal account's `~/.zalo-agent-cli/`.
- **No OA command is exposed as an [MCP tool](MCP-Server)** — AI agents must call the CLI, e.g. `zalo-agent --json oa msg text <uid> "…"`.

> **Note:** Some APIs require OA tier upgrade. See [zalo.cloud/oa/pricing](https://zalo.cloud/oa/pricing).

## Quick Start

### Interactive (human)

```bash
zalo-agent oa init
```

### Non-interactive (AI agent / CI)

```bash
zalo-agent oa init --app-id <ID> --secret <KEY> --skip-webhook
zalo-agent oa init --app-id <ID> --secret <KEY> --tunnel ngrok -p 3000
zalo-agent oa init --app-id <ID> --secret <KEY> --webhook-url https://server.com/webhook
```

### VPS (headless)

```bash
zalo-agent oa login --app-id <ID> --secret <KEY> --callback-host https://your-vps.com
```

---

## Auth Commands

| Command | Description |
|---------|-------------|
| `oa init` | Guided setup wizard (interactive + non-interactive) |
| `oa login --app-id <id> --secret <key> [-p port]` | OAuth login (opens browser). Callback server on `127.0.0.1:3456` by default; 2-minute timeout |
| `oa login ... --callback-host <url>` | OAuth from VPS (binds 0.0.0.0, prints the auth URL instead of opening a browser) |
| `oa refresh` | Refresh expired access token (~25h expiry) |
| `oa setup <token>` | Manually set access token |
| `oa whoami` | Show OA profile info: name, ID, description, follower count, and — when Zalo returns them — the OA type, package (with its valid-through date) and linked-ZCA flag |

### `oa init` flags

The wizard switches to non-interactive (agent) mode as soon as `--app-id` is present.

| Flag | Default | Description |
|------|---------|-------------|
| `--app-id <id>` / `--secret <key>` | — | App credentials; `--app-id` triggers non-interactive mode |
| `--oa-id <id>` | `default` | OA identifier for multi-OA |
| `--tunnel <type>` | `ngrok` (agent mode) | `ngrok` \| `cloudflared` \| `none` |
| `--webhook-url <url>` | — | Save an existing webhook URL instead of creating a tunnel |
| `--verify-code <code>` | — | Zalo domain verification code |
| `-p, --port <port>` | `3000` | Local webhook listener port |
| `--skip-webhook` | `false` | Skip webhook setup entirely |
| `--skip-login` | `false` | Skip OAuth (use an already-saved token) |

## Messaging

```bash
zalo-agent oa msg text <user-id> "Hello" [-m cs|transaction|promotion]
zalo-agent oa msg image <user-id> --image-url https://...
zalo-agent oa msg image <user-id> --image-id <attachment_id>
zalo-agent oa msg file <user-id> <file-id>
zalo-agent oa msg list <user-id> '[{"title":"A"},{"title":"B"}]'
zalo-agent oa msg status <message-id>
```

## Followers

```bash
zalo-agent oa follower list [--offset 0] [--count 50]
zalo-agent oa follower info <user-id>
zalo-agent oa follower update <user-id> '{"name":"..."}'
```

## Tags

```bash
zalo-agent oa tag list
zalo-agent oa tag assign <user-id> <tag-name>
zalo-agent oa tag remove <tag-name>
zalo-agent oa tag untag <user-id> <tag-name>
```

## Media Upload

```bash
zalo-agent oa upload image ./photo.jpg    # Returns attachment_id
zalo-agent oa upload file ./doc.pdf       # Returns file token
```

## Conversations

```bash
zalo-agent oa conv recent [--count 10]
zalo-agent oa conv history <user-id> [--count 10]
```

## Webhook Listener

```bash
zalo-agent oa listen -p 3000                        # Basic
zalo-agent oa listen -p 3000 -s <SECRET>            # With MAC verify
zalo-agent oa listen -e user_send_text,follow        # Filter events
zalo-agent oa listen --path /zalo                    # Change webhook path (default /webhook)
zalo-agent oa listen --verify-domain <CODE>          # Domain verification
zalo-agent --json oa listen | jq '.message.text'     # JSON pipe
```

| Flag | Default | Description |
|------|---------|-------------|
| `-p, --port <port>` | `3000` | Listen port |
| `-s, --secret <key>` | — | OA Secret Key for HMAC-SHA256 MAC verification (timing-safe). Warns if absent |
| `--no-verify` | `false` | Disable MAC verification even with a secret set (dev only) |
| `-e, --events <list>` | `all` | Comma-separated event filter. A name Zalo does not document is warned about at start, since that filter can never match |
| `--path <path>` | `/webhook` | Webhook URL path |
| `--verify-domain <code>` | — | Serve `/zalo_verifier<code>.html` for domain verification |

**Events** — every event Zalo documents:

- Follow and inbound: `follow`, `unfollow`, `user_send_text`, `user_send_image`, `user_send_file`, `user_send_audio`, `user_send_video`, `user_send_sticker`, `user_send_link`, `user_send_business_card`, `user_send_location`, `user_click_chatnow` (the OA's "chat now" button)
- Message lifecycle: `user_seen_message`, `user_received_message`, `user_reacted_message`, `oa_reacted_message`
- Outbound echo: `oa_send_text`, `oa_send_image`, `oa_send_file`, `oa_send_sticker`, `oa_send_gif`, `oa_send_list`
- Anonymous users: `anonymous_send_text`, `anonymous_send_image`, `anonymous_send_file`, `anonymous_send_sticker`, `oa_send_anonymous_text`
- User management: `update_user_info`, `user_submit_info`, `add_user_to_tag`, `remove_user_from_tag`, `remove_tag`, `user_withdraw`
- Widget: `widget_interaction_accepted`, `widget_failed_to_sync_user_external_id`
- GMF groups: `create_group`, `delete_group`, `update_group_info`, `add_group_admin`, `remove_group_admin`, `user_join_group`, `user_out_group`, `user_request_join_group`, `accept_request_join_group`, `reject_request_join_group`, `user_send_group_text`
- Voice call: `oa_send_consent`, `user_reply_consent`, `user_call_oa`
- Extension: `extension_purchased`
- ZBS: `change_template_status`, `change_template_quality`, `change_oa_daily_quota`, `user_feedback`, `user_click_response_button`, `event_journey_acknowledged`, `event_journey_time_out`

`user_send_gif`, `user_click_button` and `user_click_link`, listed here before 2.0.0, are not Zalo events.

Zalo's `hub.challenge` GET verification is answered automatically. Request bodies are capped at 1MB. The listener **answers 200 as soon as an event is accepted**, before printing it: Zalo wants the 200 within 2 seconds, redelivers at +30 s, +5, +15 and +30 min and +1 h, and in the end disables the webhook and unsubscribes the app. A redelivery carries Zalo's `num_retry` header; the event then has `_num_retry` in `--json` output and its printed line says it is a redelivery, so it is not processed as a new event.

## Menu, Articles, Store

```bash
zalo-agent oa menu '{"buttons":[...]}'                      # Update the OA chat menu

zalo-agent oa article create '{"title":"..."}'               # Create/broadcast an article
zalo-agent oa article list [--offset 0] [--limit 10]         # List articles
zalo-agent oa article detail <article-id>                    # Article details/status

zalo-agent oa store product-create '{"name":"..."}'          # Create a product
zalo-agent oa store product-list [--offset 0] [--limit 10]   # List products
zalo-agent oa store product-info <product-id>                # Product details
zalo-agent oa store category-create '{"name":"..."}'         # Create a category
zalo-agent oa store category-list                            # List categories
zalo-agent oa store order-create '{"...":"..."}'             # Create an order
```

## Common Errors

| Code | Meaning | Fix |
|------|---------|-----|
| `-216` | Invalid or expired access token | `zalo-agent oa refresh`, or `oa login` again |
| `-224` | OA tier too low for this API | Upgrade at [zalo.cloud/oa/pricing](https://zalo.cloud/oa/pricing) — `oa whoami` shows your current package |
| `-14029` | App not approved | Verify the app at [developers.zalo.me](https://developers.zalo.me) |

## Setup checklist at developers.zalo.me

1. **Official Account → Callback URL**: `http://localhost:3456/callback` (or `<callback-host>/callback` for VPS login)
2. **Đăng ký sử dụng API → Official Account API**: toggle ON
3. **Official Account → Chọn quyền**: tick the permissions you need → save
4. **Xác thực domain**: serve the verification file or meta tag (`oa listen --verify-domain <code>`)
5. **Webhook**: set the HTTPS URL and enable the events you want

## Webhook Setup Options

| Method | Command |
|--------|---------|
| **ngrok** | `oa init --tunnel ngrok` |
| **cloudflared** | `oa init --tunnel cloudflared` |
| **Own server** | `oa init --webhook-url https://...` |
| **n8n** | Use `n8n-nodes-zalo-oa-integration` |

## Credentials

Stored at `~/.zalo-agent/oa-credentials.json` (chmod 600).

Multi-OA with `--oa-id`:
```bash
zalo-agent oa login --app-id <ID1> --secret <K1> --oa-id shop1
zalo-agent oa whoami --oa-id shop1
```

## Security

- Credential file: owner-only (0600)
- MAC: HMAC-SHA256 timing-safe comparison
- Message type whitelist: `cs`, `transaction`, `promotion`
- Body size limit: 1MB
- OAuth callback: `127.0.0.1` (local) / `0.0.0.0` (VPS)
