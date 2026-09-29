# Bộ Nhớ Đệm & Đồng Bộ

Từ v2.0, `zalo-agent` lưu một bộ nhớ đệm SQLite riêng cho từng tài khoản. Đây là thứ giúp `msg history` trả về nhiều hơn ~20 tin nhắn mà API Zalo cho, và là nơi `sync-mobile` lấp đầy sau thời gian mất kết nối.

## Vị trí lưu trữ

```
~/.zalo-agent-cli/accounts/<ownId>/
├── zalo.db        # SQLite (WAL) — tin nhắn, thread, danh bạ, bookkeeping đồng bộ
├── media/<threadId>/  # Toàn bộ media đã tải, đặt tên <YYYY-MM-DD-HH-MM>_<đuôi msgId>_<tên>.<ext>
├── sync/          # RSA sync keys
└── daemon.lock    # Giữ trong khi daemon `listen` đang chạy
```

> [!NOTE]
> **Chỉ còn một thư mục media, dùng chung cho mọi bộ tải.** `listen`, `msg`, `sync-media` và `zalo_view_media` của [MCP server](MCP-Server-(VN)) đều đi qua cùng một code path và lưu vào cây thư mục theo tài khoản ở trên, chia theo `threadId`. `media.downloadDir` trong `mcp-config.json` ghi đè đường dẫn này — và bất cứ nơi nào bạn trỏ ra ngoài thư mục tài khoản sẽ **không** bị `logout --purge` hay `account remove` dọn.

Các bảng trong `zalo.db`:

| Bảng | Nội dung |
|------|----------|
| `messages` | `msgId`, `threadId`, `senderId`, `senderName`, `text`, `timestamp`, `type`, `raw_data`, `localPath`, `has_attachment` |
| `threads` | `threadId`, `type`, `name`, `lastUpdate`, `sync_timestamp` |
| `contacts` | `userId`, `name`, `phone` |
| `sync_state` | Key/value: `lastConnectedAt`, `lastDisconnectedAt`, `lastFullSyncAt`, … |
| `sync_gaps` | Khoảng thời gian có thể đã thiếu tin (`fromTs`, `toTs`, `reason`, `status`) — tương ứng khái niệm "MissingMessageRange" của Zalo Web |

## Cái gì ghi vào cache

**`zalo-agent listen`** — mọi tin nhắn nhận được đều ghi vào `zalo.db`, và ảnh/audio/video đính kèm được tải về `media/`. Đây là nguồn chính làm cache lớn dần. Xem [Lắng nghe](Lắng-Nghe).

**`zalo-agent sync-mobile --transfer`** — bản khôi phục thật sự. Nó kéo lịch sử từ **điện thoại** của bạn về và ghi vào `zalo.db`.

```bash
zalo-agent sync-mobile --transfer            # Khôi phục toàn bộ lịch sử từ điện thoại (xác nhận 1 lần)
zalo-agent sync-mobile --transfer --days 30  # ...chỉ 30 ngày gần nhất — ít cuộc trò chuyện hơn, nhanh hơn nhiều
zalo-agent sync-mobile --transfer --force    # ...bỏ qua debounce "vừa đồng bộ xong"
zalo-agent sync-mobile                       # Probe phía server — thường rỗng, không đụng điện thoại
zalo-agent sync-mobile --wait 60             # Cho phép lâu hơn mức mặc định 30 giây
zalo-agent sync-mobile --legacy              # Endpoint đã khai tử — thử 1 lần, không lấy được gì
```

| Flag | Mặc định | Tác dụng |
|------|----------|----------|
| `-t, --transfer` | tắt | **Bản khôi phục thật.** Lấy lịch sử từ điện thoại qua transfer-sync-v2 |
| `-F, --force` | tắt | Bỏ qua debounce "đã đồng bộ trong vòng 1 giờ qua" |
| `-d, --days <n>` | toàn bộ lịch sử | Chỉ khôi phục *n* ngày gần nhất. Bắt buộc đi kèm `--transfer` |
| `-L, --legacy` | tắt | Thử endpoint `pull_mobile_msg` đã khai tử, đúng một lần |
| `-w, --wait <s>` | `30` | Giới hạn thời gian mỗi giai đoạn (`--transfer` nâng sàn lên 180s để chờ xác nhận trên điện thoại) |

