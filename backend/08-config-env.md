# 08 — Biến môi trường và bí mật

> Bám sát **mục 3.2** tài liệu gốc ("không để secret trong repo, dùng .env") và **mục 9**
> (biến môi trường: DB, JWT secret, tài khoản MQTT, token + chat ID Zalo).

## 1. Nguyên tắc

- **Không commit secret.** `.env` thật nằm trong `.gitignore`; chỉ commit `.env.example`.
- Tên biến **tiền tố rõ ràng** theo nhóm (DB / REDIS / MQTT / JWT / ZALO / SEED / APP).
- **Fail-fast**: `src/env.ts` dùng zod để validate toàn bộ env lúc khởi động; thiếu/sai kiểu
  ⇒ process thoát với log rõ (không chạy với cấu hình sai).

## 2. Bảng biến môi trường

| Biến | Bắt buộc | Mặc định | Mô tả |
|---|---|---|---|
| `NODE_ENV` | — | `development` | `development`/`production`/`test` |
| `PORT` | — | `3000` | Cổng HTTP/WS của backend |
| `LOG_LEVEL` | — | `info` | `debug`/`info`/`warn`/`error` |
| `DATABASE_URL` | ✓ | — | `postgres://user:pass@host:5432/granary` |
| `REDIS_URL` | ✓ | — | `redis://host:6379` |
| `MQTT_URL` | ✓ | — | `mqtt://broker:1883` |
| `MQTT_USERNAME` | ✓ | — | Tài khoản MQTT của backend (ACL `granary/#`) |
| `MQTT_PASSWORD` | ✓ | — | Mật khẩu MQTT của backend |
| `JWT_SECRET` | ✓ | — | ≥ 32 ký tự ngẫu nhiên; đổi để thu hồi phiên |
| `JWT_EXPIRES_IN` | — | `86400` | TTL token (giây) |
| `ZALO_OA_TOKEN` | ✓ | — | Access token Zalo OA Bot |
| `ZALO_USER_ID` | ✓ | — | User ID nhận tin nhắn |
| `SEED_ADMIN_PASSWORD` | — | — | Mật khẩu admin lúc seed (không set = không seed) |
| `ALERT_COOLDOWN_S` | — | `300` | Cooldown cảnh báo (giây) |
| `HEALTH_CHECK_INTERVAL_S` | — | `30` | Chu kỳ quét node offline (giây) |
| `DATA_RETENTION_DAYS` | — | `30` | Giữ dữ liệu thô (ngày) |
| `ZALO_RATE_LIMIT_S` | — | `10` | Giãn cách tối thiểu giữa 2 tin Zalo (giây) |
| `LOGIN_RATE_LIMIT_PER_MIN` | — | `5` | Số lần login tối đa/phút/IP |

## 3. `.env.example`

```env
NODE_ENV=development
PORT=3000
LOG_LEVEL=info

DATABASE_URL=postgres://granary:granary@localhost:5432/granary
REDIS_URL=redis://localhost:6379

MQTT_URL=mqtt://localhost:1883
MQTT_USERNAME=backend
MQTT_PASSWORD=change-me

JWT_SECRET=change-me-to-64-random-chars
JWT_EXPIRES_IN=86400

ZALO_OA_TOKEN=change-me
ZALO_USER_ID=change-me

SEED_ADMIN_PASSWORD=
ALERT_COOLDOWN_S=300
HEALTH_CHECK_INTERVAL_S=30
DATA_RETENTION_DAYS=30
ZALO_RATE_LIMIT_S=10
LOGIN_RATE_LIMIT_PER_MIN=5
```

## 4. Cách cấp secret an toàn trong dự án

1. **Dev/máy local**: file `backend/.env` (đã gitignore). Mỗi thành viên tự tạo từ `.env.example`.
2. **Demo trên VPS/laptop**: điền vào `.env` trước `docker compose up` (xem [09-deploy](09-deploy.md)).
3. **CI/CD**: nếu deploy qua GitHub Actions (mục 9 tài liệu gốc) dùng **GitHub Secrets**; không đặt
   secret trong file YAML commit.
4. **Nếu lỡ commit secret**: xoay ngay (đổi token/mật khẩu), xoá khỏi lịch sử nếu cần
   (mục 12 tài liệu gốc: "xoay token nếu lỡ commit").

## 5. Kiểm tra lúc khởi động (fail-fast)

```ts
// src/env.ts
import { z } from 'zod';

const EnvSchema = z.object({
  DATABASE_URL: z.string().url(),
  REDIS_URL: z.string().url(),
  MQTT_URL: z.string().url(),
  MQTT_USERNAME: z.string().min(1),
  MQTT_PASSWORD: z.string().min(1),
  JWT_SECRET: z.string().min(32),
  ZALO_OA_TOKEN: z.string().min(1),
  ZALO_USER_ID: z.string().min(1),
  PORT: z.coerce.number().int().positive().default(3000),
  // ...
});

export const env = EnvSchema.parse(process.env); // throw ⇒ dừng, log rõ biến nào sai
```
