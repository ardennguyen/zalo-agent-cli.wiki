# VPS / Headless Setup

## Option A: QR via browser (recommended)

```bash
zalo-agent login
# Output: QR available at http://your-vps-ip:18927/qr
```

Open the URL in your browser, scan with **Zalo app > QR Scanner**.

> Server auto-detects public IP and tries ports 18927, 8080, 3000, 9000.
> Make sure at least one port is open in your firewall.

## Option B: Export/import credentials

```bash
# On local machine
zalo-agent login
zalo-agent account export --output ./creds.json

# Transfer to server
scp ./creds.json user@server:~/

# On server (no QR needed)
zalo-agent login --credentials ~/creds.json
```

Set `chmod 600 creds.json`, never commit it, and delete it from the server once the login succeeds — it contains live session tokens.

## Running services on a VPS

### Listener (webhook forwarding)

```bash
npm install -g pm2
pm2 start "zalo-agent listen --webhook https://your-n8n/webhook/zalo --no-self" --name zalo-listener
# For multiple accounts on one VPS, pin each process with --account <ACCOUNT_ID>:
# pm2 start "zalo-agent listen --account <ACCOUNT_ID> --webhook https://your-n8n/webhook/zalo --no-self" --name zalo-listener-a
pm2 startup && pm2 save
```

### MCP server (remote AI agents)

```bash
zalo-agent mcp start --http 3847 --auth "$(openssl rand -hex 32)" --host 0.0.0.0
```

> `listen` and `mcp start` **cannot run at the same time on one account** — Zalo allows only one WebSocket per account. However, multiple accounts **can** run concurrently on the same machine by passing `--account <ACCOUNT_ID>` (and distinct `--http` ports for MCP).
> Never bind `--host 0.0.0.0` without `--auth`. See [MCP Server](MCP-Server) and [Security](Security).

### OA webhook listener

```bash
pm2 start "zalo-agent oa listen -p 3000 -s <OA_SECRET>" --name zalo-oa
```

OA webhooks need an HTTPS URL on a verified domain — put a reverse proxy (nginx, Caddy, Cloudflare) in front. See [Official Account](Official-Account).

> [!IMPORTANT]
> **OA access tokens expire in ~25 hours.** A long-running listener will start failing with error `-216` about a day after you start it. Refresh on a cron:
> ```bash
> 0 */12 * * * zalo-agent oa refresh --oa-id default >/dev/null 2>&1
> ```

## Restoring history on a headless box

[`zalo-agent sync`](Local-Cache-&-Sync) populates `zalo.db` with messages that predate the listener. It needs someone to tap a confirmation **on the phone** that owns the account, so it works over SSH but is not unattended: run it when the phone's owner is expecting the prompt.

**Leave the daemon running.** A `listen` (or `mcp start`) daemon publishes a sync channel, and `sync` performs the restore on that daemon's own socket — it keeps capturing live messages throughout.

```bash
zalo-agent sync --from 2026-09-01   # confirm "ĐỒNG BỘ NGAY" on the phone
```

> [!WARNING]
> Do **not** stop the listener around a sync. The old `pm2 stop` → sync → `pm2 start` recipe is actively harmful: the daemon's downtime opens a fresh coverage gap, which is the very thing the sync was meant to close.

## Many accounts and monitoring (engine 2.5.6+)

- **Supervisor files:** `zalo-agent fleet generate --out <dir>` writes the systemd template unit (`zalo-mcp@<ownId>`), env files with a generated token per account, and a Caddyfile. See [Multi-Account & Proxy](Multi-Account-&-Proxy) and [Configuration](Configuration).
- **Monitoring:** `GET /ready` (200 only while the Zalo socket is up), `/status` and `/metrics` (Prometheus, behind the token), `zalo-agent fleet status --check`. Scrape and alert samples: `docs/config-samples/monitoring/`.
- **Logs:** `ZALO_LOG_LEVEL=info` (default) keeps a busy daemon's `daemon.log` to state changes; it rotates at 50 MB (`ZALO_LOG_MAX_SIZE`, `ZALO_LOG_KEEP`), and `ZALO_LOG_FORMAT=json` suits a log shipper.
- **A receiver that goes down loses nothing:** the webhook is queued on disk and retried (`zalo-agent mcp webhook status`).

## Firewall

| Port | Used by |
|------|---------|
| 18927 / 8080 / 3000 / 9000 | QR login HTTP server (first free one wins; override with `--qr-port`) |
| 3847 | MCP HTTP transport (default) |
| 3456 | OA OAuth callback server |
| 3000 | OA webhook listener (default) |

See also: [Configuration](Configuration) for ready-to-copy `.env`, `mcp-config.json`, systemd and reverse-proxy files per setup.
