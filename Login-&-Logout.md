# Login & Logout

Top-level session commands. These six sit directly under `zalo-agent` rather than in a command group.

| Command | Description |
|---------|-------------|
| `login [-p proxy] [-n name] [--qr-url] [-q port] [--credentials path]` | Log in via QR scan, or restore from an exported credentials file |
| `logout [--delete-history] [--purge] [--no-remote]` | Log out, mirroring Zalo Web's own logout dialog |
| `status` | Show login state: logged in y/n, own user ID, active account name/proxy |
| `whoami` | Show the logged-in user's full Zalo profile (fetched live) |
| `update` | Self-update to the latest published version |
| `sync-mobile [-t, --transfer] [-F] [-L, --legacy] [-w, --wait <s>]` | Restore message history into the local cache. **`--transfer` is the real, phone-backed restore** (one confirmation on your phone); without it you get a best-effort server probe that usually returns nothing — see [Local Cache & Sync](Local-Cache-&-Sync) |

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
| QR expired | Automatically retries with a fresh QR |

Credentials are saved to `~/.zalo-agent-cli/credentials/cred_<ownId>.json` with `0600` permissions, and every later command auto-logs-in from them.

## Logout

`logout` mirrors Zalo Web's logout dialog. Pick by how much you want removed:

| Command | Server session | Credentials | Local cache (`zalo.db`, `media/`) | Registry entry |
|---------|:---:|:---:|:---:|:---:|
| `logout` | invalidated | kept | kept | kept |
| `logout --no-remote` | left valid (local-only) | kept | kept | kept |
| `logout --delete-history` | invalidated | kept | **deleted** | kept |
| `logout --purge` | invalidated | **deleted** | **deleted** | **removed** |
| [`account remove <ownerId>`](Accounts) | invalidated (if active) | **deleted** | **deleted** | **removed** |

- The default `logout` performs a real server-side session invalidation — a later authenticated request fails with error 600. `--no-remote` restores the old local-only behavior, leaving the cookie valid indefinitely.
- `--delete-history` matches Zalo Web's "Delete chat history on logout" checkbox.
- `--purge` and `account remove` **abort** if a `listen` daemon still holds that account's `daemon.lock`, reporting the PID. Stop the daemon first.

## Status & profile

```bash
zalo-agent status            # Quick check — is a session active?
zalo-agent whoami            # Full live profile of the logged-in user
zalo-agent account devices   # Sessions Zalo currently has linked to this account (read-only)
```

`account devices` is the way to confirm a logout actually took effect server-side.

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
