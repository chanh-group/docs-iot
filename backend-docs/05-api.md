# 05. REST API

## Phạm vi và trạng thái

Tài liệu này phân biệt thiết kế với trạng thái source: freshness trong `GET /api/nodes`, route alert và mock ping được mô tả theo code có trong working tree. QE xác nhận integration permission tests của alert pass; đây không xác nhận migration đã apply hay deployment. Command routes/service/client được nối trong `index.ts`; migration `0009_mock_ping_commands` và `0010_command_pong_deadline` phải được apply. Integration test dùng mock MQTT node không có hardware. Không tuyên bố firmware/Wokwi đã được kiểm thử hoặc môi trường đã deploy. Các đường dẫn cũ lấy từ `IoT - Triển khai.docx`; phần command ping là contract mock riêng, không có điều khiển actuator.

Định hướng mới thay thế kế hoạch cũ ở các điểm: Bun + Elysia, Drizzle + PostgreSQL; session truyền thống thay JWT; Bun native WebSocket thay Socket.IO; web và Android là client; cảnh báo trên Android thay Zalo; giữ lịch sử không giới hạn thời gian theo yêu cầu. Mô hình một admin tạo tài khoản con và node, không có đăng ký công khai. Quy mô dự kiến 5–10 node, mỗi node gửi telemetry mỗi 10 giây qua MQTT; REST không phải giao thức telemetry của node.

## Hợp đồng cũ và hướng sử dụng

| Phương thức và đường dẫn cũ | Mục đích | Ghi chú thiết kế mới |
|---|---|---|
| `POST /api/auth/login` | Đăng nhập | Session cookie thay JWT; không trả JWT. |
| `GET /api/nodes` | Danh sách node, trạng thái và số liệu mới nhất | Chỉ trả node được phép xem. |
| `GET /api/nodes/:id/latest` | Số liệu mới nhất | Quy ước khi chưa có dữ liệu cần chốt. |
| `GET /api/nodes/:id/readings?from=&to=&interval=` | Lịch sử, có thể gom theo khoảng | Cần phân trang; `interval` và cách tổng hợp chưa chốt. |
| `GET /api/alerts?node_id=&status=&from=&to=&limit=&cursor=` | Danh sách cảnh báo | Theo code trong working tree và integration permission tests QE xác nhận pass: user chỉ đọc alert của node có grant `read`/`write` (lọc SQL); admin đọc toàn bộ. Chưa xác nhận deployed. Filter và keyset pagination. |
| `PATCH /api/alerts/:id/ack` | Xác nhận cảnh báo | Theo code trong working tree và integration permission tests QE xác nhận pass: user cần `write` trên node alert; admin toàn quyền. Chưa xác nhận deployed. `open` → `ack`; lặp ACK giữ actor/thời điểm đầu tiên; `resolved` trả `409`. Actor user dùng `acknowledged_by_user_id` từ migration `0007_alert_ack_users`; migration phải apply trước code.
| `GET /api/nodes/:id/thresholds` | Xem ngưỡng | Theo quyền node. |
| `PUT /api/nodes/:id/thresholds` | Cập nhật ngưỡng và publish config | Kiểm tra giá trị; lưu server không chứng minh node đã áp dụng. |
| `POST /api/nodes/:id/commands` | Gửi mock ping | Admin hoặc user có `write` trên node; chỉ nhận `{ "type": "ping" }`, không điều khiển actuator. Route được nối trong source startup. |
| `GET /api/nodes/:id/commands/:command_id` | Đọc trạng thái mock ping | UUID; admin hoặc user có `read`/`write` trên node. `publish_status` và `result` độc lập; timeout phản hồi đưa `result` thành `unknown`. Route được nối trong source startup. |
| `GET /api/health` | Kiểm tra sống cho healthcheck | Không tiết lộ bí mật; phân biệt liveness và readiness nếu cần. |

