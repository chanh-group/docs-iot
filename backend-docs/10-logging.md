# 10. Logging và tương quan sự kiện

## Mục tiêu và phạm vi

Logging là hạ tầng xuyên suốt, giúp trả lời: **chuyện gì xảy ra, với node/user nào, lúc nào, kết quả ra sao và tìm các bước liên quan bằng gì**. Ưu tiên log có cấu trúc và có thể hành động, không tăng số dòng chỉ để có vẻ đầy đủ. Đây là thiết kế dự kiến; backend chưa triển khai logger hay kiểm chứng hiệu năng.

Đề xuất **Pino** cho structured logging, JSON mỗi dòng trong production và `pino-pretty` chỉ dùng lúc phát triển cục bộ. Bun/Elysia chưa được xác minh với phiên bản Pino/transport cụ thể: khi triển khai cần khóa phiên bản, thử startup, logging, shutdown và tải thực tế trên Bun. Không thêm thư viện tracing hay hệ thống thu thập log phân tán chỉ cho quy mô 5–10 node nếu chưa cần.

## Ranh giới và nơi đặt code

Thêm `src/infrastructure/logging/` trong cấu trúc gợi ý: cấu hình logger, redaction, tạo context và tích hợp lifecycle HTTP. Composition root tạo logger và truyền dependency cho adapter/use case cần log. Domain rule thuần không import Pino, không tự ghi log; lớp điều phối log kết quả hoặc thay đổi trạng thái. Không bắt buộc tạo `ILogger`, wrapper hay class cho mọi hàm; dùng interface nhỏ khi thật sự cần tách dependency/kiểm thử.

| Nguồn | Sự kiện đáng ghi | Context hữu ích |
|---|---|---|
| HTTP | Kết thúc request, lỗi xử lý, thất bại auth/phân quyền | `requestId`, method, route template, status, `durationMs`, user ID sau xác thực |
| MQTT | Kết nối/ngắt/reconnect, payload không hợp lệ, node lạ, lỗi ingest/publish | `messageId` nội bộ, topic đã kiểm soát, `nodeId`, loại, kết quả |
| Alert | Mở/ack/resolve, lỗi đánh giá rule | `nodeId`, `alertId`, `alertType`, trạng thái trước/sau, nguồn |
| Command | Yêu cầu, kết quả publish hoặc thất bại | `requestId`, `commandId`, `nodeId`, user ID, `publishStatus` |
| WebSocket | Handshake bị từ chối, kết nối/ngắt, lỗi gửi quan trọng | `connectionId`, user ID sau xác thực, lý do an toàn |
| Push | Yêu cầu gửi, kết quả provider an toàn, retry/thất bại cuối, token bị từ chối/thu hồi | `alertId`, user/device ID nội bộ, provider message ID nếu có; tuyệt đối không log registration token hay credential |
| DB/hệ thống | Migration/startup, lỗi DB, shutdown, thao tác chậm | operation, thời gian, mã lỗi an toàn; không chứa dữ liệu nhạy cảm |

Audit nghiệp vụ như lịch sử lệnh và xác nhận alert được lưu trong bảng nghiệp vụ; application log có thể bị xoay vòng/mất và **không thay thế audit record**.

## Schema log đề xuất

JSON một sự kiện mỗi dòng, đặt tên field nhất quán:

| Trường | Ý nghĩa |
|---|---|
| `time`, `level`, `msg` | Thời gian UTC, mức log, thông điệp ngắn; hình thức `time` phụ thuộc cấu hình Pino |
| `service`, `environment` | Tên service và môi trường, không chứa secret |
| `event` | Tên ổn định, ví dụ `http.request.completed`, `mqtt.ingest.failed`, `alert.opened` |
| `requestId`, `messageId`, `connectionId` | ID nội bộ cho từng phạm vi khi có |
| `traceId` | Chỉ có khi thực sự có trace context hợp lệ; không tự gọi request ID là trace ID |
| `nodeId`, `userId`, `commandId`, `alertId` | Context nghiệp vụ có liên quan và được phép ghi |
| `durationMs`, `statusCode`, `errorCode` | Thời gian, kết quả HTTP, mã lỗi đã chuẩn hóa khi phù hợp |
| `err` | Lỗi được serialize an toàn; stack chỉ trên log nội bộ sau kiểm tra/redaction |

Ví dụ minh họa, không phải output thực tế đã xác minh của một phiên bản Pino cụ thể:

```json
{"time":"2026-01-01T10:00:00.123Z","level":"info","service":"backend-iot","environment":"production","event":"http.request.completed","requestId":"req_9f2","method":"POST","route":"/api/nodes/:id/command","statusCode":202,"durationMs":18,"nodeId":"kho_A_01","commandId":"cmd_42","msg":"Command accepted for processing"}
{"time":"2026-01-01T10:00:00.140Z","level":"info","service":"backend-iot","environment":"production","event":"mqtt.command.published","requestId":"req_9f2","commandId":"cmd_42","nodeId":"kho_A_01","publishStatus":"published","msg":"Command published to broker"}
```

`202` và tên ID chỉ là ví dụ; HTTP response và trạng thái command thực tế phải theo [API](05-api.md). `published` không chứng minh node đã nhận hay thực thi.

## Request ID, trace ID và correlation

- **HTTP:** tạo `requestId` ngẫu nhiên cho mỗi request tại biên Elysia; đưa vào context/logger của request, response header `X-Request-Id` và log kết thúc/lỗi. Chỉ log route template, không log query string mặc định. Kiểm tra lifecycle hooks thực tế bao phủ validation failure, auth failure và lỗi chưa xử lý; log hoàn tất đúng một lần nếu có thể.
- **ID từ bên ngoài:** an toàn nhất là luôn tạo ID nội bộ mới. Nếu cần tiếp nhận `X-Request-Id` từ proxy/client, chỉ tin proxy đã cấu hình; validate độ dài/ký tự, loại bỏ giá trị sai và tránh log injection. Không dùng ID khách gửi để xác thực/phân quyền; không dùng làm metric label vì cardinality cao.
- **MQTT inbound:** contract hiện tại không có trace ID/correlation ID. Tạo `messageId` nội bộ cho mỗi lần nhận và giữ xuyên suốt parse → validate → DB → alert → WebSocket. Nếu firmware gửi trùng, mỗi lần nhận có thể có ID riêng; ID nội bộ không phải khóa idempotency và không chứng minh các message thuộc cùng sự kiện.
- **HTTP → lệnh MQTT:** giữ `requestId` trong quá trình ghi/publish và lưu/liên kết `commandId` nếu schema cho phép. MQTT payload gốc chưa có command ID; không khẳng định ghép chính xác telemetry phản hồi với lệnh. Muốn trace sang ESP32 hoặc ack theo lệnh cần mở rộng contract firmware, broker và backend rồi thống nhất với nhóm.
- **WebSocket browser:** route `GET /ws` dùng session cookie và yêu cầu `Origin` khớp `AUTH_ORIGIN`; trước mỗi event kiểm tra session và ACL node ở server. Payload `reading`/`alert` và giới hạn delivery được mô tả trong [06-auth-websocket.md](06-auth-websocket.md). Emit sau commit là best-effort, không có outbox/replay/ordering guarantee; event đang xử lý có thể gửi sau khi grant bị revoke. Không suy ra mọi event trên cùng kết nối thuộc cùng một HTTP request.
- **Push:** Android push khi app nền/đóng là yêu cầu production; FCM đã được chọn nhưng chưa triển khai. Push chỉ được yêu cầu khi alert thực sự transition sang `opened`, `acknowledged` hoặc `resolved`; ACK lặp không tạo push thêm. Người nhận đã chốt là admin và mọi user hiện có quyền đọc alert trên node (`read` hoặc `write` grant), gửi tới từng thiết bị đã đăng ký; quyền được kiểm tra tại thời điểm dispatch. Logout xóa đăng ký push của thiết bị/session và app đăng ký lại sau login; API dùng HTTPS trong production. Payload/nội dung hiển thị chưa chốt. Người dùng đã chấp nhận định danh thiết bị/dữ liệu qua Google. Không commit hoặc log device registration token/provider credentials, payload nhạy cảm hay nội dung đầy đủ thông báo; delivery best-effort, không xác nhận người dùng đã nhận/xem.
- **Distributed trace:** `traceId`/`spanId` theo W3C `traceparent` chỉ dùng khi chọn và triển khai tracing thật, validate trust boundary và propagate qua từng transport hỗ trợ. Không tự đặt một chuỗi bất kỳ thành trace chuẩn. OpenTelemetry/collector là lựa chọn tương lai, chưa phải dependency bắt buộc.

## Mức log và kiểm soát lưu lượng

