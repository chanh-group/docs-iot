# 05 — Bộ máy cảnh báo (Alert Engine)

> Bám sát **mục 7.1** tài liệu gốc: vượt ngưỡng → tạo `alerts` (open) → gửi Zalo; cooldown chống
> spam; tác vụ định kỳ kiểm tra; phát hiện node offline.

## 1. Các loại cảnh báo

| `type` | Điều kiện | Giá trị | Ngưỡng lấy từ |
|---|---|---|---|
| `high_humidity` | `humidity > hum_on` | `humidity` | `thresholds.hum_on` |
| `high_temp` | `temperature > temp_alarm` | `temperature` | `thresholds.temp_alarm` |
| `smoke_gas` | `gas > gas_alarm` | `gas` | `thresholds.gas_alarm` |
| `node_offline` | node mất kết nối | — | health check |
| `sensor_error` | `sensor_ok = false` | — | telemetry |

> **Không cảnh báo `high_humidity` khi `sensor_ok=false`** (tránh báo nhầm do cảm biến lỗi).

## 2. Máy trạng thái alert

```
        ┌──────────┐   vượt ngưỡng (hết cooldown)   ┌──────────┐
        │ resolved │ ─────────────────────────────▶ │   open   │
        └──────────┘                                └────┬─────┘
             ▲  ▲                                      │ PATCH /ack
             │  │                                      ▼
             │  └── về dưới ngưỡng (đệm)          ┌──────────┐
             └─────────────────────────────────── │   ack    │
                                                  └──────────┘
```

- `open` → `resolved`: khi giá trị **về dưới ngưỡng một khoảng đệm** (buffer) HOẶC (với
  `node_offline`) node online lại. Khi resolve: gửi Zalo "đã trở lại bình thường" (mục 7.1).
- `open` → `ack`: người dùng xác nhận (PATCH). Alert `ack` vẫn có thể `resolved` sau đó.
- **Không tự đóng** alert đang `open` chỉ vì hết cooldown; cooldown chỉ giới hạn **tần suất tạo
  alert mới**, không đóng alert cũ.

## 3. Cooldown chống spam (Redis)

- Khoá: `cooldown:<node_id>:<type>` — TTL **5 phút** (mục 7.1 tài liệu gốc).
- Luồng: khi gặp điều kiện vượt ngưỡng và **chưa có alert `open`** cho `(node, type)`:
  - `SET cooldown:<node>:<type> 1 EX 300 NX` → nếu thành công (chưa tồn tại) ⇒ tạo alert mới + gửi Zalo.
  - Nếu thất bại (còn cooldown) ⇒ **bỏ qua**, chỉ cập nhật `value`/log.
- Cần phân biệt: một alert `open` đang tồn tại ⇒ **không** tạo alert mới (chỉ cập nhật giá trị).
  Cooldown chỉ áp dụng khi alert trước đã `resolved`/`ack` và muốn tạo alert mới.

## 4. Đệm khi thoát ngưỡng (hysteresis cho cảnh báo)

Tránh alert "nhấp nháy" quanh ngưỡng. Đề xuất (điều chỉnh được qua env):

| Loại | Vào cảnh báo | Thoát (resolve) |
|---|---|---|
| `high_humidity` | `humidity > hum_on` | `humidity < hum_off` |
| `high_temp` | `temperature > temp_alarm` | `temperature < temp_alarm - 2` |
| `smoke_gas` | `gas > gas_alarm` | `gas < gas_alarm * 0.9` |

> `humidity` dùng luôn `hum_off` làm điểm thoát (khớp hysteresis quạt FR2). Với nhiệt độ/khí dùng
> khoảng đệm cố định (2 °C / 10%).

## 5. Phát hiện node mất kết nối (Node Health)

Nguồn thông tin:
1. **LWT**: broker publish `granary/<id>/status` = `offline` khi node mất mạng đột ngột → handler
   cập nhật `nodes.status='offline'`, tạo alert `node_offline`, broadcast `node_status`.
