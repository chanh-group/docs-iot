# MQTT giữa node và backend

## Phạm vi và nguồn sự thật

Hệ thống dự kiến 5–10 node, trong đó demo có 2 ESP32 thật (`kho_A_01`, `kho_A_02`), dùng DHT22, MQ-2, quạt và buzzer. Mosquitto là broker; backend Bun/Elysia nhận dữ liệu và lưu PostgreSQL qua Drizzle. Backend hiện mới là khung, tài liệu này là contract và hướng triển khai, không khẳng định chức năng đã có.

Contract gốc là `granary/<node_id>/{telemetry,status,event,cmd,config}`. Thời điểm lưu do server gán khi nhận, không yêu cầu đồng bộ đồng hồ ESP32. Chỉ xử lý node đã đăng ký; node lạ bị bỏ qua và ghi log, không tự tạo node.

## Topic và chiều dữ liệu

| Topic | Chiều | QoS / retain theo kế hoạch gốc | Ý nghĩa |
|---|---|---|---|
| `granary/<node_id>/telemetry` | node → backend | 0 / không | Số đo và trạng thái định kỳ |
| `granary/<node_id>/status` | node → backend | 1 / có | Trạng thái kết nối; dùng LWT |
| `granary/<node_id>/event` | node → backend | 1 / không | Chuyển trạng thái hoặc lỗi cảm biến |
| `granary/<node_id>/cmd` | backend → node | 1 / không | Điều khiển quạt, tắt tiếng buzzer |
| `granary/<node_id>/config` | backend → node | 1 / có | Ngưỡng và chu kỳ gửi |

Backend subscribe ba topic đầu với `granary/+/telemetry`, `granary/+/status`, `granary/+/event`; không xử lý `cmd` hay `config` như dữ liệu từ node. MQTT QoS 1 có thể giao trùng; QoS 0 có thể mất. Không suy ra lưu đủ mọi mẫu đã đo chỉ từ việc subscribe.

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

`temperature` là °C, `humidity` là % độ ẩm không khí, `gas` là giá trị đo MQ-2 theo thang hiệu chuẩn của firmware, không mặc định là ppm. `fan`/`buzzer` trong ví dụ dùng 0 hoặc 1; `rssi` là dBm, `uptime` là giây. `mode` và `state` phải được hai bên thống nhất đầy đủ tập giá trị; ví dụ trên không định nghĩa toàn bộ enum. Không có `soil_humidity`.

Backend cần giới hạn kích thước payload, kiểm tra JSON, kiểu, giá trị hữu hạn và phạm vi hợp lý; đối chiếu `node_id` payload với segment topic và danh sách node đã đăng ký. Bản tin sai bị bỏ qua, ghi log có giới hạn, không ghi dữ liệu rác. **Chưa chốt** cách biểu diễn số đo khi cảm biến lỗi (`null`, giữ giá trị cũ hay cách khác): firmware và backend phải thống nhất trước khi áp dụng validation; không tự coi giá trị lỗi là số đo thật. Không ghi bí mật hoặc payload tùy ý vào log.

Dự kiến 5–10 giây/lần, ví dụ mặc định 10 giây. Thời gian nhận phản ánh lúc server nhận chứ không nhất thiết lúc đo, đặc biệt khi reconnect hoặc gửi bù; contract chưa có timestamp hay ID mẫu nên không thể suy ra thứ tự đo chính xác hoặc khử trùng đáng tin cậy.

## Status và event

Kế hoạch gốc mô tả node publish `online` khi kết nối và đặt LWT `offline`, cả hai retained. **Chưa chốt contract payload**: chưa được giả định chắc chắn là chuỗi thuần hay JSON và chưa có schema event. Cần thống nhất định dạng, trường và các trường hợp chuyển trạng thái/lỗi với firmware trước khi triển khai parser. Event có thể bị giao trùng do QoS 1; không tự tạo nhiều cảnh báo cho cùng một chuyển trạng thái.

LWT chỉ được broker phát hiện khi kết nối MQTT kết thúc bất thường hoặc timeout; không bảo đảm phát tức thì. Retained status có thể cũ khi backend khởi động lại hoặc broker/node gặp sự cố. Mất telemetry quá một khoảng cũng chỉ là dấu hiệu nghi ngờ offline; ngưỡng timeout và cách kết hợp status cần chốt, không coi status retained là bằng chứng node đang sống.

## Lệnh và cấu hình

Ví dụ lệnh theo contract:

```json
{"fan": "on", "buzzer_mute": true}
```

