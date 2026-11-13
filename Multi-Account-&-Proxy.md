# Multi-Account & Proxy

Each Zalo account can be bound to its own dedicated proxy (1:1 mapping).

```bash
# Login with proxy
zalo-agent account login --proxy "http://user:pass@proxy:8080" --name "Shop A"

# Another account, different proxy
zalo-agent account login --proxy "http://user:pass@proxy2:8080" --name "Shop B"

# List accounts (passwords always masked)
zalo-agent account list

# Switch default active account
zalo-agent account switch <ownerId>
```

The account's proxy is used for everything it does: logins, requests, the live socket, history restores and media downloads. See [Accounts](Accounts) for every `account` command.

## Running Multiple Accounts Concurrently

`account switch` updates the default active account in `accounts.json`. When running several accounts at the same time (several `listen` daemons, several MCP servers, or concurrent CLI scripts), pass `--account <ownerId>` (or set `ZALO_ACCOUNT=<ownerId>`) to pin each process to an exact registered account without touching `accounts.json`:

```bash
# Two independent listeners at the same time
zalo-agent listen --account <ACCOUNT_A> -w https://crm.example.com/webhook/a
zalo-agent listen --account <ACCOUNT_B> -w https://crm.example.com/webhook/b

# One-shot commands routed to a specific account (they use its running daemon when one is up)
zalo-agent --account <ACCOUNT_A> msg send <THREAD_ID> "From Shop A"
```

**Two MCP servers on separate ports.** Keep each port and token in the environment, never `--auth <token>` on a command line (`ps` and the shell history show it). One `.env` can hold both, with the per-account suffix:

```bash
# ~/.zalo-agent-cli/.env (mode 600)
ZALO_MCP_HTTP_PORT_<ACCOUNT_A>=3847
ZALO_MCP_AUTH_TOKEN_<ACCOUNT_A>=<64 hex characters>
ZALO_MCP_HTTP_PORT_<ACCOUNT_B>=3848
ZALO_MCP_AUTH_TOKEN_<ACCOUNT_B>=<another 64 hex characters>
```

```bash
zalo-agent mcp start --account <ACCOUNT_A>
zalo-agent mcp start --account <ACCOUNT_B>
```

Or one env file per account with `--env-file <path>` (the layout `fleet generate` writes: `/etc/zalo-mcp/accounts/<ownId>.env`). Make a token with `openssl rand -hex 32`. See [Configuration](Configuration).

> One account runs in **one** place. `listen` and `mcp start` cannot both hold the same account (Zalo allows one socket per login), and two copies of the same saved login on two machines kick each other off. Different accounts run side by side freely.

## Operating a Fleet

From a handful of accounts up, use the `fleet` commands: a port table (`fleet ports`), one status table (`fleet status`, `--check` for a timer), batched `fleet start|stop|restart` that drive systemd units when the account has one, `fleet purge` for the quota and retention timer, `fleet generate` for the systemd units, env files with a token each, the `za` helper, the timers and a Caddyfile, and `fleet serve`, the fleet controller a CRM uses to add accounts by QR and start, stop or remove them. All of it is on [Fleet & CRM](Fleet-&-CRM); a step-by-step VPS is on [VPS Setup](VPS-Setup).

Start-up spreading for many accounts on one machine: `ZALO_START_JITTER=30` (random wait before each login), `ZALO_LOGIN_SLOTS=3` (at most three logging in at once) and, with on-demand [presence](Presence), `ZALO_CONNECT_SLOTS=16` (at most 16 waking at once).

## Important

- **Zalo keeps one web login per account.** The CLI or server is that login: logging the same account into Zalo in a browser signs it out. Use the phone or Zalo's desktop app beside it.
- **Device id.** The first QR login of an account here gets a new device id (imei); a QR **re-login** of an account saved here keeps it, so Zalo's offline queue for it survives. Each new device adds an entry on the phone's device list, and the older web entry is logged out: that is expected. See [Login & Logout](Login-&-Logout).
- Use **1 dedicated proxy per account**: sharing proxies risks both accounts being flagged.
- Supported: `http://` and `https://` proxies (HTTP CONNECT). A `socks5://` URL is refused at login.
- Proxy passwords are **never** displayed: always masked as `***`.
