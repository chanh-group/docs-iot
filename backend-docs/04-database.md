# Database PostgreSQL

## Phạm vi và nguyên tắc

Thiết kế cho backend Bun/Elysia, Drizzle và PostgreSQL, quy mô 5–10 node (2 node thật). Trạng thái các phần khác nhau không đồng nhất: schema/API trong tài liệu không mặc nhiên đã triển khai. Cụ thể, code hiện lưu `humidity_high` cùng transaction với reading; việc code có mặt không xác nhận migration đã được apply hoặc service đã được deploy. MQTT và các điểm chưa chốt xem [03-mqtt.md](03-mqtt.md).

Lưu toàn bộ lịch sử nhận hợp lệ **không thời hạn**: không tự xóa, TTL, chỉ giữ 30 ngày hay thay thế dữ liệu thô bằng dữ liệu tổng hợp. Đây là chính sách lưu trữ, không bảo đảm mọi phép đo đến được server: MQTT QoS 0, mất mạng hoặc lỗi DB có thể làm mất bản tin; gửi bù bền vững chưa chốt. Không ghi nhận thiếu dữ liệu như thể đã lưu đủ.

Thời gian ghi là thời gian server nhận bản tin; dùng `timestamptz`, lưu/trao đổi UTC, trả ISO 8601 có múi giờ (ví dụ `2026-01-02T03:04:05Z`). Khi hiển thị đổi sang múi giờ người dùng, ví dụ `Asia/Ho_Chi_Minh`. Dùng đồng hồ server đồng bộ NTP; không giả định thời điểm nhận là thời điểm đo.

## Các bảng đề xuất

Các bảng/kiểu dưới đây là thiết kế nếu không ghi rõ trạng thái khác. FCM recipients đã chốt là admin và mọi user hiện có quyền đọc alert trên node (`read` hoặc `write` grant), tới từng thiết bị đã đăng ký; token/device schema và đăng ký/thu hồi (logout xóa đăng ký của thiết bị/session, login lại app đăng ký lại) vẫn là thiết kế, chưa implementation. Recipient ACL được kiểm tra tại thời điểm dispatch; endpoint đăng ký/xóa phải dùng HTTPS trong production. Working tree có migration `0005_alert_events`, `0006_access_grants` và `0007_alert_ack_users`; `0006_access_grants` tạo `app_users`, `node_permissions`, `user_sessions` (tách biệt với `admin_users`/`admin_sessions`), còn `0007_alert_ack_users` thêm `alerts.acknowledged_by_user_id` cùng FK tới `app_users` để lưu actor user của ACK. File/journal migration có trong working tree không chứng minh đã apply ở bất kỳ môi trường nào. ID có thể dùng `bigint` hoặc UUID nhất quán; các khóa ngoại được index nếu phục vụ truy vấn. Không dùng xóa dây chuyền làm mất lịch sử; ưu tiên vô hiệu hóa node/user thay vì xóa.

