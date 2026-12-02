# 09 — Lỗi, ghi log và triển khai (Deploy)

> Phần deploy tổng (mosquitto, postgres, frontend, reverse proxy) thuộc **Thịnh** (mục 9 tài liệu
> gốc). Tài liệu này mô tả phần **backend**: mô hình lỗi thống nhất, ghi log, Dockerfile và cách
> gắn vào docker-compose.

## 1. Mô hình lỗi thống nhất (mục 7.3 tài liệu gốc)

Mọi lỗi trả về dạng:

```jsonc
{ "error": { "code": "NODE_NOT_FOUND", "message": "Node không tồn tại", "details": {} } }
```

- **`code`**: hằng số (không đổi), để FE/API client so sánh.
- **`message`**: tiếng Việt, hiển thị được cho người dùng.
- **`details`**: tuỳ chọn, chi tiết kỹ thuật (vd field lỗi khi validation).

Triển khai:

```ts
// lib/errors.ts
export class AppError extends Error {
  constructor(public code: string, message: string,
              public status = 400, public details: Record<string, unknown> = {}) {
    super(message);
  }
}
// app.ts — lifecycle onError
.onError(({ error, set }) => {
  if (error instanceof AppError) {
    set.status = error.status;
    return { error: { code: error.code, message: error.message, details: error.details } };
  }
  if (error && 'message' in error && error.status === 400) {          // lỗi validation Elysia
    set.status = 400;
    return { error: { code: 'VALIDATION_ERROR', message: 'Dữ liệu không hợp lệ', details: error } };
  }
  logger.error('unhandled', error);                                   // lỗi không lường trước
  set.status = 500;
  return { error: { code: 'INTERNAL_ERROR', message: 'Lỗi máy chủ' } };
})
```

## 2. Ghi log

- **Đầu ra stdout dạng JSON** mỗi dòng một object → dễ gom bởi `docker logs` / journal / tương lai
  gửi lên dịch vụ log. Không dùng thư viện nặng; wrapper nhỏ `logger.info/warn/error`.
- **Trường bắt buộc**: `ts`, `level`, `msg`, `context` (vd `mqtt.ingest`, `alert.engine`), `node_id`
  (nếu có).
- **Các sự kiện cần log**:
  - `mqtt.invalid_payload` (payload sai cấu trúc — bỏ qua),
  - `mqtt.unknown_node` (node chưa đăng ký — bỏ qua),
  - `mqtt.connected` / `mqtt.reconnect` / `mqtt.offline`,
  - `alert.created` / `alert.resolved` / `alert.cooldown_skip`,
  - `zalo.sent` / `zalo.error`,
  - `command.published` / `command.node_offline`,
  - `threshold.updated`, `auth.login_failed`, `auth.login_rate_limited`.
- **Không log bí mật** (password, token) — log tên biến, không log giá trị.

## 3. Dockerfile backend (multi-stage, dùng Bun)

```dockerfile
# ---- build ----
FROM oven/bun:1 AS build
WORKDIR /app
COPY package.json bun.lock ./
RUN bun install --frozen-lockfile
COPY . .
RUN bun run build            # bundle TS → dist/ (tuỳ chọn; Bun chạy được TS trực tiếp)

# ---- runtime ----
FROM oven/bun:1-slim
WORKDIR /app
ENV NODE_ENV=production
COPY --from=build /app/package.json /app/bun.lock ./
COPY --from=build /app/node_modules ./node_modules
COPY --from=build /app/src ./src
COPY --from=build /app/drizzle ./drizzle        # migration (nếu chạy migrate ở entrypoint)
EXPOSE 3000
HEALTHCHECK --interval=15s --timeout=3s --retries=3 \
  CMD bun -e "fetch('http://127.0.0.1:3000/api/health').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"
CMD ["bun", "run", "start"]
```

> **Cách 2 (gọn hơn):** chạy trực tiếp TS bằng Bun, bỏ bước build:
> `CMD ["bun", "src/index.ts"]`. Ưu điểm: đơn giản, không cần build; nhược điểm: image chứa TS.
> Với quy mô dự án, **chọn cách 2** cho đơn giản; cách 1 khi cần image nhỏ/không có source.

