# 06. Session và WebSocket

## Trạng thái thiết kế

Trong source hiện tại, Bun native WebSocket browser `GET /ws` dùng session cookie và `Origin` khớp chính xác `AUTH_ORIGIN`; server gửi telemetry và alert transition theo ACL per-node. Native `POST /api/auth/native/login`, `POST /api/auth/native/logout` với Bearer opaque session và `GET /ws/native` cũng có trong working tree; auth routes được mount qua `createApp`, realtime native route được nối trong startup. Đây là trạng thái source/composition, không xác nhận runtime production hoặc deployment. Chưa có Android app trong workspace. WS best-effort; client tải trạng thái qua REST ban đầu và resync sau reconnect. Không có replay hoặc bảo đảm ordering. Lát cắt admin browser auth được mô tả bên dưới; freshness REST và các API khác xem [05-api.md](05-api.md). Kế hoạch Word cũ dùng JWT, Socket.IO và Zalo; định hướng hiện tại là session phía server và Bun native WebSocket, không dùng Socket.IO. Xem [05-api.md](05-api.md) cho danh sách REST và ranh giới quyền. Không có đăng ký công khai: một admin tạo tài khoản con và node; cách bootstrap admin ban đầu phải được chốt và bảo vệ, không hardcode thông tin mặc định.

## Session truyền thống

1. Web hoặc Android gửi `POST /api/auth/login` qua HTTPS. Server kiểm tra mật khẩu bằng thuật toán băm mật khẩu phù hợp như Argon2id, giới hạn thử đăng nhập và tạo session ID ngẫu nhiên, khó đoán; không ghi mật khẩu hay ID session vào log.
2. Server lưu session phía server gắn user, thời điểm hết hạn và trạng thái thu hồi; cookie chỉ chứa ID opaque, không chứa JWT hay mật khẩu. Luân chuyển session ID khi đăng nhập và thay đổi đặc quyền để tránh session fixation.
3. Server trả `Set-Cookie`, đề xuất `__Host-session=<opaque>; Path=/; Secure; HttpOnly; SameSite=Lax` và không có `Domain`. Tên, thời hạn idle/absolute và chính sách `SameSite` cần chốt. `Secure` bắt buộc HTTPS; `HttpOnly` ngăn JavaScript đọc cookie, không ngăn XSS thực hiện yêu cầu cùng quyền. `__Host-` yêu cầu `Secure`, `Path=/` và không có `Domain`.
4. Với mỗi request, server kiểm tra session còn hiệu lực, tài khoản còn hoạt động và quyền hiện tại. `GET /api/auth/me` và `POST /api/auth/logout` là route **đề xuất chưa chốt**. Logout thu hồi session phía server và xóa cookie cùng scope; hết hạn, vô hiệu hóa tài khoản hoặc đổi quyền phải được thực thi phía server, không chỉ xóa giao diện. Chốt chính sách thu hồi các session khác khi đổi mật khẩu.

Cookie web tự gửi theo quy tắc domain, path và SameSite. Ưu tiên web và API cùng origin; nếu khác origin phải cấu hình CORS chính xác với allowlist origin và credentials, không dùng `*` với credentials, đồng thời cấu hình client gửi credentials. Cross-site có thể cần `SameSite=None; Secure`, nhưng trình duyệt có thể chặn cookie bên thứ ba; cần kiểm thử triển khai thực tế.

Android native dùng contract riêng: `POST /api/auth/native/login` nhận cùng JSON username/password, yêu cầu `Content-Type: application/json` và không nhận `Origin`, `Authorization` hoặc `Cookie`; response thành công có `{ "user": ..., "token": "<opaque session>" }` và `Cache-Control: no-store`. Client lưu token an toàn trên thiết bị, không ghi log và gửi `Authorization: Bearer <token>` cho `GET /api/auth/me`, REST nodes/alerts, mutation được phép, `POST /api/auth/native/logout` và handshake `GET /ws/native`. Mọi Bearer request phải không có `Origin` và không có `Cookie`; server từ chối credentials trộn, Bearer cùng Origin, hoặc Bearer cùng Cookie, không fallback sang cookie. Mutation Bearer vẫn cần `Content-Type: application/json`; Bearer là credential tường minh, không tự gửi như cookie nên native không dùng Origin-CSRF check. Logout thu hồi đúng session hiện tại. Không gửi token trong URL/subprotocol; không nhúng secret dùng chung trong app. Khi session hết hạn/401, yêu cầu đăng nhập lại. Production bắt buộc HTTPS/WSS; HTTP chỉ dành local development.

