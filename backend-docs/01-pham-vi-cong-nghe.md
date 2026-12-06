# 1. Phạm vi và công nghệ

## Bài toán

Mỗi khoang có node đo nhiệt độ và độ ẩm **không khí** bằng DHT22, mức khói/khí tương đối bằng MQ-2; node điều khiển quạt và buzzer tại chỗ. Backend nhận và lưu dữ liệu, cung cấp lịch sử, trạng thái, điều khiển và cảnh báo cho web/Android. MQ-2 không chứng minh có cháy; độ ẩm không khí không phải độ ẩm của hạt.

Quy mô dự kiến 5–10 node, 2 node thật, còn lại giả lập. Chu kỳ telemetry đã chốt là 10 giây bằng hằng số: khoảng 1 bản tin/giây cho 10 node, tức 86.400 bản ghi/ngày. Đây là ước tính telemetry đều đặn, chưa tính event, index và overhead DB. Trạng thái `stale` khi quá 30 giây không có telemetry hợp lệ; không suy ra node offline. Không cần Kafka, Redis, microservices hoặc time-series DB chỉ vì đây là IoT.

## Stack đã chọn

| Thành phần | Lựa chọn | Vai trò |
|---|---|---|
| Runtime | Bun + TypeScript | Chạy backend và WebSocket native |
| HTTP | ElysiaJS | REST API, middleware và tài liệu API theo thư viện phù hợp |
| Dữ liệu | PostgreSQL + Drizzle ORM | Lưu bền vững, schema/migration, truy vấn |
| Node ↔ backend | MQTT, Mosquitto | Telemetry, trạng thái, sự kiện, lệnh và cấu hình |
| Web/Android ↔ backend | REST + Bun native WebSocket | Tải dữ liệu ban đầu/lịch sử; realtime telemetry và vòng đời alert (`open`/`ack`/`resolved`) |
| Xác thực | Session truyền thống | Admin cấp tài khoản con; không có đăng ký công khai |
| Vận hành | Docker Compose | Backend, PostgreSQL, Mosquitto; frontend/proxy tùy phương án nhóm |

Thư viện MQTT, validation, session, tạo OpenAPI và phiên bản cụ thể **chưa chốt**; native Bearer login/logout REST và `/ws/native` đã có trong source, nhưng chưa có Android app client và chưa xác nhận deploy. Chọn phiên bản tương thích Bun/Elysia/Drizzle và kiểm thử trước khi khóa phiên bản. Repo `backend-iot/` đã có lát cắt admin auth, CRUD user/node một phần, grant/revoke quyền node và các route đọc node theo quyền; migration `0006_access_grants` có trong repo nhưng phải xác minh đã apply ở môi trường. MQTT telemetry ingestion được nối vào startup và subscribe `granary/+/telemetry`; không subscribe `status`/`event`. Push registration routes và FCM worker cũng được mount/khởi chạy khi cả `FCM_PROJECT_ID` và `FCM_TOKEN_ENCRYPTION_KEY` được cấu hình; nếu không, routes/worker không chạy nhưng alert transitions vẫn enqueue `push_tasks` pending. Đây là trạng thái source/composition, không xác nhận broker, ADC, FCM live hay production deployment đã hoạt động. Đây không phải toàn bộ backend đã hoàn tất. Browser WebSocket realtime có implementation trong source; xem contract và giới hạn tại [06-auth-websocket.md](06-auth-websocket.md).

## So với tài liệu gốc

Thiết kế này thay Node.js/Express bằng Bun/Elysia, Socket.IO bằng WebSocket native (hai giao thức không tương thích client), JWT bằng session, bỏ Zalo, và thay giữ 30 ngày bằng lưu toàn bộ lịch sử. Những thay đổi này cần nhóm duyệt, cập nhật contract và client; không tự coi tài liệu gốc đã sửa.

## Không làm quá mức

Một backend và một PostgreSQL đủ là điểm xuất phát cho quy mô này. WebSocket chỉ gửi khi có telemetry/event, không gửi liên tục theo tần số màn hình. REST phục vụ tải ban đầu và lịch sử; MQTT đã là kênh bất đồng bộ giữa node và server. Độ trễ dưới 2 giây trong tài liệu gốc tính từ **lúc node gửi** đến khi dashboard cập nhật trong mạng bình thường, không phải từ lúc điều kiện vật lý thay đổi: chu kỳ lấy mẫu 10 giây và cảm biến đều tạo thêm độ trễ.

## Phạm vi chưa được xác nhận

Yêu cầu sản phẩm là Bun native WebSocket cho realtime telemetry và alert (`open`, `ack`, `resolved`) trên web và Android. Lát cắt môn học trước mắt là browser: session auth, Origin allowlist và ACL per-node; client lấy snapshot/resync qua REST. WS best-effort, không có replay hoặc ordering guarantee. Native Bearer login/logout REST và `/ws/native` đã có trong source, nhưng chưa có Android app client và chưa xác nhận deploy. Push Android khi app nền/đóng vẫn là yêu cầu; registration routes và worker FCM đã được nối vào composition root khi đồng thời cấu hình `FCM_PROJECT_ID` và `FCM_TOKEN_ENCRYPTION_KEY`. Khi tắt FCM, routes/worker không chạy nhưng alert transitions vẫn enqueue `push_tasks` pending, có thể tích lũy. Source wiring không xác nhận runtime credential/ADC, FCM live delivery hay deployment; FCM acceptance cũng không đảm bảo thiết bị nhận push. Người nhận đã chốt là admin và mọi user hiện có quyền đọc alert trên node (`read` hoặc `write` grant), gửi tới từng thiết bị đã đăng ký của họ; quyền được đánh giá tại thời điểm dispatch. Logout xóa đăng ký push của thiết bị/session, lần đăng nhập lại app đăng ký lại; API đăng ký/xóa dùng HTTPS trong production. Trigger là transition thực `opened`, `acknowledged` hoặc `resolved`; ACK lặp không tạo thêm push. Payload/nội dung hiển thị vẫn chưa chốt; FCM không bảo đảm delivery, thời điểm hay exactly-once. Mọi credential/secret FCM phải được quản lý ngoài repo và không commit. Admin tạo tài khoản con và gán quyền theo từng node: mặc định `read` khi gán, `write` bao gồm `read`, chưa được gán thì deny. Code trong working tree lọc `GET /api/alerts` theo grant node trong SQL (`read`/`write`), yêu cầu `write` trên node alert cho `PATCH /api/alerts/:id/ack`, và cho admin bỏ qua lọc node. Đây là trạng thái source đã rà; QE xác nhận integration permission tests pass, nhưng không xác nhận migration đã apply hoặc production deploy. Migration `0007_alert_ack_users` bổ sung actor user cho ACK và phải được apply trước khi chạy code tương ứng. Mock ping có contract riêng: admin hoặc user có `write` trên node được gọi lệnh ping. Source `index.ts` nối route/service/client vào startup; migrations `0009_mock_ping_commands` và `0010_command_pong_deadline` cần apply. Integration tests dùng mock MQTT node không có hardware; không khẳng định firmware/Wokwi đã được kiểm thử hoặc production đã deploy. Mọi lệnh actuator và config cần quyền/safety contract riêng; không suy ra quyền điều khiển actuator từ mock ping. Các điểm còn cần làm rõ gồm payload event/status và LWT, Android app client/integration, payload/nội dung push và token rotation/invalid-token handling, safety contract cho command actuator/config, giới hạn truy vấn, version package và quản lý ngưỡng. Chu kỳ telemetry 10 giây và stale sau hơn 30 giây đã chốt.
