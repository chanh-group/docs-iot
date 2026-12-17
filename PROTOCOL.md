# Contract MQTT giữa Node – Backend – Android (firmware đề xuất)

Tài liệu 02 và 03 để ngỏ tên topic, payload, lệnh, phản hồi và cảnh báo ("cần chốt với firmware").
Firmware trong `iot_node/` triển khai **contract dưới đây** (bản 1.1.0: 2 cảm biến DHT22 trong kho + ngoài trời, quạt tự động hút xả). Backend và Android cần dùng đúng các giá trị này (hoặc thống nhất sửa cả ba phía).

## 1. Quy ước chung

- Giao thức: **MQTT 3.1.1, QoS 0, không TLS** (mạng nội bộ), broker xác thực bằng username/password riêng cho từng node.
- Payload: JSON UTF-8, một object cho mỗi bản tin.
- `<nodeId>` trùng với `NODE_ID` nạp vào firmware, chỉ gồm `[a-z0-9-]`.
- **Không giả định đồng hồ node chính xác**: node không có NTP/giờ thực. Trường `uptimeMs` là thời gian hoạt động (ms) kể từ lúc khởi động, chỉ có ý nghĩa tương đối trong cùng một lần boot. Backend là nơi ghi `received_at` (thời điểm backend nhận/lưu bản tin) và dùng đó làm thời điểm chính thức.
- QoS 0 và **không retry, không hàng đợi offline**: mất kết nối thì telemetry/cảnh báo/phản hồi có thể mất (đúng thiết kế trong README). Riêng `sensor_fault`/`sensor_recovered` là trạng thái nên được gửi ngay khi kết nối lại (xem mục 3).

### Danh sách topic

| Topic | Ai publish | Ai subscribe | Retain | Ghi chú |
|---|---|---|---|---|
| `iot/nodes/<nodeId>/telemetry` | Node | Backend | Không | App **không** subscribe trực tiếp; app đọc qua HTTP sau khi backend lưu |
| `iot/nodes/<nodeId>/alerts` | Node | App (có quyền), Backend | Không | Cảnh báo realtime: vượt ngưỡng + lỗi/hồi phục cảm biến |
| `iot/nodes/<nodeId>/commands` | App (có quyền) hoặc Backend | Node, Backend | Không | Backend subscribe để ghi nhận sự kiện lệnh; backend cũng được publish lệnh (ví dụ khi app gọi HTTP thay vì MQTT trực tiếp) |
| `iot/nodes/<nodeId>/config` | Backend | Node | Có (`retain=true`) | Cấu hình chu kỳ gửi; retained để node offline nhận được khi kết nối lại |
| `iot/nodes/<nodeId>/responses` | Node | App (có quyền), Backend | Không | Phản hồi lệnh (`commandAck`), phản hồi cấu hình (`configAck`) |
| `iot/nodes/<nodeId>/presence` | Node (+ LWT của broker) | App (có quyền), Backend | Có (`retain=true`) | Online/offline, kèm `intervalSec`, `fanMode` khi online |

### ACL broker mẫu (Mosquitto)

Xem `broker/mosquitto.acl.example`. Nguyên tắc: node chỉ ghi topic của mình và chỉ đọc `commands`/`config` của mình; app chỉ đọc `alerts`/`responses`/`presence` và ghi `commands` của node được cấp quyền; backend đọc toàn bộ topic node và được ghi `config` **và `commands`** (để backend có thể đổi chế độ quạt/điều khiển node, ví dụ qua HTTP). Khi admin gán/thu hồi quyền trong DB, ACL broker phải được cập nhật tương ứng (và ngắt phiên đang kết nối nếu cần). Backend là dịch vụ tin cậy nên được publish `commands` cho mọi node; nếu không muốn cho phép, xóa dòng `topic write iot/nodes/+/commands` của user `backend`.

## 2. Telemetry — node → backend

Topic: `iot/nodes/<nodeId>/telemetry`

```json
{
  "nodeId": "node-01",
  "seq": 42,
  "uptimeMs": 123456,
  "temperatureC": 27.4,
  "humidityPct": 61.2,
  "indoorAbsoluteHumidityGm3": 16.07,
  "outdoorTemperatureC": 31.0,
  "outdoorHumidityPct": 85.0,
  "outdoorAbsoluteHumidityGm3": 27.15,
  "fanOn": false,
  "fanMode": "auto",
  "fanStatus": "idle",
  "ledOn": true,
  "buzzerOn": false,
  "alertActive": false,
  "intervalSec": 10
}
```

