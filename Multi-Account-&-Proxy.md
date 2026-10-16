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

## Important

- Zalo enforces **1 account = 1 device** (IMEI). Each QR login auto-generates a unique IMEI.
- Use **1 dedicated proxy per account** — sharing proxies risks both accounts being flagged.
- Supported: `http://`, `https://`, `socks5://`
- Proxy passwords are **never** displayed — always masked as `***`.