## CSRF và phân quyền

Cookie được gửi tự động nên các mutation browser (POST/PATCH/PUT/DELETE), gồm logout, quản lý user/node và ACK alert, yêu cầu `Origin` exact-match `AUTH_ORIGIN` cùng `Content-Type: application/json`; thiếu/sai Origin bị từ chối, không có đường browser nào được mở chỉ vì thiếu Origin. Native mutation dùng opaque Bearer riêng, chỉ khi `Origin` và `Cookie` đều vắng mặt, cùng JSON Content-Type; Bearer+Origin, Bearer+Cookie và Bearer sai định dạng bị từ chối, không fallback credential. Native login cũng không nhận Origin/Authorization/Cookie. CORS không tự ngăn CSRF; cookie/browser vẫn cần các điều kiện Origin và Content-Type nêu trên. Không dùng GET để thay đổi trạng thái.

Admin tạo user và gán quyền theo từng node: body `{}` trên `POST /api/users/:userId/nodes/:nodeId/permission` mặc định cấp `read`; chỉ body `{ "permission": "write" }` mới cấp `write` tường minh. `write` cũng cho phép đọc, chưa gán thì deny. Các route `POST /api/users`, `POST /api/users/:userId/nodes/:nodeId/permission`, `POST /api/users/:userId/nodes/:nodeId/permission/revoke` và `POST /api/users/:userId/disable` đã implement trong working tree cho admin browser session; đây không phải xác nhận đã deploy. Grant upsert quyền theo user/node; revoke xóa grant; disable đặt user inactive. `GET /api/nodes` lọc theo grant và latest/readings yêu cầu grant read/write; admin bypass kiểm tra node. Quyền/session được đọc lại từ DB cho mỗi request REST và được kiểm tra lại khi phát từng WS event. Đây không phải thu hồi tức thời: nếu revoke xảy ra sau khi một event bắt đầu kiểm tra quyền, event đang xử lý có thể vẫn được gửi; không bảo đảm đóng kết nối ngay khi ACL bị thu hồi. Theo code trong working tree, `GET /api/alerts` lọc tại SQL theo grant node (`read`/`write`), `PATCH /api/alerts/:id/ack` yêu cầu `write` trên node alert, admin bypass kiểm tra node. QE xác nhận integration permission tests pass. Điều này không xác nhận migration đã apply hoặc code đã deploy. Migration `0007_alert_ack_users` bổ sung FK để lưu actor user và phải apply trước khi chạy code mới. `write` cho lệnh hoặc cấu hình chưa được chốt; chưa có route đổi ngưỡng/điều khiển. Server phải kiểm tra quyền, không tin `node_id` hay role do client gửi.

## Bun native WebSocket

Source hiện tích hợp Bun native WebSocket chuẩn tại `GET /ws` (không dùng Socket.IO). Browser kết nối cùng origin của ứng dụng/API; môi trường production dùng `wss://` và TLS. Android native dùng endpoint riêng `GET /ws/native` với header `Authorization: Bearer <opaque session>` và không gửi `Origin`; server từ chối native handshake nếu có `Origin`. Không có giao thức subscribe hoặc message từ client.

### Handshake browser

1. Browser đăng nhập và mở `GET /ws`; trình duyệt tự gửi cookie session. Server yêu cầu `Origin` bằng chính xác giá trị `AUTH_ORIGIN` cấu hình (scheme, host, port). Origin thiếu hoặc khác bị từ chối trước upgrade với `403`.
2. Server kiểm tra session cookie và trạng thái session hiện tại trước upgrade. Session thiếu/sai/hết hạn bị từ chối với `401`; lỗi tra cứu session bị từ chối với `503`.
3. Cookie dùng tên cấu hình cho môi trường (`session` local, `__Host-session` production). Không đặt session ID trong URL hoặc subprotocol. CORS không bảo vệ handshake WebSocket.
4. Kết nối chỉ nhận event cho node được phép đọc: user cần grant `read` hoặc `write`; admin được phép đọc mọi node. Backend kiểm tra ACL ở từng lần phát, không nhận danh sách node subscription từ client và không broadcast mọi node.
5. Client message không được hỗ trợ; nếu client gửi message, server đóng kết nối với policy violation (`1008`). Khi session bị logout/thu hồi, lần phát sau phát hiện session không hợp lệ sẽ đóng socket. Revoke ACL không tự đóng socket.

