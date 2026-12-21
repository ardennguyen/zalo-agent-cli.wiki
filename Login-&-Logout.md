# Login & Logout

> **Asks first (engine 3.0.0):** `logout`. It acts only with `-y, --yes`; `--dry-run` previews, and with neither nothing is sent and the command exits 2. See [Confirmation before destructive actions](Home#confirmation-before-destructive-actions).

> [!IMPORTANT]
> **Zalo facts worth knowing before you log in**
> - **Zalo keeps ONE web login per account, and this CLI is that login.** Logging the same account into Zalo in a browser signs the CLI or server out. To read and reply beside a server, use the **phone** or **Zalo's desktop app**: they are separate logins and coexist with it.
> - **Each QR login adds a device entry on the phone and logs the older web entry out.** Seeing a new entry in the phone's device list, and the previous one signed out, is expected, not an attack.
> - A login lasts about 90 days and Zalo never renews it: plan a new QR login before it ends (`whoami` shows the date).

Top-level session commands. Like `listen` and the other `sync` commands, these sit directly under `zalo-agent` rather than in a command group (`sync-mobile` is described in [Local Cache & Sync](Local-Cache-&-Sync)).

| Command | Description |
|---------|-------------|
| `login [-p, --proxy <url>] [-n, --name <label>] [--qr-url] [-q, --qr-port <port>] [--public-url <url>] [--credentials <path>] [--sync \| --no-sync] [--sync-days <n>] [--verbose] [--no-cloud-key] [--session-only]` | Log in by QR scan, or from an exported credentials file. After a QR login it reads the phone's "sync messages to this device" tick and restores the history when it was ticked (engine 3.0.0); an account with zCloud also gets its zCloud key (engine 3.0.2) |
| `logout [--keep-session] [--purge] [--delete-history] [--no-remote] [-y, --yes] [--dry-run]` | Sign this device out at Zalo, as Zalo does, and delete the saved credentials (engine 3.0.0). Guarded |
| `status` | Show login state from this machine only: logged in y/n, own user id, active account name/proxy |
| `whoami` | Show the logged-in user's full Zalo profile (asked live), and when the saved login ends |
| `update` | Self-update to the latest published version |
| `sync-mobile …` | Restore message history from the phone — see [Local Cache & Sync](Local-Cache-&-Sync#zalo-agent-sync-mobile--the-message-restore-on-its-own) |
| [`account login [-p <url>] [-n <label>] [--qr-url] [--public-url <url>]`](Accounts) | Add another account by QR (same QR flow and device-id rules; it does not read the "sync messages" tick) |

## Login

```bash
zalo-agent login                                   # QR in terminal + browser, then the "sync messages" check
zalo-agent login --qr-port 8080                    # Pick the QR server's first-choice port
zalo-agent login --no-sync                         # Only report whether "sync messages" was ticked; restore nothing
zalo-agent login --sync-days 30                    # If it was ticked: restore only the last 30 days
zalo-agent login --verbose                         # Also list the control queues read for the tick (never its key)
zalo-agent login --no-cloud-key                    # Do not fetch the zCloud key after the login
zalo-agent login --session-only                    # Stop once the session is saved; the account's daemon does the rest
zalo-agent login --public-url https://zalo.example.com   # QR page at https://zalo.example.com/zalo/qr/<one-time token>
zalo-agent login --credentials ./creds.json        # Headless — no QR
zalo-agent login -p "http://user:pass@host:8080" -n "Shop A"
```

Scan with **Zalo app → QR Scanner**, not the phone's camera. The QR also renders in a browser at `http://localhost:18927/qr` on the machine that runs the command: the page listens on that machine only, and on a VPS the command prints the SSH tunnel that reaches it. `--qr-url` opens it to the network, and `--public-url <url>` prints a one-time page behind a reverse proxy instead (below; see [VPS Setup](VPS-Setup)). The server tries 18927 → 8080 → 3000 → 9000 and takes the first free port.

### The official QR login (engine 3.0.0)

The QR login follows Zalo's own login sequence. On an account that already has a trusted device, Zalo asks for a **second QR** after the first scan: scan the new code once more. The CLI then appears in your phone's list of linked devices as one companion entry, and `account devices` marks that entry as this CLI. A later QR login on the same machine adds a new entry and logs the older one out, but keeps the same device id, so messages Zalo queued for this device while it was away still arrive.

`ZALO_QR_FLOW=legacy` and the previous flow it selected are removed (engine 3.0.0): the official flow is the only QR login, and any value other than `official` (the default) is refused before Zalo is contacted.

### What you see during the QR flow

| Event | CLI behavior |
|-------|--------------|
| QR generated | Prints the QR (terminal + browser URL), saves `~/.zalo-agent-cli/qr.png` |
| QR scanned | Prints the scanning account's name and avatar URL, waits for you to confirm on the phone |
| Declined on phone | Fails immediately with "Login declined on phone" — it does **not** hang until the code expires; the browser page says "Login failed" too |
| Second QR (engine 3.0.0) | On an account with a trusted device, the QR is replaced by a new one to scan once more; the browser page says so too (`--json`: `event: "qr"` with `layer: 2`) |
| Logged in or failed (engine 3.0.0) | The browser page says "You are logged in", or "Login failed" with the reason, then closes |
| Device line (engine 3.0.0) | `Device: the same device id …` or `Device: a new device id …` — see [Device id across re-logins](#device-id-across-re-logins-engine-300) |
| "Sync messages" check (engine 3.0.0) | Says whether the box was ticked on the phone and what it did — see [The "sync messages" tick](#the-sync-messages-tick-engine-300) |
| QR expired (engine 3.0.0) | At a terminal, waits for you to ask for a new code; without one, a new code is shown on its own, up to 5 — see below |

### When a code expires (engine 3.0.0)

A code lasts about 100 seconds, and what happens next depends on whether someone is there to ask for a new one, as in Zalo:

- **At a terminal:** the page greys the code out with "QR code expired" and a **Get a new code** button; pressing Enter in the terminal does the same. If nobody asks within 5 minutes, the login ends.
- **With `--json` or no terminal** (an agent, a background `login --qr-url &`, a service): up to 5 codes are shown in turn, then the login ends with `Login timed out: …` and exit code 1. Run the login again.

`account login` uses the same flow, so it no longer waits forever on an expired code.

### The QR page behind a reverse proxy: `--public-url` (engine 3.0.0)

`login --public-url https://zalo.example.com` (or `ZALO_MCP_PUBLIC_URL`, or `publicUrl` in `mcp-config.json`) prints `https://zalo.example.com/zalo/qr/<token>` (the image at `…/qr.png`) instead of a localhost address. The page is served on the QR port, for a proxy that routes `/zalo/qr/` there (the internet proxy samples do). The token is 128 random bits, lives while a code is on screen and ends with the login; every answer is `no-store` with a strict CSP, `X-Frame-Options: DENY` and no referrer. The URL must be `https` (`http` only on `localhost`), may carry a base path, and an invalid one stops the login with the reason. Without a public URL the page stays at `http://localhost:18927/qr`. `account login` takes `--public-url` too; accounts added through the fleet controller get their page from it — see [Fleet & CRM](Fleet-&-CRM).

### Where the login is kept (engine 3.0.0)

The login is saved to `~/.zalo-agent-cli/credentials/cred_<ownId>.json` (`0600`) and **sealed**: AES-256-GCM under a per-account key in `accounts/<ownId>/keyring.json`, which the machine's key provider wraps in turn (DPAPI on Windows, the login keychain on macOS, the desktop keyring on Linux; a server sets `passphrase`, `systemd-creds` or `kms`). Every later command logs in from it. A copied file is useless on another machine or user, so keep `keyring.json` in the same backup as the credentials. A Linux server with no desktop keyring and no provider configured refuses to save the login and names the providers: nothing is ever stored in plaintext as a fallback. See [Security](Security).

`account export --yes` still writes the login out unsealed, on purpose, for `login --credentials` on another machine — see [Accounts](Accounts).

### Device id across re-logins (engine 3.0.0)

Zalo keeps its **offline queue** — what arrives while no client is connected — **per device id**. Zalo keeps one device id across logout and login, and `login` does the same:

| After "Logged in" | When | What it means |
|---|---|---|
| `Device: the same device id as this account's last login here …` | The account's saved login is still on this machine (a QR re-login) | The saved user agent and device id are presented again, so Zalo's queue for this device carries over to the next `listen` / `mcp start` |
| `Device: a new device id for this account (<why>) …` | A first login here, a login after `logout` (it deletes the saved login), an unreadable saved login, or another account | Nothing from before this login can come from Zalo's queue. Only the phone-backed restore brings that history in: tick "sync messages" on the phone at the QR, or run the `zalo-agent sync --from <date>` it prints (one tap on the phone) |

With `--json`, `login_success` carries `newDevice` (`true`/`false`) and `device` (`same-device`, `first-login`, `unreadable`, `no-device-id` or `device-changed`). A `--credentials` login and `account login` print the same line.

On a new device id the next `listen` / `mcp start` keeps the window before the login as a pending `new-device` gap, with the `sync --from` command that closes it, instead of claiming it caught up — see [Local Cache & Sync](Local-Cache-&-Sync#automatic-gap-repair).

### The "sync messages" tick (engine 3.0.0)

The phone's QR confirmation screen has a **"sync messages to this device"** box. After every QR login, `login` reads the phone's answer (a control in the account's control queues, read as Zalo reads them: from the cursor `listen` saved, page by page, then from the start) and says what it found:

| Phone | What `login` does | `--json` `status` |
|-------|-------------------|---|
| Ticked | Restores the history at once with the short-lived key the phone sent; the phone does **not** ask for the "ĐỒNG BỘ NGAY" tap (the tick is the consent). `--sync-days <n>` limits it to the last *n* days | `restored` |
| Ticked, with `--no-sync` | Restores nothing and prints the command for later | `declined` |
| Not ticked, same device id | Nothing to restore: the queue carried over | `same-device` |
| Not ticked, new device id | Starts nothing and prints the run that restores what this login lacks: `zalo-agent sync --from <date>` (asks for a tap) | `none` |
| Ticked, but the key is over two minutes old by the time the socket is up | Same as not ticked | `late` |
| An offer for Zalo's desktop app only | Same as not ticked | `other-client` |
| A `listen`/`mcp` daemon holds the account | Reads nothing (a second socket would fight the daemon); prints the `sync` command, which runs on the daemon's socket | `daemon-running` |
| No room: the disk would fall under `quota.minFree` (default 2 GB) or the account is at its quota (engine 3.0.2) | Restores nothing, ticked or not; prints the `sync` command to run once there is room | `no-room` |
| The socket could not be opened | Prints the `sync` command | `unknown` |
| The restore failed | Says so; run `zalo-agent sync` | `failed` |

`--json` prints this as one `login_auto_sync` event (`status`, `command` when there is one). `--verbose` also lists the control queues read and every control seen (act type, act, `pc`, key or not, age; never the key), under `pulls` and `controls` with `--json`. `--sync` is the older spelling of the default, kept for scripts. No daemon ever starts this restore on its own.

### The zCloud key (engine 3.0.2)

After a QR login, an account with a zCloud plan (or files still kept in zCloud) gets its zCloud key from the phone, with no prompt on the phone. The key is sealed under the account's data key and never printed; from then on `cloud get`, `sync-media --from-zcloud` and `zalo_view_media` open files kept in zCloud on their own. Getting it registers this engine as the account's end-to-end-encryption device, in the web slot. An account that already has a key stored, or nothing in zCloud, is left alone. A failure is a warning, never a failed login: `zalo-agent cloud key setup --confirm` fetches it later. `--no-cloud-key` skips the step. **A running `listen` / `mcp start` daemon also fetches the key on its own (engine 3.17.0)**, as Zalo does: at each session start while no key is stored and the account has a zCloud plan or files in zCloud (a failed try waits 6 hours), and when zCloud says a plan was set up (fetched again even when one is held) or changed to a paid one, so an account that buys a plan after its login gets its key without logging in again. A phone refusal is not asked again until the next plan event or `cloud key setup`; each request is one line in `daemon.log`. `cloud key setup --confirm` also works beside a running daemon (engine 3.17.0), which runs it on its own socket (`--json`: `viaDaemon: true`). With `--json` it adds a `cloud_key_stored` or `cloud_key_failed` event. See [Local Cache & Sync](Local-Cache-&-Sync#zcloud-sync-cloud-and-cloud-engine-300).

**`--session-only` (engine 3.4.1).** The login ends once the session is saved: no chat socket, no daemon lock. What you chose (`--no-sync`, `--sync-days`, `--no-cloud-key`) is kept in the account folder, and the account's daemon (`listen` or `mcp start`) does both steps on its own socket when it connects: it reads the "sync messages" choice and restores with the phone's key only when you ticked it (no second tap; if the key is too old it starts nothing and logs the `zalo-agent sync` to run), and it fetches the zCloud key. Each step runs once. `fleet serve`'s QR add logs in this way.

`ZALO_API_VERSION` sets the protocol version announced to Zalo at login. Unset, the engine follows Zalo's current version by itself (engine 3.17.0): it reads the version Zalo's public chat page declares (cookie-less, at most every 6 hours, in the background, never holding a login), keeps it in `<config dir>/zalo-web-version.json` and announces it from the next session on, never below the built-in `699`; `ZALO_API_VERSION_AUTO=0` turns the reading off. Set an older value such as `685` only to test how Zalo answers an older client. It must be a positive whole number — anything else fails the login before Zalo is contacted, rather than silently falling back.

## Logout

Every `logout` is a real logout on this device: it **signs the device out at Zalo** the way Zalo does (engine 3.0.0) and **deletes the saved credentials**, so the next command needs a new QR login. It acts only with `--yes` (`--dry-run` says what it would do). Pick by how much else you want removed:

| Command | Zalo session | Credentials | Local cache (`zalo.db`, `media/`) | Registry entry |
|---------|:---:|:---:|:---:|:---:|
| `logout --yes` | device signed out | **deleted** | kept | kept |
| `logout --keep-session --yes` | key ended only | **deleted** | kept | kept |
| `logout --no-remote --yes` | not contacted | **deleted** | kept | kept |
| `logout --delete-history --yes` | device signed out | **deleted** | **deleted** | kept |
| `logout --purge --yes` | device signed out | **deleted** | **deleted** | **removed** |
| [`account remove <ownerId> --yes`](Accounts) | device signed out (if that account is active) | **deleted** | **deleted** | **removed** |

- **What a logout does at Zalo** (engine 3.0.0): it makes the six calls Zalo makes when you sign out, then tries the saved login once. "Signed out" is printed only when Zalo refuses that login; a login that still works is a warning that points at the phone's list of logged-in devices, and a check that could not be made is reported as unverified.
- **`--keep-session`** keeps the behavior from before 3.0: it ends only this device's session *key*, not the login, so the saved login stays valid at Zalo. After a `--keep-session` logout the login ends at Zalo only when you remove this session from your phone's list of logged-in devices.
- **The companion entry stays on the phone.** `logout` and `logout --delete-history` keep this CLI's companion-device identity, so the next QR login keeps the same device id (and Zalo's offline queue for it); the phone still shows a new entry for it and logs the older one out. `logout --purge` and `account remove` delete it with the account's folder, and say so; Zalo keeps listing the entry until you remove it on the phone.
- **A logout ends the device id too.** The next QR login after a `logout` gets a new device id, so its offline queue starts empty: tick "sync messages" at the QR, or run the `sync --from` it prints. To restart a server without losing the queue, stop the daemon instead of logging out.
- The chat cache is kept for your next login unless `--delete-history` or `--purge` removes it. `--delete-history` matches Zalo's "Delete chat history on logout" checkbox. A custom `media.downloadDir` outside the account folder is never removed: delete it by hand.
- `--no-remote` skips every call to Zalo; the credentials are still deleted.
- Every form of `logout`, and `account remove`, **refuses before changing anything** while a `listen`/`mcp` daemon holds that account's `daemon.lock` (a parked on-demand daemon holds it too), reporting the PID, and exits 1. Stop the daemon first.
- With `--json` it prints what was ended and deleted (`{loggedOut, account, remote, …}`, plus `purged` and `localDataDeleted` with `--purge`).
- Stopping a daemon is not a logout: the credentials stay, the next start logs back in on the same device id, and self-heal catches up on what arrived meanwhile from Zalo's offline queue.

## When a daemon loses the login (engine 3.0.0)

A `listen --daemon` or `mcp start --http` server holds the account's one web login. What happens when something else takes it:

| What happened | On-demand daemon (the default) | Always-on daemon |
|---|---|---|
| **Another session of the same login took the socket** (a second copy of these credentials, a second tab; close 3000) | Stays up **yielded**: an `account_state` `yielded` event, and every tool call, wait and CLI request is refused with `YIELDED`. Nothing takes the account back on its own: run `zalo-agent presence resume --yes` (or the admin API) when the other session is gone | Exits with code **3** (the shipped systemd unit does not restart it) |
| **Zalo keeps refusing the saved login** (the account was logged into Zalo in a browser, or the device was signed out on the phone) | Stays up **signed out**: an `account_state` `signed_out` event, every request refused with `SIGNED_OUT` ("add the account again by QR"); its API, status and the fleet controller's QR re-add keep working | The same; with `ZALO_EXIT_ON_SIGNED_OUT=1` it exits with code **4** instead |

To come back from `signed_out`: log in again by QR (`zalo-agent login`, or the fleet controller's QR add, which restarts the daemon for you), then restart the daemon (`zalo-agent fleet restart <ownId>`, or the service) so it uses the new login. See [Presence](Presence) for on-demand presence, `yielded` and `signed_out`, and [Listener](Listener) for the daemon's exit codes.

**Before the login ends (engine 3.0.0).** The saved login lasts about 90 days from the QR login and is never renewed, so a daemon tells you ahead of time instead of going `signed_out` by surprise. `login` and every daemon start print the end date; `mcp start --status` and `/health` warn from 14 days left (the account shows `degraded`). Both `listen` and `mcp start` send a `session_expiring` event `{event, accountId, expiresAt, daysLeft, expired, threshold, command, at}` once per threshold crossed (14, 7, 3 and 1 days left, then `threshold: 0` once ended), checked at start and hourly from the saved cookies with no Zalo traffic, and remembered across restarts in `session-notice.json` in the account folder. `command` is the fix: `zalo-agent --account <id> login`, then restart the daemon (a re-login keeps the device id, so Zalo's offline queue survives); a new QR login moves the end date and the thresholds count again. Fleets see it in `fleet status` too: see [Fleet & CRM](Fleet-&-CRM).

**Renewing from the running server (engine 3.0.1).** An `mcp start --http` server with a public address (`publicUrl` / `ZALO_MCP_PUBLIC_URL`) renews the login itself, with one scan and no restart. From 7 days before the end (`session.renew.daysBefore`) it opens a one-time QR login page at `<publicUrl>/zalo/qr/<token>` and adds it to `session_expiring` as `renewUrl` (until `renewExpiresAt`, 24 hours; then a new link and one more event). Open the link on any device: it shows a fresh code and which account it renews; scan it with that account's phone and confirm. The server keeps the device id, saves the new login sealed, switches to it in place (also out of `signed_out`), sends `session_renewed` `{event, accountId, expiresAt, daysLeft, deviceKept, at}`, and the link stops working. Another account's scan is refused and nothing is saved. `zalo-agent session renew [--account <id>] [--fresh]` prints a link at any time. Without a public address the event carries `renewHint`; `listen` opens no link. Settings: [Configuration](Configuration).

## Status & profile

```bash
zalo-agent status            # Quick check — is a session saved on this machine?
zalo-agent whoami            # Full live profile of the logged-in user, and when the saved login ends
zalo-agent account devices   # Devices Zalo has linked to this account; this CLI is marked (read-only)
zalo-agent account status    # zBusiness package, zCloud plan and usage, this machine's storage (read-only)
```

`status` only looks at this machine, so it still says logged in after Zalo revoked the login (for example after a login in a browser); `whoami` asks Zalo, and exits 1 when it cannot get a profile, so a script can rely on its exit code. Nothing in Zalo extends the saved login (it lasts about 90 days from the QR login), so `whoami` shows the date before it arrives, and a running daemon warns from 14 days before it. `account devices` lists the devices Zalo has linked to this account — after a default logout, check that this CLI's entry is gone; a `--keep-session` logout leaves it listed until you remove it from the phone.

## Updating

```bash
zalo-agent update    # runs: npm install -g @ardennguyen/zalo-agent-cli@latest
```

A non-blocking version check also runs before every command except `update` itself. It is silently skipped when stdout isn't a TTY (piped/scripted use), in `--json` mode, or when the `ZALO_AGENT_NO_UPDATE_CHECK` environment variable is set.

> **Upgrading from 2.x:** back up `~/.zalo-agent-cli` and stop every 2.x process first. The first 3.0 command seals the saved login and encrypts `zalo.db` in place, and there is no way back to plaintext — see [Security](Security).

## See also

- [VPS / Headless Setup](VPS-Setup) — the QR page over an SSH tunnel or a public URL, credential export/import
- [Presence](Presence) — on-demand daemons, `yielded`, `signed_out`, `presence resume`
- [Local Cache & Sync](Local-Cache-&-Sync) — `sync`, the restore from the phone, coverage gaps
- [Multi-Account & Proxy](Multi-Account-&-Proxy) — one proxy per account
- [Accounts](Accounts) — switching, exporting, removing accounts
- [Security](Security) — sealed files, key providers, storage layout
