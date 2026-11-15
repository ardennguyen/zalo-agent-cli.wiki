# Policy & Quotas

> Vietnamese: [Chính sách & Hạn mức](Chính-Sách-&-Hạn-Mức). Engine 3.0.0. Where each setting can also be put in a file or the environment: [Configuration](Configuration).

A running server reads its files (`mcp-config.json`, `storage.json`) and its environment once, at start. The **runtime policy** sits above them and is read again on every tool call, so an operator, a console or a CRM can change how the server behaves **while it runs**: who confirms destructive actions, what agents see of hidden chats, how media is delivered, where webhooks go, storage quotas and retention, what happens to a left group, and on-demand presence.

The policy is changed by an operator, never by the agent it governs: there is no MCP tool for it (`policy` is a CLI-only group), and the admin API takes its own credential and refuses the agent's.

## Layers

Lowest first; a higher layer wins key by key:

| Layer | Where |
|---|---|
| built-in defaults | the code |
| files | `mcp-config.json` (with its `accounts.<ownId>` block and `<accountDir>/mcp-config.json`), `storage.json` |
| environment | `.env`, `--env-file`, a systemd `EnvironmentFile=` |
| **policy: tenant** | `<CONFIG_DIR>/tenants/<tenantId>.json`, for the accounts it holds (several tenants apply in tenant id order) |
| **policy: user** | `<CONFIG_DIR>/users/<userId>.json`, for the accounts the user owns |
| **policy: account** | `<accountDir>/policy.json` (default `~/.zalo-agent-cli/accounts/<ownId>/policy.json`) |

