# 2. Kiến trúc và luồng hệ thống

## Tổng quan

```mermaid
flowchart TD
    N[ESP32: cảm biến, quạt, buzzer] -->|Telemetry, status, event| M[Mosquitto MQTT]
    X[Node giả lập] -->|Telemetry, status, event| M
    M -->|Subscribe| B[Backend Bun và Elysia]
    B -->|Publish lệnh và config| M
    M -->|Lệnh và config| N
    B -->|Đọc ghi| D[(PostgreSQL)]
    W[Web dashboard] -->|REST và WebSocket| B
    A[Ứng dụng Android] -->|REST và WebSocket| B
```

Thiết kế một tiến trình backend là điểm khởi đầu, không giả định scale nhiều instance. Node tự điều khiển khi mất mạng; broker/backend không nằm trên vòng điều khiển cục bộ. MQTT reconnect và khôi phục subscribe là bắt buộc; không suy ra delivery bảo đảm cho telemetry QoS 0.

## Luồng telemetry

1. ESP32 hoặc simulator publish bản tin lên `granary/<node_id>/telemetry` theo chu kỳ 10 giây; chu kỳ này là hằng số, không phải cấu hình runtime từ dashboard.
2. Backend kiểm tra topic, JSON, schema, đối chiếu ID payload và topic, và node đã đăng ký; gắn thời điểm server nhận. Bản tin sai hoặc node lạ bị bỏ qua và ghi log phù hợp.
3. Ghi reading vào PostgreSQL; cập nhật thời điểm nhận telemetry hợp lệ và freshness quan sát được. Backend chỉ coi telemetry có thể quan sát sau khi nhận SUBACK thành công cho subscription telemetry. Khi chưa có SUBACK thành công, đang reconnect/resubscribe, connection close hoặc offline, trạng thái là `unknown`; sau khi subscription được xác nhận, quá 30 giây không có telemetry hợp lệ thì `stale`, không kết luận node offline. Node chưa từng gửi telemetry hợp lệ được phân biệt riêng và ưu tiên là `no_telemetry`. Đánh giá rule cảnh báo dựa trên dữ liệu hợp lệ và ngưỡng của node.
4. Sau khi lưu thành công, phát sự kiện realtime WebSocket cho browser được phép. Telemetry và mọi chuyển trạng thái alert (`open`, `ack`, `resolved`) được phát qua cùng kênh; alert chỉ phát sau khi transaction DB commit. ACL per-node được kiểm tra phía server. Client tải snapshot ban đầu qua REST và resync qua REST sau reconnect. WS là best-effort: không có replay, không đảm bảo event không mất/lặp hoặc có thứ tự. Native Bearer login/logout REST và `/ws/native` đã có trong source, nhưng Android app client chưa có và chưa xác nhận deploy. Push registration routes được mount và FCM worker được khởi chạy từ composition root chỉ khi đồng thời cấu hình `FCM_PROJECT_ID` và `FCM_TOKEN_ENCRYPTION_KEY`; khi tắt FCM, routes/worker không chạy. Alert transitions vẫn enqueue `push_tasks` pending trong transaction, nên task có thể tích lũy khi worker không chạy. Source wiring không xác nhận môi trường production, Google ADC credentials, kết nối FCM thật hay delivery tới thiết bị.

MQTT QoS 0 có thể mất bản tin; không tuyên bố có lịch sử đầy đủ nếu node/broker mất mạng. `created_at` phản ánh thời điểm backend nhận, không phải thời điểm đo. Giải pháp gửi bù và timestamp cảm biến cần contract riêng nếu muốn thêm.

## Trạng thái và cảnh báo

Chu kỳ telemetry là 10 giây bằng hằng số. Chỉ coi backend quan sát telemetry sau SUBACK subscribe telemetry thành công; trước SUBACK, khi reconnect/resubscribe, connection close hoặc offline thì freshness là `unknown`. Khi subscription được xác nhận, quá 30 giây không nhận telemetry hợp lệ là `stale`, không phải `offline`; node chưa từng có telemetry là `no_telemetry`. Backend tính rule từ telemetry; dù topic `event` có trong contract, backend hiện chưa subscribe/ingest event firmware. Chống trùng và semantics event cần hoàn thiện khi tích hợp topic đó; xem [cảnh báo](07-canh-bao.md). Yêu cầu sản phẩm là realtime telemetry và các chuyển trạng thái alert `open`/`ack`/`resolved` qua Bun native WebSocket cho web và Android. Lát cắt môn học trước mắt triển khai browser; browser dùng session, kiểm tra Origin và ACL per-node. Client resync trạng thái qua REST; WS best-effort, không cam kết replay hay ordering. Native Bearer login/logout REST và `/ws/native` đã có trong source; Android app client chưa có và chưa xác nhận deploy. App Android nền/đóng vẫn cần push: registration routes (`POST /api/push/devices`, `DELETE /api/push/devices/:device_id`) và worker FCM được mount/chạy khi đồng thời cấu hình `FCM_PROJECT_ID` và `FCM_TOKEN_ENCRYPTION_KEY`; khi thiếu cả hai, routes/worker không chạy. Alert transitions vẫn enqueue `push_tasks` pending trong transaction, nên task có thể tích lũy khi worker tắt. Trigger là transition thật `opened`, `acknowledged` hoặc `resolved`; ACK lặp không tạo thêm task. Người nhận đã chốt là admin và mọi user hiện có quyền đọc alert trên node (`read` hoặc `write` grant), gửi tới từng thiết bị đã đăng ký của họ; quyền được đánh giá tại thời điểm dispatch. Logout xóa đăng ký push của thiết bị/session, đăng nhập lại app đăng ký lại; API dùng HTTPS trong production. Payload/nội dung hiển thị chưa chốt. Source wiring không xác nhận ADC/runtime credentials, FCM live delivery hoặc deployment; FCM acceptance cũng không đảm bảo thiết bị nhận push.

