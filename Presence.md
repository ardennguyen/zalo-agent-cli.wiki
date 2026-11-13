# Presence (on-demand socket)

A Zalo account has **one** live socket. A daemon (`mcp start`, `listen`) that holds it all day keeps the account's one web session busy for nobody, and on a server with many accounts every one of them stays connected. Since engine 3.0.0 a server daemon holds the socket **only while something needs it**, and lets it go (parks) when nothing does. This is *on-demand presence*.

> **Zalo facts.** Zalo keeps **one web login per account**. Logging the account into Zalo in a browser (a QR login) signs the server out: the daemon goes `signed_out` and you add the account again by QR. To read along beside the server, use the **phone** or **Zalo's desktop app**, which are separate logins and coexist with it. Each QR login adds a device entry on the phone and logs the older web entry out; that is expected.

## Which daemons run on-demand

| Daemon | Default mode | Why |
|--------|--------------|-----|
| `mcp start --http` (also `-d`) | **on-demand** | Its clients come and go (a CRM, remote agents) |
| `listen -d` / `listen --daemon` | **on-demand** | It runs in the background |
| `mcp start` over stdio | always-on (forced) | The server lives as long as its client |
| `listen` in the foreground | always-on (forced) | It prints events to stdout as they arrive |

The forced cases ignore every setting. For the other two, `presence.mode: "always-on"` gives the pre-3.0 behavior (the socket stays connected).

> **Real time needs always-on.** While the socket is parked, nothing arrives live: what was sent meanwhile comes back from Zalo's offline queue at the next connect, and is then delivered to webhooks, waits and the MCP buffer flagged **`catchUp: true`**. A `listen -d` with a webhook, or an `mcp start --http` that must push every message the moment it arrives, should run **always-on** (`ZALO_PRESENCE_MODE=always-on`, or the policy), or at least set `presence.catchUpEvery`.

## What holds the socket

Anything that needs the socket opens a **hold** and closes it when done. While any hold is open the socket stays up; a hold opened while parked **wakes** it.

| Hold | Opened by |
|------|-----------|
| tool | An MCP tool call (see the classes below) |
| wait | `zalo_wait_for_message`, `GET /events/wait`, `mcp wait` (while it waits; `presence.waitHoldsSocket`) |
| lease | A CRM lease (`POST /zalo/presence/leases`) |
| channel | A CLI command routed to the daemon over its loopback channel: an upload, a `sync` stage, … |
| stage | A sync stage running in the daemon |
| start | The start-up catch-up (`presence.connectOnStart`) |
| pulse | A periodic catch-up (`presence.catchUpEvery`, off by default) |
| manual | `presence wake` |

**Park.** After `presence.idleTimeout` (5 min) with no hold, and never sooner than `presence.minConnected` (60 s) after the socket came up, the socket closes on purpose. The daemon keeps running: its lock, session, HTTP port, daemon channel and API all stay. Delivered receipts are flushed first, and a stage never parks halfway.

**Wake.** The next hold opens a new socket on the same session (no new login) and runs the catch-up from Zalo's offline queue, as on any connect.

**Hysteresis.** More than `presence.maxWakesPerHour` (12) wakes in a rolling hour doubles the idle timeout for each wake over the limit, up to an hour; a quiet hour brings it back.

**Start-up.** With `presence.connectOnStart` (default on) the daemon connects once at start, catches up, then parks.

### The parked window is a planned gap

A parked window is filed as a coverage gap with reason **`idle`**. It is planned: the next connect's catch-up closes it from Zalo's offline queue, and health, `fleet status` and the gap warnings do not alarm on it. What the queue no longer holds becomes a real gap, **`idle-evicted`**, printed with the `zalo-agent sync --from <date>` command that restores it from the phone. See [Local Cache & Sync](Local-Cache-&-Sync).

**`--no-self-heal` is refused with on-demand** at start (the catch-up is the only way a parked window comes back). With always-on it still works. A policy that switches a `--no-self-heal` daemon to on-demand is refused and logged; the daemon stays always-on.

