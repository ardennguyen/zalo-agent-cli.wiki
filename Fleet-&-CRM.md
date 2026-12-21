# Fleet & CRM

One Zalo account is one daemon (`mcp start` or `listen`) with its own port, token and lock, so a hundred accounts are a hundred daemons. The `fleet` commands do what you would otherwise script by hand: a port table, one status table, batched start and restart, the purge for a timer, the supervisor files, and the **fleet controller** that lets a CRM add, start, stop and remove accounts. This page also covers what a CRM uses on each account's server: webhooks, approvals by webhook, presence leases and the "export my data" API.

`fleet` needs no Zalo session: it reads files and asks each daemon over its loopback channel. On a VPS run it as the service user (`za fleet ...`, see [VPS Setup](VPS-Setup)); with no registry on a fleet host, `fleet status` says so.

> [!IMPORTANT]
> **Zalo keeps one web login per account.** Each account here is that login: a customer who logs the same account into **Zalo in a browser** signs the server out (`account_state: signed_out`, requests refused with `SIGNED_OUT`; add it again by QR through the controller). The phone and Zalo's desktop app coexist with the server. Tell users: phone or desktop app, not a browser. Each QR login adds a device entry on the phone and logs the older web entry out, which is expected.

## Commands

| Command | Description |
|---------|-------------|
| `fleet ports [--base <port>]` | Show the port each account's daemon uses, assigning one to any account that has none. Kept in `fleet.json` in the config dir: a port is assigned once and never moved. `--base` is the first port of a new table (default 3900), ignored once ports are assigned |
| `fleet status [accounts...] [--check] [--down-for <seconds>]` | One table for every account: daemon, socket, last event, webhook backlog, gaps, memory, and a [state](#fleet-status-states). `--check` exits 1 unless every account is `ok`, `idle` or `degraded` and its saved login has more than 7 days left (for a timer or cron). `--down-for` is how long a socket may be down before it counts as `down` (default 180) |
| `fleet start [accounts...] [--listen] [--batch <n>] [--stagger <seconds>] [--env-dir <dir>] [--dry-run] [--take-back]` | `--take-back` (named accounts only; engine 3.11.0) forgets a kicked account's kick first, so its daemon logs in again: an account kicked, yielded or signed out when its daemon last ran otherwise starts with no Zalo connection, its Zalo Bots answering with a notice. Start the daemons that are not running, in shuffled batches (default 5) with a pause between them (default 15 s). `--listen` starts `listen` daemons (webhook only, no HTTP port) instead of MCP servers. `--env-dir` reads `<dir>/<ownId>.env` into each **spawned** daemon (its token, port, webhook); a systemd unit reads its own |
| `fleet stop [accounts...]` | Stop these daemons (all if none are named), each with its graceful shutdown; an account run by a systemd unit is stopped with `systemctl stop` |
| `fleet restart [accounts...] [--unhealthy] [--all] [--down-for <seconds>] [--listen] [--batch <n>] [--stagger <seconds>] [--env-dir <dir>] [--dry-run] [--take-back]` | `--take-back` (named accounts only; engine 3.11.0) forgets their kick first, so they log in again (without it a kicked account restarts with no Zalo connection; `--unhealthy` never picks a `kicked` one). Stop and start in batches. Name accounts, or `--unhealthy` (only `down` or `unresponsive`: a webhook backlog is left alone, a restart does not fix a receiver), or `--all`. A bare `fleet restart` restarts nothing. `--listen` is for accounts whose kind cannot be told |
| `fleet purge [accounts...] [--dry-run] [--yes]` | The quota and retention purge ([Policy & Quotas](Policy-&-Quotas)) for every account with **no running daemon**, under the account's `daemon.lock`; a running daemon is left alone while its last check is within `retention.purgeEvery` × 2, and asked over its channel to run it when it is behind. **Guarded**: exit 2 without `--yes`; `--dry-run` counts what is due. Each pass records `lastPass` in `quota-state.json` |
| `fleet generate --out <dir> [accounts...] [options]` | Write the systemd units and timers, env files with generated tokens, the key provider's `storage.json` and credential drop-in, `za`, the polkit rule, the logrotate file and, with `--domain`, a Caddyfile. [Below](#fleet-generate) |
| `fleet serve [--http <port>] [--host <addr>] [--env-dir <dir>] [--listen] [--public-url <url>] [--domain <host>]` | The **fleet controller**: one account-lifecycle admin API per host. [Below](#the-fleet-controller-fleet-serve) |

### Who runs a daemon: systemd or spawn (engine 3.0)

`fleet start|stop|restart` ask, per account, whether its `zalo-mcp@<ownId>` unit is loaded and running, starting, stopping, kept down (`failed`) or enabled. If so, they drive **systemd** (`systemctl start|stop|restart`); otherwise they spawn or stop the daemon themselves. A daemon started beside a running unit would race it for `daemon.lock`, and a process stopped under `Restart=always` comes back 15 s later, so the commands never do either. `ZALO_FLEET_SUPERVISOR=systemd|spawn` decides for every account (the generated `common.env` sets `systemd`). A refused `systemctl` is a failure (exit 1) that prints the `sudo systemctl` line to run; `--json` gives each account's `supervisor`. The generated polkit rule lets the service user drive `zalo-mcp@*` and nothing else.

**A stop through the fleet controller holds** (engine 3.16.0). `POST /zalo/admin/accounts/<ownId>/stop` answers `held: true`: until its `start` or `restart`, or `fleet start|restart <ownId>` with the account named, nothing starts it again on its own: not a Zalo Bot event (`bots/wake` answers `409 BOT_IDLE`, `reason: "stopped"`), not the lease reconciler, not a bare `fleet start` or `fleet restart --unhealthy|--all`, and not its unit after a reboot (the daemon exits 6, which the unit keeps down without marking it `failed`; run `fleet generate` again on a host set up before 3.16.0). `GET /zalo/admin/accounts` shows `held`.

### Spreading the load

A fleet restarting together is each daemon's heaviest moment (every start logs in and loads the friend and group lists). Inside each daemon:

| Variable | Effect |
|---|---|
| `ZALO_START_JITTER` | wait a random 0–N seconds before logging in (0–600, default 0; generated `common.env`: 30) |
| `ZALO_LOGIN_SLOTS` | at most N daemons on the machine logging in at once (0–64, default 0 = no cap); `ZALO_LOGIN_SLOT_WAIT` (default 900 s) before going ahead anyway |
| `ZALO_CONNECT_SLOTS` | on-demand presence: at most N daemons waking a parked socket at once (0–64, default 0; fleet samples 16); a slot is held until the first catch-up, at most 60 s; `ZALO_CONNECT_SLOT_WAIT` (default 120 s) |

Hundreds of accounts also need a proxy each; see [Multi-Account & Proxy](Multi-Account-&-Proxy).

### `fleet status` states

| State | Meaning |
|---|---|
| `ok` | serving, no warnings |
| `idle` | the socket is parked by on-demand [presence](Presence) and wakes on demand: never `down` (engine 3.0) |
| `degraded` | the socket is up but there are warnings: a webhook backlog, dead letters, open gaps |
| `starting` | the daemon answers; its socket is not up yet, or not down long enough to count |
| `maintenance` | waiting for Zalo to come back from maintenance (nothing to do) |
| `relogin` | Zalo refused its session; it is logging in again (transient) |
| `yielded` | on-demand: another session of the same login took the socket; the daemon stays up and refuses requests until `presence resume --yes` (engine 3.0) |
| `kicked` | another session took the account. A daemon that already exited on the kick still shows `kicked` from the `kicked.json` it left, until the account connects again or a login succeeds; `--json` carries how, when and Zalo's reason. Restarting only evicts the other session in turn |
| `signed_out` | Zalo keeps refusing the saved login; the daemon stays up and refuses requests until the account is added again by QR (engine 3.0). A login Zalo refuses as the daemon starts does the same, with its port served (engine 3.16.1; before, the daemon exited 1 and its unit restarted it in a loop) |
| `locked` | Zalo locked or restricted the account (a login answered 210 or 212); the daemon stays up with no Zalo connection and refuses requests with `ACCOUNT_LOCKED` until its owner has it unlocked by Zalo support and adds it again by QR (engine 3.16.2) |
| `down` | the socket has been down at least `--down-for` seconds |
| `unresponsive` | a daemon holds the lock but does not answer on its channel |
| `stopped` | no daemon runs for it |

`--check` passes `ok`, `idle` and `degraded` only, and prints one line per failing account with its state and what to do; a restart helps neither `yielded` nor `signed_out`. See [Presence](Presence).

**Login end (engine 3.0.0).** The table's `LOGIN ENDS` column shows how long each account's QR login has left (`45d`, `10d!` from 14 days, `ended`), and `--json` carries `session: {expiresAt, daysLeft, expired}` per account, read from the running daemon or from the marker a daemon left for a stopped one (no key needed). `--check` also fails when an account has 7 days or fewer left or has ended, with one line such as `<id>: session ends <date> (N day(s) left) - log in again by <date>: za --account <id> login, then za fleet restart <id> (or the fleet controller's QR add)`; 8 to 14 days left prints a warning line that does not fail the check. So the shipped `zalo-fleet-check.timer` shows the account in `systemctl --failed` and fires its `OnFailure=` hook a week ahead. The controller's `GET /zalo/admin/accounts` carries the same `session` object, and its SSE and `ZALO_FLEET_WEBHOOK` send a `session_expiring` event once per threshold (14, 7, 3, 1 days left, then ended; remembered in `<config dir>/fleet-session-notices.json`). Each running daemon also sends `session_expiring` at the same thresholds to its own webhook, log and MCP buffer. Renew with the controller's QR add (`POST /zalo/admin/accounts/qr {userId}`, which restarts the daemon, `restarted: "relogin"`). Prometheus: `zalo_session_days_left`, with the `ZaloSessionEndingSoon` (14 days) and `ZaloSessionEndingNow` (3 days) rules in `docs/config-samples/monitoring/alert-rules.yml`.

**Renewal link (engine 3.0.1).** Each account's own daemon can renew its login without the controller and without a restart. With `ZALO_MCP_PUBLIC_URL=https://<host>/a/<ownId>` set (as `fleet generate --domain` writes it), from 7 days before the end the daemon opens a one-time QR login page at `https://<host>/a/<ownId>/zalo/qr/<token>` (Caddy's `handle_path /a/<ownId>/*` strips the prefix, so the daemon sees `/zalo/qr/<token>`) and sends it in that account's `session_expiring` as `renewUrl` and `renewExpiresAt`; a new link each day until renewed. Have the webhook receiver forward it to the account's owner. They open it, see which account it renews and a fresh code, and scan with **that account's phone**: the daemon saves the new login (same device id), switches to it in place, sends `session_renewed` and the link dies. A scan by another account (the other account on the same host, say) is refused and changes nothing. `fleet status` shows `renewing` in LOGIN ENDS while a link is open, and `--check` points at it. By hand: `za --account <id> session renew` prints a link (`--fresh` for a new one). Settings: `session.renew` `{enabled, daysBefore, linkTtl}` ([Configuration](Configuration)), `ZALO_SESSION_RENEW[_<ownId>]=off`, `ZALO_SESSION_RENEW_DAYS[_<ownId>]`.

## `fleet generate`

```bash
za fleet generate --out /tmp/fleet --base-port 3901 --domain zalo.example.com
```

| Option | Default | Effect |
|---|---|---|
| `--out <dir>` | required | where to write |
| `[accounts...]` | every account | the accounts this machine runs |
| `--base-port <port>` | 3900 | first port of a new table |
| `--user <name>` / `--home <dir>` | `zalo` / `/home/zalo` | the Unix user the units run as, and its home |
| `--bin <path>` | `/usr/bin/zalo-agent` | the engine binary |
| `--etc-dir <dir>` | `/etc/zalo-mcp` | env files and the encrypted passphrase credential |
| `--backup-dir <dir>` | `/var/backups/zalo` | where the nightly backup writes |
| `--provider <name>` | `passphrase` | key provider to wire: `passphrase` (its passphrase through `LoadCredentialEncrypted=`), `systemd-creds`, `kms` or `none` |
| `--domain <host>` | none | also a Caddyfile serving every account at `https://<host>/a/<ownId>/`, each account's `ZALO_MCP_PUBLIC_URL=https://<host>/a/<ownId>`, `ZALO_MCP_TRUSTED_PROXIES=127.0.0.1` in `common.env`, and `/zalo/qr/*` to the QR port |
| `--force` | off | overwrite existing files (account env files keep their token) |
| `--rotate-tokens` | off | give every account a new token |

The global `--data-dir` / `--media-dir` (or `ZALO_DATA_DIR` / `ZALO_MEDIA_DIR`) of the run go into `home.env` and the units' `ReadWritePaths`. Absolute Linux paths only. It prints the install steps in order (`--json`: `install`). The file list is in [VPS Setup](VPS-Setup#what-fleet-generate-writes). The generated Caddyfile and every proxy sample answer **404 for `/zalo/admin/*`, `/metrics` and `/status`**: reach the admin API on loopback, over an SSH tunnel or a VPN, or through a separate admin host.

## The fleet controller (`fleet serve`)

A stopped account has no process and a new one has no server, so per-account servers cannot manage the lifecycle. The controller is **one process per host**: it holds **no account lock and no Zalo socket**, drives systemd units or spawned daemons, relays to a running daemon's channel, and runs the CLI for a logout or a removal, so every guard those have still applies.

| Option / variable | Default | Effect |
|---|---|---|
| `--http <port>` / `ZALO_FLEET_CONTROLLER_PORT` | 3899 | port |
| `--host <addr>` | `127.0.0.1` | bind; put a TLS proxy in front for a CRM on another machine |
| `--env-dir <dir>` | none | per-account env files: each spawned daemon's environment, and where a QR add writes the new account's file (the folder must belong to the service user) |
| `--listen` | off | spawned daemons are `listen` instead of `mcp start --http` |
| `--public-url <url>` / `ZALO_MCP_PUBLIC_URL` | none | the address a CRM reaches the controller at: the QR pages' links |
| `--domain <host>` / `ZALO_FLEET_DOMAIN` | none | the proxy host of `fleet generate --domain`: a QR-added account's env file gets `ZALO_MCP_PUBLIC_URL=https://<host>/a/<ownId>` (and `ZALO_MCP_TRUSTED_PROXIES=127.0.0.1` when the controller's environment trusts no proxy; it warns at start) |
| `ZALO_FLEET_SUPERVISOR` | auto | `systemd` when `/run/systemd/system` exists, else `spawn` |
| `ZALO_FLEET_QR_FLOWS` | 4 | QR adds at once (429 above) |
| `ZALO_FLEET_WEBHOOK`, `ZALO_FLEET_WEBHOOK_SECRET` | none | the admin webhook: every `account_state`, `session_expiring` and QR event, signed (`X-Zalo-Signature: sha256=<HMAC>`) |

