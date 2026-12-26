# Bộ Nhớ Đệm & Đồng Bộ

`zalo-agent` giữ một bộ nhớ đệm (cache) tin nhắn riêng cho từng tài khoản. Nhờ đó `msg history` trả về được nhiều hơn khoảng 20 tin gần nhất mà API Zalo đưa ra, và `zalo-agent sync` đổ vào đó lịch sử đang nằm trên điện thoại của bạn. Từ engine 3.0.0, cache, media của nó và hàng đợi webhook đều **được mã hóa khi lưu trên đĩa**: hãy đọc chúng qua CLI và các MCP tool, đừng mở trực tiếp các file.

> [!IMPORTANT]
> **Nâng cấp từ 2.x:** dừng mọi tiến trình 2.x đang dùng cùng thư mục và **sao lưu `~/.zalo-agent-cli` trước**. Lệnh 3.0 đầu tiên mở cache sẽ mã hóa tại chỗ file `zalo.db` dạng plaintext của 2.x, một lần duy nhất, và không có đường quay lại (2.x không đọc được kết quả). Xem [Bảo mật](Bảo-Mật).

## Vị trí lưu trữ

```
~/.zalo-agent-cli/accounts/<ownId>/
├── zalo.db            # SQLCipher v4 (AES-256, HMAC cho từng trang), chế độ WAL — tin nhắn, hội thoại, danh bạ, sổ sách đồng bộ
├── keyring.json       # Các khóa của tài khoản, được key provider của máy bọc lại — thiếu nó thì không mở được gì ở đây
├── webhook-outbox.db  # Sự kiện webhook đang chờ gửi và đã gửi hỏng, mã hóa như zalo.db
├── media/<threadId>/  # Media đã tải, mỗi file được niêm phong (AES-256-GCM theo từng file); _conversations.json cũng được niêm phong
├── sync/              # Các phiên điện thoại của lần khôi phục (được niêm phong); zproto-cache/ cũ (tài nguyên nay nằm ở <config dir>/sync-assets/)
└── daemon.lock        # Được giữ khi daemon `listen` hoặc `mcp start` đang chạy (kể cả lúc tạm ngắt socket)
```

