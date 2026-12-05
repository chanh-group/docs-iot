# 06. Session và WebSocket

## Trạng thái thiết kế

Các phần Android native, Bun native WebSocket và push trong tài liệu này là **đề xuất chưa chốt**, không khẳng định đã triển khai. Lát cắt admin browser auth đã implement được mô tả riêng bên dưới; freshness REST và các API khác xem [05-api.md](05-api.md). Kế hoạch Word cũ dùng JWT, Socket.IO và Zalo; định hướng hiện tại là session phía server, Bun native WebSocket và cảnh báo Android, không dùng Zalo. Xem [05-api.md](05-api.md) cho danh sách REST và ranh giới quyền. Không có đăng ký công khai: một admin tạo tài khoản con và node; cách bootstrap admin ban đầu phải được chốt và bảo vệ, không hardcode thông tin mặc định.

## Session truyền thống

1. Web hoặc Android gửi `POST /api/auth/login` qua HTTPS. Server kiểm tra mật khẩu bằng thuật toán băm mật khẩu phù hợp như Argon2id, giới hạn thử đăng nhập và tạo session ID ngẫu nhiên, khó đoán; không ghi mật khẩu hay ID session vào log.
2. Server lưu session phía server gắn user, thời điểm hết hạn và trạng thái thu hồi; cookie chỉ chứa ID opaque, không chứa JWT hay mật khẩu. Luân chuyển session ID khi đăng nhập và thay đổi đặc quyền để tránh session fixation.
3. Server trả `Set-Cookie`, đề xuất `__Host-session=<opaque>; Path=/; Secure; HttpOnly; SameSite=Lax` và không có `Domain`. Tên, thời hạn idle/absolute và chính sách `SameSite` cần chốt. `Secure` bắt buộc HTTPS; `HttpOnly` ngăn JavaScript đọc cookie, không ngăn XSS thực hiện yêu cầu cùng quyền. `__Host-` yêu cầu `Secure`, `Path=/` và không có `Domain`.
4. Với mỗi request, server kiểm tra session còn hiệu lực, tài khoản còn hoạt động và quyền hiện tại. `GET /api/auth/me` và `POST /api/auth/logout` là route **đề xuất chưa chốt**. Logout thu hồi session phía server và xóa cookie cùng scope; hết hạn, vô hiệu hóa tài khoản hoặc đổi quyền phải được thực thi phía server, không chỉ xóa giao diện. Chốt chính sách thu hồi các session khác khi đổi mật khẩu.

Cookie web tự gửi theo quy tắc domain, path và SameSite. Ưu tiên web và API cùng origin; nếu khác origin phải cấu hình CORS chính xác với allowlist origin và credentials, không dùng `*` với credentials, đồng thời cấu hình client gửi credentials. Cross-site có thể cần `SameSite=None; Secure`, nhưng trình duyệt có thể chặn cookie bên thứ ba; cần kiểm thử triển khai thực tế.

Android native cần HTTP client và cookie jar quản lý `Set-Cookie`, gửi cookie cho đúng host/path qua HTTPS; cookie không tự chia sẻ giữa mọi thư viện hoặc giữa HTTP client và WebSocket client. Chọn thư viện hỗ trợ cùng cookie jar cho cả hai, lưu an toàn theo chính sách thiết bị và không đưa cookie vào URL, log hay thông báo. Không nhúng secret dùng chung trong app. Khi session hết hạn/401, yêu cầu đăng nhập lại; sau logout xóa cookie cục bộ và thu hồi server. Đây là lựa chọn thiết kế cần kiểm chứng với HTTP/WebSocket stack Android thực tế, không giả định `HttpOnly` bảo vệ cookie trên thiết bị đã bị xâm nhập.

## CSRF và phân quyền

Cookie được gửi tự động nên `POST`, `PUT`, `PATCH`, `DELETE`, bao gồm login/logout, tạo user/node, ack, đổi ngưỡng và gửi lệnh, phải được bảo vệ CSRF. Đề xuất token CSRF khó đoán gắn session, cấp qua response HTTPS và gửi lại trong header cho request thay đổi trạng thái; với login chưa có session xác thực cần pre-session/token hoặc cơ chế chống login CSRF tương đương. Kiểm tra `Origin` chính xác theo allowlist, có chính sách `Referer` dự phòng khi `Origin` vắng mặt; `SameSite` là lớp bổ sung, không thay thế token. Quy trình cấp token, xử lý Android native thiếu `Origin` và trường hợp thiếu cả hai header cần chốt sao cho không tạo đường bypass cho browser. Không dùng GET để thay đổi trạng thái. CORS không tự ngăn CSRF.