| Trường | Kiểu | Ý nghĩa |
|---|---|---|
| `nodeId` | string | Trùng topic; backend phải đối chiếu và từ chối nếu lệch/không đăng ký |
| `seq` | integer | Số thứ tự bản tin telemetry trong một lần boot (bắt đầu từ 1) |
| `uptimeMs` | integer (uint64) | Thời gian hoạt động kể từ lúc boot, **không phải giờ thực** |
| `temperatureC` | number | Nhiệt độ **trong kho** (°C), làm tròn 0.1 |
| `humidityPct` | number | Độ ẩm tương đối **trong kho** (%), làm tròn 0.1 |
| `indoorAbsoluteHumidityGm3` | number | Độ ẩm tuyệt đối trong kho (g/m³), làm tròn 0.01 |
| `outdoorTemperatureC` | number | Nhiệt độ **ngoài trời** (°C) — chỉ có khi cảm biến ngoài trời hợp lệ |
| `outdoorHumidityPct` | number | Độ ẩm tương đối **ngoài trời** (%) — chỉ có khi cảm biến ngoài trời hợp lệ |
| `outdoorAbsoluteHumidityGm3` | number | Độ ẩm tuyệt đối ngoài trời (g/m³) — chỉ có khi cảm biến ngoài trời hợp lệ |
| `fanOn` | boolean | Trạng thái quạt thực tế (GPIO) |
| `fanMode` | string | `auto` (tự động theo ngưỡng) hoặc `manual` (điều khiển tay từ app) |
| `fanStatus` | string | Lý do/trạng thái điều khiển quạt, xem bảng ở mục 4 |
| `ledOn` / `buzzerOn` | boolean | Trạng thái LED / buzzer |
| `alertActive` | boolean | Có cảnh báo vượt ngưỡng nhiệt độ/độ ẩm đang active hay không |
| `intervalSec` | integer | Chu kỳ gửi node **đang thực sự áp dụng** (5–30) |

Quy tắc phía firmware:

- Chu kỳ mặc định **10 giây**; nhận cấu hình 5–30 giây; lưu vào NVS (Preferences) nên giữ nguyên sau khi reboot.
- Node không bao giờ gửi `NaN`/`null`.
- Cảm biến **trong kho** lỗi (đã xác nhận): node **ngừng gửi telemetry** cho tới khi cảm biến hồi phục và gửi `sensor_fault` với `sensor: "dht22_in"`.
- Cảm biến **ngoài trời** lỗi (đã xác nhận): telemetry vẫn gửi dữ liệu trong kho nhưng **bỏ các trường `outdoor*`**, gửi `sensor_fault` với `sensor: "dht22_out"`; quạt ở chế độ auto chuyển sang `fanStatus: "blocked_sensor_fault"` và tắt.
- Một lần đọc DHT22 lỗi đơn lẻ (chưa đủ 2 lần xác nhận) thì node giữ giá trị hợp lệ gần nhất cho cảm biến đó.
- Ngay sau khi kết nối MQTT lại, node gửi telemetry ở lần đọc hợp lệ kế tiếp (không gửi bù các mẫu đã lỡ).

## 3. Cảnh báo — node → app + backend

Topic: `iot/nodes/<nodeId>/alerts`

### 3.1. Vượt ngưỡng nhiệt độ/độ ẩm (trong kho)

```json
{
  "nodeId": "node-01",
  "alertId": "node-01-3fa9c1d2-7",
  "type": "temp_high",
  "severity": "warning",
  "metric": "temperatureC",
  "value": 35.4,
  "threshold": 35.0,
  "uptimeMs": 456789
}
```

| Trường | Kiểu | Ý nghĩa |
|---|---|---|
| `alertId` | string | Duy nhất theo node + lần boot + số thứ tự cảnh báo, dùng để chống trùng ở backend/app |
| `type` | string | `temp_high`, `humidity_high`, `sensor_fault`, `sensor_recovered` |
| `severity` | string | `warning` (vượt ngưỡng), `error` (cảm biến lỗi), `info` (cảm biến hồi phục) |
| `metric` / `value` / `threshold` | string / number / number | Chỉ có ở `temp_high`, `humidity_high` |
| `sensor` / `error` | string / string | Chỉ có ở `sensor_fault` (và `sensor` ở `sensor_recovered`) |
| `uptimeMs` | integer | Thời gian hoạt động của node, không phải giờ thực |

Quy tắc cảnh báo vượt ngưỡng:

