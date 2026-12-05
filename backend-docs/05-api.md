# 05. REST API

## Phạm vi và trạng thái

Đây là tài liệu thiết kế, **không phải mô tả tính năng đã triển khai**: `backend-iot/index.ts` hiện chỉ là chương trình Bun mẫu. Các đường dẫn trong bảng hợp đồng cũ lấy từ kế hoạch trong `IoT - Triển khai.docx`; phương thức, tham số và ý nghĩa cơ bản được giữ làm điểm xuất phát. Payload, mã trạng thái, quyền chi tiết và các endpoint bổ sung bên dưới là **đề xuất chưa chốt**, cần backend, web, Android và firmware thống nhất trước khi triển khai. Không tự coi ví dụ là hợp đồng đã ổn định.

Định hướng mới thay thế kế hoạch cũ ở các điểm: Bun + Elysia, Drizzle + PostgreSQL; session truyền thống thay JWT; Bun native WebSocket thay Socket.IO; web và Android là client; cảnh báo trên Android thay Zalo; giữ lịch sử không giới hạn thời gian theo yêu cầu. Mô hình một admin tạo tài khoản con và node, không có đăng ký công khai. Quy mô dự kiến 5–10 node, mỗi node gửi khoảng 5–10 giây/lần qua MQTT; REST không phải giao thức telemetry của node.

## Hợp đồng cũ và hướng sử dụng

| Phương thức và đường dẫn cũ | Mục đích | Ghi chú thiết kế mới |
|---|---|---|
| `POST /api/auth/login` | Đăng nhập | Session cookie thay JWT; không trả JWT. |
| `GET /api/nodes` | Danh sách node, trạng thái và số liệu mới nhất | Chỉ trả node được phép xem. |
| `GET /api/nodes/:id/latest` | Số liệu mới nhất | Quy ước khi chưa có dữ liệu cần chốt. |
| `GET /api/nodes/:id/readings?from=&to=&interval=` | Lịch sử, có thể gom theo khoảng | Cần phân trang; `interval` và cách tổng hợp chưa chốt. |
| `GET /api/alerts?node_id=&status=&from=&to=` | Danh sách cảnh báo | Chỉ trả cảnh báo của node được phép xem; nên phân trang. |
| `PATCH /api/alerts/:id/ack` | Xác nhận cảnh báo | Ack chỉ ghi nhận đã xem/tiếp nhận, không tự chứng minh nguy hiểm đã hết. |
| `GET /api/nodes/:id/thresholds` | Xem ngưỡng | Theo quyền node. |
| `PUT /api/nodes/:id/thresholds` | Cập nhật ngưỡng và publish config | Kiểm tra giá trị; lưu server không chứng minh node đã áp dụng. |
| `POST /api/nodes/:id/command` | Gửi lệnh quạt/buzzer | Publish MQTT không xác nhận tác động vật lý. |
| `GET /api/health` | Kiểm tra sống cho healthcheck | Không tiết lộ bí mật; phân biệt liveness và readiness nếu cần. |

Các route bổ sung **đề xuất, chưa chốt**: `POST /api/users`, `POST /api/nodes`; cần thiết kế thêm cập nhật/vô hiệu hóa tài khoản, cấp quyền node và cấp hoặc thu hồi thông tin MQTT. `POST /api/auth/logout` và `GET /api/auth/me` đã được triển khai cho lát cắt admin browser same-origin; chi tiết, giới hạn và chính sách Origin xem [06-auth-websocket.md](06-auth-websocket.md). Không có `POST /api/auth/register` công khai. Cần chốt định danh node, schema user con và vòng đời cấp quyền trước khi khóa contract. Mật khẩu node/MQTT không dùng chung với session người dùng.

## Xác thực, quyền và lỗi

Dùng HTTPS, session phía server và cookie; chi tiết đăng nhập, CSRF, Android và WebSocket xem [06-auth-websocket.md](06-auth-websocket.md). Đề xuất `admin` quản lý tài khoản con, node, quyền truy cập, ngưỡng và lệnh; `user` chỉ xem node được cấp và cảnh báo liên quan. Quyền ack, đổi ngưỡng và điều khiển của tài khoản con **chưa chốt**; mặc định từ chối cho đến khi có chính sách cụ thể. Kiểm tra quyền trên server cho từng node, alert và mỗi thao tác, không dựa vào việc ẩn nút trên UI. Quy tắc cấp quyền node cho `user` chưa chốt.

Đề xuất lỗi nhất quán theo định dạng cũ:

```json
{"error":{"code":"FORBIDDEN","message":"Bạn không có quyền thực hiện thao tác này."}}
```

Đề xuất `400` cho dữ liệu/tham số sai, `401` khi chưa đăng nhập hoặc session hết hạn, `403` khi không đủ quyền hay CSRF không hợp lệ, `404` khi tài nguyên không tồn tại hoặc không muốn tiết lộ tài nguyên ngoài quyền, `409` khi xung đột, `429` khi vượt giới hạn và `500` cho lỗi nội bộ; mã chi tiết và chính sách `403`/`404` cần chốt. Không trả stack trace, mật khẩu, session ID hay thông tin MQTT trong lỗi hoặc log.

