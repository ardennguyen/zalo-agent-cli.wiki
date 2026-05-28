# Thẻ Chuyển Khoản & QR

## Gửi thẻ chuyển khoản (55+ ngân hàng Việt Nam)

```bash
# Theo tên ngân hàng
zalo-agent msg send-bank <THREAD_ID> 0123456789 --bank ocb

# Kèm tên chủ tài khoản
zalo-agent msg send-bank <THREAD_ID> 0123456789 --bank vietcombank --name "NGUYEN VAN A"
```

## Gửi ảnh QR VietQR chuyển khoản

```bash
# Cơ bản
zalo-agent msg send-qr-transfer <THREAD_ID> 0123456789 --bank ocb

# Kèm số tiền + nội dung
zalo-agent msg send-qr-transfer <THREAD_ID> 0123456789 --bank vcb \
  --amount 500000 --content "thanh toan don hang" --template qronly
```

## Mẫu QR

| Mẫu | Mô tả |
|-----|-------|
| `compact` | Khung VietQR (mặc định) |
| `print` | Logo V |
| `qronly` | Chỉ mã QR thuần |

Nội dung chuyển khoản: tối đa 50 ký tự (theo chuẩn VietQR/NAPAS).
