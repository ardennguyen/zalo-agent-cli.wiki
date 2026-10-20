# Ngân hàng (`bank`)

Tài khoản ngân hàng đã lưu và danh sách ngân hàng. Để *gửi* thẻ ngân hàng hoặc QR chuyển khoản vào hội thoại, xem [Thẻ chuyển khoản & QR](Thẻ-Chuyển-Khoản-&-QR) (`msg send-bank`, `msg send-qr-transfer`).

| Lệnh | Mô tả |
|------|-------|
| `bank list [-q text]` | Các ngân hàng Zalo hỗ trợ (tên, tên ngắn, BIN); `-q` lọc theo tên, tên ngắn, tên tiếng Anh, từ khóa hoặc BIN |
| `bank accounts [-p page] [-l limit]` | Tài khoản ngân hàng đã lưu: `account_id`, ngân hàng, số, chủ tài khoản, cờ mặc định (trang bắt đầu từ 0) |
| `bank add <accountNumber> -b <bank> -n <holder>` | Lưu một tài khoản ngân hàng. `-b` là tên viết tắt (`ocb`, `vcb`, …) hoặc BIN; ngân hàng lạ bị từ chối trước khi gửi yêu cầu |
| `bank update <accountId> <accountNumber> -b <bank> -n <holder>` | Sửa một tài khoản đã lưu (lấy `<accountId>` từ `bank accounts`) |
| `bank remove <accountId>` | Xóa một tài khoản đã lưu. Lệnh tra cứu tài khoản trước, vì Zalo cần biết nó có phải tài khoản mặc định không; id không có thì không xóa gì |

```bash
zalo-agent bank list -q vcb
zalo-agent bank accounts
zalo-agent bank add 0123456789 -b ocb -n "NGUYEN VAN A"
```

> Cả năm lệnh đã được chạy thử trên tài khoản thật. `add`, `update`, `remove` chạy trên một tài khoản giả rõ ràng (OCB, số tự bịa) và đã xóa lại; tài khoản thật không bị đụng tới và danh sách trở về như ban đầu. Tài khoản mới không thành mặc định khi đã có tài khoản khác.
