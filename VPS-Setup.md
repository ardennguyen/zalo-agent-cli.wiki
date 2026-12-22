# VPS / Headless Setup

This page follows the engine's VPS use case ([`c-vps-few-accounts`](https://github.com/ardennguyen/zalo-agent-cli/tree/main/docs/config-samples/use-cases/c-vps-few-accounts)) and [`docs/deployment.md`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/deployment.md): one Ubuntu VPS, one service user, one systemd unit per Zalo account, one hostname with a path prefix per account. For a CRM backend, a SaaS host or many accounts, see [Fleet & CRM](Fleet-&-CRM). Using the MCP server once it runs (tools, cursors, confirmations): [MCP Server](MCP-Server).

> [!IMPORTANT]
> **Zalo facts: one web login per account.** Zalo keeps **one** web login per account, and the server **is** that login. If someone logs the same account into **Zalo in a browser**, Zalo signs the server out: the daemon stays up as `signed_out`, refuses every request, and the account needs a new QR login. The **phone** and **Zalo's desktop app** are separate logins and work beside the server, so use those, never Zalo in a browser. Each QR login also adds a device entry on the phone and logs the older web entry out: that is expected, not a fault.

## Which setup

| You run | Use case | Where |
|---|---|---|
| Claude Desktop / Claude Code on your own computer, stdio | a | [Configuration](Configuration) |
| An HTTP MCP server on your desktop or LAN (Windows service, launchd agent) | b | [Configuration](Configuration) |
| **One Linux VPS, one admin, a few accounts** | **c** | **this page** |
| Accounts as the backend of a CRM (webhooks, approvals by webhook, admin API, fleet controller) | d | [Fleet & CRM](Fleet-&-CRM) |
| A SaaS host with a KMS key per tenant | e | [Fleet & CRM](Fleet-&-CRM) |

