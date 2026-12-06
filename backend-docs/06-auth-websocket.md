# 06. Session và WebSocket

## Trạng thái thiết kế

Trong source hiện tại, Bun native WebSocket được tích hợp cho browser trên `GET /ws`: handshake dùng session cookie và `Origin` khớp chính xác `AUTH_ORIGIN`; server gửi telemetry và alert transition theo ACL per-node. Đây là mô tả implementation trong working tree, không xác nhận đã deploy. WS best-effort; client tải trạng thái qua REST ban đầu và resync sau reconnect. Không có replay hoặc bảo đảm ordering. Lát cắt admin browser auth được mô tả bên dưới; freshness REST và các API khác xem [05-api.md](05-api.md). Kế hoạch Word cũ dùng JWT, Socket.IO và Zalo; định hướng hiện tại là session phía server và Bun native WebSocket, không dùng Socket.IO. Xem [05-api.md](05-api.md) cho danh sách REST và ranh giới quyền. Không có đăng ký công khai: một admin tạo tài khoản con và node; cách bootstrap admin ban đầu phải được chốt và bảo vệ, không hardcode thông tin mặc định.

## Session truyền thống

1. Web hoặc Android gửi `POST /api/auth/login` qua HTTPS. Server kiểm tra mật khẩu bằng thuật toán băm mật khẩu phù hợp như Argon2id, giới hạn thử đăng nhập và tạo session ID ngẫu nhiên, khó đoán; không ghi mật khẩu hay ID session vào log.
2. Server lưu session phía server gắn user, thời điểm hết hạn và trạng thái thu hồi; cookie chỉ chứa ID opaque, không chứa JWT hay mật khẩu. Luân chuyển session ID khi đăng nhập và thay đổi đặc quyền để tránh session fixation.
3. Server trả `Set-Cookie`, đề xuất `__Host-session=<opaque>; Path=/; Secure; HttpOnly; SameSite=Lax` và không có `Domain`. Tên, thời hạn idle/absolute và chính sách `SameSite` cần chốt. `Secure` bắt buộc HTTPS; `HttpOnly` ngăn JavaScript đọc cookie, không ngăn XSS thực hiện yêu cầu cùng quyền. `__Host-` yêu cầu `Secure`, `Path=/` và không có `Domain`.
4. Với mỗi request, server kiểm tra session còn hiệu lực, tài khoản còn hoạt động và quyền hiện tại. `GET /api/auth/me` và `POST /api/auth/logout` là route **đề xuất chưa chốt**. Logout thu hồi session phía server và xóa cookie cùng scope; hết hạn, vô hiệu hóa tài khoản hoặc đổi quyền phải được thực thi phía server, không chỉ xóa giao diện. Chốt chính sách thu hồi các session khác khi đổi mật khẩu.

Cookie web tự gửi theo quy tắc domain, path và SameSite. Ưu tiên web và API cùng origin; nếu khác origin phải cấu hình CORS chính xác với allowlist origin và credentials, không dùng `*` với credentials, đồng thời cấu hình client gửi credentials. Cross-site có thể cần `SameSite=None; Secure`, nhưng trình duyệt có thể chặn cookie bên thứ ba; cần kiểm thử triển khai thực tế.

Android native cần HTTP client và cookie jar quản lý `Set-Cookie`, gửi cookie cho đúng host/path qua HTTPS; cookie không tự chia sẻ giữa mọi thư viện hoặc giữa HTTP client và WebSocket client. Chọn thư viện hỗ trợ cùng cookie jar cho cả hai, lưu an toàn theo chính sách thiết bị và không đưa cookie vào URL, log hay thông báo. Không nhúng secret dùng chung trong app. Khi session hết hạn/401, yêu cầu đăng nhập lại; sau logout xóa cookie cục bộ và thu hồi server. Đây là lựa chọn thiết kế cần kiểm chứng với HTTP/WebSocket stack Android thực tế, không giả định `HttpOnly` bảo vệ cookie trên thiết bị đã bị xâm nhập.

## CSRF và phân quyền

