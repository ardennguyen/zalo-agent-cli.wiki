# Bank (`bank`)

> **Asks first (engine 3.0.0):** `bank remove`. Each acts only with `-y, --yes`; `--dry-run` previews, and with neither nothing is sent and the command exits 2. See [Confirmation before destructive actions](Home#confirmation-before-destructive-actions).

Your saved bank accounts and the bank directory. To *send* a bank card or a transfer QR into a conversation, see [Bank Card & QR Payments](Bank-Card-&-QR-Payments) (`msg send-bank`, `msg send-qr-transfer`).

| Command | Description |
|---------|-------------|
| `bank list [-q text]` | The banks Zalo supports (name, short name, BIN); `-q` filters by name, short name, English name, keyword or BIN |
| `bank accounts [-p page] [-l limit]` | Your saved bank accounts: `account_id`, bank, number, holder, default flag: every page unless `-p` or `-l` asks for one (pages start at 0) |
| `bank add <accountNumber> -b <bank> -n <holder>` | Save a bank account. `-b` is a name alias (`ocb`, `vcb`, …) or a BIN; an unknown bank is refused before any request |
| `bank update <accountId> <accountNumber> -b <bank> -n <holder>` | Change a saved account (get `<accountId>` from `bank accounts`) |
| `bank remove <accountId> [-y\|--dry-run]` | Delete a saved account (asks first). It is looked up first, because Zalo needs to be told whether it is the default one; an unknown id deletes nothing |

**5 commands.** From an AI agent: the MCP tool `zalo_bank` (engine 3.0.0). An empty `bank accounts` answer gives empty lists with `--json`.

```bash
zalo-agent bank list -q vcb
zalo-agent bank accounts
zalo-agent bank add 0123456789 -b ocb -n "NGUYEN VAN A"
```

## Notes

- `bank add` does not make the new account the default while another saved account is the default.
