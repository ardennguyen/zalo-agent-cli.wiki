# Login & Logout

Top-level session commands. Like `listen` and the other `sync` commands, these six sit directly under `zalo-agent` rather than in a command group.

| Command | Description |
|---------|-------------|
| `login [-p proxy] [-n name] [--qr-url] [-q port] [--credentials path]` | Log in via QR scan, or restore from an exported credentials file |
| `logout [--delete-history] [--purge] [--no-remote]` | Log out on this device: end the session and delete the saved credentials |
| `status` | Show login state: logged in y/n, own user ID, active account name/proxy |
| `whoami` | Show the logged-in user's full Zalo profile (fetched live) |
| `update` | Self-update to the latest published version |
| `sync-mobile [--socket] [-F] [-d, --days <n>] [--from <date>] [-M] [-L, --legacy] [-w, --wait <s>]` | Restore message history from your phone into the local cache — **the phone-backed restore is the default** (one confirmation on your phone); `--socket` asks Zalo's servers instead and usually returns nothing. `zalo-agent sync` runs it together with the other sync stages — see [Local Cache & Sync](Local-Cache-&-Sync) |

## Login

```bash
zalo-agent login                                   # QR in terminal + browser
zalo-agent login --qr-port 8080                    # Pick the QR server's first-choice port
zalo-agent login --credentials ./creds.json        # Headless — no QR
zalo-agent login -p "http://user:pass@host:8080" -n "Shop A"
```

Scan with **Zalo app → QR Scanner**, not the phone's camera. The QR also renders in a browser at `http://<host>:18927/qr`; the server tries 18927 → 8080 → 3000 → 9000 and takes the first free port.

### What you see during the QR flow

| Event | CLI behavior |
|-------|--------------|
| QR generated | Prints the QR (terminal + browser URL), saves `~/.zalo-agent-cli/qr.png` |
| QR scanned | Prints the scanning account's name and avatar URL, waits for you to confirm on the phone |
| Declined on phone | Fails immediately with "Login declined on phone" — it does **not** hang until the 60s timeout |
| QR expired | Automatically retries with a fresh QR — the browser page switches to the new one on its own |

Credentials are saved to `~/.zalo-agent-cli/credentials/cred_<ownId>.json` with `0600` permissions, and every later command auto-logs-in from them.

`ZALO_API_VERSION` sets the protocol version announced to Zalo at login. The default is `691`, the live Zalo Web value; `685` rolls back to zca-js's own default. It must be a positive whole number — anything else fails the login before Zalo is contacted, rather than silently falling back.

## Logout

Every `logout` is a real logout on this device: it asks Zalo to end the session and **deletes the saved credentials**, so the next command needs a new QR login. Pick by how much else you want removed:

| Command | Zalo session | Credentials | Local cache (`zalo.db`, `media/`) | Registry entry |
|---------|:---:|:---:|:---:|:---:|
| `logout` | key ended | **deleted** | kept | kept |
| `logout --no-remote` | not contacted | **deleted** | kept | kept |
| `logout --delete-history` | key ended | **deleted** | **deleted** | kept |
| `logout --purge` | key ended | **deleted** | **deleted** | **removed** |
| [`account remove <ownerId>`](Accounts) | key ended (if that account is active) | **deleted** | **deleted** | **removed** |

- **What a logout does at Zalo** (measured 2026-09-30): Zalo's logout calls — the production `GET /api/login/logOut` first, then `logoutV2` — end only this device's session *key*, not the login. With the credentials kept, the next command logged straight back in, and the phone kept listing the web session as signed in; that is why `logout` deletes them. **The login ends at Zalo only when you remove this session from your phone's list of logged-in devices**, which revokes the saved login at once. `logout` says so rather than claiming the login ended.
- The chat cache is kept for your next login unless `--delete-history` or `--purge` removes it. `--delete-history` matches Zalo Web's "Delete chat history on logout" checkbox.
- `--no-remote` skips the call to Zalo; the credentials are still deleted.
- Every form of `logout`, and `account remove`, **refuses before changing anything** while a `listen`/`mcp` daemon holds that account's `daemon.lock`, reporting the PID. Stop the daemon first.
- Stopping a daemon is not a logout: the credentials stay, the next start logs back in, and self-heal catches up on what arrived meanwhile.

## Status & profile

```bash
zalo-agent status            # Quick check — is a session active?
zalo-agent whoami            # Full live profile of the logged-in user
zalo-agent account devices   # Sessions Zalo currently has linked to this account (read-only)
```

`status` only looks at this machine; `whoami` asks Zalo, and exits 1 when it cannot get a profile, so a script can rely on its exit code. `account devices` lists the sessions Zalo has linked to this account — a CLI logout leaves this session listed until you remove it from the phone.

## Updating

```bash
zalo-agent update    # runs: npm install -g @ardennguyen/zalo-agent-cli@latest
```

A non-blocking version check also runs before every command except `update` itself. It is silently skipped when stdout isn't a TTY (piped/scripted use), in `--json` mode, or when the `ZALO_AGENT_NO_UPDATE_CHECK` environment variable is set.

## See also

- [VPS / Headless Setup](VPS-Setup) — QR over a browser, credential export/import
- [Multi-Account & Proxy](Multi-Account-&-Proxy) — one proxy per account
- [Accounts](Accounts) — switching, exporting, removing accounts
- [Security](Security) — storage layout and file permissions
