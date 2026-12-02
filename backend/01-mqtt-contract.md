# 01 — Hợp đồng MQTT (firmware ↔ backend)

> Bám sát **mục 5** tài liệu gốc. Đây là contract đã chốt giữa Công (firmware) và Nguyên (backend);
> **không tự đổi** một phía. Muốn đổi phải báo PM (Thịnh) và cập nhật cả tài liệu này + mục 5.

## 1. Tiền tố topic

```
granary/<node_id>/<topic>
```

- `node_id` là **duy nhất**, chữ thường, dạng `kho_A_01`, `kho_A_02` (thống nhất theo mục 1, 2 —
  **không còn** `khoang_A_01`). Ký tự hợp lệ: `[a-z0-9_-]`.
- Mọi topic con đều nằm dưới `granary/`.

## 2. Bảng topic

| Topic | Hướng | QoS | Retain | Tần suất | Nội dung |
|---|---|---|---|---|---|
| `granary/<id>/telemetry` | node → server | 0 | không | 10 giây/lần (chu kỳ `interval_s`) | Số liệu cảm biến + trạng thái thiết bị |
| `granary/<id>/status` | node → server | 1 | **có** | khi kết nối / LWT | `online` / `offline` |
| `granary/<id>/event` | node → server | 1 | không | khi đổi trạng thái | `NORMAL` / `WARNING` / `ALARM`, lỗi cảm biến |
| `granary/<id>/cmd` | server → node | 1 | không | theo yêu cầu | Điều khiển quạt / tắt tiếng buzzer |
| `granary/<id>/config` | server → node | 1 | **có** | khi đổi ngưỡng | Ngưỡng + chu kỳ gửi (retained) |

> **LWT (Last Will and Testament):** node đặt will topic `granary/<id>/status` với payload `offline`
> khi kết nối. Nếu node mất mạng đột ngột, broker publish `offline` cho mọi subscriber → backend
> nhận và cập nhật trạng thái node + sinh cảnh báo `node_offline`. Khi node kết nối lại, nó publish
> `online` (retained) trước tiên.

## 3. Payload các loại bản tin

### 3.1 Telemetry (mỗi `interval_s`)

```jsonc
{
  "node_id": "kho_A_01",      // bắt buộc, trùng node đăng ký
  "temperature": 32.5,        // °C, DHT22
  "humidity": 78.2,           // %RH, DHT22
  "gas": 820,                 // giá trị ADC MQ-2 (0..4095 hoặc theo hiệu chuẩn)
  "fan": 0,                   // 0 = tắt, 1 = bật
  "buzzer": 0,                // 0 = im, 1 = kêu
  "mode": "auto",             // "auto" | "on" | "off" (chế độ quạt)
  "state": "NORMAL",          // "NORMAL" | "WARNING" | "ALARM"
  "sensor_ok": true,          // false nếu cảm biến lỗi (NaN 3 lần liên tiếp)
  "rssi": -61,                // cường độ Wi-Fi (dBm), để tham khảo
  "uptime": 3600              // giây, tham khảo (không dùng để đồng bộ giờ)
}
```

> **Không còn `soil_humidity`** (đã bỏ cảm biến độ ẩm đất/hạt — mục 1 tài liệu gốc).
> **`created_at` do server gán**, payload node không mang timestamp.

**Quy tắc validate phía backend (zod):**
- Bắt buộc: `node_id`, `temperature`, `humidity`, `gas`, `fan`, `buzzer`, `mode`, `state`, `sensor_ok`.
- `temperature ∈ [-40, 125]`, `humidity ∈ [0, 100]`, `gas ∈ [0, 65535]`.
- `fan, buzzer ∈ {0,1}`; `mode ∈ {auto,on,off}`; `state ∈ {NORMAL,WARNING,ALARM}`.
- `sensor_ok = false` ⇒ vẫn lưu log (đánh dấu) nhưng **không** đánh giá cảnh báo khí/nhiệt/ẩm
  từ bản tin đó (tránh báo nhầm do cảm biến lỗi).
- `node_id` chưa đăng ký trong `nodes` ⇒ **bỏ qua và ghi log** (mục 7.1 tài liệu gốc).
- Nếu payload sai cấu trúc ⇒ **bỏ qua + log `mqtt.invalid_payload`**; không gây crash.