- `error`: lỗi làm thao tác thất bại, mất kết nối kéo dài hoặc không lưu được dữ liệu; kèm operation và mã lỗi an toàn.
- `warn`: input sai, node lạ, timeout hoặc reconnect có thể phục hồi; giới hạn/tổng hợp log lặp để tránh bão log.
- `info`: startup/shutdown, trạng thái kết nối, request hoàn tất, chuyển trạng thái alert và kết quả command. Healthcheck và request lặp có thể giảm mức/lấy mẫu tùy vận hành, không che lỗi.
- `debug`/`trace`: chi tiết phục vụ chẩn đoán cục bộ, mặc định tắt ở production; không chứa secret dù ở debug.

Telemetry mỗi 10 giây/node có thể tạo khoảng 86.400 bản tin/ngày với 10 node. **Không mặc định log toàn bộ payload hoặc một dòng info cho mỗi bản tin thành công**; dữ liệu hợp lệ đã được lưu DB. Dùng counter/tổng hợp theo khoảng nếu cần, log lỗi và chuyển trạng thái có context; sampling/rate limit cho lỗi lặp phải giữ lại số lượng bị bỏ qua và không che sự cố bảo mật. Chốt chu kỳ tổng hợp và ngưỡng dựa trên đo đạc.

Structured JSON không tự làm I/O bất đồng bộ hoặc miễn phí: serialize, stdout bị chậm, disk đầy và transport có thể gây áp lực bộ nhớ/backpressure. Dùng cấu hình/transport tương thích Bun đã kiểm thử; không giả định Pino worker transport chạy đúng hoặc không mất log khi crash. Đo event-loop delay, throughput, CPU/memory, dung lượng và tốc độ log ở 5–10 node cùng tình huống broker/DB lỗi lặp. Không tạo hàng đợi không giới hạn, không chặn luồng ingest vô thời hạn. Cần chốt chính sách bounded buffer, block/drop, đếm log bị bỏ và cảnh báo mất log sau khi kiểm tra stack thực tế.

## Bảo mật và vận hành

- Không log password/hash, session ID/cookie, `Authorization`, CSRF token, MQTT credential, khóa/API secret, header/body nguyên bản, connection string chứa credential hoặc thông tin cá nhân không cần thiết. Allowlist trường là ưu tiên; Pino redaction là lớp bổ sung, không đảm bảo xóa secret nằm trong mọi chuỗi, exception hoặc nested payload.
- Validate và giới hạn dữ liệu từ bên ngoài trước khi log; không in raw payload lỗi. Làm sạch message/stack lỗi của DB/MQTT có thể chứa connection string hoặc dữ liệu request; trả lỗi chung cho client. Log bảo mật phải đủ điều tra nhưng không tạo kênh lộ secret.
- Production ghi JSON ra stdout/stderr; Docker log driver/collector chịu trách nhiệm thu thập, giới hạn kích thước và xoay vòng. Xác định người có quyền xem, thời gian lưu, đĩa và cảnh báo đầy; chính sách log **khác** yêu cầu giữ lịch sử telemetry vô thời hạn. Không tự tuyên bố có lưu bền vững khi container/runtime crash.
- Graceful shutdown: ngừng nhận việc mới, chờ các công việc đang xử lý theo timeout, flush/đóng logger theo API transport thực tế rồi thoát. Kiểm tra crash/kill và ghi rõ giới hạn mất log; không chờ vô hạn hoặc coi flush là xác nhận log đã lưu an toàn ở collector.
- `requestId` hỗ trợ tìm log; nếu response lỗi trả ID cho người dùng, không trả stack trace. Không dùng log thay healthcheck, metrics, alert vận hành hoặc audit DB.

## Checklist kiểm thử

1. Request thành công, validation lỗi, 401/403 và lỗi chưa xử lý: có đúng context, mã/latency phù hợp và cùng `requestId` giữa response và log; không lộ cookie/body.
2. MQTT message hợp lệ, sai JSON, node lạ và DB lỗi: `messageId` nhất quán trong một lần xử lý, có `nodeId` khi xác minh được; không log payload/secret, không khẳng định đã lưu nếu lỗi.
3. Command HTTP → publish: tìm được theo `requestId`/`commandId`; thử MQTT lỗi và bảo đảm không gắn nhãn executed.
4. WebSocket connect/reject/disconnect: `connectionId`, user và quyền chính xác; không log session hay gửi ID nhạy cảm cho client không liên quan.
5. Test redaction với các giá trị secret giả ở header, object lồng nhau và lỗi; kiểm tra trực tiếp output. Test xoay vòng, đầy đĩa/stdout chậm, shutdown và crash trong môi trường thử.
6. Load test chu kỳ 5 giây với 10 node và lỗi lặp; so sánh latency, CPU, memory, event-loop delay và tỷ lệ log bị bỏ với logging tắt/bật; điều chỉnh theo kết quả thực tế.