Việc kiểm tra ACL có bất đồng bộ. Nếu quyền bị revoke sau khi lần kiểm tra của một event đã chạy, event đang xử lý có thể vẫn được gửi. Các lần phát tiếp theo kiểm tra lại quyền hiện hành; không cam kết revoke có hiệu lực tức thời hoặc không còn event nào đang bay.

### Android native auth và REST

`GET /api/auth/me`, các REST endpoint nodes/alerts và mutation user-management dùng cùng opaque session khi gửi `Authorization: Bearer <opaque session>`. Server kiểm tra session hiện hành, role và ACL như cookie path. Với mutation, Bearer phải có `Content-Type: application/json` và không có `Origin`/`Cookie`; sai hoặc trộn auth channel bị từ chối. `401` yêu cầu đăng nhập lại, `403` là request/auth channel bị từ chối. `POST /api/auth/native/logout` thu hồi Bearer session; browser logout tiếp tục dùng cookie + exact Origin + JSON.

### Handshake Android native

`GET /ws/native` chỉ chấp nhận một session đang hoạt động qua header `Authorization: Bearer <opaque session>`; thiếu/sai/hết hạn trả `401`, lỗi kiểm tra session trả `503`. Native route yêu cầu vắng `Origin` và `Cookie`, không nới điều kiện exact-match `Origin` + cookie của browser `GET /ws`. Sau upgrade, cùng hub kiểm tra lại session và ACL `read`/`write` cho từng node ở mỗi event. Client không gửi token trong URL hoặc subprotocol.

### Sự kiện server → browser và Android native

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

## Android native và push FCM: kế hoạch triển khai

**Trạng thái đã kiểm tra trong working tree:** chưa tìm thấy app Android (`.kt`, `.kts`, `.java`, Gradle). Native `POST /api/auth/native/login`, `POST /api/auth/native/logout` Bearer REST và `GET /ws/native` có implementation; auth routes được mount qua `createApp`, realtime routes được nối trong startup. Đây chỉ là trạng thái working tree, không xác nhận deploy. Push registration có `pushRoutes` factory (`POST /api/push/devices`, `DELETE /api/push/devices/:device_id`), service/repository, mã hóa token và FCM HTTP v1 sender trong source, nhưng factory chưa mount vào `createApp`/startup. Source enqueue `push_tasks` với transition `opened`/`resolved` trong `telemetry-store.ts` và `acknowledged` trong `alerts/pg.ts`, cùng transaction với alert/event; task mới ở trạng thái pending. Chưa có consumer/worker dispatch đọc các task và gửi FCM, nên task pending sẽ tích lũy và không có push delivery end-to-end. Vì vậy Android app client và push end-to-end vẫn **chưa triển khai**; không coi factory/helper/schema là endpoint hoặc dịch vụ đang chạy.

### Android native auth/WebSocket

Native app client chưa có trong workspace. Backend contract đã có trong working tree: `POST /api/auth/native/login`, `/api/auth/native/logout`, Bearer opaque session cho REST và `GET /ws/native`; native requests phải không có `Origin`/`Cookie`, production dùng HTTPS/WSS. Triển khai client theo contract này, không thay auth bằng cookie hoặc nới lỏng browser Origin checks. Không nhúng client secret; không coi package name là xác thực. Khi 401/session hết hạn, yêu cầu đăng nhập lại; logout thu hồi server session và xóa credential cục bộ. Những route có trong source chưa chứng minh đã deploy hoặc tương thích với Android client thực tế.

Kế hoạch triển khai theo thứ tự:
1. Chốt client Android, phiên bản tối thiểu, host/API TLS, quản lý session/cookie, đăng xuất, session expiry và cách native mutation được bảo vệ mà không tạo bypass browser.
2. Tạo app native, HTTP client/cookie jar và lưu session bằng kho bảo mật của nền tảng; dùng cùng credential trên WebSocket handshake, không đặt credential trong URL/log.
3. Tích hợp login/me/logout, danh sách node/alerts và resync REST; xử lý 401, offline, reconnect, backoff và trạng thái dữ liệu cũ.
4. Tích hợp WebSocket native với contract server-to-client ở trên: nhận `reading`/`alert`, không gửi client message, đóng/reconnect đúng chính sách; resync qua REST sau mọi reconnect vì không có replay/order guarantee.
5. Kiểm thử integration trên thiết bị/emulator được hỗ trợ: cookie không bị mất giữa HTTP/WS, session hết hạn/thu hồi, origin browser vẫn bị bảo vệ, ACL node, mạng chập chờn, reconnect/resync và không lộ credential trong log.