- Ngưỡng mặc định (sửa trong `config.h`): nhiệt độ bật khi **≥ 35.0 °C**, tắt khi **≤ 34.0 °C**; độ ẩm bật khi **≥ 75.0 %**, tắt khi **≤ 72.0 %** (trễ chống nhấp nháy).
- Chỉ publish khi **chuyển từ bình thường sang vượt ngưỡng** (không lặp lại mỗi chu kỳ, không gửi sự kiện "đã hết cảnh báo").
- `buzzerOn` bật khi có ít nhất một cảnh báo vượt ngưỡng đang active, tắt khi tất cả trở lại bình thường.
- Cảnh báo vượt ngưỡng phát hiện lúc node **đang offline bị mất** (không retry, không gửi bù khi online lại) — chấp nhận theo thiết kế. Nếu cần hạn chế, backend/app có thể đối chiếu `alertActive` trong telemetry.

### 3.2. Lỗi / hồi phục cảm biến (`sensor_fault` / `sensor_recovered`)

Cùng topic `alerts` (backend đã subscribe sẵn, không cần thêm topic/ACL). Có **2 cảm biến độc lập**: `dht22_in` (trong kho, GPIO 18) và `dht22_out` (ngoài trời, GPIO 19).

```json
{
  "nodeId": "node-01",
  "alertId": "node-01-3fa9c1d2-8",
  "type": "sensor_fault",
  "severity": "error",
  "sensor": "dht22_in",
  "error": "read_failed",
  "uptimeMs": 456789
}
```

```json
{
  "nodeId": "node-01",
  "alertId": "node-01-3fa9c1d2-9",
  "type": "sensor_recovered",
  "severity": "info",
  "sensor": "dht22_in",
  "uptimeMs": 463000
}
```

Quy tắc phía firmware (cấu hình trong `config.h`):

- Lỗi được tính riêng cho từng cảm biến khi `readTemperature()`/`readHumidity()` trả `NaN` → `error: "read_failed"`, hoặc giá trị nằm ngoài dải DHT22 (−40..80 °C; 0..100 %) → `error: "out_of_range"`.
- Xác nhận lỗi sau **2 lần đọc lỗi liên tiếp** (`SENSOR_FAIL_THRESHOLD`, chu kỳ đọc 2,5 s) để tránh báo nhầm do nhiễu một lần; khi đó node gửi **một** bản tin `sensor_fault` cho cảm biến đó.
  - `dht22_in` lỗi: dừng gửi telemetry, hủy trạng thái cảnh báo vượt ngưỡng đang treo, tắt buzzer (nếu đang kêu), đặt cảm biến trong kho không hợp lệ.
  - `dht22_out` lỗi: telemetry trong kho vẫn tiếp tục (không có trường `outdoor*`), cảnh báo vượt ngưỡng/buzzer trong kho không bị ảnh hưởng.
- Cảm biến hồi phục sau **2 lần đọc hợp lệ liên tiếp** (`SENSOR_RECOVER_THRESHOLD`): node gửi `sensor_recovered` (chỉ khi lỗi trước đó đã được báo thành công) và dùng lại dữ liệu cảm biến; nếu nhiệt độ/độ ẩm vẫn vượt ngưỡng thì `temp_high`/`humidity_high` được phát lại với `alertId` mới.
- Nếu lỗi xảy ra khi MQTT offline, trạng thái lỗi được giữ và `sensor_fault` được gửi **ngay sau khi kết nối lại** (trạng thái đang tồn tại, không phải retry sự kiện cũ). Nếu cảm biến hồi phục khi offline trong lúc lỗi đã từng được báo, `sensor_recovered` cũng được gửi khi kết nối lại.
- Không gửi trùng `sensor_fault` khi reconnect nếu lỗi hiện tại đã được gửi thành công trước đó.
- App/backend cần xử lý thêm 2 `type` này trên topic `alerts`; nếu backend chỉ lưu cảnh báo vượt ngưỡng, vẫn nên ghi nhận `sensor_fault`/`sensor_recovered` để biết khoảng thời gian node không có dữ liệu cảm biến.
- App và backend nhận độc lập từ broker; app có thể hiển thị trước khi backend lưu (ngoại lệ đã nêu ở tài liệu 03, cần nhóm chốt khi làm backend).

## 4. Điều khiển quạt (auto / manual)

Quạt (GPIO 26 qua 2N2222) là **quạt hút xả**: đẩy khí nóng/ẩm trong kho ra ngoài, khí bù vào qua khe gió phía đối diện. Không đảo chiều bằng phần mềm (chiều gió cố định theo cách gắn quạt).

