# MQTT giữa node và backend

## Phạm vi và nguồn sự thật

Hệ thống dự kiến 5–10 node, trong đó demo có 2 ESP32 thật (`kho_A_01`, `kho_A_02`), dùng DHT22, MQ-2, quạt và buzzer. Mosquitto là broker; tài liệu này phân biệt contract với trạng thái source, không xác nhận môi trường đã chạy hay deploy. Source `index.ts` nối command client/service và REST routes vào backend startup; migration `0009_mock_ping_commands` tạo bảng command và `0010_command_pong_deadline` thêm deadline phản hồi. Test tích hợp dùng một MQTT client giả làm node không có hardware; không có kết quả kiểm tra firmware thực hay Wokwi. Source wiring và test không chứng minh broker/runtime/deployment production đã hoạt động. Backend hiện chưa subscribe `status`/`event`; firmware source không implement mock command handler.

Contract gốc là `granary/<node_id>/{telemetry,status,event,cmd,config}`. Thời điểm lưu do server gán khi nhận, không yêu cầu đồng bộ đồng hồ ESP32. Chỉ xử lý node đã đăng ký; node lạ bị bỏ qua và ghi log, không tự tạo node.

## Topic và chiều dữ liệu

| Topic | Chiều | QoS / retain | Ý nghĩa |
|---|---|---|---|
| `granary/<node_id>/telemetry` | node → backend | 0 / không | Số đo và trạng thái định kỳ |
| `granary/<node_id>/status` | node → backend | 1 / có | Trạng thái kết nối; dùng LWT |
| `granary/<node_id>/event` | node → backend | 1 / không | Chuyển trạng thái hoặc lỗi cảm biến |
| `granary/<node_id>/mock/cmd` | backend → mock node | 1 / không | Lệnh thử `ping`, không điều khiển actuator |
| `granary/<node_id>/mock/ack` | mock node → backend | 1 / không | Phản hồi `pong` tương quan với `ping` |
| `granary/<node_id>/cmd` | backend → node | Chưa chốt | Lệnh actuator tương lai; cần safety contract riêng |
| `granary/<node_id>/config` | backend → node | 1 / có theo kế hoạch gốc | Cấu hình; chưa triển khai, cần contract riêng |

Theo source được rà tại thời điểm cập nhật tài liệu, backend subscribe `granary/+/telemetry` với QoS 0, sau đó validate/ingest và lưu telemetry qua application runtime. `status`/`event` chưa được subscribe hoặc xử lý. Command mock ping được nối vào startup trong `index.ts` (REST route, service/repository, MQTT client và persistence); migration DB cần được áp dụng để chạy. Integration test dựng mock node client, không kiểm thử firmware hoặc Wokwi. Command actuator và `config` chưa được triển khai. MQTT QoS 1 có thể giao trùng; QoS 0 có thể mất. Ingestion còn dùng hàng đợi RAM có giới hạn 100 bản tin; khi đầy hoặc hết thời gian drain lúc shutdown, bản tin có thể bị bỏ. Không suy ra lưu đủ mọi mẫu đã đo chỉ từ việc subscribe. Source không xác nhận môi trường/deployment đã hoạt động.

## Telemetry

Ví dụ contract gốc:

```json
{
  "node_id": "kho_A_01",
  "temperature": 32.5,
  "humidity": 78.2,
  "gas": 820,
  "fan": 0,
  "buzzer": 0,
  "mode": "auto",
  "state": "NORMAL",
  "sensor_ok": true,
  "rssi": -61,
  "uptime": 3600
}
```

`temperature` là °C, `humidity` là % độ ẩm không khí, `gas` là giá trị đo MQ-2 theo thang hiệu chuẩn của firmware, không mặc định là ppm. Trong contract hiện tại, `sensor_ok` chỉ phản ánh DHT; nó không xác nhận MQ-2/gas hợp lệ hoặc đã hết warmup. Payload chưa có trường trạng thái warmup gas, nên backend không thể xác định đáng tin cậy mẫu gas nào nằm trong thời gian warmup chỉ từ contract này. `fan`/`buzzer` trong ví dụ dùng 0 hoặc 1; `rssi` là dBm, `uptime` là giây. `mode` và `state` phải được hai bên thống nhất đầy đủ tập giá trị; ví dụ trên không định nghĩa toàn bộ enum. Không có `soil_humidity`.

