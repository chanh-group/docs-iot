# Backend — Thiết kế chi tiết (Đào Trọng Nguyên)

> Tài liệu này chi tiết hoá **phần việc Backend + Database** của Nguyên theo
> "Kế hoạch triển khai dự án IoT giám sát kho lương thực" — các mục **3.1 (FR5–FR8, FR13)**,
> **5 (contract MQTT)**, **7 (Backend, database, API)** và **10 (kế hoạch tuần)**.
>
> Nguyên tắc xuyên suốt: **server là nguồn sự thật (source of truth)**. Mọi thứ mà
> hệ thống cần "nhớ" — trạng thái node, ngưỡng, cảnh báo, lịch sử, lệnh — đều do
> backend quyết định và lưu vào PostgreSQL. Thiết bị (ESP32) chỉ thực thi điều khiển
> cục bộ vì an toàn (quạt/buzzer chạy được cả khi mất mạng), còn mọi ghi nhận
> phục vụ báo cáo/demo đều lấy từ server.

---

## Mục lục

| Tài liệu | Nội dung |
|---|---|
| [README](README.md) | Tổng quan, techstack, kiến trúc, cấu trúc thư mục |
| [01-mqtt-contract](01-mqtt-contract.md) | Hợp đồng MQTT giữa firmware và backend (topic, payload, QoS, retain, ACL) |
| [02-database](02-database.md) | Thiết kế cơ sở dữ liệu (Drizzle + PostgreSQL), migration, index, chính sách giữ dữ liệu |
| [03-rest-api](03-rest-api.md) | REST API (Elysia), schema, phân trang, lọc, mô hình lỗi, OpenAPI/Swagger |
| [04-realtime](04-realtime.md) | Realtime qua WebSocket native của Bun (sự kiện `reading`, `node_status`, `alert`) |
| [05-alert-engine](05-alert-engine.md) | Bộ máy cảnh báo: luật, cooldown, Zalo, phát hiện node mất kết nối, lỗi cảm biến |
| [06-auth](06-auth.md) | Đăng nhập quản trị, JWT, vai trò, bảo mật |
| [07-command-config](07-command-config.md) | Gửi lệnh điều khiển và ngưỡng (config retained) xuống node |
| [08-config-env](08-config-env.md) | Biến môi trường, `.env`, bí mật, kiểm tra lúc khởi động |
| [09-deploy](09-deploy.md) | Dockerfile, healthcheck, tích hợp docker-compose, ghi log |
| [10-test-plan](10-test-plan.md) | Kế hoạch kiểm thử (unit / integration / E2E) và tiêu chí nghiệm thu FR |
| [11-roadmap](11-roadmap.md) | Kế hoạch tuần của Nguyên, mốc bàn giao, định nghĩa "xong" |

---

## Techstack đã chọn (cần PM chốt)