Cookie được gửi tự động nên `POST`, `PUT`, `PATCH`, `DELETE`, bao gồm login/logout, tạo user/node, ack, đổi ngưỡng và gửi lệnh, phải được bảo vệ CSRF. Đề xuất token CSRF khó đoán gắn session, cấp qua response HTTPS và gửi lại trong header cho request thay đổi trạng thái; với login chưa có session xác thực cần pre-session/token hoặc cơ chế chống login CSRF tương đương. Kiểm tra `Origin` chính xác theo allowlist, có chính sách `Referer` dự phòng khi `Origin` vắng mặt; `SameSite` là lớp bổ sung, không thay thế token. Quy trình cấp token, xử lý Android native thiếu `Origin` và trường hợp thiếu cả hai header cần chốt sao cho không tạo đường bypass cho browser. Không dùng GET để thay đổi trạng thái. CORS không tự ngăn CSRF.

Admin tạo user và gán quyền theo từng node: body `{}` trên `POST /api/users/:userId/nodes/:nodeId/permission` mặc định cấp `read`; chỉ body `{ "permission": "write" }` mới cấp `write` tường minh. `write` cũng cho phép đọc, chưa gán thì deny. Các route `POST /api/users`, `POST /api/users/:userId/nodes/:nodeId/permission`, `POST /api/users/:userId/nodes/:nodeId/permission/revoke` và `POST /api/users/:userId/disable` đã implement trong working tree cho admin browser session; đây không phải xác nhận đã deploy. Grant upsert quyền theo user/node; revoke xóa grant; disable đặt user inactive. `GET /api/nodes` lọc theo grant và latest/readings yêu cầu grant read/write; admin bypass kiểm tra node. Quyền/session được đọc lại từ DB cho mỗi request REST và được kiểm tra lại khi phát từng WS event. Đây không phải thu hồi tức thời: nếu revoke xảy ra sau khi một event bắt đầu kiểm tra quyền, event đang xử lý có thể vẫn được gửi; không bảo đảm đóng kết nối ngay khi ACL bị thu hồi. Theo code trong working tree, `GET /api/alerts` lọc tại SQL theo grant node (`read`/`write`), `PATCH /api/alerts/:id/ack` yêu cầu `write` trên node alert, admin bypass kiểm tra node. QE xác nhận integration permission tests pass. Điều này không xác nhận migration đã apply hoặc code đã deploy. Migration `0007_alert_ack_users` bổ sung FK để lưu actor user và phải apply trước khi chạy code mới. `write` cho lệnh hoặc cấu hình chưa được chốt; chưa có route đổi ngưỡng/điều khiển. Server phải kiểm tra quyền, không tin `node_id` hay role do client gửi.

## Bun native WebSocket

Source hiện tích hợp Bun native WebSocket chuẩn tại `GET /ws` (không dùng Socket.IO). Browser kết nối cùng origin của ứng dụng/API; môi trường production dùng `wss://` và TLS. Không có giao thức subscribe hoặc message từ client.

### Handshake browser

1. Browser đăng nhập và mở `GET /ws`; trình duyệt tự gửi cookie session. Server yêu cầu `Origin` bằng chính xác giá trị `AUTH_ORIGIN` cấu hình (scheme, host, port). Origin thiếu hoặc khác bị từ chối trước upgrade với `403`.
2. Server kiểm tra session cookie và trạng thái session hiện tại trước upgrade. Session thiếu/sai/hết hạn bị từ chối với `401`; lỗi tra cứu session bị từ chối với `503`.
3. Cookie dùng tên cấu hình cho môi trường (`session` local, `__Host-session` production). Không đặt session ID trong URL hoặc subprotocol. CORS không bảo vệ handshake WebSocket.
4. Kết nối chỉ nhận event cho node được phép đọc: user cần grant `read` hoặc `write`; admin được phép đọc mọi node. Backend kiểm tra ACL ở từng lần phát, không nhận danh sách node subscription từ client và không broadcast mọi node.
5. Client message không được hỗ trợ; nếu client gửi message, server đóng kết nối với policy violation (`1008`). Khi session bị logout/thu hồi, lần phát sau phát hiện session không hợp lệ sẽ đóng socket. Revoke ACL không tự đóng socket.