## MCP tools while the socket wakes

Each MCP tool has a class that says what a call does when the socket is parked or waking:

| Class | Tools | While waking |
|-------|-------|--------------|
| none | Sends of text, links and cards; lookups; every plain request (most tools) | Runs at once; the wake runs beside it |
| fresh | `zalo_get_messages`, `zalo_get_history`, `zalo_search_messages`, `zalo_list_conversations`, `zalo_coverage` | Waits up to `presence.warmWait` (10 s) for the connect and its catch-up, then answers anyway, with a `presence: {state, catchUp, coveredUntil}` block when still warming |
| socket | `zalo_sync`, `zalo_forward_message`, `zalo_send_message` with a file or video | Waits up to `warmWait`, then fails with the retryable **`WARMING`** and `retryAfterSec` (2–30 s) |
| wait | `zalo_wait_for_message` | Holds the socket while it waits |

CLI requests over the daemon channel behave as **socket** calls. Every class is refused while the account is **yielded** (`YIELDED`) or **signed out** (`SIGNED_OUT`); the one call let through is `zalo_profile` `presence_resume`. A refusal reads `Error: <CODE>: <what to do>`.

## The `presence` commands

All four talk to the account's running daemon over its loopback channel; none opens a socket itself. `--account <id>` picks the account (global flag). A daemon that is always-on says so: `status` reports `always-on`, and `wake` / `park` / `resume` exit 1 (nothing to do).

| Command | Description |
|---------|-------------|
| `presence status` | Mode, state (`parked`, `waking`, `connected`, `parking`, `yielded`, `signed-out`), open holds by kind, when it parks next (`idleAt`), the effective idle timeout, wakes in the last hour, `lastWakeMs`, `lastCatchUpMs`, metered connected and wait time, lease count. With no daemon: `running: false` |
| `presence wake` | Open the socket now (a short manual hold; it parks again after the idle timeout) |
| `presence park` | Close the socket now (not sooner than `minConnected`, nor while another hold is open; `parked: false` says it did not) |
| `presence resume -y, --yes` | Take the account back after a yield. **Guarded:** without `--yes` it does nothing and exits 2; `--dry-run` shows what it would do |

```bash
zalo-agent presence status
zalo-agent --json presence status
zalo-agent presence wake
zalo-agent presence resume --dry-run
zalo-agent presence resume --yes
```

## Yielded: another session of this login took the socket

A **kick** is Zalo closing the socket because another session of the **same login** took it (a second copy of these credentials, a second tab of the same browser; close code 3000). Two clients that each reconnect would evict each other forever, so nothing reconnects on its own.

- **On-demand** (default `presence.onKick: "yield"`): the daemon **stays up** in **`yielded`**. It sends an `account_state` `yielded` event (webhook, MCP buffer, `listen` output, `/status`, `presence status`) and refuses every tool call, lease, wait and CLI request with **`YIELDED`** and what to do.
- **Always-on**, or `presence.onKick: "exit"`: the daemon exits with **code 3** as before (`kicked` is said just before), leaving `kicked.json` for `fleet status`.

Only the user takes a yielded account back, after closing the other session:

| Where | How |
|-------|-----|
| CLI | `zalo-agent presence resume --yes` |
| Admin API (the account's MCP server) | `POST /zalo/admin/presence/resume` |
| Fleet controller | `POST /zalo/admin/accounts/<ownId>/presence/resume` |
| MCP | `zalo_profile` action `presence_resume` (asked first: `confirm` / `dryRun`, as `confirmMode` says) |

## Signed out: Zalo refuses the saved login

When Zalo keeps refusing the saved login (most often: the account was QR-logged into Zalo in a browser somewhere, which takes the one web login), the daemon lets the socket go, **never retries**, and stays up in **`signed_out`**: every request is refused with **`SIGNED_OUT`** ("add the account again by QR"), while its API, status and the fleet controller's QR re-add keep working. This holds in both modes. Add the account again with `zalo-agent login` (or the fleet controller's QR add) and restart the daemon.

