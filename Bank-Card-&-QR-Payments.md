# Bank Card & QR Payments

## Send bank card (55+ Vietnamese banks)

```bash
# By bank name
zalo-agent msg send-bank <THREAD_ID> 0123456789 --bank ocb

# With holder name
zalo-agent msg send-bank <THREAD_ID> 0123456789 --bank vietcombank --name "NGUYEN VAN A"
```

## Send VietQR transfer image

```bash
# Basic
zalo-agent msg send-qr-transfer <THREAD_ID> 0123456789 --bank ocb

# With amount + content
zalo-agent msg send-qr-transfer <THREAD_ID> 0123456789 --bank vcb \
  --amount 500000 --content "thanh toan don hang" --template qronly
```

## Templates

| Template | Description |
|----------|-------------|
| `compact` | VietQR frame (default) |
| `print` | Logo V |
| `qronly` | Bare QR code |

Transfer content: max 50 characters (VietQR/NAPAS spec); a longer `--content` is refused before anything is sent, never cut. `-b, --bank` takes a short name (`ocb`, `vcb`, `bidv`, …) or a BIN; an unknown bank is refused before anything is sent. `zalo-agent bank list` lists the banks Zalo supports for cards.

## Which banks a QR can use

`send-qr-transfer` (and `qrTransfer` over MCP), and since engine 3.5.1 every other bank task too (`send-bank`, `bank add`, `bank update`, `zalo_bank` `add`/`update`, `bankCard` over MCP), looks the bank up in VietQR's live bank list (`https://api.vietqr.io/v2/banks`), so a bank or wallet VietQR adds works without an engine update: by its VietQR code or short name (`momo`, `zalopay`, `ViettelMoney`, …) or its BIN.

- The list is fetched at most once a day (3 s timeout) and kept in memory and in `~/.zalo-agent-cli/vietqr-banks.json`; a fresh copy costs no request.
- When VietQR cannot be reached, or answers something that is not the list, the last list fetched is used, else the copy shipped with the engine (VietQR's list as of the release).
- The engine's own aliases still apply, so a bank in only one of the sources works.
- The image comes from qr.sepay.vn for the banks it draws (with the frame of the chosen template); for any other bank the VietQR code is built by the engine itself as a plain QR.

## Notes (engine 3.0.0)

- **Over MCP:** `zalo_send_message` sends the same card with `bankCard: {bank, accountNumber, holderName?}` and the same image with `qrTransfer: {bank, accountNumber, amount?, content?, template?}` (`text` replaces the image's default caption). See [MCP Server](MCP-Server).
- `msg send-bank --json` prints the `cliMsgId` the card was sent with, for `msg react` / `msg undo`.
- A send to a group this account has left, was removed from or that was disbanded is refused before anything is sent (exit 1), as for every other `msg send-*` command.
- Saved bank accounts on the profile are managed with [`bank`](Bank).