## Ví dụ hợp đồng đề xuất — chưa chốt

Các ví dụ JSON dưới đây minh họa một phương án, không khẳng định server đã hỗ trợ. Thời gian dùng ISO 8601 UTC. `id` và cách biểu diễn số liệu cần thống nhất với schema thực tế.

### Đăng nhập và danh sách node

`POST /api/auth/login`:

```json
{"username":"admin","password":"mat-khau-vi-du"}
```

Khi thành công, response đặt cookie session qua `Set-Cookie`; body đề xuất:

```json
{"user":{"id":"u1","username":"admin","role":"admin"}}
```

`GET /api/nodes` có thể trả:

```json
{"items":[{"id":"kho_A_01","name":"Kho A 01","status":"online","last_seen":"2026-12-03T08:00:00Z","latest":{"temperature":32.5,"humidity":78.2,"gas":820,"fan":0,"buzzer":0,"state":"NORMAL","created_at":"2026-12-03T08:00:00Z"}}]}
```

### Lịch sử không giới hạn thời gian

Không tự xóa hoặc tổng hợp thay thế dữ liệu thô theo chính sách 30 ngày trong tài liệu cũ. Không giới hạn thời gian lưu là mục tiêu chính sách, **không phải cam kết dung lượng vô hạn**: cần theo dõi tăng trưởng, dung lượng đĩa, backup, phục hồi, chi phí và phương án mở rộng trước khi hết chỗ; dữ liệu đã mất không tự khôi phục. Ở 5–10 node và chu kỳ 5–10 giây, ước tính khoảng 43.200–172.800 bản ghi/ngày, chưa tính index và backup.

Đề xuất `GET /api/nodes/kho_A_01/readings?from=2026-12-01T00:00:00Z&to=2026-12-02T00:00:00Z&limit=100`; khoảng thời gian `[from, to)`, thứ tự `created_at DESC, id DESC`. Dùng keyset cursor opaque chứa cặp `(created_at, id)` để xử lý trùng timestamp; index PostgreSQL phù hợp `(node_id, created_at DESC, id DESC)`. Ràng buộc cursor với node, bộ lọc, thứ tự và interval; kiểm tra/từ chối cursor sai hoặc không tương thích. Giới hạn `limit` có mặc định và trần do server chốt; không tải toàn bộ lịch sử vào một response. Lấy trang tiếp bằng cùng bộ lọc và `cursor` từ response:

```json
{"items":[{"id":"r102","node_id":"kho_A_01","temperature":32.5,"humidity":78.2,"gas":820,"created_at":"2026-12-01T12:00:00Z"}],"next_cursor":"cursor-opaque-vi-du"}
```

`next_cursor: null` nghĩa là hết trang. Cursor không phải snapshot: bản ghi mới có thể xuất hiện sau khi bắt đầu duyệt; nếu cần xuất dữ liệu nhất quán phải chốt cơ chế snapshot riêng. `interval` tổng hợp phục vụ biểu đồ là tùy chọn chưa chốt: phải xác định các giá trị hợp lệ, phép tính, ranh giới bucket, timezone, phân trang và cách xử lý khoảng trống; không thay thế dữ liệu thô. Cũng cần chốt giới hạn khoảng truy vấn và xử lý timestamp không hợp lệ.

### Cảnh báo, ngưỡng và lệnh

`PATCH /api/alerts/a1/ack` đề xuất trả:

```json
{"id":"a1","node_id":"kho_A_01","status":"ack","acknowledged_by":"u1","acknowledged_at":"2026-12-03T08:01:00Z"}
```

Cần chốt trạng thái, hành vi ack lặp, ai được ack và cách chuyển `resolved`. `PUT /api/nodes/kho_A_01/thresholds` ví dụ toàn bộ cấu hình:

```json
{"hum_on":80,"hum_off":70,"temp_alarm":45,"gas_alarm":1500,"interval_s":10}
```

Server cần xác thực kiểu, phạm vi, `hum_on > hum_off` và giới hạn phù hợp firmware; đây chỉ là giá trị minh họa, ngưỡng khí phải hiệu chuẩn. Cần chốt đơn vị, validation, lỗi MQTT và trạng thái đồng bộ với node. Không tự bật quạt khi phát hiện khói; điều khiển an toàn vẫn do firmware và thiết kế an toàn quyết định.

`POST /api/nodes/kho_A_01/command`:

```json
{"fan":"auto","buzzer_mute":true}
```

Ví dụ response `202 Accepted` **đề xuất** chỉ khi backend đã nhận yêu cầu để xử lý, với trạng thái phản ánh chính xác bước đã đạt:

```json
{"command_id":"c1","status":"accepted"}
```

`accepted` không có nghĩa broker đã nhận, node đã nhận, hay quạt/buzzer đã hoạt động. Ngay cả xác nhận publish MQTT/QoS cũng không xác nhận thực thi vật lý. Hiển thị trạng thái quan sát từ telemetry sau đó; muốn tương quan lệnh và xác nhận thực thi cần contract firmware riêng, hiện chưa chốt. Quy tắc timeout, retry/idempotency, node offline và vòng đời lệnh cũng cần thống nhất; tránh tự retry lệnh có tác dụng không an toàn.