### 4.1. Chế độ auto (mặc định sau mỗi lần boot)

Node tính **độ ẩm tuyệt đối** từ nhiệt độ và RH của từng cảm biến:

```
e  = (RH / 100) * 6.112 * exp(17.62 * T / (243.12 + T))   // hPa
AH = 216.7 * e / (T + 273.15)                             // g/m3
```

Thứ tự quyết định (cấu hình trong `config.h`):

1. **Fail-safe:** thiếu dữ liệu hoặc bất kỳ cảm biến nào đang lỗi (`dht22_in` hoặc `dht22_out` không hợp lệ) → **tắt quạt**, `fanStatus = "blocked_sensor_fault"`.
2. **Hút ẩm (ưu tiên cao hơn làm mát):**
   - Bắt đầu: `humidityPct >= 75` **và** `AH_out <= AH_in - 1.0 g/m3` → bật quạt, `fanStatus = "on_humidity"`.
   - Đang hút ẩm: duy trì khi `humidityPct > 72` **và** `AH_out <= AH_in - 0.3 g/m3`.
   - Nếu trong kho đang cần hút ẩm (≥ 75% khi chưa chạy, hoặc > 72% khi đang hút ẩm) nhưng ngoài trời **không đủ khô hơn** → tắt quạt, `fanStatus = "blocked_outdoor_humid"`. **Không** chạy quạt làm mát trong trường hợp này kể cả khi ngoài trời mát hơn, vì sẽ đưa ẩm vào kho.
3. **Làm mát (khi độ ẩm không còn là vấn đề):**
   - Bắt đầu: `temperatureC >= 35` **và** `T_out <= T_in - 1.0 °C` → bật quạt, `fanStatus = "on_temperature"`.
   - Đang làm mát: duy trì khi `temperatureC > 34` **và** `T_out <= T_in - 0.3 °C`.
   - Nếu nhiệt độ trong kho cần làm mát nhưng ngoài trời không mát hơn → tắt quạt, `fanStatus = "blocked_outdoor_warm"`.
4. Nếu không có nhu cầu nào ở trên → tắt quạt, `fanStatus = "idle"`.

Bảng giá trị `fanStatus`:

| `fanStatus` | `fanMode` | `fanOn` | Ý nghĩa |
|---|---|---|---|
| `idle` | `auto` | false | Không cần thông gió |
| `on_humidity` | `auto` | true | Đang hút ẩm (ngoài trời khô hơn tuyệt đối) |
| `on_temperature` | `auto` | true | Đang làm mát (ngoài trời mát hơn) |
| `blocked_outdoor_humid` | `auto` | false | Trong kho cần hút ẩm nhưng ngoài trời ẩm hơn/không đủ khô hơn |
| `blocked_outdoor_warm` | `auto` | false | Trong kho nóng nhưng ngoài trời không mát hơn |
| `blocked_sensor_fault` | `auto` | false | Thiếu/lỗi cảm biến trong kho hoặc ngoài trời → fail-safe tắt quạt |
| `on_manual` | `manual` | true | Đang bật bằng tay từ app |
| `off_manual` | `manual` | false | Đang tắt bằng tay từ app |

- `fanMode` mặc định là `auto` sau mỗi lần reboot (không lưu vào NVS); app có thể xem `fanStatus` trong telemetry để biết lý do quạt chạy/tắt hoặc bị chặn.
- Khi ở `manual`, lỗi cảm biến **không** tự tắt quạt; app/người dùng tự quyết định.
- Ngưỡng quạt (`FAN_*` trong `config.h`) đang trùng số với ngưỡng cảnh báo (`75/72`, `35/34`) nhưng tách riêng để có thể chỉnh độc lập.

### 4.2. Chế độ manual (từ app hoặc backend)

- `setFanMode` với `"mode":"manual"` **bắt buộc kèm `"on": true|false`** trong cùng bản tin: node chuyển `fanMode` sang `manual` và đặt quạt theo `on` (`on_manual` / `off_manual`).
- `setFan {"on": true|false}` là lối tắt tương đương `setFanMode manual + on`.
- `setFanMode {"mode":"auto"}` quay lại tự động (node đánh giá lại ngay và cập nhật `fanOn`/`fanStatus`). Nếu có gửi kèm `on` khi `mode:"auto"` thì bị bỏ qua.
- `fanMode` không lưu vào NVS: sau mỗi lần reboot node trở về `auto`.

