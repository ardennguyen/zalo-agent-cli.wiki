# Configuration cookbook — `.env`, `mcp-config.json` and the setups worth running

> **Status:** verified against `zalo-agent-cli` `3.0.0`. Every file shown here exists, ready to copy, under [`docs/config-samples/`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/), and `tests/unit/config-samples.test.js` holds each one to the code: every `mcp-config.json` key is one the loader merges, every environment variable is one a source file reads, and the CRM receiver verifies a signature produced by the real webhook sender. Vietnamese: [Cấu hình](Cấu-Hình).

> This page is the wiki copy of the engine's `docs/configuration.md`. Every runtime-policy key, the `policy` commands, the admin API, storage quotas and retention in depth: [Policy & Quotas](Policy-&-Quotas). On-demand presence: [Presence](Presence). Key providers and encryption at rest: [Security](Security). Many accounts with `fleet`: [Fleet & CRM](Fleet-&-CRM). The MCP tools, cursors and the server's endpoints: [MCP Server](MCP-Server).

Two kinds of file configure a server, and they answer different questions:

| File | Holds | Format |
|---|---|---|
| `.env` | **Where and how this process runs**: storage directories, host, port, tokens, TLS, webhook URL and secret. Anything per machine or per account, and anything secret | `NAME=value` lines |
| `mcp-config.json` | **What the server watches and how it behaves**: which threads, buffer sizes, notifications, OAuth consumers, per-account overrides | JSON |

Secrets belong in `.env` (mode `0600`), not in `mcp-config.json`, and never on the command line: **a flag is visible to every user on the machine in `ps`**, an environment variable is not.

---

## 1. Where each file lives, and who reads it

| Location | Read by | Use it for |
|---|---|---|
| `<CONFIG_DIR>/.env` — default `~/.zalo-agent-cli/.env` | **every** `zalo-agent` / `zalo-mcp` command on the machine, from any directory | per-machine settings: data directories, `ZALO_AGENT_NO_UPDATE_CHECK`, defaults for all accounts. [`env/config-dir.env`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/env/config-dir.env) |
| `--env-file <path>` (or `ZALO_ENV_FILE`) | that one command | a service's own file: `/etc/zalo-mcp/<name>.env`, a container's `--env-file`. [`env/lan-server.env`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/env/lan-server.env), [`env/internet-server.env`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/env/internet-server.env), [`env/crm-backend.env`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/env/crm-backend.env) |
| `./.env` in the working directory | any `zalo-agent` started from that directory | avoid: it silently changes behavior depending on where you `cd`. Never put secrets here |
| `zalo-mcp/.env` in the wrapper's folder | the `zalo-mcp` launcher, before it starts the engine | **ports only**: [`env/wrapper-folder.env`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/env/wrapper-folder.env) |
| a systemd `EnvironmentFile=`, a shell `export`, a container's `-e` | the process as a real environment variable | the same names; these always win over every file above |
| `<CONFIG_DIR>/mcp-config.json` | `mcp start` (and `mcp wait` / the tools it serves) | the shared base for every account on the machine |
| `mcp start --config <path>` | that server | a second config for one service. It must exist and be valid JSON, or the server **refuses to start** (a missing file would otherwise mean "watch every thread"). It replaces the base file and the per-account file below |
| `accounts.<ownId>` block inside `mcp-config.json` | the server for that account | per-account overrides in one file: [`mcp-config/multi-account.json`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/mcp-config/multi-account.json) |
| `<accountDir>/mcp-config.json` — `~/.zalo-agent-cli/accounts/<ownId>/` | the server for that account | a per-account file; refused at start if present but unreadable |
| `<CONFIG_DIR>/storage.json` | every command that reads or writes a saved login | the key provider and the dkey layer that protect the saved files (top level, or per account in `accounts.<ownId>`, e.g. a tenant KMS key in `accounts.<ownId>.kms.key`, which every command reads), and `rowMac.verifyOnRead` (`actions` (default) or `off`: whether an action checks the cached message it acts on against its row MAC) ([security.md](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/security.md)); the local cache's `retention.*` and `quota.*` (see [Storage quotas and retention](#storage-quotas-and-retention)) and `groups.onLeave` (see [Leaving a group](#leaving-a-group-groupsonleave)); no secret in it |

### Precedence

**Environment files** are merged without overwriting: the first source that defines a name wins, in this order: the real process environment, `--env-file`, `./.env`, `<CONFIG_DIR>/.env`. (`zalo-mcp/.env` is loaded by the launcher the same way: it fills names that are not already set.)

**A setting** is resolved per account, highest first:

1. the command-line flag (`--http`, `--host`, `--auth`, `--webhook`, …)
2. `NAME_<ownId>` in the environment, e.g. `ZALO_MCP_HTTP_PORT_<ownId>`
3. `NAME` in the environment
4. `mcp-config.json`, later layers over earlier: the base file, then its `accounts.<ownId>` block, then `<accountDir>/mcp-config.json`
5. the built-in default

[`env/multi-account.env`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/env/multi-account.env) shows rule 2 over 3 in one file.

### The runtime policy (changed live, no restart)

Above all of these sits the **runtime policy**: the settings a console or an operator changes while the server runs.
Files and the environment are read once at start; the policy is read again on every tool call.

