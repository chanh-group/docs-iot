# 06 — Đăng nhập quản trị và JWT

> Bám sát **FR13** (mục 3.1 tài liệu gốc): "Đăng nhập quản trị (JWT)" — Nguyên + Hải.
> Phần này là trách nhiệm backend (Nguyên); Hải dùng theo [03-rest-api](03-rest-api.md).

## 1. Luồng xác thực

```
POST /api/auth/login {username, password}
   → tra users theo username
   → verify password (Bun.password.verify, argon2id)
   → ký JWT (HS256, secret từ env, TTL 24h)
   → trả {token, expires_in, user}
```

- Mọi request sau đó gửi `Authorization: Bearer <token>`.
- Elysia guard (plugin `auth`): verify token → gắn `user` vào context; thiếu/sai ⇒ `401 UNAUTHORIZED`.
- **Không lưu token phía server** (stateless JWT). Phiên bị thu hồi bằng cách đổi `JWT_SECRET`
  hoặc rút ngắn TTL — đủ cho phạm vi demo.

## 2. Bảo mật mật khẩu

- Hash bằng **`Bun.password`** (mặc định **argon2id** — có sẵn, không thêm dependency).
- Không bao giờ trả `password_hash` ra API; response user chỉ gồm `{ id, username, role }`.
- **Rate-limit login**: tối đa **5 lần/phút/IP** (khoá Redis `login:rl:<ip>`, TTL 60s) ⇒ `429`.

## 3. Payload JWT

```jsonc
{
  "sub": "1",             // user id
  "username": "admin",
  "role": "admin",
  "iat": 1732780800,
  "exp": 1732867200       // + 86400s (24h)
}
```

> Chỉ có vai trò `admin` trong phạm vi dự án; nếu sau này cần vai trò `viewer` (chỉ xem, không
> điều khiển) thì thêm vào `role` và so sánh trong guard — **chưa làm** vì không ai yêu cầu.

## 4. Bảo vệ route

| Route | Bảo vệ |
|---|---|
| `POST /api/auth/login`, `GET /api/health` | công khai |
| `GET /api/nodes*`, `GET /api/alerts*` | cần JWT |
| `PATCH /api/alerts/:id/ack` | cần JWT (`admin`) |
| `PUT /api/nodes/:id/thresholds`, `POST /api/nodes/:id/command` | cần JWT (`admin`) |
| `/ws` (WebSocket) | cần JWT (query `token`) |

## 5. Khởi tạo tài khoản admin

- Seed 1 user `admin` khi chạy lần đầu, mật khẩu lấy từ `SEED_ADMIN_PASSWORD` (env, xem
  [08](08-config-env.md)).
- **Không** hardcode mật khẩu mặc định trong source. Nếu `SEED_ADMIN_PASSWORD` trống ⇒ log cảnh báo
  và bỏ qua seed (để người vận hành tạo sau).

## 6. Điểm cần lưu ý khi tích hợp với Hải (FE)

- FE lưu token ở `localStorage` (hoặc memory) sau login; gửi qua header `Authorization`.
- Với WebSocket, FE gửi token qua query `?token=`.
- Khi gặp `401`, FE xoá token và chuyển về trang đăng nhập.
- Swagger UI (Elysia) có nút Authorize để thử các endpoint có bảo vệ.
