# 02 — Thiết kế cơ sở dữ liệu (Drizzle + PostgreSQL)

> Bám sát **mục 7.2** tài liệu gốc, bổ sung các trường theo telemetry thực tế (mục 5).
> Dùng **Drizzle ORM + `pg`** (thay Prisma). Mọi bảng tiếng Anh, snake_case, khớp contract.

## 1. Quyết định kỹ thuật

- **Drizzle ORM**: SQL-first, suy ra kiểu TS từ schema, không cần engine riêng; migration là file SQL
  do `drizzle-kit` sinh, kiểm soát được. Thay cho Prisma (bản đề xuất mục 4).
- **Driver**: `pg` (node-postgres) — tương thích Bun, pool sẵn.
- **Migration**: `bun run db:generate` → `bun run db:migrate` (file `drizzle/` + `drizzle.config.ts`).
  Chạy migration tự động lúc khởi động (chỉ ở môi trường dev/test) hoặc qua entrypoint Docker.
- **Giờ lưu**: `timestamptz` (UTC). Mọi `created_at` do server gán.
- **Số học**: nhiệt độ `real`/`double`, độ ẩm `real`, gas `integer`. Đủ cho demo; nếu cần chính xác
  hơn dùng `numeric`.

## 2. Sơ đồ quan hệ

```
users 1 ── 0..* commands (issued_by)
nodes 1 ── 0..* sensor_logs
nodes 1 ── 1 thresholds (node_id PK = FK)
nodes 1 ── 0..* alerts
nodes 1 ── 0..* commands
```

## 3. Định nghĩa bảng

### 3.1 `users`

| Cột | Kiểu | Ràng buộc | Ghi chú |
|---|---|---|---|
| `id` | serial | PK | |
| `username` | text | UNIQUE, NOT NULL | tài khoản đăng nhập |
| `password_hash` | text | NOT NULL | `Bun.password` (argon2id) |
| `role` | text | NOT NULL, default `'admin'` | chỉ có `admin` ở phạm vi này |
| `created_at` | timestamptz | NOT NULL, default now() | |

### 3.2 `nodes`

| Cột | Kiểu | Ràng buộc | Ghi chú |
|---|---|---|---|
| `node_id` | text | **PK** | `kho_A_01`, `kho_A_02` |
| `name` | text | NOT NULL | tên hiển thị (vd "Kho A — Khoang 01") |
| `location` | text | NULL | vị trí, tuỳ chọn |
| `status` | text | NOT NULL, default `'offline'` | `online`/`offline` |
| `state` | text | NOT NULL, default `'NORMAL'` | `NORMAL`/`WARNING`/`ALARM` |
| `last_seen` | timestamptz | NULL | lần cuối nhận telemetry/status |
| `created_at` | timestamptz | NOT NULL, default now() | |

### 3.3 `sensor_logs` (dữ liệu thô, 1 dòng / telemetry)

| Cột | Kiểu | Ràng buộc | Ghi chú |
|---|---|---|---|
| `id` | bigserial | PK | |
| `node_id` | text | FK → `nodes.node_id`, NOT NULL | |
| `temperature` | real | NULL | NaN/thiếu ⇒ NULL |
| `humidity` | real | NULL | |
| `gas` | integer | NULL | |
| `fan_status` | boolean | NOT NULL | |
| `buzzer_status` | boolean | NOT NULL | |
| `mode` | text | NOT NULL, default `'auto'` | `auto`/`on`/`off` |
| `state` | text | NOT NULL | `NORMAL`/`WARNING`/`ALARM` |
| `sensor_ok` | boolean | NOT NULL, default true | |
| `rssi` | integer | NULL | dBm |
| `uptime` | integer | NULL | giây (tham khảo) |
| `created_at` | timestamptz | NOT NULL | **server gán** |

### 3.4 `thresholds` (1 node 1 dòng — bản chính ngưỡng)

| Cột | Kiểu | Ràng buộc | Ghi chú |
|---|---|---|---|
| `node_id` | text | **PK**, FK → `nodes.node_id` | |
| `hum_on` | real | NOT NULL | bật quạt |
| `hum_off` | real | NOT NULL | tắt quạt; **CHECK `hum_on > hum_off`** |
| `temp_alarm` | real | NOT NULL | |
| `gas_alarm` | integer | NOT NULL | |
| `interval_s` | integer | NOT NULL, default 10 | chu kỳ gửi |
| `updated_at` | timestamptz | NOT NULL | |
| `updated_by` | text | NULL | username người sửa (FK users.username) |

### 3.5 `alerts`

