# Bank (`bank`)

Your saved bank accounts and the bank directory. To *send* a bank card or a transfer QR into a conversation, see [Bank Card & QR Payments](Bank-Card-&-QR-Payments) (`msg send-bank`, `msg send-qr-transfer`).

| Command | Description |
|---------|-------------|
| `bank list [-q text]` | The banks Zalo supports (name, short name, BIN); `-q` filters by name, short name, English name, keyword or BIN |
| `bank accounts [-p page] [-l limit]` | Your saved bank accounts: `account_id`, bank, number, holder, default flag (pages start at 0) |
| `bank add <accountNumber> -b <bank> -n <holder>` | Save a bank account. `-b` is a name alias (`ocb`, `vcb`, …) or a BIN; an unknown bank is refused before any request |
| `bank update <accountId> <accountNumber> -b <bank> -n <holder>` | Change a saved account (get `<accountId>` from `bank accounts`) |
| `bank remove <accountId>` | Delete a saved account. It is looked up first, because Zalo needs to be told whether it is the default one; an unknown id deletes nothing |

```bash
zalo-agent bank list -q vcb
zalo-agent bank accounts
zalo-agent bank add 0123456789 -b ocb -n "NGUYEN VAN A"
```

> All five commands were run against a live account. `add`, `update` and `remove` were run on a clearly fake account (an OCB account with a made-up number), which was removed again; the account's real saved account was not touched and the list ended as it began. The new account is not made the default while another account is.