Các route quản trị user/node hiện có: `POST /api/users`, `POST /api/users/:userId/nodes/:nodeId/permission`, `POST /api/users/:userId/nodes/:nodeId/permission/revoke`, `POST /api/users/:userId/disable`, `POST /api/nodes`, `PATCH /api/nodes/:id`. Đây là các route admin cùng origin, xác thực session cookie; mutation yêu cầu `Origin` khớp `AUTH_ORIGIN` và `Content-Type: application/json`. Tạo user nhận username/password. Gán quyền có thể gửi body `{}` để mặc định `read`, hoặc `{ "permission": "write" }` để cấp `write` tường minh; `permission` nếu có chỉ nhận `read` hoặc `write`. Gán lặp cập nhật permission hiện có. `write` bao gồm `read`; chưa gán thì deny. `POST .../permission/revoke` và disable user thu hồi quyền ở DB. REST kiểm tra quyền trên request; WS kiểm tra ACL khi phát từng event, nhưng event đang xử lý lúc revoke có thể đến sau đó, không có bảo đảm thu hồi tức thời hoặc đóng socket khi chỉ revoke ACL. Chưa có endpoint bật lại user, đổi mật khẩu, hay quản lý secrets MQTT. `POST /api/auth/logout` và `GET /api/auth/me` cũng đã triển khai; chi tiết xem [06-auth-websocket.md](06-auth-websocket.md). Không có `POST /api/auth/register` công khai. Native `POST /api/auth/native/login` và `/api/auth/native/logout` Bearer REST cùng `GET /ws/native` có trong composition hiện tại, chưa xác nhận deployed. Push registration routes `POST /api/push/devices` và `DELETE /api/push/devices/:device_id` được mount cùng worker chỉ khi cấu hình đồng thời `FCM_PROJECT_ID` và `FCM_TOKEN_ENCRYPTION_KEY`; nếu không cấu hình, endpoints không tồn tại và worker không chạy. Alert transition vẫn enqueue `push_tasks` pending transactional, nên tasks có thể tích lũy khi FCM bị opt-out. Worker hiện đánh dấu failed (`task_expired`) task pending có tuổi lớn hơn 1 giờ từ `created_at`, kiểm tra trước recipient resolution và lần nữa sau ADC ngay trước FCM request. Task đúng 1 giờ vẫn dispatch với Android FCM TTL 0 giây; TTL là thời gian còn lại tới mốc một giờ tuổi. Tasks cũ tích lũy khi FCM tắt sẽ hết hạn khi worker chạy lại. Worker gửi tới admin active và user active có session còn hạn, grant `read`/`write` trên node alert; source không có school/tenant scope. Logout xóa session, cascade xóa registrations. Worker bounded-retry xử lý tuần tự trong transaction DB; revoke/logout sau lúc đọc recipient không ngăn chắc request đang bay. FCM acceptance không bảo đảm giao tới thiết bị. Xem [06-auth-websocket.md](06-auth-websocket.md) về cấu hình và semantics.

## Xác thực, quyền và lỗi

