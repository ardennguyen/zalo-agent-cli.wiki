# Official Account (OA) and ZBS

Manage a Zalo Official Account through Zalo's official APIs — **94 commands**: 70 `oa` commands (the OA OpenAPI v2.0/v3.0), 18 `zbs` commands (ZBS Template Message) and 6 `social` commands ([Social API](#social-api-social)). Zalo Bot (`bot …`, 15 commands, engine 3.7.0) has its own page: [Zalo Bot](Zalo-Bot). Completely independent from the personal account: different auth, different credential directory, and no ban risk. `zbs` uses the OA's login.

- Every `oa` and `zbs` command accepts `--oa-id <id>` (default `default`) for multi-OA, and `--json`. The exception is `oa listen`, which reads the `default` OA's saved app id (pass `--app-id` for another app).
- `oa`/`zbs` commands skip the unofficial-API disclaimer and don't auto-login the personal account.
- Credentials live in `~/.zalo-agent/oa-credentials.json` — note this is a **different** directory from the personal account's `~/.zalo-agent-cli/`.
- **Over MCP** the [`zalo_official`](MCP-Server) tool runs these commands by their CLI name, e.g. `{"command": "oa msg text", "args": ["<uid>", "…"]}`. The logins (`oa login`, `oa setup`, `oa init`, `social setup`, `social login`) and `oa listen` stay on the CLI.
- An expired token (`-216`/`-220`, ZBS `-124`) is refreshed once with the stored refresh token and the call retried once.