Each policy file is `{rev, updatedAt, updatedBy, policy}`, **sealed** under the boot key of its folder (it opens without a Zalo login; the tenants' and users' files share their folder's `keyring.json`), and carries a revision, `rev`, that every change raises.

## Tenants, users and accounts

A deployment is **tenant > users > accounts**, named by opaque ids the CRM gives: letters, digits, `-` and `_`, up to 64 characters, starting with a letter or digit. Never put a name or an e-mail address in one.

- A user belongs to **exactly one tenant** and owns accounts; **each account has exactly one owning user**. Others reach the account through the CRM.
- A tenant's accounts are its users' accounts plus its legacy list `quota.tenant.accounts`. Quotas and the always-on cap count toward the owner.
- A write that puts an account under two users, or under two tenants (through a user or through a legacy list), is refused with **`409 MEMBERSHIP`**.

## Policy keys

Every key the policy takes. The live effect applies on the next call, without a restart.

| Key | Values | Note |
|---|---|---|
| `confirmMode` | `agent`, `human`, `off` | who confirms a destructive MCP action ([MCP Server](MCP-Server)) |
| `hiddenChats` | `exclude`, `contentless`, `include` | what agents see of hidden chats; a change revokes media links into newly hidden chats |
| `allowPinArgument` | `true` / `false` | the hidden-chat PIN as a tool input (lands in the client's logs) |
| `approval.secret` | `auto`, `pin`, `password`, `none` | what an approve page asks besides a click |
| `approval.deliver` | `result`, `webhook`, `both` | where the link of an approve or PIN page goes |
| `media.deliver` | `inline`, `link`, `tempfile`, or per kind (`photo=inline,video=link` or `{"photo": "inline"}`) | how `zalo_view_media` returns media |
| `media.inlineMaxBytes` | whole number ≥ 1 | largest media sent inline (5 MB) |
| `media.allowDeliver` | a list of `inline`, `link`, `tempfile` | what a call may ask for |
| `media.linkTtl`, `media.tempfileTtl` | duration ≥ 1 s (`10m`) | |
| `media.linkAuth` | `auto`, `bearer`, `capability` | a change revokes every outstanding media link |
| `media.linkRateLimit` | whole number ≥ 1 | requests a minute per client address |
| `media.capability.maxClients`, `media.capability.ttl` | ≥ 1; duration ≥ 1 s | a change revokes every outstanding media link |
| `media.autoOpen` | `true` / `false` | |
| `webhook` | an `http(s)` URL | the delivery moves to the new receiver; queued events stay queued |
| `webhookBatchSize` | 1–100 | |
| `webhookMaxAge` | duration ≥ 1 m | |
| `quota.account.limit` | bytes, `"2GB"` (1 GB = 1024³), or `"unlimited"` | a lower limit is checked at once |
| `quota.tenant.limit`, `quota.tenant.accounts` | a size; a list of account ids | **tenant policy only** |
| `quota.graceDays` | 0–3650 | |
| `quota.warnAt` | a fraction above 0, at most 1 | |
| `quota.purgeOrder` | `media-first` | the only order |
| `quota.minFree` | bytes, `"2GB"`, or `0` for none | the disk reserve downloads keep (engine 3.0.2) |
| `retention.messages`, `retention.media` | `keep` or `<N>d` | |
| `retention.outboxDead` | `<N>d` | |
| `retention.purgeEvery` | duration ≥ 1 m | |
| `groups.onLeave` | `purge`, `keep` | read at each group exit ([below](#leaving-a-group)) |
| `presence.mode` | `on-demand`, `always-on` | [Presence](Presence) |
| `presence.idleTimeout` | duration ≥ 30 s | |
| `presence.minConnected`, `presence.warmWait` | duration ≥ 1 s | |
| `presence.maxWakesPerHour` | 1–1000 | |
| `presence.connectOnStart`, `presence.waitHoldsSocket` | `true` / `false` | |
| `presence.catchUpEvery` | `off` or a duration ≥ 5 m | |
| `presence.maxLeases` | 1–1024 | |
| `presence.leaseTtl`, `presence.leaseTtlMax` | duration ≥ 15 s | |
| `presence.onKick` | `yield`, `exit` | |
| `presence.alwaysOn.maxPerUser` | 0–10000 | **tenant or user policy only** (default 1) |
| `presence.alwaysOn.maxPerTenant` | 0–1000000 | **tenant policy only** (default none) |

Values are normalized (`"BEARER"` is stored as `"bearer"`). A key that is not in this table is refused as unknown.

**The always-on cap demotes the oldest.** When a write takes a user or a tenant over its cap, or a cap is lowered, the account that became always-on first is set to `on-demand` by an account-level write signed `presence-cap`; the reply lists it in `demoted`, and `policy set` prints a warning. The check runs under a host lock, and only the accounts on this host count.

### Keys a running server cannot take

These are read once at start or are secrets, which never go in a policy. A change to one is refused as **`restartRequired`** (the admin API answers `422`): set it in `mcp-config.json`, `storage.json` or `.env` and restart.

| Kind | Keys |
|---|---|
| network and identity | `httpPort`, `host`, `publicUrl`, `tls`, `oauth`, `trustedProxies`, `admin` |
| secrets | `webhookSecret` |
| storage | `media.downloadDir`, `provider`, `dkeyLayer`, `dpapi`, `kms`, `passphrase`, `systemdCreds`, `keychain`, `secretService`, `env` |
| structure | `accounts` (a policy file is already per account) |

## The `policy` commands

CLI-only and local: they need no Zalo login. Without `--tenant` or `--user` they act on the active account (or `--account <ownId>`).

| Command | What it does |
|---|---|
| `policy get [key] [--tenant <id> \| --user <id>] [--effective]` | The policy and its `rev` (with `updatedAt`, `updatedBy`, the account's tenants and owning user); with a key (`media.linkAuth`), that value. `--effective`: the account's policy with its tenants' and owner's merged in, as the server reads it. A user also shows its `tenant` and `accounts` |
| `policy set <key> <value> [--tenant <id> \| --user <id>] [--if-match <rev>]` | Set one key. The value is read as JSON when it parses (`5`, `true`, `{"photo":"inline"}`), else as text. On a user, `tenant <tenantId>` and `accounts <ownId,ownId>` set its membership |
| `policy unset <key> [--tenant <id> \| --user <id>] [--if-match <rev>]` | Remove one key: the files, the environment and the defaults apply again. `unset accounts --user <id>` empties the user's list; a user's `tenant` cannot be unset (set another one) |
| `policy token [--rotate]` | The admin API's own credential: whether one is set; `--rotate` makes a new one, shown **once** (only its SHA-256 is kept, sealed in `<CONFIG_DIR>/admin/admin-token.json`), and the old one stops working at once |

How a change lands:

- An **account** change goes through the account's running daemon over its loopback channel, which applies it **at once**; with no daemon the file is written and the next start reads it (`No daemon runs for this account: the next start reads it.`).
- A **tenant** change goes through the active account's daemon when one runs; every other daemon whose account the tenant holds picks it up through its file watcher.
- A **user** change is written to the user's file; the daemons of its accounts pick it up the same way.
- `--if-match <rev>`: only if the policy is still at that rev. Otherwise nothing is written, the command exits 1 and says `The policy is at rev <n>: read it again (policy get) and repeat.`
- A refused key exits 1 and names it; a restart-only key adds `restartRequired: <keys> (set in mcp-config.json, storage.json or .env, then restart)`.
- Changing `groups.onLeave` prints a note on what the switch does to groups already left.

```bash
zalo-agent policy get --effective
zalo-agent policy set confirmMode human
zalo-agent policy set media.deliver "photo=inline,video=link"
zalo-agent policy set quota.account.limit 2GB --if-match 7
zalo-agent policy set presence.alwaysOn.maxPerUser 2 --tenant tenant-eu   # a tenant id, not a company name
zalo-agent policy set tenant tenant-eu --user u-1042
zalo-agent policy set accounts <ownId>,<ownId2> --user u-1042
zalo-agent policy unset retention.media
zalo-agent policy token --rotate
```

(`tenant-eu` and `u-1042` stand for the opaque ids your CRM uses.)

## A file drop

A configuration-management tool can write a policy file directly, as **plain JSON** (`{"policy": {...}}`), atomically. A running daemon notices it within a second, checks it and seals it with the next rev. A file that does not validate is moved to **`policy.json.rejected`** (`<file>.rejected` for a tenant or user file), logged, and the last good policy stays. A daemon refuses to start on a policy file it cannot use.

## The audit log

Every change and every refusal, from any writer, is one JSON line in **`<CONFIG_DIR>/policy-audit.log`**: when, who (`cli`, `admin-api <token|mtls> <ip>`, `file` for a file drop, `presence-cap`), which file, which keys, the old and new rev. Never a value (a webhook URL can carry a token) and never a credential. A use of the agent's token on the admin API is logged as `agentCredentialRefused`. `fleet generate` writes a logrotate rule for it (`zalo-policy-audit.logrotate`).

## The admin API

Mounted at `/zalo/admin` on the **MCP HTTP server** (`mcp start --http`), ahead of the agent's bearer check. `listen` serves none. The fleet controller (`fleet serve`) serves the same policy routes for the whole host, plus its account routes: see [Fleet & CRM](Fleet-&-CRM).

**Its own credential**, one of:

- an admin token: made by `zalo-agent policy token --rotate`, or read at start from a file your provider fills (`ZALO_MCP_ADMIN_TOKEN_FILE` / `admin.tokenFile`, at least 16 characters: a systemd credential, a KMS-decrypted mount), or `ZALO_MCP_ADMIN_TOKEN` (development only). Sent as `Authorization: Bearer <admin token>`;
- a client certificate signed by `ZALO_MCP_ADMIN_CLIENT_CA` / `admin.clientCa` (mTLS; needs `--cert`/`--key`).

The agent's bearer token, the OAuth client secrets and the access tokens the server signs are **refused** (`401`), even if an admin token was set to the same value, so an agent can never change its own limits. With no admin credential the API does not exist (`404`).

**Never publish it.** The proxy samples answer `404` for `/zalo/admin/*`: call it on loopback, over an SSH tunnel (`ssh -L 3847:127.0.0.1:3847 <host>`) or a VPN, or through a separate admin host that only your console's address reaches (use case d). Sample client: [`clients/admin-policy.sh`](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/config-samples/clients/admin-policy.sh).

| Method and path | What it does |
|---|---|
| `GET\|PUT\|PATCH /zalo/admin/policy` | this server's account |
| `GET\|PUT\|PATCH /zalo/admin/policy/<ownId>` | another account on this host |
| `GET\|PUT\|PATCH /zalo/admin/policy/tenants/<tenantId>` | a tenant |
| `GET\|PUT\|PATCH /zalo/admin/policy/users/<userId>` | a user: body `{tenant?, accounts?, policy?}` |
| `GET /zalo/admin/usage` | this account's storage: `{accounts: [{accountId, usage, quota, retention, lastPurge}]}` (`usage` in bytes: `db`, `media`, `outbox`, `total`; `quota` with `level`, `overSince`, `purgeAt`) |
| `GET /zalo/admin/presence/always-on` | always-on accounts per user and capped tenant, against the caps |
| `GET /zalo/admin/presence` | this server's presence: mode, state, holds (counts only) |
| `POST /zalo/admin/presence/resume` | take the account back after a yield ([Presence](Presence)) |
| `POST\|GET\|DELETE /zalo/admin/export/<ownId>[/…]` | "export my data" jobs and their expiring download links ([Fleet & CRM](Fleet-&-CRM)) |

- **`PATCH`** is a JSON merge patch (`null` removes a key); **`PUT`** replaces the policy. The body is the policy itself or `{"policy": {...}}`.
- **`If-Match: "<rev>"`** makes a write conditional: another rev is `412` with the current `rev`, and nothing changes. Every reply carries `ETag: "<rev>"` and `Cache-Control: no-store`.
- A reply is `{target, rev, updatedAt, updatedBy, policy}`, for an account also `tenants`, `owner` and `effective` (the settings now in force: confirm mode, hidden chats, approval, media, webhook, presence, quota, retention), for a user `tenant` and `accounts`; a write adds `changed` and, when the always-on cap moved an account, `demoted`.

| Status | When |
|---|---|
| `400` | the body is not a JSON object, or a key is unknown or has a bad value (`errors: [{key, error}]`) |
| `401` | no admin credential, or the agent's (`WWW-Authenticate: Bearer realm="zalo-admin"`) |
| `404` | the API is not enabled, or no such route |
| `405` | a method the route does not take (`Allow` says which) |
| `409` | `MEMBERSHIP` (an account under two users or tenants); on `/presence/resume`, the presence refused |
| `412` | `If-Match` names another rev |
| `422` | `restartRequired` lists keys a running server cannot take |
| `501` | this server does not measure usage or make exports |
| `503` | busy (another writer holds the lock) |

```bash
TOKEN_FILE=/run/secrets/zalo-admin-token   # never the agent's ZALO_MCP_AUTH_TOKEN
curl -s -H "Authorization: Bearer $(cat $TOKEN_FILE)" http://127.0.0.1:3847/zalo/admin/policy -D - | grep -i etag
curl -s -X PATCH -H "Authorization: Bearer $(cat $TOKEN_FILE)" -H 'Content-Type: application/json' \
  -H 'If-Match: "7"' -d '{"confirmMode":"human","quota":{"account":{"limit":"2GB"}}}' \
  http://127.0.0.1:3847/zalo/admin/policy
```

## Storage quotas

Quotas work the way zCloud treats a plan that ran out: the data is kept for a grace period, and only then purged, oldest first. The daemon holding the account (`listen` or `mcp start`) measures its storage every `retention.purgeEvery`: the message database's pages in use, the media folder and the webhook outbox.

| Key | Default | Meaning |
|---|---|---|
| `quota.account.limit` | none | bytes, `"2GB"`, or `"unlimited"` (beats a lower layer's limit) |
| `quota.tenant.limit`, `quota.tenant.accounts` | none | one limit shared by the tenant's accounts (tenant policy) |
| `quota.graceDays` | `45` | days kept after going over before the purge |
| `quota.warnAt` | `0.8` | the fraction of the limit that sends `warn` |
| `quota.purgeOrder` | `media-first` | oldest media files first, then oldest messages |
| `quota.minFree` | `2GB` | the free space kept on the disk; `0` for none (engine 3.0.2) |

Set them in `storage.json` (`quota`, or `accounts.<ownId>.quota`) or in the policy.

**Over a limit, caching goes on.** The daemon sends **`storage_quota`** events: `{event: "storage_quota", accountId, scope: "account"|"tenant", tenantId?, level, usedBytes, limitBytes, overSince, purgeAt}`.

| `level` | When |
|---|---|
| `warn` | usage passed `quota.warnAt` of the limit |
| `over` | usage passed the limit: the grace clock starts (`overSince`, `purgeAt`) |
| `grace_ending` | 7 days and 1 day before the purge (`daysLeft`) |
| `purged` | the purge ran (`freedBytes`, `media`, `messages`) |
| `ok` | back under the limit (a raised limit, a renewal): the grace clock is cleared |

They go to the webhook, `listen` prints them, and `mcp start` also hands them to its MCP clients as **system events** (`system: true`, `type: "storage_quota"`, `level`, `usedBytes`, `limitBytes`, `purgeAt` and a readable `text`) in `zalo_get_messages`, `zalo_wait_for_message` and `GET /events/wait`, to a read or wait that names no thread. Not every MCP client is an agent: a person behind one sees the warning too.

**After `quota.graceDays`** the purge removes the oldest media, then the oldest messages, with their search entries, reactions and row MACs (`secure_delete` zeroes the pages, the WAL is checkpointed), until usage is at or under the limit; a tenant's accounts each give up their share of the excess, in proportion to their usage. The database file keeps its size (SQLite reuses the freed pages); usage counts the pages in use.

**A tenant on several hosts.** Each host sums only the accounts it runs. A member whose daemon is down is measured at each check the way a daemon measures it (its database read-only with its own keys, from a temporary copy, plus its media folder); when its database does not open, its file sizes are used, and the log says which. Nothing in its folder is written. For a tenant spread over several hosts the console is the source of truth: it reads `/zalo/admin/usage` and the events, and pushes per-account caps.

**Room before downloading (engine 3.0.2).** Media downloads (`sync-media`, `sync`'s media step, the fetch after a restore, `zalo_view_media`) check before each file that the disk keeps `quota.minFree` free and that the account stays under its limit. Out of room, they stop, say why and leave the rest pending; the restore after a QR login is skipped, and the login names the `sync` command to run later. `ZALO_STORAGE_MIN_FREE` wins over the policy and `storage.json` — see [Configuration](Configuration#room-before-downloading-quotaminfree).

## Retention

Age rules, applied by the same purge on the same timer:

| Key | Default | Meaning |
|---|---|---|
| `retention.messages` | `keep` | or `<N>d`: messages N days old or older are deleted |
| `retention.media` | `keep` | or `<N>d`: media files of messages N days old or older are deleted (the messages stay) |
| `retention.outboxDead` | `30d` | dead webhook deliveries are deleted after this |
| `retention.purgeEvery` | `6h` | how often the daemon checks (at least `1m`) |

Lowest first: the defaults, `storage.json` (top level, then `accounts.<ownId>`), `ZALO_RETENTION_MESSAGES[_<ownId>]` / `ZALO_RETENTION_MEDIA[_<ownId>]`, then the policy.

**The floor.** A purge raises the database's retention floor: no writer (the listener, a `sync` restore, `msg history`, a cloud pull) stores a message at or before it again, so nothing purged comes back.

## Running the purge

The purge is **delete-only** and runs only in the process that holds the account's `daemon.lock`.

| Where | How |
|---|---|
| the daemon | on its own timer, every `retention.purgeEvery` |
| `zalo-agent db usage` | the account's storage (database, media, outbox), its quota and retention rules, and its state ([Database](Database)) |
| `zalo-agent db purge --dry-run` / `--yes` | count what is due / purge it now; through the running daemon when one holds the account. Guarded: without either flag it exits 2 |
| `zalo-agent fleet purge [accounts...] --dry-run` / `--yes` | for a timer or cron: purges every account on this machine with **no running daemon** (under its lock, so a stopped account's grace period and age rules still run out); a running daemon is left alone while its last check is within `purgeEvery` × 2, and asked over its channel when it is behind. Each pass records `lastPass` in `quota-state.json`. `fleet generate` writes `zalo-mcp-purge.service` and `.timer` (hourly) — [Fleet & CRM](Fleet-&-CRM) |

**Seeing it.** `db usage` (`--json`), `account status` (its `storage` part), `zalo_read` `account-status`, MCP **`zalo_profile` `usage`** (the same as `db usage`), and the admin API's `GET /zalo/admin/usage`.

## Leaving a group

`groups.onLeave` decides what a group's local history becomes when the account leaves it, is removed or blocked, or the group is disbanded: `purge` (default, as Zalo's own apps do: deleted at once) or `keep` (kept and listed flagged `gone: true`; sends are refused). It is a **live** policy key, read at the moment of each exit (tenant < user < account, above `storage.json` and `ZALO_GROUPS_ON_LEAVE[_<ownId>]`).

- **`keep` → `purge`** purges the groups kept so far on the next quota/retention pass (or `db purge`, or `fleet purge` for a stopped account).
- **`purge` → `keep`** changes later exits only: **purged history never comes back.** `policy set` prints a note saying so.

What a group exit does in full: [Groups](Groups) and [Configuration](Configuration#leaving-a-group-groupsonleave).
