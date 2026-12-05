# Tài liệu backend hệ thống IoT kho lương thực

Bộ tài liệu thiết kế dành cho Nguyên và các thành viên tích hợp. Đây là **thiết kế dự kiến**, không khẳng định chức năng đã được triển khai. Các thay đổi so với `IoT - Triển khai.docx` cần PM, firmware, frontend và Android thống nhất trước khi coi là contract chính thức.

## Mục lục

1. [Phạm vi và công nghệ](01-pham-vi-cong-nghe.md)
2. [Kiến trúc và luồng hệ thống](02-kien-truc.md)
3. [Giao tiếp MQTT](03-mqtt.md)
4. [Thiết kế database](04-database.md)
5. [REST API](05-api.md)
6. [Session, phân quyền và WebSocket](06-auth-websocket.md)
7. [Quy tắc cảnh báo](07-canh-bao.md)
8. [Vận hành và kiểm thử](08-van-hanh-kiem-thu.md)
9. [Tổ chức code: DDD thực dụng với Elysia](09-to-chuc-code.md)
10. [Logging và tương quan sự kiện](10-logging.md)

## Những lựa chọn đã được Nguyên xác nhận

- Bun, TypeScript, ElysiaJS; PostgreSQL và Drizzle ORM.
- MQTT cho node; Bun native WebSocket cho web và Android thay Socket.IO.
- Một admin tạo tài khoản con và đăng ký node; không tự đăng ký; xác thực session truyền thống thay JWT.
- Tổng 5–10 node, trong đó 2 node thật và các node còn lại giả lập; triển khai Docker Compose.
- Chu kỳ telemetry đã chốt: 10 giây, cấu hình bằng hằng số. Backend chỉ quan sát telemetry sau SUBACK subscribe telemetry thành công; reconnect/resubscribe, connection close hoặc offline là `unknown`. Sau SUBACK, quá 30 giây không có telemetry hợp lệ là `stale`, không đồng nghĩa node offline; node chưa có telemetry là `no_telemetry`. Không tạo tầng xử lý realtime phức tạp.
- Backend tự đánh giá rule từ telemetry và nhận event firmware; bỏ Zalo, cảnh báo qua ứng dụng Android.
- Đã chốt rule cảnh báo độ ẩm phía backend: chỉ đánh giá khi `sensor_ok=true` (trong contract hiện tại chỉ phản ánh DHT), mở khi `humidity > 80%`, hồi phục khi `< 70%`; backend đang triển khai lưu alert cùng transaction với reading. `sensor_ok` không xác nhận MQ-2/gas hợp lệ và payload chưa biểu diễn gas warmup. Đây chưa phải tính năng đã hoàn tất hoặc triển khai.
- Đã duyệt hợp đồng thiết kế slice đầu API alert: cả `GET /api/alerts` (filter/keyset pagination theo pattern readings) và `PATCH /api/alerts/:id/ack` chỉ admin; ACK `open` → `ack`, lặp lại thành công và giữ actor/thời điểm gốc, ACK `resolved` trả `409`; không có realtime. User-scoped alert access là thiết kế tương lai, chưa triển khai.
- Giữ toàn bộ lịch sử, truy vấn theo khoảng thời gian như 1, 7, 30 ngày.
- Tổ chức code thiên về DDD thực dụng, interface và functional TypeScript; dùng Elysia thuần, áp dụng SOLID không OOP hóa.
- Logging có cấu trúc, ưu tiên thông tin hữu ích, request ID/correlation và hạn chế log dư thừa; Pino là lựa chọn đề xuất cần kiểm chứng trên Bun.

## Các điểm cần nhóm thống nhất

- Contract mới thay Node.js/Express, JWT, Socket.IO, Zalo và chính sách giữ 30 ngày trong tài liệu gốc. Thống nhất với PM, frontend, firmware và Android.
- Cách biểu diễn các trạng thái telemetry trong API/UI/DB và cách chuyển trạng thái sau reconnect cần thống nhất; các giá trị và ngưỡng đã chốt không quyết định schema hoặc giao thức.
- Payload cụ thể của `status`/LWT và `event`, quy tắc thời gian làm nóng MQ-2, ngưỡng hồi phục gas/nhiệt độ và xác nhận firmware có dùng cùng rule humidity hay không. API alert đã được duyệt theo hợp đồng thiết kế trong [05-api.md](05-api.md); các quyết định này không đồng nghĩa đã triển khai.
- Tài khoản con được xem/điều khiển những node nào; quyền đăng ký node và cấp tài khoản MQTT là hai việc khác nhau.
- Contract WebSocket cho node status (sự kiện, payload, thời điểm phát) chưa chốt. Android nhận cảnh báo khi ứng dụng đóng hay chỉ khi đang kết nối cũng chưa chốt; WebSocket đơn thuần không đảm bảo thông báo nền, nếu cần phải chọn giải pháp push riêng.
- Lưu không thời hạn cần ước tính dung lượng, giám sát và sao lưu; truy vấn `from`/`to` và phân trang không thay thế chiến lược vận hành.
