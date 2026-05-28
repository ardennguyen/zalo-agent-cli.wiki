# Cài Đặt VPS / Không Màn Hình

## Phương án A: QR qua trình duyệt (khuyến nghị)

```bash
zalo-agent login
# Kết quả: QR available at http://your-vps-ip:18927/qr
```

Mở URL trên trình duyệt, quét bằng **Zalo app > Quét mã QR**.

> Server tự phát hiện IP công khai và thử các cổng 18927, 8080, 3000, 9000.
> Đảm bảo ít nhất một cổng được mở trong tường lửa.

## Phương án B: Xuất/nhập thông tin xác thực

```bash
# Trên máy cục bộ
zalo-agent login
zalo-agent account export --output ./creds.json

# Chuyển lên server
scp ./creds.json user@server:~/

# Trên server (không cần quét QR)
zalo-agent login --credentials ~/creds.json
```