Dùng HTTPS, session phía server và cookie; chi tiết đăng nhập, CSRF, Android và WebSocket xem [06-auth-websocket.md](06-auth-websocket.md). Quyền node được lưu trong `node_permissions`: `read` hoặc `write`; grant không nêu `permission` mặc định là `read`, `write` phải được chỉ rõ và bao gồm `read`, node chưa gán thì deny. Backend kiểm tra quyền node cho `GET /api/nodes`, `GET /api/nodes/:id/latest` và `GET /api/nodes/:id/readings`; admin có toàn quyền. Node ngoài quyền trả `404` ở endpoint theo node để không tiết lộ tài nguyên; danh sách chỉ lọc node được phép. Trong working tree, `GET /api/alerts` dùng grant `read`/`write` của từng node để lọc ngay tại SQL; `PATCH /api/alerts/:id/ack` chỉ cho user có `write` trên node alert, admin có toàn quyền. Các thay đổi này chưa deploy; xem migration `0007_alert_ack_users` để lưu actor user. Mock ping có contract riêng: admin hoặc user có `write` trên node được gửi `ping`; GET trạng thái yêu cầu admin hoặc `read`/`write` trên node. Source startup nối route, service, DB và MQTT; chỉ cho phép `ping`, không cấp quyền actuator. Integration test dùng mock node không có hardware; không có xác nhận firmware/Wokwi test hoặc deploy. Config từ xa và mọi lệnh actuator vẫn cần quyền/safety contract riêng. Thu hồi grant ảnh hưởng các lần kiểm tra ACL WS tiếp theo; event đã bắt đầu xử lý có thể vẫn được gửi sau revoke. Vô hiệu hóa user/session được phát hiện ở lần kiểm tra session kế tiếp, không phải cơ chế thu hồi tức thời. Kiểm tra quyền trên server cho từng node, alert và mỗi thao tác, không dựa vào việc ẩn nút trên UI.

Đề xuất lỗi nhất quán theo định dạng cũ:

```json
{"error":{"code":"FORBIDDEN","message":"Bạn không có quyền thực hiện thao tác này."}}
```

Đề xuất `400` cho dữ liệu/tham số sai, `401` khi chưa đăng nhập hoặc session hết hạn, `403` khi không đủ quyền hay CSRF không hợp lệ, `404` khi tài nguyên không tồn tại hoặc không muốn tiết lộ tài nguyên ngoài quyền, `409` khi xung đột, `429` khi vượt giới hạn và `500` cho lỗi nội bộ; mã chi tiết và chính sách `403`/`404` cần chốt. Không trả stack trace, mật khẩu, session ID hay thông tin MQTT trong lỗi hoặc log.

## Ví dụ hợp đồng thiết kế

Các ví dụ JSON dưới đây minh họa contract: phần có nhãn đã implement bám payload code hiện tại; phần thiết kế vẫn cần xác nhận với schema thực tế. Hành vi API alert trong phần tương ứng đã được duyệt ở mức thiết kế. Thời gian dùng ISO 8601 UTC.

### Đăng nhập và danh sách node

`POST /api/auth/login`:

```json
{"username":"admin","password":"mat-khau-vi-du"}
```

Khi thành công, response đặt cookie session qua `Set-Cookie`; body đề xuất:

```json
{"user":{"id":"u1","username":"admin","role":"admin"}}
```

`GET /api/nodes` được implement trong backend, yêu cầu session hợp lệ; admin thấy mọi node active, user chỉ thấy node đang active đã được grant `read` hoặc `write`. Response gồm `items`, mỗi phần tử có `nodeId`, `name`, `location`, `isActive`, `lastSeenAt`, `latest` (object reading hoặc `null`) và `freshness`. Các trường reading dùng camelCase, `id` là string; ví dụ dưới đây bám theo DTO thực tế:

```json
{"items":[{"nodeId":"kho_A_01","name":null,"location":null,"isActive":true,"lastSeenAt":"2026-12-03T08:00:00.000Z","latest":{"id":"102","nodeId":"kho_A_01","temperature":32.5,"humidity":78.2,"gas":820,"fan":0,"buzzer":0,"mode":"auto","state":"NORMAL","sensorOk":true,"rssi":-61,"uptime":3600,"receivedAt":"2026-12-03T08:00:00.000000Z"},"freshness":"stale"}]}
```

`freshness` nhận một trong `no_telemetry`, `unknown`, `fresh`, `stale`. `no_telemetry` khi chưa có `lastSeenAt` và được ưu tiên trước trạng thái kết nối; nếu đã có telemetry nhưng chưa có SUBACK thành công cho subscription telemetry hiện tại thì `unknown`; sau SUBACK, telemetry tuổi hơn 30 giây (`>30s`) là `stale`, còn đúng 30 giây hoặc mới hơn là `fresh`. Reconnect/resubscribe, connection close hoặc offline chuyển trạng thái có telemetry thành `unknown` cho đến SUBACK thành công. Chu kỳ telemetry là hằng số 10 giây. Lát cắt freshness được implement trong thay đổi backend tương ứng và đã có unit/integration tests; điều này không khẳng định đã deploy. `stale` không đồng nghĩa offline; freshness này không định nghĩa LWT hoặc event WebSocket.