| Cột | Kiểu | Ràng buộc | Ghi chú |
|---|---|---|---|
| `id` | serial | PK | |
| `node_id` | text | FK → `nodes.node_id`, NOT NULL | |
| `type` | text | NOT NULL | `high_humidity`/`smoke_gas`/`high_temp`/`node_offline`/`sensor_error` |
| `value` | real | NULL | giá trị kích hoạt |
| `message` | text | NULL | mô tả ngắn cho dashboard/Zalo |
| `status` | text | NOT NULL, default `'open'` | `open`/`ack`/`resolved` |
| `created_at` | timestamptz | NOT NULL | |
| `acked_at` | timestamptz | NULL | khi người dùng xác nhận |
| `acked_by` | text | NULL | username xác nhận |
| `resolved_at` | timestamptz | NULL | khi về dưới ngưỡng (đệm) / node online lại |

> **Cooldown & anti-spam** (mục 7.1): không dùng cột DB để đếm thời gian mà dùng **Redis**
> (`cooldown:<node_id>:<type>`, TTL 5 phút) — xem [05-alert-engine](05-alert-engine.md).
> Một alert `open` mới chỉ được tạo khi hết cooldown; nếu còn cooldown thì bỏ qua (chỉ cập nhật
> giá trị/log).

### 3.6 `commands` (nhật ký lệnh từ dashboard)

| Cột | Kiểu | Ràng buộc | Ghi chú |
|---|---|---|---|
| `id` | bigserial | PK | |
| `node_id` | text | FK → `nodes.node_id`, NOT NULL | |
| `command` | jsonb | NOT NULL | `{"fan":"on"}` / `{"buzzer_mute":true}` |
| `status` | text | NOT NULL, default `'queued'` | `queued`/`published`/`failed` |
| `issued_by` | text | NULL | username (FK users.username) |
| `created_at` | timestamptz | NOT NULL | |

## 4. Index bắt buộc

| Bảng | Index | Lý do |
|---|---|---|
| `sensor_logs` | `(node_id, created_at DESC)` | truy vấn lịch sử theo node + khoảng thời gian (FR10) |
| `sensor_logs` | `(created_at)` | dọn dữ liệu cũ / gom trung bình |
| `alerts` | `(node_id, created_at DESC)` | lọc cảnh báo theo node |
| `alerts` | `(status)` | lọc open/ack/resolved |
| `nodes` | `(status)` | dashboard tổng quan |

## 5. Chính sách giữ dữ liệu (mục 7.2 tài liệu gốc)

- **Dữ liệu thô (`sensor_logs`)**: giữ **30 ngày**. Tác vụ định kỳ (cron trong app, 1 lần/ngày)
  xoá `sensor_logs` với `created_at < now() - interval '30 days'`.
- **Khi dữ liệu lớn**: gom trung bình theo phút/giờ vào bảng tổng hợp
  `sensor_logs_hourly (node_id, hour, avg_temp, avg_hum, max_gas, ...)` và phục vụ truy vấn lịch sử
  dài từ bảng này. **Phần mở rộng**, chỉ làm khi cần; phương án xa hơn: TimescaleDB/InfluxDB
  (mục 4 tài liệu gốc).
- `alerts`, `commands` giữ lâu hơn (phục vụ báo cáo), không tự xoá trong phạm vi dự án.

## 6. Mẫu schema Drizzle (trích — để code nhanh)

```ts
import { pgTable, serial, text, real, integer, boolean, timestamptz, jsonb, bigserial } from 'drizzle-orm/pg-core';

export const nodes = pgTable('nodes', {
  nodeId: text('node_id').primaryKey(),
  name: text('name').notNull(),
  location: text('location'),
  status: text('status').notNull().default('offline'),
  state: text('state').notNull().default('NORMAL'),
  lastSeen: timestamptz('last_seen'),
  createdAt: timestamptz('created_at').notNull().defaultNow(),
});

export const sensorLogs = pgTable('sensor_logs', {
  id: bigserial('id', { mode: 'number' }).primaryKey(),
  nodeId: text('node_id').notNull().references(() => nodes.nodeId),
  temperature: real('temperature'),
  humidity: real('humidity'),
  gas: integer('gas'),
  fanStatus: boolean('fan_status').notNull(),
  buzzerStatus: boolean('buzzer_status').notNull(),
  mode: text('mode').notNull().default('auto'),
  state: text('state').notNull(),
  sensorOk: boolean('sensor_ok').notNull().default(true),
  rssi: integer('rssi'),
  uptime: integer('uptime'),
  createdAt: timestamptz('created_at').notNull().defaultNow(),
});
```

## 7. Dữ liệu mẫu (seed) cho demo

- 2 node: `kho_A_01`, `kho_A_02` (đăng ký trước trong `nodes`).
- 1 user admin: `admin` / mật khẩu mặc định đổi ngay khi login (đặt qua env `SEED_ADMIN_PASSWORD`).
- Ngưỡng mặc định: `{ hum_on: 80, hum_off: 70, temp_alarm: 45, gas_alarm: 1500, interval_s: 10 }`
  (mục 5 tài liệu gốc).

> **Ghi chú an toàn**: không seed mật khẩu mặc định hardcode trong source; chỉ seed khi
> `SEED_ADMIN_PASSWORD` được cấp qua env, và cảnh báo log nếu dùng mật khẩu yếu.
