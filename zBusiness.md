# zBusiness (`catalog`)

> Yêu cầu tài khoản có gói **zBusiness Pro** (hồ sơ kinh doanh, nhãn Business, danh mục sản phẩm, trang giới thiệu).

> [!NOTE]
> Số danh mục bị Zalo giới hạn. Nếu `catalog create` báo `Lỗi không xác định`, nhiều khả năng bạn đã chạm trần — chạy `catalog list` và xóa bớt danh mục không dùng.

## Danh Mục Sản Phẩm

| Lệnh | Mô tả |
|------|-------|
| `catalog list [-l limit] [-p page]` | Danh sách danh mục |
| `catalog create <name>` | Tạo danh mục |
| `catalog rename <catalogId> <name>` | Đổi tên danh mục |
| `catalog delete <catalogId>` | Xóa danh mục |

## Sản Phẩm

| Lệnh | Mô tả |
|------|-------|
| `catalog products <catalogId> [-l limit] [-p page]` | Danh sách sản phẩm |
| `catalog add-product <catalogId> <name> <price> <desc> [--photos urls...]` | Thêm sản phẩm |
| `catalog update-product <catalogId> <productId> <name> <price> <desc> [--photos urls...]` | Cập nhật sản phẩm |
| `catalog delete-product <catalogId> <productIds...>` | Xóa sản phẩm |
| `catalog upload-photo <filePath>` | Tải ảnh lên (trả về URL) |

```bash
# Tải ảnh trước, sau đó tạo sản phẩm
zalo-agent catalog upload-photo product.jpg --json
# dùng URL trả về với --photos
zalo-agent catalog add-product <catalogId> "Lọc dầu" "50000" "Lọc dầu chính hãng" --photos <url>
```

## Bật/tắt tính năng

| Lệnh | Mô tả |
|------|-------|
| `catalog register <on\|off>` | Bật hoặc tắt tính năng danh mục Zalo Shop cho tài khoản này |