### Lịch sử không giới hạn thời gian

Không tự xóa hoặc tổng hợp thay thế dữ liệu thô theo chính sách 30 ngày trong tài liệu cũ. Không giới hạn thời gian lưu là mục tiêu chính sách, **không phải cam kết dung lượng vô hạn**: cần theo dõi tăng trưởng, dung lượng đĩa, backup, phục hồi, chi phí và phương án mở rộng trước khi hết chỗ; dữ liệu đã mất không tự khôi phục. Ở 5–10 node và chu kỳ 10 giây, ước tính khoảng 43.200–86.400 bản ghi/ngày, chưa tính index và backup.

`GET /api/nodes/:id/readings?from=2026-12-01T00:00:00Z&to=2026-12-02T00:00:00Z&limit=100` đã implement cho admin và user có grant `read` hoặc `write` trên node. `from` và `to` bắt buộc là UTC ISO 8601 (`Z`) và khoảng thời gian là `[from, to)`; phải có `from < to`. `limit` mặc định 100, hợp lệ từ 1 đến 500; thứ tự là `receivedAt DESC, id DESC`. `cursor` opaque ràng buộc node và khoảng thời gian; cursor sai hoặc không khớp trả `400`. Node không tồn tại hoặc inactive trả `404`. Response có `items` (reading DTO camelCase, `id` string) và `next_cursor` (string hoặc `null`):

```json
{"items":[{"id":"102","nodeId":"kho_A_01","temperature":32.5,"humidity":78.2,"gas":820,"fan":0,"buzzer":0,"mode":"auto","state":"NORMAL","sensorOk":true,"rssi":-61,"uptime":3600,"receivedAt":"2026-12-01T12:00:00.000000Z"}],"next_cursor":"cursor-opaque-vi-du"}
```

`next_cursor: null` nghĩa là hết trang. Cursor không phải snapshot: bản ghi mới có thể xuất hiện sau khi bắt đầu duyệt; nếu cần xuất dữ liệu nhất quán phải chốt cơ chế snapshot riêng. `interval` tổng hợp phục vụ biểu đồ là tùy chọn chưa chốt: phải xác định các giá trị hợp lệ, phép tính, ranh giới bucket, timezone, phân trang và cách xử lý khoảng trống; không thay thế dữ liệu thô. Cũng cần chốt giới hạn khoảng truy vấn và xử lý timestamp không hợp lệ.

### Cảnh báo, ngưỡng và mock ping

`GET /api/alerts` và `PATCH /api/alerts/:id/ack` có implementation trong source tree theo mô tả bên dưới; QE xác nhận integration permission tests pass. Kết quả này không xác nhận migration đã apply hoặc API đã deploy. Mock ping route/service/DB/MQTT client được nối trong `index.ts`; migrations `0009_mock_ping_commands` và `0010_command_pong_deadline` cần apply. MQTT integration tests dùng mock node không có hardware; firmware/Wokwi chưa được kiểm thử. Source không xác nhận deployment/runtime production.