Backend cần giới hạn kích thước payload, kiểm tra JSON, kiểu, giá trị hữu hạn và phạm vi hợp lý; đối chiếu `node_id` payload với segment topic và danh sách node đã đăng ký. Bản tin sai bị bỏ qua, ghi log có giới hạn, không ghi dữ liệu rác. **Chưa chốt** cách biểu diễn số đo khi cảm biến lỗi (`null`, giữ giá trị cũ hay cách khác): firmware và backend phải thống nhất trước khi áp dụng validation; không tự coi giá trị lỗi là số đo thật. Không ghi bí mật hoặc payload tùy ý vào log.

Chu kỳ telemetry đã chốt là 10 giây, dùng hằng số; không phải giá trị có thể thay đổi qua `interval_s`/dashboard. Backend chỉ coi telemetry có thể quan sát sau khi nhận SUBACK thành công cho subscription telemetry. Khi chưa nhận SUBACK thành công, đang reconnect/resubscribe, connection close hoặc offline, freshness là `unknown`. Khi subscription đã được xác nhận và còn hiệu lực, quá 30 giây kể từ telemetry hợp lệ gần nhất theo thời gian nhận server là `stale`, không kết luận node offline; node chưa từng có telemetry hợp lệ là `no_telemetry`. Semantics freshness này được implement trong thay đổi backend tương ứng và đã có unit/integration tests. Đây không khẳng định thay đổi đã deploy. Thời gian nhận phản ánh lúc server nhận chứ không nhất thiết lúc đo, đặc biệt khi reconnect hoặc gửi bù; contract chưa có timestamp hay ID mẫu nên không thể suy ra thứ tự đo chính xác hoặc khử trùng đáng tin cậy.

## Status và event

Kế hoạch gốc mô tả node publish `online` khi kết nối và đặt LWT `offline`, cả hai retained; đây chưa phải quyết định contract mới. Payload `status`, cách dùng LWT, QoS/retain và cách hợp nhất với telemetry **chưa chốt**. Không dùng LWT/retained status làm căn cứ thay semantics telemetry đã chốt: chu kỳ 10 giây; chỉ quan sát sau SUBACK subscribe telemetry thành công; reconnect/resubscribe, connection close hoặc offline là `unknown`; sau SUBACK thành công, `stale` khi quá 30 giây không có telemetry hợp lệ; node chưa có telemetry là `no_telemetry`. `stale` không đồng nghĩa `offline`. Cần thống nhất payload, trường và event với firmware trước khi triển khai parser. Event có thể bị giao trùng do QoS 1; không tự tạo nhiều cảnh báo cho cùng một chuyển trạng thái.

## Mock ping (chỉ kiểm tra đường đi lệnh/ack)

Đây là contract mock duy nhất hiện được mô tả cho command; nó không điều khiển quạt, buzzer hay actuator nào. REST yêu cầu đăng nhập: admin được phép trên mọi node; user cần grant `write` trên node đích (`write` bao gồm `read`). Không suy ra quyền này từ quyền ACK alert; đây là quyền dành riêng cho mock ping. Kiểm tra node/grant tại mỗi request.

REST gửi lệnh qua `POST /api/nodes/:id/commands` với body:

```json
{"type":"ping"}
```

Backend tạo `command_id` dạng UUID và dùng cùng ID làm correlation ID xuyên suốt DB/API và MQTT. Command được gửi QoS 1, không retained tới `granary/<node_id>/mock/cmd`; payload MQTT:

```json
{"command_id":"550e8400-e29b-41d4-a716-446655440000","type":"ping"}
```

Mock node phản hồi QoS 1, không retained trên `granary/<node_id>/mock/ack`:

```json
{"command_id":"550e8400-e29b-41d4-a716-446655440000","status":"pong"}
```