> **Note:** Some APIs need a verified OA or a paid OA package. See [zalo.cloud/oa/pricing](https://zalo.cloud/oa/pricing).

## Quick Start

### Interactive (human)

```bash
zalo-agent oa init
```

The wizard walks through: credentials → OAuth login → tunnel choice → webhook setup.

### Non-interactive (AI agent / CI)

```bash
zalo-agent oa init --app-id <ID> --secret <KEY> --skip-webhook
zalo-agent oa init --app-id <ID> --secret <KEY> --tunnel ngrok -p 3000 --oa-secret <OA_SECRET_KEY>
zalo-agent oa init --app-id <ID> --secret <KEY> --webhook-url https://server.com/webhook
```

### VPS (headless)

```bash
zalo-agent oa login --app-id <ID> --secret <KEY> --callback-host https://your-vps.com
# Copy the auth URL → open it in a local browser → the VPS receives the token
```

---

## Auth Commands

| Command | Description |
|---------|-------------|
| `oa init` | Guided setup wizard (interactive + non-interactive) |
| `oa login --app-id <id> --secret <key> [-p port]` | OAuth v4 login with PKCE (`code_challenge` + `state`). Opens the browser; callback server on `127.0.0.1:3456` by default; 2-minute timeout |
| `oa login ... --callback-host <url>` | OAuth from VPS (binds 0.0.0.0, prints the auth URL instead of opening a browser) |
| `oa refresh` | Refresh the access token (~25h). The refresh token is single use, so the refresh runs under a file lock and saves the new pair first |
| `oa setup <token>` | Manually set an access token (no refresh possible) |
| `oa whoami` | The OA's profile: name, ID, description, verification, type, category, followers, package (valid-through date), linked Zalo Cloud Account |

### `oa init` flags

The wizard switches to non-interactive (agent) mode as soon as `--app-id` is present.

| Flag | Default | Description |
|------|---------|-------------|
| `--app-id <id>` / `--secret <key>` | — | App credentials; `--app-id` triggers non-interactive mode |
| `--oa-id <id>` | `default` | OA identifier for multi-OA |
| `--tunnel <type>` | `ngrok` (agent mode) | `ngrok` \| `cloudflared` \| `none` |
| `--webhook-url <url>` | — | Save an existing webhook URL instead of creating a tunnel |
| `--verify-file <path>` | — | Domain verification: the HTML file downloaded from Zalo, served unchanged by the wizard's listener |
| `--verify-meta <tag>` | — | Domain verification: the `<meta …>` tag Zalo shows, pasted whole |
| `--oa-secret <key>` | — | OA Secret Key (the app's Webhook settings): the wizard's listener checks each event's signature |
| `-p, --port <port>` | `3000` | Local webhook listener port |
| `--skip-webhook` | `false` | Skip webhook setup entirely |
| `--skip-login` | `false` | Skip OAuth (use an already-saved token) |

## Messaging

`oa msg` sends consultation (CS) messages only. Zalo stopped transaction and promotion messages on the OA API on 01/03/2026: they are ZBS template messages now ([below](#zbs-template-message)).

```bash
zalo-agent oa msg text <user-id> "Hello" [--quote <message-id>]
zalo-agent oa msg image <user-id> --url https://... [--caption "..."]
zalo-agent oa msg image <user-id> --attachment-id <id>          # or --file ./photo.jpg (uploaded first)
zalo-agent oa msg gif <user-id> --file ./anim.gif --width 320 --height 240
zalo-agent oa msg file <user-id> --token <token>                # or --file ./doc.pdf
zalo-agent oa msg sticker <user-id> <sticker-id>
zalo-agent oa msg request-info <user-id> --title "..." --subtitle "..." --image-url https://...
zalo-agent oa msg react <user-id> <message-id> like             # heart, remove, or the documented codes
zalo-agent oa msg anonymous <anonymous-id> --conversation <id> --text "..."
zalo-agent oa msg user-quota <user-id>
zalo-agent oa quota [--owner OA|APP] [--product cs|transaction] [--type sub_quota|purchase_quota|reward_quota]
```

Text and captions are at most 2000 characters; images jpg/png ≤ 1 MB; GIFs and files ≤ 5 MB.

## Media Upload

```bash
zalo-agent oa upload image ./photo.jpg    # attachment_id
zalo-agent oa upload file ./doc.pdf       # token (PDF/DOC/DOCX/CSV)
zalo-agent oa upload gif ./anim.gif       # attachment_id
```

Zalo keeps uploads 7 days and allows 5000 upload requests a month.

## Conversations

```bash
zalo-agent oa conv recent [--offset 0] [--count 10] [--all] [--max <n>]
zalo-agent oa conv history <user-id> [--offset 0] [--count 10] [--all] [--max <n>]
```

`--count` is 1–10 messages a request; `--all` walks every page from `--offset`, and `--max` stops it after that many messages.

## Users, Fields, Tags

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

`follower list` returns user ids, 50 a page, at most 10,000 users. `follower update` sets the `shared_info` fields with named flags (`--name`, `--phone`, `--address`, `--city-id`, `--district-id`, `--dob`) plus the alias and external id.

## Ads Forms and Purchases

```bash
zalo-agent oa form get <form-id> --from 2026-11-01 --to 2026-11-13
zalo-agent oa purchase create-order --product-id <id>             # price + one-time token, nothing charged
zalo-agent oa purchase confirm-order <order-id> <token> --yes     # pays, within 5 minutes
```

## Articles

```bash
zalo-agent oa article create @article.json          # waits for the article id (--no-wait: the token)
zalo-agent oa article verify <token>
zalo-agent oa article update <article-id> @article.json
zalo-agent oa article list [--type normal|video] [--all]
zalo-agent oa article detail <article-id>
zalo-agent oa article remove <article-id> --yes
zalo-agent oa article video-upload ./clip.mp4 --wait
zalo-agent oa article video-status <token>
```

## Group Chats (GMF) and Voice Calls

```bash
zalo-agent oa group quota
zalo-agent oa group create "Support" --asset-id <id> --members <user-id>,<user-id>
zalo-agent oa group send <group-id> "Hello"
zalo-agent oa group members <group-id> --all
zalo-agent oa group remove-members <group-id> <user-ids> --yes
zalo-agent oa group delete <group-id> --yes

zalo-agent oa call consent-request 0901234567 --reason 101 --yes   # charged per request
zalo-agent oa call consent-check 0901234567
zalo-agent oa call outbound <user-id> --agent <agent-id>
zalo-agent oa call inbound
zalo-agent oa call mcc-info
```

`oa group` also has `info`, `update`, `avatar`, `update-asset`, `invite`, `pending`, `accept`, `reject`, `add-admins`, `remove-admins`, `list`, `recent` and `history`. Group chats need a verified OA on the Advanced or Premium package.

## ZBS Template Message

```bash
zalo-agent zbs template list [--status enable] [--all]
zalo-agent zbs template detail <template-id>
zalo-agent zbs template sample <template-id>
zalo-agent zbs template create template.json        # checked against Zalo's template rules first
zalo-agent zbs template update <template-id> template.json
zalo-agent zbs template rating <template-id> --from 2026-11-01
zalo-agent zbs template quick-reply <template-id>
zalo-agent zbs upload-image ./logo.png --kind logo

zalo-agent zbs send 0901234567 <template-id> '{"customer_name":"A"}'
zalo-agent zbs send 84901234567 <template-id> data.json --hash-phone
zalo-agent zbs send 0901234567 <template-id> data.json --dev       # test send to the OA's admins
zalo-agent zbs send 0901234567 <template-id> data.json --rsa       # encrypted with the OA's RSA key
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

Each area needs a permission the OA grants the app: templates and `upload-image` need *manage message templates* (create, update and uploads also *asset management*); sends by phone number, RSA keys, journeys, status, quota and quality need *send messages by phone number*; `zbs uid` needs the OA *send messages* permission.

## Guarded Commands

`oa follower delete-info`, `oa userfield delete`, `oa tag remove`, `oa purchase confirm-order`, `oa call consent-request` (each request is charged), `oa article remove`, `oa group remove-members` and `oa group delete` send nothing without `-y, --yes` (exit 2); `--dry-run` says what would happen. A JSON argument or option (`--data`, `<json>`, an article, a template, `template_data`) is inline JSON (starting with `{` or `[`), `@file`, or the path of a JSON file.

## Webhook Listener

```bash
zalo-agent oa listen -p 3000 -s <OA_SECRET_KEY>     # Signatures checked
ZALO_OA_SECRET=<OA_SECRET_KEY> zalo-agent oa listen -p 3000 # The same, the key kept out of the process list
zalo-agent oa listen -e user_send_text,follow        # Filter events
zalo-agent oa listen --path /zalo                    # Change webhook path (default /webhook)
zalo-agent oa listen --verify-file zalo_verifierXXXX.html   # Domain verification: the file Zalo gives
zalo-agent oa listen --verify-meta '<meta …>'              # …or the tag Zalo shows
zalo-agent --json oa listen | jq '.message.text'     # JSON pipe
```

| Flag | Default | Description |
|------|---------|-------------|
| `-p, --port <port>` | `3000` | Listen port |
| `-s, --secret <key>` | — | OA Secret Key (the app's Webhook settings) for the `X-ZEvent-Signature` check. Warns if absent |
| `--no-verify` | `false` | Skip the signature check even with a secret set (dev only) |
| `-e, --events <list>` | `all` | Comma-separated event filter. A name Zalo does not document is warned about at start, since that filter can never match |
| `--path <path>` | `/webhook` | Webhook URL path |
| `--app-id <id>` | saved app id | Zalo App ID, to check events whose body has no `app_id` (`extension_purchased`, `change_template_quality`, `change_oa_daily_quota`) |
| `--verify-file <path>` | — | Domain verification: the HTML file downloaded from Zalo's "Xác thực domain" page, served unchanged at its own name |
| `--verify-meta <tag>` | — | Domain verification: the `<meta …>` tag Zalo shows, pasted whole, served in the home page's head |

**Signature** — as Zalo's OA webhook docs give it: `X-ZEvent-Signature: mac=sha256(app_id + body + timestamp + OA secret key)`, a plain SHA-256 (hex) over the body's `app_id`, the raw body, the body's `timestamp` and the OA secret key — not an HMAC. A bad or missing signature is answered 401.

**Events** — every event in Zalo's OA and ZBS docs:

- Follow and inbound: `follow`, `unfollow`, `user_send_text`, `user_send_image`, `user_send_file`, `user_send_audio`, `user_send_video`, `user_send_sticker`, `user_send_link`, `user_send_business_card`, `user_send_location`, `user_click_chatnow` (the OA's "chat now" button)
- Message lifecycle: `user_seen_message`, `user_received_message`, `user_reacted_message`, `oa_reacted_message`
- Outbound echo: `oa_send_text`, `oa_send_image`, `oa_send_file`, `oa_send_sticker`, `oa_send_gif`, `oa_send_list`
- Anonymous users: `anonymous_send_text`, `anonymous_send_image`, `anonymous_send_file`, `anonymous_send_sticker`, `oa_send_anonymous_text`, `oa_send_anonymous_image`, `oa_send_anonymous_file`, `oa_send_anonymous_sticker`
- User management: `update_user_info`, `user_submit_info`, `add_user_to_tag`, `remove_user_from_tag`, `remove_tag`, `user_withdraw`
- Widget: `widget_interaction_accepted`, `widget_failed_to_sync_user_external_id`
- GMF group management: `create_group`, `delete_group`, `update_group_info`, `add_group_admin`, `remove_group_admin`, `user_join_group`, `user_out_group`, `user_request_join_group`, `accept_request_join_group`, `reject_request_join_group`
- GMF group messages: `user_send_group_text`, `user_send_group_image`, `user_send_group_link`, `user_send_group_audio`, `user_send_group_video`, `user_send_group_business_card`, `user_send_group_sticker`, `user_send_group_gif`, `user_send_group_file`, and the `oa_send_group_*` echoes (`text`, `image`, `link`, `audio`, `location`, `video`, `business_card`, `sticker`, `gif`, `file`)
- Voice call: `oa_send_consent`, `user_reply_consent`, `user_call_oa`, `oa_call_user`
- Extension: `extension_purchased`
- ZBS: `change_template_status`, `change_template_quality`, `change_oa_daily_quota`, `user_feedback`, `user_click_response_button`, `event_journey_acknowledged`, `event_journey_time_out`

`follow`/`unfollow` name the user by `follower.id`. Request bodies are capped at 1 MB. The listener **answers 200 as soon as an event is accepted**, before printing it: Zalo wants the 200 within 2 seconds, redelivers at +30 s, +5, +15 and +30 min and +1 h, and in the end disables the webhook and unsubscribes the app. A redelivery carries Zalo's `num_retry` header; the event then has `_num_retry` in `--json` output and its printed line says it is a redelivery, so it is not processed as a new event. A GET with `?hub.challenge=<x>` is echoed back — the listener's own convenience for tools that probe webhooks that way, not part of Zalo's webhook.

## Removed in 3.0.0

| Removed | Use instead |
|---|---|
| `oa store …` (Zalo Shop is not in Zalo's current OA docs) | — |
| `oa menu` (no documented API; set the menu in the OA's management page) | — |
| `oa msg list` (the list template exists only on the shut-down v2 message API) | `oa msg text`, `oa msg image`, … |
| `oa msg status` | `zbs status` |
| `-m transaction` / `-m promotion` (stopped by Zalo on 01/03/2026) | `zbs send` / `zbs uid` |

## Common Errors

A Zalo error prints `OA API error <code>: <Zalo's message> (<meaning>). <What to do>` (`ZBS API error <code>: …` for a ZBS endpoint) and the command exits 1.

| Code | Meaning | Fix |
|------|---------|-----|
| `-216` / `-220` | Invalid / expired access token | Refreshed automatically once; else `zalo-agent oa refresh`, or `oa login` again |
| `-32` | Rate limit reached | Retry in the next minute |
| `-221` | The OA must be verified for this feature | Verify the OA |
| `-223` | The OA has not granted the app this API | Grant the permission in the app's OA settings |
| `-224` | The OA's package does not include this feature | Upgrade at [zalo.cloud/oa/pricing](https://zalo.cloud/oa/pricing) — `oa whoami` shows your current package |
| `-230` | The user has not interacted with the OA in the past 7 days | See Zalo's OA messaging policy |
| `-135` (ZBS) | The OA may not send by phone number | Verify the OA / use a paid plan |
| `-144` (ZBS) | The daily quota for phone-number messages is used up | `zbs quota` |
| `http_<status>` | The endpoint answered a non-2xx status or a non-JSON body | — |

## Setup checklist at developers.zalo.me

1. **Official Account → Callback URL**: `http://localhost:3456/callback` (or `<callback-host>/callback` for VPS login)
2. **Đăng ký sử dụng API → Official Account API**: toggle ON
3. **Official Account → Chọn quyền**: tick the permissions you need (including the ZBS groups for `zbs`) → save
4. **Xác thực domain**: add the DNS TXT record, or serve what Zalo gives (`oa listen --verify-file <file>` or `--verify-meta '<meta …>'`)
5. **Webhook**: set the HTTPS URL, enable the events you want, and copy the OA Secret Key for `oa listen -s`

## Webhook Setup Options

| Method | Command |
|--------|---------|
| **ngrok** | `oa init --tunnel ngrok` |
| **cloudflared** | `oa init --tunnel cloudflared` |
| **Own server** | `oa init --webhook-url https://...` |
| **n8n** | Use `n8n-nodes-zalo-oa-integration` |

### Zalo's requirements
- The domain must be verified (Xác thực domain)
- The webhook URL must be HTTPS
- A Vietnam IP to receive full user information
- Answer 200 OK within 2 seconds (`oa listen` answers as soon as it accepts an event). Otherwise Zalo redelivers several times, and if it keeps failing disables the webhook and unsubscribes the app — it must then be registered again in the app's settings

## Social API (`social`)

A Zalo user logs in to **your app** and the app reads that user's app-scoped ID, name and avatar (Zalo's Social API: OAuth v4 with PKCE and `state`, then `graph.zalo.me`). Independent from the personal account and from the OA: its own app login per `--profile` (default `default`) in `~/.zalo-agent/social-credentials.json` (0600). The app's callback URL (developers.zalo.me → the app → Đăng nhập → Web) must be `http://localhost:<port>/callback` or `<callback-host>/callback`. Every call carries `appsecret_proof`. The access token lasts 1 hour and renews itself (once, on error 452, serialized); the login lasts at most 30 days, because a refreshed token keeps what was left of the one it replaced. A Zalo error prints `Social API error <code>: <message> (<meaning from the Social docs' table>)`; `-501` means the call came from an IP outside Vietnam. Not an MCP tool.

```bash
zalo-agent social setup --app-id <app-id> --secret <app-secret>
zalo-agent social login --dpop          # opens the browser; waits on http://localhost:3457/callback
zalo-agent social me --picture large
zalo-agent social status
```

| Command | Description |
|---------|-------------|
| `setup --app-id <id> --secret <key> [--profile <name>]` | Save the app's ID and secret key. |
| `login [--app-id <id>] [--secret <key>] [-p, --port <port>] [--callback-host <host>] [--dpop] [--profile <name>]` | Open Zalo's permission page (`oauth.zaloapp.com/v4/permission`, PKCE and `state`), wait for the callback on 127.0.0.1 (0.0.0.0 with `--callback-host`), check `state`, exchange the code with the verifier, save the tokens, then show the user. Port default 3457. `--dpop` binds the tokens to a new P-256 key pair (DPoP, ES256): every later call and refresh carries a proof signed with it, so a stolen token is useless on its own. |
| `refresh [--profile <name>]` | Renew the access token now (the refresh token is single use; serialized under a lock). Refused, with nothing sent, once the 30-day login ended. |
| `me [--fields <list>] [--picture small\|normal\|large] [--profile <name>]` | `GET graph.zalo.me/v2.0/me`: `id` (this app's ID for the user, not usable by other apps), `name`, `picture` (smallest unless `--picture`), and `is_sensitive` when asked (a user the law requires special handling for). Other fields are refused before any request. |
| `status [--profile <name>]` | Whether a user is logged in, when the access token and the login end, DPoP on or off. Never shows a token. |
| `logout [--profile <name>]` | Forget the user's tokens and DPoP key on this machine; the app's ID and secret stay. |

## Credentials

Stored at `~/.zalo-agent/oa-credentials.json` (chmod 600; `--oa-dir <dir>` or `ZALO_OA_DIR` moves it). `oa` and `zbs` read the same file: `appId`, `secretKey`, `accessToken`, `refreshToken`, `expiresIn`, `expiresAt`.

> **Not sealed.** The at-rest encryption engine 3.0 brought to the personal account's files (see [Security](Security)) does not cover `oa-credentials.json`, which holds the app secret and tokens. Keep the OA directory on an encrypted disk, readable by the service account only. `--secret` on a command line is visible to other users in the process list: run `oa init` / `oa login` from an interactive shell, not from a shared script.

Multi-OA with `--oa-id`:
```bash
zalo-agent oa login --app-id <ID1> --secret <K1> --oa-id shop1
zalo-agent oa login --app-id <ID2> --secret <K2> --oa-id shop2
zalo-agent oa whoami --oa-id shop1
zalo-agent zbs quota --oa-id shop2
```

## Security

- Credential file: owner-only (0600), not encrypted by the engine
- Access token in the `access_token` header, never the URL
- Webhook signature: `sha256(app_id + body + timestamp + OA secret key)`, compared in constant time
- Destructive and paying commands need `--yes`
- Body size limit: 1 MB
- OAuth: PKCE with `state`; callback on `127.0.0.1` (local) / `0.0.0.0` (VPS)
