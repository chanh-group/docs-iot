# MQTT giữa node và backend

## Phạm vi và nguồn sự thật

Hệ thống dự kiến 5–10 node, trong đó demo có 2 ESP32 thật (`kho_A_01`, `kho_A_02`), dùng DHT22, MQ-2, quạt và buzzer. Mosquitto là broker; backend Bun/Elysia và firmware ESP32 có một số lát cắt đã có trong source, nhưng tài liệu này là contract/hướng triển khai, không khẳng định môi trường đã chạy hay deploy. Source hiện tại nối telemetry ingestion vào `index.ts`: backend khởi động MQTT client, subscribe `granary/+/telemetry` và chuyển bản tin telemetry qua ingest/persistence. Firmware `src/main.cpp` chỉ publish telemetry, không subscribe/handle `cmd` hoặc `config`; `control.h` chỉ chạy điều khiển cục bộ. Backend không có command/config route hoặc đường MQTT publish cho lệnh/cấu hình. Backend hiện không subscribe `status`/`event`; contract của hai topic này vẫn chưa được triển khai. Runtime wiring trong source không chứng minh broker thực tế đã kết nối hoặc deployment đã hoạt động. Xem README của từng repo để biết phạm vi code và kiểm thử cụ thể.

Contract gốc là `granary/<node_id>/{telemetry,status,event,cmd,config}`. Thời điểm lưu do server gán khi nhận, không yêu cầu đồng bộ đồng hồ ESP32. Chỉ xử lý node đã đăng ký; node lạ bị bỏ qua và ghi log, không tự tạo node.

## Topic và chiều dữ liệu

| Topic | Chiều | QoS / retain theo kế hoạch gốc | Ý nghĩa |
|---|---|---|---|
| `granary/<node_id>/telemetry` | node → backend | 0 / không | Số đo và trạng thái định kỳ |
| `granary/<node_id>/status` | node → backend | 1 / có | Trạng thái kết nối; dùng LWT |
| `granary/<node_id>/event` | node → backend | 1 / không | Chuyển trạng thái hoặc lỗi cảm biến |
| `granary/<node_id>/cmd` | backend → node | 1 / không | Điều khiển quạt, tắt tiếng buzzer |
| `granary/<node_id>/config` | backend → node | 1 / có | Ngưỡng và chu kỳ gửi |

Theo source hiện tại, backend chỉ subscribe `granary/+/telemetry` với QoS 0, sau đó validate/ingest và lưu telemetry qua application runtime. `status` và `event` chưa được subscribe hoặc xử lý; `cmd` và `config` cũng chưa được publish/xử lý. Vì vậy, implementation hiện tại chỉ bao phủ telemetry, không phải toàn bộ topic contract trong bảng. MQTT QoS 1 có thể giao trùng; QoS 0 có thể mất. Ingestion còn dùng hàng đợi RAM có giới hạn 100 bản tin; khi đầy hoặc hết thời gian drain lúc shutdown, bản tin có thể bị bỏ. Không suy ra lưu đủ mọi mẫu đã đo chỉ từ việc subscribe. Trạng thái này mô tả source, không xác nhận broker/runtime/deployment đã hoạt động.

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

## Lệnh và cấu hình

Ví dụ lệnh theo contract:

```json
{"fan": "on", "buzzer_mute": true}
```

Ví dụ contract đề xuất: `fan` nhận `auto`, `on`, `off`; `buzzer_mute` là boolean. Chưa chốt lệnh có đủ cả hai trường hay partial update, thời hạn/ý nghĩa mute, ưu tiên lệnh tay so với điều khiển local, timeout và điều kiện từ chối. Tài liệu gốc có yêu cầu firmware tự đưa quạt thủ công về `auto` sau 10 phút, nhưng source firmware đã kiểm tra chưa có manual mode hoặc timeout; không được coi yêu cầu đó là implementation hay bảo đảm. Firmware hiện có hysteresis quạt theo độ ẩm (`>80%` bật, `<70%` tắt) và buzzer theo nhiệt độ `>45°C` hoặc gas raw ADC `>1500` sau warmup 60 giây; giá trị này là prototype, không phải ngưỡng đã được chứng nhận an toàn.

**Ranh giới trách nhiệm:** backend có thể xác thực session, node/grant, allowlist command, kiểu/enum/range theo contract đã được firmware phê duyệt, giới hạn tần suất, ghi audit intent, publish không-retained tới node được phép và báo chính xác mức kết quả đã biết. Backend không thể xác nhận điều kiện vật lý, cảm biến chuẩn, wiring/relay/fan suitability, cháy/khói, tác động có an toàn hay firmware đang chạy; không tự tạo ngưỡng hoặc quy tắc safety. Quyền `write` hiện cấp cho ACK alert theo code, chưa có nghĩa là đã cấp quyền điều khiển. Không tự bật quạt vì gas/khói, không tự mute cảnh báo an toàn, không bypass local interlock/fail-safe, và không coi backend/broker là vòng điều khiển an toàn. Khi mất mạng, local control phải tiếp tục; firmware có quyền từ chối/giới hạn lệnh theo policy được chủ thiết bị phê duyệt.

Lệnh không retained để tránh chạy lại sau reconnect. Publish thành công chỉ cho biết thao tác gửi tới MQTT thành công theo mức QoS; MQTT PUBACK QoS 1 cũng **không chứng minh node đã nhận, thực thi hay thiết bị đã đổi trạng thái**. Telemetry sau đó chỉ là trạng thái quan sát được, không chứng minh lệnh cụ thể gây ra thay đổi. Nếu cần vòng đời lệnh đáng tin cậy, hai phía phải chốt `command_id`, expiry, ack `accepted/rejected/applied`, correlation, dedupe/idempotency, timeout và retry; khi không có ack, trạng thái thực thi là `unknown`. Không retry tự động lệnh có tác dụng không an toàn.

