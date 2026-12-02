# 10 — Kế hoạch kiểm thử (Backend)

> Bám sát **FR5–FR8, FR13** (mục 3.1) và mốc kiểm tra (mục 10 tài liệu gốc). Mục tiêu: chứng minh
> backend đúng contract, không lệch với Swagger, và chạy được với dữ liệu giả (mock_node của Thịnh)
> trước khi có phần cứng.

## 1. Cấp độ kiểm thử

| Cấp độ | Công cụ | Phạm vi |
|---|---|---|
| Unit | `bun test` | Rule cảnh báo, cooldown, validate payload, gom dữ liệu, mô hình lỗi |
| Integration | `bun test` + test DB (PG thật hoặc container) | MQTT → DB → WS, REST + auth, command/config publish |
| E2E | mock_node + backend thật + broker thật | Luồng trọn vòng: node giả → broker → backend → DB → WS → dashboard |
| Kiểm thử hiệu năng (nhẹ) | `bun test`/script | Độ trễ node→dashboard < 2 s (mục 3.2) |

## 2. Unit test — các trường hợp bắt buộc

### 2.1 Alert engine ([05](05-alert-engine.md))

- `sensor_ok=false` ⇒ **không** sinh cảnh báo nhiệt/ẩm/khí.
- Vượt ngưỡng 2 lần trong 5 phút ⇒ **chỉ 1 alert** (cooldown).
- Đang có alert `open` ⇒ không tạo alert mới dù hết cooldown.
- Về dưới ngưỡng (đệm) ⇒ alert `resolved`, có Zalo hồi phục.
- Không resolve sớm khi còn trong đệm.

### 2.2 Validate payload MQTT ([01](01-mqtt-contract.md))

- Thiếu trường bắt buộc ⇒ bỏ qua + log `mqtt.invalid_payload`.
- Giá trị ngoài khoảng (nhiệt độ 200 °C, ẩm 120%) ⇒ bỏ qua.
- `node_id` chưa đăng ký ⇒ bỏ qua + log `mqtt.unknown_node`.
- Trường `soil_humidity` (đã bỏ) ⇒ không lỗi nhưng bị bỏ qua/ignored.

### 2.3 Node health ([05](05-alert-engine.md))

- LWT offline ⇒ `status='offline'` + alert `node_offline`.
- Thiếu telemetry > 3 chu kỳ ⇒ offline (quét 30 s).
- Node online lại ⇒ resolve `node_offline`.

### 2.4 Command/config ([07](07-command-config.md))

- `hum_on <= hum_off` ⇒ `409 CONFLICT`.
- Node offline ⇒ `409 NODE_OFFLINE`, không publish.
- Publish config đúng topic retained, payload đúng schema.

## 3. Integration test — luồng MQTT → DB → WS

- Dùng broker giả (vd **aedes** — MQTT broker chạy trong test) hoặc Mosquitto container.
- Publish telemetry hợp lệ → assert: có bản ghi `sensor_logs`, `nodes.last_seen` cập nhật,
  client WS nhận `reading`.
- Publish telemetry với `gas` cao → assert: có alert `smoke_gas` open, WS nhận `alert`.
- Publish `status=offline` (LWT) → assert alert `node_offline` + WS `node_status`.
- POST command với node online → assert `commands` có bản ghi + broker nhận `granary/<id>/cmd`.
- PUT thresholds → assert DB cập nhật + broker nhận `config` retained.

## 4. E2E với mock_node (Thịnh cung cấp)

- `tools/mock_node` publish telemetry giả (kể cả kịch bản ẩm cao và khói — mục 2 tài liệu gốc).
- Chạy `mock_node kho_A_01` → backend nhận → DB → WS → dashboard hiển thị (mốc cuối tuần 2:
  "dữ liệu giả hiện lên dashboard").
- Kịch bản demo (mục 11 tài liệu gốc) chạy được qua mock_node trước khi có node thật:
  - Ẩm cao → WARNING → quạt bật → Zalo.
  - Khói → ALARM → buzzer → Zalo.
  - Điều khiển từ xa (quạt, tắt tiếng buzzer).
  - Mất kết nối (dừng mock_node) → offline + alert.

## 5. Kiểm thử hiệu năng (nhẹ, mục 3.2)

- Đo thời gian từ lúc publish telemetry đến lúc client WS nhận `reading`: **< 2 giây** trong mạng
  LAN bình thường (mục 3.2 tài liệu gốc). Với 2 node, kỳ vọng < 200 ms.
- Kiểm tra backend không crash khi broker nghỉ/khởi động lại (tự reconnect).

## 6. Tiêu chí nghiệm thu FR (đối chiếu)

| FR | Tiêu chí | Test |
|---|---|---|
| FR5 | Nhận, validate, lưu theo `node_id` | 2.2, 3 |
| FR6 | Vượt ngưỡng → alert + Zalo (chống spam) | 2.1, 3, 4 |
| FR7 | Node mất kết nối → cảnh báo | 2.3, 3 |
| FR8 | REST: nodes, latest, history, alerts, thresholds, command | 2.4, 3, E2E |
| FR13 | Đăng nhập JWT | [06](06-auth.md) + test auth (đúng/sai token, hết hạn) |

## 7. Cấu trúc thư mục test

```
backend/tests/
├── unit/
│   ├── alertEngine.test.ts
│   ├── validateTelemetry.test.ts
│   ├── nodeHealth.test.ts
│   └── thresholds.test.ts
├── integration/
│   ├── mqttIngest.test.ts        # aedes + DB test
│   ├── restAuth.test.ts
│   └── realtime.test.ts
├── e2e/
│   └── fullFlow.test.ts          # mock_node + backend thật
└── helpers/
    ├── broker.ts                 # aedes broker giả
    ├── db.ts                     # DB test (schema riêng, truncate giữa test)
    └── wsClient.ts               # client WS nhỏ cho test
```

## 8. Chạy test

```bash
cd backend
bun run db:migrate --test        # migration cho DB test (nếu cần)
bun test                          # toàn bộ
bun test tests/unit               # chỉ unit
```
