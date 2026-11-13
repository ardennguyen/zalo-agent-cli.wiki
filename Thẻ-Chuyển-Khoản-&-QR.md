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

Nội dung chuyển khoản: tối đa 50 ký tự (theo chuẩn VietQR/NAPAS); `--content` dài hơn bị từ chối trước khi gửi, không bao giờ bị cắt bớt. `-b, --bank` nhận tên ngắn (`ocb`, `vcb`, `bidv`, …) hoặc mã BIN; ngân hàng không nhận ra bị từ chối trước mọi request. `zalo-agent bank list` liệt kê các ngân hàng được hỗ trợ.

## Ghi chú (engine 3.0.0)

- **Qua MCP:** `zalo_send_message` gửi cùng loại thẻ với `bankCard: {bank, accountNumber, holderName?}` và cùng loại ảnh với `qrTransfer: {bank, accountNumber, amount?, content?, template?}` (`text` thay chú thích mặc định của ảnh). Xem [MCP Server](MCP-Server-(VN)).
- `msg send-bank --json` in ra `cliMsgId` mà thẻ được gửi kèm, dùng cho `msg react` / `msg undo`.
- Gửi tới nhóm mà tài khoản đã rời, bị xóa khỏi hoặc đã giải tán thì bị từ chối trước khi gửi (thoát mã 1), như mọi lệnh `msg send-*` khác.
- Tài khoản ngân hàng lưu trên hồ sơ được quản lý bằng [`bank`](Ngân-Hàng).
