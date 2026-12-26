# Accounts (`account`)

> **Asks first:** `account remove`, `account export`. Each acts only with `-y, --yes`; `--dry-run` previews, and with neither nothing is sent and the command exits 2. See [Confirmation before destructive actions](Home#confirmation-before-destructive-actions).

| Command | Description |
|---------|-------------|
| `account list` | List registered accounts (proxy always masked) |
| `account login [-p proxy] [-n name] [--qr-url] [--public-url <url>]` | Log in a new account, by the same QR flow as [`login`](Login-&-Logout) (an expired code: see [When a code expires](Login-&-Logout#when-a-code-expires-engine-300)). `--public-url` prints the QR page as a one-time `https://<host>/zalo/qr/<token>` link for a reverse proxy |
| `account switch <ownerId>` | Switch the active account (a partial id or name works when unambiguous), restarting the connection with that account's own proxy |
| `account remove <ownerId> [--yes] [--dry-run]` | Fully remove an account: signs the device out at Zalo first if it is the active one, exactly as `logout` does, then wipes its local data directory (database, media, keyring, sync keys, companion-device identity, daemon.lock), deletes its credentials and drops it from the registry. Refuses while a `listen`/`mcp` daemon holds the account. Zalo keeps listing the companion entry on the phone until you remove it there — see [Login & Logout](Login-&-Logout) |
| `account info` | Show the active account (`{"active": null}` under `--json` when there is none) |
| `account export [ownerId] [-o path] [--yes] [--dry-run]` | Write the saved login out to a JSON file (0600, default `./zalo-creds.json`) to move it to another machine. The saved login is sealed at rest; this is the one deliberate way to write it out in plaintext, so treat the file as a live login. `--json`: `{exported, ownId, file}`, never the credentials |
| `account devices` | List the devices linked to the active account, readably, and mark which one is this CLI (read-only) |
| `account status` | The account's plans: the zBusiness package and its limits, the zCloud plan, subscription, usage and expiry, and a summary of the zCloud items indexed on this machine. Read-only, no socket; `--json` for the full report |
| `account security status [ownerId] [--all]` | How the account's files are protected at rest. See [below](#encryption-at-rest-account-security-engine-300) |
| `account security migrate [ownerId] [--all]` | Seal and encrypt everything still in plaintext now |
| `account security rekey [ownerId]` | New keys for the account; everything re-sealed under them |
| `account security provider <name> [ownerId] [options]` | Move the account's keys to another key provider |

## Logging in another account: same device or new device

Every `login` and `account login` says which device id it used:

- `Device: the same device id as this account's last login here, …` — a QR re-login keeps the account's device id across logout and login, as Zalo does, so Zalo's offline queue for it carries over to the next `listen` / `mcp start`.
- `Device: a new device id for this account (…)` — a first login, a login after `logout` (it deletes the saved credentials) or `account remove`, or a saved login that could not be read. Zalo keeps its offline queue per device, so nothing from before this login can come from it: the command names the `zalo-agent sync --from <date>` that restores the gap from the phone.

`--json` carries `newDevice` and `device` in `login_success`. Each QR login also adds (or refreshes) a device entry on the phone and logs the older web entry out; that is expected. Zalo keeps **one web login per account**: logging the same account into Zalo in a browser signs the CLI out, while the phone and Zalo's desktop app coexist with it. More on [Login & Logout](Login-&-Logout).

## `account status`

```bash
zalo-agent account status          # zBusiness package and limits, zCloud plan, usage and expiry
zalo-agent account status --json   # the full report, for a program
```

`limits` (engine 4.4.0) says what Zalo allows this account: recall time, auto-delete times, quick messages, polls, forwards, files, original photos, pins, invitations and the numbers of the zBusiness package. Each is `{value, source}`: `zalo` is Zalo's own number for the account, `default` the one assumed when the login does not carry it, and `null` means it depends on a plan that is not known. The commands check the same numbers before they send anything.

- **zBusiness:** the package on the profile (name, expiry, days left, whether it has lapsed) and that package's limits, read from the server's own table.
- **zCloud:** the plan (`free`, `paid`, `grace` — the 30 days after expiry before the data is deleted —, `after-grace`, or `unknown`), on a paid plan the subscription (tier, months, auto-renew, dates), used and free space against the quota split by service, what is backed up, and what this machine's zCloud index holds against what the server counts.
- **This machine** (`storage` in `--json`): the database, media and webhook outbox sizes, the account's quota and its state (`ok`, `warn`, `over`, the purge date), and the retention rules. The same figures as [`db usage`](Database#db-usage-and-db-purge); quotas are explained on [Policy & Quotas](Policy-&-Quotas).
- A read that fails is named under `problems` and costs only its own part. The cloud viewer key, the key backup's emails and the subscription's ids and price are never printed. Nothing is written.
- The same report is the `account-status` read: `zalo-agent read run account-status`, or the MCP tool `zalo_read` with `name: "account-status"` (see [Read & Write](Read-&-Write)).

## Encryption at rest (`account security`, engine 3.0.0)

The saved login, the device identity, the message database, the webhook outbox and downloaded media are sealed under a per-account keyring (`accounts/<ownId>/keyring.json`), itself protected by a key provider of the machine. What is sealed, the providers and the upgrade caution are on [Security](Security). These commands look after it; all but `status` refuse while a `listen` / `mcp start` daemon holds the account.

| Command | What it does |
|---------|--------------|
| `account security status [ownerId] [--all]` | The keyring (version, dates, key ids), the provider and its non-secret options, the dkey layer (configured / active), each secret file as `sealed` / `plaintext` / `absent` / `damaged`, the message database and webhook outbox as `encrypted` / `plaintext` / `locked` / `unreadable` / `absent`, and media counts (`sealed`, `plaintext`, `unreadable`, `staleKey`). Never key material. Defaults to the active account; `--all` for every account |
| `account security migrate [ownerId] [--all]` | Seal every secret file still in plaintext, encrypt a plaintext `zalo.db` and `webhook-outbox.db` (copied, encrypted, verified, swapped in; the plaintext overwritten and removed), seal every plaintext media file, and apply the dkey-layer setting. The first command that opens the cache does the same on its own; this does it ahead of time, or for accounts you do not use. Idempotent |
| `account security rekey [ownerId]` | New master, boot and data keys: every sealed file re-sealed, the database and outbox re-encrypted in place, each media file's key re-wrapped in its header (the media is never re-encrypted), row MACs carried to the new key. The old keys are kept as `retired` until all is done, so an interrupted rekey is finished by running it again. `--json` adds `databases` and `media` |
| `account security provider <name> [ownerId] [--scope CurrentUser\|LocalMachine] [--backend aws\|gcp\|azure\|vault] [--key <id>] [--with-key auto\|host\|tpm2\|host+tpm2] [--passphrase-file <path>]` | Re-wrap the keyring's master key for another provider (`dpapi`, `keychain`, `secret-service`, `systemd-creds`, `kms`, `passphrase`, `env`) for the named account, or every account with a keyring, and make it the default for new accounts in `storage.json`. Options given with a named account (a tenant's `--key`) go under `accounts.<ownId>` in `storage.json` and leave the default alone. The sealed files are not touched |

```bash
zalo-agent account security status --all
zalo-agent account security migrate --all                     # after upgrading from 2.5.x (back up the 2.5.9 home first)
zalo-agent account security provider passphrase --passphrase-file /root/new-passphrase   # before moving to another machine
zalo-agent account security provider kms <ownId> --backend aws --key <tenant-key-arn>     # a key per tenant
```

> [!WARNING]
> Sealing is one-way: there is no command back to plaintext, and 2.x cannot read sealed files. Back up the 2.5.9 home before the first 3.0 command, and keep `keyring.json` in every backup with `credentials/` and `zalo.db` — without it neither opens. See [Security](Security#upgrading-from-25x-what-happens-to-your-files).

## Examples

```bash
zalo-agent account list
#   ★  <ownId-A>  Shop A   http://user:***@proxy:8080
#      <ownId-B>  Shop B   http://user:***@proxy2:8080

# Switch the default active account in accounts.json
zalo-agent account switch <ACCOUNT_ID>

# Or pin an exact account for a single command / daemon without changing accounts.json
zalo-agent --account <ACCOUNT_ID> msg send <THREAD_ID> "Hello!"
ZALO_ACCOUNT=<ACCOUNT_ID> zalo-agent listen

# Move a login to another machine (the file is the login itself)
zalo-agent account export <ACCOUNT_ID> -o creds.json --yes
```
