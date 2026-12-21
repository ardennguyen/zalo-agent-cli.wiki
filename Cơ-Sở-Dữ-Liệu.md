# Cơ Sở Dữ Liệu (`db`)

Cache tin nhắn của mỗi tài khoản, `~/.zalo-agent-cli/accounts/<ownId>/zalo.db`, **được mã hóa khi lưu trữ** từ engine 3.0.0 (SQLCipher v4, khóa lấy từ keyring của tài khoản; xem [Bảo mật](Bảo-Mật)). `sqlite3`, `better-sqlite3`, DB Browser for SQLite và mọi bot mở file trực tiếp giờ đều nhận `file is not a database`, và `sqlite3 .backup` không còn tạo ra bản sao lưu dùng được. Các lệnh `db` đọc nó thay bạn.

- **Chỉ chạy cục bộ:** không đăng nhập, không mở socket (trừ khi lớp dkey cần đăng nhập để mở khóa, hoặc `--include-hidden` kiểm tra PIN).
- **An toàn khi daemon đang chạy:** mỗi lệnh đọc một ảnh chụp nhất quán qua write-ahead log của cơ sở dữ liệu; chỉ `purge` đi qua daemon đang giữ tài khoản.
- **Chỉ có trên CLI:** SQL thô và bản sao đã giải mã là công cụ của người vận hành, không phải của agent. MCP agent đọc qua `zalo_get_history` / `zalo_search_messages`; `zalo_profile` `usage` trả về đúng những gì `db usage` in ra.

