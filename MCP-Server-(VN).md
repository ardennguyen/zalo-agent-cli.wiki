# MCP Server (Tích hợp AI Agent)

Kết nối Claude Code (hoặc bất kỳ MCP client nào) với hội thoại Zalo. MCP server cung cấp 7 tools cho AI agent đọc, tìm kiếm, phân tích, và trả lời tin nhắn Zalo (kể cả lịch sử và media) theo thời gian thực.

> **Từ v1.2.0** · Yêu cầu Node.js 18+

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
zalo-agent mcp start --http 3847 --auth my-secret-token
```

MCP client kết nối: `POST http://your-vps:3847/mcp` với `Authorization: Bearer my-secret-token`.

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
| `zalo_get_messages` | Lấy tin nhắn từ buffer (polling theo cursor) | `threadId?`, `since`, `limit` |
| `zalo_send_message` | Gửi tin nhắn text đến thread | `threadId`, `text`, `threadType` (0=DM, 1=Nhóm) |
| `zalo_list_threads` | Liệt kê threads đang có trong buffer + số tin chưa đọc | `type` (dm/group/all) |
| `zalo_search_threads` | Tìm thread theo tên, fuzzy match không phân biệt dấu tiếng Việt | `query`, `type` (dm/group/all), `limit` |
| `zalo_mark_read` | Xóa tin nhắn trong buffer đến cursor | `cursor` |
| `zalo_get_history` | Lấy tin nhắn cũ hơn trực tiếp từ server Zalo (không chỉ buffer), tối đa ~2 tuần, có phân trang | `threadId`, `threadType`, `limit`, `lastMsgId?` |
| `zalo_view_media` | Mở (tự tải nếu chưa có) file media (ảnh/audio/video) từ một tin nhắn trong buffer | `messageId`, `threadId?`, `open` |

### Cơ chế Cursor

```
Lần 1:  zalo_get_messages()           → { messages: [...], cursor: 5, hasMore: false }
Lần 2:  zalo_get_messages(since: 5)   → chỉ tin nhắn mới sau cursor 5
Dọn:    zalo_mark_read(cursor: 5)     → xóa tin nhắn cũ khỏi buffer
```

### Tìm thread rồi lấy lịch sử

```
zalo_search_threads(query: "shop a")            → { results: [{ threadId, name, threadType, ... }] }
zalo_get_history(threadId: "...", threadType: 1) → { messages: [...], cursor: "<lastMsgId>", hasMore: true }
zalo_get_history(threadId: "...", threadType: 1, lastMsgId: "<cursor>") → trang tiếp theo, tin nhắn cũ hơn
```

`zalo_mark_read` áp dụng toàn cục, không theo từng thread: nó xóa tất cả tin nhắn trong buffer (mọi thread) tính đến cursor đã cho, không chỉ của một thread.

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

**Ring Buffer:** Lưu tin nhắn theo từng thread. Tự xóa theo thời gian (mặc định 2h) và kích thước (mặc định 500). Đọc theo cursor để polling tăng dần.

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
| `limits.bufferMaxAge` | `"2h"` | Tự xóa tin nhắn cũ hơn |
| `limits.bufferMaxSize` | `500` | Tối đa tin nhắn mỗi thread |

---

## Lệnh

```bash
# Local (stdio — cho Claude Code)
zalo-agent mcp start

# HTTP (cho VPS / remote agent)
zalo-agent mcp start --http 3847

# HTTP với xác thực
zalo-agent mcp start --http 3847 --auth your-secret-token

# Config riêng
zalo-agent mcp start --config /path/to/mcp-config.json
```

## Health Check (chế độ HTTP)

```bash
curl http://localhost:3847/health
# → {"status":"ok","uptime":123,"threads":5}
```

## Bảo mật

- **stdio:** Không cần auth (process local, cùng user)
- **HTTP:** Bearer token cho tất cả endpoint trừ `/health`
- **Reconnect:** Tự đăng nhập lại khi WebSocket đóng (trừ duplicate session = thoát)
- **Credentials:** Dùng lại session `zalo-agent` đã có (không cần đăng nhập thêm)