Việc kiểm tra ACL có bất đồng bộ. Nếu quyền bị revoke sau khi lần kiểm tra của một event đã chạy, event đang xử lý có thể vẫn được gửi. Các lần phát tiếp theo kiểm tra lại quyền hiện hành; không cam kết revoke có hiệu lực tức thời hoặc không còn event nào đang bay.

### Sự kiện server → browser

Sau khi transaction liên quan commit, source phát telemetry đã lưu và alert transition được xử lý. Hợp đồng JSON hiện tại:

- `reading`: `data.node_id`, `temperature`, `humidity`, `gas`, `created_at`. `created_at` là thời điểm server nhận (`receivedAt`) theo ISO 8601; các trường telemetry khác không được gửi trong WS payload.
- `alert`: `data.id`, `node_id`, `type`, `status`, `created_at`. `status` là `open`, `ack` hoặc `resolved`; transition nội bộ `opened`/`acknowledged`/`resolved` được ánh xạ vào các giá trị này. `created_at` là thời điểm transition theo ISO 8601. Payload không gồm `value`, actor ACK hoặc các field alert khác.

`reading` không được phát nếu telemetry không được lưu thành công. WS là best-effort: emitter chạy sau commit nhưng không nằm trong transaction/outbox; lỗi emit, disconnect, backpressure hoặc publish đồng thời có thể làm event mất/lặp. Client tải snapshot ban đầu và resync qua REST sau reconnect. Không có replay, exactly-once hoặc ordering guarantee; `created_at` không phải cursor/watermark.

Contract freshness REST dùng `freshness`: `no_telemetry` khi chưa có `lastSeenAt`; nếu đã có telemetry nhưng backend chưa nhận SUBACK thành công cho subscription hiện tại thì `unknown`; sau SUBACK, telemetry tuổi hơn 30 giây là `stale`, còn đúng 30 giây hoặc ít hơn là `fresh`. Reconnect/resubscribe, connection close hoặc offline là `unknown` cho đến SUBACK thành công. Chu kỳ telemetry là 10 giây. Freshness REST không định nghĩa WS event status; phát node status riêng chưa thuộc contract.

```json
{"type":"reading","data":{"node_id":"kho_A_01","temperature":32.5,"humidity":78.2,"gas":820,"created_at":"2026-12-03T08:00:00.000Z"}}
```

```json
{"type":"alert","data":{"id":"a1","node_id":"kho_A_01","type":"humidity_high","status":"ack","created_at":"2026-12-03T08:01:00.000Z"}}
```

REST là nguồn lấy trạng thái hiện tại; sau khi socket mở hoặc reconnect, client cần tải lại dữ liệu cần hiển thị qua các REST endpoint phù hợp. Không dùng WS làm bằng chứng lệnh MQTT đã thực thi vật lý.

## Cảnh báo Android khi app nền/đóng

Push Android qua FCM là yêu cầu production khi app nền/đóng; WebSocket không đáp ứng trường hợp này. Đã chốt gửi push khi alert thực sự chuyển trạng thái `opened`, `acknowledged` hoặc `resolved`; chỉ gửi khi transition được commit thành công. ACK lặp/idempotent không tạo transition và không enqueue/gửi push thêm. Payload và recipients chưa chốt, không suy diễn từ quyết định trigger. Push là kênh best-effort, không đảm bảo nhận/giao, thứ tự hay thời điểm và không được coi là exactly-once. Alert bền vững trên server là nguồn sự thật; client khi mở thông báo phải xác thực và fetch/resync qua REST, không tin payload push làm bằng chứng trạng thái hiện tại.

