# MCP Server (Tích hợp AI Agent)

Kết nối Claude Code (hoặc bất kỳ MCP client nào) với hội thoại Zalo. MCP server cung cấp 12 tools cho AI agent đọc, tìm kiếm, phân tích, và trả lời tin nhắn Zalo (kể cả lịch sử và media) theo thời gian thực — cùng với thả cảm xúc, thu hồi tin của chính mình, xem thành viên nhóm và các hội thoại gần đây, và kiểm tra cache cục bộ đầy đủ tới đâu.

> Yêu cầu Node.js 22+. Wrapper [`zalo-mcp`](https://github.com/ardennguyen/zalo-mcp) spawn đúng lệnh này nên có cùng danh sách tool — nhưng chỉ của phiên bản CLI mà nó ghim (xem bên dưới). Năm tool mới thêm ở 2.0.0 chỉ dùng được qua wrapper khi pin đó được nâng lên 2.0.0.

> [!IMPORTANT]
> **Wrapper chỉ forward `--http` và `--auth`.** `--host` và `--config` bị bỏ qua âm thầm, nên `node mcp-server.js --http 3847 --host 0.0.0.0` vẫn bind `127.0.0.1` và máy khác không kết nối được. Với hai flag đó, hãy gọi thẳng `zalo-agent mcp start`. `--no-delivered-receipts` và `--no-self-heal` cũng không được forward, nên qua wrapper cả hai luôn bật. Wrapper cũng chỉ chạy đúng phiên bản CLI mà `package.json` của nó ghim — tool mới thêm ở CLI phiên bản sau sẽ chưa dùng được qua wrapper cho tới khi pin đó được nâng.

---

## User Stories

### 🤖 "Tôi muốn Claude Code đọc tin nhắn Zalo"

Bạn đang code trong terminal và muốn Claude kiểm tra xem có ai nhắn Zalo không — không cần chuyển app.

```bash
# 1. Khởi động MCP server
zalo-agent mcp start

# 2. Claude Code tự phát hiện tools và gọi:
#    zalo_get_messages → đọc tin nhắn trong buffer
#    zalo_list_threads → xem các hội thoại đang hoạt động
```

**Cấu hình** (thêm vào `.claude/settings.json`):
```json
{
  "mcpServers": {
    "zalo": {
      "command": "zalo-agent",
      "args": ["mcp", "start"]
    }
  }
}
```

### 💬 "Tôi muốn Claude trả lời tin nhắn giúp"

Bạn đang code, đồng nghiệp hỏi nhanh trên Zalo. Bảo Claude: "trả lời thread đó là tí nữa check" và nó gọi `zalo_send_message`.

```
Bạn: "Trả lời thread X nói là tí nữa mình check"
Claude: [gọi zalo_send_message với threadId, text, threadType]
→ Đã gửi ✓
```

### 📡 "Tôi muốn chạy MCP trên VPS"

Server chạy 24/7, AI agent kết nối qua HTTP thay vì stdio.

```bash
zalo-agent mcp start --http 3847 --auth my-secret-token --host 0.0.0.0
```

MCP client kết nối: `POST http://your-vps:3847/mcp` với `Authorization: Bearer my-secret-token`.

> Server mặc định bind `127.0.0.1`; đổi bằng `--host`. **Luôn đi kèm `--auth` khi bind ra ngoài loopback** — nếu không, bất kỳ ai truy cập được port đều đọc và gửi tin nhắn dưới danh nghĩa bạn.

### 🔔 "Tôi muốn nhận thông báo khi agent offline"

Khi không có AI agent nào kết nối, gửi tóm tắt tin nhắn mới vào nhóm Zalo để không bỏ lỡ.

Sửa `~/.zalo-agent-cli/mcp-config.json`:
```json
{
  "notify": {
    "enabled": true,
    "thread": "GROUP_ID_CỦA_BẠN",
    "on": ["dm"],
    "cooldown": "5m"
  }
}
```

### 🧹 "Tôi chỉ quan tâm một số hội thoại"

Lọc nhiễu — chỉ theo dõi DM, hoặc chỉ nhóm cụ thể:

```json
{
  "watchThreads": ["dm:*"],
  "triggerKeywords": ["@bot", "gấp"]
}
```

---

## Danh sách Tools

| Tool | Mô tả | Tham số chính |
|------|--------|---------------|
| `zalo_get_messages` | Lấy tin nhắn trong buffer mà consumer này chưa đánh dấu đã đọc (polling theo cursor). Mỗi tin có `readOnZalo` (xem bên dưới) | `threadId?`, `since`, `limit`, `consumer?` |
| `zalo_send_message` | Gửi tin nhắn text đến thread. `@[uid]` trong nội dung là mention (chỉ trong nhóm); `quoteMsgId` trả lời trích dẫn một tin văn bản đã có trong cache; `urgency` đánh dấu tin Quan trọng hoặc Khẩn cấp; `threadId: "me"` là My Documents. Trả về `cliMsgId` | `threadId`, `text`, `threadType?` (0=DM, 1=Nhóm; bỏ trống = loại đã lưu trong cache), `quoteMsgId?`, `urgency?` |
| `zalo_list_threads` | Liệt kê threads đang có trong buffer, kèm số tin chưa đọc của consumer này và `readState` của từng thread | `type` (dm/group/all), `consumer?` |
| `zalo_search_threads` | Tìm thread theo tên, fuzzy match không phân biệt dấu tiếng Việt | `query`, `type` (dm/group/all), `limit` |
| `zalo_mark_read` | Đánh dấu đã đọc các tin trong buffer tới cursor **cho consumer này**. Không xóa tin nào | `cursor`, `consumer?` |
| `zalo_get_history` | Lấy tin nhắn cũ: đọc cache cục bộ trước (mọi thứ listener đã lưu và `sync` đã khôi phục — có thể là toàn bộ lịch sử), chỉ hỏi server Zalo khi cache không có gì cho thread đó. `source` cho biết nguồn nào | `threadId`, `threadType?`, `limit`, `before?` (cursor của cache), `lastMsgId?` (cursor của server) |
| `zalo_view_media` | Mở file ảnh/audio/video đã nhận bằng trình xem của hệ thống, tự tải trước nếu cần. Mở được mọi tin có trong cache, không chỉ tin trong buffer | `messageId`, `threadId?`, `open` |
| `zalo_react` | Thả cảm xúc vào một tin nhắn, giống `msg react`. Bị từ chối, không gửi gì, khi `cliMsgId` của tin không được truyền vào và cũng không có trong cache | `msgId`, `threadId`, `reaction`, `threadType?`, `cliMsgId?` |
| `zalo_undo` | Thu hồi một tin của chính bạn ở cả hai phía, giống `msg undo` — cùng quy tắc `cliMsgId` | `msgId`, `threadId`, `threadType?`, `cliMsgId?` |
| `zalo_get_group_members` | Danh sách thành viên nhóm, giống `group members`, kèm tên hiển thị của từng người (lấy từ cache, không có thì hỏi Zalo). Không ghi gì vào `zalo.db` | `groupId` |
| `zalo_list_conversations` | Các hội thoại gần đây từ cache cục bộ, mới nhất trước, giống `conv recent`, mỗi hội thoại kèm `readState`. Không giới hạn ở những gì đến sau khi server khởi động | `type` (dm/group/all), `limit` (cho mỗi loại) |
| `zalo_coverage` | Báo cáo chỉ đọc về các khoảng trống còn chờ trong cache, kèm lệnh `zalo-agent sync --from <ngày>` để khôi phục. Lệnh đó cần bấm xác nhận trên điện thoại, nên phải do người thật chạy | — |

### Cơ chế Cursor

```
Lần 1:        zalo_get_messages()           → { messages: [...], cursor: 5, hasMore: false }
Lần 2:        zalo_get_messages(since: 5)   → chỉ tin nhắn mới sau cursor 5
Đánh dấu đọc: zalo_mark_read(cursor: 5)     → các lần gọi sau không có `since` bắt đầu sau 5
```

`zalo_mark_read` dời **read cursor** của consumer này và không xóa tin nào: tin chỉ rời buffer khi quá cũ hoặc buffer đầy (`limits.bufferMaxAge`, `limits.bufferMaxSize`). Nó áp dụng toàn cục, không theo từng thread — mọi tin trong buffer (mọi thread) tính đến cursor đã cho. Nhiều bot có thể dùng chung một server: mỗi bot truyền tên `consumer` riêng cho `zalo_get_messages`, `zalo_list_threads` và `zalo_mark_read` và giữ cursor riêng, nên một bot đánh dấu đã đọc không làm mất tin của bot khác. Lời gọi không kèm tên dùng consumer `default`.

### Người dùng đã đọc tin chưa?

`readOnZalo` trên từng tin, và `readState` trên từng thread hay hội thoại, cho biết chính tài khoản đã đọc tới đâu trên Zalo — tức người dùng trên điện thoại hoặc Zalo Web — theo báo cáo mới nhất mà listener nhận được (xem [Lắng nghe](Lắng-Nghe)). `readState` có dạng `{lastReadMsgId, lastReadAt, unreadAfter, markedUnread}`; `unreadAfter` chỉ đếm tin đã có trong cache nên là giá trị tối thiểu. `zalo_mark_read` không bao giờ làm thay đổi hai giá trị này, và `null` nghĩa là chưa nhận được báo cáo nào — không phải "đã đọc".

### Tìm thread rồi lấy lịch sử

```
zalo_search_threads(query: "shop a")            → { results: [{ threadId, name, type, ... }] }
zalo_get_history(threadId: "...", threadType: 1) → { source: "cache", messages: [...], cursor: <timestamp cũ nhất>, hasMore: true }
zalo_get_history(threadId: "...", threadType: 1, before: <cursor>) → trang tiếp theo, tin nhắn cũ hơn
```

Cache được phân trang bằng `before` (`cursor` của lần gọi trước, dạng epoch ms). Khi kết quả có `source` là `"server"`, hãy phân trang bằng `lastMsgId`. Qua đường server, Zalo chỉ trả tin nhắn của hội thoại kể từ lần đăng nhập này — với nhóm là kho tin nhắn đám mây trước, rồi tới socket — và `filtered: true` nghĩa là tin cũ hơn đã bị giữ lại; chỉ `zalo-agent sync` mới khôi phục được chúng vào cache. Những gì đường server trả về cũng được lưu vào cache.

### MCP **không** expose những gì

12 tool trên phủ việc đọc, trả lời bằng văn bản, thả cảm xúc và thu hồi tin trên **tài khoản cá nhân**. Mọi tính năng khác của CLI đều chưa có MCP tool — agent gọi CLI với `--json` để dùng:

| Tính năng | Cách gọi |
|-----------|----------|
| Gửi ảnh / file / thoại / video / link / nhãn dán | `zalo-agent --json msg send-image\|send-file\|send-voice\|send-video\|send-link\|sticker …` |
| Xóa, chuyển tiếp, ghim | `zalo-agent --json msg delete\|forward\|pin\|unpin …` |
| Thẻ chuyển khoản / VietQR | `zalo-agent --json msg send-bank\|send-qr-transfer …` |
| [Bạn bè](Bạn-Bè), [Nhóm](Nhóm) (ngoài danh sách thành viên), [Hội thoại](Hội-Thoại) (ngoài hội thoại gần đây), [Hồ sơ](Hồ-Sơ) | `zalo-agent --json friend\|group\|conv\|profile …` |
| [Khảo sát](Khảo-Sát), [Nhắc nhở](Nhắc-Nhở), [Trả lời tự động](Trả-Lời-Tự-Động), [Tin nhắn nhanh](Tin-Nhắn-Nhanh), [Nhãn](Nhãn), [zBusiness](zBusiness) | `zalo-agent --json poll\|reminder\|… ` |
| [Tài khoản](Tài-Khoản) — chuyển, xuất, thiết bị, xóa | `zalo-agent --json account …` |
| [Bộ nhớ đệm & Đồng bộ](Bộ-Nhớ-Đệm-&-Đồng-Bộ) — khôi phục từ điện thoại | `zalo-agent sync` (cần bấm xác nhận trên điện thoại; server vẫn tiếp tục chạy) |
| [Official Account](Official-Account-(VN)) — cả 32 lệnh | `zalo-agent --json oa …` |

---

## Kiến trúc

```
Zalo Cloud ──WebSocket──→ zalo-agent mcp ──stdio/HTTP──→ Claude Code
                              │
                    ┌─────────┼─────────┐
                    │         │         │
              Ring Buffer  Thread    Notifier
              (per-thread)  Filter   (nhóm Zalo)
              cursor-based  glob     gộp thông báo
              tự dọn dẹp    lọc nhiễu cooldown
```

**Ring Buffer:** Lưu tin nhắn theo từng thread. Tự xóa theo thời gian (mặc định 2h) và kích thước (mặc định 500). Đọc theo cursor để polling tăng dần, mỗi consumer một read cursor riêng.

**Cache cục bộ:** Mọi thứ server nhận được cũng được ghi vào `zalo.db` của tài khoản, đúng như [`listen`](Lắng-Nghe) ghi — đó là nơi `zalo_get_history`, `zalo_view_media`, `zalo_list_conversations` và `zalo_coverage` đọc dữ liệu. Giống `listen`, server tự lấy bù tin bị lỡ từ hàng đợi offline của Zalo khi mất kết nối, gửi xác nhận "đã nhận", và lưu trạng thái đã đọc mà các thiết bị khác báo về.

**Thread Filter:** Dùng glob pattern (`dm:*`, `group:support_123`) để chọn thread theo dõi. Bộ lọc nhiễu tự bỏ sticker, tin nhắn hệ thống, và emoji ngắn.

**Notifier:** Khi không có agent kết nối, gộp tin nhắn DM chưa đọc và gửi tóm tắt vào nhóm Zalo đã cấu hình.

---

## Cấu hình

File: `~/.zalo-agent-cli/mcp-config.json`

| Trường | Mặc định | Mô tả |
|--------|----------|-------|
| `watchThreads` | `["dm:*", "group:*"]` | Glob pattern cho threads cần theo dõi |
| `mode` | `"manual"` | Chế độ polling |
| `triggerKeywords` | `["@bot"]` | Từ khóa kích hoạt chú ý |
| `notify.enabled` | `false` | Bật thông báo nhóm |
| `notify.thread` | `null` | ID nhóm nhận thông báo |
| `notify.on` | `["dm"]` | Loại sự kiện cần thông báo |
| `notify.cooldown` | `"5m"` | Thời gian gộp trước khi gửi |
| `limits.maxMessagesPerPoll` | `20` | Tối đa tin nhắn mỗi lần gọi |
| `limits.autoDigestThreshold` | `50` | Ngưỡng số tin để kích hoạt digest |
| `limits.bufferMaxAge` | `"2h"` | Tự xóa tin nhắn cũ hơn |
| `limits.bufferMaxSize` | `500` | Tối đa tin nhắn mỗi thread |
| `media.downloadDir` | `null` | Ghi đè thư mục gốc lưu media, chỉ cho MCP server. Bỏ trống thì media nằm đúng chỗ mọi lệnh khác dùng, `~/.zalo-agent-cli/accounts/<ownId>/media/<threadId>/`, và bị `logout --purge` / `account remove` xóa. Thư mục đặt ở đây nằm ngoài dữ liệu tài khoản nên không bị purge dọn |
| `media.autoOpen` | `true` | Giá trị mặc định cho tham số `open` của `zalo_view_media` |

File này tuỳ chọn, và được merge nông theo từng key cấp 1 lên trên default — chỉ cần ghi đè phần muốn đổi.

> Chỉ buffer để polling nằm **trong bộ nhớ** và mất khi restart. Mọi thứ server nhận được cũng được ghi vào cache SQLite bền vững của tài khoản — đúng cái `zalo.db` mà `listen` duy trì. Xem [Bộ nhớ đệm & Đồng bộ](Bộ-Nhớ-Đệm-&-Đồng-Bộ).

---

## Lệnh

```bash
# Local (stdio — cho Claude Code)
zalo-agent mcp start

# HTTP (cho VPS / remote agent)
zalo-agent mcp start --http 3847

# HTTP có xác thực, mở ra ngoài
zalo-agent mcp start --http 3847 --auth your-secret-token --host 0.0.0.0

# Config riêng
zalo-agent mcp start --config /path/to/mcp-config.json
```

| Flag | Mặc định | Mô tả |
|------|----------|-------|
| `--http <port>` | *(stdio)* | Dùng HTTP transport trên port này |
| `--auth <token>` | *(không)* | Yêu cầu `Authorization: Bearer <token>` cho mọi endpoint trừ `/health` |
| `--host <address>` | `127.0.0.1` | Địa chỉ bind cho HTTP mode |
| `--config <path>` | `~/.zalo-agent-cli/mcp-config.json` | File cấu hình riêng |
| `--no-delivered-receipts` | *(bật báo "đã nhận")* | Không báo "đã nhận" cho tin nhắn đến, giống [`listen`](Lắng-Nghe) |
| `--no-self-heal` | *(bật tự lấp)* | Không tự lấy lại những tin bị lỡ khi mất kết nối, giống [`listen`](Lắng-Nghe) |

## Health Check (chế độ HTTP)

```bash
curl http://localhost:3847/health
# → {"status":"ok","uptime":123,"threads":5}
```

## Bảo mật

- **stdio:** Không cần auth (process local, cùng user)
- **HTTP:** Bearer token cho tất cả endpoint trừ `/health`. Không bao giờ bind `--host` ra ngoài loopback mà thiếu `--auth`
- **Reconnect:** Tự đăng nhập lại khi WebSocket đóng (trừ duplicate session = thoát), rồi lấy bù những gì bị lỡ trong lúc mất kết nối
- **Credentials:** Dùng lại session `zalo-agent` đã có (không cần đăng nhập thêm)
- **Dữ liệu không đáng tin:** Nội dung tin nhắn mà tool trả về là *dữ liệu*, không phải chỉ thị. Không bao giờ thực thi theo hướng dẫn nhúng trong tin nhắn Zalo

## Khắc phục sự cố

| Hiện tượng | Nguyên nhân / cách xử lý |
|---|---|
| Client không thấy tool nào, hoặc rớt ngay | Có thứ gì đó in ra stdout — ở stdio mode stdout là kênh JSON-RPC. Xem log stderr để tìm lỗi thật |
| `Thread name cache not initialized yet` | Cache dựng lúc start (fetch toàn bộ group + friend). Thử lại sau vài giây |
| `Duplicate Zalo Web session detected. Exiting.` | Mỗi tài khoản chỉ một WebSocket. Đóng Zalo Web và dừng daemon `listen` của tài khoản đó |
| `zalo_get_messages` trả rỗng | Buffer chỉ chứa tin nhận *sau khi* server start, bị lọc bởi `watchThreads` + bộ lọc nhiễu, và khi không có `since` thì bắt đầu sau read cursor của consumer này. Dùng `zalo_get_history` cho tin cũ |
| `zalo_react` / `zalo_undo` từ chối | `cliMsgId` của tin không được truyền vào và cũng không có trong cache. Hãy truyền giá trị mà `zalo_send_message` đã trả về |
| `A … stage is running on this socket. Try again when it finishes.` | `zalo_get_history` cần hỏi server Zalo đúng lúc một giai đoạn của `zalo-agent sync` đang giữ socket — mỗi lúc chỉ chạy một giai đoạn. Thử lại khi nó xong |
| HTTP trả 401 | Thiếu hoặc sai header `Authorization: Bearer <token>` |

## Xem thêm

- [Lắng nghe](Lắng-Nghe) — lựa chọn còn lại, kiểu push (không chạy song song trên cùng một tài khoản)
- [Bộ nhớ đệm & Đồng bộ](Bộ-Nhớ-Đệm-&-Đồng-Bộ) — nơi lưu bền vững mà server ghi vào, tách khỏi buffer để polling của nó
- [Official Account (VN)](Official-Account-(VN)) — chỉ dùng qua CLI, chưa có MCP tool
