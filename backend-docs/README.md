# Tài liệu backend hệ thống IoT kho lương thực

Bộ tài liệu thiết kế dành cho Nguyên và các thành viên tích hợp. Đây là **thiết kế dự kiến**, không khẳng định chức năng đã được triển khai. Các thay đổi so với `IoT - Triển khai.docx` cần PM, firmware, frontend và Android thống nhất trước khi coi là contract chính thức.

## Mục lục

1. [Phạm vi và công nghệ](01-pham-vi-cong-nghe.md)
2. [Kiến trúc và luồng hệ thống](02-kien-truc.md)
3. [Giao tiếp MQTT](03-mqtt.md)
4. [Thiết kế database](04-database.md)
5. [REST API](05-api.md)
6. [Session, phân quyền, Android native, WebSocket và kế hoạch FCM](06-auth-websocket.md)
7. [Quy tắc cảnh báo](07-canh-bao.md)
8. [Vận hành và kiểm thử](08-van-hanh-kiem-thu.md)
9. [Tổ chức code: DDD thực dụng với Elysia](09-to-chuc-code.md)
10. [Logging và tương quan sự kiện](10-logging.md)

## Những lựa chọn đã được Nguyên xác nhận

- Bun, TypeScript, ElysiaJS; PostgreSQL và Drizzle ORM.
- MQTT cho node; Bun native WebSocket cho realtime telemetry và alert (`open`/`ack`/`resolved`) trên web + Android thay Socket.IO. Lát cắt môn học trước mắt là browser: session auth, Origin check và ACL per-node; WS best-effort, REST resync, không cam kết replay/ordering. Native Bearer login/logout REST và `/ws/native` đã có trong source; Android app client chưa có và chưa xác nhận deploy. MQTT telemetry ingestion đã được nối vào application runtime và chỉ subscribe `granary/+/telemetry`; chưa subscribe `status`/`event` hay triển khai command/config. Push registration routes và FCM worker đã được nối vào startup, nhưng chỉ khi đồng thời cấu hình `FCM_PROJECT_ID` và `FCM_TOKEN_ENCRYPTION_KEY`. Khi FCM tắt, alert transitions vẫn enqueue `push_tasks` pending nên task có thể tích lũy. Source wiring không xác nhận broker, ADC/FCM live hoặc production deployment; FCM acceptance không bảo đảm delivery tới thiết bị.
- Admin tạo tài khoản con và đăng ký node; không tự đăng ký; xác thực session truyền thống thay JWT. Routes tạo user, grant/revoke/disable và quản lý node đã implement trong working tree; node read endpoints áp dụng quyền theo grant. Migration `0006_access_grants` là nền cho user/grant; migration `0007_alert_ack_users` bổ sung cột actor user cho ACK. Cả hai phải được apply theo thứ tự qua migration runner trước khi chạy code tương ứng; working tree chưa chứng minh đã deploy. `write` bao gồm `read` và hiện cho phép ACK alert theo node trong working tree; quyền command/config chưa chốt và threshold/command routes chưa có.
- Tổng 5–10 node, trong đó 2 node thật và các node còn lại giả lập; triển khai Docker Compose.
- Chu kỳ telemetry đã chốt: 10 giây, cấu hình bằng hằng số. Backend chỉ quan sát telemetry sau SUBACK subscribe telemetry thành công; reconnect/resubscribe, connection close hoặc offline là `unknown`. Sau SUBACK, quá 30 giây không có telemetry hợp lệ là `stale`, không đồng nghĩa node offline; node chưa có telemetry là `no_telemetry`. Realtime trong phạm vi môn học dùng browser WS best-effort và REST resync; outbox/replay không thuộc contract hiện tại.
- Backend tự đánh giá rule từ telemetry và nhận event firmware; bỏ Zalo, cảnh báo qua ứng dụng Android.
- Rule cảnh báo độ ẩm backend: chỉ đánh giá khi `sensor_ok=true` (trong contract hiện tại chỉ phản ánh DHT), mở khi `humidity > 80%`, hồi phục khi `< 70%`; code hiện lưu alert cùng transaction với reading. `sensor_ok` không xác nhận MQ-2/gas hợp lệ và payload chưa biểu diễn gas warmup. Có code/migration không xác nhận đã apply hoặc deploy.
- Theo code trong working tree; QE xác nhận integration permission tests pass, nhưng chưa xác nhận migration đã apply hoặc production deploy. Alert REST (`GET /api/alerts`, `PATCH /api/alerts/:id/ack`) áp dụng: `read`/`write` xem alert chỉ trên node được gán; `write` cho phép ACK trên node đó; admin toàn quyền. List được lọc tại SQL. ACK `open` → `ack`, lặp ACK giữ actor/thời điểm đầu, ACK `resolved` trả `409`. Migration `0007_alert_ack_users` lưu actor user và cần apply sau `0006_access_grants`, trước khi chạy code; QE xác nhận startup fail nếu thiếu cột này. Quyền `write` cho command/config chưa chốt. Browser realtime WS đã có implementation trong source; xem [06-auth-websocket.md](06-auth-websocket.md). Chưa xác nhận deploy.
- Giữ toàn bộ lịch sử, truy vấn theo khoảng thời gian như 1, 7, 30 ngày.
- Tổ chức code thiên về DDD thực dụng, interface và functional TypeScript; dùng Elysia thuần, áp dụng SOLID không OOP hóa.
- Logging có cấu trúc, ưu tiên thông tin hữu ích, request ID/correlation và hạn chế log dư thừa; Pino là lựa chọn đề xuất cần kiểm chứng trên Bun.