## Mock ping (source wiring; chưa xác nhận deploy)

Command source hiện giới hạn ở mock ping, không điều khiển actuator. Client đã đăng nhập gọi `POST /api/nodes/:id/commands` với `{"type":"ping"}`; admin gửi tới mọi node, user cần grant `write` trên node. Backend tạo UUID `command_id` làm correlation ID và publish QoS 1 non-retained tới `granary/<node_id>/mock/cmd`; mock node trả `{"command_id":"<uuid>","status":"pong"}` QoS 1 non-retained trên `granary/<node_id>/mock/ack`. `GET /api/nodes/:id/commands/:command_id` đọc trạng thái; admin hoặc user có `read`/`write` trên node được xem.

`publish_status` (`pending`, `published`, `publish_failed`, `publish_unknown`) khác `result` (`pending`, `pong`, `unknown`). MQTT PUBACK callback cập nhật trạng thái publish, không xác nhận node xử lý. `ack_deadline_at` được lưu ở thời điểm tạo, mặc định 30 giây; GET hoặc ack muộn sau deadline chuyển `result` sang `unknown`. Không retry application-command. Source `index.ts` wires command route/service/repository/client và ACL nằm trong `docker/mosquitto/acl`; migration `0009`/`0010` cần apply. Integration tests dùng mock client không hardware; firmware/Wokwi chưa được kiểm thử và không có tuyên bố deploy. Lệnh actuator tương lai cần safety contract riêng. Config MQTT retained và điều khiển ngưỡng vẫn là phạm vi riêng; chu kỳ telemetry 10 giây không điều chỉnh qua `interval_s`/dashboard.

## Hỏng hóc và phục hồi

- Backend/broker mất kết nối: tự kết nối lại có backoff; node duy trì điều khiển cục bộ; dữ liệu QoS 0 trong lúc mất kết nối có thể mất.
- PostgreSQL lỗi: không phát reading như đã lưu; log, quan sát lỗi và xác định chính sách bỏ/đệm bản tin. Bộ đệm RAM không bảo đảm chống mất dữ liệu khi tiến trình chết.
- WebSocket ngắt: client reconnect và resync REST; không coi kết nối là hàng đợi tin nhắn. Contract hiện tại best-effort, không có replay hoặc ordering guarantee; event có thể mất/lặp. Không cam kết exactly-once.
- Android app nền/đóng: WS không đủ; push Android là yêu cầu bắt buộc. FCM đã được chọn; trigger là transition alert thực sự `opened`, `acknowledged` hoặc `resolved`, không phải mọi lần xử lý/retry. ACK lặp/idempotent không tạo push. Người nhận đã chốt là admin và mọi user hiện có quyền đọc alert trên node (`read` hoặc `write` grant), gửi tới từng thiết bị đã đăng ký của họ; quyền được đánh giá tại dispatch. Logout xóa đăng ký của thiết bị/session và app đăng ký lại sau login; đăng ký/xóa dùng HTTPS. Retry/queue và fallback vẫn cần thiết kế. Đã chấp nhận việc định danh thiết bị và dữ liệu push đi qua Google. Credential FCM phải nằm trong secret manager hoặc cấu hình bí mật ngoài repo, tuyệt đối không commit; delivery best-effort, không bảo đảm nhận/thời điểm/exactly-once.
- Broker restart: xem lại retained/LWT và đồng bộ trạng thái theo telemetry; không coi status cũ là bảo đảm node đang sống.

Chi tiết API, bảo mật, MQTT và quy tắc cạnh báo ở các tài liệu chuyên đề; những payload hoặc hành vi mới là đề xuất cho đến khi nhóm chấp thuận.
