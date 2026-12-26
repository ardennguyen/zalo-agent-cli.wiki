# Nhóm (`group`)

> **Hỏi trước (engine 3.0.0):** `group leave`, `remove-member`, `remove-admin`, `transfer-owner`, `block-member`, `disable-link`, `disperse`, `note-remove` (engine 4.3.0) và `group settings --no-join-appr`. Mỗi lệnh chỉ thực hiện khi có `-y, --yes`; `--dry-run` để xem trước, thiếu cả hai thì không gửi gì và lệnh thoát với mã 2. Xem [Xác nhận trước thao tác phá hủy](Home#xác-nhận-trước-thao-tác-phá-hủy).

> **Từ AI agent:** mọi lệnh trên trang này là một action của MCP tool `zalo_group`, đặt tên theo lệnh con với `_` thay cho `-` (từ engine 3.0.0 là toàn bộ nhóm lệnh `group`: quản trị viên, trưởng nhóm, thành viên bị chặn, cài đặt, yêu cầu tham gia, link mời và lời mời, `disperse`, `avatar`, `members_info`); `zalo_get_group_members` liệt kê thành viên, `zalo_note` / `zalo_poll` lo ghi chú và bình chọn. Xem [MCP Server](MCP-Server-(VN)).

| Lệnh | Mô tả |
|------|-------|
| `group list [-q text]` | Danh sách tất cả nhóm; `-q/--query` lọc theo tên (không phân biệt hoa/thường và dấu) |
| `group create <name> <memberIds...>` | Tạo nhóm. Tên rỗng bị từ chối (`A group name must not be empty`), và id của chính bạn được bỏ ra khỏi danh sách thành viên. Ai không thêm được thì lệnh nêu tên kèm lý do (engine 4.3.0) |
| `group history <groupId> [-n count]` | Tin nhắn gần đây, mới nhất trước — chỉ các tin kể từ lần đăng nhập này (xem bên dưới) |
| `group info <groupId>` | Thông tin chi tiết nhóm. Nhóm mà Zalo trả lời là đã giải tán được ghi nhận là đã rời (xem bên dưới) |
| `group members <groupId> [--details]` | Danh sách thành viên, kèm biệt danh bạn đặt bên cạnh mỗi uid (engine 3.0.0). `--details` thêm tên, ảnh đại diện và vai trò của từng người: `owner`, `admin` hoặc `member` (engine 4.3.0). Nhóm đã giải tán được ghi nhận là đã rời |
| `group members-info <userIds...>` | Thông tin chi tiết thành viên |
| `group add-member <groupId> <userIds...>` | Thêm thành viên, tối đa 50 người mỗi lần (engine 4.4.0). Ai không thêm được thì lệnh nêu tên kèm lý do (engine 4.3.0) |
| `group remove-member <groupId> <userIds...> [-y\|--dry-run]` | Xóa thành viên. Hỏi trước |
| `group rename <groupId> <name>` | Đổi tên nhóm. Tên rỗng bị từ chối |
| `group avatar <groupId> <imagePath>` | Đổi ảnh đại diện nhóm |
| `group add-admin <groupId> <userIds...>` | Thêm quản trị viên |
| `group remove-admin <groupId> <userIds...> [-y\|--dry-run]` | Xóa quyền quản trị viên. Hỏi trước |
| `group transfer-owner <groupId> <userId> [-y\|--dry-run]` | Chuyển quyền trưởng nhóm. Hỏi trước |
| `group block-member <groupId> <userIds...> [-y\|--dry-run]` | Chặn thành viên. Hỏi trước |
| `group unblock-member <groupId> <userIds...>` | Bỏ chặn thành viên |
| `group blocked <groupId> [-c count] [-p page]` | Danh sách bị chặn: mọi trang, trừ khi `-c` hoặc `-p` chọn một trang |
| `group settings <groupId> [flags] [-y\|--dry-run]` | Thay đổi những cài đặt bạn chỉ định; các cài đặt khác giữ nguyên. Tắt duyệt thành viên (`--no-join-appr`) thì hỏi trước |
| `group pending <groupId>` | Danh sách chờ duyệt (quản trị viên) |
| `group approve <groupId> <userIds...>` | Duyệt yêu cầu tham gia (quản trị viên) |
| `group reject-member <groupId> <userIds...>` | Từ chối yêu cầu tham gia (quản trị viên) |
| `group enable-link <groupId>` | Bật link mời |
| `group disable-link <groupId> [-y\|--dry-run]` | Tắt link mời. Hỏi trước |
| `group link-info <groupId>` | Xem thông tin link mời |
| `group note-create <groupId> <title> [--pin]` | Tạo ghi chú nhóm |
| `group note-edit <groupId> <noteId> <title> [--pin]` | Sửa ghi chú nhóm |
| `group note-remove <groupId> <noteId> [-y\|--dry-run]` | Xóa ghi chú với mọi người trong nhóm. Hỏi trước (engine 4.3.0) |
| `group pin-item <groupId> <itemId> [-k note\|poll\|reminder]` | Ghim một ghi chú (mặc định), khảo sát hoặc nhắc hẹn lên đầu nhóm; tin nhắn thì dùng [`msg pin`](Tin-Nhắn#ghim-tin-nhắn) (engine 4.3.0) |
| `group unpin-item <groupId> <itemId> [-k note\|poll\|reminder]` | Bỏ ghim mục đó (engine 4.3.0) |
| `group invite-boxes [-p n]` | Danh sách lời mời đã nhận: mọi trang trừ khi `-p` chọn một trang (engine 4.3.0) |
| `group join-invite <groupId>` | Chấp nhận lời mời vào nhóm. Cho biết đã vào nhóm hay còn chờ quản trị viên duyệt; `--json`: `{groupId, status}` với `joined` hoặc `waiting_approval` (engine 4.4.0) |
| `group delete-invite <groupIds...> [--block]` | Xóa lời mời |
| `group invite-to <userId> <groupIds...>` | Mời một người vào nhóm, tối đa 10 nhóm mỗi lần (engine 4.4.0) |
| `group upgrade-community <groupId>` | Nâng cấp lên cộng đồng |
| `group leave <groupId> [-s] [--new-owner <userId>\|--random-owner] [-y\|--dry-run]` | Rời nhóm: chỉ mình bạn rời (`disperse` mới xóa nhóm với mọi người). `-s/--silent` rời mà thành viên thường không thấy thông báo; trưởng nhóm vẫn thấy. **Nếu bạn là trưởng nhóm và nhóm còn người khác, hãy chọn trưởng nhóm mới**, như Zalo yêu cầu (engine 3.0.0): `--new-owner <userId>` chuyển quyền cho thành viên đó trước rồi mới rời; `--random-owner` rời và để Zalo chọn ngẫu nhiên. Thiếu cả hai thì không gửi gì. Hỏi trước. Thành công thì lịch sử cục bộ của nhóm bị xóa (xem bên dưới) |
| `group join <link>` | Tham gia qua link |
| `group disperse <groupId> [-y\|--dry-run]` | Giải tán nhóm: nhóm bị xóa với **mọi thành viên** (không thể hoàn tác!). **Chỉ trưởng nhóm** (engine 3.0.0: người khác bị từ chối trước khi gửi gì). Hỏi trước, kèm số thành viên khác cũng mất nhóm. Thành công thì lịch sử cục bộ của nhóm bị xóa (xem bên dưới) |
| `group link-preview <link> [-p, --member-page n]` | Thông tin nhóm từ link mời, trước khi vào, kèm mọi trang thành viên trừ khi `-p` chọn một trang (không tham gia; `link-info` là link của nhóm của bạn) |
| `group invite-info <groupId> [--member-page n] [--member-count n]` | Một lời mời đang chờ: nhóm, người mời, thời hạn (xem `invite-boxes`); mọi trang thành viên trừ khi `--member-page` chọn một trang |

**38 lệnh.** Việc tra cứu thành viên và nhóm được chia theo lô, nên danh sách id dài không còn có nguy cơ tạo request quá dài; ảnh đại diện lấy ở cỡ 160 px, đúng cỡ Zalo yêu cầu (engine 3.0.0).

## Rời nhóm thì lịch sử cục bộ bị xóa (engine 3.0.0)

Khi tài khoản **rời** một nhóm, bị **mời ra** hoặc bị **chặn** khỏi nhóm, hay nhóm bị **giải tán**, lịch sử cục bộ của nhóm bị xóa ngay, như Zalo vẫn làm: tin nhắn (cùng mục tìm kiếm và bản ghi toàn vẹn của chúng; các trang đã xóa được ghi đè bằng số 0), cảm xúc, tin ghim và ghi chú, nhắc hẹn, chỉ mục cloud, trạng thái hội thoại và media đã tải về: cả thư mục `media/<threadId>/`, kể cả ảnh thu nhỏ và tệp đính kèm thứ hai trở đi của một tin (engine 3.17.0; trong thư mục gốc dùng chung `--media-dir` / `media.downloadDir` chỉ các tệp được niêm phong cho tài khoản này), trừ tệp mà một hội thoại khác dùng tới. Link media và link xuất dữ liệu trỏ vào nhóm bị thu hồi. **Thay đổi không tương thích:** bản 2.x giữ lại lịch sử của nhóm đã rời và chỉ đánh dấu.

- **Một dấu xóa (delete marker) được giữ lại**, nên việc khôi phục từ điện thoại (`sync`), `msg history`, phần lấy bù lúc offline hay việc kéo từ cloud không bao giờ đưa các tin cũ trở lại.
- **`group leave` và `group disperse` xử lý bản cục bộ ngay khi Zalo báo thành công, không cần listener đang chạy.** Hai lệnh vẫn hỏi trước (`--yes`); phản hồi `--json` thêm `localHistory: {mode, leftAt, purged}` (`purged` là `null` khi giữ lại; có `error` khi máy này không có cache cho tài khoản).
- **Việc bị mời ra, bị chặn hay nhóm giải tán đều được nhận biết** bởi `listen` / `mcp start` đang chạy, và bởi `group info`, `group members` và bước lấy nhóm của `sync`: nhóm mà Zalo liệt kê là đã bị xóa, hoặc trả lời là không còn tồn tại hay không phải thành viên khi được hỏi riêng, được ghi nhận là đã rời.
- **Tùy chọn "Chặn thêm lại vào nhóm" của điện thoại không có ở đây.** Zalo chỉ cho rời nhóm với tùy chọn rời trong im lặng, `group leave` và `zalo_group` `leave` cũng vậy. Nếu bạn đã rời bằng tùy chọn đó trên điện thoại, thành viên chỉ có thể đưa bạn vào lại qua link mời của nhóm; lần tham gia đó được nhận biết như mọi lần khác và lịch sử nhóm bắt đầu lại từ lúc tham gia.
- Mỗi lần rời là một sự kiện **`group_gone`** (`reason`: `leave`, `removed`, `blocked` hoặc `disbanded`; `leftAt`; `mode`; số lượng đã xóa, chỉ có id) gửi tới đầu ra của `listen`, JSONL và webhook, cũng như webhook và buffer trực tiếp của MCP. Sự kiện này thay cho `thread_gone` của bản 2.x. Xem [Lắng nghe](Lắng-Nghe).
- Trong lúc nhóm ở trạng thái đã rời, các sự kiện nhóm đến sau bị bỏ qua cho tới khi có một sự kiện tham gia nêu tên tài khoản (quy tắc của Zalo), nên một thông báo đến muộn hay được phát lại không thể đưa nhóm trở lại. Gửi tin vào nhóm đó bị từ chối kèm lý do (xem [Tin nhắn](Tin-Nhắn)).

**`groups.onLeave: "keep"`** thì giữ lại lịch sử: nhóm vẫn đọc được và được liệt kê kèm đánh dấu (`gone: true`, `leftAt`, `goneReason`) trong `conv recent` (`[gone: <lý do>]`), `zalo_list_conversations`, `zalo_list_threads` và `zalo_search_threads`, và gửi tin vào đó bị từ chối. Đặt trong `storage.json` (`groups.onLeave`, hoặc `accounts.<ownId>.groups.onLeave` cho một tài khoản), trong `ZALO_GROUPS_ON_LEAVE` (hoặc `ZALO_GROUPS_ON_LEAVE_<ownId>`), hoặc trong chính sách lúc chạy (có hiệu lực ngay; tenant < user < account; được đọc ở mỗi lần rời, xem [Chính sách & Hạn mức](Chính-Sách-&-Hạn-Mức)). Mặc định là `purge`. Chuyển từ keep sang purge thì các nhóm đã giữ bị xóa ở lần kiểm tra hạn mức/lưu giữ kế tiếp (hoặc khi chạy `fleet purge`); chuyển từ purge sang keep chỉ ảnh hưởng các lần rời về sau: lịch sử đã xóa không bao giờ quay lại.

```bash
zalo-agent group leave <groupId> --dry-run        # xem điều gì sẽ xảy ra, không gửi gì
zalo-agent --json group leave <groupId> --yes     # rời nhóm; localHistory cho biết những gì đã bị xóa trên máy này
```

## Lịch sử nhóm

`group history <groupId>` đọc kho tin nhắn đám mây của Zalo, giống Zalo khi mở một nhóm, và in các tin mới nhất trước (mọi tin kho trả về; `-n` giới hạn số tin; engine 3.0.0). **Lệnh chỉ lấy được tới lần đăng nhập này**: Zalo giữ lại mọi tin cũ hơn, và khi đó output sẽ nói rõ — `filtered: true` và `hasMore: false` trong `--json`. Phần bị giữ lại không thể lấy bằng lệnh này: [`zalo-agent sync`](Bộ-Nhớ-Đệm-&-Đồng-Bộ) khôi phục lịch sử cũ hơn từ điện thoại, rồi `msg history <groupId> -t 1` đọc nó từ cache. Bản thân `group history` không đọc cũng không ghi gì vào cache cục bộ. Mỗi tin ghi tên người gửi theo biệt danh trước (engine 3.0.0).

## Flag cài đặt

Mỗi flag đều có dạng `--no-` để tắt cài đặt đó.

| Flag | Khi bật |
|------|---------|
| `--block-name` | Thành viên không được đổi tên hay ảnh đại diện nhóm |
| `--sign-admin` | Làm nổi bật tin nhắn của quản trị viên |
| `--msg-history` | Thành viên mới được đọc lịch sử tin nhắn |
| `--join-appr` | Tham gia nhóm cần được duyệt |
| `--lock-post` | Thành viên không được tạo ghi chú hay nhắc hẹn |
| `--lock-poll` | Thành viên không được tạo bình chọn |
| `--lock-msg` | Thành viên không được gửi tin nhắn |
| `--lock-view-member` | Ẩn danh sách thành viên đầy đủ (chỉ cho cộng đồng) |
| `--topic-only` | Chỉ trưởng nhóm và quản trị viên được ghim tin nhắn, ghi chú và bình chọn |

**Chỉ những flag bạn truyền vào mới thay đổi.** `group settings` đọc cài đặt hiện tại của nhóm trước, rồi gửi lại mọi thứ bạn không nhắc tới đúng như Zalo báo cáo, kể cả các trường cấm media riêng của Zalo. Flag nào đã ở đúng giá trị yêu cầu thì chỉ được báo lại chứ không gửi, và nếu không có gì thay đổi thì lệnh không gửi request nào. Lệnh từ chối, không gửi gì, khi không có flag nào hoặc khi không đọc được cài đặt hiện tại.

Sau khi thay đổi, lệnh **đọc lại nhóm** và báo đúng những gì Zalo đang lưu. Cài đặt nào Zalo tự đổi theo sẽ được liệt kê là tác dụng phụ (bật duyệt thành viên thì `addMemberOnly` cũng được bật, còn tắt thì cả hai cùng tắt), và thay đổi nào đã yêu cầu mà không có hiệu lực thì được cảnh báo và thoát với mã 1, khi đó `--json` bắt đầu bằng `error`. `--json` trả về `changed`, `unchanged`, `sideEffects` và `notApplied`.

```bash
# Bật hai cài đặt này; mọi cài đặt khác giữ nguyên
zalo-agent group settings <groupId> --join-appr --sign-admin
```

## ID theo từng tài khoản (engine 3.5.1)

Mọi lệnh `group` nhận một nhóm hoặc một người đều từ chối id tài khoản này chưa từng thấy (`UNKNOWN_TO_ACCOUNT`, thoát mã `1`; `--allow-unknown` bỏ qua), như `msg send` ([[Tin Nhắn|Tin-Nhắn]]). Thành viên một nhóm của tài khoản được coi là đã biết dù chưa từng nhắn: mỗi lần đọc nhóm (`group members`, `group info`, `group list`, `conv recent`, một lần sync) và mỗi sự kiện nhóm đều ghi lại những thành viên nó nhắc tới. Với thành viên mà lệnh nhắc tới (`remove-member`, `add-admin`, `remove-admin`, `transfer-owner`, `block-member`, `leave --new-owner`), danh sách thành viên của chính nhóm đó được đọc khi không khớp; Zalo trả về ít thành viên hơn số đếm của chính nó thì không từ chối gì. Với `unblock-member`, `approve` và `reject-member` chỉ kiểm tra nhóm; id của lời mời hay link (`join`, `join-invite`, `invite-info`, `delete-invite`, `link-preview`) không bị kiểm tra.

## Ghi chú

- **Các phiên bản trước 2.0.0** gửi mọi toggle `group settings` bạn bỏ qua là **tắt**, kèm một danh sách chặn rỗng. Với phiên bản đó (`zalo-agent --version`), hãy đọc trạng thái hiện tại bằng `group info <groupId>` trước rồi truyền mọi cài đặt muốn giữ, hoặc nâng cấp.