**Admin credential only.** Every route is under `/zalo/admin` and takes the admin token (`ZALO_MCP_ADMIN_TOKEN_FILE`, or the sealed one from `za policy token --rotate`) or an admin client certificate; an agent's bearer token is refused, even if an admin token were set to the same value. The sample unit is `zalo-fleet-controller.service` (with the passphrase drop-in: a QR add seals the new login). `GET /health` answers `{"status":"ok","kind":"fleet-controller"}`.

| Route | What it does |
|---|---|
| `GET /zalo/admin/accounts` | every account: state, presence mode, user, port, pid; the account's own Zalo `name` and `phone` (`null` until a daemon has read them) (engine 3.1.1) |
| `POST /zalo/admin/accounts/<ownId>/start` · `stop` · `restart` | drive its unit or process |
| `POST /zalo/admin/accounts/<ownId>/presence/wake` · `park` | relayed to the daemon (on-demand presence) |
| `POST /zalo/admin/accounts/<ownId>/presence/resume` | relayed: take the account back after a **yield**, once the user closed the other session of this login |
| `POST /zalo/admin/accounts/<ownId>/logout` | **guarded**: ends this machine's session for the account and deletes its saved login (history stays) |
| `DELETE /zalo/admin/accounts/<ownId>` | **guarded**: stops the daemon, `account remove` (credentials, database, media, keys: crypto-shred), frees its port and env file |
| `POST /zalo/admin/accounts/<ownId>/jobs` `{kind, days?, dryRun?, force?, stages?, retryDead?, allHistory?, fromZcloud?}` | start a maintenance job, run as `zalo-agent --account <ownId> …`: `sync` (every stage; the message restore asks the owner's phone), `sync-quick` (`sync --no-messages`, no phone prompt), `sync-media` (missing media) or `purge` (`db purge`; `dryRun` counts only) (engine 3.2.0), or `cloud-key` (`cloud key setup --confirm`: fetch the zCloud key again, on the daemon's socket when one runs; no options, no phone prompt; engine 3.17.0). **Options** (engine 3.17.0): a `sync` takes `force` (`--force`: restore messages even when nothing is missing) and `stages` (run only those, of `messages`, `reactions`, `conv-state`, `boards`, `cloud`, `media`; the phone is asked only when `messages` is among them, and `force` needs it); a `sync-media` takes `retryDead` (`--retry-dead`), `allHistory` (`--all-history`) and `fromZcloud` (`--from-zcloud`). An option that does not fit the kind is `400 INVALID_JOB_OPTIONS`; the options given are kept in the job's `params`. One per account (`409 JOB_RUNNING`), at most `ZALO_FLEET_JOBS` (2) on the host (`429 JOBS_BUSY`) |
| `GET /zalo/admin/accounts/<ownId>/jobs` · `/jobs/<jobId>` · `POST .../jobs/<jobId>/cancel` | the account's recent jobs with `state`, `exitCode`, the command's `--json` `result` and the end of its error output; cancel interrupts a running one (a re-run resumes). Kept in memory (engine 3.2.0) |
| `GET /zalo/admin/host` | the machine's CPU use and load, memory and swap, and the controller's and each daemon's CPU (percent of one core since the previous call) and resident memory, for a console that refreshes every few seconds (engine 3.2.1) |
| `GET /zalo/admin/events` | Server-Sent Events: `account_state` for every account (polled every 5 s; `stopped` for an account with no process), and `session_expiring` once per threshold, and a `job` event when a job starts and ends |
| `POST /zalo/admin/accounts/qr` and below | [QR add](#adding-an-account-by-qr-from-a-crm) |
| `/zalo/admin/policy/...`, `GET /zalo/admin/presence/always-on` | the host-level runtime policy (users, tenants, accounts) and the always-on caps: [Policy & Quotas](Policy-&-Quotas) |

**A guarded action takes two calls.** The first answers `409` with `confirmationRequired: true`, what it would do, and a single-use `confirmToken` (2 minutes); repeat the call with the header `X-Confirm: <confirmToken>`. A token works once and only for that action and account.

### Adding an account by QR from a CRM

```
POST /zalo/admin/accounts/qr   {"userId": "<crm-user>", "presence": "on-demand", "start": true, "proxy": null}
→ 202 {flowId, pageUrl, eventsUrl, imageUrl, expiresAt}
```

- `pageUrl` is `<publicUrl>/zalo/qr/<one-time token>`: hand it to the person who scans. The proxy routes `/zalo/qr/` to the controller.
- `GET /zalo/admin/accounts/qr/<flowId>/events` (SSE): `qr`, `scanned`, `expired`, then `done {ownId, port, started, restarted?, publicUrl}` or `failed {reason}`. Ids only: the name the phone shows never appears.
- `GET .../accounts/qr/<flowId>/image`: the current PNG (admin credential, `no-store`). `DELETE .../accounts/qr/<flowId>` cancels; a flow ends after 15 minutes anyway.
- Each flow is its own `zalo-agent login --session-only` child (the same login a person runs, ending once the session is saved: no chat socket, no daemon lock), each with its own page, so two logins never share one. The account is started only after that child has exited (engine 3.4.1: waited for up to 10 s, then stopped), and its daemon then honors the phone's "sync messages" tick and fetches the zCloud key when it connects.
- **When it is done**, the controller assigns a port, writes `<env-dir>/<ownId>.env` with a new token (only when new) and the public URL, adds the account to the user, sets `presence` (the always-on cap applies) and starts it if asked. Scanning an account whose daemon already runs kicks that daemon; the controller restarts it on purpose and says `restarted: "relogin"`. Add the new account's `/a/<ownId>/` block to the Caddyfile and reload Caddy.

## What a CRM uses on each account's server

Each account's MCP HTTP server (`zalo-mcp@<ownId>`, behind `https://<host>/a/<ownId>/`) is the CRM's interface to that account:

| Need | How | More |
|---|---|---|
| Incoming messages pushed | `ZALO_WEBHOOK_URL` and a **different** `ZALO_WEBHOOK_SECRET` per account, in its env file. Queued in an encrypted on-disk outbox and retried; signed `X-Zalo-Signature: sha256=<HMAC of the raw body>`; verify over the raw body, answer 2xx at once, de-duplicate on `accountId` + `msgId`. Also carries `group_gone`, `queue_overflow`, `storage_quota`, `account_state`, `session_expiring` and `approval_requested` | [MCP Server](MCP-Server), [Listener](Listener) |
| Sends and reads | JSON-RPC over `POST /mcp` with the account's bearer token | [MCP Server](MCP-Server) |
| Approvals away from the agent | `ZALO_MCP_APPROVAL_DELIVER=webhook` (`approval.deliver`): approve and PIN page links go to the webhook as `approval_requested`, never into the tool result | [MCP Server](MCP-Server) |
| Keep the socket up while a person has the inbox open | **presence leases**, below | [Presence](Presence) |
| Policy, usage, quotas | the admin API on the same server, admin credential | [Policy & Quotas](Policy-&-Quotas) |
| "Export my data" | the export API, below | [Database](Database) |

### Presence leases

With on-demand presence (the server default), a CRM keeps an account connected while a person works in it:

| Call | Effect |
|---|---|
| `POST /zalo/presence/leases {holder, ttlSec?}` | `201 {leaseId, expiresAt, state}` and wakes the socket |
| `PUT /zalo/presence/leases/<leaseId> {ttlSec?}` | renew (every TTL/3); `404` once expired: create a new one |
| `DELETE /zalo/presence/leases/<leaseId>` | `204`, release |
| `GET /zalo/presence` | mode, state, counts (never a holder) |

Behind the account's agent bearer token. `holder` is your opaque id (`[A-Za-z0-9_-]{1,64}`), never logged or returned. TTL 90 s by default, 15–600 s; at most 64 leases per account (`429`); memory only, so a restart drops them. A yielded or signed-out account refuses a lease (`409`, `YIELDED` / `SIGNED_OUT`). Details: [Presence](Presence).

### Export my data (CRM)

On each account's admin API (its own credential, never the agent's):

