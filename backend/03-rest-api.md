# 03 — REST API (ElysiaJS)

> Bám sát **mục 7.3** tài liệu gốc. Elysia + `@elysiajs/swagger` sinh OpenAPI tự động từ schema
> route (TypeBox `t`) → **Swagger là tài liệu chuẩn Hải bám theo**, không lệch với code.

## 1. Quy ước chung

- **Base URL:** `/api`. Mọi phản hồi là JSON, tiếng Anh ở field (giữ nguyên tên trường DB).
- **Auth:** trừ `/api/auth/login` và `/api/health`, các endpoint cần `Authorization: Bearer <jwt>`.
  Xem [06-auth](06-auth.md).
- **Lỗi thống nhất** (mục 7.3 tài liệu gốc):

```jsonc
{ "error": { "code": "NODE_NOT_FOUND", "message": "Node không tồn tại", "details": {} } }
```

  | `code` | HTTP | Ý nghĩa |
  |---|---|---|
  | `VALIDATION_ERROR` | 400 | Payload/sai tham số (Elysia tự trả khi vi phạm schema) |
  | `UNAUTHORIZED` | 401 | Thiếu/sai JWT |
  | `FORBIDDEN` | 403 | Đủ quyền (role) |
  | `NOT_FOUND` | 404 | Tài nguyên không tồn tại |
  | `CONFLICT` | 409 | Xung đột (vd ngưỡng `hum_on <= hum_off`) |
  | `NODE_OFFLINE` | 409 | Node offline, lệnh không gửi được |
  | `RATE_LIMITED` | 429 | Vượt giới hạn (cooldown Zalo / login) |
  | `INTERNAL_ERROR` | 500 | Lỗi không lường trước |

  Elysia lifecycle `onError` map `AppError` → JSON trên. Xem [09-deploy](09-deploy.md) mục 1–2.

- **Phân trang:** query `page` (≥1, mặc định 1) và `limit` (1..200, mặc định 50). Trả
  `{ items, total, page, limit, total_pages }`.
- **Định dạng thời gian:** ISO 8601 UTC (`2026-11-28T08:30:00.000Z`). Query `from`/`to` nhận ISO
  hoặc epoch ms.
- **Swagger:** `GET /swagger` (UI), `GET /swagger/json` (OpenAPI 3.x).

## 2. Danh sách endpoint

| Method | Endpoint | Auth | Mô tả | Tài liệu |
|---|---|---|---|---|
| POST | `/api/auth/login` | — | Đăng nhập, trả JWT + user | [06](06-auth.md) |
| GET | `/api/health` | — | Kiểm tra sống (healthcheck Docker) | [09](09-deploy.md) |
| GET | `/api/nodes` | ✓ | Danh sách node + trạng thái + số liệu mới nhất | 3.2 |
| GET | `/api/nodes/:id/latest` | ✓ | Số liệu mới nhất của node | 3.3 |
| GET | `/api/nodes/:id/readings` | ✓ | Lịch sử (lọc/gom theo khoảng) | 3.4 |
| GET | `/api/alerts` | ✓ | Danh sách cảnh báo (lọc node/type/status) | 3.5 |
| PATCH | `/api/alerts/:id/ack` | ✓ | Xác nhận cảnh báo | 3.6 |
| GET | `/api/nodes/:id/thresholds` | ✓ | Xem ngưỡng | 3.7 |
| PUT | `/api/nodes/:id/thresholds` | ✓ | Sửa ngưỡng + publish config retained | 3.7 |
| POST | `/api/nodes/:id/command` | ✓ | Gửi lệnh `{fan, buzzer_mute}` | [07](07-command-config.md) |
| WS | `/ws` | ✓ (query `?token=`) | Realtime (reading/node_status/alert) | [04](04-realtime.md) |

## 3. Chi tiết endpoint

### 3.1 GET `/api/auth/login`

Request:
```jsonc
{ "username": "admin", "password": "..." }
```
Response `200`:
```jsonc
{
  "token": "eyJ...",
  "expires_in": 86400,          // giây
  "user": { "id": 1, "username": "admin", "role": "admin" }
}
```
Lỗi: `401 UNAUTHORIZED` nếu sai tài khoản/mật khẩu. Rate-limit login 5 lần/phút/ip (Redis).

### 3.2 GET `/api/nodes`

Query: `status=online|offline` (tuỳ chọn). Response `200`:
```jsonc
{ "items": [ {
  "node_id": "kho_A_01",
  "name": "Kho A — Khoang 01",
  "location": "Kho A",
  "status": "online",
  "state": "WARNING",
  "last_seen": "2026-11-28T08:30:00.000Z",
  "latest": {                       // từ Redis cache `latest:<node_id>`, null nếu chưa có
    "temperature": 32.5, "humidity": 81.3, "gas": 820,
    "fan": true, "buzzer": false, "mode": "auto",
    "state": "WARNING", "sensor_ok": true, "rssi": -61, "created_at": "..."
  },
  "open_alerts": 1                  // số cảnh báo đang open
} ] }
```