## 4. Gắn vào docker-compose (phần backend + redis)

> Thịnh chủ trì `deploy/docker-compose.yml`; Nguyên cung cấp service backend + redis.

```yaml
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: granary
      POSTGRES_USER: granary
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes: [ "pgdata:/var/lib/postgresql/data" ]
    healthcheck: { test: ["CMD-SHELL", "pg_isready -U granary"], interval: 10s, timeout: 3s, retries: 5 }

  redis:
    image: redis:7-alpine
    command: ["redis-server", "--appendonly", "yes"]
    volumes: [ "redisdata:/data" ]
    healthcheck: { test: ["CMD", "redis-cli", "ping"], interval: 10s, timeout: 3s, retries: 5 }

  mosquitto:
    image: eclipse-mosquitto:2
    ports: [ "1883:1883" ]            # TLS 8883 làm sau (mục 9 tài liệu gốc)
    volumes:
      - ./mosquitto/config:/mosquitto/config
      - ./mosquitto/data:/mosquitto/data
      - ./mosquitto/log:/mosquitto/log

  backend:
    build: ../../backend
    environment:
      NODE_ENV: production
      PORT: "3000"
      DATABASE_URL: postgres://granary:${POSTGRES_PASSWORD}@postgres:5432/granary
      REDIS_URL: redis://redis:6379
      MQTT_URL: mqtt://mosquitto:1883
      MQTT_USERNAME: ${MQTT_BACKEND_USER}
      MQTT_PASSWORD: ${MQTT_BACKEND_PASSWORD}
      JWT_SECRET: ${JWT_SECRET}
      ZALO_OA_TOKEN: ${ZALO_OA_TOKEN}
      ZALO_USER_ID: ${ZALO_USER_ID}
      SEED_ADMIN_PASSWORD: ${SEED_ADMIN_PASSWORD}
    depends_on:
      postgres: { condition: service_healthy }
      redis: { condition: service_healthy }
      mosquitto: { condition: service_started }
    expose: [ "3000" ]
    # không mở 3000 ra ngoài — chỉ reverse proxy dùng (mạng nội bộ)

  # frontend + reverse proxy (Caddy/Nginx) do Thịnh cấu hình:
  #   /            → frontend
  #   /api, /ws    → backend:3000
```

- **Mạng**: `backend` chỉ nằm trong mạng Docker nội bộ; không publish cổng 3000 ra ngoài.
- **Cổng mở ra ngoài**: `80/443` (proxy, HTTPS), `1883` (MQTT cho ESP32). `5432`/`6379` chỉ nội bộ.
- **Khởi động**: `docker compose up -d` dựng toàn bộ phần server (mục 3.2 tài liệu gốc).

## 5. Healthcheck

- `GET /api/health` trả `200` nếu: PG kết nối được, Redis kết nối được, MQTT kết nối được
  (hoặc đang retry). Body:
  ```jsonc
  { "status": "ok", "uptime": 12345, "checks": { "db": "ok", "redis": "ok", "mqtt": "ok" } }
  ```
- Dùng cho `HEALTHCHECK` trong Dockerfile và `depends_on.condition: service_healthy` của proxy.

## 6. Cấu hình Mosquitto + ACL (Thịnh)

- Mỗi node một tài khoản `node_<node_id>`; backend một tài khoản (xem [01-mqtt-contract](01-mqtt-contract.md) mục 4).
- `allow_anonymous false`; ACL theo topic; `per_listener_settings true`.
- Tạo user bằng `mosquitto_passwd`; **không commit** file password vào repo.

## 7. Kế hoạch triển khai (mục 9 tài liệu gốc)

- **Chính**: VPS nhỏ (1 vCPU, 1 GB RAM đủ) + tên miền + HTTPS tự động (Caddy).
- **Dự phòng demo**: `docker compose up` trên laptop trong cùng Wi-Fi/hotspot; ESP32 chỉ dùng
  Wi-Fi 2.4 GHz; đổi địa chỉ broker bằng 1 dòng trong cấu hình.
- **CI/CD (tuỳ chọn, nên có)**: GitHub Actions lint + build mỗi PR; merge main → build image +
  deploy qua SSH. Secret từ GitHub Secrets.