### Push cảnh báo FCM

Push Android qua FCM là yêu cầu production khi app nền/đóng; WebSocket không đáp ứng trường hợp này. Trigger đã chốt là transition alert thực sự `opened`, `acknowledged` hoặc `resolved`, chỉ sau khi transition commit; ACK lặp/idempotent không tạo push mới. FCM là best-effort, không bảo đảm nhận/giao, thứ tự, thời điểm hay exactly-once. Alert lưu ở backend vẫn là nguồn sự thật; khi mở thông báo, app xác thực rồi fetch/resync qua REST, không tin push là trạng thái hiện tại.

FCM đã được chọn nhưng **chưa có push end-to-end**. Source có token registration service/repository, encryption, `pushRoutes` factory và FCM HTTP v1 sender; factory chưa mount. Alert transition enqueue task pending vào `push_tasks` trong transaction, nhưng chưa có consumer/worker gọi sender; pending tasks sẽ tích lũy. Chưa có Android app. Người dùng đã chấp nhận việc định danh thiết bị và dữ liệu push đi qua Google; trước production vẫn phải kiểm tra thiết bị mục tiêu có Google Play services, API/quota/rate limits và vận hành phù hợp.

Kế hoạch implementation:
1. `push_device_registrations`, PushService/PgPushRepository và mã hóa token đã có trong working tree, gắn registration với session. Khi logout, xóa registration của thiết bị/session đó; sau login tiếp theo app đăng ký lại. Người nhận đã chốt: admin và mọi user có quyền đọc alert trên node (`read` hoặc `write` grant), từng thiết bị đã đăng ký của mỗi người nhận.
2. `pushRoutes` factory có `POST /api/push/devices` và `DELETE /api/push/devices/:device_id`, nhưng hiện chưa mount vào app/startup nên chưa phải endpoint runtime. Wire factory/service sau khi xác nhận session ownership, auth Bearer, HTTPS-only production, giới hạn tần suất/kích thước và log không chứa token. Không tin user ID từ client. Định nghĩa behavior khi user bị disable.
3. Alert transitions `opened`/`acknowledged`/`resolved` đã enqueue `push_tasks` trong cùng transaction; task commit ở trạng thái pending. Cần xây consumer/worker claim task, lấy recipients và token thiết bị, rồi dispatch FCM. Tại thời điểm dispatch, truy vấn quyền hiện hành và gửi tới admin cùng user đang có quyền đọc alert trên node, không dùng snapshot ACL lúc transition. Pending tasks hiện tích lũy do chưa có consumer. Retry có backoff, dedupe theo event/recipient best-effort và xử lý token lỗi; không tuyên bố exactly-once.
4. `createFcmSender` HTTP v1 sender có trong source nhưng chưa được gọi bởi dispatch. Nối sender/credential provider qua HTTPS sau khi xác nhận vận hành và tương thích Bun; credentials chỉ qua secret manager/runtime secret, tuyệt đối không trong source, docs, image hay Git. Cô lập lỗi FCM khỏi transaction alert và đo queue/error mà không log token/payload nhạy cảm.
5. Tích hợp Android nhận notification/deep link; khi mở, đăng nhập nếu cần và tải trạng thái mới từ REST. Kiểm thử opened/acknowledged/resolved, ACK lặp, nhiều thiết bị, token rotation/invalid, retry, app nền/đóng và lỗi FCM.

Đăng ký/xóa token và các API app/backend phải dùng HTTPS trong production; credential server-to-FCM cũng chỉ truyền qua HTTPS. Không gửi secrets, dữ liệu cảm biến hoặc thông tin nhạy cảm trong push. Logout xóa đăng ký push gắn với thiết bị/session; khi đăng nhập lại app đăng ký lại. Quyền người nhận được đánh giá tại thời điểm dispatch. Lock-screen content, payload (notification/data-only) và deep link chưa chốt; không suy diễn chúng từ trigger hoặc recipients đã chốt. Push không thay thế lịch sử cảnh báo, buzzer tại chỗ hay kênh an toàn độc lập. Không dùng Zalo.

### Quyết định bắt buộc trước khi triển khai Android/FCM

