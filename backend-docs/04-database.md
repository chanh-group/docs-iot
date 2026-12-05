# Database PostgreSQL

## Phạm vi và nguyên tắc

Thiết kế cho backend Bun/Elysia, Drizzle và PostgreSQL, quy mô 5–10 node (2 node thật). Trạng thái các phần khác nhau không đồng nhất: schema/API trong tài liệu không mặc nhiên đã triển khai. Cụ thể, backend đang triển khai lát cắt lưu `humidity_high` trong cùng transaction với reading; lát cắt này chưa được xác nhận hoàn tất hoặc triển khai. MQTT và các điểm chưa chốt xem [03-mqtt.md](03-mqtt.md).

Lưu toàn bộ lịch sử nhận hợp lệ **không thời hạn**: không tự xóa, TTL, chỉ giữ 30 ngày hay thay thế dữ liệu thô bằng dữ liệu tổng hợp. Đây là chính sách lưu trữ, không bảo đảm mọi phép đo đến được server: MQTT QoS 0, mất mạng hoặc lỗi DB có thể làm mất bản tin; gửi bù bền vững chưa chốt. Không ghi nhận thiếu dữ liệu như thể đã lưu đủ.

Thời gian ghi là thời gian server nhận bản tin; dùng `timestamptz`, lưu/trao đổi UTC, trả ISO 8601 có múi giờ (ví dụ `2026-01-02T03:04:05Z`). Khi hiển thị đổi sang múi giờ người dùng, ví dụ `Asia/Ho_Chi_Minh`. Dùng đồng hồ server đồng bộ NTP; không giả định thời điểm nhận là thời điểm đo.

## Các bảng đề xuất

Kiểu và ràng buộc dưới đây là thiết kế, không phải migration có sẵn. ID có thể dùng `bigint` hoặc UUID nhất quán; các khóa ngoại được index nếu phục vụ truy vấn. Không dùng xóa dây chuyền làm mất lịch sử; ưu tiên vô hiệu hóa node/user thay vì xóa.