`ZALO_EXIT_ON_SIGNED_OUT[_<ownId>]=1` makes the daemon exit **4** instead. The shipped systemd unit's `RestartPreventExitStatus=3 4` is unchanged.

## Settings

Presence keys are **live**: a policy change applies at once (a switch to always-on holds the socket now; a switch to on-demand starts the idle clock). Precedence, lowest first: built-in defaults < `mcp-config.json` `presence` block < `accounts.<ownId>.presence` < environment < [runtime policy](Policy-&-Quotas) (tenant < user < account).

| Key | Default | Meaning |
|-----|---------|---------|
| `presence.mode` | `on-demand` | `on-demand` or `always-on` |
| `presence.idleTimeout` | `5m` | No demand for this long parks the socket (at least `30s`) |
| `presence.minConnected` | `60s` | Never parks sooner after a connect |
| `presence.maxWakesPerHour` | `12` | Over it, the idle timeout doubles per wake (up to 1 h) |
| `presence.warmWait` | `10s` | How long a `fresh` or `socket` call waits for a waking socket |
| `presence.connectOnStart` | `true` | One catch-up at start, then park |
| `presence.catchUpEvery` | `off` | A periodic catch-up while parked (e.g. `6h`; at least `5m`), spread per account |
| `presence.maxLeases` | `64` | CRM leases per account (429 above) |
| `presence.leaseTtl` | `90s` | A lease's TTL when it names none |
| `presence.leaseTtlMax` | `600s` | The longest TTL a lease may ask for |
| `presence.waitHoldsSocket` | `true` | A pending wait holds the socket |
| `presence.onKick` | `yield` | `yield` (stay up, wait for a resume) or `exit` (code 3) |
| `presence.alwaysOn.maxPerUser` | `1` | Always-on accounts one user may have (tenant or user policy) |
| `presence.alwaysOn.maxPerTenant` | none | Always-on accounts in one tenant (tenant policy) |

| Environment | Meaning |
|-------------|---------|
| `ZALO_PRESENCE_MODE[_<ownId>]` | `on-demand` or `always-on` |
| `ZALO_PRESENCE_IDLE_TIMEOUT[_<ownId>]` | The idle timeout (`5m`, `90s`, …) |
| `ZALO_EXIT_ON_SIGNED_OUT[_<ownId>]=1` | Exit 4 on a refused login instead of staying up `signed_out` |
| `ZALO_CONNECT_SLOTS[_<ownId>]` | How many daemons on this machine may wake at once (0–64; default 0, no cap; the fleet samples use 16). A wake holds a slot until its first catch-up, at most 60 s |
| `ZALO_CONNECT_SLOT_WAIT[_<ownId>]` | Seconds a wake waits for a slot before going ahead anyway (default 120) |

> `listen -d` reads the environment and the runtime policy, not `mcp-config.json` (which belongs to `mcp start`).

```bash
# One always-on account, the rest on-demand
ZALO_PRESENCE_MODE_<ownId>=always-on
# Through the runtime policy (applied at once to the running daemon)
zalo-agent policy set presence.mode always-on
zalo-agent policy set presence.idleTimeout 15m
```

### The always-on cap

