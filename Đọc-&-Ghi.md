# Đọc & Ghi (`read`, `write`)

Zalo có nhiều lời gọi chưa có lệnh riêng ở đây: danh mục sticker và GIF, hạng của một hồ sơ, danh sách chặn, ghim, trả lời nhắc hẹn, thu hồi nhiều tin cùng lúc, và nhiều thứ khác. `read` và `write` (engine 3.0.0) gọi được tới chúng, mỗi lời gọi được dựng đúng như Zalo yêu cầu. Cả hai chỉ dùng HTTP: không cần socket, nên chạy được song song với `listen` hoặc `mcp start` đang chạy.

| Lệnh | Mô tả |
|------|-------|
| `read list [-v, --verified]` | Liệt kê 48 read, tham số của từng cái (`[x]` là tùy chọn) và việc nó đã được đánh dấu đã kiểm chứng chưa (`✓`; `-v` chỉ liệt kê những cái đó). Đọc một bảng cục bộ: không cần đăng nhập |
| `read run <name> [--args <json>] [-a, --arg <key=value>…] [--include-hidden] [--pin-stdin]` | Hỏi Zalo một read và in câu trả lời dạng JSON. **Không thay đổi gì trên tài khoản**. Read nêu tên một hội thoại ẩn bị từ chối (thoát mã 2) trừ khi có `--include-hidden` và mã PIN. Read theo trang (`blocklist`, `aliases`, `important-messages`; từ engine 4.3.0 có thêm `group-media`, `mydocs-media` và `emoji-status-friends`) được đọc tới hết, trừ khi tham số chọn một trang (engine 3.0.0) |
| `write list [-r, --risk private\|visible\|destructive]` | Liệt kê 28 write, mỗi cái chạm tới gì và cần tham số gì. Đọc một bảng cục bộ: không cần đăng nhập |
| `write run <name> [--args <json>] [-a, --arg <key=value>…] [--dry-run] [-y, --yes]` | Xem hoặc gửi một write. `--dry-run` in yêu cầu và không gửi gì; **lời gọi thật cần `--yes`** |

## Read

```bash
zalo-agent read list                                     # có những gì, mỗi cái cần gì, cái nào đã được kiểm chứng
zalo-agent read run gif-search --arg keyword=cat         # danh mục và tìm sticker/GIF, danh sách chặn, biệt danh, trạng thái…
zalo-agent read run profile-rank --args '{"id":"<userId>"}'
zalo-agent read run account-status                       # cùng báo cáo với `account status --json`
```

Có 48 read, trong đó có danh mục sticker và GIF, tìm GIF, hạng và các trường phụ của hồ sơ, danh sách chặn, danh sách biệt danh, lịch sử tìm kiếm mà Zalo giữ, trạng thái đã nhận và đã xem, hạn mức nhóm và vai trò của tài khoản trong nhóm, trạng thái emoji của bạn bè, danh sách ghim của nhóm và cài đặt phía máy chủ. `read list` là nguồn chính xác cho tham số của từng read.

Mới ở engine 4.3.0:

- `group-media` và `mydocs-media`: kho ảnh, file và link mà Zalo giữ cho một nhóm hoặc cho My Documents, mới nhất trước (`kind`: `media`, `file` hoặc `link`), kể cả từ trước lần đăng nhập này; `group-media-recent` và `mydocs-media-recent`: các mục mới nhất thuộc mọi loại trong một lần trả lời.
- `sticker-categories`, `sticker-effect` và `sticker-ai`: các bộ sticker tài khoản dùng được, một hiệu ứng sticker, và sticker AI của tài khoản.