Theo code trong working tree, được QE xác nhận qua integration permission tests, `GET /api/alerts` cho phép `read`/`write` xem alert trên node có grant; admin xem toàn bộ. Chưa xác nhận deployed. Endpoint hỗ trợ các filter tùy chọn `node_id`, `status`, `from`, `to`, cùng `limit` và opaque `cursor`. Dùng khoảng thời gian `[from, to)`, thứ tự `created_at DESC, id DESC`, cursor keyset theo cùng pattern như [lịch sử readings](#lịch-sử-không-giới-hạn-thời-gian). Cursor phải gắn với filter và thứ tự; giới hạn trang có mặc định/trần phía server. Trả `items` và `next_cursor` (null khi hết trang), không tải toàn bộ lịch sử trong một response. User chỉ được xem alert thuộc node có grant phù hợp; admin xem mọi alert.

Theo code trong working tree, được QE xác nhận qua integration permission tests, `PATCH /api/alerts/a1/ack` yêu cầu user có `write` trên node alert; admin được phép; không nhận body. Chưa xác nhận deployed. Chỉ trạng thái `open` chuyển sang `ack`; thành công trả bản ghi ACK, ví dụ:

```json
{"id":"a1","node_id":"kho_A_01","status":"ack","acknowledged_by":"u1","acknowledged_at":"2026-12-03T08:01:00Z"}
```

Theo code trong working tree, được QE xác nhận qua integration permission tests, user cần `write` trên node alert để ACK; admin toàn quyền. Chưa xác nhận deployed. ACK lặp trên alert đã `ack` trả thành công với cùng `acknowledged_by` và `acknowledged_at` của lần ACK đầu, không ghi đè actor/thời điểm. ACK alert `resolved` trả `409 Conflict`; alert không tồn tại hoặc không được phép truy cập theo chính sách lỗi chung. Ghi nhận ACK không chứng minh nguy hiểm đã hết. Theo yêu cầu sản phẩm, các chuyển trạng thái `open`, `ack` và `resolved` cùng telemetry được phát realtime qua Bun native WebSocket tới client được phép. Trong source hiện tại, `createTelemetryStore(db, postCommit?)` callback sau commit với telemetry đã lưu và alert `opened`/`resolved`; `AlertsService(repository, postCommit?)` callback ACK chỉ khi trạng thái thực sự chuyển. Cả hai nhận `PostCommitEmitter` (`emit(event)`, tùy chọn `onError({ eventType, reason: "emitter_failed" })`), với event `telemetry.received`, `alert.opened`, `alert.resolved` hoặc `alert.acknowledged`. `onError` chỉ nhận loại event và mã lỗi cố định, không nhận payload hay exception/message. Gọi callback bất đồng bộ sau transaction; lỗi bị cô lập để không làm hỏng ingest/API. `index.ts` nối post-commit callback với Bun native WebSocket tại `GET /ws`; handshake browser yêu cầu session cookie và `Origin` khớp chính xác `AUTH_ORIGIN`. Contract payload, mapping field và race khi revoke được mô tả tại [06-auth-websocket.md](06-auth-websocket.md). REST là nguồn snapshot/resync; WS best-effort, có thể mất/lặp event, không có replay hoặc ordering guarantee. Native Bearer login/logout REST và `/ws/native` có implementation trong working tree, nhưng chưa có Android app client hoặc xác nhận deploy. Push cho app nền/đóng có registration routes và dispatch worker trong source composition khi cấu hình FCM đầy đủ; Android app client và deployment chưa xác nhận. Khi FCM không được cấu hình, transitions vẫn enqueue task pending nhưng worker không chạy. Push task được enqueue cho transition alert thực sự `opened`, `acknowledged` hoặc `resolved`; ACK lặp không tạo task. Worker (khi FCM env bật) gửi tới admin active và user active có session còn hạn cùng grant `read`/`write` trên node alert, tới từng registration; source chưa có school/tenant scope. Logout xóa session và cascade-delete registration; app đăng ký lại sau login. Payload data hiện có `alert_id`, `node_id`, `transition`. Worker retry bounded và gửi trong transaction DB; revoke/logout sau khi worker đã chọn recipient không ngăn chắc request đang bay. Task cũ hơn 1 giờ được đánh dấu `task_expired` và bỏ qua; sender kiểm tra lại sau ADC để tránh gửi task vượt ngưỡng trong lúc chờ credential. Task đúng 1 giờ vẫn dispatch với Android TTL 0 giây. FCM opt-out có thể làm task tích lũy tới khi worker chạy lại, lúc đó task quá hạn bị bỏ qua. Notification hiển thị generic, Android priority `high`, TTL còn lại theo tuổi task. FCM acceptance không bảo đảm delivery; không lưu secrets trong repo. Local tests bao phủ logic/payload với test doubles; FCM thật chưa được thử và chưa có deployment xác nhận. `PUT /api/nodes/kho_A_01/thresholds` ví dụ toàn bộ cấu hình:

```json
{"hum_on":80,"hum_off":70,"temp_alarm":45,"gas_alarm":1500,"interval_s":10}
```

Server cần xác thực kiểu, phạm vi, `hum_on > hum_off` và giới hạn phù hợp firmware; đây chỉ là giá trị minh họa, ngưỡng khí phải hiệu chuẩn. Cần chốt đơn vị, validation, lỗi MQTT và trạng thái đồng bộ với node. Không tự bật quạt khi phát hiện khói; điều khiển an toàn vẫn do firmware và thiết kế an toàn quyết định.

Mock ping chỉ là kiểm tra đường đi lệnh/ack và không điều khiển actuator. `POST /api/nodes/:id/commands` yêu cầu session hợp lệ; admin được phép trên mọi node, user cần grant `write` trên node (`write` bao gồm `read`). Body:

```json
{"type":"ping"}
```

Backend tạo `command_id` dạng UUID, dùng làm correlation ID, rồi publish QoS 1 non-retained lên `granary/<node_id>/mock/cmd` với payload:

```json
{"command_id":"550e8400-e29b-41d4-a716-446655440000","type":"ping"}
```

Mock node phản hồi QoS 1 non-retained trên `granary/<node_id>/mock/ack`:

```json
{"command_id":"550e8400-e29b-41d4-a716-446655440000","status":"pong"}
```

`GET /api/nodes/:id/commands/:command_id` đọc trạng thái command. Response chứa `publish_status` (`pending`, `published`, `publish_failed`, `publish_unknown`) và `result` (`pending`, `pong`, `unknown`); hai trường mô tả hai kết quả độc lập. `published` nghĩa MQTT QoS 1 publish callback/PUBACK đã xác nhận publish ở tầng broker; không có nghĩa node nhận hay chạy lệnh. Nếu callback không đến trong 5 giây, `publish_status=publish_unknown`; lỗi publish xác định được là `publish_failed`. Cả hai trạng thái publish không tự quyết định `result`.

Backend lưu `ack_deadline_at` khi tạo command, mặc định 30 giây. Ack `{"command_id":"<uuid>","status":"pong"}` trên đúng `granary/<node_id>/mock/ack`, có UUID khớp và trước deadline, chuyển `result` sang `pong`. Khi deadline đã qua mà chưa có pong, repository chuyển `result` từ `pending` sang `unknown` trong lần GET trạng thái hoặc khi xử lý ack muộn; không retry application-command. MQTT QoS 1 có thể retransmit ở tầng giao thức. Ack sai format/topic/UUID bị bỏ qua; ack trùng không ghi đè kết quả đã chốt.

Source hiện mount route/service/client qua `index.ts`; DTO và schema phân biệt hai trạng thái. Integration test dùng mock MQTT client không có hardware. Đây không phải bằng chứng firmware/Wokwi đã chạy, broker production đã kết nối, migration đã apply hoặc hệ thống đã deploy.

Đây là mock ping contract và implementation source cho lệnh không tác động vật lý; không khẳng định production runtime/deployment đã hoạt động. Lệnh actuator/quạt/buzzer không thuộc contract này; cần safety contract riêng được firmware/hardware owner phê duyệt, gồm quyền, allowlist, interlock/fail-safe, từ chối, audit, expiry, ack, timeout và retry policy. Không tái sử dụng mock ping làm bằng chứng an toàn hoặc điều khiển actuator.