| Bảng | Cột chính đề xuất | Mục đích và ràng buộc |
|---|---|---|
| `users` | `id`, `username`, `password_hash`, `role`, `is_active`, `created_at` | Username duy nhất; admin tạo account con. Hash mật khẩu bằng thuật toán phù hợp như Argon2id, không lưu mật khẩu thô; chỉ admin được tạo/quản lý tài khoản. Quyền cụ thể của account con cần chốt. |
| `sessions` | `id`, `user_id`, `token_hash`, `created_at`, `expires_at`, `revoked_at` | Session truyền thống phía server; token ngẫu nhiên, chỉ lưu hash, hết hạn và có thể thu hồi. FK tới `users`; tài khoản bị vô hiệu hóa không được dùng session. Cookie `HttpOnly`, `Secure` trên HTTPS, `SameSite` phù hợp; bảo vệ CSRF cho request thay đổi dữ liệu. Không lưu JWT làm thay thế session. |
| `nodes` | `node_id` PK, `name`, `location`, `is_active`, `last_seen_at` | Chỉ node đã đăng ký được ingest. `last_seen_at` là thời gian server nhận telemetry hợp lệ gần nhất. Theo contract thiết kế, chu kỳ telemetry 10 giây là hằng số. Chỉ coi telemetry có thể quan sát sau SUBACK subscribe telemetry thành công; reconnect/resubscribe, connection close hoặc offline là `unknown`. Khi subscription đã được xác nhận, quá 30 giây không có telemetry hợp lệ thì `stale`, không đồng nghĩa offline; node chưa từng có telemetry hợp lệ có trạng thái riêng (`no_telemetry`). Đây là semantics, không quyết định enum/cột DB hoặc cách kết hợp LWT; không suy ra node online chỉ từ `last_seen_at`. |
| `readings` | `id`, `node_id`, `temperature`, `humidity`, `gas`, `fan`, `buzzer`, `mode`, `state`, `sensor_ok`, `rssi`, `uptime`, `received_at` | Một bản ghi mỗi telemetry hợp lệ được nhận và ghi thành công. FK `node_id` → `nodes`; giữ đủ trường contract. `received_at` do server gán. `sensor_ok` hiện chỉ phản ánh DHT, không xác nhận gas/MQ-2 hợp lệ; payload chưa biểu diễn trạng thái gas warmup. Kiểu/nullability khi lỗi cảm biến và tập giá trị `mode`/`state` phải chốt với firmware; không tự đặt giá trị thay thế. |
| `thresholds` | `node_id` PK/FK, `hum_on`, `hum_off`, `temp_alarm`, `gas_alarm`, `interval_s`, `updated_at` | Cấu hình mong muốn/ghi nhận của từng node, **không chứng minh đã áp dụng**. `hum_off < hum_on`, kiểm tra miền an toàn; giá trị mặc định ví dụ 80, 70, 45, 1500, 10. Ý nghĩa cột và quyền chỉnh phụ thuộc quyết định hằng số/config bên dưới. |
| `alerts` | `id`, `node_id`, `type`, `value`, `status`, `created_at`, `acknowledged_at`, `acknowledged_by`, `resolved_at` | Lưu lịch sử cảnh báo; ví dụ loại ẩm cao, khí, nhiệt độ, offline, lỗi cảm biến. Ví dụ `offline` chưa chốt; `stale` telemetry không tự tạo kết luận hoặc alert offline. Với lát cắt humidity đang được triển khai, rule backend đã chốt: chỉ đánh giá khi `sensor_ok=true`, mở khi `humidity > 80%`, hồi phục khi `< 70%`; giá trị đúng ngưỡng hoặc nằm giữa giữ nguyên trạng thái. Các trạng thái `open`, `ack`, `resolved`, chống trùng/cooldown và cách lưu đầy đủ lịch sử chuyển trạng thái vẫn cần thiết kế phù hợp. Hợp đồng API ACK đã được duyệt: admin-only, `open` → `ack`, ACK lặp giữ nguyên `acknowledged_by`/`acknowledged_at` ban đầu, `resolved` trả `409`; đây là quyết định thiết kế, không khẳng định đã có API hoặc migration. |
| `commands` | `id`, `node_id`, `issued_by`, `payload` JSONB, `created_at`, `publish_status`, `published_at`, `error` | Audit yêu cầu lệnh và kết quả publish; FK tới node/user. Trạng thái ví dụ `pending`, `published`, `publish_failed` chỉ nói về publish, không phải thực thi. Không lưu secret trong payload/lỗi. |

Không xóa `readings`, `alerts` hoặc `commands` khi node/user bị vô hiệu hóa; thiết kế FK theo hướng `RESTRICT`/`NO ACTION` hoặc giữ bản ghi danh tính phù hợp. Ràng buộc `NOT NULL`, `CHECK`, `UNIQUE` và FK phải đồng bộ với validation ở ranh giới MQTT/API; không ép các enum chưa chốt thành constraint cứng. Với dữ liệu lỗi cảm biến, chốt cách biểu diễn và tính nullable trước khi tạo migration. Lát cắt đang triển khai không đồng nghĩa API alert, các loại alert khác hay firmware contract đã sẵn sàng.

## Cấu hình và an toàn

Tài liệu triển khai cũ đề xuất dashboard chỉnh `thresholds` và publish `config` retained. Chu kỳ telemetry đã chốt là 10 giây bằng hằng số; `interval_s` không điều chỉnh chu kỳ qua DB/MQTT/dashboard. Nếu còn giữ cột này vì tương thích contract cũ thì không dùng nó làm nguồn cấu hình chu kỳ. Cần chốt ngưỡng có cấu hình từ xa hay không, thứ tự ưu tiên khi retained config khác hằng số, và ý nghĩa `thresholds` là cấu hình mong muốn hay thông tin tham khảo. Không báo config đã áp dụng chỉ vì DB lưu hoặc MQTT publish thành công.

