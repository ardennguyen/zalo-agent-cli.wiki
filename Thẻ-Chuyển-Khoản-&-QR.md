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

Nội dung chuyển khoản: tối đa 50 ký tự (theo chuẩn VietQR/NAPAS); `--content` dài hơn bị từ chối trước khi gửi, không bao giờ bị cắt bớt. `-b, --bank` nhận tên ngắn (`ocb`, `vcb`, `bidv`, …) hoặc mã BIN; ngân hàng không nhận ra bị từ chối trước khi gửi. `zalo-agent bank list` liệt kê các ngân hàng Zalo hỗ trợ cho thẻ chuyển khoản.

## Ngân hàng nào dùng được cho QR

`send-qr-transfer` (và `qrTransfer` qua MCP), cùng từ engine 3.5.1 mọi tác vụ ngân hàng khác (`send-bank`, `bank add`, `bank update`, `zalo_bank` `add`/`update`, `bankCard` qua MCP), tra ngân hàng trong danh sách ngân hàng trực tiếp của VietQR (`https://api.vietqr.io/v2/banks`), nên ngân hàng hay ví mà VietQR mới thêm dùng được ngay, không cần cập nhật engine: theo mã VietQR hoặc tên ngắn (`momo`, `zalopay`, `ViettelMoney`, …) hoặc mã BIN.

- Danh sách được tải tối đa một lần mỗi ngày (chờ tối đa 3 giây) và lưu trong bộ nhớ cùng tệp `~/.zalo-agent-cli/vietqr-banks.json`; khi bản lưu còn mới thì không gửi request nào.
- Khi không kết nối được VietQR, hoặc VietQR trả về thứ không phải danh sách, engine dùng danh sách tải gần nhất, nếu chưa có thì dùng bản đi kèm engine (danh sách của VietQR tại thời điểm phát hành).
- Các tên viết tắt sẵn có của engine vẫn dùng được, nên ngân hàng chỉ có ở một trong hai nguồn vẫn hoạt động.
- Ảnh QR lấy từ qr.sepay.vn với các ngân hàng mà dịch vụ này hỗ trợ (theo khung của mẫu đã chọn); với ngân hàng khác, engine tự tạo mã VietQR dạng QR thuần.

## Ghi chú (engine 3.0.0)

- **Qua MCP:** `zalo_send_message` gửi cùng loại thẻ với `bankCard: {bank, accountNumber, holderName?}` và cùng loại ảnh với `qrTransfer: {bank, accountNumber, amount?, content?, template?}` (`text` thay chú thích mặc định của ảnh). Xem [MCP Server](MCP-Server-(VN)).
- `msg send-bank --json` in ra `cliMsgId` mà thẻ được gửi kèm, dùng cho `msg react` / `msg undo`.
- Gửi tới nhóm mà tài khoản đã rời, bị xóa khỏi hoặc đã giải tán thì bị từ chối trước khi gửi (thoát mã 1), như mọi lệnh `msg send-*` khác.
- Tài khoản ngân hàng lưu trên hồ sơ được quản lý bằng [`bank`](Ngân-Hàng).