| Route | What it does |
|---|---|
| `POST /zalo/admin/export/<ownId>` | start a job: `{encryption, password?, confirm?, includeHidden?, grant?, pin?}` → `202` with the job and a `Location` |
| `GET /zalo/admin/export/<ownId>` | the jobs |
| `GET /zalo/admin/export/<ownId>/<jobId>` | one job: `state`, `bytes`, `messages`, `hiddenChats`, and once `ready` a `download {url, expiresAt, auth, fileName}` |
| `DELETE /zalo/admin/export/<ownId>/<jobId>` | revoke the link and delete the file |
| `POST /zalo/admin/export/<ownId>/hidden-access` | a secure-page link for the owner's PIN, and the single-use grant it unlocks |

- **Encryption is chosen per export:** `"password"` (the user's password in the body; scrypt and AES-256-GCM, parameters in the file header; never stored or logged), or `"plaintext"` with `confirm: true` (without it: `409`, `confirmationRequired`, as the CLI's `--yes`).
- **Hidden chats are left out** unless `includeHidden: true` with either a **grant** (`POST .../hidden-access` returns a page link for the owner; the owner types the PIN on the engine's page, so it never reaches the CRM; the grant works once, for an export, within 2 minutes) or the **PIN in the JSON body** over https or from this machine (refused over plain http from elsewhere, and in a URL), checked once with the hidden-chat lockout. Hidden chats in the file are marked in `export_hidden_threads`; the PIN never is.
- **Delivery** is an expiring download link with the media-link rules (bearer or capability per `media.linkAuth`, byte ranges, `no-store`, an attachment, `media.linkTtl`). The file is deleted once downloaded whole, when the link expires or is revoked (logout, kick, rekey, a link-policy change, a chat hidden after the export), on `DELETE`, and with the server. One export builds at a time (`409 BUSY`).
- The same file from the CLI: `db export --password` / `--password-stdin` ([Database](Database)).

## Use-case sample sets

Complete, tested config sets in [`docs/config-samples/use-cases/`](https://github.com/ardennguyen/zalo-agent-cli/tree/main/docs/config-samples/use-cases), each with a README in English and Vietnamese. Every shared file is byte-identical to its building block or to `fleet generate`'s output.

| Set | For | What it adds |
|---|---|---|
| [a-desktop-stdio](https://github.com/ardennguyen/zalo-agent-cli/tree/main/docs/config-samples/use-cases/a-desktop-stdio) | one person, Claude Desktop / Claude Code over stdio on Windows or macOS | client entries, optional `mcp-config.json` and `storage.json`; nothing listens on the network; stdio stays always-on |
| [b-desktop-lan-http](https://github.com/ardennguyen/zalo-agent-cli/tree/main/docs/config-samples/use-cases/b-desktop-lan-http) | an HTTP MCP server per account on a desktop or LAN | loopback and LAN env files, a Windows service (WinSW) and a macOS launchd agent |
| [c-vps-few-accounts](https://github.com/ardennguyen/zalo-agent-cli/tree/main/docs/config-samples/use-cases/c-vps-few-accounts) | one VPS, one admin, a few accounts | the `fleet generate` set: units, timers, passphrase provider, `za`, Caddy, ufw, journald; `MIGRATE.md` from a Windows 2.5.9 home. See [VPS Setup](VPS-Setup) |
| [d-crm-backend](https://github.com/ardennguyen/zalo-agent-cli/tree/main/docs/config-samples/use-cases/d-crm-backend) | accounts as a CRM's backend | c, plus webhooks per account, approvals by webhook, the admin token, the fleet controller unit, an admin host that only the CRM's address reaches, and CRM clients (webhook receivers in Node and Python, a send script, a policy console script) |
| [e-saas-kms](https://github.com/ardennguyen/zalo-agent-cli/tree/main/docs/config-samples/use-cases/e-saas-kms) | a SaaS host, many customers | c with the `kms` provider: a KMS key per tenant in `storage.json` (`accounts.<ownId>.kms.key`, set with `account security provider kms <ownId> --key <id>`), a tenant policy drop |

## Known limits

- The `e-saas-kms` set is a starting design: test its KMS backend against your own cloud service before relying on it.

See also: [VPS Setup](VPS-Setup), [Presence](Presence), [Policy & Quotas](Policy-&-Quotas), [Multi-Account & Proxy](Multi-Account-&-Proxy), [Security](Security).