`fan` nhận `auto`, `on`, `off`; `buzzer_mute` là boolean. Cần chốt lệnh có bắt buộc đủ cả hai trường hay cho phép một phần, và ý nghĩa/thời hạn mute. Firmware chịu trách nhiệm tự đưa chế độ quạt thủ công về `auto` sau 10 phút; backend không được thay firmware bảo đảm timeout. Lệnh không retained để tránh tự chạy lại sau reconnect. Validate quyền, node, payload và các giới hạn an toàn trước khi publish. Không tự bật quạt chỉ vì phát hiện khói/khí; việc ghi đè thủ công và mute phải được đánh giá an toàn tại firmware.

Publish thành công chỉ cho biết thao tác gửi tới MQTT thành công theo mức QoS, **không chứng minh node đã nhận, thực thi hay thiết bị đã đổi trạng thái**. MQTT PUBACK của QoS 1 cũng không phải xác nhận thực thi. Telemetry sau đó có thể cho thấy trạng thái quan sát được nhưng không chứng minh đó là kết quả của một lệnh cụ thể; contract chưa có `command_id`/ack. Khi mất kết nối hoặc timeout, hiển thị kết quả thực thi là chưa biết; không tự đánh dấu thành công hay tự phát lại lệnh nguy hiểm.

Ví dụ config gốc:

```json
{"hum_on": 80, "hum_off": 70, "temp_alarm": 45, "gas_alarm": 1500, "interval_s": 10}
```

Kiểm tra kiểu, miền giá trị an toàn và `hum_off < hum_on`; phạm vi nhiệt độ, gas, chu kỳ và chính sách giá trị biên cần nhóm firmware chốt theo phần cứng. Không publish config sai. Retained config được broker gửi lại khi node subscribe; khi cập nhật cần gửi **đầy đủ** cấu hình hợp lệ, tránh bản retained một phần ghi đè cấu hình hoàn chỉnh. Trạng thái publish không chứng minh firmware đã áp dụng/lưu config; muốn xác nhận cần mở rộng contract.

### Điểm mâu thuẫn cần chốt: hằng số và config MQTT

Yêu cầu hiện tại nói chu kỳ 5–10 giây cấu hình bằng **hằng số**; tài liệu triển khai cũ lại cho chỉnh ngưỡng và `interval_s` qua dashboard rồi publish retained. Hai cách này không tự tương thích. Trong phạm vi hiện tại, coi chu kỳ thực tế là hằng số firmware khi build; ví dụ `interval_s: 10` chỉ mô tả contract gốc, **không hứa** thay đổi chu kỳ qua MQTT/dashboard. Cần chốt firmware có nhận các ngưỡng qua `config` hay toàn bộ là hằng số, giá trị ưu tiên khi retained config khác firmware, và có bỏ/giữ `interval_s` trong contract hay không. Không tự ý đổi contract hoặc hứa config có hiệu lực trước khi thống nhất.

## Vận hành và an toàn

- Mosquitto tắt anonymous, mỗi node có tài khoản riêng và ACL: chỉ publish `telemetry`, `status`, `event` của chính nó; chỉ subscribe `cmd`, `config` của chính nó. Backend chỉ được quyền cần thiết. Không đưa mật khẩu vào repo; dùng TLS khi đi qua mạng không tin cậy.
- Backend và node reconnect có backoff; node tiếp tục điều khiển cục bộ khi mất mạng. Giới hạn log, giám sát lỗi kết nối và lỗi ghi DB. Nếu lưu DB thất bại, không tuyên bố bản tin đã lưu; QoS 0 không bảo đảm phát lại. Cơ chế hàng đợi/gửi bù bền vững chưa chốt.
- Không dùng MQTT làm cơ chế an toàn duy nhất: MQ-2 cần làm nóng và hiệu chuẩn, ngưỡng phụ thuộc phần cứng; buzzer và logic quạt phải hoạt động tại node ngay cả khi broker/server mất kết nối.

## Đối chiếu trước tích hợp

1. Chốt payload `status`, `event`, các enum và biểu diễn lỗi cảm biến; thử với cả hai node thật và node giả.
2. Chốt xung đột hằng số/config, miền giá trị, an toàn lệnh/mute và timeout; kiểm tra config retained sau reconnect.
3. Thử topic sai, node lạ, JSON sai, LWT, reconnect, QoS giao trùng và DB lỗi; xác nhận UI không báo lệnh đã thực thi chỉ vì publish thành công.