| Layer (lowest first) | Where |
|---|---|
| built-in defaults | the code |
| files | `mcp-config.json`, `storage.json` |
| environment | `.env`, `--env-file`, a systemd `EnvironmentFile` (bootstrap only: port, bind address, `publicUrl`, the key provider, the admin credential's *reference*) |
| **policy** | per tenant `<CONFIG_DIR>/tenants/<tenantId>.json` (for its users' accounts and the accounts it lists in `quota.tenant.accounts`), then per user `<CONFIG_DIR>/users/<userId>.json` (for the accounts it owns), then per account `<accountDir>/policy.json` |

The policy takes `confirmMode`, `hiddenChats`, `allowPinArgument`, `ownMyDocuments`, `clientEvents`, `preapproveVoiceToText`, `media.onOpen.*` (engine 4.1.0), `readMarks` (engine 3.8.0), `approval.*`, `media.deliver`, `media.inlineMaxBytes`,
`media.allowDeliver`, `media.linkTtl`, `media.tempfileTtl`, `media.linkAuth`, `media.linkRateLimit`,
`media.capability.*`, `media.autoOpen`, `webhook`, `webhookBatchSize`, `webhookMaxAge`, `quota.*`, `retention.*`,
`groups.onLeave`, `presence.*`, `session.renew.*`, `bots` and `botEvents` (an account's own policy only; engine 3.7.0), `logging.supportContent` (an account's own policy only; engine 3.8.0), `pages.brand` (engine 3.9.0) (`presence.alwaysOn.*` only in a tenant's or a user's policy; `quota.tenant.*` only
in a tenant's).
A key read only at start (`httpPort`, `host`, `publicUrl`, `tls`, `oauth`, `trustedProxies`, `admin`,
`media.downloadDir`, the key provider and its options, `accounts`) and every secret (`webhookSecret`) is refused with
`restartRequired`; any other key is refused as unknown.
The files are sealed under the account's boot key (the tenants' and users' under their folder's `keyring.json`) and
carry a revision (`rev`) that every change raises.

Three writers, all checked the same way:

1. **The admin API** on the MCP HTTP server: `GET|PUT|PATCH /zalo/admin/policy` (this account),
   `/zalo/admin/policy/<ownId>`, `/zalo/admin/policy/tenants/<tenantId>`, and `GET /zalo/admin/usage`. It takes **its own
   credential**, never the agent's: `Authorization: Bearer <admin token>` or a client certificate (`admin.clientCa`).
   The MCP bearer token, the OAuth secrets and the access tokens the server signs are refused (401), so an agent can
   never change its own limits. `PATCH` is a JSON merge patch (`null` removes a key); `PUT` replaces the policy.
   `If-Match: "<rev>"` makes a write conditional: another rev is `412` and nothing changes; the reply carries
   `ETag: "<rev>"` and the effective settings. `400` names each bad key; `422` lists `restartRequired`. With no admin
   credential set the API does not exist (`404`). The same credential starts a data export of this server's account
   (`POST /zalo/admin/export/<ownId>`, [deployment.md](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/deployment.md) "Export my data"); its download link follows the
   `media.*` link settings.
2. **`zalo-agent policy set|unset <key> [<value>] [--tenant <id>|--user <id>] [--if-match <rev>]`** (and `policy get
   [key] [--effective]`): through the account's running daemon (which applies the change at once), else into the file
   for the next start.
3. **A file drop** by a config-management tool: write the file as plain JSON (`{"policy": {...}}`), atomically. A
   running daemon picks it up within a second, checks it and seals it with the next rev. A file that does not validate
   is moved to `policy.json.rejected` and logged, and the last good policy stays. A daemon does not start on a policy
   file it cannot use.

Every change and every refusal is a line in `<CONFIG_DIR>/policy-audit.log`: when, who, which file, which keys, the old
and new rev. Never a value (a webhook URL can carry a token) and never a credential.

What a change does at once: `media.linkAuth` / `media.capability` revoke every outstanding media link; `hiddenChats`
revokes the links into newly hidden chats; `webhook*` moves the delivery to the new receiver or settings (queued events
stay queued); a lower `quota.*` is checked at once.

Every key with the values it takes, `policy get|set|unset|token` with each option, and every admin API route and status code: [Policy & Quotas](Policy-&-Quotas).

### Storage quotas and retention

The daemon holding an account (`listen` or `mcp start`) measures its storage (the message database's pages in use,
the media files, the webhook outbox) every `retention.purgeEvery` and applies these rules. Lowest first: the defaults,
`storage.json` (top level, then `accounts.<ownId>`), `ZALO_RETENTION_MESSAGES[_<ownId>]` /
`ZALO_RETENTION_MEDIA[_<ownId>]`, then the runtime policy.

| Key | Default | Meaning |
|---|---|---|
| `quota.account.limit` | `null` (no limit) | bytes, or `"2GB"` (1 GB = 1024³ bytes), or `"unlimited"` (beats a lower layer's limit) |
| `quota.tenant.limit`, `quota.tenant.accounts` | none | in a tenant's policy only: one limit shared by the listed accounts. On one host the engine sums only the accounts it runs. A member whose daemon is down is measured at each check as a daemon measures it (its database's pages in use, read with its own keys from a temporary copy, and its media folder), not taken from the figure its daemon last left; when its database does not open, its file sizes are used, and the daemon log says which. Nothing in that account's folder is written. For a tenant spread over several hosts the console is the source of truth (it reads `/zalo/admin/usage` and the events, and pushes per-account caps) |
| `quota.graceDays` | `45` | days kept after going over before the purge |
| `quota.warnAt` | `0.8` | the fraction of the limit that sends `warn` |
| `quota.purgeOrder` | `media-first` | the oldest media files first, then the oldest messages |
| `quota.minFree` | `2GB` | the free space kept on the disk that holds the account's data and media: bytes, or `"2GB"`, or `0` for none. `ZALO_STORAGE_MIN_FREE` wins over it, then the runtime policy, then `storage.json`. See [room before downloading](#room-before-downloading-quotaminfree) |
| `retention.messages` | `keep` | `keep`, or `<N>d`: messages N days old or older are deleted |
| `retention.media` | `keep` | `keep`, or `<N>d`: media files of messages N days old or older are deleted (the messages stay) |
| `retention.outboxDead` | `30d` | dead webhook deliveries are deleted after this |
| `retention.purgeEvery` | `6h` | how often the daemon checks (at least `1m`); `fleet purge` (a timer) asks a daemon that has not checked within twice this, and purges an account with no daemon itself |

**Over a limit, caching goes on.** The daemon sends `storage_quota` events to the webhook (`listen` prints them, and
`mcp start` also hands them to its MCP clients as system events in `zalo_get_messages` / `zalo_wait_for_message`):
`{event: "storage_quota", accountId, scope: "account"|"tenant", tenantId?, level, usedBytes, limitBytes, overSince,
purgeAt}` with `level` `warn`, `over`, `grace_ending` (`daysLeft` 7 and 1), `purged` (`freedBytes`, `media`,
`messages`) and `ok` (back under: a raised limit or a renewal clears the grace clock). After `quota.graceDays` it
purges the oldest media, then the oldest messages (their search entries, reactions and row MACs with them; the pages
are zeroed by `secure_delete` and the WAL checkpointed) until usage is at or under the limit; a tenant's accounts each
give up their share of the excess. A purge raises the database's retention floor: no sync or history fetch stores a
message at or before it again. The database file keeps its size (SQLite reuses the freed pages); usage counts the
pages in use. `zalo-agent db usage` (and `zalo_profile` `usage` over MCP) shows all of it, `db purge --dry-run` counts what is due, and `db purge --yes` runs
it now (through the daemon when one runs).

#### Room before downloading (`quota.minFree`)

Before a media download (`sync-media`, the media stage of `sync`, the fetch after a restore, `zalo_view_media`) and
before each file it saves, the engine checks that there is room: the disk keeps `quota.minFree` free, and the account
stays under `quota.account.limit` when one is set. When either would be crossed, the download stops and says why; the
files not yet saved stay pending, and the same command continues once there is room (free some space, or raise the
limit). The restore offered after a QR login is skipped the same way when there is no room, and the login names the
`sync` command to run later. Set `quota.minFree` to `0` (or `ZALO_STORAGE_MIN_FREE=0`) to turn the disk check off.

The admin token: `zalo-agent policy token --rotate` makes one and shows it once; only its SHA-256 is kept, sealed in
`<CONFIG_DIR>/admin/admin-token.json`, and a rotation retires the old one at once. Or point
`ZALO_MCP_ADMIN_TOKEN_FILE` (`admin.tokenFile`) at a file your provider fills (a systemd credential, a KMS-decrypted
mount). `ZALO_MCP_ADMIN_TOKEN` is for development.

### Leaving a group (`groups.onLeave`)

When the account **leaves** a group, is **removed** or **blocked** from it, or the group is **disbanded**, Zalo
deletes that group's local history at once. So does this engine by default:

| Value | What happens |
|---|---|
| `purge` (default) | At the exit: the group's messages (their row MACs and search entries with them; `secure_delete` zeroes the pages), reactions, board items (pins, notes, polls), reminders, cloud index and conversation state (pin, unread mark, read watermark) are deleted in bounded chunks that hand the event loop back, and its downloaded media: the files its messages point at and everything else in its folder `media/<threadId>/` (thumbnails, a message's second and later attachments; in a shared `--media-dir` / `media.downloadDir` root only the files sealed for this account; engine 3.17.0), then the folder itself, except a file another conversation points at; media and export links into it are revoked. The group leaves `conv recent`, `zalo_list_conversations` and `zalo_search_threads`. |
| `keep` | Nothing is deleted. The group stays readable and is listed flagged: `gone: true`, `leftAt` (epoch ms), `goneReason` (`leave`, `removed`, `blocked`, `disbanded`) in `conv recent`, `zalo_list_conversations`, `zalo_list_threads` and `zalo_search_threads`; `db export` copies the same columns of `threads`. A send to it (`msg send` and the other `msg send-*`, `zalo_send_message`) is refused with the reason and the date. Kept groups follow the normal quota/retention order. |

Either way the group keeps a **delete marker** (`threads.deleteMarkerAt`, like Zalo's `deleteAllPrior` tombstone): no
writer -- the listener, a phone restore (`sync`), `msg history`, the offline catch-up or a cloud pull -- stores a
message of the group dated at or before it again. While a group is gone its later group events are ignored until a
`join` that names this account (Zalo's own rule); a chat message dated after the exit, or a restore's conversation
list that holds the group, also proves the account is back. A rejoin never brings back what was purged.

What is detected: our own `leave` / `remove_member` / `block_member` event (a running `listen` or `mcp start`); our
own `group leave` / `group disperse` (and `zalo_group` `leave` / `disperse`) on Zalo's success, **with no listener
running**, behind their usual confirmation (`--yes`; the MCP `confirmMode`); a disband from group info -- the group
listed in `removedsGroup`, or answered with error 161 (or not-a-member) when asked alone (`group info`, `group members`,
`zalo_group` `info`, `zalo_get_group_members`, the MCP thread-name cache at start, `sync`'s group fetch). Each exit is a
`group_gone` event: `{event: "group_gone", accountId, threadId, reason, leftAt, mode, source, purged: {messages,
reactions, boardItems, reminders, cloudItems, convState, files, filesShared, fileErrors, links}|null}` -- printed and
written to the JSONL and webhook by `listen`, and by `mcp start` to its webhook and live buffer (a system event in
`zalo_get_messages` / `zalo_wait_for_message`).

**`conversation_gone`** (engine 3.8.1), for a consumer that keeps its own copy of the account's conversations: one event
when a conversation stops being the account's, ids only: `{event: "conversation_gone", accountId, threadId,
threadType: "dm"|"group", reason: "deleted"|"disbanded"|"left"|"removed", at}` (`at` ISO-8601 UTC). `deleted`: the
conversation was deleted (live, on another of the owner's devices, in the zCloud queue, or by this server's own
`zalo_conversation` `delete`); the same delete seen again says nothing. `disbanded`, `left`, `removed` (removed or
blocked from it): a group exit, said at once, before any purge. `mcp start` sends it to its webhook (the same signed
receiver as the message events) and live buffer; `listen` prints it and writes it to the JSONL and webhook.

It is a **live** runtime policy key (tenant < user < account), read at the moment of each exit, no restart. Lowest
first: the default, `storage.json` `groups.onLeave` then `accounts.<ownId>.groups.onLeave`,
`ZALO_GROUPS_ON_LEAVE[_<ownId>]`, then the policy. **Switching `keep` -> `purge`** purges the groups kept so far on the
next quota/retention pass (`retention.purgeEvery`; `db purge`, or `fleet purge` for a stopped account). **Switching
`purge` -> `keep`** changes future exits only: **purged history never comes back.** `policy set` and the admin API say
so in their reply (`notes`).

### Users, the always-on cap and on-demand presence

A deployment is **tenant > users > accounts**, by opaque ids the CRM gives (letters, digits, `-`, `_`; never a name or
an email). A user lives in `<CONFIG_DIR>/users/<userId>.json` (sealed, revisioned, like a tenant's file): its tenant
(exactly one), the accounts it owns, and its own policy. **Each account has exactly one owning user**; others reach it
through the CRM. A write that puts an account under two users, or under two tenants (through a user, or through a
legacy `quota.tenant.accounts` list), is refused with `409 MEMBERSHIP`. A tenant's
accounts are its users' accounts plus its legacy list, so quotas count toward the owner. Precedence inside the policy:
tenant < user < account.

The `presence` keys (in `mcp-config.json` `presence`, `accounts.<ownId>.presence`, and the policy, live):

| Key | Default | Meaning |
|---|---|---|
| `presence.mode` | `on-demand` (`always-on` for stdio MCP and a foreground `listen` printing to stdout) | `on-demand`: hold the socket only while something needs it; `always-on`: real time |
| `presence.idleTimeout` | `5m` (at least `30s`) | no demand for this long and the socket parks |
| `presence.minConnected` | `60s` | never parks sooner after connecting |
| `presence.maxWakesPerHour` | `12` | over it, the idle timeout doubles per wake (up to an hour) |
| `presence.warmWait` | `10s` | how long a cache read waits for a waking socket |
| `presence.connectOnStart` | `true` | one catch-up at start, then park |
| `presence.catchUpEvery` | `off` | a periodic catch-up while parked (e.g. `6h`) |
| `presence.maxLeases`, `presence.leaseTtl`, `presence.leaseTtlMax` | `64`, `90s`, `600s` | CRM leases per account |
| `presence.waitHoldsSocket` | `true` | a pending `zalo_wait_for_message` / `/events/wait` holds the socket (a tier may turn it off; held time is metered) |
| `presence.onKick` | `yield` | on-demand only: when another session **of the same login** (a second copy of these credentials, a second tab of one browser) takes the socket, let it go and refuse every request until the user confirms `presence resume` (`yield`), or end the daemon with exit 3 (`exit`) |
| `presence.alwaysOn.maxPerUser` | `1` | tenant or user policy: always-on accounts per user |
| `presence.alwaysOn.maxPerTenant` | none | tenant policy: always-on accounts per tenant |

`ZALO_PRESENCE_MODE[_<ownId>]` and `ZALO_PRESENCE_IDLE_TIMEOUT[_<ownId>]` sit between the files and the policy.

**The cap demotes the oldest.** When a write (an account, a user or a tenant) takes a user or a tenant over its cap,
or a cap is lowered, the account that became always-on first is set to `on-demand` (an account-level policy write by
`presence-cap`, a `capDemoted` audit line, and `demoted: [...]` in the admin API's reply). The check runs under a host
lock, so two concurrent writers cannot both pass it. Only the accounts on this host count.

Admin API (its own credential): `GET|PUT|PATCH /zalo/admin/policy/users/<userId>` with a body
`{tenant?, accounts?, policy?}`, and `GET /zalo/admin/presence/always-on` (always-on accounts per user and capped
tenant, against the caps). CLI: `zalo-agent policy get|set|unset ... --user <userId>`; the membership is set with
`policy set tenant <tenantId> --user <id>` and `policy set accounts <ownId,ownId> --user <id>`.

**Who runs on-demand.** `mcp start --http` and `listen --daemon` follow `presence.mode` (on-demand by default);
stdio MCP and a foreground `listen` printing to stdout are always-on whatever it says. A parked socket wakes for an MCP
tool call, a `zalo_wait_for_message` / `GET /events/wait`, a CRM lease (`/zalo/presence/leases`), a CLI request routed to
the daemon (an upload, a `sync` stage, `mcp wait`) and `presence wake`; after `idleTimeout` with none of them it parks
again. What arrives while parked comes back from Zalo's offline queue on the next connect, flagged `catchUp: true`
(webhooks too): real time is the always-on tier. `--no-self-heal` with on-demand is refused at start (the catch-up is how
a parked window comes back). A policy change of a `presence.*` key applies at once.

**Tools while waking.** Each MCP tool has a class: `none` (sends, lookups) runs at once beside the wake; `fresh` (cache
reads: `zalo_get_messages`, `zalo_get_history`, `zalo_search_messages`, `zalo_list_conversations`, `zalo_coverage`)
waits up to `warmWait` for the connect and its catch-up, then answers with a `presence: {state, catchUp,
coveredUntil}` block; `socket` (`zalo_sync`, `zalo_forward_message`, a send with a file or a video) waits up to
`warmWait`, then fails with the retryable `WARMING` (`retryAfterSec`); `wait` (`zalo_wait_for_message`) holds the socket
while it waits (`waitHoldsSocket`). A CLI request routed to the daemon behaves as `socket`. The daemon never parks in the
middle of a running sync stage.

**Yielded and signed out.** Zalo keeps one web login per account: a QR login on any browser revokes the previous one,
while the phone and the Zalo desktop app coexist with the server. **Do not open the account in a browser while a server holds it**;
read and reply on the phone or in the desktop app beside it. There are two states nothing recovers from on its own, and in
both the daemon **stays up** (status, the admin API, a QR re-add keep working) and **refuses** every tool call, lease,
wait and CLI request:

| State (`account_state`) | When | Refusal | Ends with |
|---|---|---|---|
| `yielded` | on-demand, `onKick: "yield"`: another session of the same login took the socket (close 3000) | `YIELDED` | the user closes that session and confirms: `zalo-agent presence resume --yes`, `POST /zalo/admin/presence/resume`, the fleet controller's `POST /zalo/admin/accounts/<ownId>/presence/resume`, or MCP `zalo_profile` `presence_resume` (confirmMode applies) |
| `signed_out` (presence `signed-out`) | any mode: Zalo refuses the saved login three times (another browser QR-logged into Zalo) | `SIGNED_OUT` | adding the account again by QR (`zalo-agent login`, or the fleet controller's QR add, which restarts the daemon) |

Both go to the webhook, the MCP buffer, `/status` (`socket.state` `yielded` / `signed-out`, a warning), `/metrics` and
`presence status`. `ZALO_EXIT_ON_SIGNED_OUT=1` makes a signed-out daemon end with exit 4 instead (the
systemd unit's `RestartPreventExitStatus=3 4` still keeps such a unit down). Always-on keeps exit 3 on a kick, except
that an always-on `mcp start` daemon with a Zalo Bot running stays up for the bot alone (engine 3.11.0; `kicked`,
`account_state` detail `botsOnly: true`): its Zalo socket stays closed and is never reopened, every request that needs
the account is refused with `KICKED`, `kicked.json` is written as before, and the bot answers with a notice
([Zalo Bot](Zalo-Bot)); a restart takes the account back (the fleet controller's `start` of such an account restarts
it).

**A daemon started after a kick stays off Zalo until it is taken back** (engine 3.11.0). While the account's
`kicked.json` (or `revoked.json`, the later one wins) is there, `mcp start` logs in to nothing and opens no Zalo
connection: it serves its port, its status (`kicked` or `signed_out`, `account_state` detail `heldAtStart: true`)
and its Zalo Bots, every request needing the account refused. A take-back is explicit: the fleet controller's `start`
or `restart` of the account, `fleet start|restart --take-back <accounts>`, `ZALO_TAKE_BACK=1`, or a login or QR add.

**Many accounts waking at once.** `ZALO_CONNECT_SLOTS` (default `0`, no cap; fleet samples `16`) caps how many daemons
on the machine are waking at once: a wake takes a slot (`<CONFIG_DIR>/connect-slots/`) until its first catch-up ends,
at most 60 s; `ZALO_CONNECT_SLOT_WAIT` (seconds, default `120`) is how long a wake waits for one before going ahead.
Both take an `_<ownId>` form. `/status` and `/metrics` carry `lastWakeMs` / `lastCatchUpMs`
(`zalo_presence_last_wake_seconds`, `zalo_presence_last_catch_up_seconds`) and the metered connected time.

### Levels: what an agent may do (`routing.access`)

**Levels (`routing.access`, account; engine 3.9.0, 3.11.0).** What any agent may read and do in a conversation is the
owner's Behaviour rules for the people there, the same for the Companion and every routed agent. Who answers a message
(a trigger, `@agent` or `#agent`, a reply to its message, a route of the table, the default route, a Zalo Bot's
handler, a companion rule's hand-off, an observer, an absence notice) is delivery and never gives or takes access:
nothing is assigned, claimed, owned or bound, and nothing stays open (engine 3.11.0; until 3.10 a routed message opened
a "call", a lease that was the permission). Every message an agent gets carries its **sender's rule** (the sender's
level, below), and a tool call that names the message it answers (**`forMsgId`**) is decided by it: **in the message's
conversation** the sender's level (the owner's message: the owner's level); **elsewhere, and account-wide**, only what
his rule allows outside: the owner the owner's level, a `full` sender `full`, anyone else nothing
(`OUTSIDE_SENDER_RULE`). This holds on the owner's own key too.

**A tool call naming no message: every signed-in connection acts as the owner** (engine 3.11.0), at the owner's level,
anywhere, My Documents included: the owner's own key, his CLI and stdio, any agent's API key, any OAuth sign-in the
owner approved (on the account's address `/mcp` or an agent's `/mcp/a/<slug>`), the Companion's key (with or without
the header, below) and every routed agent's. None of them connects without the owner's approval, so a call naming no
message is the owner at work; an agent answering someone else's message names it (`forMsgId`) and is held to that
sender's rule. The one exception is an agent bound to the `open` credential (a server that asks for no token: anyone
who reaches it is that agent): it never gets the owner's rights and, naming no message, may only look things up:
account-wide reads (names, profiles, lookups), and lists of conversations showing only those the rule for the people
there lets it read (a DM: the peer's group; a group: the group's rule; My Documents: none), without message text.
Reading, searching or sending in any conversation, My Documents included, and any change to the account are then
refused with **`FOR_MSG_REQUIRED`** (name the message you answer). A connection bound to no agent on such a server is
the server's own caller and acts as the owner. A send to My Documents answering a message, or on an owner connection,
is always allowed (that is telling the owner).

The levels are the account's Behaviour groups, in order, the first that matches the caller wins:

```json
"access": {
  "groups": [
    {"id": "me", "who": "owner", "level": "full"},
    {"id": "vip", "who": "people", "users": ["<user id>"], "phones": ["0901234567"], "level": "reply"},
    {"id": "whole", "who": "labels", "labels": [{"id": "3", "text": "Wholesale"}], "level": "reply"},
    {"id": "team", "who": "everyone", "where": {"kind": "threads", "threads": ["<group id>"]}, "level": "full"},
    {"id": "dms", "who": "everyone", "where": {"kind": "dm"}, "level": "reply"},
    {"id": "all", "who": "everyone", "level": "read"}
  ],
  "default": "read"
}
```

- Each group asks **who** wrote the message and **where** (3.9.0). **`who`**: `owner` (the owner list below; the owner
  always gets the level of the first owner group whose `where` takes the conversation, wherever it sits, `full` without
  one), `people` (`users`, and `phones` looked up through the account like `ownerPhones`), `labels` (`labels`, each
  `{id, text}` or the text: the Zalo label on the sender's own DM, wherever he writes; matched by id first, as routes
  match labels), `everyone`. **`where`** (default `{"kind": "any"}`): `any`, `dm` (every DM), `group` (every group),
  `threads` (`threads`: the conversations listed, DMs or groups alike) or `labels` (`labels`: conversations carrying one
  of them). **`who: "groups"`** with `groups` (conversation ids) is still read as `who: "everyone"` with
  `where: {"kind": "threads"}`; it is **deprecated** and takes no `where`. **`level`**: `none`, `read`, `reply` or `full`. **`default`**: the level of a caller no group
  matches (`read` when unset). At most 100 groups; `id` is 1 to 64 letters, digits, `_` or `-`. **Without the block
  the owner is `full` and every other caller `reply`** (answered in his own conversation, nothing beyond it). A block that does not check fails closed (no
  groups, `default: read`) and is said in the log.
- **The caller** of a message: a DM's other person, a group message's sender (else the group); the owner for the
  account's own messages and anyone on the owner list.
- **The owner list** (one list for routing, levels, guidelines and bots): the account itself, `routing.owners` (other
  Zalo user ids of the owner, and `bot:<bot name>:<id>` for his id on one of the account's Zalo Bots; at most 200), the
  ids found for `routing.ownerPhones`, and a bot's own `bots.<bot>.owners`.
- **An AI on the owner's other account is not the owner** (engine 3.9.2). A message from one of his other accounts (an
  id of `routing.owners` or found for `routing.ownerPhones`, never this account itself) whose text starts with an AI
  mark is an AI's: `🤖` (every default agent mark `🤖 <name>:` and the Companion's own), one of **`routing.aiMarks`**
  (at most 200 marks of 1 to 40 characters: the marks of the agents on his other accounts) or a mark of this account's
  own agents. It calls nobody (`route.by: "ai"`), never has the owner's rule, with routing on or off, and a reply quoting it is no
  call either, so two accounts of one owner in one conversation never answer each other. What he types himself carries
  no mark and stays his. `zalo_inbox` `origin` answers, for message ids, whether this engine sent them.