## Các điểm cần nhóm thống nhất

- Contract mới thay Node.js/Express, JWT, Socket.IO, Zalo và chính sách giữ 30 ngày trong tài liệu gốc. Thống nhất với PM, frontend, firmware và Android.
- Cách biểu diễn các trạng thái telemetry trong API/UI/DB và cách chuyển trạng thái sau reconnect cần thống nhất; các giá trị và ngưỡng đã chốt không quyết định schema hoặc giao thức.
- Payload cụ thể của `status`/LWT và `event`, quy tắc thời gian làm nóng MQ-2, ngưỡng hồi phục gas/nhiệt độ và xác nhận firmware có dùng cùng rule humidity hay không. API alert đã được duyệt theo hợp đồng thiết kế trong [05-api.md](05-api.md); các quyết định này không đồng nghĩa đã triển khai.
- Theo code trong working tree, phân quyền alert per-node là `read`/`write` xem alert của node có grant, `write` ACK alert của node đó, admin toàn quyền; integration permission tests được QE xác nhận pass, nhưng chưa xác nhận production deploy. Migration `0007_alert_ack_users` phải được apply sau `0006_access_grants`; có migration trong working tree không chứng minh môi trường đã chạy. Action `write` khác, đặc biệt command/config và giới hạn safety, vẫn chưa chốt; quyền node không đồng nghĩa quyền đăng ký node hoặc cấp tài khoản MQTT.
- Realtime trong phạm vi project: browser dùng session auth và Origin allowlist trước WS upgrade; server lọc theo ACL per-node. Gửi telemetry đã lưu và alert transition sau commit. Client lấy snapshot/resync qua REST; WS best-effort, có thể mất/lặp event, không có replay hoặc ordering guarantee. Đây không phủ nhận yêu cầu Android: native Bearer login/logout REST và `/ws/native` đã có trong source, nhưng Android app client chưa có/chưa xác nhận deploy. FCM registration routes và worker đã được nối vào startup khi đồng thời cấu hình `FCM_PROJECT_ID` và `FCM_TOKEN_ENCRYPTION_KEY`; nếu thiếu cả hai, routes/worker không chạy. Alert transitions enqueue `push_tasks` pending bất kể FCM config nên task có thể tích lũy khi worker tắt. FCM trigger đã chốt là transition thật `opened`, `acknowledged` hoặc `resolved`; ACK lặp không gửi thêm. Người nhận đã chốt là admin và mọi user hiện có quyền đọc alert trên node (`read` hoặc `write` grant), gửi tới từng thiết bị đã đăng ký; quyền được kiểm tra tại dispatch. Logout xóa đăng ký push của thiết bị/session, đăng nhập lại app đăng ký lại; API dùng HTTPS trong production. Payload/nội dung hiển thị chưa chốt. Source wiring không xác nhận ADC/runtime credentials, FCM live hoặc production deployment; FCM acceptance không bảo đảm delivery tới thiết bị. Credential/secret không được commit. Khi mở thông báo, app cần xác thực rồi fetch/resync qua REST.
- Migration `0005_alert_events` ghi transition mới, không backfill transition cũ; `0007_alert_ack_users` thêm FK actor user và phải apply trước khi chạy code ACK user. Migration có trong working tree không chứng minh đã apply/deploy.
- Lưu không thời hạn cần ước tính dung lượng, giám sát và sao lưu; truy vấn `from`/`to` và phân trang không thay thế chiến lược vận hành.