Ví dụ config gốc:

```json
{"hum_on": 80, "hum_off": 70, "temp_alarm": 45, "gas_alarm": 1500, "interval_s": 10}
```

Backend chỉ có thể kiểm tra kiểu, tính đầy đủ, miền giá trị và invariant đã được owner firmware/hardware phê duyệt; `hum_off < hum_on` là invariant logic, không tự xác nhận ngưỡng phù hợp với kho, cảm biến, actuator hay an toàn. Phạm vi nhiệt độ/gas, đơn vị/hiệu chuẩn, biên inclusive/exclusive, warmup, versioning, persistence/reboot, rollback và fallback khi config sai cần firmware/hardware chốt. Không publish config sai hoặc chưa được phê duyệt. Config retained được broker phát lại cho subscriber; gửi bản **đầy đủ**, versioned và có quy tắc thay thế/rollback để tránh node dùng config cũ/không tương thích. Retained config không phải command an toàn và có thể áp dụng sau reconnect; không chứa thao tác tức thời nguy hiểm. Publish không chứng minh firmware đã xác thực, áp dụng hay lưu cấu hình; muốn xác nhận cần ack/version trong telemetry hoặc event và contract cụ thể.

### Cấu hình MQTT và chu kỳ telemetry

Yêu cầu hiện tại chốt chu kỳ telemetry 10 giây bằng **hằng số**; tài liệu triển khai cũ lại cho chỉnh ngưỡng và `interval_s` qua dashboard. Firmware hiện tại cũng dùng hằng số telemetry 10 giây và chưa xử lý config MQTT. Backend source chưa có route, publisher, schema lưu cấu hình hoặc command history; do đó các bước dưới đây là thiết kế, không phải khả năng hiện hành.

Nếu được phê duyệt, backend có thể nhận yêu cầu config, kiểm tra node/grant, validate nguyên bản đầy đủ theo schema/version và miền đã được firmware xác nhận, lưu desired config/audit, rồi publish retained. Cần tách desired config (điều định cấu hình) khỏi reported/applied config (firmware xác nhận đã áp dụng); UI phải thể hiện `pending/unknown` đến khi có xác nhận firmware. Server-side validation không chứng minh config an toàn. Chu kỳ telemetry vẫn 10 giây, `interval_s` không điều khiển chu kỳ qua MQTT/dashboard. Trước implementation, quyết định xem firmware có nhận ngưỡng từ xa hay chỉ hằng số, nguồn ưu tiên khi retained khác giá trị mặc định, schema/version tương thích, retained config cũ khi node bị reset/thu hồi, và có giữ/bỏ `interval_s` vì tương thích cũ. Không tự ý đổi payload hoặc hứa hiệu lực trước khi thống nhất.

### Các quyết định bắt buộc trước khi mở quyền command/config

- Owner firmware/hardware phê duyệt từng actuator/action, tình huống sử dụng, vùng hoạt động và điều kiện từ chối; đánh giá hazard/impact trước khi cho phép manual override hoặc mute. Nếu chưa có đánh giá, backend không cung cấp điều khiển đó.
- Xác định `write` có bao gồm command/config hay cần quyền riêng; node scope, admin behavior, audit actor và revocation semantics. Không suy ra từ quyền ACK alert.
- Chốt command schema (partial/full, enum), command ID/expiry/ack, dedupe, timeout/retry, rate limit và trạng thái UI khi mất kết nối.
- Chốt config schema/version, ngưỡng theo phần cứng và đơn vị, invariant/range, persistence, default/fallback, rollback, retained-message lifecycle và ack báo applied.
- Xác định firmware local policy/interlock có quyền tối cao và hành vi khi MQTT/server mất mạng, stale sensor hoặc reboot; không chuyển trách nhiệm safety sang backend.
- Chỉ sau khi chốt contract: triển khai broker ACL/topic, DB audit/desired-vs-reported state, REST boundary, MQTT publish/ack ingestion, firmware handler và integration tests dùng broker/DB cô lập.

## Vận hành và an toàn

- Mosquitto tắt anonymous, mỗi node có tài khoản riêng và ACL: chỉ publish `telemetry`, `status`, `event` của chính nó; chỉ subscribe `cmd`, `config` của chính nó. Backend chỉ được quyền cần thiết. Không đưa mật khẩu vào repo; dùng TLS khi đi qua mạng không tin cậy.
- Backend và node reconnect có backoff; node tiếp tục điều khiển cục bộ khi mất mạng. Giới hạn log, giám sát lỗi kết nối và lỗi ghi DB. Nếu lưu DB thất bại, không tuyên bố bản tin đã lưu; QoS 0 không bảo đảm phát lại. Cơ chế hàng đợi/gửi bù bền vững chưa chốt.
- Không dùng MQTT làm cơ chế an toàn duy nhất: MQ-2 cần làm nóng và hiệu chuẩn, ngưỡng phụ thuộc phần cứng; buzzer và logic quạt phải hoạt động tại node ngay cả khi broker/server mất kết nối.

## Đối chiếu trước tích hợp

1. Chốt payload `status`/LWT, `event`, các enum và biểu diễn lỗi cảm biến; thử với cả hai node thật và node giả. Semantics `stale` không thay thế contract LWT.
2. Chốt xung đột ngưỡng hằng số/config, miền giá trị, an toàn lệnh/mute và timeout; chu kỳ 10 giây đã là hằng số. Kiểm tra config retained sau reconnect.
3. Thử topic sai, node lạ, JSON sai, LWT, reconnect, QoS giao trùng và DB lỗi; xác nhận UI không báo lệnh đã thực thi chỉ vì publish thành công.
