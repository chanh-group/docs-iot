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
4. Sau khi lưu thành công, phát sự kiện WebSocket cho client được phép. Client tải dữ liệu ban đầu và đồng bộ lại qua REST sau khi reconnect.

MQTT QoS 0 có thể mất bản tin; không tuyên bố có lịch sử đầy đủ nếu node/broker mất mạng. `created_at` phản ánh thời điểm backend nhận, không phải thời điểm đo. Giải pháp gửi bù và timestamp cảm biến cần contract riêng nếu muốn thêm.

## Trạng thái và cảnh báo

Chu kỳ telemetry là 10 giây bằng hằng số. Chỉ coi backend quan sát telemetry sau SUBACK subscribe telemetry thành công; trước SUBACK, khi reconnect/resubscribe, connection close hoặc offline thì freshness là `unknown`. Khi subscription đã được xác nhận, quá 30 giây không nhận telemetry hợp lệ là `stale`, không phải `offline`; node chưa từng có telemetry là `no_telemetry`. Các quy tắc này chỉ là semantics trạng thái quan sát, không chốt LWT hay cách phát node status qua WebSocket. Backend tính rule từ telemetry, kết hợp event firmware với chống trùng; xem [cảnh báo](07-canh-bao.md). Việc app Android chạy nền/đóng không đảm bảo còn kết nối WebSocket.

## Luồng điều khiển

1. Client đăng nhập bằng session; gửi REST command có xác thực và quyền tương ứng.
2. Backend validate node/lệnh, ghi lịch sử, publish QoS 1 tới `granary/<node_id>/cmd`.
3. API chỉ báo trạng thái gửi/chấp nhận theo những gì xác minh được; publish thành công không chứng minh firmware đã nhận hay thực thi. Quan sát fan/mode trong telemetry tiếp theo; nếu cần xác nhận từng lệnh phải chốt thêm command ID/ack contract.
4. Firmware tự đưa chế độ thủ công về auto sau 10 phút theo tài liệu gốc. Không tự bật quạt chỉ vì có khói; thiết kế an toàn vẫn thuộc firmware.

Config MQTT retained cho ngưỡng theo tài liệu gốc. Chu kỳ telemetry 10 giây dùng hằng số, không điều chỉnh qua `interval_s`/dashboard; các ngưỡng và hiệu lực config từ xa vẫn cần chốt với firmware.

## Hỏng hóc và phục hồi

- Backend/broker mất kết nối: tự kết nối lại có backoff; node duy trì điều khiển cục bộ; dữ liệu QoS 0 trong lúc mất kết nối có thể mất.
- PostgreSQL lỗi: không phát reading như đã lưu; log, quan sát lỗi và xác định chính sách bỏ/đệm bản tin. Bộ đệm RAM không bảo đảm chống mất dữ liệu khi tiến trình chết.
- WebSocket ngắt: client reconnect và đồng bộ REST; không coi kết nối là hàng đợi tin nhắn.
- Broker restart: xem lại retained/LWT và đồng bộ trạng thái theo telemetry; không coi status cũ là bảo đảm node đang sống.

Chi tiết API, bảo mật, MQTT và quy tắc cạnh báo ở các tài liệu chuyên đề; những payload hoặc hành vi mới là đề xuất cho đến khi nhóm chấp thuận.
