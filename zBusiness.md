# zBusiness (`catalog`)

> Cần bật Zalo Shop cho tài khoản (`catalog register on`). Khi đó tài khoản chưa có gói zBusiness có danh mục mặc định cho sản phẩm; gói **zBusiness** (kể cả zBusiness Basic) quy định được tạo bao nhiêu danh mục và sản phẩm, và có thêm hồ sơ kinh doanh, nhãn Business và trang giới thiệu. `account status` cho biết gói và các giới hạn.

**11 lệnh.** `catalog delete` và `delete-product` hỏi trước (`--yes`, `--dry-run`). Từ AI agent: MCP tool `zalo_catalog` (engine 3.0.0). `account status` cho biết gói zBusiness của tài khoản và các giới hạn của gói.

> [!NOTE]
> Số danh mục bị Zalo giới hạn. Nếu `catalog create` báo `Lỗi không xác định`, nhiều khả năng bạn đã chạm trần — chạy `catalog list` và xóa bớt danh mục không dùng.

## Danh Mục Sản Phẩm

| Lệnh | Mô tả |
|------|-------|
| `catalog list [-l limit] [-p page]` | Danh sách danh mục: mọi trang trừ khi `-l` hoặc `-p` chọn một trang |
| `catalog create <name>` | Tạo danh mục; tên tối đa 36 ký tự (engine 4.4.0) |
| `catalog rename <catalogId> <name>` | Đổi tên danh mục; ảnh bìa giữ nguyên (engine 4.3.0) |
| `catalog delete <catalogId> [-y, --yes] [--dry-run]` | Xóa danh mục; chỉ thực hiện khi có `--yes` ([xác nhận trước thao tác phá hủy](Home#xác-nhận-trước-thao-tác-phá-hủy), engine 3.0.0) |

## Sản Phẩm

| Lệnh | Mô tả |
|------|-------|
| `catalog products <catalogId> [-l limit] [-p page]` | Danh sách sản phẩm: mọi trang trừ khi `-l` hoặc `-p` chọn một trang |
| `catalog product <productId>` | Xem một sản phẩm (engine 3.0.0) |
| `catalog add-product <catalogId> <name> <price> <desc> [--photos urls...]` | Thêm sản phẩm (tối đa 5 ảnh; nhiều hơn bị từ chối trước khi tải lên, engine 3.0.0). Tên tối đa 120 ký tự, giá tối đa 12 chữ số, mô tả tối đa 3.000 ký tự (engine 4.4.0) |
| `catalog update-product <catalogId> <productId> [name] [price] [desc] [--name text] [--price text] [--description text] [--photos urls...\|--no-photos]` | Chỉ đổi phần bạn truyền vào, bằng tham số hoặc flag; sản phẩm được đọc trước và phần còn lại giữ nguyên, kể cả ảnh (engine 4.3.0). `--photos` đặt lại ảnh (tối đa 5), `--no-photos` bỏ hết ảnh |
| `catalog delete-product <catalogId> <productIds...> [-y, --yes] [--dry-run]` | Xóa sản phẩm; chỉ thực hiện khi có `--yes` (engine 3.0.0) |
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

`catalog list` hoặc `catalog products` trả rỗng thì cho danh sách rỗng khi có `--json` (engine 3.0.0). Danh mục bị đổi trên thiết bị khác tới `listen --events catalog` dưới dạng `catalog_changed`.