### Chọn khoảng thời gian với `--days`

Mặc định `--transfer` khôi phục **mọi thứ từ 2024-01-01** — chính cái sàn đó giúp CLI vượt qua giới hạn 14/30 ngày mà Zalo Web yêu cầu. Với một tài khoản bận rộn, đó là khoảng 1500 cuộc trò chuyện và chừng 50 vòng message, nên sẽ mất một lúc.

`--days <n>` giới hạn yêu cầu lại:

```bash
zalo-agent sync-mobile --transfer --days 7    # tuần vừa rồi
zalo-agent sync-mobile --transfer --days 90   # quý vừa rồi
```

- Khoảng thời gian áp dụng cho **cả vòng conversation lẫn các vòng message**, nên cửa sổ ngắn sẽ trả về ít cuộc trò chuyện hơn, gửi ít lô hơn và kết thúc sớm hơn nhiều — không chỉ là cắt bớt trong từng cuộc trò chuyện.
- `n` phải là số nguyên ≥ 1. Giá trị vượt quá mốc 2024-01-01 thì đơn giản là bằng mặc định.
- Cần đi kèm `--transfer`; ở các đường đi khác thì cờ này vô nghĩa, nên CLI từ chối thay vì lặng lẽ bỏ qua.
- Debounce "vừa đồng bộ xong" biết lần chạy trước lấy tới đâu. Chạy `--days 7` rồi mười phút sau chạy khôi phục toàn bộ thì vẫn chạy — vì bạn đang xin dữ liệu chưa có. Ngược lại (toàn bộ trước, rồi `--days 7`) vẫn bị bỏ qua vì thừa.
- Nếu trong khoảng đó không có gì, lệnh sẽ báo đúng như vậy thay vì đổ lỗi cho thông báo trên điện thoại.

### `--transfer` hoạt động thế nào

**Điện thoại của bạn chính là nguồn dữ liệu**, nên nó *bắt buộc* phải hiện thông báo — một lần chạy mà điện thoại im lặng nghĩa là không có gì được đồng bộ. Toàn bộ luồng đi qua một WebSocket Zalo duy nhất:

1. **Vòng conversation** (socket cmd 590) đánh thức điện thoại. Điện thoại hiện yêu cầu đồng bộ — hãy bấm **"ĐỒNG BỘ NGAY"**. Một lần bấm đó có hiệu lực cho cả phiên chạy.
2. **Các vòng message** tiếp theo, chia lô ≤30 cuộc trò chuyện mỗi lô (giới hạn của server). Chúng kế thừa xác nhận ở bước 1 nên bạn không bị hỏi lại.
3. Mỗi lô được tải về, giải mã bằng WASM `libzproto` của Zalo (tải và cache từ CDN Zalo ở lần chạy đầu), giải nén Zstd rồi decode protobuf.
4. Mỗi conversation id dạng ẩn danh được ánh xạ sang `threadId` số thật và tên, dựa trên danh sách bạn bè và nhóm, rồi ghi qua đúng code path mà `listen` dùng.
5. Các session được dispose (cmd 591), xoá banner đồng bộ trên điện thoại.

Kết quả sẽ trông như:

```
Restored 8214 message(s) from 143 conversation(s) into the local cache.
Threads resolved to real ids/names: 139; unresolved (non-friend or OA): 4.
```

Cuộc trò chuyện với người chưa kết bạn, và các Official Account, có thể vẫn giữ id ẩn danh — không có tên cục bộ nào để ánh xạ.

### Khi không có `--transfer`

Đường mặc định mở WebSocket và xin **server** Zalo các tin cũ (cmd 510/511). **Đo được 2026-09-20: Zalo trả về rỗng**, nên thường không lấy được gì. Nó được giữ lại như một phép thử rẻ tiền, không phải bản khôi phục. Đường này không hề liên hệ điện thoại.

Cơ chế chuyển từ điện thoại sang PC (`pull_mobile_msg`) đã bị Zalo **khai tử** — vẫn gọi được qua `--legacy`, chỉ thử đúng một lần, có ping điện thoại, và gần như chắc chắn không tìm thấy gì.

### Quy tắc áp dụng cho mọi đường

