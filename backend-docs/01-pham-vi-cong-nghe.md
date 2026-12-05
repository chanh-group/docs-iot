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
| Web/Android ↔ backend | REST + Bun native WebSocket | Tải dữ liệu ban đầu/lịch sử và nhận thay đổi |
| Xác thực | Session truyền thống | Admin cấp tài khoản con; không có đăng ký công khai |
| Vận hành | Docker Compose | Backend, PostgreSQL, Mosquitto; frontend/proxy tùy phương án nhóm |

Thư viện MQTT, validation, session, tạo OpenAPI và phiên bản cụ thể **chưa chốt**; chọn phiên bản tương thích Bun/Elysia/Drizzle và kiểm thử trước khi khóa phiên bản. Repo `backend-iot/` mới là khung Bun, chưa có các thành phần này.

## So với tài liệu gốc

Thiết kế này thay Node.js/Express bằng Bun/Elysia, Socket.IO bằng WebSocket native (hai giao thức không tương thích client), JWT bằng session, bỏ Zalo, và thay giữ 30 ngày bằng lưu toàn bộ lịch sử. Những thay đổi này cần nhóm duyệt, cập nhật contract và client; không tự coi tài liệu gốc đã sửa.

## Không làm quá mức

Một backend và một PostgreSQL đủ là điểm xuất phát cho quy mô này. WebSocket chỉ gửi khi có telemetry/event, không gửi liên tục theo tần số màn hình. REST phục vụ tải ban đầu và lịch sử; MQTT đã là kênh bất đồng bộ giữa node và server. Độ trễ dưới 2 giây trong tài liệu gốc tính từ **lúc node gửi** đến khi dashboard cập nhật trong mạng bình thường, không phải từ lúc điều kiện vật lý thay đổi: chu kỳ lấy mẫu 10 giây và cảm biến đều tạo thêm độ trễ.

## Phạm vi chưa được xác nhận

Quyền cụ thể tài khoản con, payload event/status và LWT, contract WebSocket, thông báo Android khi app đóng, contract command, giới hạn truy vấn, version package và cách quản lý ngưỡng cần nhóm quyết định. Chu kỳ telemetry 10 giây và stale sau hơn 30 giây đã chốt. Không thêm Zalo hoặc giả định WebSocket thay thế được push notification nền.
