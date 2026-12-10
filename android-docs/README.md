# Tài liệu tích hợp Android App (`chanh-group/android-iot`)

Tài liệu này mô tả phần **Android App (Kotlin + Jetpack Compose)** và phần bổ sung backend đã hoàn thiện bởi **Nguyễn Đào Nam Hải**, giúp team **Firmware (ESP32)** và **Backend/PM** đối chiếu contract khi tích hợp thực tế.

---

## 1. Phạm vi đã hoàn thành trong `android-iot` (nhánh `main`)

1. **Xác thực Native Bearer & Phân quyền**
   - Login/Me/Logout qua `POST /api/auth/native/login`, `GET /api/auth/me`, `POST /api/auth/native/logout`.
   - Lưu token mã hóa bằng `EncryptedSharedPreferences`; gửi `Authorization: Bearer <token>`, **không** gửi `Origin`/`Cookie`, luôn gắn `Content-Type: application/json` cho mọi mutation.
   - Hỗ trợ đổi **Server URL** ngay trên màn hình Login (`http://10.0.2.2:3000` cho Emulator, hoặc `http://<LAN_IP>:3000` khi demo qua Wi-Fi/hotspot ở bản Debug).
2. **Giám sát Kho & Realtime (`/ws/native`)**
   - `GET /api/nodes` hiển thị các kho theo quyền (`admin` thấy hết, `user` thấy các kho được grant `read`/`write`).
   - Kết nối Bun native WebSocket `GET /ws/native` ở foreground (`ON_START`), tự ngắt khi vào nền (`ON_STOP`), reconnect backoff `1s → 30s` và tự resync REST khi nối lại.
   - Hiển thị: `temperature` (°C), `humidity` (%), `gas`, `fan` (`0`/`1`), `buzzer` (`0`/`1`), `mode`, `state`, `sensorOk`, badge `freshness` (`fresh` ≤ 30s, `stale` > 30s, `unknown`, `no_telemetry`), và thời gian cập nhật giờ địa phương.
3. **Chi tiết Kho, Biểu đồ lịch sử & Mock Ping E2E**
   - Biểu đồ đường (`1 giờ` / `24 giờ` / `7 ngày`) từ `GET /api/nodes/:id/readings` kèm đường tham chiếu ngưỡng (`80%`/`70%` độ ẩm, `45°C` nhiệt độ, `1500` gas).
   - Luồng **Mock Ping E2E**: bấm **Gửi lệnh Ping** (`POST /api/nodes/:id/commands` body `{"type":"ping"}`) → polling `GET /api/nodes/:id/commands/:commandId` hiển thị tách biệt `publish_status` (Broker PUBACK) và `result` (`pending` / `pong` / `unknown` sau 30s).
4. **Cảnh báo & Push Notification (FCM)**
   - Danh sách cảnh báo (`GET /api/alerts`) lọc theo trạng thái (`open`/`ack`/`resolved`) và theo kho (`node_id`), phân trang `next_cursor`, nút **Xác nhận (ACK)** (`PATCH /api/alerts/:id/ack` cho `admin`/`write`).
   - Đăng ký FCM (`POST/DELETE /api/push/devices`) và nhận thông báo nền khi có chuyển trạng thái cảnh báo (`opened`/`acknowledged`/`resolved`), bấm thông báo mở thẳng tab Cảnh báo và resync REST.
5. **Quản trị Hệ thống (chỉ `admin`)**
   - Quản lý Kho (`POST /api/nodes`, `PATCH /api/nodes/:id`), xem danh sách tài khoản (`GET /api/users` — đã merge vào `backend-iot`), tạo tài khoản con (`POST /api/users`), cấp/thu hồi quyền `read`/`write` và khóa tài khoản.

---

## 2. Firmware (ESP32) cần biết gì để khớp với App Android & Backend?

App Android **không giao tiếp trực tiếp với ESP32**, mọi dữ liệu đi qua `Mosquitto -> backend-iot -> REST/WebSocket/FCM -> android-iot`. Dưới đây là những điểm Firmware cần bám chuẩn khi chạy node thật (`kho_A_01`, `kho_A_02`):