> **Hỏi trước (engine 3.0.0):** `db export --plaintext` và `db purge` chỉ thực hiện khi có `-y, --yes`; `--dry-run` để xem trước, thiếu cả hai thì không ghi gì và lệnh thoát với mã 2. Xem [Xác nhận trước thao tác phá hủy](Home#xác-nhận-trước-thao-tác-phá-hủy).

| Lệnh | Mô tả |
|------|-------|
| `db query <sql> [-n, --limit <n>] [--include-hidden] [--pin-stdin]` | Chạy **một** câu lệnh chỉ đọc và in các dòng kết quả (phân cách bằng tab; `--json`: `{columns, rows, rowCount, truncated, ms}`) |
| `db backup -o, --out <file>` | Ghi một bản sao **mã hóa** đã kiểm tra (chỉ mở được bằng keyring và key provider của tài khoản này) |
| `db export -o, --out <file> [--plaintext \| --password \| --password-stdin] [--include-hidden] [--pin-stdin] [-y, --yes] [--dry-run]` | Chép cơ sở dữ liệu, không kèm hội thoại ẩn: mã hóa như `backup`, mã hóa dưới mật khẩu bạn chọn, hoặc giải mã với `--plaintext` (cần xác nhận) |
| `db verify [-T, --thread <threadId>] [--since <date> \| --last <period>]` | Kiểm tra mọi tin nhắn trong cache với row MAC của nó (phát hiện chỉnh sửa); thoát mã 1 nếu có phát hiện |
| `db usage` | Dung lượng của tài khoản (database, media, outbox), quy tắc hạn mức và thời hạn lưu giữ, và trạng thái |
| `db purge [--dry-run] [-y, --yes]` | Chạy ngay việc dọn theo hạn mức/thời hạn lưu giữ (media cũ nhất, rồi tin nhắn cũ nhất). Chỉ xóa, không hoàn tác được |

## Bên trong `zalo.db` có gì

Các bảng gồm `messages`, `threads`, `contacts`, `reactions`, `conv_state`, `board_items`, `reminders`, `cloud_items`, `sync_state`, `message_macs` và `user_aliases` (`PRAGMA table_list` liệt kê đủ). Listener, `sync`, phần tải của `msg history` và lượt quét cloud ghi vào nó; xem [Bộ nhớ đệm & Đồng bộ](Bộ-Nhớ-Đệm-&-Đồng-Bộ) để biết nó được lấp đầy thế nào. Media đã tải nằm bên cạnh, niêm phong từng file (đọc bằng `msg media`, xem [Tin nhắn](Tin-Nhắn)).

## `db query`

```bash
zalo-agent db query "SELECT threadId, COUNT(*) AS n FROM messages GROUP BY threadId ORDER BY n DESC" -n 20
zalo-agent db query "PRAGMA table_info(messages)" --json
```

- Mở cơ sở dữ liệu ở chế độ **chỉ đọc** (`query_only`). Bị từ chối trước khi chuẩn bị bất cứ thứ gì: câu lệnh không bắt đầu bằng `SELECT`, `WITH`, `VALUES` hoặc `EXPLAIN`; `INSERT` / `UPDATE` / `DELETE` / `CREATE` / `DROP` / `ALTER` / `VACUUM` / `ATTACH` và các lệnh tương tự ở bất kỳ đâu ngoài chuỗi ký tự; nhiều hơn một câu lệnh; mọi `PRAGMA` trừ vài lệnh đọc cấu trúc (`table_info`, `table_list`, `index_list`, `user_version`, `page_count`, …), nên `PRAGMA key` / `rekey` không bao giờ chạm tới bộ mã hóa; và các hàm vươn ra ngoài cơ sở dữ liệu (`load_extension`, `readfile`, `writefile`, các hàm riêng của bộ mã hóa, hàm row MAC).
- Mọi dòng câu lệnh trả về, trừ khi `--limit` giới hạn (engine 3.0.0; trước đây mặc định 1000 dòng); `truncated: true` cho biết còn nữa. Blob được in dạng `{"$blob": "<base64>"}` với `--json`. Thoát mã 1 khi bị từ chối hoặc lỗi SQL.

## `db backup`

```bash
zalo-agent db backup --out /var/backups/zalo/<ownId>-$(date +%F).db
```

Một ảnh chụp nhất quán (`VACUUM INTO`) dưới cùng khóa, được mở và kiểm tra (`quick_check`, số tin nhắn) trước khi đổi tên vào chỗ với quyền 0600. Lệnh không bao giờ ghi đè file có sẵn, và bản chép lỗi không để lại gì. **Bản sao chỉ mở được bằng `keyring.json` và key provider của tài khoản này: hãy sao lưu chúng cùng nhau.** Nó giữ cả hội thoại ẩn (nó là ảnh khôi phục; `query` và `export` lại loại chúng ra). `zalo-backup.timer` của fleet chạy lệnh này hằng đêm cho từng tài khoản (xem [Cài đặt VPS](Cài-Đặt-VPS)).

## `db export`

```bash
zalo-agent db export --out mine.zaexport --password        # hỏi hai lần ở dấu nhắc ẩn
printf '%s\n' "$EXPORT_PASSWORD" | zalo-agent db export --out mine.zaexport --password-stdin
zalo-agent db export --out mine.db --plaintext --yes       # đã giải mã: ai đọc được file là đọc được mọi tin nhắn
zalo-agent db export --out mine.db                         # mã hóa như backup, không kèm hội thoại ẩn
```

- **Hội thoại ẩn bị loại ra** trừ khi có `--include-hidden` kèm PIN hội thoại ẩn (dấu nhắc không hiện ký tự, hoặc `--pin-stdin`; không bao giờ là tham số). Các dòng của chúng bị xóa khỏi bản sao, rồi bản sao được dựng lại, nên không trang trống nào còn giữ chúng. `--json` ghi `hiddenChats: "excluded"` hoặc `"included"`.
- Mọi bản xuất có thêm hai bảng: `export_info` (định dạng, phiên bản, thời điểm, `hiddenChats`) và `export_hidden_threads` (các hội thoại ẩn có trong file, để khi nhập lại có thể ẩn chúng; không bao giờ có PIN hay hash của nó).
- **`--password` / `--password-stdin`**: bản sao đã giải mã rồi **mã hóa dưới mật khẩu bạn chọn** (ít nhất 8 ký tự; scrypt, rồi AES-256-GCM theo khúc 1 MiB). Mở được ở bất kỳ đâu bằng mật khẩu đó, không cần keyring. Định dạng file nằm trong [docs/security.md §7](https://github.com/ardennguyen/zalo-agent-cli/blob/main/docs/security.vi.md) của engine; lệnh nhập (import) sẽ có sau. Không dùng được `--password-stdin` cùng `--pin-stdin` (chỉ có một đầu vào chuẩn). Không kết hợp với `--plaintext`.
- **`--plaintext`**: đã giải mã, công cụ SQLite nào cũng mở được. Cần xác nhận như `account export`: thiếu `--yes` thì không ghi gì và thoát mã 2; `--dry-run` cho biết sẽ ghi gì. Cơ sở dữ liệu của chính tài khoản vẫn được mã hóa.
- Bản xuất tương tự được admin API trao cho CRM dưới dạng link tải có thời hạn (`POST /zalo/admin/export/<ownId>`; xem [Vận hành Fleet & CRM](Vận-Hành-Fleet-&-CRM)).

## `db verify`

```bash
zalo-agent db verify                    # mọi tin nhắn trong cache
zalo-agent db verify -T <threadId> --last 7d
```

Kiểm tra từng dòng tin nhắn với **row MAC** của nó (HMAC dưới khóa `row-mac` của tài khoản, được trigger duy trì cho mọi tiến trình ghi). In số `ok`, `changed` và `without a MAC` cùng 50 `msgId` lỗi đầu tiên; `--json`: `{checked, ok, bad, missing, oldKey, orphanMacs, seal, failures, ms, clean}`. **Thoát mã 1 khi có dòng lỗi.** Khoảng 7 giây cho 400.000 tin nhắn. `oldKey` đếm các dòng còn dưới khóa đã nghỉ (một lần `account security rekey` chưa xong: chạy lại nó). Dòng bị purge xóa thì MAC của nó cũng đi theo.

## `db usage` và `db purge`

```bash
zalo-agent db usage
zalo-agent db purge --dry-run   # những gì đã tới hạn
zalo-agent db purge --yes       # làm ngay
```

- `db usage`: cơ sở dữ liệu (số trang đang dùng, purge làm giảm ngay; file giữ nguyên kích thước), dung lượng media và outbox, quy tắc hạn mức và thời hạn lưu giữ đang áp dụng, trạng thái hạn mức (`ok` / `warn` / `over`, `overSince`, `purgeAt`) và lần purge gần nhất. Daemon `listen` / `mcp start` đang chạy tự đo lại các thư mục khi con số đã cũ hơn 10 phút (engine 3.17.0), nên tệp ghi ra bên cạnh nó (một lệnh `sync-media` chạy từ dòng lệnh) vẫn được tính mà không cần mở trang dung lượng. `account status` hiện cùng dòng dung lượng này, và `zalo_profile` `usage` của MCP trả về cùng object.
- `db purge`: xóa những gì [quy tắc hạn mức và thời hạn lưu giữ](Chính-Sách-&-Hạn-Mức) đã tới hạn, ngay bây giờ thay vì đợi lần kiểm tra kế tiếp của daemon (`retention.purgeEvery`, 6 giờ): media quá `retention.media`, tin nhắn quá `retention.messages`, các lần gửi webhook đã chết quá `retention.outboxDead`, và khi thời gian ân hạn của hạn mức (45 ngày) đã hết thì xóa media cũ nhất rồi tin nhắn cũ nhất cho tới khi dung lượng bằng hoặc dưới giới hạn. Vượt giới hạn mà còn trong thời gian ân hạn thì không xóa gì. Một lần purge nâng mốc lưu giữ, nên không lần `sync` hay `msg history` nào sau đó khôi phục lại những gì đã xóa. Lệnh chạy trong daemon đang giữ tài khoản nếu có, ngược lại chạy tại chỗ dưới `daemon.lock`. Với các tài khoản đã dừng trên máy fleet, `fleet purge` làm việc này theo timer ([Vận hành Fleet & CRM](Vận-Hành-Fleet-&-CRM)).

## Hội thoại ẩn và PIN

Khi tài khoản có hội thoại ẩn, `query` và `export` làm việc trên một ảnh chụp đã xóa mọi dòng của các hội thoại đó (tin nhắn, mục tìm kiếm, cảm xúc, row MAC, trạng thái hội thoại, bảng tin, nhắc hẹn, mục cloud), nên không câu SQL nào chạm tới chúng. Danh sách hội thoại ẩn lấy từ những gì listener và các lệnh hội thoại ẩn lưu trên máy này; khi chưa biết gì, lệnh đăng nhập một lần để đọc, và nếu thất bại thì không đọc gì (thoát mã 1). `--include-hidden` kiểm tra PIN như `conv hidden` (đăng nhập, hash PIN của Zalo, cùng cơ chế khóa: sau 6 lần sai, mỗi lần thử phải chờ lâu dần); PIN sai thì không đọc hay ghi gì (thoát mã 1), và nếu không có terminal mà cũng không có `--pin-stdin` thì thoát mã 2. Xem [Hội thoại](Hội-Thoại) và [Bảo mật](Bảo-Mật#hội-thoại-ẩn-và-pin-engine-300).
