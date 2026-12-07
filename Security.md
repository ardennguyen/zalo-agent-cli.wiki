# Security

Since engine 3.0.0 every file that holds a secret or message content is **encrypted on disk**: the saved login, the message database, the webhook outbox and downloaded media. This page says what is encrypted, how the keys are kept, which key provider to use where, how media, hidden chats and approvals stay away from the agent, how to back up and move an install, and what to do after a leak. The commands are on [Accounts](Accounts#encryption-at-rest-account-security-engine-300) (`account security …`) and [Database](Database) (`db …`); running a server is [VPS Setup](VPS-Setup).

> [!WARNING]
> **Upgrading from 2.5.x: back up first, the change is one-way.** Stop every 2.x process that uses the same home (a `zalo-mcp` service, a scheduled `sync-media`, a bot that reads `zalo.db`) and **copy the whole `~/.zalo-agent-cli` folder** before the first 3.0 command runs. That command seals the saved login and encrypts each account's `zalo.db` in place; no plaintext copy is kept and there is no way back to plaintext, so the copy you made is the only way to go back to 2.x. Never run 2.x and 3.0 against one home, even read-only; give a test install its own `--config-dir`. A 2.x process started afterwards fails at login (sealed credentials) and at the database (`file is not a database`). On a Linux server without a desktop keyring, set a key provider **before** upgrading (see [Choosing a key provider](#choosing-a-key-provider)).

## At a glance

- **Sealed at rest** (engine 3.0.0): the saved login, the device identity, phone-restore sessions, voice transcripts, the message database (`zalo.db`, SQLCipher), the webhook outbox, downloaded media, the runtime policy files and the confirmation password hash. One keyring per account, wrapped by a key provider of the machine. A copied file is useless on another machine or under another user.
- **Fail closed:** no provider, a wrong key or an edited file stops the command with a message; nothing falls back to plaintext.
- **Tamper evidence:** every cached message row carries a MAC; `db verify` checks them all.
- **Media never leaves decrypted on its own:** `zalo_view_media` / `msg media` hand it out inline, as a short-lived link or as a short-lived private copy.
- **The PIN and approvals never pass through the agent:** the hidden-chat PIN and a `confirmMode: "human"` approval are typed on a one-time page of the server.
- **Admin is separate:** the runtime-policy admin API takes its own credential; the agent's token is always refused there.
- **The HTTP server needs a token** in practice: started without one it warns and serves anyone who reaches the port. Give the token through `ZALO_MCP_AUTH_TOKEN` or an env file, never on a command line where `ps` shows it.

## What is sealed (engine 3.0.0)

| File | Holds | Key |
|---|---|---|
| `credentials/cred_<ownId>.json` | the saved login: cookie, imei, user agent (full account takeover if read) | boot |
| `accounts/<ownId>/trusted-device.json` | the private key and linking secret of the device this CLI became at the official QR login | boot |
| `accounts/<ownId>/sync/open-sessions.json` | the phone's session ids of a history restore | data |
| `accounts/<ownId>/voice-text.json` | the text of transcribed voice messages | data |
| `accounts/<ownId>/hidden-threads.json`, `approver-secret.json` | the ids of hidden chats (no PIN); the confirmation password's salted scrypt hash | boot |
| `accounts/<ownId>/policy.json`, `users/<userId>.json`, `tenants/<tenantId>.json` | the [runtime policy](Policy-&-Quotas) | boot |
| `accounts/<ownId>/zalo.db` (+ `-wal`) | messages, conversations, contacts, the search index | SQLCipher v4, a subkey of the data key |
| `accounts/<ownId>/webhook-outbox.db` | webhook events waiting for, or refused by, the receiver (message content) | SQLCipher v4, its own subkey |
| `accounts/<ownId>/media/…` (and `--media-dir`, `ZALO_MEDIA_DIR`, `media.downloadDir`), `_conversations.json` | downloaded photos, voice, video, files | per-file key wrapped under the media subkey |

- **Small files** are a sealed container (AES-256-GCM, the header authenticated with the ciphertext), so an edited byte, or a file copied over another account's or another kind of file, does not open.
- **The message database** is SQLCipher v4 (AES-256 with an HMAC per page) with `secure_delete` on, so a deleted row is overwritten. `sqlite3`, `better-sqlite3`, DB Browser for SQLite and any bot that opened the file directly now get `file is not a database`: read through the MCP tools, `msg history` / `msg search --json`, or [`db query`](Database). Temporary tables and sorts stay in memory, so no decrypted page reaches a temporary file.
- **Downloaded media** is a chunked AES-256-GCM container (64 KiB chunks under a random per-file key, the header bound into every chunk). File names do not change, any byte range reads without decrypting the rest, and a media root outside the account folder becomes unreadable once the account is removed (crypto-shred). OS viewers and scripts can no longer open these files: use `zalo_view_media` or `msg media`.
- **Not sealed:** `daemon.log` (at `debug` it holds message text: keep `info`), `mcp-config.json` and the fleet's `accounts/<ownId>.env` (operator configuration: keep secrets in systemd credentials or a secret manager), `daemon-channel.json` (a loopback token regenerated at each start, 0600), counters and times (`kicked.json`, `hidden-pin-lockout.json`, …), and the Official Account's `~/.zalo-agent/oa-credentials.json` (a separate API, 0600).

### Tamper evidence: the row MAC

Every cached message row carries an HMAC (16 bytes) of its id, conversation, sender, time, type, text, raw data and status, keyed with the account's `row-mac` key, which is never exported, and kept by SQL triggers for every writer. Someone who holds the database key (a restored backup, a SQLCipher tool) can read the rows but cannot add or change a message without it showing.

- The actions that act on one cached message (quote, forward, delete, recall, react, pin, `msg media` / `zalo_view_media`) refuse a row that fails: `failed its integrity check`. `"rowMac": {"verifyOnRead": "off"}` in `storage.json` turns that check off (default `actions`).
- `zalo-agent db verify` checks every row (about 7 s for 400,000 messages) and exits 1 on any finding. Bulk reads (history, search) are not checked.
- Rows cached before 3.0.0 are given their MACs once, by the first command that opens the cache (about 50,000 rows a second). About 20 µs more per message written.

## How the keys are arranged

```
key provider (DPAPI / keychain / Secret Service / systemd-creds / KMS / passphrase / env)
  └─ master key                       accounts/<ownId>/keyring.json
       ├─ boot key                    what a login needs: the saved login, the device identity
       └─ data key                    everything else (database, outbox, media, row-mac subkeys)
            └─ dkey layer (optional)  also wrapped under a key derived from the login's dkey
```

- **One keyring per account**, in the account's folder. `account remove` and `logout --purge` delete it, so any sealed copy left in a backup or disk image becomes noise.
- **Keys are only stored wrapped.** `account security status` shows key ids and dates, never key material.
- **Cost:** the provider runs once per process per account (a DPAPI unwrap is about 0.4 s); later files are microseconds. A daemon pays it once at start.

## Choosing a key provider

The default is chosen by platform. Change it in `<config-dir>/storage.json` (or `ZALO_STORAGE_PROVIDER`), then run `account security provider <name>` to move existing keyrings. Ready-made `storage.json` files are in the engine's [`docs/config-samples/storage/`](https://github.com/ardennguyen/zalo-agent-cli/tree/main/docs/config-samples/storage) (`windows.json`, `windows-service.json`, `macos.json`, `linux-server.json`, `linux-vps-passphrase.json`, `saas-kms.json`).

| Where | Provider | Notes |
|---|---|---|
| Windows desktop | `dpapi` (default, CurrentUser) | Bound to the Windows user and machine |
| Windows service | `dpapi`, CurrentUser, under a dedicated service account | Log in (or run `account security provider dpapi`) **as that account**, or the service cannot open what another user sealed. `--scope LocalMachine` only when several identities must share the files |
| macOS | `keychain` (default) | A random key in the login keychain; it may ask to allow access the first time |
| Linux desktop | `secret-service` (default when a session bus and `secret-tool` exist) | GNOME Keyring / KWallet |
| **Linux VPS (recommended)** | `passphrase` | scrypt from a passphrase. systemd hands it over: `fleet generate --provider passphrase` writes a `credentials.conf` drop-in with `LoadCredentialEncrypted=zalo-storage-passphrase:/etc/zalo-mcp/storage-passphrase.cred`, and the provider reads it from `$CREDENTIALS_DIRECTORY` with no setting. Works for `User=zalo` on systemd 250+. **Portable:** keep the passphrase in a password manager and a backup opens on a new machine. See [VPS Setup](VPS-Setup) |
| Linux server as root, or systemd 256+ | `systemd-creds` | Host key and/or TPM2 (`"systemdCreds": {"withKey": "tpm2"}`). Under `User=<svc>` on systemd 255 (Ubuntu 24.04) it cannot work (only root can use the host key); needs `"user": true` and systemd 256. Bound to the machine |
| Cloud, SaaS | `kms` | AWS KMS, Google Cloud KMS, Azure Key Vault, HashiCorp Vault transit, through the machine's identity. Install the SDK next to the CLI (`@aws-sdk/client-kms`, `@google-cloud/kms`, or `@azure/identity @azure/keyvault-keys`; Vault needs none). A key per tenant; disabling the key is a crypto-shred. See [Known limits](#known-limits) |
| Anything else | `env` | The key (32 random bytes, base64) in `ZALO_STORAGE_KEY`. Only when set explicitly, and every start warns: it is as safe as the environment that holds it |

A Linux server with no desktop keyring and no configured provider **refuses** and names these options: nothing is ever kept in plaintext as a fallback.

`storage.json` (no secret in it):

```json
{
  "provider": "kms",
  "kms": { "backend": "aws", "key": "arn:aws:kms:<region>:<account>:key/<id>", "region": "<region>" },
  "dkeyLayer": false,
  "rowMac": { "verifyOnRead": "actions" },
  "accounts": { "<ownId>": { "dkeyLayer": true, "kms": { "key": "arn:aws:kms:<region>:<account>:key/<tenant-key>" } } }
}
```

- **A key per tenant:** a provider section under `accounts.<ownId>` is that account's own setting. It beats the top level and the environment, and every process reads it (the daemon, `za`, the purge and backup units). `account security provider kms <ownId> --key <id>` writes it there and leaves the default alone. A keyring also records the KMS key that wraps it and is always opened with that key, so changing the default never locks an account out.
- **Environment variables** (they beat the file's top level; an `accounts.<ownId>` section beats them): `ZALO_STORAGE_PROVIDER`, `ZALO_STORAGE_DKEY_LAYER` (`1`/`0`), `ZALO_DPAPI_SCOPE`, `ZALO_SYSTEMD_CREDS_WITH_KEY`, `ZALO_KMS_BACKEND`, `ZALO_KMS_KEY`, `ZALO_STORAGE_PASSPHRASE_FILE`, `ZALO_STORAGE_KEY` (env provider only); for Vault `VAULT_ADDR`, `VAULT_TOKEN` (or `"kms": {"tokenFile": …}`), `VAULT_NAMESPACE`.

### The dkey layer (optional, off by default)

With `"dkeyLayer": true` (or `ZALO_STORAGE_DKEY_LAYER=1`) the account's data key is also wrapped under a key derived from the `dkey` Zalo returns at each login (as Zalo's own apps protect their databases). A copied disk, even with the provider's secret, then reads nothing without a live login to Zalo. The price: local data opens only after a login, so a one-shot command that reads the cache logs in first, and says the data is locked when Zalo cannot be reached. The saved login and the device identity stay under the boot key (they must open before the login). The dkey is an account constant held by Zalo: signing a device out does not change it. The setting applies at the next login or `account security migrate`.

## Upgrading from 2.5.x: what happens to your files

- **Saved files:** the first 3.0 command that reads a plaintext file seals it (sealed copy written, read back and checked, then renamed over the plaintext); every login seals the rest of its account.
- **The message database:** the first 3.0 command that opens the cache encrypts a 2.x `zalo.db` in place, once: a copy is encrypted and verified (integrity check, every table's row count), swapped in, and only then is the plaintext overwritten and removed. About 1 s per 20 MB, needs free disk of about 1.1× the database, and refuses while another process holds the account (`daemon.lock`) or, on Windows, has the file open. A crash part way is finished or undone at the next open.
- **The webhook outbox:** an empty one is recreated encrypted; one with a backlog is copied, encrypted and verified, so no queued event is lost.
- **Media:** each 2.x file is sealed in place on its first read, by `account security migrate`, or by a running `listen` / `mcp start` in the background (in small batches that hand the event loop back, so the socket is never stalled). About 40 MB/s. In a media root shared by several accounts, only the files this account's messages point at are sealed under its key.
- **No way back:** 2.x cannot read the result. The only way back is the copy you made before upgrading (see the warning at the top).
- To do it all ahead of time, or for accounts you do not use: `zalo-agent account security migrate --all`. `account security status` shows what is left.

## The `account security` commands

| Command | What it does |
|---|---|
| `account security status [ownerId] [--all]` | Provider, dkey layer, keyring version and dates, each secret file as `sealed` / `plaintext` / `absent` / `damaged`, the database and outbox as `encrypted` / `plaintext` / `locked` / `unreadable` / `absent`, media counts (`sealed`, `plaintext`, `unreadable`, `staleKey`). Never key material |
| `account security migrate [ownerId] [--all]` | Seal everything still plaintext, encrypt the database and outbox, seal the media, apply the dkey setting. Idempotent |
| `account security rekey [ownerId]` | New keys; every file re-sealed, database and outbox re-encrypted in place, each media file's key re-wrapped (media is never re-encrypted), row MACs carried over. Old keys are kept as `retired` until all is done: an interrupted rekey is finished by running it again |
| `account security provider <name> [ownerId] [--scope …] [--backend …] [--key <id>] [--with-key …] [--passphrase-file <path>]` | Re-wrap the keys for another provider and make it the default; with a named account its options (a tenant's `--key`) are kept for that account only |

All but `status` refuse while a `listen` / `mcp start` daemon holds the account. Details on [Accounts](Accounts#encryption-at-rest-account-security-engine-300).

## Media delivery and media links (engine 3.0.0)

Reading media back never decrypts the cache in place. `zalo_view_media` and `msg media <msgId>` deliver a file one of three ways (`media.deliver` per kind, or the call's `deliver`):

| Delivery | What happens | Default for |
|---|---|---|
| `inline` | The bytes go into the reply (MCP image or audio content; base64 under `msg media --deliver inline --json`), nothing on disk. Up to `media.inlineMaxBytes` (5 MB) | photos, GIFs, doodles, stickers, voice |
| `link` | `/zalo/media/<token>` on the server's port (or a `127.0.0.1` listener under stdio), decrypted a byte range at a time as it is sent; video seek works | video, files |
| `tempfile` | A decrypted copy in a private folder (`<config-dir>/tmp/media/`, 0700/0600), deleted after `media.tempfileTtl` (10 min), on exit or by a sweep; only for a caller on the same machine | — |

`media.allowDeliver` limits what a call may ask for (a CRM can forbid `tempfile`, which is plaintext on disk for those minutes). A hidden chat's media is refused.

**Who may fetch a link** (`media.linkAuth`, `ZALO_MCP_MEDIA_LINK_AUTH[_<ownId>]`):

- `bearer`: the request must also carry this server's `Authorization` (the agent's token or an OAuth token).
- `capability`: the link alone, served to at most **3 client addresses for 15 minutes** off this machine (`media.capability.maxClients` / `.ttl`).
- `auto` (default): `bearer` when `publicUrl` is another host, else `capability`.

Every link lives 10 minutes (`media.linkTtl`), is held in memory only, and **ends on logout or kick, when its chat is hidden, on a rekey, on a link-policy change and on restart** (`410 Gone`). 60 requests a minute and 10 unknown tokens a minute per client address, then `429` (`media.linkRateLimit`). Answers carry `no-store`, `nosniff`, `no-referrer` and a `default-src 'none'; sandbox` CSP; a type off the media allow-list downloads as an attachment. The access log masks the token. Behind a reverse proxy, set `trustedProxies` (`ZALO_MCP_TRUSTED_PROXIES`) so the per-client limits see real clients, and do not compress `/zalo/media/` at the proxy.

## Hidden chats and the PIN (engine 3.0.0)

- A hidden conversation is left out of every list, search, history, `listen` output, webhook and MCP buffer, and out of `db query` / `db export`, unless it is unlocked. The MCP server follows `hiddenChats` (`exclude` default, `contentless`, `include`).
- **The PIN never reaches the agent or the logs.** The CLI asks for it at a prompt that does not echo (or reads `--pin-stdin`; never an argument: `conv hidden-pin 1234` is refused). The MCP server hands out a one-time **secure input page** (`/zalo/secure/<token>`, built from `publicUrl`) where the owner types it, and the call is repeated with its `ticket`; a client that declares URL-mode elicitation is sent the page directly.
- The PIN is checked in memory against Zalo's hash and never stored. **6 wrong PINs start a growing back-off** (`hidden-pin-lockout.json`, counts and times only).
- `allowPinArgument` (`ZALO_MCP_ALLOW_PIN_ARGUMENT`, default `false`) lets a tool take the PIN as an input: only for a non-AI client, since inputs land in the client's logs and the model's context.
- `conv hidden-pin-reset` deletes every hidden conversation's history, as Zalo does on the device that asks (guarded).

## Approvals that the agent cannot give itself (engine 3.0.0)

With `confirmMode: "human"` a guarded action is approved by a person, never by the caller's `confirm: true`:

- Under stdio with form elicitation the client asks the user; otherwise (and always over HTTP) the reply carries a one-time **approve page** (`secureUrl`, `ticketExpiresAt` 5 minutes, `retryWith.ticket`). Once approved, the same call with `ticket` goes ahead, once (bound to the account, the action and its target).
- **`approval.secret`** (`ZALO_MCP_APPROVAL_SECRET[_<ownId>]`) makes the page ask for something only the person has, so an agent that can open the link it relays still cannot approve: `password` (a confirmation password set with `zalo-agent mcp approver set`, typed twice at a hidden prompt or `--stdin`, at least 8 characters, kept only as a salted scrypt hash; `mcp approver status` / `remove`), `pin` (the hidden-chat PIN), `none` (a click approves: weaker) or `auto` (default: the confirmation password when one is set and the link reaches the agent). Six wrong secrets start the PIN's back-off.
- **`approval.deliver`** (`ZALO_MCP_APPROVAL_DELIVER[_<ownId>]`) keeps the link away from the agent: `result` (default), `webhook` (POSTed to the MCP webhook as a signed `approval_requested` event; the tool result carries only a claim `ticket`, from which the page cannot be rebuilt) or `both`. PIN pages follow it too.
- `mcp start` warns once when `confirmMode` is `human` and the link reaches the agent with no secret.

## The HTTP server, the admin API and public links

- **Token:** `mcp start --http` serves `POST /mcp`, `/status`, `/metrics` and `/events/wait` behind `Authorization: Bearer <token>` (or OAuth). Started without any, it prints `WARNING: no --auth token` and serves anyone who reaches the port: always set one. Put it in `ZALO_MCP_AUTH_TOKEN` or the account's env file (`fleet generate` writes one per account at mode 600 and never prints it), never `--auth <token>` on a command line, where `ps` shows it. Only `/health` and `/ready` are open. The server binds `127.0.0.1` unless `--host` says otherwise.
- **`publicUrl`** (`--public-url`, `ZALO_MCP_PUBLIC_URL[_<ownId>]`): the one address every link the server hands out is built from (secure pages, approve pages, media links, the QR login page). It must be `https` (`http` only on localhost). Links are never built from a request's `Host` header.
- **The admin API** (`/zalo/admin/policy…`, `/zalo/admin/usage`, `/zalo/admin/export/…`, the fleet controller's `/zalo/admin/accounts…`) takes **its own credential**: an admin token from `zalo-agent policy token --rotate` (printed once, only its SHA-256 kept, sealed), `ZALO_MCP_ADMIN_TOKEN_FILE` / `admin.tokenFile`, or a client certificate (`ZALO_MCP_ADMIN_CLIENT_CA`, mTLS). The agent's bearer and OAuth tokens are always refused there, so an agent can never change its own limits. With no admin credential the admin API does not exist. **The proxy samples and the generated Caddyfile answer `404` for `/zalo/admin/*`, `/metrics` and `/status`**: reach the admin API on loopback, over an SSH tunnel or a VPN, or through a separate admin host. See [Policy & Quotas](Policy-&-Quotas) and [Fleet & CRM](Fleet-&-CRM).
- **The QR login page:** without `--qr-url` it listens on this machine only (reach it from a VPS through an SSH tunnel). `--qr-url` binds `0.0.0.0`; the page serves a **live login token**, so anyone who can reach the port and scan it takes over the session: only on a network you trust, for the seconds you need. With `--public-url` it is a one-time `https://<host>/zalo/qr/<token>` link (128-bit token, `no-store`, a strict CSP, `X-Frame-Options: DENY`). See [Login & Logout](Login-&-Logout).

## Backups, exports and moving an install

- **Back up the keyring with the data.** Keep `accounts/<ownId>/keyring.json` in the same backup as `credentials/` and `zalo.db`: without it neither opens, and a new QR login is the only way back. Without the provider (the same Windows user for DPAPI, the same machine for systemd-creds, the same KMS key, the same passphrase) neither opens either.
- **`zalo-agent db backup --out <file>`** writes an encrypted, verified copy of the database, safe beside a running daemon (`sqlite3 .backup` can no longer open it). It keeps the hidden chats (it is the restore image). The fleet's nightly `zalo-backup.timer` does this per account. See [Database](Database).
- **Exports for the owner.** `db export --out <file>` writes a copy without the hidden chats (unless `--include-hidden` and the PIN). `--password` / `--password-stdin` encrypts it under a password the person chooses (scrypt, then AES-256-GCM; it opens anywhere with that password, no keyring), `--plaintext --yes` writes it decrypted (every message readable by anyone who can read the file). The CRM's admin export API does the same as a download link (`encryption: "password"`, or `"plaintext"` with `confirm: true`). The password is never stored or logged.
- **`account export --yes`** writes the saved login out in plaintext, as before, on purpose: it is the deliberate way to move a login. Treat the file as the login itself (0600). Without `--yes` nothing is written and it exits 2.
- **Moving to another machine.** A 2.x home moves as it is if it is copied before any 3.0 command runs there. A 3.0 home under DPAPI, the keychain or systemd-creds opens only where it was made: first re-wrap it with `account security provider passphrase --passphrase-file <file>`, then copy; under the passphrase or a reachable KMS key it moves as it is. Then `account security migrate --all` on the new machine. Stop the account on the old machine first and never start it there again: two copies of one saved login kick each other off. Windows 2.5.9 to a VPS step by step: the engine's [MIGRATE.md](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/use-cases/c-vps-few-accounts/MIGRATE.md).
- **Purges** (quota and retention, `db purge`, `fleet purge`) delete with `secure_delete` and checkpoint the WAL. An SSD, a copy-on-write filesystem, backups and snapshots can still keep older blocks: use disk encryption underneath.

## What it protects, and what it does not

At-rest encryption protects a stolen disk or laptop image, a leaked backup, a file copied off the machine, and another non-admin user on the same machine; and it turns "delete the account" into "the data is unreadable everywhere". It does **not** protect against a live compromise of the user the service runs as: anything running as that user can ask the provider for the key just as the CLI does (administrators and root too). Use a dedicated service account (never root or Administrator, `UMask=0077`), least privilege, disk encryption, patching and monitoring alongside it.

## After a leak

1. **Revoke the device on the phone** (Zalo → Settings → Account and security → logged-in devices). This ends the login at Zalo; nothing on the server can.
2. `zalo-agent logout --purge --yes` (or `account remove --yes`) on every machine that held the account: credentials, data and keyring are deleted.
3. If the machine stays in service: a new QR login, then `account security rekey`, and `account security provider` to a new provider secret if that may have leaked (a new KMS key, a new passphrase).
4. Rotate the rest: MCP bearer tokens, the admin token (`policy token --rotate`), webhook secrets, OA tokens.

## Other protections

- Credentials, the device identity and exported credential files are written at mode **0600**; proxy passwords are always masked in output, and proxy config is stored apart from credentials.
- **`logout` signs the device out at Zalo** (engine 3.0.0): it makes the calls Zalo's own apps make at sign-out, then tries the saved login once and says "signed out" only when Zalo refuses it, so a copy of the credentials stops working with it. `logout --keep-session` ends only this device's session key (the login keeps working). When credentials may have leaked, use a plain `logout` or remove the session on the phone.
- The official QR login makes this CLI a trusted companion device (`trusted-device.json`, a secret). `logout` keeps it so the next login keeps the same device id (the phone still lists a new entry and logs the older one out); `logout --purge` and `account remove` delete it.
- Every `logout` deletes the saved credentials; `logout --purge` / `account remove` also wipe the account's data directory and keyring. All refuse, changing nothing, while a `listen` / `mcp` daemon holds the account.
- The account registry, credentials and `mcp-config.json` are written atomically under a lock; a registry that cannot be read is an error that changes nothing, never "no accounts" (engine 2.5.6+).
- Webhooks are signed (HMAC-SHA256); OA webhook signatures (`sha256(app_id + body + timestamp + OA secret key)`, as Zalo's docs define it) are compared in constant time, with a 1 MB body cap.
- `daemon.log` at `debug` carries caller addresses and message text; the default `info` leaves them out.

## Storage layout

```
~/.zalo-agent-cli/
├── accounts.json               # Account registry
├── storage.json                # Key provider, dkey layer, rowMac (no secret)
├── mcp-config.json             # Optional MCP server config
├── policy-audit.log            # Runtime-policy changes (keys and revs, never values)
├── admin/admin-token.json      # Admin API token hash (sealed)
├── users/ · tenants/           # Runtime policy per user / tenant (sealed)
├── credentials/
│   └── cred_<ownId>.json       # Saved login (sealed, 0600)
├── accounts/
│   └── <ownId>/
│       ├── keyring.json        # The account's keys, wrapped by the provider — back it up
│       ├── zalo.db             # Message cache (SQLCipher)
│       ├── webhook-outbox.db   # Webhook queue (SQLCipher)
│       ├── media/<threadId>/   # Downloaded media (sealed)
│       ├── policy.json         # Runtime policy (sealed)
│       ├── trusted-device.json # Companion-device identity (sealed, 0600)
│       ├── sync/               # Restore sessions (sealed), protocol assets
│       ├── exports/            # Finished admin-API exports until downloaded or expired
│       ├── kicked.json         # Left by a daemon that exited on a kick
│       ├── daemon.lock         # Held while a listen/mcp daemon runs
│       └── daemon-channel.json # Loopback endpoint + token (0600) while the daemon is up
├── tmp/media/                  # Short-lived decrypted copies (0700)
└── qr.png                      # Last generated QR
```

Each subtree can be moved with `--config-dir`, `--credentials-dir`, `--data-dir`, `--media-dir` and `--oa-dir` (or the matching `ZALO_*_DIR` variables); a media root outside the account folder is still sealed under the account's key. Official Account credentials live at `~/.zalo-agent/oa-credentials.json` (note the missing `-cli`); no personal-account purge touches them.

## Known limits

- The `kms` provider's cloud backends (AWS KMS, Google Cloud KMS, Azure Key Vault, Vault transit) are covered by the offline test suite against stand-in services; try your own KMS key on a test account before relying on it.