### 3.3 GET `/api/nodes/:id/latest`

Response `200` = object `latest` ở trên. `404` nếu node không tồn tại. `200` với `latest: null`
nếu node chưa có dữ liệu.

### 3.4 GET `/api/nodes/:id/readings`

Query:
- `from`, `to` (ISO, tuỳ chọn; mặc định 24 giờ gần nhất)
- `interval` (tuỳ chọn): `raw` (mặc định) | `minute` | `hour` → gom trung bình

Response `200`:
```jsonc
{ "items": [ {
  "created_at": "2026-11-28T08:30:00.000Z",
  "temperature": 32.5, "humidity": 81.3, "gas": 820,
  "fan": true, "buzzer": false, "state": "WARNING", "sensor_ok": true
} ], "total": 720, "page": 1, "limit": 200, "total_pages": 4 }
```

> **Gom dữ liệu** (`interval=minute|hour`): SQL `date_trunc` + `avg`/`max`; phục vụ biểu đồ dài.
> Với khoảng ≤ 24 giờ dùng `raw` (đủ nhẹ cho 2 node).

### 3.5 GET `/api/alerts`

Query: `node_id`, `type` (trong `high_humidity|smoke_gas|high_temp|node_offline|sensor_error`),
`status` (`open|ack|resolved`), `from`, `to`. Response `200`:
```jsonc
{ "items": [ {
  "id": 12, "node_id": "kho_A_01", "type": "high_humidity",
  "value": 81.3, "message": "Độ ẩm 81.3% vượt ngưỡng 80%",
  "status": "open", "created_at": "...", "acked_at": null, "resolved_at": null
} ], "total": 3, "page": 1, "limit": 50, "total_pages": 1 }
```

### 3.6 PATCH `/api/alerts/:id/ack`

Request body (tuỳ chọn): `{ "status": "ack" | "resolved" }` — mặc định `ack`.
Response `200`: alert đã cập nhật (kèm `acked_at`, `acked_by`). `404` nếu không tồn tại.

### 3.7 GET/PUT `/api/nodes/:id/thresholds`

`GET` trả:
```jsonc
{ "node_id": "kho_A_01", "hum_on": 80, "hum_off": 70,
  "temp_alarm": 45, "gas_alarm": 1500, "interval_s": 10,
  "updated_at": "...", "updated_by": "admin" }
```

`PUT` body: `{ "hum_on": 82, "hum_off": 72, "temp_alarm": 46, "gas_alarm": 1600, "interval_s": 10 }`.
- Validate: `hum_on > hum_off`, `temp_alarm > 0`, `gas_alarm > 0`, `interval_s ∈ [2, 3600]`.
  Vi phạm ⇒ `409 CONFLICT` (hoặc `400 VALIDATION_ERROR`).
- Hành vi: lưu DB (`updated_at`, `updated_by`) → publish `granary/<id>/config` retained → trả bản
  đã lưu. Xem [07](07-command-config.md).

### 3.8 POST `/api/nodes/:id/command`

Body: `{ "fan": "auto|on|off" }` hoặc `{ "buzzer_mute": true|false }` (có thể kết hợp).
- Ghi `commands` (status `queued`) → publish `granary/<id>/cmd` (QoS 1) → status `published`.
- Node offline ⇒ `409 NODE_OFFLINE` (không publish, lệnh giữ status `queued` hoặc trả lỗi — chọn
  trả lỗi để FE biết ngay).
- Response `200`: `{ "command_id": 123, "node_id": "...", "status": "published", "sent_at": "..." }`.

## 4. Cấu trúc route Elysia (trích)

```ts
import { Elysia, t } from 'elysia';
import { jwt } from '@elysiajs/jwt';
import { swagger } from '@elysiajs/swagger';
import { authGuard } from './plugins/auth';

export const nodesRoutes = new Elysia({ prefix: '/api/nodes' })
  .use(authGuard)
  .get('/:id/latest', ({ params }) => getLatest(params.id), {
    params: t.Object({ id: t.String() }),
  })
  .get('/:id/readings', ({ params, query }) => getReadings(params.id, query), {
    query: t.Object({
      from: t.Optional(t.String()), to: t.Optional(t.String()),
      interval: t.Optional(t.Union([t.Literal('raw'), t.Literal('minute'), t.Literal('hour')])),
    }),
  });
```

> **CORS**: dùng `@elysiajs/cors` (hoặc reverse proxy lo phần này). Trong môi trường dev khi FE
> chạy cổng khác, cần CORS cho `/api` và `/ws`.