REST `GET /api/nodes/:id/commands/:command_id` trả riêng `publish_status` và `result`. Publish MQTT QoS 1 thành công (PUBACK callback) cập nhật `publish_status=published`; PUBACK không phải `pong`, không cập nhật `result` và không chứng minh node đã xử lý. Không nhận callback publish trong 5 giây được ghi `publish_status=publish_unknown`, còn lỗi publish xác định được ghi `publish_failed`; trong cả hai trường hợp `result` vẫn độc lập. Mock node chỉ được coi là đã trả lời khi có ack đúng topic/payload và cùng UUID; khi đó `result=pong`.

`ack_deadline_at` được lưu tại thời điểm tạo command, mặc định 30 giây. Sau deadline mà chưa có ack khớp, repository chuyển `result` từ `pending` sang `unknown` khi GET trạng thái hoặc khi xử lý ack đến muộn; không có retry application-command. QoS 1 vẫn có thể retransmit ở tầng giao thức. Ack sai định dạng/topic/UUID không hoàn tất command; duplicate ack không đổi kết quả đã ghi. Source `index.ts` nối các route/service/client khi startup, nhưng source/migration không chứng minh deploy. Integration tests dùng MQTT mock node không có hardware; không tuyên bố firmware hoặc Wokwi đã được kiểm thử.

### Command actuator trong tương lai

Mọi lệnh có tác động actuator (bao gồm quạt/buzzer) nằm ngoài mock ping và cần safety contract riêng được firmware/hardware owner phê duyệt trước khi cấp quyền hoặc triển khai. Contract riêng phải xác định action allowlist, interlock/fail-safe, điều kiện từ chối, quyền, audit, expiry, ack, dedupe, timeout và hành vi mất mạng. Không tự bật quạt vì gas/khói, không tự mute cảnh báo an toàn, không bypass local safety; backend/broker không phải vòng điều khiển an toàn. Không tái sử dụng mock ping như bằng chứng an toàn hoặc như cơ chế điều khiển actuator.

Ví dụ config gốc:

```json
{"hum_on": 80, "hum_off": 70, "temp_alarm": 45, "gas_alarm": 1500, "interval_s": 10}
```

Backend chỉ có thể kiểm tra kiểu, tính đầy đủ, miền giá trị và invariant đã được owner firmware/hardware phê duyệt; `hum_off < hum_on` là invariant logic, không tự xác nhận ngưỡng phù hợp với kho, cảm biến, actuator hay an toàn. Phạm vi nhiệt độ/gas, đơn vị/hiệu chuẩn, biên inclusive/exclusive, warmup, versioning, persistence/reboot, rollback và fallback khi config sai cần firmware/hardware chốt. Không publish config sai hoặc chưa được phê duyệt. Config retained được broker phát lại cho subscriber; gửi bản **đầy đủ**, versioned và có quy tắc thay thế/rollback để tránh node dùng config cũ/không tương thích. Retained config không phải command an toàn và có thể áp dụng sau reconnect; không chứa thao tác tức thời nguy hiểm. Publish không chứng minh firmware đã xác thực, áp dụng hay lưu cấu hình; muốn xác nhận cần ack/version trong telemetry hoặc event và contract cụ thể.

### Cấu hình MQTT và chu kỳ telemetry

Yêu cầu hiện tại chốt chu kỳ telemetry 10 giây bằng **hằng số**; tài liệu triển khai cũ lại cho chỉnh ngưỡng và `interval_s` qua dashboard. Firmware hiện tại cũng dùng hằng số telemetry 10 giây và chưa xử lý config MQTT. Chưa tìm thấy route/publisher/schema lưu config trong backend; command ping route/service/client được nối startup nhưng không liên quan đến config. Các bước config dưới đây là thiết kế, không phải khả năng hiện hành.

Nếu được phê duyệt, backend có thể nhận yêu cầu config, kiểm tra node/grant, validate nguyên bản đầy đủ theo schema/version và miền đã được firmware xác nhận, lưu desired config/audit, rồi publish retained. Cần tách desired config (điều định cấu hình) khỏi reported/applied config (firmware xác nhận đã áp dụng); UI phải thể hiện `pending/unknown` đến khi có xác nhận firmware. Server-side validation không chứng minh config an toàn. Chu kỳ telemetry vẫn 10 giây, `interval_s` không điều khiển chu kỳ qua MQTT/dashboard. Trước implementation, quyết định xem firmware có nhận ngưỡng từ xa hay chỉ hằng số, nguồn ưu tiên khi retained khác giá trị mặc định, schema/version tương thích, retained config cũ khi node bị reset/thu hồi, và có giữ/bỏ `interval_s` vì tương thích cũ. Không tự ý đổi payload hoặc hứa hiệu lực trước khi thống nhất.