- **`zalo.db` là SQLCipher v4**, khóa lấy từ khóa dữ liệu của tài khoản, và các dòng đã xóa bị ghi đè (`secure_delete`). `sqlite3`, DB Browser for SQLite, `better-sqlite3` và mọi bot từng mở file trực tiếp giờ sẽ nhận lỗi `file is not a database`. Hãy dùng các MCP tool (`zalo_get_history`, `zalo_search_messages`), `msg history` / `msg search --json`, hoặc [các lệnh `db`](Cơ-Sở-Dữ-Liệu) (`db query` để chạy SQL chỉ đọc, `db backup`, `db export`, `db verify`). Bản `zalo.db` chép đi chỉ mở được khi có `keyring.json` của nó và cùng key provider, nên chép file hay `sqlite3 .backup` không phải là sao lưu: hãy dùng `db backup`.
- **Mỗi dòng tin nhắn có một MAC** (HMAC do trigger SQL duy trì, với khóa không bao giờ được xuất ra): dòng nào bị thêm hoặc sửa bên ngoài ứng dụng sẽ không qua được bước kiểm tra, và trích dẫn, chuyển tiếp, xóa, thu hồi, thả cảm xúc, ghim cùng `msg media` đều từ chối dòng đó. `db verify` kiểm tra mọi dòng.
- **File media được niêm phong** (AES-256-GCM theo từng khối, với khóa riêng cho mỗi file được bọc bằng khóa media của tài khoản); tên file không đổi. Trình xem ảnh của hệ điều hành và script không mở được chúng nữa: hãy dùng [`msg media <msgId>`](#media-trong-cache-msg-media-engine-300) hoặc `zalo_view_media`.

> [!NOTE]
> **Một thư mục media duy nhất, dùng chung cho mọi trình tải.** `listen`, `msg`, `sync-media` và tool `zalo_view_media` của [MCP server](MCP-Server-(VN)) đều đi qua cùng một đường code và lưu vào cây thư mục theo tài khoản ở trên, chia theo `threadId`. `--media-dir` / `ZALO_MEDIA_DIR` và `media.downloadDir` trong `mcp-config.json` ghi đè vị trí này — file ở đó cũng được niêm phong bằng khóa của tài khoản, không đọc được nữa sau khi tài khoản bị xóa, và **không** bị `logout --purge` hay `account remove` xóa.

Các bảng trong `zalo.db`:

| Bảng | Nội dung |
|------|----------|
| `messages` | `msgId`, `threadId`, `senderId`, `senderName`, `text`, `timestamp`, `type`, `raw_data`, `has_attachment`, `msgStatus`, và vị trí file media đã niêm phong (nội bộ: kết quả trả về ghi `mediaCached: true` thay cho đường dẫn) |
| `message_macs` | Một MAC cho mỗi tin nhắn (`msgId`, `mac`) — bằng chứng chống sửa đổi ở trên |
| `messages_fts` | Chỉ mục tìm kiếm không phân biệt dấu mà `msg search` dùng |
| `threads` | `threadId`, `type`, `name`, `lastUpdate`, `sync_timestamp`; với nhóm đã rời thì có thêm `leftAt`, `goneReason` và dấu xóa `deleteMarkerAt` |
| `contacts` | `userId`, `name`, `phone` |
| `user_aliases` | Biệt danh bạn đặt cho từng người (`userId`, `alias`), được daemon đang chạy cập nhật liên tục, và các lệnh chạy một lần dùng nó để gọi tên theo biệt danh trước |
| `user_contact_names` | Tên Zalo hiển thị cho bạn về từng người khi nó khác tên Zalo của họ (`userId`, tên liên hệ), lấy từ danh sách bạn bè và các lần đọc hồ sơ, dùng sau biệt danh (engine 3.4.2) |
| `last_online` | Thời điểm online gần nhất mà daemon đang chạy nghe được, cho `friend last-online --cached` |
| `conv_state` | Theo từng hội thoại: dấu ghim, dấu chưa đọc, chính tài khoản đã đọc tới đâu trên Zalo, và từ engine 4.3.0 có lưu trữ không, tắt thông báo đến khi nào, thời gian tự động xóa (ba cột này tự được thêm vào) |
| `receipts` | Mỗi người đã xem và đã nhận từng hội thoại tới đâu (engine 4.3.0) |
| `sync_state` | Sổ sách dạng key/value: `lastConnectedAt`, `lastDisconnectedAt`, `lastFullSyncAt`, con trỏ hàng đợi, mốc lưu giữ, … |
| `sync_gaps` | Các khoảng thời gian có thể đã bỏ sót tin nhắn (`fromTs`, `toTs`, `reason`, `status`) |
| `sync_ranges` | Những gì bản khôi phục từ điện thoại đã hoàn tất cho từng hội thoại, để lần chạy bị dừng có thể làm tiếp |

`reactions`, `board_items`, `reminders` và `cloud_items` chứa cảm xúc, ghi chú/tin ghim/bình chọn, nhắc hẹn và chỉ mục zCloud, do listener và các giai đoạn `sync` khác ghi vào.

Từ engine 4.3.0, daemon đang chạy tự giữ đúng nhiều thứ hơn:

- Sau khi kết nối, nó đọc lại các mục ghim, lưu trữ, tắt thông báo, nhãn và thời gian tự động xóa (nhiều nhất 10 phút một lần), rồi theo dõi thay đổi từ thiết bị khác. [`conv recent --state`](Hội-Thoại) hiện các mục này.
- Tin mà người kia đã xem hiện đúng là đã xem, và các tin trước đó của bạn trong hội thoại cũng vậy.
- Khi Zalo bỏ một phần hàng đợi, những gì bạn đã đọc trên điện thoại trong lúc đó được hỏi lại, nên các hội thoại ấy không còn bị treo ở trạng thái chưa đọc.
- Việc có người vào nhóm, được thêm, rời nhóm, bị xóa, bị chặn, được lên hay thôi làm phó nhóm được lưu bằng đúng câu Zalo hiển thị, thay cho `[group_event join]`. Dấu này chỉ còn khi Zalo không hiện dòng nào hoặc thiếu tên.

## Cái gì ghi vào cache

**`zalo-agent listen` và `zalo-agent mcp start`** — mọi tin nhắn mà một trong hai daemon nhận được đều được ghi vào `zalo.db`, và tệp đính kèm ảnh/âm thanh/video được tải về `media/` (đã niêm phong). Ở mỗi lần kết nối, chúng tự lấy bù từ hàng đợi offline của Zalo (xem [Tự động lấp khoảng trống](#tự-động-lấp-khoảng-trống)). Đây là cách chính để cache lớn dần. Xem [Lắng nghe](Lắng-Nghe). Daemon on-demand (mặc định của `listen --daemon` và `mcp start --http`) chỉ giữ socket khi có việc cần; những gì đến trong lúc nó tạm ngắt socket được lấy lại từ hàng đợi offline ở lần kết nối sau — xem [Hiện diện](Hiện-Diện).

**`zalo-agent sync`** — bản khôi phục. Lệnh này lấy lịch sử từ **điện thoại** của bạn và ghi vào `zalo.db`, cùng với các trạng thái tin nhắn khác. `login` tự chạy việc này, không cần bấm xác nhận, khi ô "đồng bộ tin nhắn về thiết bị này" được đánh dấu lúc quét QR — xem [Đăng nhập & Đăng xuất](Đăng-Nhập-&-Đăng-Xuất#ô-đồng-bộ-tin-nhắn-engine-300).

**`msg history`** — khi cache có ít tin hơn số bạn yêu cầu, hoặc khi dùng `--no-cache`, lần lấy trực tiếp sẽ thêm những tin lấy được mà cache còn thiếu. Lệnh không bao giờ sửa một dòng đã có trong cache. Khi chọn một khoảng thời gian (`--since`, `--until`, `--last`), lệnh chỉ đọc cache.

**Sửa tràn hàng đợi** (engine 3.0.0) — khi Zalo báo đã bỏ một phần hàng đợi tin nhắn nhóm, daemon đọc lại kho tin nhắn đám mây của các nhóm về tới chỗ bị mất và lưu những gì cache còn thiếu (xem bên dưới).

Không có gì khác ghi tin nhắn. `msg send` không lưu gì, nên tin bạn vừa gửi chỉ vào cache khi một daemon đang chạy nhận được bản phản hồi của nó. Không có gì ghi lại một tin nhắn đã bị [xóa theo quy tắc lưu giữ hoặc hạn mức](#quy-tắc-lưu-giữ-hạn-mức-và-mốc-lưu-giữ) hay bị xóa khi [rời nhóm](#nhóm-đã-rời-xóa-lịch-sử-và-dấu-xóa).

### `zalo-agent sync` — một lần chạy cho mọi thứ

```bash
zalo-agent sync                      # Tin nhắn từ điện thoại (xác nhận một lần), cảm xúc, ghim, bảng tin, cloud, media
zalo-agent sync --from 2026-09-01    # ...chỉ khôi phục tin nhắn từ ngày đó trở đi
zalo-agent sync --no-messages        # Mọi thứ trừ khôi phục tin nhắn — điện thoại không hỏi gì
zalo-agent sync --plan               # In ra giai đoạn nào sẽ chạy, theo thứ tự nào và chạy ở đâu; không gửi gì
zalo-agent sync --media-limit 500    # ...tải tối đa 500 tệp đính kèm trong lần chạy này
zalo-agent sync --full-resync        # ...quên những gì các lần trước đã hoàn tất và hỏi lại đầy đủ mọi hội thoại
```

`sync` lấy mọi loại trạng thái tin nhắn theo từng giai đoạn trong một tiến trình: khôi phục tin nhắn từ điện thoại (lần hỏi **duy nhất** trên điện thoại, nhiều nhất một lần mỗi lần chạy), các cảm xúc còn tồn, hội thoại được ghim và chưa đọc, ghi chú/tin ghim/bình chọn/nhắc hẹn, chỉ mục zCloud, và cuối cùng là tệp đính kèm. Lần chạy kết thúc với một dòng cho mỗi giai đoạn — `ok`, `partial`, `skipped`, `unavailable`, `unconfirmed` hoặc `failed` — và chỉ thoát với mã 1 khi có giai đoạn thất bại. Các lệnh một giai đoạn vẫn còn để chạy lại từng phần: `sync-mobile` (tin nhắn), `sync-reactions`, `sync-boards`, `sync-cloud` và `sync-media`.

| Flag | Mặc định | Tác dụng |
|------|---------|--------------|
| `-F, --force` | tắt | Khôi phục tin nhắn dù từ lần khôi phục trước không thiếu gì (điện thoại sẽ hỏi lại) |
| `-d, --days <n>` | toàn bộ lịch sử | Chỉ khôi phục tin nhắn của *n* ngày gần nhất |
| `--from <YYYY-MM-DD>` | toàn bộ lịch sử | Khôi phục tin nhắn từ ngày này trở đi; ghi đè `--days`. Đây là lệnh mà một khoảng trống đang chờ nêu ra |
| `-w, --wait <s>` | `600` | Chờ điện thoại xác nhận bao lâu (tối thiểu 600 giây, như các client của chính Zalo) |
| `--no-messages` | — | Bỏ qua khôi phục tin nhắn (điện thoại không hỏi) |
| `--no-reactions` | — | Bỏ qua các cảm xúc còn tồn |
| `--no-conv-state` | — | Bỏ qua hội thoại được ghim và chưa đọc |
| `--no-boards` | — | Bỏ qua ghi chú, tin ghim, bình chọn và nhắc hẹn |
| `--no-cloud` | — | Bỏ qua chỉ mục zCloud |
| `--no-media` | — | Bỏ qua tải tệp đính kèm |
| `--media-limit <n>` | tất cả | Tải tối đa *n* tệp đính kèm trong lần chạy này, mỗi lần hai tệp; phần còn lại chờ `sync-media` |
| `--no-removals` | — | Không áp dụng các mục bỏ cảm xúc trong danh sách cảm xúc còn tồn |
| `--shard-size <n>` | `30` | Số hội thoại trong mỗi đợt tin nhắn (1–30) |
| `--full-resync` | tắt | Hỏi điện thoại đầy đủ mọi hội thoại, bỏ qua những gì các lần trước đã hoàn tất |
| `--plan` | — | In ra giai đoạn nào sẽ chạy, theo thứ tự nào, vì sao, và chạy ngay tại đây hay trong daemon đang chạy (`rest→daemon`; `cloudViaDaemon` trong `--json`), rồi thoát. Không gửi gì |

- **Media**: tệp đính kèm được tải mỗi lần hai tệp, như Zalo. `--media-limit <n>` giới hạn một lần chạy; phần còn lại vẫn chờ, lần chạy báo còn bao nhiêu, và `sync-media` tiếp tục từ đó.
- **zCloud**: giai đoạn cloud đọc gói zCloud của tài khoản trước. Tài khoản không có zCloud thì bỏ qua và báo rõ (`unavailable`, không phải thất bại), và file media không còn trên CDN được báo kèm việc cloud có còn liệt kê nó không. Khi có daemon đang chạy, việc duyệt cloud chạy bên trong daemon, không bao giờ chạy song song bên cạnh.

### `zalo-agent sync-mobile` — chỉ khôi phục tin nhắn

```bash
zalo-agent sync-mobile                     # Khôi phục toàn bộ lịch sử từ điện thoại (xác nhận một lần)
zalo-agent sync-mobile --days 30           # ...chỉ 30 ngày gần nhất — ít hội thoại hơn hẳn, nhanh hơn nhiều
zalo-agent sync-mobile --force             # ...vẫn hỏi điện thoại dù không thiếu gì
zalo-agent sync-mobile --messages-only     # ...không tải tệp đính kèm sau đó
zalo-agent sync-mobile --socket            # Thăm dò server — thường không có gì, không liên hệ điện thoại
```

Khôi phục từ điện thoại là mặc định. `-t/--transfer`, cờ mà các bản cũ cần để chọn chế độ này, vẫn được chấp nhận và bị bỏ qua, nên các script còn truyền nó vẫn chạy được.

| Flag | Mặc định | Tác dụng |
|------|---------|--------------|
| `-t, --transfer` | — | Được chấp nhận và bỏ qua — khôi phục từ điện thoại đã là mặc định |
| `--socket` | tắt | Hỏi server Zalo thay vì điện thoại (xem bên dưới) |
| `-F, --force` | tắt | Vẫn hỏi dù từ lần chạy trước không thiếu gì |
| `-d, --days <n>` | toàn bộ lịch sử | Chỉ khôi phục *n* ngày gần nhất |
| `--from <YYYY-MM-DD>` | toàn bộ lịch sử | Khôi phục từ ngày này trở đi; ghi đè `--days` |
| `-M, --messages-only` | tắt | Không tải tệp đính kèm của các tin nhắn được khôi phục |
| `-w, --wait <s>` | `30` | Giới hạn thời gian mỗi bước (bản khôi phục nâng tối thiểu lên 600 giây, tức mười phút, cho bước xác nhận trên điện thoại, như các client của chính Zalo) |
| `--shard-size <n>` | `30` | Số hội thoại trong mỗi đợt tin nhắn (1–30). Đợt nhỏ về sớm hơn và mất ít hơn nếu rớt kết nối |
| `--full-resync` | tắt | Quên những gì các lần trước đã hoàn tất và hỏi lại đầy đủ mọi hội thoại |

### Chọn khoảng thời gian với `--days` hoặc `--from`

Mặc định, bản khôi phục hỏi điện thoại **mọi thứ nó còn giữ** — không có giới hạn dưới. Với tài khoản bận rộn, đó là rất nhiều hội thoại, và mất khá lâu.

`--days <n>` giới hạn yêu cầu lại, còn `--from <YYYY-MM-DD>` đặt hẳn ngày bắt đầu (ghi đè `--days`). Cả hai đều dùng được với `sync`:

```bash
zalo-agent sync-mobile --days 7            # tuần vừa qua
zalo-agent sync-mobile --from 2026-01-01   # mọi thứ từ đầu năm
```

- Khoảng thời gian áp dụng cho **cả vòng hội thoại lẫn các vòng tin nhắn**, nên khoảng ngắn trả về ít hội thoại hơn, ít đợt hơn và xong sớm hơn nhiều — không chỉ là cắt bớt trong từng hội thoại.
- `n` phải là số nguyên ≥ 1. Ngày `--from` ở tương lai, trước khi có Zalo, hoặc không đọc được sẽ quay về toàn bộ lịch sử chứ không lặng lẽ thu hẹp khoảng thời gian.
- Cả hai định hình bản khôi phục từ điện thoại, nên truyền chúng cùng `--socket` sẽ bị từ chối chứ không bị bỏ qua. `--messages-only` và `--shard-size` cũng vậy.
- Cơ chế "vừa đồng bộ gần đây" biết lần chạy trước đã lùi xa tới đâu. `--days 7` rồi mười phút sau chạy khôi phục toàn bộ thì vẫn chạy — bạn đang hỏi phần dữ liệu chưa có. Ngược lại (khôi phục toàn bộ, rồi `--days 7`) thì bị bỏ qua vì thừa.
- Nếu trong khoảng thời gian đó không có gì, lần chạy nói thẳng như vậy thay vì đổ lỗi cho bước xác nhận trên điện thoại.

### Bản khôi phục hoạt động thế nào

**Điện thoại của bạn là nguồn dữ liệu**, vì vậy nó phải hiện lời nhắc — lần chạy nào mà điện thoại im lặng là chưa đồng bộ được gì. Toàn bộ diễn ra trên một WebSocket Zalo duy nhất:

1. Một **vòng hội thoại** (socket cmd 590) đánh thức điện thoại. Điện thoại hiện yêu cầu đồng bộ — bấm **"ĐỒNG BỘ NGAY"**. Một lần bấm đó dùng cho cả lần chạy.
2. Sau đó là các **vòng tin nhắn**, chia thành các đợt tối đa 30 hội thoại (giới hạn của server). Chúng dùng lại lần xác nhận, nên bạn không bị hỏi lại. Khi lần chạy hỏi hơn 10 hội thoại, một **vòng gần đây** đi trước, hỏi 10 hội thoại mới nhất, mỗi hội thoại 100 tin, để các cuộc trò chuyện mới nhất đọc được sau vài giây (engine 3.6.0).
3. Mỗi đợt được tải về, giải mã, giải nén Zstd và giải mã protobuf — trong hai luồng worker, trong khi luồng chính lưu (engine 3.6.0). **Từ engine 3.17.0, engine giải mã bằng bộ giải mã riêng của mình** (kiểm tra mọi chữ ký và tag xác thực) và đọc mọi chunk bằng schema protobuf riêng; module giải mã mà Zalo cung cấp (`libzproto`, được tải về và cache, không bao giờ đóng gói kèm) là phương án dự phòng cho từng chunk, chạy bằng bộ nạp riêng của engine sau khi đã đối chiếu import và export, và khi không nạp được module thì bộ giải mã của engine chạy một mình. Mỗi lần chạy có một dòng `sync decrypt: N chunk(s) by the built-in decryptor, M by the downloaded module` (chỉ có số đếm) và một dòng `sync codecs: …` cho biết bên nào đã chạy. `ZALO_SYNC_CODECS=wasm` để module giải mã mọi chunk, `zalo` chỉ dùng glue và các module protobuf tải về ([Cấu hình](Cấu-Hình)).
   - **Tài nguyên giải mã được cache chung cho cả máy** (engine 3.17.0), trong `<config dir>/sync-assets/<build>/`, ghi trọn vẹn hoặc không ghi gì; `sync/zproto-cache/` cũ của một tài khoản vẫn được đọc. Khi trang chat của Zalo hoặc một lần tải lỗi, hoặc trang được đóng gói lại làm dời các phần engine cắt ra (khi đổi tên thì các phần được tìm theo nội dung), lần khôi phục dùng bộ tài nguyên đầy đủ mới nhất đã cache và báo trong một dòng log; chỉ thất bại khi không có gì trong cache. Trang không trả lời sau 30 giây thì bỏ.
4. Mỗi mã hội thoại ẩn danh được ánh xạ sang `threadId` số thật và tên thông qua danh sách bạn bè và nhóm, rồi được ghi qua cùng đường code mà `listen` dùng.
5. Các phiên được giải phóng (cmd 591), cùng lúc ở cuối lần chạy, xóa thanh báo đồng bộ trên điện thoại.

**Nhanh đến đâu (engine 3.6.0).** Tin nhắn văn bản về nhanh như Zalo nhận: các yêu cầu tin nhắn được gửi ngay khi có danh sách hội thoại, và tối đa 4 phiên được tải, giải mã và lưu cùng lúc trong khi điện thoại phục vụ các phiên tiếp theo. Việc tra tên (người không phải bạn bè, thành viên nhóm mà tài khoản chưa gặp) chạy song song với bản khôi phục thay vì chạy trước nó: tin nhắn được lưu ngay và tên người gửi được điền vào khi tra xong; nếu Zalo đang giới hạn việc tra cứu, tên chỉ được điền sau. Media và zCloud không bao giờ chặn tin nhắn văn bản: chúng đến sau, và trong [MCP server](MCP-Server-(VN)) một lần đồng bộ `messages` chạy được trong khi `media` hoặc `cloud` đang chạy.

**Bản khôi phục chạy theo cách Zalo chạy** (engine 3.0.0):

- Toàn bộ lịch sử trong một lần chạy. Tối đa 30 phiên được hỏi trước so với các phiên đang lưu, và mọi phiên được giải phóng ở cuối lần chạy, cùng một lúc, như Zalo làm; phiên nào điện thoại để im một phút thì chỉ phiên đó thất bại, và các hội thoại của nó được hỏi lại một lần ở cuối.
- Kết nối bị rớt được nối lại, tối đa ba lần: chỉ những đợt chưa về mới được hỏi lại, mọi thứ đã lưu đều được giữ. Zalo có thể yêu cầu bấm thêm một lần trên điện thoại; lần chạy sẽ báo.
- **Lần chạy nhớ những gì đã hoàn tất.** Lần chạy bị dừng hoặc chỉ xong một phần sẽ được lần sau làm tiếp, chỉ hỏi những hội thoại chưa xong; hội thoại đã có tin mới kể từ đó chỉ được hỏi từ chỗ lần trước dừng. `--full-resync` quên tất cả.
- Lần chạy không lưu được hết sẽ kết thúc là `partial`, không bao giờ là thành công, và không ghi nhận thành công: cơ chế "vừa đồng bộ gần đây" không bao giờ che phần việc còn dở.
- **Một yêu cầu không được trả lời không làm hỏng cả lần chạy** (engine 3.6.1). Yêu cầu tin nhắn mà Zalo không trả lời được hỏi lại bằng một phiên mới, sau 2 giây rồi 5 giây; nếu cả ba lần đều không có trả lời, lần chạy ngừng hỏi và kết thúc là `partial` với những gì đã lưu, lần chạy sau sẽ hỏi phần còn lại. Yêu cầu danh sách hội thoại (yêu cầu mà điện thoại hỏi bạn xác nhận) không được hỏi lại. Việc tra tên và đọc ghi chú, bình chọn, nhắc hẹn không nhận được trả lời do rớt kết nối được thử lại sau 1 giây và 3 giây, và lượt đọc bảng tin kế tiếp đọc trước các hội thoại mà lượt trước chưa đọc được.
- **Từ chối trên điện thoại là từ chối**: lời nhắc bị từ chối làm lần chạy thất bại và không ghi nhận gì là đã khôi phục.
- **Các đợt đã về nhưng không giải mã được không bao giờ bị coi là khoảng trống** (engine 3.15.0). Trước khi hỏi điện thoại, engine kiểm tra xem nó chạy được bản giao thức đồng bộ mà Zalo đang phục vụ hay không; nếu không, lần chạy kết thúc là `decode-failed` và nói rõ thiếu gì. Một đợt không giải mã được giữa các đợt tốt sẽ bị bỏ qua và được đếm (trường `decode` của kết quả: `chunks`, `failed`, `firstError`, `failedSessions`, `buildId`); khi phần lớn hoặc toàn bộ một phiên hỏng, danh sách hội thoại làm lần chạy kết thúc là `decode-failed`, còn phiên tin nhắn để các hội thoại của nó ở trạng thái thất bại (`decode-failed`) và lần chạy sau hỏi lại. Lần chạy như vậy không bao giờ được ghi nhận là thành công.
- **Ctrl+C** dừng bản khôi phục gọn gàng: những gì đã về được giữ, các phiên đang mở trên điện thoại được giải phóng, và kết quả ghi `cancelled`. Ctrl+C lần hai thoát ngay.
- Bản khôi phục dùng proxy riêng của tài khoản, và dừng trước khi hỏi điện thoại nếu Zalo đã tắt đồng bộ cho tài khoản. Khi thất bại, lệnh nói rõ socket bị chết hay điện thoại không trả lời: hai trường hợp cần bạn làm những việc ngược nhau.
- Bản khôi phục không bao giờ đưa lại một nhóm bạn đã rời (dấu xóa của nhóm) hay một tin nhắn đã bị xóa theo quy tắc (mốc lưu giữ).

Luồng dữ liệu chỉ mang **link** media, không mang file, nên khi tin nhắn đã lưu xong, lần chạy tải tiếp tệp đính kèm. Ngắt giữa chừng là an toàn — `sync-media` tiếp tục từ những gì còn thiếu — và `--messages-only` bỏ qua bước này.

Kết quả trông như sau:

```
Restored 8214 message(s) from 143 conversation(s) into the local cache.
Threads resolved to real ids/names: 139; unresolved (non-friend or OA): 4.
```

Hội thoại với người không phải bạn bè, và Official Account, có thể vẫn mang mã ẩn danh — không có tên cục bộ nào để ánh xạ.

### Khi dùng `--socket`

`--socket` mở WebSocket và hỏi **server** của Zalo các tin nhắn cũ (cmd 510/511) thay vì điện thoại. Zalo thường trả về rỗng, nên không lấy lại được gì. Nó được giữ như một phép thăm dò rẻ, không phải bản khôi phục, và điện thoại không bao giờ bị liên hệ. Lệnh từ chối chạy khi có daemon `listen`/`mcp` — lúc đó hãy dùng `zalo-agent sync`.

### Quy tắc áp dụng cho mọi lần chạy

- Bản khôi phục cần socket và ghi vào `zalo.db`. Nếu có daemon `listen`/`mcp` đang chạy, **bạn không cần dừng nó** — bản khôi phục chạy trên socket của daemon đó (daemon on-demand đang tạm ngắt sẽ thức dậy và giữ kết nối tới khi giai đoạn kết thúc), và daemon vẫn ghi nhận tin nhắn suốt thời gian đó. Không có daemon thì lệnh tự giữ `daemon.lock`. Dù cách nào, điện thoại vẫn hiện lời nhắc xác nhận.
- Bản khôi phục dùng chính phiên đăng nhập web của tài khoản. Zalo chỉ cho một phiên đăng nhập web cho mỗi tài khoản: đừng mở cùng tài khoản trên Zalo trong trình duyệt khi CLI hoặc server đang chạy (điện thoại và ứng dụng máy tính thì không sao) — xem [Đăng nhập & Đăng xuất](Đăng-Nhập-&-Đăng-Xuất).
- Không có `--force`, khi đã có một lần khôi phục hoàn tất, `sync` trả lời "already synced" và không hỏi điện thoại, trừ khi có gì đó còn thiếu: một khoảng trống mà listener đã ghi nhận (bị ngắt hoặc bỏ sót tin), một lần khôi phục chưa xong, hoặc một khoảng thời gian rộng hơn lần trước. Lần khôi phục trước cách đây bao lâu không quan trọng (engine 3.0.3) — đúng như quy tắc của Zalo, nên bấm Đồng bộ trên một thiết bị vẫn luôn trực tuyến cũng sẽ báo "đã đồng bộ". Cơ chế này không áp dụng khi còn hội thoại chưa xong.

## Cảm xúc và bảng tin: `sync-reactions`, `sync-boards`

```bash
zalo-agent sync-reactions                # Các cảm xúc Zalo còn giữ, đưa vào cache — điện thoại không hỏi gì
zalo-agent sync-boards                   # Ghi chú, tin ghim, bình chọn và nhắc hẹn của mọi hội thoại
zalo-agent sync-boards -T <threadId>     # ...của một hội thoại
```

Bản khôi phục từ điện thoại không mang cảm xúc, còn ghi chú, tin ghim, bình chọn và nhắc hẹn không nằm trong luồng tin nhắn, nên hai giai đoạn này lấy chúng riêng. Cả hai đều không cần xác nhận trên điện thoại; `sync` chạy cả hai.

| Lệnh | Tùy chọn |
|---------|---------|
| `sync-reactions` | `-w, --wait <s>` (`15`, cho mỗi trang), `-p, --pages <n>` (mặc định: đến khi server báo hết), `--no-removals` (không áp dụng các mục bỏ cảm xúc; mặc định có áp dụng, vì danh sách tồn là nhật ký theo thứ tự) |
| `sync-boards` | `-T, --thread <threadId>`, `-n, --limit <n>` (hội thoại gần nhất trước; mặc định: tất cả), `-c, --concurrency <n>` (`3`), `--no-reminders`, `--no-boards` (bỏ qua ghi chú/tin ghim/bình chọn) |

**Bước bảng tin bỏ qua những gì tài khoản không còn có (engine 3.8.0).** Hội thoại tài khoản đã rời, bị xóa khỏi, đã giải tán hoặc đã xóa được bỏ qua mà không hỏi Zalo; hội thoại Zalo trả lời là không có bảng tin cho tài khoản (không tìm thấy nhóm, không còn là thành viên, không được phép, không phải bạn bè, bị chặn) được tính `gone` chứ không phải lỗi, và bỏ khỏi các lượt sau cho tới khi nó quay lại (một tin mới hơn, thay đổi bảng tin hoặc sự kiện nhóm). Kết quả cho `done`, `gone`, `skipped`, `failed` (chỉ lỗi thật) và `rateLimited`; bước này chỉ `partial` khi có lỗi thật hoặc dừng vì giới hạn tần suất.

## Media: `sync-media`

```bash
zalo-agent sync-media                          # Tải những gì còn thiếu — không cần điện thoại, không cần socket
zalo-agent sync-media --media-limit 200        # ...tối đa 200 file trong lần chạy này
zalo-agent sync-media --kind photo,video --dry-run   # Lập kế hoạch tải mà không đụng tới mạng
zalo-agent sync-media --prune 90 --dry-run     # Dọn dẹp: media cũ hơn 90 ngày (giữ nội dung tin nhắn)
zalo-agent sync-media --prune-orphans --dry-run      # Media của các hội thoại tài khoản không còn nữa
```

`sync-media` tải những tệp đính kèm mà cache biết nhưng chưa tải. Lệnh không cần xác nhận trên điện thoại và không cần socket, nên chạy được song song với daemon. Mặc định tải hai file một lúc, như Zalo (`-c` để đổi; tải dồn dập là thứ khiến CDN trả về 403 và 429). Ảnh giữ đúng định dạng Zalo lưu: ảnh ở dạng JPEG XL được lưu thành `.jxl`, không đổi sang bản JPEG, và mọi ảnh được đặt đuôi theo chính nội dung byte của nó (engine 3.0.2). Ảnh chỉ có link HD hoặc link ảnh thu nhỏ được tải từ link đó. File đã tải không bao giờ bị tải lại. Mọi file đều được ghi ở dạng niêm phong.

| Flag | Mặc định | Tác dụng |
|------|---------|--------------|
| `-T, --thread <threadId>` | tất cả | Chỉ hội thoại này |
| `-k, --kind <kinds>` | tất cả | Danh sách cách nhau bằng dấu phẩy: `photo`, `video`, `file`, `gif`, `voice`, `audio`, `doodle` |
| `-n, --limit <n>` | tất cả | Xét tối đa chừng này tin nhắn (engine 3.0.0; trước đây 500) |
| `-d, --days <n>` | — | Chỉ tệp đính kèm trong *n* ngày gần nhất |
| `-c, --concurrency <n>` | `2` | Số lượt tải song song |
| `--media-limit <n>` | tất cả | Tải tối đa *n* file trong lần chạy này; phần còn lại vẫn chờ |
| `-m, --max-size <mb>` | — | Bỏ qua tệp đính kèm lớn hơn mức này |
| `--timeout <s>` | `60` | Bỏ một lượt tải sau chừng này thời gian |
| `--thumbs` | tắt | Lưu thêm ảnh thu nhỏ cạnh media đầy đủ |
| `--all-history` | tắt | Xét mọi tệp đính kèm, không chỉ những tệp nằm trong khoảng thời gian lần khôi phục trước đã phủ |
| `--include-pruned` | tắt | Tải lại cả media bạn đã dọn trước đó (dọn dẹp là một quyết định, nên các lần tải tự động bỏ qua chúng) |
| `--prune <days\|all>` | — | Xóa media đã tải thay vì tải: của tin nhắn cũ hơn *n* ngày, hoặc `all`. Nội dung tin nhắn được giữ. Báo cáo ghi dung lượng dạng chưa mã hóa |
| `--all` | — | Dùng với `--prune`: mọi file đã tải, bất kể tuổi |
| `--prune-orphans` | — | Xóa media đã tải của các hội thoại tài khoản không còn nữa (nhóm đã giải tán hoặc đã rời, chat đã xóa). Nội dung chữ được giữ; `conv forget --orphans` xóa nốt phần đó |
| `--dry-run` | — | Báo những gì sẽ tải hoặc xóa, không làm gì |
| `--all-ages` | tắt | Giữ lại cho script; từ engine 3.0.2 không còn tác dụng, vì mọi tệp đều được yêu cầu tải bất kể tuổi (bên dưới) |
| `--retry-dead` | tắt | Hỏi lại các link đã ghi nhận là không còn (engine 3.0.1). Từ engine 4.3.1, link của một tin mới gửi trong vòng một giờ không bị ghi nhận như vậy, vì máy chủ Zalo có thể chưa có file ngay; ảnh bị ghi nhận nhầm ở bản trước thì dùng cờ này để lấy lại |
| `--from-zcloud` | tắt | Bắt buộc dùng zCloud (gói trả phí): kiểm tra gói, và dùng khóa zCloud đã lưu hoặc khóa nhập lúc chạy qua `--key-stdin` hay `--key-prompt` (không được lưu). Không có cờ này thì khóa đã lưu vẫn được dùng tự động (engine 3.0.2) |

**Mỗi tệp được lấy từ đâu (engine 3.0.2).** Không tệp nào bị bỏ chỉ vì tuổi của nó. Máy chủ Zalo giữ một file đã gửi khoảng **14 ngày** (7 ngày với file trên 100 MB), còn zCloud giữ lâu hơn với gói trả phí. Với mỗi tệp: **(1)** tệp cũ có trong chỉ mục zCloud của tài khoản được lấy từ zCloud trước, khi khóa zCloud của tài khoản đã được lưu (lần đăng nhập lưu nó; xem [zCloud](#zcloud-sync-cloud-và-cloud-engine-300)); **(2)** nếu không thì hỏi máy chủ Zalo, bất kể tuổi của tệp — với tài khoản không có zCloud đây là nguồn duy nhất; **(3)** nếu máy chủ không trả được, thử zCloud khi chỉ mục có tệp đó và đã lưu khóa. Một tệp chỉ bị tính là **không còn** sau khi máy chủ Zalo trả 404 và zCloud không có nó; tệp zCloud còn giữ nhưng chưa lưu khóa được tính là **có trong zCloud** và vẫn chờ. Các tệp mà phiên bản trước đã xếp là không còn chỉ vì tuổi sẽ được xem lại một lần. Mục My Cloud không áp dụng thời hạn này. Link trả về 404 hoặc 410 được ghi nhớ (niêm phong, đã băm) và không hỏi lại; `--retry-dead` hỏi lại một lần. Link đã ghi nhớ còn trong thời hạn của máy chủ mà chỉ mục zCloud có tệp đó thì lấy từ zCloud, như Zalo chuyển sang zCloud khi máy chủ lỗi, và tin của chính tài khoản được khôi phục với người gửi là `0` hoặc rỗng được tra trong chỉ mục theo id của tài khoản, như zCloud đánh khóa (engine 3.17.0). Giai đoạn media của `sync` đếm `dead` (link đã biết là chết, bỏ qua), `oldInCloud` (có trong zCloud nhưng chưa lấy: chưa lưu khóa), `cloudBacked` và `fromCloud`, và giai đoạn có tệp chết hoặc chưa lấy được là `partial`, không phải `ok` (engine 3.17.0). Cùng thứ tự này áp dụng cho `sync`, việc tự tải của `listen` và `mcp start`, và `zalo_view_media`. Tiến trình báo từng file đã thử: `N/M files — X saved, Y failed`, và Ctrl+C dừng ngay, phần còn lại vẫn chờ. Tệp cũ hoàn toàn không nhận được trả lời do rớt kết nối được hỏi lại sau 1 giây và 4 giây, mỗi lần trên một kết nối mới; nếu vẫn không có trả lời, tệp vẫn chờ (`old-no-answer`) và không bao giờ bị tính là không còn (engine 3.6.1).

**Chỗ trống trên ổ đĩa (engine 3.0.2).** Trước khi chạy và trước mỗi file, `sync-media` (cùng bước media của `sync`, lần tải sau khi khôi phục và `zalo_view_media`) kiểm tra ổ đĩa vẫn chừa đủ `quota.minFree` (mặc định 2 GB, `0` để tắt; `ZALO_STORAGE_MIN_FREE`) và tài khoản vẫn dưới hạn mức khi có đặt. Hết chỗ thì lần chạy dừng và nói rõ lý do; phần còn lại vẫn chờ, và chạy lại đúng lệnh đó sẽ tải tiếp khi đã có chỗ — xem [Cấu hình](Cấu-Hình#chừa-chỗ-trước-khi-tải-quotaminfree).

Muốn tự động giới hạn tuổi của media, hãy dùng quy tắc `retention.media` thay cho một timer chạy `--prune` — xem [Chính sách & Hạn mức](Chính-Sách-&-Hạn-Mức).

## Media trong cache: `msg media` (engine 3.0.0)

Media đã tải được mã hóa, nên `msg history --json`, `msg search --json` và các MCP tool đọc lịch sử không còn trả về `localPath`: tin nhắn có file đã tải ghi **`mediaCached: true`**, và kết quả dạng chữ của `msg history` hiện `[Media: zalo-agent msg media <msgId>]`. Để lấy file:

```bash
zalo-agent msg media <msgId>                 # Một bản giải mã riêng tư (tự xóa sau 10 phút); in đường dẫn
zalo-agent msg media <msgId> --out photo.jpg # Ghi ra một file
zalo-agent msg media <msgId> --stdout > a.m4a
zalo-agent msg media <msgId> --deliver link  # Một link do listen / mcp start đang chạy phục vụ
zalo-agent msg media <msgId> --open          # Mở bản riêng tư đó
```

Lệnh chỉ đọc cache (không cần đăng nhập). Dòng không qua được bước kiểm tra toàn vẹn, và media của chat ẩn, đều bị từ chối. Bản tương ứng trên MCP là `zalo_view_media`, trả media trực tiếp, dạng link hoặc dạng file tạm theo chính sách `media.deliver` của server — xem [MCP Server](MCP-Server-(VN)) và [Tin nhắn](Tin-Nhắn).

**Media do 2.x tải về được niêm phong tại chỗ, mỗi file một lần**: ở lần đọc đầu tiên, bởi `account security migrate`, và chạy nền bởi `listen` / `mcp start` đang chạy (mỗi lần vài file, nhường socket giữa các file, nên luồng tin trực tiếp không bị chặn). `account security status` đếm số file còn ở dạng plaintext.

## zCloud: `sync-cloud` và `cloud` (engine 3.0.0)

```bash
zalo-agent sync-cloud                  # Duyệt chỉ mục zCloud vào zalo.db; tiếp tục từ chỗ lần duyệt trước dừng
zalo-agent sync-cloud --full           # Duyệt từ đầu và bỏ các mục cục bộ không trang nào liệt kê
zalo-agent cloud ls                    # Chỉ mục cục bộ đang có gì, theo loại và theo hội thoại
zalo-agent cloud plan --type video --older-than 365 --larger-than 50   # Đợt dọn dẹp như vậy sẽ gồm gì và giải phóng bao nhiêu
zalo-agent cloud apply --type video --older-than 365 --dry-run        # Đợt dọn đó sẽ xóa gì; --yes để xóa thật
zalo-agent cloud get <noiseId> -o item.bin                            # Tải một mục
zalo-agent cloud key status                                           # Khóa zCloud đã được lưu chưa (không bao giờ hiện khóa)
zalo-agent cloud key setup --confirm                                  # Lấy khóa zCloud từ điện thoại ngay
```

| Lệnh | Tùy chọn |
|---------|---------|
| `sync-cloud` | `-p, --pages <n>` (không mặc định: đến khi máy chủ báo đã đi hết, engine 3.0.0), `-s, --page-size <n>` (300, như Zalo), `-r, --resume <noiseId>`, `--full` |
| `cloud ls` | `-n, --top <n>` số hội thoại liệt kê (mặc định: tất cả) |
| `cloud plan` | `-c, --conv <threadId>` (lặp lại được), `-t, --type <kinds>` (`photo`, `video`, `file`, `voice`, `gif`, `other`), `--older-than <days>`, `--larger-than <mb>`, `-n, --limit <n>`, `--only-saved-locally`, `--include-groups`, `--include-my-cloud`, `-o, --out <file>` (quyền 0600) |
| `cloud apply` | các bộ lọc của `cloud plan`, `-y, --yes`, `--dry-run` |
| `cloud get <noiseId>` | `-o, --out <file>`, `--key-stdin`, `--key-prompt`, `--raw` |
| `cloud key status` | — |
| `cloud key devices` | — |
| `cloud key setup` | `--confirm`, `--slot <n>`, `--wait <seconds>`, `--dry-run` |
| `cloud key forget` | `--key` (mặc định), `--device` |

- **Chỉ mục được áp dụng, không chỉ được đọc.** Một lần thu hồi hoặc xóa sẽ gỡ mục nó nêu, một hội thoại bị xóa sạch sẽ bỏ các mục cũ hơn, và một lần đặt lại làm trống chỉ mục trừ chat với chính mình. Mỗi trang được áp dụng ngay khi về và vị trí được lưu, nên lần duyệt bị dừng sẽ làm tiếp và lần sau chỉ đọc phần mới. `--full` chỉ xóa mục cục bộ khi server báo đã duyệt xong.
- Tài khoản gói miễn phí không có gì trên cloud thì không có gì để duyệt: lệnh báo vậy và thoát với mã 0. Daemon đang chạy cũng tự duyệt chỉ mục khi Zalo báo có thay đổi, nhiều nhất một lần mỗi 30 phút, và chỉ sau khi bạn đã chạy `sync-cloud` một lần; khi Zalo yêu cầu kiểm tra bắt buộc, nó duyệt lại toàn bộ hàng đợi từ đầu. Khi có daemon, `sync-cloud` và giai đoạn cloud của `sync` chạy bên trong daemon, từng cái một, không bao giờ thành một trình duyệt thứ hai.
- `sync-cloud` ghi lại **nơi** bản sao lưu nằm; lệnh không tải hay giải mã chúng.
- **`cloud ls`** và **`cloud plan`** chỉ đọc chỉ mục cục bộ và cache tin nhắn: không gửi gì tới Zalo, không cần phiên đăng nhập và **không xóa gì**. `cloud plan` là bản chạy thử của một đợt dọn dẹp có dạng đó: bao nhiêu mục khớp, giải phóng được bao nhiêu dung lượng, và đâu là rủi ro (mục không lưu trên máy này, mục người khác gửi, nhóm). Mục mã hóa đầu cuối không bao giờ được tính vào.
- **`cloud apply`** xóa những gì `cloud plan` liệt kê (mọi mục khớp nếu không có `-n`, engine 3.0.0), theo trang 60 mục như trình quản lý cloud của Zalo, mỗi tin một lệnh xóa, và dừng một hội thoại ở lần lỗi đầu tiên; theo cách chế độ xem cloud của Zalo xóa: tin nhắn chat đứng sau mỗi mục, cho tài khoản này trên mọi thiết bị, **không thể hoàn tác**. Lệnh nhận cùng bộ lọc với `cloud plan` và chỉ thực hiện khi có `--yes`; `--dry-run` để xem trước, thiếu cả hai thì thoát với mã 2 ([cơ chế xác nhận](Home#xác-nhận-trước-thao-tác-phá-hủy)). Mục mã hóa đầu cuối không bao giờ bị động tới, và chỉ mục cục bộ được cập nhật ở lần `sync-cloud` sau.
- **`cloud get <noiseId> -o <file>`** tải một mục theo cách Zalo mở nó. Mục được mã hóa mở bằng khóa zCloud của tài khoản: khóa đã lưu được dùng tự động, còn `--key-stdin` (standard input) hoặc `--key-prompt` (lời nhắc không hiện chữ) đưa một khóa vào lúc chạy thay cho nó, khóa này không được lưu; không có khóa thì lệnh từ chối, và `--raw` ghi nguyên các byte đã tải. Cả hai định dạng tệp của zCloud đều mở được (engine 3.0.2). Bản đã có trong cache được ghi ra ở dạng đã giải mã. Chỉ có trên CLI (không có thao tác MCP), vì có thể nhận khóa.
- **Khóa zCloud (engine 3.0.2).** Sau khi đăng nhập QR, tài khoản có gói zCloud (hoặc còn tệp lưu trong zCloud) nhận khóa zCloud từ điện thoại, không cần bấm xác nhận, và giữ nó ở dạng niêm phong dưới khóa dữ liệu của tài khoản; từ đó `cloud get`, `sync-media --from-zcloud` và `zalo_view_media` tự mở các tệp lưu trong zCloud. `login --no-cloud-key` bỏ qua bước này. Với tài khoản đã đăng nhập sẵn, `cloud key setup --confirm` lấy khóa (`--dry-run` cho xem các thiết bị của tài khoản và việc sẽ làm). Lấy khóa sẽ đăng ký engine này làm thiết bị mã hóa đầu cuối của tài khoản, mặc định ở vị trí web: thiết bị này hiện trên tài khoản, và một phiên trình duyệt đang dùng vị trí đó có thể bị thay thế. `cloud key devices` liệt kê các vị trí đang dùng, `cloud key status` cho biết đã lưu khóa và thiết bị chưa (không bao giờ in khóa), và `cloud key forget` bỏ khóa đã lưu (`--device` thì bỏ danh tính thiết bị đã lưu thay vào đó, `--key --device` bỏ cả hai). `devices` dùng socket của tài khoản, nên hãy dừng `listen` / `mcp start` đang chạy trước; `setup --confirm` chạy được khi daemon đang chạy (engine 3.17.0): daemon đăng ký thiết bị và lấy khóa trên socket của chính mình (`--json`: `viaDaemon: true`). Câu trả lời không giải mã được ("bad MAC", ngay sau một lần đăng ký mới) được xin lại một lần trên cùng thiết bị. **Daemon đang chạy cũng tự lấy khóa** (engine 3.17.0), như Zalo: ở mỗi lần bắt đầu phiên khi chưa lưu khóa và tài khoản có gói zCloud hoặc còn tệp trong zCloud (lần thử lỗi thì chờ 6 giờ), và khi có sự kiện gói zCloud; điện thoại từ chối thì không hỏi lại cho tới sự kiện gói kế tiếp hoặc `cloud key setup`. Xem [Đăng nhập & Đăng xuất](Đăng-Nhập-&-Đăng-Xuất).
- `zalo-agent account status` cho biết gói và dung lượng zCloud — xem [Tài khoản](Tài-Khoản).

## Tìm trong cache

`zalo-agent msg search <từ khóa>` tìm trong `zalo.db` giống cách tìm kiếm của chính Zalo, không phân biệt dấu và hoa thường, không cần đăng nhập và không cần mạng. Xem [Tin nhắn](Tin-Nhắn#tìm-trong-cache-msg-search).

## Tự động lấp khoảng trống

`listen` và `mcp start` ghi lại thời điểm kết nối và ngắt kết nối vào `sync_state`. Ở mỗi lần kết nối — lúc khởi động, sau khi rớt kết nối, và sau mỗi lần daemon on-demand thức dậy — chúng hỏi các hàng đợi tin nhắn offline của Zalo ngay trên socket của mình mọi thứ sau tin mới nhất đã lưu, như Zalo làm, và ghi những gì nhận được theo kiểu chỉ thêm khi chưa có. Không cần bấm gì trên điện thoại, và việc ghi nhận tin trực tiếp vẫn tiếp tục.

**Mức phủ phải được chứng minh, không bao giờ được giả định.** Một khoảng thời gian chỉ được tính là đã phủ khi mọi hàng đợi đã đọc hết; phần việc lấy bù không với tới vẫn là một khoảng trống đang chờ trong `sync_gaps`, được in ra kèm đúng một lệnh khôi phục nó từ điện thoại — `zalo-agent sync --from <YYYY-MM-DD>`, tính từ đầu khoảng trống — và một lần `sync` hoàn tất sẽ lấp nó. `zalo_coverage` (MCP) liệt kê những gì còn chờ, kèm lệnh đó; tool này chỉ đọc.

| Lý do khoảng trống | Nghĩa là | Cần làm gì |
|------------|---------------|------------|
| `startup-gap`, `reconnect-gap` | Daemon đã dừng hoặc socket bị rớt; việc lấy bù lấp phần hàng đợi còn giữ | Không cần làm gì, trừ khi một phần vẫn còn chờ: chạy lệnh `sync --from` được in ra |
| `new-device` (engine 3.0.0) | Tài khoản đăng nhập trên một **mã thiết bị mới** (lần đăng nhập đầu, hoặc đăng nhập sau `logout`). Zalo giữ hàng đợi offline **theo từng thiết bị**, nên không gì từ trước lần đăng nhập đó lấy được từ hàng đợi. Mức phủ không bao giờ bắt đầu trước thời điểm mã thiết bị này được dùng, trừ khi một bản khôi phục từ điện thoại hoàn tất sau lần đăng nhập và lùi xa hơn mốc đó | Chạy lệnh `zalo-agent sync --from <ngày>` được in ra (bấm một lần), hoặc đánh dấu "đồng bộ tin nhắn" ở lần quét QR sau — xem [Đăng nhập & Đăng xuất](Đăng-Nhập-&-Đăng-Xuất#mã-thiết-bị-qua-các-lần-đăng-nhập-lại-engine-300) |
| `idle` (engine 3.0.0) | Khoảng thời gian có chủ đích khi daemon on-demand tạm ngắt socket. Được lấp từ hàng đợi ở lần kết nối sau; kiểm tra sức khỏe và `fleet status` không cảnh báo về nó | Không cần làm gì |
| `idle-evicted` (engine 3.0.0) | Phần của khoảng tạm ngắt mà hàng đợi không còn giữ: một khoảng trống thật | Chạy lệnh `sync --from` được in ra; cân nhắc đặt `presence.mode: "always-on"` cho tài khoản này — xem [Hiện diện](Hiện-Diện) |
| `uncovered:<lý do>` | Phần chưa phủ còn lại của một khoảng trống chỉ được lấp một phần | Chạy lệnh `sync --from` được in ra |

**Tràn hàng đợi được sửa cho nhóm và được thông báo** (engine 3.0.0). Khi Zalo báo đã bỏ một phần hàng đợi tin nhắn (`evict`, hoặc đặt lại hàng đợi), daemon đọc kho tin nhắn đám mây của các nhóm mà tài khoản tham gia — nhóm hoạt động gần nhất trước, mọi nhóm, theo lô 50 nhóm, mỗi nhóm đọc lùi tới đầu khoảng bị mất (engine 3.0.0; trước đây tối đa 50 nhóm và 200 tin mỗi nhóm) — lưu những gì cache còn thiếu (ghi `group-cloud` trong `raw_data.src`), và đóng phần khoảng trống của nhóm khi mọi nhóm đã được đọc lùi tới chỗ bị mất. Tràn hàng đợi 1-1 không có đường sửa như vậy và vẫn còn chờ. Dù thế nào, một sự kiện **`queue_overflow`** được gửi tới đầu ra, JSONL và webhook của `listen`, và tới log, webhook và bộ đệm MCP của `mcp start` (dưới dạng sự kiện hệ thống):

```json
{"event": "queue_overflow", "accountId": "<ownId>", "fromTs": 0, "toTs": 0, "queues": ["510_1"],
 "direct": false, "groups": {"checked": 12, "active": 3, "added": 40, "complete": true},
 "pending": false, "command": null, "at": 0}
```

`command` là lệnh `zalo-agent sync --from <ngày>` cần chạy khi `pending` là true. Một lần đọc hàng đợi ra 0 dòng mà không có `evict` là hàng đợi yên tĩnh, không bao giờ là tràn.

`--no-self-heal` tắt việc lấy bù; khi đó khoảng trống chỉ được ghi lại và báo cáo. Cờ này chỉ dùng được với `presence.mode: "always-on"`: daemon on-demand từ chối nó ngay khi khởi động, vì lấy bù chính là cách lấy lại khoảng thời gian tạm ngắt. Xem [Lắng nghe](Lắng-Nghe).

## Đọc từ cache

```bash
zalo-agent msg history <threadId>                       # Mọi tin trong zalo.db (-n N: N tin gần nhất)
zalo-agent msg history <threadId> -t 1 --no-cache      # Nhóm: lật kho tin của Zalo lùi đến hết; chỉ cache những gì db còn thiếu
zalo-agent msg history <groupId> -t 1 -n 100            # Lịch sử nhóm
zalo-agent msg history <threadId> --last 7d             # Mọi tin đã cache trong tuần qua, cũ trước
zalo-agent msg history <threadId> --include-hidden      # Một chat ẩn: hỏi mã PIN
```

| Flag | Mặc định | Mô tả |
|------|---------|-------------|
| `-t, --type <n>` | `0` | `0` = cá nhân, `1` = nhóm |
| `-n, --limit <n>` | tất cả | Chỉ N tin gần nhất (engine 3.0.0; trước đây 50) |
| `--scan [n]` | tắt (chỉ `--scan`: `2000`) | Quét thêm luồng tin cũ của socket, tối đa n tin thô. Nếu không, DM chỉ đọc cache (engine 3.0.0, **thay đổi không tương thích**: Zalo không giữ lịch sử 1-1 trên server); nhóm vẫn fallback sang quét khi kho tin lỗi hoặc rỗng |
| `--from-msg-id <id>` | — | ID tin nhắn làm mốc để quét các tin cũ hơn |
| `--timeout <ms>` | `15000` | Thời gian chờ phản hồi |
| `--no-cache` | `false` | Bỏ qua cache, lấy trực tiếp, và thêm những gì db còn thiếu (dòng đã cache không bao giờ bị sửa) |
| `--since <date>`, `--until <date>`, `--last <period>` | — | Mọi tin đã cache trong khoảng thời gian đó cùng lúc (`--last 7d`, `2w`, …); chỉ đọc cache |
| `--include-hidden` | — | Hiện một chat ẩn: hỏi mã PIN chat ẩn qua lời nhắc không hiện chữ |
| `--pin-stdin` | — | Đọc mã PIN đó từ standard input |

Với nhóm, lệnh hỏi kho tin nhắn đám mây của Zalo trước, như Zalo làm khi mở một nhóm, rồi mới dùng WebSocket; với chat cá nhân thì dùng WebSocket. **Cả hai chỉ lùi được tới lần đăng nhập hiện tại**: kho tin nhắn giữ lại các tin cũ hơn — khi đó JSON có `filtered: true` — và luồng WebSocket cũng không lùi xa hơn. Với một lần đăng nhập mới, lịch sử cũ chỉ có trong cache sau khi `zalo-agent sync` đã khôi phục nó.

Khi có daemon `listen`/`mcp` đang chạy, việc lấy trực tiếp và ghi cache diễn ra bên trong daemon, trên socket của nó, còn lệnh chỉ hiển thị kết quả. Nếu daemon không trả lời được, lệnh thất bại và không ghi gì, chứ không mở phiên thứ hai.

## Chat ẩn

Hội thoại được ẩn sau mã PIN (trong Zalo hoặc bằng `conv hide`) không xuất hiện trong `conv recent`, `msg search`, `msg history`, đầu ra của `listen`, webhook và mọi danh sách, tìm kiếm, lịch sử, bộ đệm và lần chờ của MCP, giống Zalo. `--include-hidden` kèm mã PIN cho hiện nó trong một lệnh. `db query` và `db export` cũng bỏ chat ẩn ra trừ khi được đưa mã PIN; `db backup` giữ chúng, ở dạng mã hóa. Xem [Hội thoại](Hội-Thoại) và [Cơ sở dữ liệu](Cơ-Sở-Dữ-Liệu).

## Nhóm đã rời: xóa lịch sử và dấu xóa

Khi tài khoản **rời một nhóm, bị mời ra hoặc bị chặn khỏi nhóm, hoặc nhóm bị giải tán**, lịch sử cục bộ của nhóm bị xóa ngay, như Zalo vẫn làm (engine 3.0.0; bản 2.x chỉ đánh dấu): tin nhắn cùng mục tìm kiếm và MAC của chúng, cảm xúc, tin ghim và ghi chú, nhắc hẹn, các mục chỉ mục cloud, trạng thái hội thoại và media đã tải mà không hội thoại nào khác dùng tới; các link media và link xuất dữ liệu trỏ vào nhóm bị thu hồi. Việc xóa chạy theo từng phần nhỏ, nên daemon đang chạy vẫn phục vụ bình thường.

Một **dấu xóa** được giữ lại trên nhóm (`threads.deleteMarkerAt`), nên khôi phục từ điện thoại, `msg history`, việc lấy bù offline hay việc kéo từ cloud đều không bao giờ đưa các tin cũ trở lại. Các sự kiện nhóm sau đó bị bỏ qua cho tới khi có một sự kiện `join` nêu tên tài khoản. Mỗi lần rời nhóm là một sự kiện `group_gone` (lý do, `leftAt`, chế độ, số lượng đã xóa) — xem [Lắng nghe](Lắng-Nghe).

`groups.onLeave: "keep"` giữ lại lịch sử: nhóm vẫn đọc được và được liệt kê kèm cờ (`gone: true`, `leftAt`, `goneReason`: `leave`, `removed`, `blocked` hoặc `disbanded`), và việc gửi tin vào nhóm bị từ chối kèm lý do. Đặt trong `storage.json` (`groups.onLeave`, hoặc theo từng tài khoản), `ZALO_GROUPS_ON_LEAVE[_<ownId>]`, hoặc trong chính sách runtime. Chuyển lại `purge` thì các nhóm đã giữ bị xóa ở lần chạy quy tắc lưu giữ kế tiếp — xem [Nhóm](Nhóm) và [Chính sách & Hạn mức](Chính-Sách-&-Hạn-Mức).

## Quy tắc lưu giữ, hạn mức và mốc lưu giữ

Một tài khoản có thể có hạn mức dung lượng và quy tắc theo tuổi (`retention.messages`, `retention.media`), được kiểm tra vài giờ một lần bởi daemon đang giữ tài khoản, bởi `db purge`, hoặc bởi `fleet purge` chạy theo timer. Việc xóa bỏ media cũ nhất trước, rồi tới tin nhắn cũ nhất, và **nâng mốc lưu giữ của cơ sở dữ liệu**: các lần `sync`, `msg history` lấy trực tiếp hay lấy bù về sau không bao giờ khôi phục tin nhắn nằm tại hoặc trước mốc đó. `db usage` cho biết dung lượng, tình trạng hạn mức và các quy tắc. Xem [Chính sách & Hạn mức](Chính-Sách-&-Hạn-Mức) và [Cơ sở dữ liệu](Cơ-Sở-Dữ-Liệu).

## Chỉ một tiến trình được ghi

`daemon.lock` đảm bảo chỉ một tiến trình ghi vào `zalo.db` của một tài khoản (việc xóa theo hạn mức hoặc quy tắc lưu giữ chỉ do tiến trình đang giữ lock chạy):

- `listen` hoặc `mcp start` thứ hai cho cùng tài khoản sẽ bị từ chối.
- Khi có daemon, `sync` và `msg history` chuyển việc cần socket và việc ghi cache cho daemon thay vì tự mở phiên riêng. Daemon on-demand đang tạm ngắt sẽ thức dậy cho chúng.
- `logout` (mọi dạng) và `account remove` từ chối khi lock đang bị giữ, kèm PID của tiến trình giữ.
- Lock cũ do tiến trình bị kill để lại được phát hiện (PID không còn) và tự động lấy lại.
- Lần mã hóa đầu tiên của bản 3.0 cho `zalo.db` 2.x từ chối chạy khi tiến trình khác đang giữ tài khoản (hoặc, trên Windows, đang mở file).

## Xóa cache

```bash
zalo-agent logout --delete-history --yes    # Đăng xuất, và xóa luôn zalo.db + media
zalo-agent logout --purge --yes             # Xóa mọi thứ của tài khoản này
zalo-agent account remove <ownerId> --yes   # Như trên, cho một tài khoản cụ thể
zalo-agent conv forget <threadId> --yes     # Xóa bản sao cục bộ của một hội thoại (tin nhắn, media), vẫn giữ đăng nhập
zalo-agent db purge --dry-run               # Những gì quy tắc hạn mức và lưu giữ sẽ xóa lúc này
```

Mọi lần `logout` đều xóa credentials đã lưu. Xem bảng so sánh đầy đủ ở [Đăng nhập & Đăng xuất](Đăng-Nhập-&-Đăng-Xuất). `conv forget` không bao giờ liên hệ Zalo — xem [Hội thoại](Hội-Thoại). Các dòng đã xóa bị ghi đè trong file (`secure_delete`).

## Khi daemon chạy sync

Khi `listen` hoặc `mcp start` đang chạy, các giai đoạn cần socket (`sync`, `msg history`, và tool `zalo_sync`) chạy **bên trong daemon đó**, nên tiến độ được ghi vào `daemon.log` thay vì hiện trên terminal. Log cho thấy:

- `[sync:messages] started (days=90 …)`, mỗi bước một dòng kèm thời gian từ lúc bắt đầu (`+4m05s progress: batch 3/50 — …`), mỗi phút một dòng `still running: +…, last progress … ago`, và `finished in …` hoặc `failed after …: <message> (code N)`. Tin trực tiếp đến trong lúc đó được tóm tắt, không liệt kê.
- `event loop was blocked for 6.2s while the messages stage was running`: tiến trình bận tới mức không trả lời được socket. Có thể theo sau là một lần đóng 1006.
- Mỗi dòng `Disconnected` / `Connection closed` kết thúc bằng thời gian socket đã sống và giai đoạn đang chạy.
- Nếu bản khôi phục mất socket, giai đoạn đó chờ tối đa 2 phút để daemon kết nối lại rồi hỏi lại các đợt chưa về (tối đa 3 lần mỗi bản khôi phục; Zalo có thể yêu cầu bấm thêm một lần trên điện thoại). Nếu daemon không quay lại, giai đoạn kết thúc với những gì đã có và log ghi rõ; `sync --from <ngày>` làm nốt phần còn lại.
- Các lần tra tên bị Zalo từ chối được ghi log kèm mã và thông báo của chính Zalo, thử lại với thời gian chờ tăng dần, và dừng khi vẫn bị từ chối; những tên chưa lấy được vẫn là id cho tới lần khôi phục sau. Từ engine 3.0.0, một lần khôi phục làm mới tên của mọi chat cá nhân không phải bạn bè, mỗi yêu cầu 500 id như Zalo; mã 221 của Zalo làm dừng phần làm mới trong lần đó (`nameRefresh` trong kết quả cho biết còn lại bao nhiêu) và các id bị từ chối được tạm gác một giờ. `ZALO_SYNC_NAME_REFRESH_MAX` là giới hạn tùy chọn (không đặt = tất cả).
- Daemon đang ở trạng thái `yielded` hoặc `signed_out` từ chối giai đoạn đó (`YIELDED` / `SIGNED_OUT`) — xem [Hiện diện](Hiện-Diện).

## Ghi chú

- `cloud apply` mới có từ 3.0.0 và mới được dùng hạn chế trên tài khoản thật; hãy thử `cloud apply --dry-run` và một `-n` nhỏ trước.

## Xem thêm

- [Lắng nghe](Lắng-Nghe) — daemon đổ dữ liệu vào cache
- [Hiện diện](Hiện-Diện) — daemon on-demand, khoảng tạm ngắt, khoảng trống `idle`
- [Cơ sở dữ liệu](Cơ-Sở-Dữ-Liệu) — `db query`, `db backup`, `db export`, `db verify`, `db usage`, `db purge`
- [Tin nhắn](Tin-Nhắn) — `msg history`, `msg search`, `msg media` trong ngữ cảnh
- [Chính sách & Hạn mức](Chính-Sách-&-Hạn-Mức) — hạn mức dung lượng và quy tắc lưu giữ
- [Bảo mật](Bảo-Mật) — mã hóa khi lưu, key provider, cấu trúc lưu trữ
- [MCP Server](MCP-Server-(VN)) — `mcp start` ghi vào cùng `zalo.db`; chỉ bộ đệm polling của nó nằm trong bộ nhớ
