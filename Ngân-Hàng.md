# Ngân hàng (`bank`)

> **Hỏi trước (engine 3.0.0):** `bank remove`. Mỗi lệnh chỉ thực hiện khi có `-y, --yes`; `--dry-run` để xem trước, thiếu cả hai thì không gửi gì và lệnh thoát với mã 2. Xem [Xác nhận trước thao tác phá hủy](Home#xác-nhận-trước-thao-tác-phá-hủy).

Tài khoản ngân hàng đã lưu và danh sách ngân hàng. Để *gửi* thẻ ngân hàng hoặc QR chuyển khoản vào hội thoại, xem [Thẻ chuyển khoản & QR](Thẻ-Chuyển-Khoản-&-QR) (`msg send-bank`, `msg send-qr-transfer`).

| Lệnh | Mô tả |
|------|-------|
| `bank list [-q text]` | Các ngân hàng Zalo hỗ trợ (tên, tên ngắn, BIN); `-q` lọc theo tên, tên ngắn, tên tiếng Anh, từ khóa hoặc BIN |
| `bank accounts [-p page] [-l limit]` | Tài khoản ngân hàng đã lưu: `account_id`, ngân hàng, số, chủ tài khoản, cờ mặc định: mọi trang trừ khi `-p` hoặc `-l` chọn một trang (trang bắt đầu từ 0) |
| `bank add <accountNumber> -b <bank> -n <holder>` | Lưu một tài khoản ngân hàng. `-b` là tên viết tắt (`ocb`, `vcb`, …) hoặc BIN; ngân hàng lạ bị từ chối trước khi gửi yêu cầu |
| `bank update <accountId> <accountNumber> -b <bank> -n <holder>` | Sửa một tài khoản đã lưu (lấy `<accountId>` từ `bank accounts`) |
| `bank remove <accountId> [-y\|--dry-run]` | Xóa một tài khoản đã lưu (hỏi trước). Lệnh tra cứu tài khoản trước, vì Zalo cần biết nó có phải tài khoản mặc định không; id không có thì không xóa gì |

**5 lệnh.** Từ AI agent: MCP tool `zalo_bank` (engine 3.0.0). `bank accounts` trả rỗng thì cho danh sách rỗng khi có `--json`.

```bash
zalo-agent bank list -q vcb
zalo-agent bank accounts
zalo-agent bank add 0123456789 -b ocb -n "NGUYEN VAN A"
```

## Ghi chú

- `bank add` không đặt tài khoản mới làm mặc định khi đã có một tài khoản khác là mặc định.
