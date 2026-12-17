# IoT — tài liệu triển khai

Bộ tài liệu này mô tả **mục tiêu mới**, không phải các chức năng đã triển khai. `iot-new` được xây dựng lại độc lập, không yêu cầu tương thích API, database hay dữ liệu của `backend-iot`.

## Phạm vi

- Một admin quản lý user, node và quyền user–node trên web `rbac-iot`.
- User đăng nhập Android, xem node được cấp quyền và dữ liệu lịch sử; nhận cảnh báo và điều khiển node.
- Backend lưu dữ liệu node theo thời gian, quản lý quyền, session và lịch sử cảnh báo.
- Stack: **Bun, ElysiaJS, PostgreSQL cloud, Drizzle và MQTT**; backend chạy trên Raspberry Pi cùng LAN với firmware. Không Redis, không JWT.
- Chỉ dùng HTTP và MQTT, **không WebSocket**. HTTP có thể polling hoặc long polling khi cần; không yêu cầu realtime cho dashboard.

## Kiến trúc

```mermaid
flowchart TD
    Admin[Admin] --> Web[rbac-iot]
    Web -->|HTTP| Backend[iot-new backend]
    User[User] --> App[Android app]
    App -->|HTTP: session, node, dữ liệu| Backend
    App -->|MQTT: lệnh| Broker[MQTT broker]
    Node[IoT node] -->|MQTT: telemetry, cảnh báo| Broker
    Broker -->|MQTT: lệnh| Node
    Broker -->|MQTT: cảnh báo| App
    Broker -->|MQTT: telemetry, cảnh báo, sự kiện lệnh| Backend
    Backend -->|HTTP/DB| DB[(PostgreSQL cloud)]
```

- Telemetry hiển thị trong app phải được backend lưu bền vững trước, sau đó app lấy qua HTTP.
- Cảnh báo app nhận trực tiếp qua MQTT là best effort; app và backend nhận độc lập nên cảnh báo có thể tới app trước khi lưu hoặc không được lưu. Phương án backend làm relay là một lựa chọn nếu cần, chưa chốt; xem [phase 3](03-dieu-khien-canh-bao.md).
- MQTT không dùng TLS theo quyết định hiện tại vì broker, backend Pi và firmware hoạt động trong cùng LAN. Broker vẫn cần xác thực và ACL theo topic, đặc biệt khi app kết nối trực tiếp: chỉ cho phép app truy cập node user được cấp quyền. Backend subscribe/ghi nhận sự kiện không chặn được app gửi trực tiếp tới broker; relay qua backend là phương án thay thế nếu muốn backend nằm trên đường truyền.
- Thiết kế ưu tiên đơn giản: chấp nhận mất lệnh/sự kiện khi có lỗi, không yêu cầu retry hay hàng đợi bền vững.

## Các phase

1. [Nền tảng, session và phân quyền](01-nen-tang-va-phan-quyen.md): tạo backend, admin, user, node và quyền truy cập.
2. [Dữ liệu IoT](02-du-lieu-iot.md): MQTT ingestion, lưu telemetry, HTTP truy vấn và cấu hình chu kỳ gửi.
3. [Điều khiển và cảnh báo](03-dieu-khien-canh-bao.md): lệnh MQTT, ghi nhận sự kiện, cảnh báo realtime và lịch sử.

Cấu trúc code nên theo **feature** như `backend`, không sao chép cấu trúc của `backend-iot`: handler cho HTTP, service cho nghiệp vụ, repository cho lưu trữ khi cần; kết nối MQTT/DB tách khỏi nghiệp vụ. Chỉ thêm lớp và file khi có ích, không bắt buộc mọi feature có đủ boilerplate.

## Ngoài phạm vi và rủi ro

Không chuyển dữ liệu cũ, không Zalo/FCM, không WebSocket, không Redis, không cơ chế retry. MQTT trực tiếp chỉ best effort: không bảo đảm Android nhận cảnh báo khi app bị hệ điều hành dừng hoặc mất kết nối. Nếu kiểm thử cho thấy foreground/background không đáp ứng, phương án backend về sau vẫn chưa chốt. MQTT không TLS là lựa chọn cho LAN, không phải khẳng định phù hợp khi đưa broker ra ngoài LAN.
