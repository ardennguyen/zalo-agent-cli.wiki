# Bộ Nhớ Đệm & Đồng Bộ

Từ v2.0, `zalo-agent` lưu một bộ nhớ đệm SQLite riêng cho từng tài khoản. Đây là thứ giúp `msg history` trả về nhiều hơn ~20 tin nhắn mà API Zalo cho, và là nơi `zalo-agent sync` nạp lịch sử có trên điện thoại của bạn.

## Vị trí lưu trữ

```
~/.zalo-agent-cli/accounts/<ownId>/
├── zalo.db        # SQLite (WAL) — tin nhắn, thread, danh bạ, bookkeeping đồng bộ
├── media/<threadId>/  # Toàn bộ media đã tải, đặt tên <YYYY-MM-DD-HH-MM>_<đuôi msgId>_<tên>.<ext>
├── sync/          # Bộ đệm tài nguyên WASM (zproto-cache/)
└── daemon.lock    # Giữ trong khi daemon `listen` hoặc `mcp start` đang chạy
```

> [!NOTE]
> **Chỉ còn một thư mục media, dùng chung cho mọi bộ tải.** `listen`, `msg`, `sync-media` và `zalo_view_media` của [MCP server](MCP-Server-(VN)) đều đi qua cùng một code path và lưu vào cây thư mục theo tài khoản ở trên, chia theo `threadId`. `media.downloadDir` trong `mcp-config.json` ghi đè đường dẫn này — và bất cứ nơi nào bạn trỏ ra ngoài thư mục tài khoản sẽ **không** bị `logout --purge` hay `account remove` dọn.

Các bảng trong `zalo.db`:

| Bảng | Nội dung |
|------|----------|
| `messages` | `msgId`, `threadId`, `senderId`, `senderName`, `text`, `timestamp`, `type`, `raw_data`, `localPath`, `has_attachment` |
| `threads` | `threadId`, `type`, `name`, `lastUpdate`, `sync_timestamp` |
| `contacts` | `userId`, `name`, `phone` |
| `conv_state` | Theo từng hội thoại: dấu ghim và dấu chưa đọc, cùng với việc chính tài khoản đã đọc hội thoại đó tới đâu trên Zalo (`lastReadMsgId`, `lastReadTs`) |
| `sync_state` | Key/value: `lastConnectedAt`, `lastDisconnectedAt`, `lastFullSyncAt`, … |
| `sync_gaps` | Khoảng thời gian có thể đã thiếu tin (`fromTs`, `toTs`, `reason`, `status`) — tương ứng khái niệm "MissingMessageRange" của Zalo Web |

`reactions`, `board_items`, `reminders` và `cloud_items` chứa cảm xúc, ghi chú/tin ghim/bình chọn, nhắc hẹn và chỉ mục zCloud, do listener và các giai đoạn khác của `sync` ghi vào.

## Cái gì ghi vào cache