FCM đã được chọn cho Android push nhưng chưa triển khai. Người dùng đã chấp nhận việc định danh thiết bị và dữ liệu push đi qua Google; vẫn cần kiểm tra khả năng tích hợp SDK/API, dịch vụ Google trên thiết bị mục tiêu, quotas/rate limits và vận hành production. Trigger đã chốt là transition alert thực sự `opened`, `acknowledged` hoặc `resolved`; ACK lặp không tạo push thêm. Payload và recipients **chưa chốt**. Thiết kế triển khai cần xác định token gắn user/device và mapping người nhận sau khi recipients được quyết định, xác thực/chống lạm dụng endpoint, lưu trữ an toàn, multi-device, token rotation/revoke/logout, xử lý token không hợp lệ, retry/backoff/queue và dedupe best-effort. Không gửi secrets hay dữ liệu cảm biến nhạy cảm trong push; nội dung lock screen phải chờ quyết định. Credential FCM/service account phải lưu qua secret manager hoặc cơ chế secrets triển khai phù hợp, không ghi vào source, tài liệu, image hoặc commit Git; không log credential/token. Delivery phụ thuộc FCM, mạng và thiết bị, không đảm bảo nhận, thứ tự, thời điểm hay exactly-once. Khi mở thông báo, client phải xác thực và tải lại trạng thái qua REST. Push không thay thế lịch sử cảnh báo, buzzer tại chỗ hay kênh an toàn độc lập. Không dùng Zalo.

## Lát cắt auth và quản trị access đã triển khai

Backend triển khai cho admin browser cùng origin: `POST /api/auth/login`, `POST /api/auth/logout`, `GET /api/auth/me`; admin bootstrap qua CLI, không có signup hoặc endpoint tạo admin. `POST /api/users` tạo user con; các route grant/revoke/disable được liệt kê ở phần CSRF và phân quyền. Route mutation yêu cầu session admin, `Origin` exact-match `AUTH_ORIGIN` và `Content-Type: application/json`; từ chối origin thiếu/null/khác hoặc content type khác. Đây là kiểm tra origin/content-type của lát cắt hiện tại, không phải CSRF-token flow tổng quát. Cookie là opaque session HttpOnly, SameSite=Lax, Secure ở production (tên `__Host-session` với `Path=/`, không `Domain`; local dùng `session`); token ngẫu nhiên 256-bit chỉ lưu dạng SHA-256 hash trong PostgreSQL, session hết hạn sau 8 giờ và logout thu hồi ở server. Mật khẩu được xác minh bằng `Bun.password` Argon2id.

Bootstrap admin dùng `bun run bootstrap-admin`, yêu cầu terminal tương tác và nhập mật khẩu không echo; không chạy qua HTTP, không nhận mật khẩu qua argv/env. Transaction advisory lock cộng constraint singleton ở DB chống bootstrap đồng thời và cấm admin thứ hai. Android native chưa được hỗ trợ trong lát cắt hiện tại: native auth và WS Android là bước tiếp theo; FCM đã được chọn nhưng chưa triển khai. Đây là phần còn lại của yêu cầu Android/push, không phải yêu cầu bị loại bỏ. Không cho phép thiếu Origin ở browser mutation routes và không coi Origin là xác thực cho native client.

Login rate limit hiện là bộ đếm trong bộ nhớ của **một process**: tối đa 8 lần sai mỗi IP trong 15 phút, tối đa 10.000 IP được theo dõi; khi đầy từ chối IP mới. Dùng peer IP trực tiếp của Bun và bỏ qua hoàn toàn `X-Forwarded-For`. Nếu có reverse proxy, backend chỉ nhìn thấy peer proxy và các client có thể cùng bị tính vào một bucket; triển khai production phải cô lập đường kết nối để client không thể giả mạo proxy peer và chấp nhận/kiểm thử giới hạn này. Không có hỗ trợ trusted-proxy header hay giới hạn chia sẻ giữa nhiều instance; multi-instance cần thiết kế rate-limit phân tán riêng.

Production bắt buộc `AUTH_ORIGIN` HTTPS và cookie Secure. HTTPS termination, proxy isolation, backup/rotation secrets và vận hành TLS là trách nhiệm triển khai; không expose HTTP backend trực tiếp ra Internet. HTTP chỉ dành local development trên localhost. Browser WebSocket handshake/auth tại `GET /ws` có implementation trong source theo contract trên, nhưng chưa xác nhận deploy; luồng user con, phân quyền REST đầy đủ và CSRF-token flow tổng quát vẫn là phạm vi riêng.
