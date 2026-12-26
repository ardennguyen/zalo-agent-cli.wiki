# Read & Write (`read`, `write`)

Zalo has many calls that have no command of their own here: the sticker and GIF catalogs, a profile's rank, the block list, pins, reminder RSVPs, recalling several messages at once, and more. `read` and `write` (engine 3.0.0) reach them, each built the way Zalo expects the request. Both are HTTP only: they need no socket, so they work beside a running `listen` or `mcp start`.

| Command | Description |
|---------|-------------|
| `read list [-v, --verified]` | List the 48 reads, what each takes (`[x]` is optional) and whether it is marked verified (`✓`; `-v` lists only those). Reads a local table: no login needed |
| `read run <name> [--args <json>] [-a, --arg <key=value>…] [--include-hidden] [--pin-stdin]` | Ask Zalo one read and print the answer as JSON. **Nothing on the account changes**. A read naming a hidden chat is refused (exit 2) unless `--include-hidden` and the PIN. A paged read (`blocklist`, `aliases`, `important-messages`; from engine 4.3.0 also `group-media`, `mydocs-media` and `emoji-status-friends`) is read to its end unless its arguments choose a page (engine 3.0.0) |
| `write list [-r, --risk private\|visible\|destructive]` | List the 28 writes, what each touches and what it takes. Reads a local table: no login needed |
| `write run <name> [--args <json>] [-a, --arg <key=value>…] [--dry-run] [-y, --yes]` | Show or send one write. `--dry-run` prints the request and sends nothing; **a real call needs `--yes`** |

## Reads

```bash
zalo-agent read list                                     # what there is, what each takes, which are verified
zalo-agent read run gif-search --arg keyword=cat         # sticker/GIF catalogs and search, block list, nicknames, status…
zalo-agent read run profile-rank --args '{"id":"<userId>"}'
zalo-agent read run account-status                       # the same report as `account status --json`
```

There are 48 reads, among them the sticker and GIF catalogs and GIF search, a profile's rank and extra fields, the block list, the nickname list, the search history Zalo keeps, delivery and seen status, group quotas and the account's role in a group, friends' emoji statuses, a group's pin list and the server's client settings. `read list` is the source of truth for each one's arguments.

New in engine 4.3.0:

- `group-media` and `mydocs-media`: the gallery Zalo keeps of a group or of My Documents, newest first (`kind`: `media`, `file` or `link`), also from before this login; `group-media-recent` and `mydocs-media-recent`: the newest items of every kind in one answer.
- `sticker-categories`, `sticker-effect` and `sticker-ai`: the sticker packs the account can use, one sticker effect, and its AI stickers.

**None of these seven has been seen answering on a live account yet**, nor has `emoji-status-friends` in its new form that reads every page. `read list` marks them `?`. For the photos and files already in the cache, [`msg search --type media`](Messages#searching-the-cache-msg-search) needs no call at all.

- Arguments come as a JSON object (`--args`) and/or repeated `--arg key=value`, each typed by what the read declares. A Zalo id stays a string (19 digits are more than a number keeps exactly).
- An unknown read, an unknown or malformed argument, or a missing required one is refused before Zalo is contacted (exit 1).
- `voice-transcript` is local: it reads the text a running daemon kept for each voice message Zalo transcribed (ask for one with `write run voice-to-text`).

## Writes

```bash
zalo-agent write list                                    # what each touches: private, visible or destructive
zalo-agent write run topic-remove --args '{"groupId":"<groupId>","topicId":"<topicId>"}' --dry-run   # show the request, send nothing
zalo-agent write run topic-response --arg groupId=<groupId> --arg eventId=<eventId> --arg type=accept --yes   # a real call
```

**Every write changes something on the account.** `write list` says what each touches: `private` (this account's own data), `visible` (other people see it) or `destructive` (it removes something that cannot be put back from here).

- Among them: recalling several of your messages at once, group notes and reminders with a repeat rule, reminder RSVP, pins and their order (groups and one-to-one), topic removal, the granular label calls, sending a GIF by reference, asking for a voice transcript, cleaning the suggested-friend list, removing one account from several groups, and the search history.
- Run `--dry-run` first: it prints the method, host, path and body that would be sent. Without `--yes` or `--dry-run` nothing is sent and the command exits 2, as every guarded command does (engine 3.0.0; it exited 1). The arguments are checked first, so a typo is reported as one.
- Enum arguments take a name or the number (`write list` shows both). Try a first real call on something disposable.

## From an AI agent

The MCP tools `zalo_read` and `zalo_write` run the same reads and writes; omit `name` to list them. `zalo_write` needs `confirm: true` for a real call (it is guarded even when `confirmMode` is `off`, and checks its arguments before it asks), and `dryRun: true` returns the request without sending it. See [MCP Server](MCP-Server).

## See also

- [Accounts](Accounts) — `account status`, which is also the `account-status` read
- [MCP Server](MCP-Server) — `zalo_read`, `zalo_write`

## Known limits

- `blocksharing-update` needs zBusiness Max: a personal account gets error 829. `write list` marks it as not verified.
- `sticker-sets-update` (engine 4.3.0: add, remove or reorder the account's sticker packs) has not been run on a live account yet and is marked too. It replaces the whole list: read it first with `read run sticker-personalized`, and send every pack you want to keep with that reply's `version`.