### 2.1. Định danh & Tài khoản MQTT của Node
- Mỗi node phải được đăng ký trước trong bảng `nodes` (qua màn hình Admin trên app hoặc API) với đúng `node_id` (ví dụ `kho_A_01`, `kho_A_02`). Backend **không tự tạo node** khi nhận tin từ `node_id` lạ.
- Username MQTT của ESP32 phải **trùng khít** `node_id` để khớp ACL của Mosquitto (`granary/%u/telemetry`, `granary/%u/mock/cmd`, `granary/%u/mock/ack`, ...).

### 2.2. Telemetry định kỳ (đang chạy chính thức)
- **Topic:** `granary/<node_id>/telemetry` (QoS `0`, không retain).
- **Chu kỳ:** cố định **10 giây/lần** (nếu > 30 giây không có bản tin hợp lệ sau SUBACK, App sẽ hiển thị badge **`Cũ >30s` (`stale`)**).
- **JSON bắt buộc** (tối đa 1024 bytes, `node_id` trong JSON phải khớp segment trên topic):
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
- **Lưu ý hiển thị & cảnh báo trên App:**
  - `humidity` hợp lệ trong `[0, 100]`, `fan` và `buzzer` là `0` hoặc `1`, `uptime >= 0`, `mode` và `state` là chuỗi không rỗng.
  - Khi `sensor_ok = false`, App hiển thị cảnh báo lỗi cảm biến trên thẻ kho và Backend tạm ngừng đánh giá mở/hồi phục cảnh báo `humidity_high`.
  - Rule cảnh báo độ ẩm hiện tại: `humidity > 80` → mở alert `open` (App hiện banner + nhận FCM nếu bật); `humidity < 70` → tự chuyển `resolved`.

### 2.3. Lệnh thử kết nối Mock Ping (tùy chọn test trên ESP32)
Nếu Firmware muốn test đường truyền lệnh 2 chiều từ App xuống ESP32 qua MQTT:
- Subscribe `granary/<node_id>/mock/cmd` (QoS `1`). Payload nhận được:
  ```json
  {"command_id":"550e8400-e29b-41d4-a716-446655440000","type":"ping"}
  ```
- Phản hồi ngay (trong vòng **< 30 giây**) lên `granary/<node_id>/mock/ack` (QoS `1`, không retain):
  ```json
  {"command_id":"550e8400-e29b-41d4-a716-446655440000","status":"pong"}
  ```
- Khi không có phần cứng thật, team có thể chạy giả lập ESP32 bằng script có sẵn tại `android-iot/tools/local-dev/mock-node.ts`.

---

## 3. Các phần App Android đang chờ Firmware & Leader chốt contract (Chặng 7)

Hiện tại trên App Android **chưa có** nút bật/tắt quạt, tắt buzzer hay chỉnh ngưỡng từ xa vì Backend và Firmware chưa chốt contract an toàn. Khi Firmware chốt xong các mục dưới đây, Backend và App sẽ bổ sung ngay:

1. **Điều khiển Actuator (`granary/<node_id>/cmd`):**
   - Cần chốt JSON payload (`{"fan": "auto|on|off", "buzzer_mute": true}`?), timeout quay về `auto`, safety interlock (cấm tự bật quạt khi có khói/gas cao), và cách Firmware ACK đã thực thi.
2. **Chỉnh ngưỡng từ xa (`granary/<node_id>/config`):**
   - Xác nhận Firmware có nhận ngưỡng động (`hum_on`, `hum_off`, `temp_alarm`, `gas_alarm`) qua retained MQTT hay giữ hằng số; cách báo ngược lại giá trị đang áp dụng (`applied config`).
3. **Trạng thái kết nối & Sự kiện (`status` / `event`) + MQ-2 Warmup:**
   - Chốt payload `granary/<node_id>/status` (LWT `online`/`offline`) và `granary/<node_id>/event`.
   - Bổ sung cách biểu diễn giai đoạn làm nóng MQ-2 (60 giây đầu) và giá trị cảm biến khi `sensor_ok = false` để Backend/App mở thêm cảnh báo `gas_high` và `temperature_high` chính xác.