## 5. Lệnh điều khiển — app hoặc backend → node

Topic: `iot/nodes/<nodeId>/commands`, QoS 0, không retain. Cả app (publish trực tiếp qua MQTT, trong phạm vi node được cấp quyền) và backend (ví dụ khi app gọi HTTP để điều khiển) đều publish lệnh lên topic này với cùng contract. Firmware không phân biệt nguồn gửi; broker ACL là ranh giới kiểm soát quyền.

### Request

```json
{ "cmd": "setFanMode", "requestId": "1c7d...", "mode": "auto" }
{ "cmd": "setFanMode", "requestId": "2f8e...", "mode": "manual", "on": true }
{ "cmd": "setFan",     "requestId": "8b1f0c2e-...", "on": true }
{ "cmd": "setLed",     "requestId": "6d2a...", "on": false }
{ "cmd": "ping",       "requestId": "a91c..." }
```

| Trường | Kiểu | Bắt buộc | Ghi chú |
|---|---|---|---|
| `cmd` | string | Có | `setFanMode`, `setFan`, `setLed`, `ping` |
| `requestId` | string | Có | 1–64 ký tự, do bên gửi sinh (UUID) để ghép phản hồi |
| `mode` | string | Với `setFanMode` | `auto` hoặc `manual` |
| `on` | boolean | Với `setFanMode` khi `mode=manual`, `setFan`, `setLed` | Đúng kiểu boolean (không nhận `1`/`"true"`). `setFan` là lối tắt của `setFanMode manual + on` |

### Phản hồi — node → app + backend

Topic: `iot/nodes/<nodeId>/responses`

```json
{
  "nodeId": "node-01",
  "type": "commandAck",
  "requestId": "1c7d...",
  "cmd": "setFanMode",
  "ok": true,
  "state": {
    "fanOn": true,
    "fanMode": "auto",
    "fanStatus": "on_humidity",
    "ledOn": false,
    "buzzerOn": false,
    "intervalSec": 10
  },
  "uptimeMs": 789012
}
```

Khi lỗi:

```json
{
  "nodeId": "node-01",
  "type": "commandAck",
  "requestId": "8b1f0c2e-...",
  "cmd": "setFanMode",
  "ok": false,
  "error": "invalid_mode",
  "uptimeMs": 789012
}
```

- Node **không** mặc định lệnh đã thực thi thành công: chỉ trả `ok: true` sau khi đã đổi trạng thái/báo lỗi phù hợp. App nên hiển thị trạng thái theo `commandAck`/telemetry chứ không chỉ theo thao tác gửi.
- `requestId` thiếu/sai kiểu thì phản hồi có `"requestId": null` (app không ghép được, chỉ log).
- Không có phản hồi nếu node offline hoặc mất bản tin (QoS 0, không retry). App/backend nên có timeout khi chờ.
- **Backend biết chế độ quạt hiện tại qua 3 nguồn:** `fanMode`/`fanStatus` trong `telemetry`, `state.fanMode`/`state.fanStatus` trong `commandAck` (ngay sau lệnh), và `fanMode` trong `presence` khi node online. Backend cũng tự nhận được bản tin `commands` do chính backend publish (vì đã subscribe `commands`) để ghi lịch sử sự kiện lệnh.
- Khi backend đổi chế độ quạt, dùng `setFanMode` với `requestId` riêng và theo dõi `responses` để lấy `commandAck` xác nhận; không coi việc đã publish là node đã áp dụng.

Mã lỗi: `invalid_json`, `payload_too_large`, `invalid_payload`, `missing_request_id`, `invalid_request_id`, `missing_cmd`, `invalid_cmd`, `missing_on`, `invalid_on`, `missing_mode`, `invalid_mode`, `unsupported_command`.

## 6. Cấu hình chu kỳ gửi — backend → node

Topic: `iot/nodes/<nodeId>/config`, **retained = true**.

```json
{ "requestId": "cfg-2026-01-01-001", "intervalSec": 15 }
```

- `requestId`: chuỗi 1–64 ký tự, backend sinh.
- `intervalSec`: **số nguyên** trong khoảng **5..30** (5 và 30 hợp lệ; 4, 31, 10.5, chuỗi đều bị từ chối).

### Phản hồi cấu hình — node → app + backend

Topic: `iot/nodes/<nodeId>/responses`

```json
{
  "nodeId": "node-01",
  "type": "configAck",
  "requestId": "cfg-2026-01-01-001",
  "ok": true,
  "intervalSec": 15,
  "uptimeMs": 901234
}
```

