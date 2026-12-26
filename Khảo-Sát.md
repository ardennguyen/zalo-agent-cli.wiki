# Khảo Sát (`poll`)

> **Hỏi trước (engine 3.0.0):** `poll lock`. Mỗi lệnh chỉ thực hiện khi có `-y, --yes`; `--dry-run` để xem trước, thiếu cả hai thì không gửi gì và lệnh thoát với mã 2. Xem [Xác nhận trước thao tác phá hủy](Home#xác-nhận-trước-thao-tác-phá-hủy).

| Lệnh | Mô tả |
|------|-------|
| `poll create <groupId> <question> <options...>` | Tạo khảo sát với 2 đến 30 lựa chọn; nhiều hơn bị từ chối (engine 4.3.0). Câu hỏi tối đa 200 ký tự, mỗi lựa chọn tối đa 120 ký tự (engine 4.4.0) |
| `poll info <pollId> [--details]` | Xem chi tiết và kết quả; `--details` nêu tên ai bầu gì (engine 4.3.0). Khảo sát ẩn danh thì không nêu ai |
| `poll vote <pollId> <optionIds...>` | Bỏ phiếu (ID lấy từ `poll info`) |
| `poll unvote <pollId>` | Hủy phiếu bầu |
| `poll add-option <pollId> <options...> [--vote]` | Thêm lựa chọn; phiếu bạn đã bầu được giữ nguyên (engine 3.0.0). `--vote` bầu luôn cho các lựa chọn mới, và với khảo sát chỉ chọn một thì thay phiếu cũ của bạn |
| `poll lock <pollId> [-y\|--dry-run]` | Đóng khảo sát (không nhận thêm phiếu). Hỏi trước |
| `poll share <pollId>` | Chia sẻ khảo sát |

**7 lệnh.** Từ AI agent: MCP tool `zalo_poll`.

## Flag tạo khảo sát

| Flag | Mô tả |
|----|-------|
| `--multi` | Cho phép chọn nhiều đáp án |
| `--add-options` | Thành viên có thể thêm lựa chọn |
| `--anonymous` | Ẩn danh người bỏ phiếu |
| `--hide-preview` | Ẩn kết quả cho đến khi bỏ phiếu |
| `--pin` | Ghim khảo sát lên đầu nhóm (engine 4.3.0). Nếu chỉ việc ghim thất bại thì khảo sát vẫn được tạo và lệnh nói rõ |
| `--expire <minutes>` | Tự đóng sau N phút |

```bash
zalo-agent poll create <groupId> "Ăn trưa ở đâu?" "Phở" "Bún bò" "Cơm tấm" --multi --expire 60
```