**`zalo-agent listen` và `zalo-agent mcp start`** — mọi tin nhắn mà một trong hai daemon nhận được đều ghi vào `zalo.db`, và ảnh/audio/video đính kèm được tải về `media/`. Sau khi mất kết nối, chúng tự lấy bù từ hàng đợi offline của Zalo (xem [Tự động lấp khoảng trống](#tự-động-lấp-khoảng-trống)). Đây là nguồn chính làm cache lớn dần. Xem [Lắng nghe](Lắng-Nghe).

**`zalo-agent sync`** — bản khôi phục. Nó kéo lịch sử từ **điện thoại** của bạn về và ghi vào `zalo.db`, cùng với mọi trạng thái khác của tin nhắn.

**`msg history`** — khi cache có ít tin hơn số bạn yêu cầu, hoặc khi dùng `--no-cache`, phần lấy trực tiếp sẽ bổ sung những tin mà cache chưa có. Nó không bao giờ sửa một dòng đã có trong cache.

Ngoài ba nguồn này không có gì khác ghi tin nhắn. `msg send` không lưu gì cả, nên tin bạn vừa gửi chỉ vào cache khi có daemon đang chạy nhận được bản echo của nó.

### `zalo-agent sync` — một lần chạy cho mọi thứ

```bash
zalo-agent sync                      # Tin nhắn từ điện thoại (xác nhận 1 lần), cảm xúc, ghim, board, media
zalo-agent sync --from 2026-09-01    # ...chỉ khôi phục tin nhắn từ ngày đó trở đi
zalo-agent sync --no-messages        # Mọi thứ trừ phần khôi phục tin nhắn — điện thoại không bị hỏi
zalo-agent sync --plan               # In ra giai đoạn nào sẽ chạy, theo thứ tự nào và vì sao; không gửi gì
```

`sync` lấy mọi loại trạng thái tin nhắn qua các giai đoạn của cùng một tiến trình: khôi phục tin nhắn từ điện thoại (lời nhắc **duy nhất** trên điện thoại, tối đa một lần mỗi lần chạy), backlog cảm xúc, hội thoại được ghim và chưa đọc, ghi chú/tin ghim/bình chọn/nhắc hẹn, chỉ mục zCloud, và cuối cùng là file đính kèm. Có thể bỏ qua từng giai đoạn (`--no-messages`, `--no-reactions`, `--no-conv-state`, `--no-boards`, `--no-cloud`, `--no-media`). Lần chạy kết thúc bằng một dòng cho mỗi giai đoạn — `ok`, `partial`, `skipped`, `unavailable`, `unconfirmed` hoặc `failed` — và chỉ thoát với mã 1 khi có giai đoạn thất bại. Các lệnh cho từng giai đoạn vẫn còn để chạy lại riêng một phần: `sync-mobile` (tin nhắn), `sync-reactions`, `sync-boards`, `sync-cloud` và `sync-media`.

### `zalo-agent sync-mobile` — chỉ khôi phục tin nhắn

```bash
zalo-agent sync-mobile                     # Khôi phục toàn bộ lịch sử từ điện thoại (xác nhận 1 lần)
zalo-agent sync-mobile --days 30           # ...chỉ 30 ngày gần nhất — ít cuộc trò chuyện hơn, nhanh hơn nhiều
zalo-agent sync-mobile --force             # ...bỏ qua debounce "vừa đồng bộ xong"
zalo-agent sync-mobile --messages-only     # ...không tải file đính kèm sau đó
zalo-agent sync-mobile --socket            # Probe phía server — thường rỗng, không đụng điện thoại
```

Khôi phục từ điện thoại là mặc định. `-t/--transfer`, cờ mà các bản trước cần để chọn chế độ này, vẫn được chấp nhận nhưng bị bỏ qua, nên các script đang truyền nó vẫn chạy bình thường.

| Flag | Mặc định | Tác dụng |
|------|----------|----------|
| `-t, --transfer` | — | Được chấp nhận nhưng bị bỏ qua — khôi phục đã là mặc định |
| `--socket` | tắt | Hỏi server Zalo thay vì điện thoại (xem bên dưới) |
| `-F, --force` | tắt | Bỏ qua debounce "đã đồng bộ trong vòng 1 giờ qua" |
| `-d, --days <n>` | toàn bộ lịch sử | Chỉ khôi phục *n* ngày gần nhất |
| `--from <YYYY-MM-DD>` | toàn bộ lịch sử | Khôi phục từ ngày này trở đi; ghi đè `--days` |
| `-M, --messages-only` | tắt | Không tải file đính kèm của các tin vừa khôi phục |
| `-w, --wait <s>` | `30` | Giới hạn thời gian mỗi giai đoạn (khôi phục nâng sàn lên 180s để chờ xác nhận trên điện thoại) |
| `--shard-size <n>` | `30` | Số cuộc trò chuyện mỗi lô tin nhắn (1–30). Lô nhỏ hơn trả về sớm hơn và mất ít hơn nếu kết nối bị rớt |

### Chọn khoảng thời gian với `--days` hoặc `--from`

Mặc định, bản khôi phục xin điện thoại **mọi thứ nó còn giữ** — không có mốc chặn dưới nào. Với một tài khoản bận rộn, đó là rất nhiều cuộc trò chuyện, nên sẽ mất một lúc.

`--days <n>` giới hạn yêu cầu lại, còn `--from <YYYY-MM-DD>` đặt một ngày bắt đầu cụ thể (ghi đè `--days`). Cả hai đều dùng được với `sync`:

```bash
zalo-agent sync-mobile --days 7            # tuần vừa rồi
zalo-agent sync-mobile --from 2026-01-01   # mọi thứ từ đầu năm
```

- Khoảng thời gian áp dụng cho **cả vòng conversation lẫn các vòng message**, nên cửa sổ ngắn sẽ trả về ít cuộc trò chuyện hơn, gửi ít lô hơn và kết thúc sớm hơn nhiều — không chỉ là cắt bớt trong từng cuộc trò chuyện.
- `n` phải là số nguyên ≥ 1. Ngày `--from` ở tương lai, trước khi Zalo ra đời, hoặc không đọc được thì quay về toàn bộ lịch sử, chứ không lặng lẽ thu hẹp khoảng thời gian.
- Cả hai định hình bản khôi phục từ điện thoại, nên truyền một trong hai cùng `--socket` sẽ bị từ chối thay vì lặng lẽ bỏ qua. `--messages-only` và `--shard-size` cũng vậy.
- Debounce "vừa đồng bộ xong" biết lần chạy trước lấy tới đâu. Chạy `--days 7` rồi mười phút sau chạy khôi phục toàn bộ thì vẫn chạy — vì bạn đang xin dữ liệu chưa có. Ngược lại (toàn bộ trước, rồi `--days 7`) vẫn bị bỏ qua vì thừa.
- Nếu trong khoảng đó không có gì, lệnh sẽ báo đúng như vậy thay vì đổ lỗi cho thông báo trên điện thoại.

### Bản khôi phục hoạt động thế nào

**Điện thoại của bạn chính là nguồn dữ liệu**, nên nó *bắt buộc* phải hiện thông báo — một lần chạy mà điện thoại im lặng nghĩa là không có gì được đồng bộ. Toàn bộ luồng đi qua một WebSocket Zalo duy nhất:

1. **Vòng conversation** (socket cmd 590) đánh thức điện thoại. Điện thoại hiện yêu cầu đồng bộ — hãy bấm **"ĐỒNG BỘ NGAY"**. Một lần bấm đó có hiệu lực cho cả phiên chạy.
2. **Các vòng message** tiếp theo, chia lô ≤30 cuộc trò chuyện mỗi lô (giới hạn của server). Chúng kế thừa xác nhận ở bước 1 nên bạn không bị hỏi lại.
3. Mỗi lô được tải về, giải mã bằng WASM `libzproto` của Zalo (tải và cache từ CDN Zalo ở lần chạy đầu), giải nén Zstd rồi decode protobuf.
4. Mỗi conversation id dạng ẩn danh được ánh xạ sang `threadId` số thật và tên, dựa trên danh sách bạn bè và nhóm, rồi ghi qua đúng code path mà `listen` dùng.
5. Các session được dispose (cmd 591), xoá banner đồng bộ trên điện thoại.

Luồng dữ liệu chỉ mang **liên kết** media chứ không mang file, nên sau khi lưu tin nhắn, lần chạy sẽ tải luôn file đính kèm. Ngắt giữa chừng cũng an toàn — `sync-media` sẽ tiếp tục từ những file còn thiếu — và `--messages-only` bỏ qua bước này.

Kết quả sẽ trông như:

```
Restored 8214 message(s) from 143 conversation(s) into the local cache.
Threads resolved to real ids/names: 139; unresolved (non-friend or OA): 4.
```

Cuộc trò chuyện với người chưa kết bạn, và các Official Account, có thể vẫn giữ id ẩn danh — không có tên cục bộ nào để ánh xạ.

### Khi dùng `--socket`

`--socket` mở WebSocket và xin **server** Zalo các tin cũ (cmd 510/511) thay vì hỏi điện thoại. **Đo được 2026-09-20: Zalo trả về rỗng**, nên thường không lấy được gì. Nó được giữ lại như một phép thử rẻ tiền, không phải bản khôi phục, và không hề liên hệ điện thoại. Nó từ chối chạy khi có daemon `listen`/`mcp` đang chạy — lúc đó hãy dùng `zalo-agent sync`.

### Quy tắc áp dụng cho mọi lần chạy

- Bản khôi phục cần một socket và ghi vào `zalo.db`. Nếu daemon `listen`/`mcp` đang chạy, **bạn không cần dừng nó** — bản khôi phục sẽ chạy trên chính socket của daemon đó, và daemon vẫn tiếp tục ghi lại tin nhắn trong suốt quá trình. Khi không có daemon nào chạy, lệnh tự chiếm `daemon.lock`. Trong cả hai trường hợp, điện thoại của bạn vẫn hiện lời nhắc xác nhận.
- Zalo chỉ cho một phiên web mỗi tài khoản, nên chạy lệnh này sẽ đăng xuất phiên Zalo Web trên trình duyệt.
- Nếu không có `--force`, debounce cục bộ sẽ trả về "already synced N ago" khi đã có một lần đồng bộ thành công trong vòng 1 giờ và không còn khoảng trống nào chờ xử lý — cố ý như vậy để bản khôi phục không ping lại điện thoại. Giống hệt việc bấm Sync hai lần trên Zalo Web.

## Tự động lấp khoảng trống

`listen` và `mcp start` ghi lại thời điểm kết nối/mất kết nối vào `sync_state`. Lúc khởi động và sau mỗi lần reconnect, nếu thời điểm kết nối cuối cùng đã cũ hơn ~30 giây, khoảng thời gian bị lỡ được ghi vào `sync_gaps` — rồi **được lấp ngay**, giống Zalo Web ở mỗi lần kết nối: daemon hỏi hàng đợi tin nhắn offline của Zalo ngay trên socket của mình để lấy mọi tin đến sau tin mới nhất đã lưu, và ghi phần lấy về theo kiểu chỉ thêm tin chưa có. Không cần bấm gì trên điện thoại, và việc ghi nhận tin mới vẫn tiếp tục trong suốt quá trình.

Khoảng trống chỉ được đóng đúng phần mà lần lấy bù đó phủ được. Phần nào không lấy lại được vẫn ở trạng thái chờ và được in ra kèm đúng lần chạy khôi phục nó từ điện thoại — `zalo-agent sync --from <YYYY-MM-DD>`, lấy mốc từ đầu khoảng trống — và một lần `sync` chạy xong sẽ đóng nó. `--no-self-heal` tắt việc lấy bù; khi đó khoảng trống chỉ được ghi nhận và báo cáo. Tool MCP `zalo_coverage` liệt kê những khoảng trống còn chờ. Xem [Lắng nghe](Lắng-Nghe).

## Đọc từ cache

```bash
zalo-agent msg history <threadId> -n 50            # Đọc từ zalo.db
zalo-agent msg history <threadId> -n 50 --no-cache # Buộc lấy trực tiếp; chỉ lưu những tin db chưa có
zalo-agent msg history <groupId> -t 1 -n 100       # Lịch sử nhóm
```

| Flag | Mặc định | Mô tả |
|------|----------|-------|
| `-t, --type <n>` | `0` | `0` = cá nhân, `1` = nhóm |
| `-n, --limit <n>` | `50` | Số tin gần nhất tối đa |
| `--scan <n>` | `2000` | Số tin thô tối đa được quét (chỉ áp dụng đường WebSocket) |
| `--from-msg-id <id>` | — | ID tin làm mốc để quét ngược về trước |
| `--timeout <ms>` | `15000` | Thời gian chờ phản hồi |
| `--no-cache` | `false` | Bỏ qua cache, lấy trực tiếp, và thêm những tin db chưa có (không bao giờ sửa dòng đã lưu) |

Với nhóm, lệnh hỏi kho tin nhắn đám mây của Zalo trước, giống Zalo Web khi mở một nhóm, rồi mới fallback sang WebSocket; tin nhắn cá nhân dùng WebSocket. **Cả hai chỉ lấy được tới lần đăng nhập này** (đo ngày 2026-09-30): kho đám mây giữ lại các tin cũ hơn — khi đó JSON có `filtered: true` — và luồng WebSocket cũng không lấy xa hơn. Với một lần đăng nhập mới, lịch sử cũ hơn chỉ có trong cache sau khi `zalo-agent sync` đã khôi phục nó.

Khi có daemon `listen`/`mcp` đang chạy, việc lấy trực tiếp và ghi vào cache diễn ra bên trong daemon, trên socket của nó, còn lệnh chỉ hiển thị kết quả. Nếu daemon không trả lời được, lệnh báo lỗi và không ghi gì, thay vì mở một phiên thứ hai.

## Chỉ một tiến trình được ghi

`daemon.lock` đảm bảo chỉ một tiến trình ghi vào `zalo.db` của mỗi tài khoản:

- Chạy `listen` hoặc `mcp start` lần thứ hai cho cùng tài khoản sẽ bị từ chối.
- Khi có daemon, `sync` và `msg history` giao phần việc trên socket và việc ghi cache cho daemon đó, thay vì tự mở phiên riêng.
- `logout` (mọi dạng) và `account remove` từ chối chạy khi lock còn được giữ, báo kèm PID.
- Lock cũ do tiến trình bị kill để lại (PID đã chết) sẽ được phát hiện và thu hồi tự động.

## Xóa cache

```bash
zalo-agent logout --delete-history   # Đăng xuất, đồng thời xóa zalo.db + media
zalo-agent logout --purge            # Xóa sạch mọi thứ của tài khoản này
zalo-agent account remove <ownerId>  # Tương tự, cho một tài khoản cụ thể
zalo-agent conv forget <threadId>    # Xóa bản sao cục bộ của một hội thoại (tin nhắn, media) mà vẫn đăng nhập
```

Mọi lần `logout` đều xóa credentials đã lưu. Xem [Đăng nhập & Đăng xuất](Đăng-Nhập-&-Đăng-Xuất) để so sánh đầy đủ. `conv forget` không bao giờ liên hệ Zalo — xem [Hội thoại](Hội-Thoại).

## Khi daemon chạy sync

Khi `listen` hoặc `mcp start` đang chạy, các giai đoạn dùng socket (`sync`, `msg history` và tool `zalo_sync`) chạy **bên trong daemon đó**, nên tiến trình được ghi vào `daemon.log` chứ không hiện trên terminal của bạn. Log cho thấy:

- `[sync:messages] started (days=90 …)`, mỗi giai đoạn một dòng kèm thời gian từ lúc bắt đầu (`+4m05s progress: batch 3/50 — …`), dòng `still running: +…, last progress … ago` mỗi phút, và `finished in …` hoặc `failed after …: <thông điệp> (code N)`. Tin nhắn live đến trong lúc đó được gộp lại, không liệt kê từng tin.
- `event loop was blocked for 6.2s while the messages stage was running`: tiến trình quá bận nên không trả lời được socket. Có thể kéo theo close 1006.
- Mỗi dòng `Disconnected` / `Connection closed` kết thúc bằng thời gian socket đã sống và giai đoạn nào đang chạy.
- Nếu restore mất socket, giai đoạn chờ tối đa 2 phút để daemon kết nối lại rồi yêu cầu lại các batch chưa về (tối đa 3 lần mỗi restore; Zalo có thể yêu cầu thêm một lần chạm trên điện thoại). Nếu daemon không quay lại, giai đoạn kết thúc với những gì đã có và log ghi rõ; `sync --from <date>` làm nốt phần còn lại.
- Tra cứu tên mà Zalo từ chối được ghi cùng mã và thông điệp của chính Zalo, thử lại với thời gian chờ tăng dần và dừng khi bị từ chối kéo dài; những tên chưa lấy được giữ nguyên là id đến lần restore sau. `ZALO_SYNC_NAME_REFRESH_MAX` (mặc định 500) giới hạn số tên DM không phải bạn bè được làm mới mỗi restore.

## Xem thêm

- [Lắng nghe](Lắng-Nghe) — daemon ghi dữ liệu vào cache
- [Tin nhắn](Tin-Nhắn) — `msg history` trong ngữ cảnh
- [Bảo mật](Bảo-Mật) — cấu trúc lưu trữ và quyền file
- [MCP Server (VN)](MCP-Server-(VN)) — `mcp start` ghi vào cùng `zalo.db`; chỉ buffer để polling của nó nằm trong bộ nhớ
