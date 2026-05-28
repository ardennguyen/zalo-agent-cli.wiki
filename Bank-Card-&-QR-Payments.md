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

Transfer content: max 50 characters (VietQR/NAPAS spec).