- Cơ chế auth native và ranh giới CSRF/Origin cho native requests; session/cookie storage, expiry, logout và revoke.
- Ứng dụng/thiết bị Android mục tiêu, API tối thiểu, host/TLS và phương án thiết bị không có Google Play services.
- Người nhận đã chốt: admin và mọi user có quyền đọc alert trên node (`read` hoặc `write` grant) tại thời điểm dispatch, tới từng thiết bị đã đăng ký. Grant/revoke trước dispatch được phản ánh khi xác định recipients; xử lý user disabled vẫn cần thiết kế.
- Token model hiện trong source gắn registration với session; logout xóa registration của thiết bị/session, đăng nhập lại app đăng ký lại. Cần rà soát retention/quyền riêng tư và xác nhận contract này qua tích hợp thực tế.
- Nội dung hiển thị trên lock screen, kiểu FCM payload/deep link và có cho user tắt loại push nào không. Trigger `opened`/`acknowledged`/`resolved` và nhóm người nhận đã chốt.
- Outbox/retry/dedupe, giới hạn gửi, chính sách khi FCM lỗi lâu, theo dõi vận hành và chi phí/quota.
- Chọn SDK/API server và secret manager sau khi kiểm tra Bun compatibility; tuyệt đối không đặt service-account key trong repo.

## Lát cắt auth và quản trị access đã triển khai

Backend triển khai cho admin browser cùng origin: `POST /api/auth/login`, `POST /api/auth/logout`, `GET /api/auth/me`; native Android dùng `POST /api/auth/native/login` và `POST /api/auth/native/logout` theo contract phía trên. Admin bootstrap qua CLI, không có signup hoặc endpoint tạo admin. `POST /api/users` tạo user con; các route grant/revoke/disable được liệt kê ở phần CSRF và phân quyền. Route mutation yêu cầu session admin, `Origin` exact-match `AUTH_ORIGIN` và `Content-Type: application/json`; từ chối origin thiếu/null/khác hoặc content type khác. Đây là kiểm tra origin/content-type của lát cắt hiện tại, không phải CSRF-token flow tổng quát. Cookie là opaque session HttpOnly, SameSite=Lax, Secure ở production (tên `__Host-session` với `Path=/`, không `Domain`; local dùng `session`); token ngẫu nhiên 256-bit chỉ lưu dạng SHA-256 hash trong PostgreSQL, session hết hạn sau 8 giờ và logout thu hồi ở server. Mật khẩu được xác minh bằng `Bun.password` Argon2id.

Bootstrap admin dùng `bun run bootstrap-admin`, yêu cầu terminal tương tác và nhập mật khẩu không echo; không chạy qua HTTP, không nhận mật khẩu qua argv/env. Transaction advisory lock cộng constraint singleton ở DB chống bootstrap đồng thời và cấm admin thứ hai. Native Bearer login/logout REST và `/ws/native` có implementation trong working tree qua contract riêng ở trên; chưa xác nhận deploy và chưa có Android app client. Push registration factory và sender có trong source nhưng factory chưa mount; các alert transition đã enqueue `push_tasks` pending trong transaction, song chưa có consumer/dispatch worker, nên pending tasks tích lũy và FCM end-to-end chưa triển khai. Đây là phần còn lại của yêu cầu Android/push, không phải yêu cầu bị loại bỏ. Không cho phép thiếu Origin ở browser mutation routes và không coi Origin là xác thực cho native client.

Login rate limit hiện là bộ đếm trong bộ nhớ của **một process**: tối đa 8 lần sai mỗi IP trong 15 phút, tối đa 10.000 IP được theo dõi; khi đầy từ chối IP mới. Dùng peer IP trực tiếp của Bun và bỏ qua hoàn toàn `X-Forwarded-For`. Nếu có reverse proxy, backend chỉ nhìn thấy peer proxy và các client có thể cùng bị tính vào một bucket; triển khai production phải cô lập đường kết nối để client không thể giả mạo proxy peer và chấp nhận/kiểm thử giới hạn này. Không có hỗ trợ trusted-proxy header hay giới hạn chia sẻ giữa nhiều instance; multi-instance cần thiết kế rate-limit phân tán riêng.

Production bắt buộc `AUTH_ORIGIN` HTTPS và cookie Secure. HTTPS termination, proxy isolation, backup/rotation secrets và vận hành TLS là trách nhiệm triển khai; không expose HTTP backend trực tiếp ra Internet. HTTP chỉ dành local development trên localhost. Browser WebSocket handshake/auth tại `GET /ws` có implementation trong source theo contract trên, nhưng chưa xác nhận deploy; luồng user con, phân quyền REST đầy đủ và CSRF-token flow tổng quát vẫn là phạm vi riêng.