`presence.alwaysOn.maxPerUser` (default 1) and `presence.alwaysOn.maxPerTenant` cap how many accounts of one user or tenant may be always-on. A policy write that goes over a cap, or a lowered cap, sets the **oldest** always-on account back to on-demand (an account-level write by `presence-cap`, listed in the reply's `demoted` and in the audit log). `GET /zalo/admin/presence/always-on` lists the always-on accounts per user and tenant against their caps. See [Policy & Quotas](Policy-&-Quotas).

## CRM leases

A CRM says "a person has this inbox open, keep the account connected" with a lease on the account's own MCP HTTP server, behind the agent's bearer token (the one `/events/wait` takes):

| Request | Reply |
|---------|-------|
| `POST /zalo/presence/leases` `{holder, ttlSec?}` | `201 {leaseId, expiresAt, state}`; wakes the socket |
| `PUT /zalo/presence/leases/<leaseId>` `{ttlSec?}` | `200` renewed; `404` once expired |
| `DELETE /zalo/presence/leases/<leaseId>` | `204` released |
| `GET /zalo/presence` | Mode, state, holds and lease **counts** (never a holder) |

- `holder` is the CRM's opaque id (`A-Z a-z 0-9 _ -`, up to 64), never logged or returned.
- TTL 90 s by default, 15–600 s; renew every ttl/3. At most 64 per account (`429`).
- Leases live in memory: a restart drops them, and the next renew's `404` tells the CRM to create a new one.
- A yielded or signed-out account refuses a lease with `409` and `code` `YIELDED` / `SIGNED_OUT`.
- On an always-on daemon a lease is accepted and holds nothing (the socket is up anyway).

The fleet controller relays `POST /zalo/admin/accounts/<ownId>/presence/wake|park` too. See [Fleet & CRM](Fleet-&-CRM).

## `account_state` events

`listen` and `mcp start` say where an account stands, once per change. Every change goes to the webhook, the log and `/status`; a park and the wake that ends it (`idle`, then its `connecting` and `connected`) stay out of the MCP buffer, so a `zalo_wait_for_message` or `mcp wait` on a parked account is not answered by the wake it caused:

```json
{"event": "account_state", "accountId": "<ownId>", "state": "yielded", "previous": "connected", "at": "<epoch ms>", "detail": {"presence": "on-demand"}}
```

| State | Meaning |
|-------|---------|
| `idle` | The daemon runs and its socket is parked; it wakes on demand |
| `connecting` | A socket is being opened (a start, a wake, a drop being retried) |
| `connected` | The socket is up |
| `kicked` | Another session took the account; said just before exit 3 (always-on, or `onKick: "exit"`) |
| `yielded` | On-demand: another session of the same login took the socket; requests refused until `presence resume` |
| `login_needed` | Zalo refused the session, the daemon logs in again |
| `signed_out` | Zalo keeps refusing the saved login; requests refused until a QR re-add |
| `maintenance` | Zalo is in maintenance; the daemon waits |
| `stopped` | No process for the account (said by the fleet controller only) |

The event goes to `listen`'s output, JSONL and webhook, the MCP webhook and buffer (a system event, like `storage_quota`), `/status` (`accountState`) and the fleet controller's `GET /events` SSE. It carries ids only, never a name.

## Health, readiness and metrics

On `mcp start --http` (see [MCP Server](MCP-Server)); `listen --status` prints the same health:

- `GET /ready` is **200 while parked** (`idle`: the process serves and wakes on demand) and **503 while yielded or signed out**.
- `/status` `socket.state` and `fleet status` show **`idle`** for a parked socket, never `down` (`fleet status --check` accepts it). `/status` carries a `presence` block (mode, state, holds, `idleAt`, `lastWakeMs`, `lastCatchUpMs`, metered time) and `accountState`.
- `/metrics`: `zalo_presence_state{state,mode}`, `zalo_presence_last_wake_seconds`, `zalo_presence_last_catch_up_seconds`, `zalo_presence_connected_seconds_total`, `zalo_presence_wakes_total`. The sample alert `ZaloSocketDown` skips idle accounts.

## See also

- [Listener](Listener) — `listen`, its events and exit codes
- [MCP Server](MCP-Server) — tools, `/events/wait`, health endpoints
- [Fleet & CRM](Fleet-&-CRM) — the fleet controller, QR add, CRM export
- [Policy & Quotas](Policy-&-Quotas) — the runtime policy that sets `presence.*`
- [VPS Setup](VPS-Setup) — systemd units and exit codes
