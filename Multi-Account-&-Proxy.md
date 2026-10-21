# Multi-Account & Proxy

Each Zalo account can be bound to its own dedicated proxy (1:1 mapping).

```bash
# Login with proxy
zalo-agent account login --proxy "http://user:pass@proxy:8080" --name "Shop A"

# Another account, different proxy
zalo-agent account login --proxy "socks5://user:pass@proxy2:1080" --name "Shop B"

# List accounts (passwords always masked)
zalo-agent account list

# Switch default active account
zalo-agent account switch <ownerId>
```

## Running Multiple Accounts Concurrently

`account switch` updates the default active account in `accounts.json`. When running multiple accounts at the same time (multiple `listen` daemons, multiple MCP servers, or concurrent CLI scripts), pass `--account <ownerId>` (or set `ZALO_ACCOUNT=<ownerId>`) to pin each process to an exact registered account without touching `accounts.json`:

```bash
# Run two independent listeners at the same time
zalo-agent listen --account <ACCOUNT_A> -w https://your-crm/webhook/a
zalo-agent listen --account <ACCOUNT_B> -w https://your-crm/webhook/b

# Or run two MCP servers on separate ports
zalo-agent mcp start --account <ACCOUNT_A> --http 3847 --auth <TOKEN_A>
zalo-agent mcp start --account <ACCOUNT_B> --http 3848 --auth <TOKEN_B>

# One-shot commands routed to a specific account (automatically uses its running daemon if up)
zalo-agent --account <ACCOUNT_A> msg send <THREAD_ID> "From Shop A"
```

## Operating a Fleet (engine 2.5.6+)

One account is one daemon, so a hundred accounts are a hundred of them, each with a port, a token and a unit. `zalo-agent fleet` does what would otherwise be scripted by hand:

```bash
zalo-agent fleet generate --out ./fleet --domain crm.example.com   # systemd unit, env files with a generated token each, port table, Caddyfile
zalo-agent fleet status                                            # one table: state, socket, last event, webhook queue, gaps, memory
zalo-agent fleet status --check                                    # exit 1 unless every account is serving (for cron)
zalo-agent fleet start --batch 5 --stagger 15 --env-dir /etc/zalo-mcp/accounts   # shuffled batches, a pause between them
zalo-agent fleet restart --unhealthy                               # only daemons that are down or not answering
zalo-agent fleet ports                                             # the port each account uses, assigned once and never moved
```

`fleet` needs no Zalo session: it reads files and asks each daemon over its loopback channel. Tokens are generated at mode 600 and never printed. A restart does not fix a webhook receiver, so `--unhealthy` leaves a backlog alone, and a bare `fleet restart` restarts nothing. To spread a restart without a supervisor, `ZALO_START_JITTER=30` waits a random 0–30 s before each login and `ZALO_LOGIN_SLOTS=3` lets at most three daemons on the machine log in at once. Hundreds of accounts need a proxy each; see [VPS Setup](VPS-Setup).

## Important

- Zalo enforces **1 account = 1 device** (IMEI). Each QR login auto-generates a unique IMEI.
- Use **1 dedicated proxy per account** — sharing proxies risks both accounts being flagged.
- Supported: `http://`, `https://`, `socks5://`
- Proxy passwords are **never** displayed — always masked as `***`.