Lỗi (ví dụ 31 giây):

```json
{
  "nodeId": "node-01",
  "type": "configAck",
  "requestId": "cfg-...",
  "ok": false,
  "error": "interval_out_of_range",
  "intervalSec": 10,
  "uptimeMs": 901234
}
```

Mã lỗi: `invalid_json`, `payload_too_large`, `invalid_payload`, `missing_request_id`, `invalid_request_id`, `invalid_interval`, `interval_out_of_range`.

Quy tắc & cách triển khai phía backend/app:

- `configAck ok:true` + `intervalSec` mới + `presence`/`telemetry` mang `intervalSec` là **bằng chứng node đã áp dụng**. Backend nên phân biệt "đã lưu cấu hình", "đã gửi", "node đã áp dụng".
- Khi nhận cấu hình hợp lệ, node áp dụng ngay, lưu NVS, tính lại chu kỳ từ thời điểm áp dụng nếu giá trị thay đổi và trả `configAck`. Nếu giá trị không đổi (ví dụ retained gửi lại sau reconnect), node vẫn ack nhưng không ghi NVS, không làm lệch lịch gửi telemetry.
- Node offline: backend publish retained lên `config` để khi node kết nối lại và subscribe sẽ nhận ngay bản cấu hình mới nhất. Nếu backend không dùng retained, backend phải gửi lại khi thấy `presence online`. Do retained, node có thể nhận lại cùng một `requestId` sau mỗi lần reconnect — backend/app cần dedupe theo `requestId`.
- Muốn xóa cấu hình retained: backend publish payload rỗng với `retain=true` (node bỏ qua payload rỗng, giữ chu kỳ đang lưu trong NVS).

## 7. Presence — node → app + backend

Topic: `iot/nodes/<nodeId>/presence`, retained = true.

Online (node publish sau khi kết nối + subscribe xong):

```json
{
  "nodeId": "node-01",
  "type": "presence",
  "online": true,
  "intervalSec": 10,
  "fanMode": "auto",
  "ip": "192.168.1.57",
  "firmware": "1.1.0",
  "uptimeMs": 15000
}
```

Offline (Last Will & Testament broker publish khi node mất kết nối đột ngột):

```json
{ "nodeId": "node-01", "type": "presence", "online": false, "reason": "lwt", "uptimeMs": 0 }
```

Lưu ý: LWT không phải là tín hiệu tức thời — broker chỉ công bố sau khi hết keepalive (firmware đặt 15 giây). Ví dụ trên để `uptimeMs: 0`; thực tế firmware gửi giá trị uptime tại thời điểm đăng ký LWT nên trường này không đáng tin trong LWT — chỉ nên dùng `nodeId`, `online`, `reason`.

## 8. Tóm tắt giới hạn đã biết

- Mất Wi-Fi/MQTT: telemetry, cảnh báo vượt ngưỡng, phản hồi lệnh trong khoảng thời gian đó bị mất; node không lưu hàng đợi. Riêng trạng thái lỗi cảm biến (`sensor_fault`) được gửi khi kết nối lại vì là trạng thái đang tồn tại.
- App không nhận được cảnh báo khi chưa subscribe/đang offline; node không biết app có nhận hay không.
- `fanStatus` (kể cả `blocked_outdoor_humid`) chỉ được cập nhật trong telemetry/commandAck, chưa phải một bản tin cảnh báo realtime riêng; app đọc qua HTTP theo kiến trúc hiện tại.
- Quạt auto phụ thuộc cảm biến DHT22 (±2–5% RH, ±0.5 °C) nên đã có margin (`1.0` / `0.3 g/m3`, `1.0` / `0.3 °C`) và trễ ngưỡng; cảm biến ngoài trời nên đặt nơi thoáng, tránh nắng trực tiếp/mưa hắt.
- Nếu ngoài trời ẩm hơn tuyệt đối so với trong kho, quạt bị chặn (`blocked_outdoor_humid`); firmware không có máy hút ẩm/điều hòa để xử lý trường hợp này.
- Khi một cảm biến lỗi, chế độ auto tắt quạt (`blocked_sensor_fault`); chế độ manual vẫn cho app điều khiển quạt.
- Retained `config`/`presence` nằm ở broker, có thể còn dữ liệu cũ nếu backend/node chưa cập nhật.
- Firmware không có đồng hồ thực, không ký/xác thực payload ở tầng ứng dụng; tin cậy dựa vào xác thực + ACL của broker và backend kiểm tra lại `nodeId`/schema.