| Bảng | Cột chính đề xuất | Mục đích và ràng buộc |
|---|---|---|
| `app_users` | `id` UUID, `username`, `password_hash`, `is_active`, `created_at` | Được tạo bởi `0006_access_grants`; username unique. Không có cột role: user con tách khỏi `admin_users`. Admin tạo/quản lý qua routes auth; mật khẩu kiểm tra bằng `Bun.password` Argon2id. Disable đặt `is_active=false`; không xóa lịch sử/session. |
| `admin_sessions`, `user_sessions` | `id`, `user_id`, `token_hash`, `created_at`, `expires_at` | Hai bảng tách biệt. `0006_access_grants` tạo `user_sessions` với unique token hash và FK restrict tới `app_users`; session admin ở `admin_sessions`. Session thu hồi bằng xóa bản ghi khi logout/đăng nhập lại; schema không có `revoked_at`. Không lưu JWT. |
| `node_permissions` | `user_id`, `node_id`, `permission` | Được tạo bởi `0006_access_grants`; PK ghép `(user_id, node_id)`, permission CHECK `read`/`write`, FK restrict tới `app_users` và `nodes`. `write` được authorization service coi là bao gồm `read`; trong working tree, `write` còn cho phép ACK alert trên node đó. Các quyền command/config chưa chốt. Gán quyền upsert, revoke xóa hàng. |
| `nodes` | `node_id` PK, `name`, `location`, `is_active`, `last_seen_at` | Chỉ node đã đăng ký được ingest. `last_seen_at` là thời gian server nhận telemetry hợp lệ gần nhất. Theo contract thiết kế, chu kỳ telemetry 10 giây là hằng số. Chỉ coi telemetry có thể quan sát sau SUBACK subscribe telemetry thành công; reconnect/resubscribe, connection close hoặc offline là `unknown`. Khi subscription đã được xác nhận, quá 30 giây không có telemetry hợp lệ thì `stale`, không đồng nghĩa offline; node chưa từng có telemetry hợp lệ có trạng thái riêng (`no_telemetry`). Đây là semantics, không quyết định enum/cột DB hoặc cách kết hợp LWT; không suy ra node online chỉ từ `last_seen_at`. |
| `readings` | `id`, `node_id`, `temperature`, `humidity`, `gas`, `fan`, `buzzer`, `mode`, `state`, `sensor_ok`, `rssi`, `uptime`, `received_at` | Một bản ghi mỗi telemetry hợp lệ được nhận và ghi thành công. FK `node_id` → `nodes`; giữ đủ trường contract. `received_at` do server gán. `sensor_ok` hiện chỉ phản ánh DHT, không xác nhận gas/MQ-2 hợp lệ; payload chưa biểu diễn trạng thái gas warmup. Kiểu/nullability khi lỗi cảm biến và tập giá trị `mode`/`state` phải chốt với firmware; không tự đặt giá trị thay thế. |
| `thresholds` | `node_id` PK/FK, `hum_on`, `hum_off`, `temp_alarm`, `gas_alarm`, `interval_s`, `updated_at` | Cấu hình mong muốn/ghi nhận của từng node, **không chứng minh đã áp dụng**. `hum_off < hum_on`, kiểm tra miền an toàn; giá trị mặc định ví dụ 80, 70, 45, 1500, 10. Ý nghĩa cột và quyền chỉnh phụ thuộc quyết định hằng số/config bên dưới. |
| `alerts` | `id`, `node_id`, `type`, `value`, `status`, `created_at`, `acknowledged_at`, `acknowledged_by`, `acknowledged_by_user_id`, `resolved_at` | Lưu trạng thái hiện tại của cảnh báo; ví dụ loại ẩm cao, khí, nhiệt độ, offline, lỗi cảm biến. Ví dụ `offline` chưa chốt; `stale` telemetry không tự tạo kết luận hoặc alert offline. Rule humidity backend: chỉ đánh giá khi `sensor_ok=true`, mở khi `humidity > 80%`, hồi phục khi `< 70%`; giá trị đúng ngưỡng hoặc nằm giữa giữ nguyên trạng thái. Trong working tree, list alert được lọc tại SQL theo grant node: `read` và `write` xem alert của node được gán; ACK yêu cầu `write` trên node alert; admin xem/ACK toàn bộ. ACK chuyển `open` → `ack`, ACK lặp giữ nguyên actor/thời điểm ACK đầu tiên, `resolved` trả `409`. Migration `0007_alert_ack_users` thêm `acknowledged_by_user_id` FK tới `app_users` để lưu actor user; code và migration chưa được xác nhận deploy. Quyền `write` đối với command/config chưa chốt. |
| `alert_events` | `id`, `alert_id`, `node_id`, `transition`, `created_at` | Migration `0005_alert_events` tạo bảng ghi transition `opened`, `acknowledged`, `resolved`. Chỉ ghi transition được xử lý từ khi migration/code ghi event được áp dụng; migration không backfill từ các hàng `alerts` có sẵn, nên lịch sử không đầy đủ cho alert cũ/transition trước thời điểm đó. `created_at` là timestamp của thao tác ghi (đối với event do telemetry thì có thể là thời điểm nhận telemetry); không đảm bảo thứ tự commit giữa transaction. Identity `id` cũng không đại diện thứ tự commit. Không dùng timestamp hoặc ID làm watermark/replay cursor có ordering guarantee. Realtime WS hiện không cung cấp replay; client resync trạng thái qua REST. |
| `commands` | `id`, `node_id`, `issued_by`, `payload` JSONB, `created_at`, `publish_status`, `published_at`, `error` | Audit yêu cầu lệnh và kết quả publish; FK tới node/user. Trạng thái ví dụ `pending`, `published`, `publish_failed` chỉ nói về publish, không phải thực thi. Không lưu secret trong payload/lỗi. |
| `realtime_outbox` (tùy chọn mở rộng tương lai) | `id`, `event_type`, `aggregate_id`, `payload`, `created_at`, `published_at` | Không thuộc contract WS best-effort hiện tại và không phải yêu cầu của lát cắt môn học. Chỉ cần xem xét nếu sau này cần delivery/replay bền vững; đây không phải bảng đã triển khai. |

Các bảng lịch sử không được xóa dây chuyền khi node/user bị vô hiệu hóa; thiết kế FK theo hướng `RESTRICT`/`NO ACTION` hoặc giữ bản ghi danh tính phù hợp. Rollout: trước khi chạy backend có phân quyền alert và ACK user, apply migrations theo thứ tự đến `0007_alert_ack_users` qua migration runner của project; `0007` phụ thuộc schema `app_users` được tạo bởi `0006_access_grants`. Không chạy SQL migration thủ công song song với runner. QE xác nhận startup readiness fail khi thiếu `alerts.acknowledged_by_user_id` do migration `0007`; QE cũng xác nhận integration permission tests pass. Đây là kết quả kiểm thử, không xác nhận migration đã apply hoặc code đã deploy ở môi trường nào. Trước khi chạy code, apply migration theo runner và xác minh migration state của môi trường đích. Triển khai code không tự chứng minh migration đã chạy; backup và xác minh migration state/constraints trên môi trường trước khi bật traffic. Ràng buộc `NOT NULL`, `CHECK`, `UNIQUE` và FK phải đồng bộ với validation ở ranh giới MQTT/API; không ép enum chưa chốt thành constraint cứng. Với dữ liệu lỗi cảm biến, chốt biểu diễn và nullability trước migration. Migration `0005_alert_events` bổ sung bảng transition, nhưng không backfill lịch sử từ `alerts`; dữ liệu `alert_events` trước/ngoài thời gian ghi event không thể được giả định là đầy đủ. Bảng event không tự cung cấp replay: timestamp và identity ID không xác lập thứ tự commit. Quyết định realtime yêu cầu phát `open`/`ack`/`resolved`; contract hiện tại là best-effort, client resync trạng thái qua REST và không có replay/ordering guarantee. Outbox chỉ là hướng mở rộng nếu yêu cầu delivery bền vững được bổ sung sau này.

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