### Các quyết định riêng cho command actuator/config trong tương lai

- Owner firmware/hardware phê duyệt từng actuator/action, tình huống sử dụng, vùng hoạt động và điều kiện từ chối; đánh giá hazard/impact trước khi cho phép manual override hoặc mute. Nếu chưa có đánh giá, backend không cung cấp điều khiển đó.
- Mock ping POST: admin hoặc user có `write` trên node; GET trạng thái cho admin hoặc user có `read`/`write`. Đây là quyền mock ping, không suy ra từ ACK alert hay mở quyền actuator/config. Các quyền actuator/config cần chốt riêng.
- Mock ping chỉ dùng schema `{"type":"ping"}`, UUID correlation, QoS 1 non-retained trên hai topic `mock/cmd` và `mock/ack`. PUBACK cập nhật `publish_status`, không phải `pong`; callback publish timeout 5 giây thành `publish_unknown`, còn không nhận pong trước `ack_deadline_at` 30 giây thành `result=unknown` khi GET/ack xử lý. Không retry application-command.
- Mọi command actuator/config trong tương lai cần contract riêng, bao gồm quyền, safety review, command ID/expiry/ack, dedupe, timeout/retry policy, rate limit và trạng thái UI khi mất kết nối.
- Chốt config schema/version, ngưỡng theo phần cứng và đơn vị, invariant/range, persistence, default/fallback, rollback, retained-message lifecycle và ack báo applied.
- Xác định firmware local policy/interlock có quyền tối cao và hành vi khi MQTT/server mất mạng, stale sensor hoặc reboot; không chuyển trách nhiệm safety sang backend.
- Các mock ping route, DB, MQTT client và ACL đã có trong source; migration cần apply. Điều này không khẳng định firmware handler hoặc deployment đã có. Chỉ triển khai command actuator sau khi chốt contract riêng; dùng broker/DB cô lập cho integration tests.

## Vận hành và an toàn

- Mosquitto tắt anonymous, dùng password file và ACL. Trong `docker/mosquitto/acl`, user `backend` được đọc `granary/+/mock/ack` và publish `granary/+/mock/cmd`; credential node `%u` chỉ được đọc `granary/%u/mock/cmd` và publish `granary/%u/mock/ack`. Các quyền telemetry/status/event/config được giới hạn riêng theo ACL hiện có. Không đưa mật khẩu vào repo; dùng TLS khi đi qua mạng không tin cậy. ACL trong source không chứng minh broker đã cấu hình/deploy ở môi trường nào.
- Backend và node reconnect có backoff; node tiếp tục điều khiển cục bộ khi mất mạng. Giới hạn log, giám sát lỗi kết nối và lỗi ghi DB. Nếu lưu DB thất bại, không tuyên bố bản tin đã lưu; QoS 0 không bảo đảm phát lại. Cơ chế hàng đợi/gửi bù bền vững chưa chốt.
- Không dùng MQTT làm cơ chế an toàn duy nhất: MQ-2 cần làm nóng và hiệu chuẩn, ngưỡng phụ thuộc phần cứng; buzzer và logic quạt phải hoạt động tại node ngay cả khi broker/server mất kết nối.

## Đối chiếu trước tích hợp

1. Chốt payload `status`/LWT, `event`, các enum và biểu diễn lỗi cảm biến; thử với cả hai node thật và node giả. Semantics `stale` không thay thế contract LWT.
2. Chốt xung đột ngưỡng hằng số/config, miền giá trị, an toàn lệnh/mute và timeout; chu kỳ 10 giây đã là hằng số. Kiểm tra config retained sau reconnect.
3. Thử topic sai, node lạ, JSON sai, LWT, reconnect, QoS giao trùng và DB lỗi; xác nhận UI không báo lệnh đã thực thi chỉ vì publish thành công.