Every use case has a complete, tested file set with a README in English and Vietnamese under [`docs/config-samples/use-cases/`](https://github.com/ardennguyen/zalo-agent-cli/tree/main/docs/config-samples/use-cases).

## Before you upgrade a 2.5.x install (engine 3.0.0)

> [!CAUTION]
> **Back up the 2.5.9 home first, and stop every 2.x process that uses it.** The first 3.0 command seals the saved logins and encrypts each account's `zalo.db`, its webhook outbox and its media in place. **Sealing is one-way**: there is no downgrade, and a 2.x process restarted afterwards fails at login (sealed credentials) and at the database (`file is not a database`). Do not run 2.x and 3.0 against one home, even read-only; give a test install its own `--config-dir`. On a Linux server without a desktop keyring, set the key provider (below) **before** the first 3.0 command, or every command that needs the saved login stops with a message saying so. See [Security](Security) and [Database](Database).

## The layout

```
internet ──443──> Caddy ──/a/<id>/*──> 127.0.0.1:3901  zalo-mcp@<ownId-1>  ─┐
                    │                  127.0.0.1:3902  zalo-mcp@<ownId-2>  ─┼─ one Zalo socket each
                    └─ /zalo/admin/*, /metrics, /status: 404                  │
admin ──ssh──> `za ...` (the CLI as the service user, same home, same passphrase) ┘
timers: zalo-fleet-check (5 min) · zalo-mcp-purge (hourly) · zalo-backup (nightly)
```

- **One hostname, a path prefix per account:** a client of an account talks to `https://zalo.example.com/a/<ownId>/mcp` (and `/a/<ownId>/events/wait`). Caddy strips the prefix; each account's `ZALO_MCP_PUBLIC_URL=https://zalo.example.com/a/<ownId>` makes every link the server hands out (one-time PIN and approve pages, media links) come back through its own block.
- **One systemd instance per account**, `zalo-mcp@<ownId>`, its port and **token in `/etc/zalo-mcp/accounts/<ownId>.env`**, never on a command line (`ps` shows only `mcp start --account <ownId>`).
- Everything the daemons write lives under `/home/zalo/.zalo-agent-cli` (the unit's only `ReadWritePaths`). Machine paths (`ZALO_DATA_DIR`, `ZALO_MEDIA_DIR`) go in that folder's `.env` (`home.env`), which the units **and** every command run by hand read; `common.env` holds settings for every unit (bind address, logs, jitter, trusted proxy, `ZALO_CONNECT_SLOTS`).
- **`za`** runs the CLI as the service user the way the units do (same home, same `common.env`, same passphrase, through `systemd-run`). Run every CLI step on the server as `za ...`; a command run as root or as you opens another config dir and finds no account.
- Stop, start and restart an account with `systemctl` or `za fleet stop|start|restart` (which calls `systemctl` for a unit). **Never `zalo-agent mcp start` beside a unit**: two copies of one login kick each other.

## Step by step

Run as your admin user over SSH. `<ver>` is the exact engine version you deploy (pin it; never `@latest` on a server).

1. **Host.** Ubuntu 24.04, Node 26 (LTS), `sudo apt install caddy polkitd`, then the service user and the engine:
   ```bash
   sudo adduser --system --group --home /home/zalo zalo
   sudo npm install -g @ardennguyen/zalo-agent-cli@<ver>
   command -v zalo-agent          # /usr/bin/zalo-agent; if not, pass --bin to fleet generate
   ```
2. **Firewall.** SSH, 80 and 443 only (the sample `ufw.sh`). The engine ports and the QR port stay on `127.0.0.1`.
3. **`za` and the home files** (`.env`, `storage.json` with `"provider": "passphrase"`, `mcp-config.json`) from the sample folder, mode 600, owned by `zalo`.
4. **The storage passphrase** (see [Key provider](#key-provider-the-storage-passphrase)):
   ```bash
   openssl rand -base64 32                       # keep it in your password manager
   sudo install -d -m 755 /etc/zalo-mcp
   sudo -v && systemd-ask-password -n "Storage passphrase:" \
     | sudo systemd-creds encrypt --with-key=host --name=zalo-storage-passphrase - /etc/zalo-mcp/storage-passphrase.cred
   sudo chmod 600 /etc/zalo-mcp/storage-passphrase.cred
   ```
5. **The accounts.** Move them from another machine ([below](#moving-from-a-windows-259-home)) or log in once per account ([Logging in on a headless box](#logging-in-on-a-headless-box)):
   ```bash
   za login
   za account list
   za account security status --all              # every file sealed under the passphrase
   ```
6. **Generate the fleet files** for the accounts this machine runs, then install what it prints, in order:
   ```bash
   za fleet generate --out /tmp/fleet --base-port 3901 --domain zalo.example.com
   ```
   See [What `fleet generate` writes](#what-fleet-generate-writes). Then `sudo rm -r /tmp/fleet`.
7. **Start.**
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now zalo-mcp@<ownId-1> zalo-mcp@<ownId-2>
   sudo systemctl enable --now zalo-mcp-purge.timer zalo-fleet-check.timer zalo-backup.timer
   journalctl -u zalo-mcp@<ownId-1> -f
   ```
8. **Clients.** Each account's token is `ZALO_MCP_AUTH_TOKEN` in its env file (`sudo grep TOKEN /etc/zalo-mcp/accounts/<ownId>.env`). A Claude Code entry:
   ```json
   { "mcpServers": { "zalo-main": { "type": "http", "url": "https://zalo.example.com/a/<ownId>/mcp",
       "headers": { "Authorization": "Bearer ${ZALO_MCP_TOKEN}" } } } }
   ```
9. **Admin token** (only if a console will call the admin API): `za policy token --rotate`, and keep it off the VPS. The admin API answers only on loopback (`ssh -L 3901:127.0.0.1:3901 admin@your-vps`, then `http://127.0.0.1:3901/zalo/admin/...`): the generated Caddyfile answers **404 for `/zalo/admin/*`, `/metrics` and `/status`**. See [Policy & Quotas](Policy-&-Quotas).

**Verify:**

```bash
curl -s https://zalo.example.com/a/<ownId>/health                                              # {"status":"ok",...}
curl -s -o /dev/null -w '%{http_code}\n' https://zalo.example.com/a/<ownId>/ready               # 200 (also while parked)
curl -s -o /dev/null -w '%{http_code}\n' -X POST https://zalo.example.com/a/<ownId>/mcp        # 401 without the token
curl -s -o /dev/null -w '%{http_code}\n' https://zalo.example.com/a/<ownId>/zalo/admin/policy  # 404 from the internet
za fleet status                                                                                # ok or idle
systemctl list-timers 'zalo-*'                                                                 # the three timers
```

## What `fleet generate` writes

`za fleet generate --out <dir> [accounts...]` (options in [Fleet & CRM](Fleet-&-CRM#fleet-generate)) writes, and prints the install steps with the paths it used (`--json`: `install`):

| File | Installed to | What it is |
|---|---|---|
| `zalo-mcp@.service` | `/etc/systemd/system/` | one daemon per account; `RestartPreventExitStatus=3 4`, `ReadWritePaths` = the config dir (plus a data or media dir set by `--data-dir` / `--media-dir`), `MemoryMax=600M` |
| `credentials.conf` | `zalo-mcp@.service.d/`, `zalo-mcp-purge.service.d/`, `zalo-backup.service.d/` | `LoadCredentialEncrypted=zalo-storage-passphrase:/etc/zalo-mcp/storage-passphrase.cred` (passphrase provider only) |
| `zalo-mcp-purge.service` / `.timer` | `/etc/systemd/system/` | `fleet purge --yes` hourly at a random minute, `Persistent=true`: the quota and retention purge for stopped accounts |
| `zalo-fleet-check.service` / `.timer` | `/etc/systemd/system/` | `fleet status --check` every 5 minutes; add `OnFailure=` to be told |
| `zalo-backup.service` / `.timer` | `/etc/systemd/system/` | nightly at 03:00: `db backup` and `keyring.json` per account, then the config dir without databases, media and runtime files; 14 days kept in `/var/backups/zalo` |
| `common.env` | `/etc/zalo-mcp/` (600) | `ZALO_MCP_HOST=127.0.0.1`, `ZALO_MCP_CONFIRM_MODE=agent`, `ZALO_FLEET_SUPERVISOR=systemd`, `ZALO_LOG_LEVEL=info`, `ZALO_START_JITTER=30`, `ZALO_CONNECT_SLOTS=16`, and with `--domain` `ZALO_MCP_TRUSTED_PROXIES=127.0.0.1` |
| `accounts/<ownId>.env` | `/etc/zalo-mcp/accounts/` (600) | port, a **new token** (kept on a re-run; `--rotate-tokens` renews), and with `--domain` `ZALO_MCP_PUBLIC_URL=https://<domain>/a/<ownId>` |
| `home.env` | `/home/zalo/.zalo-agent-cli/.env` (600) | machine paths, read by every command run as `zalo` |
| `storage.json` | `/home/zalo/.zalo-agent-cli/` (600) | the key provider (`--provider`); merge into a file you already have |
| `za` | `/usr/local/bin/` (755) | the CLI as the service user |
| `zalo-fleet-polkit.rules` | `/etc/polkit-1/rules.d/50-zalo-fleet.rules` | lets `zalo` start, stop and restart `zalo-mcp@*` and nothing else |
| `zalo-policy-audit.logrotate` | `/etc/logrotate.d/zalo-policy-audit` | weekly rotation of `policy-audit.log` |
| `Caddyfile` (with `--domain`) | `/etc/caddy/Caddyfile` | TLS, `/a/<ownId>/` per account, `/zalo/qr/*` to the QR port, admin and metrics 404, no compression on media links, 310 s read timeout for `/events/wait` |
| `fleet.json` | the config dir | the port table: a port is assigned once and never moved |

Tokens are generated at mode 600 and never printed. The sample `journald.conf.d/zalo.conf` (journal cap 500 MB, a month) is not generated: copy it from the sample folder.

## Key provider: the storage passphrase

Everything at rest is sealed under a per-account key, and that key is wrapped by a **key provider** ([Security](Security)). A VPS has no desktop keyring, and a server never falls back to plaintext, so pick one before the first 3.0 command:

- **`passphrase` (recommended for a VPS, `fleet generate`'s default).** The passphrase lives in your password manager and, on the VPS, only as `/etc/zalo-mcp/storage-passphrase.cred`, encrypted by root under the host key. At each start systemd decrypts it into `$CREDENTIALS_DIRECTORY`, where the provider finds it with no setting. A backup opens on a new machine with the same passphrase.
- **Why not the `systemd-creds` provider:** it needs the service user itself to decrypt; on systemd 255, which Ubuntu 24.04 ships, only root can decrypt with the host key (`systemd-creds --user` arrived in 256). Through `LoadCredentialEncrypted=`, systemd (root) does the decryption, which works for `User=zalo` from systemd 250.
- **`kms`** (a cloud KMS key per tenant through the instance role): use case e, see [Fleet & CRM](Fleet-&-CRM#use-case-sample-sets).
- `fleet generate --provider passphrase|systemd-creds|kms|none` wires the one you choose.

## Logging in on a headless box

**SSH tunnel (recommended).** The QR page listens on the VPS itself (`127.0.0.1`):

```bash
ssh -L 18927:127.0.0.1:18927 admin@your-vps     # on your computer, keep it open
za login                                         # on the VPS
# QR available at: http://localhost:18927/qr (this machine only)
```

Open `http://localhost:18927/qr` and scan with **Zalo app > QR scanner**. An account with a trusted device is asked for a second QR after the first; the page switches to it. The page then says whether the login worked; an expired code is replaced with **Get a new code** (or Enter in the terminal). See [Login & Logout](Login-&-Logout).

**A one-time public link.** `za login --public-url https://zalo.example.com` prints `https://zalo.example.com/zalo/qr/<token>`: a 128-bit token that lives only while a code is on screen. The generated Caddyfile routes `/zalo/qr/*` to the QR port (18927 unless `--qr-port`). The tunnel stays the safer way.

**`--qr-url`** opens the page to the network as `http://<public-ip>:<port>/qr` (it looks the IP up only then; it tries 18927, 8080, 3000, 9000). The QR is a login token: anyone who reaches the page before it expires logs in as the account. Avoid it.

After a QR login, `login` reads the phone's **"sync messages to this device"** tick and, when ticked, restores the history at once with no tap (`--no-sync` only reports; `--sync-days <n>` limits it). A re-login of an account saved here keeps its device id, so Zalo's offline queue for it survives; a new device starts with an empty queue and is told which `sync --from <date>` to run. Details: [Login & Logout](Login-&-Logout) and [Local Cache & Sync](Local-Cache-&-Sync).

**Credentials from another machine.** `zalo-agent account export --output ./creds.json --yes` (guarded: it writes a plaintext login; exit 2 without `--yes`), copy it over, `za login --credentials /path/creds.json`, then delete the file. This moves the login only, **not the history**: to keep history and media, copy the home instead ([below](#moving-from-a-windows-259-home)).

## Presence on a server (engine 3.0)

`mcp start --http` and `listen --daemon` run **on-demand** by default: the Zalo socket is held only while something needs it (a tool call, a wait, a CRM lease, a CLI request routed to the daemon, `presence wake`) and parks after 5 idle minutes. What arrives while parked comes back from Zalo's offline queue on the next connect, and webhooks and waits get it then, flagged `catchUp: true`. **Real-time webhooks need `presence.mode: "always-on"`** for that account (`mcp-config.json` `accounts.<ownId>.presence`, `ZALO_PRESENCE_MODE_<ownId>`, or the runtime policy). A parked account shows as `idle` in `fleet status` (never `down`), and `/ready` stays 200.

`ZALO_CONNECT_SLOTS=16` (in `common.env`) caps how many daemons on the machine wake at once (a slot until the first catch-up, at most 60 s; `ZALO_CONNECT_SLOT_WAIT`, default 120 s). `ZALO_START_JITTER=30` and `ZALO_LOGIN_SLOTS` spread start-up logins. Everything else: [Presence](Presence).

## When a daemon stops serving

| What happened | On-demand daemon (default) | Always-on daemon |
|---|---|---|
| Another session of the **same saved login** took the socket (a second copy of these credentials) | stays up as **`yielded`**, refuses requests with `YIELDED`; close the other session, then `za presence resume --yes` | exits **3** |
| Zalo keeps refusing the saved login (for example the account was logged into Zalo in a browser) | stays up as **`signed_out`**, refuses requests with `SIGNED_OUT`; add the account again by QR | the same; `ZALO_EXIT_ON_SIGNED_OUT=1` makes either mode exit **4** instead |
| Zalo maintenance | waits it out (`maintenance`) | the same |

The unit keeps `RestartPreventExitStatus=3 4`: a restart would only evict the other session again, or be refused again, so the unit stays down, shows in `systemctl --failed`, and the fleet-check timer fails. Read `journalctl -u zalo-mcp@<ownId>` before starting it. Every state change is an `account_state` event (webhook, `/status`, `za presence status`).

## Operating

- **Health:** `za fleet status` (states `ok`, `idle`, `degraded`, `starting`, `maintenance`, `relogin`, `yielded`, `kicked`, `signed_out`, `down`, `unresponsive`, `stopped`); the check timer runs `fleet status --check`, which fails a yielded or signed-out account and says what to do. `/ready` is 503 while yielded or signed out. Scrape and alert samples: `docs/config-samples/monitoring/` (the `ZaloSocketDown` alert skips idle accounts).
- **Login end:** a QR login lasts about 90 days and Zalo never renews it. `za fleet status` shows `LOGIN ENDS` per account; the check timer warns from 14 days and **fails from 7 days** with `log in again by <date>: za --account <id> login, then za fleet restart <id>`, so the account shows in `systemctl --failed` a week ahead. The daemons also send a `session_expiring` webhook event at 14, 7, 3 and 1 days, and the `ZaloSessionEndingSoon` / `ZaloSessionEndingNow` alert rules fire at 14 and 3 days. Renew over the SSH tunnel: `ssh -L 18927:127.0.0.1:18927 <vps>`, then `za --account <id> login` (the device id is kept, so Zalo's offline queue survives).
- **Logs:** `journalctl -u 'zalo-mcp@*'`. `ZALO_LOG_LEVEL=info`; never `debug` on a server (it logs message text). `ZALO_LOG_FORMAT=json` suits a log shipper.
- **Backups:** nightly into `/var/backups/zalo`: `<ownId>-<time>.db` (an encrypted `db backup`), `<ownId>-<time>.keyring.json`, `config-<time>.tgz`; 14 days kept. Copy them off the machine. **None opens without the passphrase**, which is not in the backup. Restore: a new VPS set up through step 4 with the **same** passphrase, the config tar unpacked into `/home/zalo`, each `.db` copied to `accounts/<ownId>/zalo.db`, then step 6.
- **Upgrade:** `sudo npm install -g @ardennguyen/zalo-agent-cli@<new>`, restart one account, check it, then the next (self-heal fills the restart window).
- **Retention and quotas:** `za --account <ownId> policy set retention.media 180d` (or `retention` in `storage.json`); the daemons and the purge timer apply it. See [Policy & Quotas](Policy-&-Quotas).
- **A webhook receiver that goes down loses nothing:** the outbox is queued on disk (encrypted) and retried (`za mcp webhook status`).

## Moving from a Windows 2.5.9 home

Copying a **2.5.9** home keeps each account's history, media and device identity (the phone keeps seeing the same device): a 2.5.9 home is plaintext, and the VPS seals it under its own passphrase on the first run. The full recipe is [`MIGRATE.md`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/use-cases/c-vps-few-accounts/MIGRATE.md); in short:

1. Set the VPS up through step 4 (do not log in there). **Run no 3.0 command on Windows before the copy**: it would seal the files with DPAPI, which does not open elsewhere. If Windows already ran 3.0, re-wrap its keys for the same passphrase first: `zalo-agent account security provider passphrase --passphrase-file <file>`.
2. **Stop everything on Windows** (`listen --stop`, `mcp start --stop`, Claude clients, any `zalo-mcp` service, Zalo browser tabs) and **back up `%USERPROFILE%\.zalo-agent-cli`**.
3. Pack only `accounts.json`, the accounts' `credentials\cred_<ownId>.json` and `accounts\<ownId>` folders (without `daemon.lock`, `daemon-channel.json`, `qr.png`), encrypt the archive (`7z -p -mhe=on` or `age -p`), copy it over.
4. On the VPS: unpack into `/home/zalo/.zalo-agent-cli`, `chown -R zalo:zalo`, then `za account list`, `za account security migrate --all` (about 1 s per 20 MB; needs about 1.1× the database in free disk), `za account security status --all`, then step 6.
5. On Windows, drop the saved logins **without ending them**: `zalo-agent logout --no-remote --account <ownId> --yes` (a plain `logout` would end the session the VPS now uses).

> [!CAUTION]
> Two copies of the same saved login must never run at once: they kick each other off. Run each account in one place only. Zalo may also challenge a login that moves from a home address to a datacenter: if an account goes `signed_out`, `za login` it again on the VPS; its history stays.

## Without systemd: pm2

```bash
npm install -g pm2
pm2 start "zalo-agent listen --account <ownId> --webhook https://crm.example.com/hooks/zalo --no-self" --name zalo-listener --stop-exit-codes 3 4
pm2 startup && pm2 save
```

A foreground `listen` (what pm2 runs) is always-on: it prints to stdout. For an MCP server under pm2, keep the token in an env file (`zalo-agent --env-file /path/server.env mcp start --account <ownId>`, with `ZALO_MCP_HTTP_PORT` and `ZALO_MCP_AUTH_TOKEN` in it), never `--auth <token>` on the command line. `--stop-exit-codes 3 4` matches the unit's `RestartPreventExitStatus`.

## Restoring history on a headless box

[`za sync`](Local-Cache-&-Sync) fills `zalo.db` with messages that predate the server. A phone-backed restore needs a tap on the phone unless it was ticked at login; run it while the phone's owner expects the prompt. **Leave the daemon running**: `sync` runs its stages on the daemon's own socket, which keeps capturing live messages.

```bash
za sync --from 2026-09-01
```

> [!WARNING]
> Do **not** stop the daemon around a sync. Its downtime opens a fresh coverage gap, the very thing the sync was meant to close.

## OA webhook listener

```bash
pm2 start "zalo-agent oa listen -p 3000 -s <OA_SECRET>" --name zalo-oa
```

OA webhooks need an HTTPS URL on a verified domain: put the reverse proxy in front. **OA access tokens expire in about 25 hours.** A call made after that refreshes the token once with the stored refresh token; a listener that makes no calls keeps the pair fresh with a cron refresh (`0 */12 * * * zalo-agent oa refresh --oa-id default`). See [Official Account](Official-Account).

## Ports

| Port | Used by | Exposed |
|------|---------|---------|
| 443, 80 | Caddy | yes |
| 3901, 3902, … (`fleet ports`; default base 3900) | one MCP HTTP server per account | no, `127.0.0.1` behind Caddy |
| 3899 | the fleet controller (`fleet serve`) | no, loopback or an admin host |
| 18927 (or `--qr-port`; with `--qr-url` 18927 / 8080 / 3000 / 9000) | QR login page | no: SSH tunnel, or `/zalo/qr/*` through Caddy |
| 3456 | OA OAuth callback | while `oa login` runs |
| 3000 | OA webhook listener (default) | behind the proxy |

See also: [Configuration](Configuration), [Security](Security), [Presence](Presence), [Fleet & CRM](Fleet-&-CRM), [Multi-Account & Proxy](Multi-Account-&-Proxy).