Tài liệu gốc (mục 4) đề xuất **Node.js 20 + Express + Socket.IO + Prisma hoặc pg + zod + JWT**.
Theo chỉ đạo của Nguyên, backend dùng bộ công nghệ sau. **Theo quy tắc nhóm (mục 2: "muốn đổi
phải báo PM và cập nhật tài liệu"), thay đổi này cần Thịnh (PM) xác nhận** trước khi code.

| Tầng | Bản đề xuất (mục 4) | Đã chọn | Lý do |
|---|---|---|---|
| Runtime | Node.js 20 + TypeScript | **Bun 1.x** | Chạy TS trực tiếp, nhanh hơn, có sẵn test runner, `.env`, `Bun.password`, HTTP server native |
| HTTP/API | Express | **ElysiaJS** | Định kiểu end-to-end (TypeBox), schema + validation gắn liền route, **sinh OpenAPI/Swagger tự động**, lifecycle hook gọn |
| MQTT client | mqtt.js | **mqtt.js** (`mqtt`) | Chuẩn thực tế, tự reconnect + backoff, tương thích Bun |
| Realtime | Socket.IO | **WebSocket native của Bun** (`Bun.serve` / plugin WS của Elysia) | Không phụ thuộc thêm thư viện, overhead thấp; client chỉ cần `WebSocket` chuẩn |
| ORM / DB | Prisma hoặc pg | **Drizzle ORM + `pg`** | SQL-first, nhẹ, suy ra kiểu TS, không cần engine codegen; migration do Drizzle quản lý |
| Validation | zod | **zod** (payload MQTT) + **TypeBox `t`** (route HTTP) | zod cho dữ liệu không tin cậy từ MQTT; `t` cho schema route để Elysia sinh Swagger |
| Mật khẩu | bcrypt | **`Bun.password`** (argon2id) | Có sẵn trong Bun, không thêm dependency |
| Cache / cooldown / rate-limit | — | **Redis** (`ioredis`) | Cooldown cảnh báo, rate-limit Zalo, cache bản ghi mới nhất, pub/sub khi mở rộng |
| Tài liệu API | Swagger | **`@elysiajs/swagger`** | Sinh OpenAPI từ code, không lệch với implementation |

**Hệ quả cần thông báo cho các thành viên khác:**

- **Hải (FE):** WebSocket dùng giao thức chuẩn (không phải `socket.io-client`), đường dẫn `/ws`,
  sự kiện là JSON đơn giản `{ type, node_id, data, ts }`. Swagger vẫn là tài liệu chuẩn để Hải bám
  theo (Elysia tự sinh tại `/swagger/json`). Phần lệnh/ngưỡng không đổi.
- **Thịnh (PM/Deploy):** image backend build bằng Bun (xem [09-deploy](09-deploy.md)); cần thêm
  service **redis** vào docker-compose; cổng MQTT/HTTP giữ nguyên. Dockerfile backend viết sẵn trong
  tài liệu này.
- **Công (FW):** contract MQTT (mục 5) **giữ nguyên**, không đổi topic/payload — chỉ khác phía server.

---

## Kiến trúc tổng quan

```
                        ┌────────────────────────────── server (source of truth) ─────────────────────────────┐
 ESP32 (node)           │  ┌──────────────┐   ┌────────────────┐   ┌───────────────┐   ┌──────────────────┐ │
 ┌──────────────┐       │  │ MQTT ingest  │──▶│  Alert engine  │──▶│   Zalo Bot    │ │   PostgreSQL      │ │
 │  sensorTask  │──┐    │  │ (subscribe   │   │ (rule, cooldown│   │ (cảnh báo +   │ │   (Drizzle ORM)   │ │
 │  controlTask │  │    │  │  granary/+#) │   │  qua Redis)    │   │  hồi phục)    │ │                   │ │
 │  mqttTask    │──┼───▶│  └──────┬───────┘   └──────┬─────────┘   └───────────────┘ │  ┌─────────────┐  │ │
 └──────────────┘  │    │         │ validate+insert │         ┌───────────────────┐  │  │    Redis    │  │ │
   quạt, buzzer    │    │         ▼                 ▼         │  Node health      │  │  │ (cooldown,  │  │ │
   điều khiển      │    │  ┌────────────────────────────────┐  │ (offline/LWT,    │  │  │  latest,    │  │ │
   cục bộ khi      │    │  │        Realtime hub (WS)       │  │  quá 3 chu kỳ)   │  │  │  rate-limit)│  │ │
   mất mạng        │    │  │   reading / node_status / alert │  └────────┬──────────┘  │  └─────────────┘  │ │
                   │    │  └───────────────┬────────────────┘           │             │                   │ │
                   │    │                  │ broadcast                │             │                   │ │
                   │    │        ┌─────────▼──────────┐               │             │                   │ │
                   │    │        │  REST API (Elysia) │◀──────────────┘             │                   │ │
                   │    │        │  /api/*, /swagger  │                             │                   │ │
                   │    │        └─────────┬──────────┘                             │                   │ │
                   │    └──────────────────┼────────────────────────────────────────┼───────────────────┘ │
                   │                       │ HTTPS / WS                             │                     │
                   └───────────────────────┼─────────────────────────────────────────┘                     │
                                           │                                                            │
        Dashboard (Hải) ───────────────────┘   (REST lấy dữ liệu ban đầu, WS nhận cập nhật realtime)
```

### Luồng dữ liệu chính

1. **Telemetry (node → server):** ESP32 publish `granary/<node_id>/telemetry` mỗi 10 giây (QoS 0).
2. **Ingest:** backend validate bằng zod → ghi `sensor_logs` → cập nhật `nodes.status/last_seen`
   → cache `latest:<node_id>` vào Redis → chạy alert engine → broadcast `reading` + `node_status` qua WS.
3. **Trạng thái/event (node → server):** `status` (retained, online/offline LWT) và `event`
   (đổi NORMAL/WARNING/ALARM) → cập nhật trạng thái node, broadcast `node_status`, tạo cảnh báo nếu cần.
4. **Lệnh (server → node):** `POST /api/nodes/:id/command` → ghi `commands` → publish `granary/<id>/cmd`
   → node thực thi → trạng thái mới phản hồi trong telemetry/event → WS cập nhật dashboard.
5. **Ngưỡng (server → node):** `PUT /api/nodes/:id/thresholds` → lưu DB → publish `granary/<id>/config`
   (**retained**, QoS 1) → node lưu cục bộ (NVS).
6. **Cảnh báo:** alert engine quyết định (dựa trên ngưỡng + cooldown Redis) → tạo `alerts` →
   gửi Zalo (rate-limit) → broadcast `alert` → dashboard hiện toast/banner.

### Đồng bộ thời gian

Backend gán `created_at` tại thời điểm nhận bản tin (mục 5 tài liệu gốc). ESP32 **không cần**
đồng bộ giờ — trường `uptime` của node chỉ dùng để tham khảo.

---

## Cấu trúc thư mục backend

```
backend/
├── Dockerfile                  # Build production (Bun, multi-stage)
├── docker-compose.yml          # (đặt chung ở deploy/, xem 09-deploy)
├── package.json
├── bun.lock
├── drizzle.config.ts           # Cấu hình migration Drizzle
├── .env.example                # Mẫu biến môi trường (git-ignored bản thật)
├── src/
│   ├── index.ts                # Khởi động: load env, nối Redis/PG/MQTT, listen HTTP+WS
│   ├── env.ts                  # Đọc + validate biến môi trường bằng zod (fail-fast)
│   ├── app.ts                  # Tạo Elysia app (routes, plugins, lifecycle, onError)
│   ├── db/
│   │   ├── index.ts            # Pool pg + drizzle client
│   │   ├── schema.ts           # Định nghĩa bảng (TypeScript → DDL)
│   │   └── migrate.ts          # Chạy migration (lệnh `bun run db:migrate`)
│   ├── mqtt/
│   │   ├── client.ts           # Kết nối broker, subscribe granary/+/#, reconnect/backoff
│   │   ├── ingest.ts           # Handler telemetry/status/event: validate + ghi DB
│   │   └── publish.ts          # Publish cmd/config xuống node
│   ├── realtime/
│   │   ├── hub.ts              # Quản lý kết nối WS (subscribe theo node), broadcast
│   │   └── events.ts           # Định nghĩa kiểu sự kiện (reading/node_status/alert)
│   ├── routes/
│   │   ├── auth.ts             # POST /api/auth/login
│   │   ├── nodes.ts            # GET /api/nodes, /:id/latest, /:id/readings
│   │   ├── alerts.ts           # GET /api/alerts, PATCH /api/alerts/:id/ack
│   │   ├── thresholds.ts       # GET/PUT /api/nodes/:id/thresholds
│   │   ├── commands.ts         # POST /api/nodes/:id/command
│   │   └── health.ts           # GET /api/health
│   ├── services/
│   │   ├── alertEngine.ts      # Đánh giá ngưỡng, cooldown, tạo/resolve alert
│   │   ├── zalo.ts             # Gửi tin Zalo (rate-limit, retry)
│   │   ├── nodeHealth.ts       # Quét node offline (LWT + quá 3 chu kỳ)
│   │   ├── commandService.ts   # Ghi lệnh + publish cmd
│   │   └── thresholdService.ts # Lưu ngưỡng + publish config retained
│   ├── lib/
│   │   ├── errors.ts           # AppError, mã lỗi, mapper sang {error:{code,message}}
│   │   ├── logger.ts           # Log có cấu trúc (stdout JSON, dễ gom trong Docker)
│   │   └── redis.ts            # Client ioredis + helper cooldown/rate-limit
│   └── plugins/
│       └── auth.ts             # Plugin JWT guard cho route bảo vệ
└── tests/
    ├── unit/                   # alertEngine, validation, cooldown
    ├── integration/            # MQTT→DB→WS, REST + auth
    └── helpers/                # mock broker (aedes), test DB, test client
```

> Phần `deploy/`, `tools/mock_node` thuộc Thịnh; `frontend/` thuộc Hải; `firmware/` thuộc Công.
> Repo là monorepo: `backend/`, `frontend/`, `firmware/`, `deploy/`, `docs/`, `tools/`.

---

## Nguyên tắc "server là nguồn sự thật" — áp dụng trong toàn bộ thiết kế

1. **Thời gian:** `created_at` của `sensor_logs` do server gán khi nhận bản tin.
2. **Ngưỡng (thresholds):** bản chính nằm ở DB; mỗi lần đổi qua dashboard, server lưu DB rồi mới
   publish `config` (retained) xuống node. Node chỉ giữ bản sao cục bộ để chạy khi mất mạng.
3. **Cảnh báo:** chỉ server mới tạo `alerts` (open → ack → resolved), quyết định cooldown, gửi Zalo.
   Node bật buzzer tại chỗ vì an toàn, nhưng "bản ghi cảnh báo" là của server.
4. **Trạng thái node (online/offline/state):** server tính và lưu `nodes.status`, `nodes.last_seen`
   từ telemetry/status/LWT; dashboard chỉ hiển thị từ server.
5. **Lệnh (commands):** mọi lệnh từ dashboard đều được ghi vào `commands` trước khi publish;
   lịch sử lệnh là bản ghi trên server.
6. **Thiết bị = nơi thực thi cục bộ:** quạt/buzzer điều khiển cục bộ vì an toàn và hoạt động
   khi mất mạng; server không "tin" trạng thái từ node để ra quyết định an toàn, nhưng lưu
   trạng thái node báo cáo lại để đối chiếu.

---

## Tài liệu liên quan ngoài phần backend

- **Contract MQTT chung:** [01-mqtt-contract](01-mqtt-contract.md) (khớp mục 5 tài liệu gốc).
- **Firmware (Công):** tuân thủ cùng contract topic/payload; phần điều khiển cục bộ + hysteresis
  nằm ở `firmware/` (mục 6 tài liệu gốc).
- **Frontend (Hải):** gọi REST lấy dữ liệu ban đầu, sau đó nhận cập nhật qua `/ws`; Swagger tại
  `/swagger/json` là tài liệu chuẩn.
- **Deploy (Thịnh):** docker-compose tổng gồm `mosquitto`, `postgres`, `redis`, `backend`,
  `frontend`, reverse proxy; xem [09-deploy](09-deploy.md) cho phần backend.