### 3.2 Status (retained, QoS 1)

```jsonc
{ "node_id": "kho_A_01", "status": "online" }   // hoặc "offline" (LWT)
```

### 3.3 Event (khi đổi trạng thái)

```jsonc
{
  "node_id": "kho_A_01",
  "event": "state_change",       // "state_change" | "sensor_error" | "sensor_ok"
  "state": "WARNING",            // trạng thái mới (khi state_change)
  "value": 81.3,                 // giá trị kích hoạt (khi state_change)
  "message": "humidity above threshold"
}
```

### 3.4 Cmd (server → node, QoS 1, không retain)

```jsonc
{ "fan": "auto" }              // "auto" | "on" | "off"
{ "buzzer_mute": true }        // tắt tiếng buzzer
{ "fan": "on", "buzzer_mute": false }   // có thể kết hợp
```

- Node thực thi ngay và phản hồi bằng telemetry/event tiếp theo.
- **Chế độ thủ công tự quay về `auto` sau 10 phút** (mục 5 tài liệu gốc) — firmware lo phần này,
  backend chỉ ghi nhận lệnh và hiển thị trạng thái hiện tại.

### 3.5 Config (server → node, retained, QoS 1)

```jsonc
{
  "hum_on": 80,        // %RH — bật quạt
  "hum_off": 70,       // %RH — tắt quạt (hysteresis: hum_on > hum_off)
  "temp_alarm": 45,    // °C — ngưỡng ALARM nhiệt độ
  "gas_alarm": 1500,   // giá trị ADC — ngưỡng ALARM khói/khí
  "interval_s": 10     // chu kỳ gửi telemetry (giây)
}
```

- Đây là **bản chính lưu ở DB** (`thresholds`); mỗi lần đổi qua dashboard, server lưu DB rồi publish
  retained để node cập nhật NVS. Node khởi động sẽ nhận retained ngay khi subscribe.
- Node **chỉ đọc**, không publish config. Nếu cần giá trị mặc định lúc chưa có config, firmware
  dùng chính các giá trị trên (mục 5 tài liệu gốc).

## 4. ACL Mosquitto (bảo mật cơ bản — mục 9 tài liệu gốc)

Mỗi node một tài khoản MQTT; backend một tài khoản riêng. **Cấm anonymous.**

| Chủ thể | Được publish vào | Được subscribe |
|---|---|---|
| Tài khoản node `kho_A_01` | `granary/kho_A_01/telemetry`, `.../status`, `.../event` | `granary/kho_A_01/cmd`, `.../config` |
| Tài khoản backend | `granary/+/cmd`, `granary/+/config` | `granary/#` |

- Quy tắc đặt tên tài khoản: username = `node_<node_id>`, password cấp qua `.env`/secrets (không commit).
- Backend không cần publish `telemetry/status/event`; node không được publish `cmd/config`.
- TLS (8883) là phần nâng cao (mục 9 tài liệu gốc) — làm sau nếu còn thời gian.

## 5. Hành vi khi mất kết nối broker

- **Node:** tự reconnect Wi-Fi/MQTT với backoff, vẫn điều khiển cục bộ (FR2). Khi nối lại publish
  `online` rồi tiếp tục telemetry.
- **Backend:** `mqtt.js` tự reconnect với backoff; trong lúc mất kết nối, REST/WS vẫn phục vụ bình
  thường (chỉ mất phần ingest + publish). Sau khi nối lại, `last_seen` của node được cập nhật từ
  telemetry mới; node hết offline khi có telemetry/online mới.
- **Không bù dữ liệu cũ:** nếu node không gửi bù, dữ liệu thiếu là chấp nhận được (demo, không phải
  hệ thống SCADA). Chính sách giữ 30 ngày dữ liệu thô (xem [02-database](02-database.md)).

## 6. Mã hoá topic — ví dụ subscribe của backend

Backend subscribe một lần:
```
granary/+/telemetry
granary/+/status
granary/+/event
```
Không subscribe `cmd`/`config` (chỉ publish). Mọi xử lý đều tách `node_id` từ wildcard `+`.