- **An AI is never a person, on any account of the fleet** (engine 3.9.2). Every AI send of an account (an agent's or
  the Companion's through the tools, an absence auto-reply; never a staff member's relayed words) is a routing event
  **`aiSent`** (its message ids, nothing else). The fleet controller tells it at once to every other daemon of its host
  and takes the ones from other hosts on **`POST /zalo/admin/ai-sent`** `{msgIds}` (admin credential), which a control
  plane relays. An incoming message an AI sent through another account carries **`ai`** (`{by: "owner"}` from one of
  the owner's accounts: nobody's call; `{by: "service"}` from anyone else's: never the owner). **No AI-to-AI chain:**
  an AI here answers another account's AI once; the next AI message in that conversation calls nobody
  (`route.by: "aiLoop"`) until a person writes there. A message that may be an AI's waits up to 8 seconds for the
  report of its send; a report that comes after a message was decided still counts, and takes back the owner's rights
  its sender's rule gave (a `forMsgId` naming it no longer acts as the owner; engine 3.11.0).
- **A reply is a call** when it quotes a responder's message, or a message that called it (a trigger, a reply to it,
  a tagged My Documents message). A message a route of the table, a Zalo Bot's handler or the default route gave it
  called nobody: a reply quoting it is routed like any message (engine 3.9.2). **The owner's own reply** (from the
  account itself or his other ids) calls an agent only by quoting a message that agent sent (engine 3.17.0): the owner
  and his agents share the account, so his quote of his own message, or of a person's message that called the
  Companion (a mention of him, a `#tag`), is him answering people, never a call. An agent's send is matched by its
  `msgId`, or by its `cliMsgId` when the quote names no `msgId`. Other people's replies call as above.
- **The Companion hands a message on** (engine 3.17.0): instead of answering a message that belongs to another agent of
  the account (a follow-up to that agent's message, a matter a guideline gives to that team), the Companion calls
  `zalo_inbox` `handoff` (`threadId`, `msgId`, `to`, optional `reason`). The original message goes into that agent's
  queue as if routed to it (`route.by: "handoff"`, `route.handoff: {from, reason}`, `call.by: "handoff"`, with its
  sender's rule as it is), so that agent answers as itself; nothing is posted in the chat, and a reply quoting the
  message then goes to that agent. An offline agent gets it queued and the sender is told of its absence as for any
  message routed to it. Only the Companion's own connection may hand off, with routing on, to another agent that is
  on, a message still in the buffer that someone else wrote, once per message; refused with `NOT_COMPANION`,
  `ROUTING_OFF`, `SELF`, `UNKNOWN_AGENT`, `AGENT_OFF`, `UNKNOWN_MESSAGE` or `ALREADY_HANDED_OFF`.
- **What a tool call needs**: reading `read`; sending, forwarding, reacting, recalling, typing and marking read
  `reply`; anything that changes the account or a conversation `full`. A conversation's board goes action by action
  (engine 3.16.3): `zalo_reminder` `list`, `info`, `responses`, `zalo_note` `list` and `zalo_poll` `info` read;
  `zalo_reminder` `create` (in a DM or a group) and `answer` (engine 4.3.0), `zalo_note` `create` and `zalo_poll` `create`, `vote`, `unvote`,
  `add_options`, `share` are `reply`; `zalo_reminder` `edit`, `remove`, `zalo_note` `edit`, `remove`,
  `pin_item`, `unpin_item` (these three from engine 4.3.0), `pin_message`, `unpin_message` and `zalo_poll` `lock` are `full` (`remove` and `lock` are also asked about first). Every tool and
  list uses the one decision: a
  conversation the call names is checked there (a message, a poll or a reminder named without it, in the one the cache
  knows; one the cache does not know is refused unless the caller has the owner's rights: `OUTSIDE_SENDER_RULE`,
  `FOR_MSG_REQUIRED` or `CALLER_LEVEL`); a call naming none acts account-wide
  (a profile, a friend action, a lookup); the lists and searches (`zalo_list_conversations`, `zalo_list_threads`,
  `zalo_search_threads`, `zalo_search_messages`, the `zalo_conversation` lists) are filtered to what the caller may read
  (`zalo_search_messages`, whose hits carry text, needs `forMsgId` on a connection that is not the owner's: an agent
  on a server that asks for no token), the Zalo Bot conversations (`zb:`) included.
- **Refusals** (nothing reaches Zalo): `CALLER_LEVEL` (the level does not allow it), `OUTSIDE_SENDER_RULE` (outside
  the conversation of the message named, its sender's rule does not reach), `UNKNOWN_MESSAGE` (the `forMsgId` named is
  not known here), `FOR_MSG_REQUIRED` (an agent on a server that asks for no token named no message and asked for a
  conversation's content, a send or a change). Each is a `refusedSend` routing event with its `code`. `OUTSIDE_CALL`
  and `CALL_CLOSED` are never sent since engine 3.11.0.
- **On a message** an agent reads: **`call: {id: null, level, owner, group, callerId, by, forMsgId}`**, its sender's
  rule as it reached this agent: `level` the sender's level, `by` how it reached it (`trigger`, `rule`, `observe`,
  `absence`, `pass`, `companion`, ...), `forMsgId` the message's `msgId`; `id` is always null (kept one release for older
  clients). No cap by role: an observer, an absence notifier and a hand-off get the sender's level as it is (a hand-off
  no longer lifts `read` to `reply`). The webhook and the buffer carry every responder's as
  **`calls: {<slug>: {...the same}}`**. With routing off, the account's Companion (its agent of kind `companion`,
  enabled) still gets every message with its sender's rule.
- **Every tool takes an optional `forMsgId`** (engine 3.11.0): the message the tool call answers, decided by its
  sender's rule (above), also on the owner's own key. The engine remembers each message's rule result in memory only,
  else works it out from the cache (after a restart only the account's own message that no agent sent counts as the
  owner's). **`callId`** (3.9 to 3.10) is no longer a tool input since engine 4.0.0: send `forMsgId`; only
  `zalo_inbox` still reads it. `zalo_inbox` `whoami` answers
  `calls: []` and whom a call naming no message acts for (`actsFor`: `owner` on every signed-in connection, `rules` for
  an agent on a server that asks for no token).
- **The Companion's own work** (engine 3.9.1): a request from the account's Companion (its agent of kind `companion`) on
  its own key with the header **`X-Zalo-Call: none`** is its runtime's system work (the account's and the owner's
  names, the owner's My Documents, the conversation list for briefs, notices to the owner, the owner's jobs) and acts as
  the owner. Since engine 3.11.0 the Companion's key acts as the owner without the header too (every signed-in
  connection does, naming no message), so the header changes nothing for the owner's rights; it is kept and harmless.
  The header is honored only from the Companion's own connection; any other request with it is an ordinary one, and a
  request naming `forMsgId` is decided by that message's sender's rule either way.
- **Nothing to close** (engine 3.11.0): `zalo_inbox` `calls` answers `[]` and `done` changes nothing (both accepted one
  release); the owner's `@end` ends nothing; there is no safety stop, because nothing is open.
- **Kept across a restart**: the routing state (`routing-state.json`, version 3) holds what was routed to whom and the
  staff inboxes, nothing about access. A version 2 state (3.9 to 3.10) is read and its open calls dropped. A 3.8 state
  (version 1) is read: what was routed to whom and the staff inboxes are kept; the permanent conversation grants,
  claims, pauses and focus are dropped. A leftover `owner-proofs.json` is removed.
- The routing events `callOpened` and `callClosed` are no longer emitted (engine 3.11.0).

### Who calls whom (engine 4.0.0)

With `routing.enabled: true` the engine decides once who answers a message. First the **calls**, then the routes table,
a Zalo Bot's handler and the default route. Engine 4.0.0 changed the calls:

- **A routed agent is called by its routes' trigger words only** (a route's `word` and `words`: `@word` in call position,
  `#word` in call position or, when nothing there names a responder, anywhere outside quotes). Its short name (`@dev`,
  `#dev`) is its MCP address and calls nobody, from the owner either, and names listed for it in `routing.callNames`
  call nobody. `routing.callNames` and `routing.callForms` apply to the account's Companion only. In My Documents an
  `agent:<slug>` handler still takes its agent's names. `@agents` lists each agent with its trigger words and the
  Companion with its call names.