Slice alert đầu tiên chỉ cho admin đọc danh sách và ACK; chưa có user-scoped alert access được triển khai. Mô hình role `user`, gán node và quyền user xem node/alert là thiết kế tương lai; quyền điều khiển/cấu hình cho user cũng **chưa chốt**, mặc định từ chối. Server phải kiểm tra quyền cho từng tài nguyên, không tin `node_id` hay role do client gửi. Thay đổi quyền phải ảnh hưởng cả REST lẫn kết nối realtime đang mở.

## Bun native WebSocket

Dùng giao thức WebSocket chuẩn qua `wss://`, không dùng Socket.IO client/protocol. Đường dẫn `GET /ws` dưới đây là **đề xuất chưa chốt**, không phải endpoint đã triển khai. Reverse proxy phải hỗ trợ HTTP Upgrade và timeout phù hợp; chỉ chấp nhận TLS ở môi trường triển khai.

### Handshake và vòng đời

1. Client đăng nhập qua HTTPS trước. Browser mở `new WebSocket("wss://example.com/ws")`; trình duyệt tự gửi cookie phù hợp, không cho tùy ý đặt header xác thực. Android dùng WebSocket client gửi cookie từ cùng cookie jar; không đặt session ID trong query string hoặc subprotocol.
2. Trước khi upgrade, server kiểm tra session, tài khoản và quyền hiện hành. Browser handshake phải có `Origin` trùng chính xác allowlist gồm scheme, host và port; từ chối origin lạ hoặc `Origin: null`. Đây là phòng cross-site WebSocket hijacking vì browser có thể tự gửi cookie. CORS không bảo vệ WebSocket handshake.
3. Android native có thể không gửi `Origin`; header này cũng có thể bị client native giả mạo nên **không phải xác thực**. Cần chốt một chính sách phân biệt kênh native an toàn: ví dụ endpoint native riêng không chấp nhận browser-origin và yêu cầu thêm credential native không tự gửi bởi browser, ngoài session, với cách cấp/lưu/thu hồi được thiết kế riêng. Không đơn giản cho phép thiếu `Origin` trên endpoint cookie của browser. Nếu chưa có cơ chế đó, từ chối handshake thiếu `Origin`; Android WS chưa sẵn sàng. Không coi User-Agent là bằng chứng client native.
4. Chỉ upgrade khi kiểm tra thành công; thất bại trả HTTP `401` cho session không hợp lệ hoặc `403` cho origin/quyền không hợp lệ trước upgrade. Không gửi dữ liệu trước khi kiểm tra quyền.
5. Khi session hết hạn, logout, tài khoản bị vô hiệu hóa hoặc quyền bị thu hồi, ngừng gửi dữ liệu và đóng hoặc cập nhật mọi kết nối liên quan. Kiểm tra hiệu lực định kỳ và trước khi phát, hoặc có cơ chế thu hồi tức thời dùng chung giữa instance; cần chốt cách bảo đảm không còn cửa sổ gửi trái phép. Nếu backend restart hay mất kết nối, client dùng backoff có jitter để kết nối lại, không retry dồn dập; khi bị từ chối do hết session thì đăng nhập lại thay vì lặp vô hạn.

### Sự kiện server → client

Các tên sự kiện cũ được giữ: `reading`, `node_status`, `alert`. Envelope, payload, đường dẫn và cơ chế lọc sau đây là **đề xuất chưa chốt**. Contract freshness cho dữ liệu node trả qua REST dùng field `freshness`: `no_telemetry` khi chưa có `lastSeenAt` (được ưu tiên kể cả khi subscription chưa sẵn sàng); nếu đã có telemetry nhưng backend chưa nhận SUBACK thành công cho subscription hiện tại thì là `unknown`; sau SUBACK, telemetry tuổi hơn 30 giây là `stale`, còn đúng 30 giây hoặc ít hơn là `fresh`. Reconnect/resubscribe, connection close hoặc offline là `unknown` cho đến SUBACK subscribe telemetry thành công. Chu kỳ telemetry là 10 giây bằng hằng số. Lát cắt freshness được implement trong thay đổi backend tương ứng và đã có unit/integration tests; điều này không khẳng định đã deploy. Các giá trị REST này không chốt event WebSocket, payload/status enum, thời điểm phát hay việc có phát status realtime hay không. Mỗi kết nối chỉ nhận sự kiện thuộc node mà user hiện được phép xem; lọc tại server trước khi gửi, không broadcast mọi node cho mọi client. Nếu sau này có subscription từ client, server vẫn phải kiểm tra quyền mỗi lần subscribe và khi quyền thay đổi.

```json
{"type":"reading","data":{"node_id":"kho_A_01","temperature":32.5,"humidity":78.2,"gas":820,"created_at":"2026-12-03T08:00:00Z"}}
```

```json
{"type":"node_status","data":{"node_id":"kho_A_01","status":"stale","last_seen":"2026-12-03T08:00:00Z"}}
```