Quạt tự động theo hysteresis: ví dụ bật khi ẩm > 80%, tắt khi < 70%; không tự bật quạt chỉ vì có khói/khí. Thiết bị phải điều khiển và áp dụng giới hạn an toàn cục bộ khi mất server. `gas` không mặc định là ppm; MQ-2 cần làm nóng và hiệu chuẩn. Quy tắc cảnh báo backend không thay thế bảo vệ tại node.

## Ví dụ ghi và truy vấn

Khi nhận telemetry hợp lệ của `kho_A_01`, backend kiểm tra node đã đăng ký, topic/payload khớp và hợp lệ, gán `received_at` theo server rồi insert đủ các trường vào `readings`. Nếu ghi thất bại, báo lỗi/giám sát; không khẳng định đã lưu. `last_seen_at` nên cập nhật cùng giao dịch với bản ghi nếu định nghĩa là telemetry đã lưu thành công; cạnh tranh giữa nhiều bản tin cần tránh làm thời gian lùi.

Ví dụ SQL đọc trang lịch sử mới nhất (tham số minh họa):

```sql
SELECT id, node_id, temperature, humidity, gas, fan, buzzer,
       mode, state, sensor_ok, rssi, uptime, received_at
FROM readings
WHERE node_id = 'kho_A_01'
  AND received_at >= '2026-01-01T00:00:00Z'::timestamptz
  AND received_at <  '2026-01-02T00:00:00Z'::timestamptz
ORDER BY received_at DESC, id DESC
LIMIT 100;
```

Trang kế tiếp dùng cursor `(received_at, id)` của dòng cuối, thêm `AND (received_at, id) < ($cursor_time, $cursor_id)` với cùng filter và thứ tự. `id` phá hòa khi nhiều mẫu cùng thời điểm; khoảng `[from, to)` tránh trùng biên. Giới hạn kích thước trang phía server, validate khoảng thời gian/cursor; dùng tham số hóa thay vì ghép SQL. Cursor giúp tránh lệch trang khi dữ liệu mới đến, nhưng không tạo snapshot cố định khi có insert/backfill đồng thời. Cung cấp cursor tiếp theo qua API theo thiết kế sẽ chốt; ví dụ SQL không phải endpoint đã tồn tại.

## Index và dung lượng

- `readings (node_id, received_at DESC, id DESC)` phục vụ lịch sử theo node và cursor, đồng thời lấy mẫu mới nhất. PK `id` là index riêng.
- Đề xuất `alerts (node_id, created_at DESC, id DESC)` và `commands (node_id, created_at DESC, id DESC)` cho lịch sử theo node; index thêm theo filter thực tế sau khi đo truy vấn. `users.username` và `sessions.token_hash` cần unique index; index FK session/user nếu truy vấn hoặc thu hồi theo user.
- 10 node, mỗi 10 giây tạo khoảng **86.400 dòng/ngày**, tương đương khoảng **31,5 triệu dòng/năm**, chưa tính index, WAL và backup. Với 5 node là một nửa. Đây chỉ là ước lượng số dòng, không dự đoán dung lượng byte.
- Theo dõi dung lượng, tăng trưởng, hiệu năng, vacuum và backup; lập kế hoạch mở rộng đĩa. Có thể cân nhắc partition theo thời gian hoặc archive **vẫn truy cập được và không xóa lịch sử** khi có số liệu vận hành; chưa cần mặc định thêm TimescaleDB. Sao lưu định kỳ, kiểm tra khôi phục và lưu bản sao ngoài máy chủ. Backup không thay thế lưu trữ lịch sử đang phục vụ và không tự bảo đảm không mất dữ liệu giữa hai lần sao lưu.

## Phân biệt với tài liệu cũ

Kế hoạch trong `IoT - Triển khai.docx` dùng tên `sensor_logs`, JWT và giữ dữ liệu thô 30 ngày. Theo yêu cầu hiện tại, dùng tên đề xuất `readings`, session truyền thống và giữ lịch sử không thời hạn. Đây là thay đổi thiết kế, không phải migration hay tính năng đã chạy; nếu sau này có dữ liệu/schema cũ cần lập kế hoạch chuyển đổi riêng, không xóa dữ liệu.
