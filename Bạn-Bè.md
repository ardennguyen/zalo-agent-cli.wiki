# Bạn Bè (`friend`)

> **Hỏi trước (engine 3.0.0):** `friend remove`, `block`, `reject` và `undo-request`. Mỗi lệnh chỉ thực hiện khi có `-y, --yes`; `--dry-run` để xem trước, thiếu cả hai thì không gửi gì và lệnh thoát với mã 2. Xem [Xác nhận trước thao tác phá hủy](Home#xác-nhận-trước-thao-tác-phá-hủy).

> **Từ AI agent:** mọi lệnh trên trang này là một action của MCP tool `zalo_friend`, đặt tên theo lệnh con với `_` thay cho `-` (trạng thái kết bạn, lời mời, danh sách bạn bè và biệt danh; từ engine 3.0.0 thêm `online`, `close`, `last_online`, `remove`, `block`, `unblock`, `block_feed`, `find_phones`, `qr`, `common_groups` và `biz`; từ engine 4.3.0 thêm `blocked` và `suggestions`). Xem [MCP Server](MCP-Server-(VN)).

**27 lệnh.**

| Lệnh | Mô tả |
|------|-------|
| `friend list` | Danh sách tất cả bạn bè, tương tác gần nhất trước. Danh sách rỗng in `[]` khi có `--json` |
| `friend search <name>` | Tìm bạn theo tên hiển thị, tên Zalo hoặc biệt danh bạn đã đặt (lấy thread_id). Kết quả khớp qua biệt danh có thêm trường `alias` |
| `friend online` | Danh sách bạn đang online, chuyển sang máy chủ hồ sơ tiếp theo khi gặp lỗi HTTP (engine 3.0.0). Khi Zalo không trả lời, lệnh báo rõ rồi chỉ sang `last-online` và `listen --events online` |
| `friend find <query>` | Tìm theo số điện thoại hoặc ID (không giới hạn trong bạn bè). Số `0` đầu số điện thoại được đổi thành `84` dù phiên dùng ngôn ngữ nào (engine 3.0.0); lần tìm bị từ chối vì giới hạn tìm kiếm của Zalo thì lệnh nói rõ |
| `friend info <userId>` | Xem hồ sơ người dùng, kèm **nhóm chung** (số lượng và tên nhóm, như Zalo hiển thị; bạn bè hay người lạ đều được; bỏ các nhóm trong hội thoại ẩn; engine 3.0.0) |
| `friend add <userId> [-m msg] [--source where] [--group groupId]` | Gửi lời mời kết bạn. `--source` cho biết gặp người đó ở đâu: `chat` (mặc định), `group`, `card`, `phone`, `phonebook`, `username`, `qr` hoặc `suggestion`; `--group` nêu nhóm (engine 4.3.0). Người đã gửi lời mời cho bạn từ trước thì thành bạn bè ngay, và `--json` báo `nowFriends: true` |
| `friend accept <userId>` | Chấp nhận lời mời |
| `friend remove <userId> [-y\|--dry-run]` | Xóa bạn bè. Hỏi trước |
| `friend block <userId> [-y\|--dry-run]` | Chặn người dùng. Hỏi trước |
| `friend unblock <userId>` | Bỏ chặn người dùng |
| `friend blocked [--details]` | Danh sách những người bạn đã chặn; `--details` kèm ảnh đại diện (engine 4.3.0) |
| `friend last-online <userId> [--ask-anyway] [--cached] [--oa]` | Lần cuối một người online, đọc như Zalo (engine 3.0.0, xem bên dưới) |
| `friend find-username <username>` | Tìm theo username Zalo |
| `friend alias <friendId> <alias>` | Đặt biệt danh |
| `friend alias-list [-c count] [-p page]` | Danh sách tất cả biệt danh: đọc hết mọi trang tới cuối danh sách thật, trừ khi `-c` hoặc `-p` chọn một trang (100 mục một trang) |
| `friend alias-remove <friendId>` | Xóa biệt danh |
| `friend reject <userId> [-y\|--dry-run]` | Từ chối lời mời kết bạn. Hỏi trước |
| `friend undo-request <userId> [-y\|--dry-run]` | Hủy lời mời bạn đã gửi. Quá giới hạn rút lời mời của Zalo thì lệnh bảo thử lại sau 24 giờ. Hỏi trước |
| `friend sent-requests` | Danh sách lời mời đã gửi còn chờ; không còn lời mời nào thì in `No sent friend requests` (`{}` khi có `--json`). `--json` cho `source` của từng lời mời: lời mời đến từ đâu (engine 4.3.0) |
| `friend request-status <userId>` | Kiểm tra trạng thái lời mời |
| `friend close` | Danh sách bạn thân. Zalo đã ngừng hỗ trợ (trả về 404), và lệnh báo rõ điều đó |
| `friend recommendations` | Gợi ý kết bạn & lời mời đã nhận, có `source` trong `--json` (engine 4.3.0) |
| `friend find-phones <phones...>` | Tìm người dùng theo số điện thoại, tối đa 30 số mỗi lần (engine 4.4.0) |
| `friend qr <userIds...>` | Ảnh QR (URL) của một hoặc nhiều người (xem Ghi chú) |
| `friend common-groups <friendIds...>` | Các nhóm chung với từng người: số lượng và tên từng nhóm (engine 3.0.0; bỏ các nhóm trong hội thoại ẩn) |
| `friend biz <friendId>` | Thông tin tài khoản doanh nghiệp của một người (ngành, địa chỉ, website, email) |
| `friend block-feed <userId> [--unblock]` | Không cho một người xem bài đăng của **bạn**; `--unblock` cho xem lại. Bài của họ vẫn hiện trong bảng tin của bạn (trước engine 4.3.0 trang này viết ngược lại; bản thân lệnh không đổi) |

## Tên: biệt danh trước (engine 3.0.0)

Mọi đầu ra đều gọi một người bằng **biệt danh mà chủ tài khoản đã đặt cho họ**, như Zalo hiển thị, rồi tới **tên liên hệ** (engine 3.4.2), rồi tên Zalo, rồi tên hiển thị, rồi uid. Điều này áp dụng cho dòng in của `listen`, JSONL và webhook, buffer MCP và mọi phản hồi `zalo_*`, `msg history` / `msg search`, các danh sách `conv`, lệnh `friend` và `group`, mention, tin được trích dẫn (`replyTo`), cảm xúc, trạng thái đang soạn tin và sự kiện nhóm.

- **Tên liên hệ** (engine 3.4.2) là `displayName` của hồ sơ khi nó khác `zaloName`: tên mà tài khoản biết người đó (khi không có biệt danh, thường là tên trong danh bạ điện thoại của chủ tài khoản), cũng là tên Zalo hiển thị cho chủ tài khoản. Danh sách bạn bè và các lần đọc hồ sơ giữ các tên này trong cơ sở dữ liệu của tài khoản (`user_contact_names`), nên tin nhắn từ người bạn đó, mention hay danh sách thành viên đều gọi họ như vậy mà không cần gửi yêu cầu, và tiêu đề 1-1 đã lưu đổi theo khi tên liên hệ đổi. Một `displayName` trùng với biệt danh không bao giờ được coi là tên liên hệ.
- Trường tên sẵn có mang giá trị đó (`senderName`, `dName`, `displayName`, `dpn`, `inviterName`); bên cạnh có thêm **`senderAlias` / `alias`** (biệt danh hoặc `null`) và **`senderZaloName` / `zaloName`** (tên trước biệt danh; với một tin nhắn, đó là tên tin nhắn mang theo).
- **Đổi nghĩa:** trước đây `senderName` là tên mà tin nhắn mang theo. Tên đó giờ là `senderZaloName`; `senderName` là biệt danh trước.
- Hội thoại 1-1 được đặt tiêu đề theo biệt danh khi hiển thị; tiêu đề nhóm thì không bao giờ. Tin đã lưu không bị ghi lại.
- **Biệt danh đổi thì daemon đang chạy biết trong vài giây.** `listen` và `mcp start` đọc danh sách biệt danh lúc khởi động, đọc lại ngay sau thông báo `alias` của Zalo (biệt danh được đặt, đổi hay xóa trên bất kỳ thiết bị nào; `listen` phát sự kiện `alias_change`) và mỗi 30 phút. Daemon giữ bản chụp trong cache cho các lệnh chạy một lần (`msg search`, `conv recent`, mention) và đổi tiêu đề các hội thoại 1-1 có biệt danh thay đổi. Một tin nhắn riêng không còn kéo theo việc đọc lại cả danh sách biệt danh.
- Khi tên của chính tài khoản được đổi trên thiết bị khác, daemon đọc lại tên đó (`profile_change`).

`friend alias` và `friend alias-remove` có hiệu lực ngay trong phản hồi của daemon đang chạy; qua MCP, `zalo_friend` `alias` (để `alias` rỗng là xóa) và `alias_list` cũng vậy.

## Lần cuối online (engine 3.0.0)

`friend last-online` làm theo quy tắc của Zalo:

| Trường hợp | Kết quả |
|------------|---------|
| Bạn đang ẩn trạng thái online của chính mình (`profile set online-status 0`) | Zalo không hiện của ai và không hỏi gì; lệnh này cũng vậy: `hiddenBy: "you"`. `--ask-anyway` vẫn hỏi Zalo |
| Người kia ẩn trạng thái của họ | `hiddenBy: "them"` |
| Một Official Account | Được hỏi theo kiểu OA (hồ sơ được đọc trước; `--oa` bỏ qua bước tra cứu đó) |
| `--cached` | Không gửi gì: trả lời từ thời điểm online cuối mà `listen` hoặc `mcp start` đang chạy giữ lại từ các bản tin trạng thái Zalo đẩy về |

`--json`: `{userId, lastOnline, hiddenBy, …}` (câu trả lời gốc của Zalo nằm trong `data`); `zalo_friend` `last_online` nhận `askAnyway`, `cached` và `isOA` và trả về cùng JSON.

## ID theo từng tài khoản (engine 3.5.0)

Zalo cấp cho cùng một người một user id khác trên mỗi tài khoản, nên lệnh nhận một người hoặc một hội thoại từ chối id tài khoản này chưa từng thấy, sau khi đăng nhập và trước khi gửi gì: thoát mã `1` với `UNKNOWN_TO_ACCOUNT: …` (với `--json`: `{"error", "code": "UNKNOWN_TO_ACCOUNT", "unknownIds"}`), kèm cách tìm người đó trên tài khoản này. "Đã biết" là bạn bè, hội thoại đã lưu, người gửi một tin trong cache, danh bạ hoặc biệt danh, nhóm của tài khoản hoặc thành viên của nhóm đó (mỗi lần đọc nhóm và mỗi sự kiện nhóm đều ghi lại, engine 3.5.1), hoặc id tài khoản này vừa trả về (`friend find`, `friend find-username`, `friend find-phones`, `friend sent-requests`). Vì vậy `friend find 0901234567` rồi `msg send <id vừa in ra> "…"` chạy được. `--allow-unknown` bỏ qua kiểm tra. Áp dụng cho: `friend info`, `add`, `remove`, `block`, `unblock`, `last-online`, `alias`, `alias-remove`, `undo-request`, `request-status`, `qr`, `common-groups`, `biz`, `block-feed` (`accept` và `reject` trả lời lời mời Zalo đã gửi tới nên không kiểm tra).

## Ví Dụ

```bash
# Tìm người theo số điện thoại
zalo-agent friend find 0901234567

# Đặt biệt danh: từ giờ mọi đầu ra đều gọi người đó bằng biệt danh này
zalo-agent friend alias <friendId> "Sếp"

# Xem ai đã gửi lời mời kết bạn
zalo-agent friend recommendations

# Xóa một người bạn (hỏi trước)
zalo-agent friend remove <userId> --dry-run
zalo-agent friend remove <userId> --yes
```

## Ghi chú

- `friend qr` trả QR cho id của chính bạn; với người khác Zalo có thể không trả gì.
- `friend online` và `friend close` phụ thuộc vào endpoint của Zalo có thể trả 404; khi đó cả hai lệnh đều báo rõ.