2. **Thiếu telemetry** (dự phòng, mục 7.1): nếu `status='online'` nhưng `last_seen` cũ hơn
   `3 * interval_s` (tức 3 chu kỳ) → coi là offline.

**Tác vụ định kỳ:** chạy mỗi **30 giây** (hoặc `interval_s` max) quét các node `online`:
```
SELECT node_id FROM nodes
WHERE status='online' AND last_seen < now() - interval '30 seconds';
```
→ với mỗi node: đặt `status='offline'`, tạo alert `node_offline` (nếu chưa có open), broadcast.

**Khi node quay lại:** nhận telemetry/`online` → cập nhật `status='online'`, `last_seen`, resolve
alert `node_offline` đang open, broadcast `node_status`.

> Mốc tiêu chí firmware (mục 6.2 tài liệu gốc): rút mạng 5 phút quạt vẫn đúng hysteresis; có mạng
> lại tự gửi telemetry; LWT báo offline khi rút nguồn. Backend chỉ cần phản ánh đúng các sự kiện đó.

## 6. Gửi Zalo (mục 7.1 — kênh cảnh báo chính)

- **Dùng Zalo Official Account (OA) Bot API** — `POST https://openapi.zalo.me/v2.0/oa/message`
  với header `access_token: <ZALO_OA_TOKEN>`.
- Payload tin nhắn text:
  ```jsonc
  {
    "recipient": { "user_id": "<ZALO_USER_ID>" },
    "message": { "text": "⚠️ Cảnh báo Kho A — Khoang 01\nĐộ ẩm 81.3% vượt ngưỡng 80%\nLúc 08:30 28/11/2026" }
  }
  ```
- **Không lưu secret trong repo**: `ZALO_OA_TOKEN`, `ZALO_USER_ID` từ env (xem [08](08-config-env.md)).
- **Rate-limit**: giới hạn **1 tin / 10 giây** (khoá Redis `zalo:rl`) — tránh spam API khi nhiều node
  cùng cảnh báo; retry tối đa 3 lần (backoff 1s/5s/15s) khi lỗi mạng.
- **Không chặn luồng chính**: gửi Zalo **async, fire-and-forget** (log kết quả); nếu Zalo lỗi, hệ
  thống vẫn lưu alert và hiển thị dashboard. `alerts` không có cột phụ thuộc Zalo — trạng thái gửi
  ghi vào log, không làm hỏng bản ghi cảnh báo.
- **Nội dung tin**:
  - Mở cảnh báo: `⚠️ Cảnh báo <tên node> — <loại>: <giá trị> <đơn vị> (ngưỡng <x>). Lúc <giờ>`.
  - Hồi phục: `✅ <tên node> đã trở lại bình thường (<loại>). Lúc <giờ>`.

## 7. Luồng xử lý telemetry (đầy đủ)

```
nhận telemetry
  → validate zod (sai ⇒ bỏ qua + log)
  → node lạ (chưa có trong nodes) ⇒ bỏ qua + log
  → insert sensor_logs
  → cập nhật nodes.status='online', last_seen=now, state (từ payload)
  → cache Redis latest:<node_id> (TTL 1 giờ)
  → nếu có alert node_offline open ⇒ resolve
  → evaluate rules (nếu sensor_ok):
      · mỗi loại vượt ngưỡng ⇒ mở alert (kiểm tra cooldown + alert open sẵn)
      · alert open + về dưới ngưỡng ⇒ resolve + Zalo hồi phục
      · đổi state ⇒ nếu mới ⇒ broadcast node_status
  → broadcast reading + alert (nếu có thay đổi)
```

## 8. Kiểm thử cốt lõi (xem thêm [10-test-plan](10-test-plan.md))

- Không sinh alert khi `sensor_ok=false`.
- Cooldown 5 phút: 2 lần vượt ngưỡng liên tiếp ⇒ chỉ 1 alert.
- Alert open không tạo alert mới dù hết cooldown.
- Resolve đúng khi về dưới ngưỡng (đệm), không resolve sớm.
- `node_offline` tạo khi LWT offline và khi thiếu telemetry 3 chu kỳ; resolve khi node online lại.