**Cả bảy read này chưa được thấy trả lời trên tài khoản thật**, và `emoji-status-friends` ở dạng mới, đọc hết mọi trang, cũng vậy. `read list` đánh dấu chúng bằng `?`. Với ảnh và file đã có trong cache, [`msg search --type media`](Tin-Nhắn#tìm-trong-cache-msg-search) không cần gọi Zalo.

- Tham số truyền dưới dạng một object JSON (`--args`) và/hoặc nhiều lần `--arg key=value`, mỗi cái được hiểu theo kiểu mà read khai báo. Id Zalo luôn là chuỗi (19 chữ số là nhiều hơn mức một số giữ được chính xác).
- Read không tồn tại, tham số lạ hoặc sai dạng, hay thiếu tham số bắt buộc đều bị từ chối trước khi liên hệ Zalo (thoát mã 1).
- `voice-transcript` là read cục bộ: nó đọc văn bản mà daemon đang chạy đã lưu cho mỗi tin nhắn thoại Zalo chuyển thành chữ (nhờ chuyển bằng `write run voice-to-text`).

## Write

```bash
zalo-agent write list                                    # mỗi cái chạm tới gì: private, visible hay destructive
zalo-agent write run topic-remove --args '{"groupId":"<groupId>","topicId":"<topicId>"}' --dry-run   # xem yêu cầu, không gửi gì
zalo-agent write run topic-response --arg groupId=<groupId> --arg eventId=<eventId> --arg type=accept --yes   # một lời gọi thật
```

**Mọi write đều thay đổi gì đó trên tài khoản.** `write list` cho biết mỗi cái chạm tới gì: `private` (dữ liệu riêng của tài khoản này), `visible` (người khác nhìn thấy) hay `destructive` (xóa một thứ không lấy lại được từ đây).

- Trong đó có: thu hồi nhiều tin của bạn cùng lúc, ghi chú và nhắc hẹn nhóm có quy tắc lặp lại, trả lời nhắc hẹn, ghim và thứ tự ghim (nhóm và 1-1), xóa topic, các lời gọi nhãn chi tiết, gửi GIF theo tham chiếu, nhờ chuyển tin nhắn thoại thành chữ, dọn danh sách gợi ý kết bạn, xóa một tài khoản khỏi nhiều nhóm, và lịch sử tìm kiếm.
- Hãy chạy `--dry-run` trước: nó in phương thức, host, đường dẫn và nội dung sẽ được gửi. Thiếu cả `--yes` lẫn `--dry-run` thì không gửi gì và lệnh thoát mã 2, như mọi lệnh được bảo vệ khác (engine 3.0.0; trước đây là mã 1). Tham số được kiểm tra trước, nên gõ sai sẽ được báo đúng là gõ sai.
- Tham số kiểu enum nhận tên hoặc số (`write list` cho thấy cả hai). Hãy thử lời gọi thật đầu tiên trên thứ có thể bỏ đi.

## Từ một AI agent

MCP tool `zalo_read` và `zalo_write` chạy đúng các read và write này; bỏ trống `name` để liệt kê. `zalo_write` cần `confirm: true` cho một lời gọi thật (vẫn được bảo vệ kể cả khi `confirmMode` là `off`, và kiểm tra tham số trước khi hỏi), và `dryRun: true` trả về yêu cầu mà không gửi gì. Xem [MCP Server](MCP-Server-(VN)).

## Xem thêm

- [Tài khoản](Tài-Khoản) — `account status`, cũng chính là read `account-status`
- [MCP Server](MCP-Server-(VN)) — `zalo_read`, `zalo_write`

## Giới hạn đã biết

- `blocksharing-update` cần zBusiness Max: tài khoản cá nhân nhận lỗi 829. `write list` đánh dấu là chưa được kiểm chứng.
- `sticker-sets-update` (engine 4.3.0: thêm, bỏ hoặc xếp lại các bộ sticker của tài khoản) chưa từng chạy trên tài khoản thật và cũng được đánh dấu như vậy. Nó thay toàn bộ danh sách: hãy đọc trước bằng `read run sticker-personalized`, rồi gửi mọi bộ bạn muốn giữ kèm `version` của câu trả lời đó.
