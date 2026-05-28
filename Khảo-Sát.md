# Khảo Sát (`poll`)

| Lệnh | Mô tả |
|------|-------|
| `poll create <groupId> <question> <options...>` | Tạo khảo sát |
| `poll info <pollId>` | Xem chi tiết và kết quả |
| `poll vote <pollId> <optionIds...>` | Bỏ phiếu (ID lấy từ `poll info`) |
| `poll unvote <pollId>` | Hủy phiếu bầu |
| `poll add-option <pollId> <options...> [--vote]` | Thêm lựa chọn |
| `poll lock <pollId>` | Đóng khảo sát |
| `poll share <pollId>` | Chia sẻ khảo sát |

## Flag tạo khảo sát

| Flag | Mô tả |
|----|-------|
| `--multi` | Cho phép chọn nhiều đáp án |
| `--add-options` | Thành viên có thể thêm lựa chọn |
| `--anonymous` | Ẩn danh người bỏ phiếu |
| `--hide-preview` | Ẩn kết quả cho đến khi bỏ phiếu |
| `--expire <minutes>` | Tự đóng sau N phút |

```bash
zalo-agent poll create <groupId> "Ăn trưa ở đâu?" "Phở" "Bún bò" "Cơm tấm" --multi --expire 60
```