```json
{"type":"alert","data":{"id":"a1","node_id":"kho_A_01","type":"high_temp","status":"open","created_at":"2026-12-03T08:01:00Z"}}
```

Client lấy trạng thái ban đầu bằng REST, dùng WS để cập nhật, rồi đồng bộ lại bằng REST khi kết nối lại; WS không bảo đảm lưu hàng đợi hay replay sự kiện bị mất. Cần chốt cơ chế chống khoảng trống/race giữa snapshot REST và WS nếu đòi hỏi không bỏ sót, cùng thứ tự sự kiện, heartbeat, giới hạn kết nối/kích thước message và backpressure. Không dùng WS làm bằng chứng lệnh MQTT đã thực thi vật lý.

## Cảnh báo Android khi app đóng

WebSocket chỉ hữu ích khi kết nối còn hoạt động; app Android ở nền, bị hệ điều hành dừng hoặc thiết bị mất mạng có thể không nhận realtime. Muốn thông báo khi app đóng, cân nhắc push như Firebase Cloud Messaging (FCM): backend lưu registration token gắn tài khoản/thiết bị, gửi thông báo khi có alert, thu hồi token khi logout hoặc token không hợp lệ; client mở app rồi lấy chi tiết và kiểm tra quyền qua REST. Cần chốt endpoint đăng ký token, xử lý nhiều thiết bị, vòng đời token, chống trùng/chống spam, phân quyền và chính sách nội dung nhạy cảm trên màn hình khóa.

FCM cần cấu hình dự án Firebase, thông tin xác thực server được giữ bí mật và dịch vụ Google tương thích; có truyền dữ liệu qua bên thứ ba, phụ thuộc mạng và delivery không được bảo đảm tức thời hoặc chắc chắn. Kiểm tra giới hạn sử dụng, chi phí và quyền thông báo Android theo phiên bản hệ điều hành. Push không thay thế lịch sử cảnh báo trên server, buzzer tại chỗ hay kênh an toàn độc lập; không hứa push đã triển khai. Không dùng Zalo trong định hướng này.

## Lát cắt admin auth đã triển khai

Backend hiện triển khai giới hạn cho admin browser cùng origin: `POST /api/auth/login`, `POST /api/auth/logout`, `GET /api/auth/me`. `AUTH_ORIGIN` bắt buộc là origin chính xác, không có path/query/fragment; mutation auth yêu cầu `Origin` exact-match (từ chối thiếu, `null`, hoặc khác origin) và `Content-Type: application/json`. Đây là lựa chọn triển khai cho lát cắt browser này, không phải cơ chế CSRF token theo đề xuất ở trên. Cookie là opaque session HttpOnly, SameSite=Lax, Secure ở production (tên `__Host-session` với `Path=/`, không `Domain`; local dùng `session`); token ngẫu nhiên 256-bit chỉ lưu dạng SHA-256 hash trong PostgreSQL, session hết hạn sau 8 giờ và logout thu hồi ở server. Mật khẩu được xác minh bằng `Bun.password` Argon2id. Không có signup hoặc endpoint tạo admin.

Bootstrap admin dùng `bun run bootstrap-admin`, yêu cầu terminal tương tác và nhập mật khẩu không echo; không chạy qua HTTP, không nhận mật khẩu qua argv/env. Transaction advisory lock cộng constraint singleton ở DB chống bootstrap đồng thời và cấm admin thứ hai. Không hỗ trợ Android native ở lát cắt này; không cho phép thiếu Origin, không coi Origin là xác thực cho native client, và chưa có native auth/WS.

Login rate limit hiện là bộ đếm trong bộ nhớ của **một process**: tối đa 8 lần sai mỗi IP trong 15 phút, tối đa 10.000 IP được theo dõi; khi đầy từ chối IP mới. Dùng peer IP trực tiếp của Bun và bỏ qua hoàn toàn `X-Forwarded-For`. Nếu có reverse proxy, backend chỉ nhìn thấy peer proxy và các client có thể cùng bị tính vào một bucket; triển khai production phải cô lập đường kết nối để client không thể giả mạo proxy peer và chấp nhận/kiểm thử giới hạn này. Không có hỗ trợ trusted-proxy header hay giới hạn chia sẻ giữa nhiều instance; multi-instance cần thiết kế rate-limit phân tán riêng.

Production bắt buộc `AUTH_ORIGIN` HTTPS và cookie Secure. HTTPS termination, proxy isolation, backup/rotation secrets và vận hành TLS là trách nhiệm triển khai; không expose HTTP backend trực tiếp ra Internet. HTTP chỉ dành local development trên localhost. Lát cắt này không tuyên bố đã hoàn tất luồng user con, phân quyền tài nguyên, CSRF-token flow tổng quát, hay WebSocket auth.