- **In a group, a typed call needs a real mention of the account first.** From anyone but the account itself (the
  owner's other accounts included), a trigger, a call name or a `#word` counts only when the message carries a Zalo
  mention span of this account (`@Account #dev …`); typed on the account itself, the trigger alone calls. A typed call
  that does not count leaves the message an uncalled one (the table and the default, never `by: "trigger"`). A reply
  quoting a responder's message needs no mention.
- **In a DM** no mention is needed and anyone may call: the Companion by its call names (what it may then do is the
  sender's Behaviour level), an agent when its route trigger's `who` lets the sender use it. The account's own quote of
  a responder's message in a DM (outside My Documents) is the owner answering the person there, never a call.
- **`routing.mentionCalls` defaults to `{self: false, all: true}`**: a mention of the account no longer calls the
  Companion unless `self` is on ("Let my assistant answer"), and another person's @All calls it (it reads the chat and
  may say nothing). The owner's own @All never calls. A mention still opens a typed call after it. Set
  `{"self": true, "all": false}` to keep the 3.x behavior.
- **An agent that is turned off hands its message to the Companion first**: after the route's own `fallback` list, the
  account's Companion (when on) takes it, before the default route's target. `route.by` stays `fallback` with
  `route.before`; the Companion's `call.by` is the call the message was (`trigger`, `mention`, `reply`, …) with
  `call.before` naming the agent.
- **A connection bound to no agent sees every message** with routing on (the owner's own key, the account's CLI or
  stdio), routed or not.
- **A name two owners' assistants share calls neither.** In a group where another owner's assistant goes by a name of
  one of this account's responders (both Companions are "AI"), a typed `@AI …`, `#AI` or `AI, …` calls nobody here and
  the message carries `route.ambiguous: {name}`; a real mention, a reply to an agent's message and a route's trigger
  still call.
- **Voice per audience: `routing.agents[i].voice` and `routing.access.groups[j].voice`** (`assistant` or `me`). An
  agent speaks to everyone but the owner in its `voice`: `assistant`, as the owner's assistant, with its mark in front
  (`🤖 <name>:` or its own `mark`), or `me`, as the owner, with no mark. A Behaviour group's `voice` wins for its
  senders; the owner always gets `assistant`. Every responder's `call` carries `voice`, and a send answering a message
  (`forMsgId`) is marked by that sender's voice. An agent with no `voice` keeps what `routing.marks` and `markDisplay`
  said (both still accepted, mapped on read).
- **Zalo Bot follow-ups** (`bots.<name>.followUpMinutes`, default 15, 0 off, at most 120): in a bot's chat a message
  that calls nobody goes back to the agent that last answered that person there within the window
  (`route.by: "followUp"`), because the Bot API gives no reply data. A bot's display name (`bots.<name>.name`) is left
  out of a group call ("@Bot Shop #dev …" calls `dev`). See [Zalo Bot](Zalo-Bot).

### The brand on the browser pages (`pages.brand`) (engine 3.9.0)

The one-time secure pages (an app's consent, an approval, the hidden-chat PIN) show a header with the product's mark
and name, and the name after the page title. Unset, that is **zalo-agent-cli** and its speech-bubble mark, and the
title is the page's own. A deployment that serves the engine under its own product sets `pages.brand` in the runtime
policy (tenant < user < account, live: the next page shows it):

```json
{ "pages": { "brand": { "name": "Example Desk", "mark": "<svg viewBox=\"0 0 32 32\">...</svg>", "color": "#0068ff", "colorDark": "#4d94ff" } } }
```

| Field | Value |
|---|---|
| `name` | required: plain text, 1-40 characters, shown in the header and after the title (" · Example Desk") |
| `mark` | optional: an SVG document (`<svg ...>...</svg>`, at most 16 KB) or a `data:image/(svg+xml\|png\|webp\|jpeg\|gif)` URI (at most 48 KB). Stored as a `data:` URI and always shown as an image, so nothing in it runs or loads; the page's CSP then allows `img-src data:`. Unset: the default mark |
| `color`, `colorDark` | optional: `#rgb` or `#rrggbb`, the brand color of the header, buttons and links in the light and the dark theme (`color` alone serves both). Unset: the default blue |

`zalo-agent policy set pages.brand '{"name":"Example Desk"}'` sets it; `policy unset pages.brand` goes back to the
default. A value that is not one of these is refused with the field it names. The QR login page keeps the default.

### Connected apps and API keys: last used and automatic clean-up (engine 3.9.0)

- **Last used and automatic clean-up** (engine 3.9.0; fixed behavior, no setting), for the connected apps (OAuth grants and clients, `/zalo/admin/access/<ownId>/oauth/...`) and API keys (`/zalo/admin/access/<ownId>/api-keys`). Each grant lists `lastUsedAt` (its last access
  token on `/mcp` or refresh; `null`: not used since it was approved) and each client and API key `lastUsedAt` too,
  written at most once an hour, never per call. A running daemon cleans up shortly after it starts and then daily: a
  grant not used for 30 days is revoked, a registered client (`dynamic`) left with no live grant and not used for 30
  days is removed (a client made here or configured never is), and an API key not used for 90 days is revoked unless it
  has `keep`. Each item lists `removeAfter`, the time it goes if it is not used again (`null`: never), so a console can
  warn ahead. Every removal is one line in the policy audit log (ids only) and one entry in `GET /zalo/admin/access/<ownId>/removals` (and the
  summary's `removals`), newest first, kept 90 days: `{at, kind: grant|client|apiKey, id, reason, clientId, name,
  agent, lastUsedAt}`, `reason` being `unused`, `expired` (a grant whose refresh token ran out: also unused) or
  `replaced`. An app that registers again with the same name and redirect URIs and no secret (an http loopback URI
  with any port) gets its earlier client back, and the grant it then gets replaces (revokes) its earlier grant for the
  same agent (`reason: replaced`); the same app signed in on two machines for the same agent therefore keeps one
  sign-in.
- An API key made with **`keep`** (`POST .../api-keys` `{label, expiresAt?, keep?}`, or `PUT .../api-keys/<keyId>` `{keep}`) is never removed for not being used.

### Renewing the saved login (`session.renew`)

Engine 3.0.1. A QR login lasts about 90 days and Zalo never renews it: only a new QR scan by the account's phone does. An
`mcp start --http` server with a public address (`publicUrl`, `--public-url`, `ZALO_MCP_PUBLIC_URL[_<ownId>]`) does
the asking itself. Within `daysBefore` days of the end it opens a **renewal link**, a one-time QR login page at
`<publicUrl>/zalo/qr/<token>` on its own HTTP port, and puts it in its `session_expiring` events as `renewUrl` (with
`renewExpiresAt`). A link lives `linkTtl`; when it runs out a new one is opened and one more `session_expiring` goes
out with it, every day by default, until the login is renewed. The 14-day threshold event still goes out without a link.

| Key (`session.renew.*`) | Default | Meaning |
|---|---|---|
| `enabled` | `true` | `false` (or `ZALO_SESSION_RENEW[_<ownId>]=off`): no link is opened; the events stay as they were |
| `daysBefore` | `7` | open a link this many days before the end (1-14; `ZALO_SESSION_RENEW_DAYS[_<ownId>]`), and after it has ended |
| `linkTtl` | `"24h"` | how long one link lives (10m-7d) |

Layers: `mcp-config.json` `session.renew` < `accounts.<ownId>.session.renew` < the environment < the runtime policy
(`session.renew.*`, applied at once). `zalo-agent session renew [--account <id>] [--fresh]` opens a link by hand.
Without a public address no link can reach a phone: the events carry `renewHint` instead. `listen` serves no page,
so it opens no link.

The page asks Zalo for a fresh code when it is opened, shows which account it renews (its name and id), and needs
nothing but the scan and the confirmation on that account's phone. The login keeps the account's saved device id, so
Zalo's offline queue carries on. A scan by **another account** is refused before its session is opened, and the page
says so. On success the server saves the new login sealed under the account's keyring, switches to it **in place** (no
restart; a `signed_out` or `yielded` daemon comes back, a parked one keeps it for its next wake) and sends
`session_renewed` `{event, accountId, expiresAt, daysLeft, deviceKept, at}`; the link is then used up. The token is
128 random bits held in memory only (a restart opens a new link and the old one is dead) and never logged; the page is
`no-store`, `nosniff`, `no-referrer`, unframeable, with a nonce CSP, at most 120 requests a minute (then 429) and
12 QR logins an hour. `fleet status` shows `renewing` in LOGIN ENDS while a link is open.

---

## 2. Reference

### Environment variables

`_<ownId>` in the third column means the name also exists with the account's id appended (rule 2 above).

| Variable | `_<ownId>` | Meaning | Flag | `mcp-config.json` |
|---|:-:|---|---|---|
| `ZALO_CONFIG_DIR` |  | root: `accounts.json`, `mcp-config.json`, credentials. Default `~/.zalo-agent-cli` | `--config-dir` |  |
| `ZALO_CREDENTIALS_DIR` |  | credential files. Default `<CONFIG_DIR>/credentials` | `--credentials-dir` |  |
| `ZALO_DATA_DIR` (alias `ZALO_DB_DIR`) |  | per-account databases and runtime files. Default `<CONFIG_DIR>/accounts` | `--data-dir` |  |
| `ZALO_MEDIA_DIR` |  | downloaded media root | `--media-dir` | `media.downloadDir` (MCP server only) |
| `ZALO_OA_DIR` |  | Official Account credentials. Default `~/.zalo-agent` | `--oa-dir` |  |
| `ZALO_OA_APP_SECRET`, `ZALO_SOCIAL_APP_SECRET` |  | the app secret for `oa login` / `oa init`, and for `social setup` / `social login`, when `--secret` is not given (a flag shows in the process list). Without either, a terminal is asked at a prompt that does not echo | `--secret` |  |
| `ZALO_BOT_TOKEN`, `ZALO_BOT_WEBHOOK_SECRET`, `ZALO_BOT_API_BASE` |  | Zalo Bot: the token `bot login` stores (else `--token-stdin` or a prompt that does not echo; never a flag), the secret `bot webhook set` registers (else `--secret-stdin`, else a new one shown once), and another Bot API base (Default: `https://bot-api.zaloplatforms.com`; https, or http on a loopback host). Tokens are sealed in `<ZALO_OA_DIR>/bots/bots.json`. See [Zalo Bot](Zalo-Bot) (engine 3.7.0) | | |
| `ZALO_ACCOUNT` |  | account for one-shot commands | `--account` |  |
| `ZALO_ENV_FILE` |  | an extra `.env` to load | `--env-file` |  |
| `ZALO_MCP_HTTP_PORT` | yes | serve HTTP/HTTPS on this port instead of stdio | `--http` | `httpPort` |
| `ZALO_MCP_HOST` | yes | bind address. Default `127.0.0.1` | `--host` | `host` |
| `ZALO_MCP_AUTH_TOKEN` | yes | bearer token for `/mcp` and `/events/wait` | `--auth` (visible in `ps`; prefer the variable) |  |
| `ZALO_MCP_TLS_CERT`, `ZALO_MCP_TLS_KEY` | yes | serve HTTPS; both or neither | `--cert`, `--key` | `tls.cert`, `tls.key` |
| `ZALO_MCP_OAUTH_CLIENT_ID`, `ZALO_MCP_OAUTH_CLIENT_SECRET` | yes | the primary OAuth client (§3.4). Setting the secret turns OAuth on; it authenticates that client at `/token` only and is not a bearer token (since 3.0.1). `--auth` is never a client secret | `--client-id`, `--client-secret` | `oauth.clientId`, `oauth.clientSecret` |
| `ZALO_MCP_OAUTH_REDIRECT_URIS` | yes | the primary client's callback URLs, comma-separated (`https://claude.ai/api/mcp/auth_callback`). Matched exactly, except that an `http://127.0.0.1`, `[::1]` or `localhost` one matches any port; only `https`, or `http` on loopback | | `oauth.redirectUris` |
| `ZALO_MCP_OAUTH_DYNAMIC_REGISTRATION` | yes | `true` opens `/register` (RFC 7591) and turns OAuth on: clients that register themselves (Claude Code, MCP Inspector). Default `false` | | `oauth.allowDynamicRegistration` |
| `ZALO_MCP_OAUTH_SECRETS_AS_BEARER` | yes | `true` keeps the 3.0.0 behavior where a configured client secret also works as a bearer token for `/mcp`. Default `false` | | `oauth.secretsAsBearer` |
| `ZALO_MCP_PUBLIC_URL` | yes | the one public address of the server behind a reverse proxy or TLS terminator (`https://zalo.example.com`, optionally with a base path such as `https://zalo.example.com/a/<ownId>`): the MCP endpoint, the OAuth issuer, and the links to the one-time secure page (`/zalo/secure/<token>`) and QR login page (`/zalo/qr/<token>`). Must be `https`, except `http` on `localhost`, `127.0.0.1` or `[::1]`; no query or fragment; a trailing slash is dropped. A value that breaks a rule stops the server from starting. Unset: links use the server's own address and only the OAuth metadata falls back to the request's `Host` | `--public-url` (`mcp start`, `login`, `account login`) | `publicUrl` |
| `ZALO_MCP_ISSUER_URL` | yes | deprecated name of `ZALO_MCP_PUBLIC_URL`, still read after every `publicUrl` source, with a note once per process | `--issuer-url` (deprecated) | `oauth.issuerUrl` (deprecated) |
| `ZALO_WEBHOOK_URL` | yes | POST each incoming message here | `-w`, `--webhook` | `webhook` |
| `ZALO_WEBHOOK_SECRET` | yes | sign the webhook (`Authorization: Bearer` + `X-Zalo-Signature: sha256=…`) | `--webhook-secret` (visible in `ps`) | `webhookSecret` |
| `ZALO_WEBHOOK_BATCH_SIZE` | yes | events per webhook POST, 1–100. The default, 1, sends each event alone | | `webhookBatchSize` |
| `ZALO_WEBHOOK_MAX_AGE` | yes | how long an undelivered event is retried before it is dead-lettered (`6h`, `24h`; at least `1m`). Default `24h` | | `webhookMaxAge` |
| `ZALO_MCP_CONFIRM_MODE` | yes | who confirms a destructive tool action (recall, delete, leave a group, …): `agent` (default; the caller sends `confirm: true`), `human` (the server asks the user: by MCP form elicitation under stdio, otherwise on a one-time approve page whose link is in the reply, which works over HTTP too) or `off` (no question; `zalo_write` still needs `confirm`) | | `confirmMode` |
| `ZALO_MCP_HIDDEN_CHATS` | yes | what the MCP server shows of the account's hidden chats: `exclude` (default: left out of every list, search, history and event), `contentless` (left out of lists; an event in one arrives as `{event, hidden: true}` with no thread id or content) or `include` (shown like any other: hands them to the agent) | | `hiddenChats` |
| `ZALO_MCP_ALLOW_PIN_ARGUMENT` | yes | `true` lets the hidden-chat tools take the PIN as a `pin` input. Default `false`: an input is written to the MCP client's logs and the model's context. Only for a non-AI client | | `allowPinArgument` |
| `ZALO_MCP_OWN_MY_DOCUMENTS` | yes | `true` passes the account's own messages in its own My Documents (the self-chat, `me`) to the agents: `zalo_get_messages`, `zalo_wait_for_message`, the notifier and the webhook, each marked `isSelf: true`, so the owner can talk to an assistant there. Every other message the account sends itself stays out, and the agent's own `zalo_send_message` replies are not handed back to it. Default `false`: no self-sent message reaches the agents (engine 3.3.1) | | `ownMyDocuments` |
| `ZALO_MCP_READ_MARKS` | yes | whether the agents and add-ons working on the account may mark its chats read on Zalo on their own: `off` (default) leaves every chat unread for the account owner on his phone and computers, `on` is for a fully automatic account. Nothing in the engine marks a chat read by itself either way: `zalo_conversation` `read` and `seen` mark only when called, and say the setting (`readMarks`, `readMarksSource`). `zalo_mark_read` is a local cursor and never marks anything on Zalo. The CLI does not read it (`conv read` and `msg seen` need `--read`; engine 3.8.0) | | `readMarks` |
| `ZALO_MCP_APPROVAL_SECRET` | yes | what an approve page (`confirmMode: "human"`) asks besides a click, so an agent that can open the link cannot approve its own action: `pin` (the hidden-chat PIN, with its lockout), `password` (the confirmation password set with `zalo-agent mcp approver set`, stored only as a salted scrypt hash), `none` (a click approves: weaker) or `auto` (default: the confirmation password when one is set and the link reaches the agent, else nothing, and the reply says `approverSecret: false`) | | `approval.secret` |
| `ZALO_MCP_CLIENT_EVENTS` | yes | (engine 4.1.0) `true` adds what a chat client needs to the live buffer: the messages the account sends itself (`isSelf: true`) and the events `reaction` and `read_state`; from engine 4.3.0 also who is typing and what changed on another device, see [Client events](#client-events-clientevents-engine-430). They go only to the owner's own connection bound to no agent and to `mcp wait --client-events`; agents, the Companion and the webhook get what they got before. Default `false` | | `clientEvents` |
| `ZALO_MCP_PREAPPROVE_VOICE_TO_TEXT` | yes | (engine 4.1.0) `true` lets `zalo_write` `voice-to-text`, and no other write, run on the call's own `confirm: true` without asking a person. Default `false` | | `preapproveVoiceToText` |
| `ZALO_MCP_APPROVAL_DELIVER` | yes | where the link of an approve or PIN page goes: `result` (default: in the tool result), `webhook` (only to the MCP webhook, as an `approval_requested` event; the tool result carries no link) or `both` | | `approval.deliver` |
| `ZALO_MCP_MEDIA_DELIVER` | yes | how `zalo_view_media` returns cached media, for every kind (`link`) or per kind (`photo=inline,video=link`): `inline` (MCP image/audio content), `link` (`<publicUrl>/zalo/media/<token>`) or `tempfile` (a private decrypted copy on this machine). Overrides `media.deliver` kind by kind; a call's own `deliver` beats it | | `media.deliver` |
| `ZALO_MCP_MEDIA_LINK_AUTH` | yes | who may fetch a media link: `bearer` (the request also carries this server's `Authorization`: `--auth`, `ZALO_MCP_AUTH_TOKEN` or an OAuth token), `capability` (the link alone, limited to `media.capability.maxClients` client addresses off this machine) or `auto` (default: `bearer` when `publicUrl` is another host, else `capability`) | | `media.linkAuth` |
| `ZALO_MCP_ADMIN_TOKEN_FILE` | yes | a file holding the admin API's token (at least 16 characters): a systemd credential, a KMS-decrypted mount. Read at start. The admin API also takes the token sealed by `zalo-agent policy token --rotate` | | `admin.tokenFile` |
| `ZALO_MCP_ADMIN_TOKEN` | yes | the admin API's token itself (development; prefer the file or the sealed token). The agent's token is always refused there, even if both are the same | | |
| `ZALO_MCP_ADMIN_CLIENT_CA` | yes | a CA certificate (PEM): a client certificate it signed admits to the admin API (mTLS). Needs `--cert`/`--key` | | `admin.clientCa` |
| `ZALO_MCP_TRUSTED_PROXIES` | yes | comma list of reverse-proxy addresses whose `X-Forwarded-For` is believed (`127.0.0.1`, or `loopback`). Default none: the client address is the connection's peer | | `trustedProxies` |
| `ZALO_MCP_GROUP_CONFIRM` |  | deprecated: `0` means confirm mode `off`, `1` means `agent`; an explicit confirm mode wins | | `groupConfirm` |
| `ZALO_MCP_AGENT` | no | The name of a local stdio server's caller: it is `stdio:<name>` for the `routing` block (lowercase letters, digits, `-`). Unset: `stdio` | | |
| `ZALO_SYNC_NAME_REFRESH_MAX` |  | opt-in cap on the non-friend DM names one sync restore looks up. Unset (default) = all of them, in requests of 500 as Zalo does; a 221 refusal stops the refresh for that run and parks the refused ids for an hour (or until the server's `nextTs`) | | |
| `ZALO_SYNC_CODECS` |  | how a sync restore decrypts and reads what the phone sends. Unset (default) = `own`: every chunk is decrypted by the engine's own decryptor (signature and tags checked) and read with the engine's own protobuf schema; a chunk the engine's decryptor cannot open is decrypted by the decryption module downloaded from Zalo instead (run by the engine's own loader after its imports and exports were checked, the downloaded glue standing by), and a chunk the schema cannot read by the downloaded protobuf modules. When the module cannot be loaded, the engine's decryptor runs alone. `wasm` = the downloaded module decrypts every chunk (run by the engine's own loader, read with its own schema). `zalo` = only the downloaded glue and protobuf modules, as before 3.17.0. The choice is one `sync codecs: …` line in the restore's log, and one `sync decrypt: …` line per run counts the chunks each decryptor opened | | |
| `ZALO_SEND_FORMAT` |  | `markdown` or `plain`: the default format of a text send. Unset: `msg send` sends plain (a person typed it), `zalo_send_message` converts Markdown (a model wrote it). An explicit `--md`/`--markdown` or the tool's `format` wins | | |
| `ZALO_START_JITTER` | yes | wait a random time up to this many seconds (0–600, default 0) before logging in, so a fleet restarting together does not log in together | | |
| `ZALO_LOGIN_SLOTS` | yes | at most this many daemons on the machine logging in and loading their lists at once (0–64; default 0, no cap); the rest wait for a slot. `ZALO_LOGIN_SLOT_WAIT` (seconds, default 900) is how long one waits before going ahead anyway | | |
| `ZALO_CONNECT_SLOTS` | yes | at most this many daemons on the machine waking their parked socket at once (on-demand presence; 0–64, default 0, no cap; fleet samples 16): a wake holds its slot until its first catch-up ends, at most 60 s. `ZALO_CONNECT_SLOT_WAIT` (seconds, default 120) is how long one waits before going ahead anyway | | |
| `ZALO_EXIT_ON_SIGNED_OUT` | yes | `1`: a login Zalo keeps refusing ends the daemon with exit 4 (`ZALO_EXIT_ON_SIGNED_OUT_<ownId>` for one account). Default: the daemon stays up in `signed_out` and refuses requests until the account is added again by QR | | |
| `ZALO_TAKE_BACK` | no | `1`: this start takes a kicked or signed-out account back (logs in again); without it a daemon started while the account's `kicked.json` or `revoked.json` is there opens no Zalo connection (the fleet controller's start or restart, and `fleet start\|restart --take-back`, take it back for you; engine 3.11.0) | | |
| `ZALO_SESSION_RENEW`, `ZALO_SESSION_RENEW_DAYS` | yes | `off` turns the renewal link off; the days before the login's end a link opens (1-14, default 7). Between the files and the runtime policy (see [renewing the saved login](#renewing-the-saved-login-sessionrenew)) | | `session.renew.enabled`, `session.renew.daysBefore` |
| `ZALO_PRESENCE_MODE`, `ZALO_PRESENCE_IDLE_TIMEOUT` | yes | `on-demand` or `always-on`; the idle time before the socket parks (`5m`, at least `30s`). Between the files and the runtime policy ([Presence](Presence)) | | `presence.mode`, `presence.idleTimeout` |
| `ZALO_FLEET_CONTROLLER_PORT` |  | the port `fleet serve` binds when `--http` is not given. Default `3899` | `fleet serve --http` | |
| `ZALO_FLEET_DOMAIN` |  | the proxy host of `fleet generate --domain`: an account added by QR through `fleet serve` gets `ZALO_MCP_PUBLIC_URL=https://<host>/a/<ownId>` in its env file | `fleet serve --domain` | |
| `ZALO_FLEET_QR_FLOWS` |  | QR logins the fleet controller runs at once (more is `429`). Default `4` | | |
| `ZALO_FLEET_SUPERVISOR` |  | `systemd` or `spawn`: who starts, stops and restarts each account for `fleet start\|stop\|restart` and `fleet serve`. Unset: systemd for an account whose `zalo-mcp@<ownId>` unit is loaded and active, failed or enabled, else a spawned daemon. `fleet generate`'s `common.env` sets `systemd` | | |
| `ZALO_FLEET_WEBHOOK`, `ZALO_FLEET_WEBHOOK_SECRET` |  | the fleet controller's admin webhook: every `account_state` and QR-add event POSTed as JSON, signed like the daemons' webhooks (`Authorization: Bearer` + `X-Zalo-Signature`) when the secret is set | | |
| `ZALO_FLEET_ACCOUNTS_DIR` |  | the host's accounts mount (it must exist): an account added by QR through `fleet serve` keeps its data in `<dir>/<ownId>`, the config dir's `accounts/<ownId>` links to it, and its env file gets `ZALO_DATA_DIR=<dir>` | `fleet serve --accounts-dir` | |
| `ZALO_FLEET_JOBS` |  | Account jobs (sync, media download, purge, zCloud key) the fleet controller runs at once (more is `429 JOBS_BUSY`). Default `2` | | |
| `ZALO_FLEET_LEASE_FILE` |  | **leased mode**, for an engine of a pool whose account folders are shared: the lease file a lease client writes (`{"kind":"zalo-fleet-leases","v":1,"holder","at","accounts":{"<ownId>":{"token","deadline"}}}`). `fleet serve` runs only the accounts with a lease here and stops each one 5 s before its deadline at the latest; every daemon takes its token from it, claims `accounts/<ownId>/lease-fence.json` (a lower token than the fence never runs) and exits 5 the moment its lease is gone, its token changes, its deadline passes or the fence is higher; a saved login, a start, a restart or a job is refused (`LEASE_NOT_HELD`) without a lease. Unset: nothing of this applies | | |
| `ZALO_FLEET_LEASE_STATE_FILE` |  | leased mode: where `fleet serve` writes what runs here (`{"kind":"zalo-fleet-lease-state","v":1,"at","accounts":{"<ownId>":{"token","running","state"}}}`, every 2 s and on each change), for the lease client to report | | |
| `ZALO_LOG_LEVEL` | yes | `error`, `warn`, `info` (default) or `debug` (adds a line per HTTP request and per message). At every level the log holds no private content: message text, names, phone numbers, emails and file names are written as `‹private N chars›` unless the account's `logging.supportContent` grant is in force (engine 3.8.0) | `--log-level` | |
| `ZALO_LOG_FORMAT` | yes | `text` (default, timestamped lines) or `json` (one object per line) | | |
| `ZALO_LOG_MAX_SIZE`, `ZALO_LOG_KEEP` | yes | rotate `daemon.log` at this size (default `50m`, at least `4k`) and keep this many files (default 3) | | |
| `ZALO_AGENT_NO_UPDATE_CHECK` |  | any value: never run the `npm view` update check | | |
| `ZALO_API_VERSION` |  | protocol version announced to Zalo. Unset: the one Zalo's public chat page declares now (read from it at most every 6 h, kept in `zalo-web-version.json`), never below the built-in 699 | | |
| `ZALO_API_VERSION_AUTO` |  | `0` stops reading the version from Zalo's web page (the built-in 699 is then announced). Default on | | |
| `ZALO_QR_FLOW` |  | which QR login `login` uses. `official` is the default and the only value: Zalo's own QR login sequence, including the second QR an account with a trusted device is asked to scan, which makes this client a trusted companion device. Any other value (`legacy` included) is refused before Zalo is contacted | | |
| `ZALO_NET_PROBE` |  | what a daemon asks to learn whether the network is up while its socket is down (every 10 s): a URL, default a global search engine's lightweight page, or `off` to assume the network is always up and contact nothing but Zalo | | |
| `ZALO_STORAGE_PROVIDER` |  | key provider that protects the saved files at rest: `dpapi`, `keychain`, `secret-service`, `systemd-creds`, `kms`, `passphrase`, `env`. Default by platform; a Linux server without a desktop keyring must set one. See [security.md](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/security.md) | | |
| `ZALO_RETENTION_MESSAGES`, `ZALO_RETENTION_MEDIA` | yes | `keep` or `<N>d`: the age rules of the local cache, over `storage.json`'s `retention.messages` / `retention.media` (see [Storage quotas and retention](#storage-quotas-and-retention)) | | |
| `ZALO_STORAGE_MIN_FREE` |  | the free space a download leaves on the disk (`2GB` by default, `0` for none), over the runtime policy's and `storage.json`'s `quota.minFree` (see [room before downloading](#room-before-downloading-quotaminfree)) | | |
| `ZALO_SQLITE_JOURNAL` |  | the journal every SQLite database is opened with: `auto` (default) picks a rollback journal (`TRUNCATE`) when the account folder is on a network filesystem (NFS, SMB/CIFS, 9p, FUSE and the other shared filesystems) and WAL otherwise; `wal` or `truncate` decides. WAL maps its `-shm` file into memory, and a mapped page of a network file that goes away (an NFS server switching to its mirror) kills the process with SIGBUS. An existing WAL database switches on open (checkpointed, no row lost; while another process holds it, at a later open); an older engine puts it back in WAL by itself | | |
| `ZALO_GROUPS_ON_LEAVE` | yes | `purge` (default) or `keep`: what a left, removed-from, blocked-from or disbanded group's local history becomes, over `storage.json`'s `groups.onLeave` (see [Leaving a group](#leaving-a-group-groupsonleave)) | | |
| `ZALO_STORAGE_DKEY_LAYER` |  | `1` / `0`: lock everything a login does not need under the account's login `dkey` as well. Default off | | |
| `ZALO_DPAPI_SCOPE`, `ZALO_SYSTEMD_CREDS_WITH_KEY`, `ZALO_KMS_BACKEND`, `ZALO_KMS_KEY`, `ZALO_STORAGE_PASSPHRASE_FILE`, `ZALO_STORAGE_KEY` |  | the chosen provider's options (`ZALO_STORAGE_KEY`: the `env` provider's key, weak by design) | | |

`oa listen` takes its port from `--port` (default 3000). There is no `ZALO_OA_WEBHOOK_PORT` variable. Its OA secret key for the signature check comes from `--secret` or the `ZALO_OA_SECRET` environment variable; prefer the variable for a service, since a flag is visible in the process list.

### Client events (`clientEvents`, engine 4.3.0)

With `clientEvents` on, a chat client also hears what happens on the account's other devices and at the other side. Each is a [system event](MCP-Server#system-events-in-the-buffer-engine-300) of one shape: `{system: true, forClient: true, type, threadId, threadType, …, text, timestamp}`, with ids as text and `threadId` null when it is about the account and not one conversation.

- `catchUp: true` marks a change that happened while the server was away: show it, ring no bell.
- A hidden chat's events come only with `hiddenChats: "include"`.
- `reaction` now has the `icon`, and `count`, how many reactions the message has. `typing` (`userId`, `action`: `typing`, or `fsending` for sending a file) is gone after 10 seconds, or 20 for a file.

| `type` | Fields | When |
|---|---|---|
| `receipt` | `userId`, `status` (`delivered`, `seen`), `upToMsgId` | Someone was sent, or read, the conversation up to that message. Only the latest per person and status is kept |
| `recall` | `msgIds`, `cliMsgId`, `isSelf: true` | The account recalled its own message, on any device (another person's comes as `undo`, to every reader) |
| `message_deleted` | `msgIds` | Messages deleted for this account only |
| `conversation_deleted` | `upToMsgId` | The conversation deleted for this account, up to that message |
| `friend` | `action`, `userId`, `userIds`, `name`, `message`, `source`, `isSelf` | `action`: `added`, `removed`, `request`, `request_undone`, `request_rejected`, `requests_seen`, `blocked`, `unblocked`, `call_blocked`, `call_unblocked`, `close_added`, `close_removed`, `list_changed`. `isSelf`: the account did it |
| `group` | `action`, `actorId`, `memberIds`, `isSelf`, and `name`, `avatar`, `settings`, `link` or `pending` with the change | `action`: `joined`, `left`, `removed`, `blocked`, `admin_added`, `admin_removed`, `renamed`, `avatar`, `settings`, `link`, `join_request`, `type`, `invitations` |
| `board` | `action`, `kind`, `itemId`, `title`, `userId`, `isSelf` | `action`: `created`, `updated`, `removed`, `pinned`, `unpinned`, `reordered`, `changed` (read the board again), `accepted`, `declined`; `kind`: `note`, `link`, `pinned_message`, `poll`, `reminder` or null |
| `reminder_due` | `reminderId`, `when` (`now`, `in_30_minutes`, `in_1_day`), `title`, `startTime` | A reminder falls due |
| `conversation_state` | only the fields that changed: `pinned` and `pinnedAt`, `archived`, `mutedUntil` (epoch ms, -1 until unmuted, null not muted), `labels`, `markedUnread`, `autoDeleteTtl` (ms, 0 off), `blockSharing` | A conversation pinned, muted, archived, labeled, given an auto-delete time, or its copying and forwarding blocked. An unread mark set on another device comes as `read_state` |
| `account_state_changed` | `what`, and `changed` (`[{setting, value}]`) for `settings` | Read that list again. `what`: `settings`, `labels`, `quick_messages`, `auto_reply`, `catalog`, `devices`, `aliases`, `profile`, `bank_accounts`, `blocked_official_accounts`, `stickers`, `hidden_chats` (only with `hiddenChats: "include"`) |
| `presence` | `userId`, `lastOnline` | A person's last-online time, at most once a minute each; never while the account hides its own |
| `resync` | | The changes made while the server was away could not all be read: read friends, groups, labels and settings again |

### `mcp-config.json` keys

| Key | Default | Meaning |
|---|---|---|
| `watchThreads` | `["dm:*", "group:*"]` | which conversations are buffered: `dm:*`, `group:*`, `dm:<id>`, `group:<id>` |
| `triggerKeywords` | `["@bot"]` | words that mark a message as needing attention |
| `limits.autoDigestThreshold` | 50 | unread count above which tools return a digest |
| `limits.bufferMaxAge` | `"2h"` | how long a message stays in the live buffer |
| `limits.bufferMaxSize` | 500 | messages kept **per thread** in the live buffer |
| `media.downloadDir` | `null` | media root for this server (files there are sealed under the account's media key, like the default root) |
| `media.autoOpen` | unset (= `true` on stdio, `false` over HTTP) | `zalo_view_media` opens the file with this machine's viewer (through a tempfile). Over HTTP it never opens anything |
| `media.onOpen.threads` | none (off) | (engine 4.1.0) the conversations (ids as text) whose videos, files over `media.onOpen.maxBytes` and files of unknown size stay on Zalo until the message is opened (`zalo_view_media`, or `sync-media --msg <msgId>`). **Zalo's links expire: a file first opened much later may be gone.** In an account's own policy only |
| `media.onOpen.maxBytes` | `"30MB"` | (engine 4.1.0) the largest file fetched without being opened in those conversations |
| `media.deliver` | photo, gif, doodle, sticker, voice, audio `inline`; video, file `link` | per kind: `inline`, `link` or `tempfile` (see `ZALO_MCP_MEDIA_DELIVER`). Inline over `inlineMaxBytes`, or of a type a client cannot render (pictures go inline only as JPEG, PNG, GIF or WebP, so a JPEG XL photo goes as a link), goes as a link; a tempfile for a client on another machine goes as a link |
| `media.inlineMaxBytes` | `5242880` | largest picture or voice message sent inline (5 MB is about 6.7 MB of base64 in the model's context) |
| `media.allowDeliver` | `["inline","link","tempfile"]` | the modes a call, or the defaults, may pick. A CRM server can leave out `tempfile` |
| `media.linkTtl` | `"10m"` | how long a media link works |
| `media.tempfileTtl` | `"10m"` | how long a decrypted copy stays before it is deleted |
| `media.linkAuth` | unset (= `auto`) | `auto`, `bearer` or `capability` (see `ZALO_MCP_MEDIA_LINK_AUTH`) |
| `media.linkRateLimit` | `60` | requests a minute one client address may make to media links (and 10 unknown tokens a minute), then `429` |
| `media.capability.maxClients`, `.ttl` | `3`, `"15m"` | a capability link that leaves this machine serves at most this many distinct client addresses, each for this long from its first request (load balancers, a reconnect on a new network, a video player's range requests). Raise per account in `accounts.<ownId>.media.capability` |
| `uploads.inlineMaxBytes` | `"10MB"` | the decoded bytes of every `{data}` file item of one MCP call together (at most `32MB`); the MCP request body limit follows it (base64 is 4/3 of the bytes, plus 1 MB) |
| `uploads.maxBytes` | unset (= the account's Zalo file limit) | one upload into the account's store (`POST /zalo/files`, a `zalo_file` upload link, `file put`). The default is the largest file Zalo lets this account send, read from the session's own settings (the share-file limit, bounded by the zCloud upload limit; 1 GB on current settings, the same for free and paid plans through this engine's upload). A value here only lowers it; usage reports show the effective value and whether it is Zalo's (`sources.maxBytes`) |
| `uploads.urlMaxBytes`, `uploads.urlTimeout` | unset (= the account's Zalo file limit), `"60s"` | one `{url}` file item the server downloads, checked while it streams |
| `uploads.quota` | unset (= two files of `maxBytes`, 2 GB on current settings) | what the account's upload store (`accounts/<ownId>/uploads/`) holds at once; an upload over it is refused with `507` |
| `uploads.ttl` | `"24h"` | how long an upload nobody sent is kept |
| `uploads.recordWait` | `"10m"` | an upload a send used is removed as soon as the message is recorded (the listener stored it and the media store has its file); one never recorded goes after this long. A failed send keeps it for a retry |
| `uploads.uploadLinkTtl` | `"15m"` | how long a `zalo_file` `upload_begin` link waits for its file |
| `uploads.warnAt` | `0.8` | the share of `uploads.quota` where the store's `level` (usage reports) turns `warn` |
| `uploads.localPaths` | `"loopback"` | who may name a path on this machine in a tool input: `loopback` (a stdio client, an HTTP client on this machine), `any`, or `none`. File only, never a policy |
| `uploads.localPathRoots` | `[]` | folders whose paths any caller may name (a folder another container shares with this one). File only |
| `uploads.allowPrivateUrls` | `false` | a `{url}` item may reach a private, loopback or link-local address (a LAN that serves its own files). File only |
| `trustedProxies` | `null` (none) | reverse proxies whose `X-Forwarded-For` is believed (see `ZALO_MCP_TRUSTED_PROXIES`). List your proxy's address, or the per-client limits see one client |
| `notify.enabled`, `.thread`, `.on`, `.cooldown` | off | notify a Zalo group when the agent is away |
| `webhook`, `webhookSecret` | `null` | push each message to a URL, signed (prefer `ZALO_WEBHOOK_SECRET`) |
| `webhookBatchSize` | `1` | events per webhook POST (1–100) |
| `webhookMaxAge` | `"24h"` | an undelivered webhook event older than this is dead-lettered |
| `httpPort`, `host` | `null` | HTTP port and bind address |
| `tls.cert`, `tls.key` | `null` | HTTPS |
| `publicUrl` | `null` | the one public address of the server (see `ZALO_MCP_PUBLIC_URL`): MCP endpoint, OAuth issuer, secure and QR page links. Per account in `accounts.<ownId>.publicUrl` |
| `oauth.clientId`, `.clientSecret`, `.redirectUris` | `null`, `null`, `[]` | the primary OAuth client (§3.4 "OAuth for remote connectors"). A secret makes it confidential; with no secret and some `redirectUris` it is a public client (PKCE only). Either turns OAuth on |
| `oauth.clients[]` | `[]` | more OAuth clients: `{clientId, clientSecret?, redirectUris?}` each |
| `oauth.allowDynamicRegistration` | unset (= `false`) | see `ZALO_MCP_OAUTH_DYNAMIC_REGISTRATION` |
| `oauth.secretsAsBearer` | unset (= `false`) | see `ZALO_MCP_OAUTH_SECRETS_AS_BEARER` |
| `oauth.accessTokenTtl`, `.refreshTokenTtl` | unset (= `1h`, `30d`) | OAuth token lifetimes; the refresh token's is sliding (every refresh starts it again). At least `1m` |
| `oauth.issuerUrl` | `null` | deprecated name of `publicUrl`, still read when no `publicUrl` source is set |
| `confirmMode` | unset (= `agent`) | `agent`, `human` or `off`: who confirms a destructive tool action. Set `agent` for an AI agent; `human` makes the server ask the user itself |
| `clientEvents` | unset (= `false`) | (engine 4.1.0) see `ZALO_MCP_CLIENT_EVENTS` |
| `preapproveVoiceToText` | unset (= `false`) | (engine 4.1.0) see `ZALO_MCP_PREAPPROVE_VOICE_TO_TEXT` |
| `groupConfirm` | | deprecated: `false` means `confirmMode: "off"` when no confirm mode is set |
| `hiddenChats` | unset (= `exclude`) | `exclude`, `contentless` or `include`: what agents see of hidden chats (see the variable above) |
| `allowPinArgument` | unset (= `false`) | `true` lets the hidden-chat tools take the PIN as an input; it then sits in the client's logs |
| `ownMyDocuments` | unset (= `false`) | `true` passes the owner's own My Documents messages to the agents, marked `isSelf: true` (see the variable above; engine 3.3.1) |
| `readMarks` | unset (= `"off"`) | `"on"` lets the account's chats be marked read on Zalo on their own (a fully automatic account); `"off"` leaves them unread for the owner (see the variable above; engine 3.8.0) |
| `bots` | unset (no bot runs, nothing changes) | `{<bot>: {mode, handler, owners, enabled, pollTimeout, webhookUrl, pacing, quota}, kickedNotice?: {chat, owner, ownerSignedOut, timeZone}}`: the account's Zalo Bots its daemon runs, and the notices they send while the account is open elsewhere (`kickedNotice`, neutral English defaults; engine 3.11.0; `ownerSignedOut` and `timeZone` engine 3.12.0) (defaults: `webhook` when the bot has a `webhookUrl`, else `poll` (development and tests only: Zalo keeps no queue), `companion`, `true`, `30` (at most 50), `1s` per chat, `10` a second per bot, `3000` a month); tokens come through the admin API, never here. Also a policy key, in an account's own policy only (see [Zalo Bot](Zalo-Bot#in-an-accounts-daemon-the-bot-channel); engine 3.7.0) |
| `botEvents` | unset | `{url}`: the edge's event stream webhook-mode bots are pulled from (see [Zalo Bot](Zalo-Bot#4-webhook-mode-the-edges-event-stream); engine 3.7.0) |
| `routing.guidelines` | unset | the account's policy, or the `routing` block of `mcp-config.json` (engine 3.8.0): the guidelines the owner wrote for his assistant that also apply to the other agents bound to the account, by scope (`all`, `agents`, `agent:<slug>`, `chat:<conversation id>`, `group:<permission group id>`), each with a `routed` switch (default on), the account's permission groups (`owner`, `people`, `labels`, `everyone`, each with a `where`: `any`, `dm`, `group`, `threads` or `labels`; first match wins; `who: "groups"` is deprecated, read as `everyone` with `where: {kind: "threads"}`; engine 3.9.0), an audience scope `{who, where}` beside the scope strings (engine 3.9.0) and `instructionsMax` (default 4000 characters). An agent's MCP instructions get a `YOUR GUIDELINES` section, narrowest first (a conversation's, a person's or a label's, a permission group's, the agent's own, then every agent's or the account's), so a cut at `instructionsMax` drops the broadest; guidelines never widen what the sender's permission allows, and when two conflict the narrower one wins (engine 3.9.0); `zalo_inbox` `guidelines` returns those in force; routed messages carry `route.guidelines` (ids) and `route.guidelinesRev`. When the sender is the owner, a routed agent gets every guideline whatever its `who`, `where`, permission group or label (only another agent's, `agent:`, and the assistant's own, `routed: false`, stay out), in three tiers, each narrowest first: what reaches the conversation (plus every guideline whose `where` names it), then what reaches the conversation's other person, then the rest, so a cut drops the rest first; any other sender is matched as before (engine 3.10.0) |
| `routing.briefAgents` | unset (none) | accepted and ignored since engine 3.11.0: any agent bound to the account, the Companion aside, whose rules let it read a conversation may read the assistant's Chat history brief of it with `zalo_inbox` `brief` (`threadId`; `forMsgId` when it answers a message, needed only by an agent on a server that asks for no token). Until 3.10 it listed the agents allowed (engine 3.8.0). The answer is kept in memory only, five minutes |
| `routing.assistant` | unset | the account's policy, or the `routing` block of `mcp-config.json` (engine 3.8.0): `{url}`, where the routed agents' calls of the assistant's shared features go (its scheduled tasks, tasks, reports, workspace files, rules), through `zalo_inbox` `assistant`, open to every MCP connection but the assistant's own (a bound agent, or one bound to none); the receiver decides per call what the caller may do, and the call is signed like the webhook. Each call carries `actingFor`, the engine's own access decision `{owner, callId: null, forMsgId, level, group, callerId, threadId}`: naming a message (`forMsgId`), that sender's rule; naming none, the owner on every signed-in connection, and for an agent on a server that asks for no token only naming no conversation (with a `threadId` refused `FOR_MSG_REQUIRED`) (engine 3.11.0; see [Levels](#levels-what-an-agent-may-do-routingaccess); the owner's proofs of 3.8 and `owner_access` are gone since engine 3.9.0) |
| `routing.myDocuments` | unset | the account's policy, or the `routing` block of `mcp-config.json` (engine 3.8.0): `{handler: companion \| routes \| agent:<slug>, words}`. With it, the owner's own My Documents message goes to an agent only when tagged (with an agent handler, engine 3.9.0, the call forms that work elsewhere for that agent since engine 3.11.0: `@` in call position and `#` anywhere outside quotes, of its slug, its name (several words too: `@Shop AI …`, `#Shop AI`), its `callNames` or one of `words`, and its name or a call name plain as the whole message or followed by `,` or `:`; case and Vietnamese accents are ignored; the agent's `routing.callForms` apply here too (engine 3.14.0): a form it does not take does not call, the plain name always does; with `routes`, a route's trigger or `@<agent>`); anything else is observed only. `zalo_inbox` `route_test` takes the same path for the account's own thread or `me`. Unset: My Documents is routed like any chat |
| `routing.callNames` | unset | the account's policy (engine 3.9.2): `{"<agent slug>": ["@AI", "Shop AI", …]}` (at most 50 agents of 20 names), the other names a responder answers to; since engine 4.0.0 the account's Companion only (names listed for a routed agent call nobody: an agent is called by its routes' trigger words). Each calls it: `@Name`/`#Name` among the first three words, `#Name` anywhere outside quotes when nothing in call position names a responder (engine 3.10.1; before, only at the end), or the plain name as the whole message or followed by "," or ":"; a plain name that only starts a sentence is the sender's own words. From the owner always; from anyone else where a route to that agent lets him use its trigger |
| `routing.peers` | unset | the account's policy (engine 3.9.2): `{rank, accounts: [{phone, rank, names}]}` (at most 20 accounts of 60 names), the owner's other accounts of the service. A group call several of them would take is answered by exactly one: the account it was sent from, else the one it @mentions, else the first in the order among those in the group; the others route it to `nobody` (`route.by: "peer"`, or `elsewhere: true` with routing off) |
| `routing.callForms` | unset (both forms) | the account's policy (engine 3.13.0; the Companion only since engine 4.0.0): `{"<agent slug>": ["@", "#"]}` (at most 50 agents), the forms a responder's slug and its `callNames` call in, as a route trigger's `forms`: `@` at the start of a message or within its first three words, `#` anywhere outside quotes, or both. The plain name ("AI, …") always calls. A sign the responder does not take, in call position, names nobody here, so in a group it is addressed elsewhere |
| `routing.mentionCalls` | unset (`{self: false, all: true}`; engine 4.0.0, before `{self: true, all: false}`) | the account's policy (engine 3.13.0): `{self, all}`. The owner's own @All never calls; a mention still opens a typed call after it (`@Account #dev`). Whether a real Zalo mention of the account in a group (a mention span with its own user id, not a typed "@Name") calls its Companion as its name would (`self`), and whether @All does (`all`); `route.by` and `call.by` say `mention`. A reply quoting a message one of the account's agents sent goes to that agent (`by: "reply"`) even when it also mentions the account (engine 3.17.0): an explicit call in it still wins, and only a mention that quotes no agent's message calls the Companion. A mention of the sender's own id never counts. In a group each account then answers only what is addressed to it: a message addressed elsewhere (a leading mention of another user, an `@word` or `#word` in call position naming none of its responders, a name of one of the owner's other accounts in `routing.peers` in `@` or `#` form anywhere, or (engine 3.14.0) a name another user's assistant goes by in that group, in call position, its plain name too: "Bot B, …") goes to `nobody` (`route.by: "elsewhere"`), and any other group message from the owner goes to `nobody` (`route.by: "own"`). A hashtag later in a customer's message (`#order`, `#sale`) still takes the routes and the default. Another user's assistant is known in a group once it has written there and its message is known as an AI's: by the name its mark gives (`🤖 <name>:`) and the Zalo name of the account it wrote from; kept in memory 30 days per group, a name of this account's own responders always wins. Direct messages are unchanged |
| `routing.aiMarkRequired` | unset (`false`) | (engine 4.1.0) `true`: every text an MCP caller sends starts with `🤖`. The voice `assistant` puts the agent's mark, the voice `me` and a caller bound to no agent a bare `🤖`. No caller can turn it off |
| `routing.unmarkedCredentials` | unset (empty) | (engine 4.1.0) with `aiMarkRequired`: the credentials through which people or the service itself write (at most 50); their texts stay as they are. In an account's own policy only |
| `routing.agents[i].powers` | unset (no limit) | (engine 4.2.0) what one agent may do on its own. `work: false`: it only answers, in the conversations sent to it. `risky`: `ask` (the owner confirms each guarded action), `account` (as `confirmMode` says) or a list of kinds the agent may confirm itself. `workUntil` and `riskyUntil` end a power at a time |
| `routing.aiMarks` | unset | the account's policy (engine 3.9.2): at most 200 marks (1 to 40 characters) the AI agents of the owner's other accounts start their messages with (see [Levels](#levels-what-an-agent-may-do-routingaccess)) |
| `logging.supportContent` | unset (off) | policy only (account; engine 3.8.0): `{"until": "<ISO-8601 UTC>", "grant": "<32 hex>"}`, `until` at most 31 days ahead: a timed support view of the private content the daemon log otherwise redacts. Each line showing some starts with `[support-content]`; redaction resumes by the clock when `until` passes; `null` turns it off at once. While the grant is in force, the per-message lines of `mcp start` and `listen` (each message and recall handed to the agents or reported) are written at `info` instead of `debug`, so the default log level shows them; `mcp start`'s line carries the message id, kind and sender, and the sender's name and text under the grant; another account's lines keep their level (engine 3.10.0) |
| `approval.secret` | unset (= `auto`) | `auto`, `pin`, `password` or `none`: what an approve page asks besides a click (see the variable above) |
| `approval.deliver` | unset (= `result`) | `result`, `webhook` or `both`: where a one-time page's link goes |
| `admin.tokenFile` | `null` | see `ZALO_MCP_ADMIN_TOKEN_FILE` |
| `admin.clientCa` | `null` | see `ZALO_MCP_ADMIN_CLIENT_CA` |
| `presence.mode`, `.idleTimeout`, `.minConnected`, `.maxWakesPerHour`, `.warmWait`, `.connectOnStart`, `.catchUpEvery`, `.maxLeases`, `.leaseTtl`, `.leaseTtlMax`, `.waitHoldsSocket`, `.onKick` | see [Users, the always-on cap and on-demand presence](#users-the-always-on-cap-and-on-demand-presence) | on-demand presence of an `mcp start --http` / `listen --daemon`; per account in `accounts.<ownId>.presence`; the runtime policy beats it |
| `session.renew.enabled`, `.daysBefore`, `.linkTtl` | unset (= `true`, `7`, `"24h"`) | the renewal link an `mcp start --http` server with a `publicUrl` opens before the saved login ends (see [renewing the saved login](#renewing-the-saved-login-sessionrenew)) |
| `accounts.<ownId>` | | any of the above, for one account |

A key that is not in this table is ignored without a message. (The `mode` key in older files is accepted and never read.)

### `storage.json` keys

`<CONFIG_DIR>/storage.json` is read by **every** command, not only the MCP server: it chooses how the saved files, the message database and the media are sealed, and sets the local cache's quota, retention and group-exit rules. It holds no secret. Samples per platform: [`storage/`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/storage/).

| Key | Default | Meaning |
|---|---|---|
| `provider` | by platform: `dpapi` (Windows), `keychain` (macOS), `secret-service` (Linux desktop) | `dpapi`, `keychain`, `secret-service`, `systemd-creds`, `kms`, `passphrase` or `env` (`ZALO_STORAGE_PROVIDER` wins). A Linux server without a desktop keyring must set one; nothing falls back to plaintext. On a VPS: `passphrase`, handed over by systemd through `LoadCredentialEncrypted=` ([Security](Security)) |
| `dkeyLayer` | `false` | also lock everything a login does not need under the key Zalo returns at each login (`ZALO_STORAGE_DKEY_LAYER`); local data then opens only after a login |
| `dpapi.scope` | `CurrentUser` | or `LocalMachine` (a Windows service) |
| `systemdCreds.withKey`, `systemdCreds.user` | `auto` | `host`, `tpm2`, `host+tpm2` or `auto`; `user: true` for a unit with `User=` (needs systemd 256) |
| `kms.backend`, `kms.key` | | `aws`, `gcp`, `azure` or `vault`, and the key id (`ZALO_KMS_BACKEND`, `ZALO_KMS_KEY`); the cloud SDK is an optional peer dependency you install |
| `passphrase.file` | | a file holding the passphrase (`ZALO_STORAGE_PASSPHRASE_FILE`); under systemd, `$CREDENTIALS_DIRECTORY/zalo-storage-passphrase` is found with no setting |
| `env.variable` | `ZALO_STORAGE_KEY` | the variable that holds the `env` provider's key (weak: warned about on every start) |
| `accounts.<ownId>.<provider section>`, `accounts.<ownId>.dkeyLayer` | | one account set apart, e.g. a tenant's KMS key (`accounts.<ownId>.kms.key`): it beats the top level **and** the environment for that account, so the daemon, `za`, the purge and the backup units all open its keyring. `account security provider kms <ownId> --key <id>` writes it |
| `rowMac.verifyOnRead` | `actions` | `off`: quote, forward, delete, recall, react, pin and `msg media` no longer check the cached row's MAC first |
| `quota.*`, `retention.*` | no limit, `minFree` `2GB`, `keep` | storage quotas, the disk reserve and age rules, also per account under `accounts.<ownId>`: [Storage quotas and retention](#storage-quotas-and-retention) |
| `groups.onLeave` | `purge` | what a left group's local history becomes, also under `accounts.<ownId>.groups`: [Leaving a group](#leaving-a-group-groupsonleave) |

A `storage.json` that is not valid JSON stops every command that needs a key (a setting that might weaken the protection is never guessed). The provider keys are read at start only: the runtime policy refuses them as `restartRequired`.

---

## 3. Recommended setups

Each setup lists the files and the commands. Replace `<ownId>` with the account id from `zalo-agent account list`, and every `CHANGE_ME…` with a value from `openssl rand -hex 32`.

### 3.1 Local · AI agent · stdio

For Claude Code, Claude Desktop or Cursor on the machine that holds the account. No port, no token: the client starts the server and talks to it over stdin/stdout.

- Files: none required. Optional [`mcp-config/local-agent.json`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/mcp-config/local-agent.json) at `~/.zalo-agent-cli/mcp-config.json`.
- Client: [`clients/claude-code-stdio.json`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/clients/claude-code-stdio.json) (`~/.claude/settings.json`, or the client's equivalent).
- Several accounts: one server entry per account, each with its own `--account`.

### 3.2 Local · same machine · HTTP on loopback

For a backend, n8n or a container on the same host that cannot use stdio.

```bash
# ~/.zalo-agent-cli/server.env (mode 0600), e.g. use case b's server-loopback.env:
#   ZALO_MCP_HTTP_PORT=3847
#   ZALO_MCP_AUTH_TOKEN=CHANGE_ME_64_HEX_CHARACTERS
zalo-agent --env-file ~/.zalo-agent-cli/server.env mcp start --account <ownId>
```

- The default bind is `127.0.0.1`: nothing off the machine can connect. **Still set a token**: any local user, and any web page in a browser on the machine, can otherwise reach it (the server answers every origin).
- A Docker container reaches a loopback-bound server through `host.docker.internal` on Docker Desktop (Windows, macOS). On Linux, give the container `--add-host=host.docker.internal:host-gateway` and bind to the Docker bridge address (`ZALO_MCP_HOST=172.17.0.1`) rather than `0.0.0.0`.
- Use [`env/crm-backend.env`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/env/crm-backend.env) as the starting point and remove the webhook lines if you do not need them.

### 3.3 LAN · AI agents and a CRM on other machines

```bash
zalo-agent --env-file /etc/zalo-mcp/lan.env mcp start --account <ownId>
```

- Files: [`env/lan-server.env`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/env/lan-server.env) and, if you want one, [`mcp-config/lan.json`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/mcp-config/lan.json).
- Bind to the LAN address (`ZALO_MCP_HOST=192.168.1.20`), not `0.0.0.0` on a multi-homed host. **The token is mandatory**: without one the server prints `WARNING: no --auth token` and serves anyone who can reach the port.
- Firewall the port to the subnet as well (`ufw allow from 192.168.1.0/24 to any port 3847`).
- HTTP on a trusted LAN is acceptable; if the LAN is shared, add TLS with `ZALO_MCP_TLS_CERT` / `ZALO_MCP_TLS_KEY` (a certificate from your own CA or `mkcert`).
- A client uses `http://192.168.1.20:3847/mcp` with `Authorization: Bearer <token>`.

### 3.4 Internet · AI agents (claude.ai connectors, remote agents)

Keep the engine on loopback and put a TLS reverse proxy in front of it.

- Files: [`env/internet-server.env`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/env/internet-server.env), [`mcp-config/internet.json`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/mcp-config/internet.json), and one proxy sample: [`proxy/Caddyfile.internet`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/proxy/Caddyfile.internet) or [`proxy/nginx.internet.conf`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/proxy/nginx.internet.conf).
- The proxy must not buffer responses and must allow reads of at least 310 s: `/events/wait` holds a request for up to 300 s. Both samples are tested for it.
- **Idle connections are kept 75 s** (engine 3.11.0; headers 80 s), by the MCP server and the fleet controller alike: longer than a proxy should keep its own idle upstream connections, so the proxy never sends a request on a socket the server is just closing (before, Node's default 5 s now and then gave a reset and a 502 the caller cannot retry). Keep the proxy's idle upstream timeout under 75 s.
- **Authentication:** a bearer token for scripts and backends; OAuth 2.1 for remote connectors that insist on it (below). Set `ZALO_MCP_PUBLIC_URL` (or `publicUrl`) to the public `https://` address: the OAuth issuer, the MCP endpoint and every link to a one-time page are built from it. Without it the links use the server's own address, and the OAuth metadata and the `WWW-Authenticate` header are built from the request's `Host` header (`X-Forwarded-Host` / `X-Forwarded-Proto` only from a proxy in `trustedProxies`); with OAuth on and the server listening off loopback, it refuses to start without one. (`ZALO_MCP_ISSUER_URL`, `--issuer-url` and `oauth.issuerUrl` are its deprecated 2.x names and still work.)
- Native HTTPS (`--cert` / `--key`) without a proxy works, but the engine **also tries to listen on port 443** next to your port. Prefer the proxy.
- Add what the engine does not have: an IP allow-list at the proxy, and a log that never records the `Authorization` header. The engine limits only the OAuth endpoints' request rate. The server answers most origins with `Access-Control-Allow-Origin: *` (not a `/register` answer carrying a client secret); strip or replace the header at the proxy if browsers should not call it.

#### OAuth for remote connectors (Claude.ai, Claude Desktop, Gemini)

OAuth is **off unless you turn it on** (since 3.0.1): a server with only `--auth` / `ZALO_MCP_AUTH_TOKEN` serves bearer tokens and answers `404` on every OAuth route, the discovery documents included. It is on when a client is configured (`ZALO_MCP_OAUTH_CLIENT_SECRET`, `oauth.redirectUris`, or an `oauth.clients[]` entry) or dynamic registration is.

**Before the first connection**

1. The public address: `ZALO_MCP_PUBLIC_URL=https://zalo.example.com`. It is the issuer, and the MCP endpoint is `<publicUrl>/mcp`. A base path works (`https://zalo.example.com/a/<ownId>`): the server also answers the path-inserted discovery URLs (`/.well-known/oauth-authorization-server/a/<ownId>`), and the multi-account Caddyfile (`fleet generate --domain`) routes them from the host root to the account.
2. A server secret to sign tokens with: the bearer token (`ZALO_MCP_AUTH_TOKEN`), else the first client secret. The signing key is derived from it per account, so a token of one account is refused by another. Changing it signs every OAuth client out.
3. A confirmation password: `zalo-agent mcp approver set --account <ownId>`. Every connection opens a one-time page on this server in the browser of the person connecting; it shows which client asks and where it returns, and asks for this password (with `approval.secret: "pin"`, the hidden-chat PIN instead). Only after **Approve** does the client get a code. With no approver secret set, `/authorize` refuses and says so.

**Static client or dynamic registration**

- **A static client** (recommended): you pick its id and secret, give both to the connector, and list the connector's callback URL. One client: `ZALO_MCP_OAUTH_CLIENT_ID`, `ZALO_MCP_OAUTH_CLIENT_SECRET`, `ZALO_MCP_OAUTH_REDIRECT_URIS`. More: `oauth.clients[]` in `mcp-config.json`, `{clientId, clientSecret, redirectUris}` each. A secret authenticates its own client at `/token` and nothing else: it is not a bearer token for `/mcp` (`oauth.secretsAsBearer: true` restores that 3.0.0 behavior). A client with `redirectUris` and no secret is a public client.
- **Dynamic registration** (`ZALO_MCP_OAUTH_DYNAMIC_REGISTRATION=true`): a connector registers itself at `/register` (RFC 7591) and gets a client of its own, public unless it asks for a secret, which is random per client and kept only as a hash. `redirect_uris` are required. At most 100 clients (one never used is dropped after a day when the list is full) and 10 registrations an hour per address; registrations survive a restart. Every connection still needs your approval.
- Redirect URIs match exactly. Only `https`, or `http` on `127.0.0.1`, `[::1]` or `localhost`, where any port matches (RFC 8252). `javascript:`, custom schemes and `http` elsewhere are refused.

**Claude.ai custom connector, and Claude Desktop** (Claude Desktop uses the connectors of your Claude account):

1. On the server: `ZALO_MCP_OAUTH_CLIENT_ID=zalo-connector`, `ZALO_MCP_OAUTH_CLIENT_SECRET=<openssl rand -hex 20>`, `ZALO_MCP_OAUTH_REDIRECT_URIS=https://claude.ai/api/mcp/auth_callback,https://claude.com/api/mcp/auth_callback`; restart.
2. In Claude: Settings → Connectors → Add custom connector. URL `https://zalo.example.com/mcp`; under Advanced settings, the OAuth Client ID and Client Secret above. (With dynamic registration on, leave both empty.)
3. Connect. A tab opens this server's approve page: type the confirmation password, Approve. Claude returns to the chat connected.

**Gemini** (Gemini Enterprise custom MCP connectors, Connected Apps):

1. On the server, a client for Gemini with the callback its setup form shows (Google's is `https://vertexaisearch.cloud.google.com/oauth-redirect`), e.g. in `oauth.clients[]`: `{"clientId": "gemini", "clientSecret": "<random>", "redirectUris": ["https://vertexaisearch.cloud.google.com/oauth-redirect"]}`.
2. In Gemini's form: the MCP URL `https://zalo.example.com/mcp`, authorization URL `https://zalo.example.com/authorize`, token URL `https://zalo.example.com/token`, the client id and secret, scope `mcp:tools` (or `ACCESS_VIEW_MANAGE_MCP_CONTENT` if it asks for that one).
3. Authorize: the approve page opens; type the confirmation password, Approve.

**Protocol.** Authorization code with PKCE `S256` only (`plain` and a missing challenge are refused); `redirect_uri` again at `/token`; `iss` in the authorization response (RFC 9207); an optional `resource` (RFC 8707) must be `<publicUrl>/mcp`. Scopes: `mcp:tools`, `offline_access`, `ACCESS_VIEW_MANAGE_MCP_CONTENT`; each grants this account's tools, there is no narrower scope. `client_credentials` serves a confidential client acting for itself (a backend). Routes: `/.well-known/oauth-protected-resource[/mcp]`, `/.well-known/oauth-authorization-server`, `/authorize`, `/token`, `/register` (when on), `/revoke`. There is no OpenID Connect (`/.well-known/openid-configuration` is `404`). `/register`, `/authorize`, `/token` and `/revoke` are rate limited per client address (`429` with `Retry-After`).

**Token lifetimes and revoking.** An access token lasts 1 hour (`oauth.accessTokenTtl`) and carries its issuer and audience, both checked. A refresh token lasts 30 days from its last use (`oauth.refreshTokenTtl`) and rotates on every refresh; one used twice revokes that whole connection, and the connector must be authorized again. To end a connection: `POST /revoke` (RFC 7009) with the token and the client's credentials; or remove the client from the configuration and restart (its tokens stop working at once); or, with the server stopped, delete `<account folder>/oauth-state.json` (every OAuth connection and registration). That file (`0600`) keeps the registered clients and one record per connection, with hashes only; authorization codes live in memory and do not survive a restart.

**Upgrading from 3.0.0.** `--auth` alone no longer turns OAuth on, and the OAuth client secret no longer defaults to it: set `ZALO_MCP_OAUTH_CLIENT_SECRET` (and its redirect URIs) to keep a connector. Dynamic registration is off by default. A client secret is no longer a bearer token. Tokens issued by 3.0.0 are not accepted: every connector authorizes again, through the approve page.
- **What the proxy samples route:** `/zalo/qr/*` to the login's QR port (18927), `/zalo/secure/*` and `/zalo/media/*` to the MCP server (media never compressed, so byte ranges and video seek work), and **`/zalo/admin/*`, `/metrics` and `/status` answer 404**: reach the admin API on loopback (`ssh -L 3847:127.0.0.1:3847 <host>`), over a VPN, or through a separate admin host only your console's address reaches ([use case d](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/use-cases/d-crm-backend/README.md)). Set `ZALO_MCP_TRUSTED_PROXIES=127.0.0.1` behind the proxy, or every client looks like the proxy to the media links' per-client limits.

### 3.5 Backend for a CRM

A CRM needs three things from an account: to **hear** new messages, to **send**, and to **catch up** after its own downtime. They are three different mechanisms.

**Hear: push by webhook.** Files: [`env/crm-backend.env`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/env/crm-backend.env), [`mcp-config/crm-backend.json`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/mcp-config/crm-backend.json).

- `mcp start` posts `{event: "message", accountId, msgId, threadId, threadType, senderId, senderName, text, timestamp, type, attachment, replyTo}` for each message that passes `watchThreads`, with `threadType` `"dm"` or `"group"`, and `event: "undo"` for a recall. `senderName` is the owner's alias for the sender first, with `senderAlias` and `senderZaloName` beside it. `listen -w` posts a different, richer shape (`{accountId, event, msgId, threadId, type, isSelf, uidFrom, dName, msgType, content, …}`) and also friend, group, reaction and read events. Pick one per account.
- Every delivery carries `Authorization: Bearer <secret>` and `X-Zalo-Signature: sha256=<hex HMAC-SHA256 of the raw body>`. Verify the signature over the **raw** bytes: [`clients/crm-webhook-receiver.mjs`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/clients/crm-webhook-receiver.mjs) (Node) and [`clients/crm_webhook_receiver.py`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/clients/crm_webhook_receiver.py) (Python) do.
- **Live events first** (engine 3.11.0). A message brought back after a drop (the self-heal's catch-up, gap recovery, a Zalo Bot's messages held while the account was open elsewhere) carries `recovered: true` beside `catchUp: true`, with its original `timestamp`, and waits in a second lane of the outbox that is sent only while no live event waits: a backlog of thousands of old messages never holds a new one back. Both lanes survive a restart; `mcp webhook status` counts the recovered ones (`pendingRecovered`).
- **Delivery is durable, ordered and at least once.** Each event is written to `webhook-outbox.db` in the account directory before anything sends it, so a receiver that is down, slow (a POST has 10 seconds) or answering anything but 2xx costs a backlog, not messages: the sender retries with waits of 1 s doubling to 30 s (engine 3.4.1; 5 min before), holds everything behind a failing event so order is kept, and carries on after a restart or crash. A payload the receiver refuses as malformed (400, 413, 422) is parked as a **dead letter**, and so is any event still undelivered after `ZALO_WEBHOOK_MAX_AGE` (24 h). Watch it with `zalo-agent mcp webhook status`, look with `mcp webhook list --dead`, and put events back with `mcp webhook retry`.
- **Acknowledge with 2xx at once, do the work afterwards, and de-duplicate on the message id.** At least once means a message can arrive twice (a crash after your reply, before the sender noted it). Every POST has `X-Zalo-Attempt`, and `X-Zalo-Delivery: <first>-<last>` (outbox numbers).
- **Batching.** With `ZALO_WEBHOOK_BATCH_SIZE=10` up to ten queued events go in one POST as `{"event":"batch","accountId":…,"count":N,"events":[…]}`, signed over the whole body; a lone event is still the plain payload. The sample receivers handle both. Turn it on when a backlog or many accounts make one POST per message too many.
- **System events** go through the same webhook (ids and counts only, never a name): `account_state` (the account's state: `stopped`, `idle`, `connecting`, `connected`, `kicked`, `yielded`, `login_needed`, `signed_out`, `maintenance`; see [on-demand presence](#users-the-always-on-cap-and-on-demand-presence)), `storage_quota` ([quotas](#storage-quotas-and-retention)), `group_gone` ([leaving a group](#leaving-a-group-groupsonleave)), `queue_overflow` (Zalo dropped part of the offline queue: `{event, accountId, fromTs, toTs, queues, direct, groups, pending, command}`; group messages are read back from the groups' cloud store, a 1-1 gap stays pending with the `sync --from` command that restores it), `session_expiring` (the saved login ends by itself about 90 days after its QR login, and nothing renews it: `{event, accountId, expiresAt, daysLeft, expired, threshold, command, at}`, once per threshold crossed, 14, 7, 3 and 1 days left and `threshold: 0` once ended, remembered across restarts; renew with a QR login, `zalo-agent --account <id> login` then a restart, or the fleet controller's QR add, which keeps the device id; once it has ended `account_state` `signed_out` follows; with a `publicUrl`, from 7 days before the end it carries a one-time renewal link, `renewUrl` with `renewExpiresAt`, and goes out again with each new link, see [renewing the saved login](#renewing-the-saved-login-sessionrenew)), `session_renewed` (the phone renewed the login through that link and the server uses it now: `{event, accountId, expiresAt, daysLeft, deviceKept, at}`) and, with `approval.deliver: "webhook"`, `approval_requested`. A message that arrives while the socket is parked is delivered on the next connect with `catchUp: true`. Route on `event` and ignore one you do not know.

**Hear: pull.** `GET /events/wait?timeout=55&since=<cursor>` returns every message already waiting in the buffer (`&limit=<n>` caps how many), or `{"status":"timeout"}`, with a cursor to resume from. The reply has `messages` (in order), `count`, `hasMore` and `cursor`, the **last** message's, so `since=<cursor>` continues exactly where the batch ended; `message` is the first. **Breaking in 3.0.0:** the default was one message per call; a client that reads only `message` and continues from `cursor` now skips the rest of the batch: read `messages`, or send `limit=1`. With a `limit`, drain a backlog by calling again at once while `hasMore` is true; `settle=200` (ms, at most 5000) waits that long after the first message so a burst lands in one reply. The same `limit` and `settleMs` exist on the `zalo_wait_for_message` tool and as `mcp wait --limit --settle`. The buffer behind it holds up to `limits.bufferMaxSize` messages per thread for `limits.bufferMaxAge` (the CRM sample raises both to 2,000 and 6 h). Past that, read the cache with `zalo_get_history` / `zalo_get_messages`.

**Send.** A JSON-RPC call to `POST /mcp`: [`clients/crm-send-message.sh`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/clients/crm-send-message.sh). Send `Accept: application/json, text/event-stream` (without both the server answers 406); the reply is one SSE `data:` line, and a successful send returns `{"success":true,"msgId":…,"cliMsgId":…,"threadType":"dm"}` (`threadType` is `"dm"` or `"group"`, in the call as in the reply). `threadId` is a user id for a direct message or a group id for a group. Each `/mcp` request builds a fresh server with all 39 tools, which costs a few milliseconds of CPU: fine for a CRM, and the reason one account tops out at roughly 60–170 requests/s (see [`docs/deployment.md`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/deployment.md) §1.4).

**Catch up.** After downtime, ask for what was missed: `zalo_get_history` per thread (with `since` set to when you stopped, or `last`, it returns that period oldest first and pages with `nextSince`), or `zalo-agent sync --from <date>` (which can ask the owner's phone to confirm).

**Hidden chats and the secure input page.** The account's hidden chats are left out of everything a CRM reads (`hiddenChats: "exclude"`); `contentless` sends a webhook event `{event: "message", hidden: true, accountId}` with no thread id or content, the unread dot Zalo shows. Anything a person must type or approve (the hidden-chat PIN, a `confirmMode: "human"` approval) is a one-time page on the server's own port, `/zalo/secure/<token>`: the tool reply carries `secureUrl`, `ticketExpiresAt` (5 minutes) and `retryWith.ticket`; the CRM shows the link to the account owner and repeats the call with `ticket` once they are done. Route `/zalo/secure/` through the same proxy as `/mcp` and set `publicUrl` to its public address (links are never built from a request's `Host` header). The page needs no bearer token (its token is the key), sends `Cache-Control: no-store`, loads nothing from elsewhere, and its token is masked in the request log. See [`docs/deployment.md`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/deployment.md) §5.6.

**Approvals in the CRM's own UI.** With `approval.deliver: "webhook"` the link never goes through the agent: the server POSTs `{event: "approval_requested", accountId, kind, action, wouldDo, target, secureUrl, expiresAt, approverSecret}` to the webhook (queued and signed like a message event), the CRM shows `wouldDo` and the link to a person, and the tool result carries only `{confirmationRequired or pinRequired: true, approvalPending: true, ticket, ticketExpiresAt, deliveredTo: "webhook"}`. The CRM repeats the call with that `ticket` once the person is done; the ticket is not the page's token, so nothing in the result opens the page. Where the link must go through the agent, set a confirmation password (`zalo-agent mcp approver set`) or `approval.secret: "pin"`, so the page asks for something only the person knows.

### 3.6 Many accounts

One account is one process, one WebSocket, one SQLite file and one port: there is no multi-account mode inside a process. Run one **systemd instance per account** with its own env file:

- [`systemd/zalo-mcp@.service`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/systemd/zalo-mcp@.service): the instance name is the account id; the token and port come from `/etc/zalo-mcp/accounts/<id>.env`, so nothing secret is on the command line. Instances spread their start-up inside the daemon (`ZALO_START_JITTER=30` in `common.env`: every start logs in and loads the account's lists; a fleet starting together is its heaviest moment) and each is capped at 600 MB (an idle one is about 100 MB). Its only `ReadWritePaths` is the service user's config dir; the key provider's passphrase comes from the drop-in [`systemd/credentials.conf`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/systemd/credentials.conf) (`LoadCredentialEncrypted=`).
- [`systemd/common.env`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/systemd/common.env) for what the units share (read by the units only: no paths in it), [`env/account.env`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/env/account.env) per account (its token, port and `ZALO_MCP_PUBLIC_URL`), and [`systemd/home.env`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/systemd/home.env), the service user's `~/.zalo-agent-cli/.env`: every command reads it, so the machine paths (`ZALO_DATA_DIR`, `ZALO_MEDIA_DIR`) go there and a CLI run by hand opens the same files as the units.
- [`systemd/za`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/systemd/za): runs the CLI as the service user, with the units' home, `common.env` and credential; [`systemd/zalo-fleet-check.*`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/systemd/zalo-fleet-check.service) (`fleet status --check` every 5 minutes) and [`systemd/zalo-backup.*`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/systemd/zalo-backup.service) (nightly `db backup`); [`systemd/zalo-policy-audit.logrotate`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/systemd/zalo-policy-audit.logrotate).
- [`systemd/zalo-mcp-purge.service`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/systemd/zalo-mcp-purge.service) and [`systemd/zalo-mcp-purge.timer`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/systemd/zalo-mcp-purge.timer): `fleet purge --yes` every hour, so an account whose daemon is stopped still has its quota and retention purge (under its `daemon.lock`), and a daemon whose own timer is behind is asked to run it.
- **`zalo-agent fleet generate --out <dir>`** writes all of the above for the accounts named, or every registered one (units, timers, env files with a generated token each, `storage.json`, the drop-in, `za`, port table, and with `--domain` the Caddyfile and each account's public URL), and prints the install steps; `fleet status` shows every daemon in one table, `fleet start` / `restart` bring them up in shuffled batches, and `fleet restart --unhealthy` restarts only the ones that are down (see [`docs/deployment.md`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/deployment.md) §4.8).
- **`zalo-agent fleet serve`** is the fleet controller for a CRM or console: one admin API per host (`/zalo/admin/accounts`: list, start, stop, restart, presence wake/park/resume, a guarded logout and removal, the QR add of a new account, an SSE stream of `account_state` at `GET /zalo/admin/events`), behind the admin credential only, on `ZALO_FLEET_CONTROLLER_PORT` (default 3899), with `ZALO_FLEET_SUPERVISOR`, `ZALO_FLEET_DOMAIN`, `ZALO_FLEET_QR_FLOWS` and `ZALO_FLEET_WEBHOOK[_SECRET]` from the table above; sample unit [`systemd/zalo-fleet-controller.service`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/systemd/zalo-fleet-controller.service). Under on-demand presence, `ZALO_CONNECT_SLOTS` (the samples set 16) keeps many accounts from waking at once.
- A port plan, e.g. `3900 + n`, kept in one table (`fleet ports` keeps it for you). Behind one hostname: [`proxy/Caddyfile.multi-account`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/proxy/Caddyfile.multi-account) routes `/a/<ownId>/…` to the right port; use bearer tokens, one per account.
- Give each account **its own proxy** at login (`zalo-agent login --proxy …`) and its own device fingerprint (automatic): hundreds of accounts from one address is what gets accounts banned.
- Shared settings in `mcp-config.json`, per-account differences in its `accounts` block ([`mcp-config/multi-account.json`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/mcp-config/multi-account.json)).
- Read §1.4 of [`docs/deployment.md`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/deployment.md) before going past a few dozen accounts.
- `common.env` sets `ZALO_FLEET_SUPERVISOR=systemd` (so `fleet start`/`stop`/`restart` drive the units), `ZALO_LOG_LEVEL=info`, `ZALO_START_JITTER=30` and `ZALO_CONNECT_SLOTS=16`: the daemons run **on-demand** (the socket is held only while something needs it, [Presence](Presence)), and at most 16 wake at once. `ZALO_PRESENCE_MODE=always-on` in an account's env file (or `presence.mode` in the runtime policy) makes that account real time. The fleet controller's polkit rule: [`systemd/zalo-fleet-polkit.rules`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/systemd/zalo-fleet-polkit.rules); see [Fleet & CRM](Fleet-&-CRM).
- Whole sets per use case (desktop, LAN, VPS, CRM, SaaS), each with a README: [`config-samples/use-cases/`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/use-cases/).

### 3.7 The five use-case sets

Each folder under [`config-samples/use-cases/`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/use-cases/) is a complete set: every file it needs, where each one goes, and a README in English and Vietnamese. Shared files are byte-identical to their building block or to `fleet generate`'s output (a test holds them to it).

| Set | For | What it adds |
|---|---|---|
| [a-desktop-stdio](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/use-cases/a-desktop-stdio/README.md) | one person, Claude Desktop or Claude Code on their own Windows or macOS machine | stdio MCP (always-on while the client runs), the client config, the default key provider spelled out |
| [b-desktop-lan-http](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/use-cases/b-desktop-lan-http/README.md) | an HTTP MCP server on a desktop, for the same machine or the LAN | loopback and LAN env files, a Windows service (WinSW) and a macOS launchd agent |
| [c-vps-few-accounts](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/use-cases/c-vps-few-accounts/README.md) | one Linux VPS, one admin, a few accounts | one hostname with a path per account (`/a/<ownId>/mcp`), the passphrase provider through `LoadCredentialEncrypted=`, `za`, the purge, check and backup timers, Caddy, ufw, journald; [MIGRATE.md](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/use-cases/c-vps-few-accounts/MIGRATE.md) moves accounts from a Windows 2.5.9 home |
| [d-crm-backend](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/use-cases/d-crm-backend/README.md) | Zalo accounts as the backend of a CRM | c, plus a webhook per account, approvals by webhook, the fleet controller, and an admin host only the CRM's address reaches |
| [e-saas-kms](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/use-cases/e-saas-kms/README.md) | a SaaS host with many customers' accounts | c with the `kms` provider, a KMS key per tenant in `storage.json`, a tenant policy drop |

Moving up from 2.5.9 takes care: **back up `~/.zalo-agent-cli` first and stop every 2.x process that uses it**. The first 3.0 command seals the saved login and encrypts `zalo.db` and the media in place, and there is no way back to plaintext ([Security](Security)).

---

## 4. Checklist before exposing a port

| Check | Why |
|---|---|
| a token is set (`ZALO_MCP_AUTH_TOKEN`), 32+ random bytes | with none, the server serves anyone who can reach it, and says so only in the log |
| the token is in an env file at `0600`, not in a flag | a flag shows in `ps` and `/proc/<pid>/cmdline`; the daemon's own log line masks it, `ps` does not |
| `ZALO_MCP_HOST` is `127.0.0.1` behind a proxy, a specific LAN address otherwise | `0.0.0.0` listens on every interface, including a public one |
| TLS terminates at the proxy, or `--cert`/`--key` are set | a bearer token over plain HTTP is readable on the wire |
| the proxy does not log `Authorization` and does not buffer `/events/wait` | tokens in logs; long-polls cut at the proxy's timeout |
| `GET /health` and `GET /ready` are the only unauthenticated routes | they say whether the process answers and whether it can serve the account (`/ready` is 200 while the socket is connected or parked, 503 while it is down, yielded or signed out), nothing about the account itself. `/status` and `/metrics` are behind the token: do not publish them through the proxy |
| one process per account, never two for the same account, and no browser login for an account a server holds | a second session of the same login closes the first (code 3000); a QR login into Zalo in a browser revokes the server's login (`signed_out`). The phone and the Zalo desktop app are fine |
| `/zalo/admin/*` never reaches the internet, and its credential is not the agent's | the admin API changes limits and policy; the proxy samples answer 404 for it |
| a key provider is set on a Linux server (`provider` in `storage.json`) | without a desktop keyring, every command that needs the saved login stops |
| `ZALO_MCP_PUBLIC_URL` is the public `https://` address, `ZALO_MCP_TRUSTED_PROXIES` the proxy | approve, PIN, QR and media links are built from it; per-client limits need the real client address |

## 5. Verify a setup

```bash
# up, and the token is enforced (expect 200, 401, 401):
curl -s -o /dev/null -w '%{http_code}\n' http://HOST:PORT/health
# the account can be served (200 connected or parked; 503 down, yielded or signed out), and the detail is behind the token:
curl -s -o /dev/null -w '%{http_code}\n' http://HOST:PORT/ready
curl -s -H "Authorization: Bearer $TOKEN" http://HOST:PORT/status | head -c 400
curl -s -o /dev/null -w '%{http_code}\n' -X POST http://HOST:PORT/mcp
curl -s -o /dev/null -w '%{http_code}\n' -X POST http://HOST:PORT/mcp -H 'Authorization: Bearer wrong'

# the tools are served (expect 39 names):
curl -s http://HOST:PORT/mcp -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}' | grep -o '"name":"zalo_[a-z_]*"' | wc -l

# the daemon, its log and its socket:
zalo-agent mcp start --account <ownId> --status
tail -f ~/.zalo-agent-cli/accounts/<ownId>/daemon.log   # when started with -d
```

## Notes

- Claude's custom connector form has cut a 64-character client secret short (the token request then fails with `invalid_client`): keep `ZALO_MCP_OAUTH_CLIENT_SECRET` at 40 characters or fewer, e.g. `openssl rand -hex 20`.
- The `e-saas-kms` set is a design to start from: test its KMS backend against your own KMS service before you rely on it.