- Lệnh cần một socket và ghi vào `zalo.db`. Nếu daemon `listen`/`mcp` đang chạy, **bạn không cần dừng nó** — lệnh đồng bộ sẽ chạy trên chính socket của daemon đó, và daemon vẫn tiếp tục ghi lại tin nhắn trong suốt quá trình. Khi không có daemon nào chạy, lệnh tự chiếm `daemon.lock`. Trong cả hai trường hợp, điện thoại của bạn vẫn hiện lời nhắc xác nhận.
- Zalo chỉ cho một phiên web mỗi tài khoản, nên chạy lệnh này sẽ đăng xuất phiên Zalo Web trên trình duyệt.
- Nếu không có `--force`, debounce cục bộ sẽ trả về "already synced N ago" khi đã có một lần đồng bộ thành công trong vòng 1 giờ và không còn khoảng trống nào chờ xử lý — cố ý như vậy để `--transfer` không ping lại điện thoại. Giống hệt việc bấm Sync hai lần trên Zalo Web.

## Tự động lấp khoảng trống

`listen` ghi lại thời điểm kết nối/mất kết nối vào `sync_state`. Lúc khởi động và sau mỗi lần reconnect, nếu thời điểm kết nối cuối cùng đã cũ hơn ~30 giây, nó tự thử backfill.

> [!WARNING]
> **Đường đi tự động đó vẫn gọi endpoint đã bị khai tử nên hiện không lấy được gì.** Nó báo `legacy-retired` rồi đi tiếp. Việc trỏ nó sang `--transfer` vẫn đang là công việc dang dở. Sau khi mất kết nối thật sự, hãy chạy `zalo-agent sync-mobile --transfer` thủ công và xác nhận thông báo trên điện thoại.

## Đọc từ cache

```bash
zalo-agent msg history <threadId> -n 50            # Đọc từ zalo.db
zalo-agent msg history <threadId> -n 50 --no-cache # Buộc lấy trực tiếp và cập nhật lại db
zalo-agent msg history <groupId> -t 1 -n 100       # Lịch sử nhóm
```

| Flag | Mặc định | Mô tả |
|------|----------|-------|
| `-t, --type <n>` | `0` | `0` = cá nhân, `1` = nhóm |
| `-n, --limit <n>` | `50` | Số tin gần nhất tối đa |
| `--scan <n>` | `2000` | Số tin thô tối đa được quét (chỉ áp dụng đường WebSocket) |
| `--from-msg-id <id>` | — | ID tin làm mốc để quét ngược về trước |
| `--timeout <ms>` | `15000` | Thời gian chờ phản hồi |
| `--no-cache` | `false` | Bỏ qua cache, lấy trực tiếp, và ghi phần mới vào db |

Nhóm thử REST API trước rồi fallback sang WebSocket; tin nhắn cá nhân dùng WebSocket.

## Chỉ một tiến trình được ghi

`daemon.lock` đảm bảo chỉ một tiến trình ghi vào `zalo.db` của mỗi tài khoản:

- Chạy `zalo-agent listen` lần thứ hai cho cùng tài khoản sẽ bị từ chối.
- `account remove` và `logout --purge` dừng lại khi lock còn được giữ, báo kèm PID.
- Lock cũ do tiến trình bị kill để lại (PID đã chết) sẽ được phát hiện và thu hồi tự động.

## Xóa cache

```bash
zalo-agent logout --delete-history   # Xóa zalo.db + media, giữ credentials
zalo-agent logout --purge            # Xóa sạch mọi thứ của tài khoản này
zalo-agent account remove <ownerId>  # Tương tự, cho một tài khoản cụ thể
```

Xem [Đăng nhập & Đăng xuất](Đăng-Nhập-&-Đăng-Xuất) để so sánh đầy đủ.

## Xem thêm

- [Lắng nghe](Lắng-Nghe) — daemon ghi dữ liệu vào cache
- [Tin nhắn](Tin-Nhắn) — `msg history` trong ngữ cảnh
- [Bảo mật](Bảo-Mật) — cấu trúc lưu trữ và quyền file
- [MCP Server (VN)](MCP-Server-(VN)) — lưu ý: buffer của MCP nằm **trong bộ nhớ**, tách biệt với `zalo.db`
