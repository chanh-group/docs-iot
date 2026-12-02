# 07 — Gửi lệnh điều khiển và ngưỡng xuống node

> Bám sát **FR8** (REST: ngưỡng, lệnh điều khiển) và **FR11** (dashboard điều khiển quạt, tắt
> tiếng buzzer) + **mục 7.1** tài liệu gốc ("Command/config: lưu lệnh vào commands, publish xuống node").

## 1. Luồng gửi lệnh (command)

```
Dashboard → POST /api/nodes/:id/command {fan, buzzer_mute}
   → auth (JWT) + validate
   → kiểm tra node tồn tại
   → insert commands (status='queued', issued_by=user)
   → publish granary/<id>/cmd (QoS 1)  [topic "cmd", không retain]
   → update commands.status='published'
   → node thực thi → phản hồi qua telemetry/event → WS broadcast node_status
```

### 1.1 Payload

```jsonc
{ "fan": "auto" }               // auto | on | off
{ "buzzer_mute": true }         // boolean
{ "fan": "on", "buzzer_mute": false }   // kết hợp
```

### 1.2 Quy tắc

- **Node offline** (`nodes.status='offline'`) ⇒ trả `409 NODE_OFFLINE`, không publish (lệnh giữ
  `queued` hoặc bị huỷ — chọn giữ `queued` để FE có thể retry khi node online).
- **Chế độ thủ công tự quay về `auto` sau 10 phút** do **firmware** lo (mục 5 tài liệu gốc).
  Backend không cần hẹn giờ; chỉ hiển thị `mode` hiện tại từ telemetry.
- `fan` và `buzzer_mute` tuỳ chọn; payload rỗng `{}` ⇒ `400 VALIDATION_ERROR`.
- Mỗi lệnh một bản ghi `commands` (nhật ký, phục vụ kiểm tra + demo).

## 2. Luồng cập nhật ngưỡng (config)

```
Dashboard → PUT /api/nodes/:id/thresholds {hum_on, hum_off, temp_alarm, gas_alarm, interval_s}
   → auth + validate (hum_on > hum_off, ...)
   → upsert thresholds (updated_at, updated_by)
   → publish granary/<id>/config (retained, QoS 1)
   → node nhận retained khi subscribe → lưu NVS
   → trả bản đã lưu
```

- **`config` là retained**: node kết nối lại sẽ nhận lại ngay khi subscribe, không cần gửi lại.
- Giá trị hợp lệ: `hum_on > hum_off`, `temp_alarm > 0`, `gas_alarm > 0`, `interval_s ∈ [2, 3600]`.
  Vi phạm ⇒ `409 CONFLICT` (kèm message rõ, để FE hiển thị — ví dụ "hum_on phải lớn hơn hum_off").
- **Bản chính ở DB**; node chỉ giữ bản sao để chạy cục bộ (nguyên tắc "server là nguồn sự thật").

## 3. Các bước không quên (idempotency & an toàn)

- **Idempotency lệnh**: nếu publish thất bại (broker lỗi), lệnh giữ `queued`; tác vụ retry nhỏ có
  thể publish lại — lệnh chỉ "thực thi 1 lần" ở phía node, backend không tự phát trùng.
- **Không điều khiển được khi node offline** — là trạng thái hợp lệ; FE hiển thị "node offline,
  không thể điều khiển".
- **Không có quyền điều khiển cục bộ từ server**: server chỉ gửi lệnh; node quyết định áp dụng
  (và luôn có thể bỏ qua nếu lệnh xung đột trạng thái an toàn — ví dụ không tắt quạt khi đang
  trong điều kiện ẩm cao, do firmware giữ quyền ưu tiên theo hysteresis).

## 4. Giao tiếp với Hải (FE) — trang Điều khiển

- FE gửi `POST /api/nodes/:id/command` khi người dùng bấm Auto/Bật/Tắt hoặc tắt tiếng buzzer.
- FE hiển thị `mode`, `fan`, `buzzer` từ sự kiện WS `reading`/`node_status` (real-time).
- Sau khi gửi lệnh thành công, FE có thể tối ưu UI ngay (optimistic) nhưng phải đồng bộ lại khi
  có `reading` mới từ server (nguồn sự thật).
