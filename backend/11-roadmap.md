# 11 — Kế hoạch tuần của Nguyên và mốc bàn giao

> Bám sát **mục 10** (kế hoạch theo tuần) và **mục 2** (phân công, sản phẩm bàn giao) tài liệu gốc.
> Phần này là việc của **Nguyên**: `backend/`, schema + migration DB, OpenAPI (Swagger), Dockerfile.

## 1. Sản phẩm bàn giao của Nguyên

- `backend/` hoàn chỉnh (source, tests, Dockerfile, `.env.example`).
- Schema + migration DB (Drizzle).
- OpenAPI/Swagger (`/swagger/json`) — tài liệu chuẩn cho Hải.
- Tài liệu thiết kế trong `docs/backend/` (bộ tài liệu này).
- Hỗ trợ Thịnh phần `backend` + `redis` trong docker-compose.

## 2. Kế hoạch theo tuần

> Tuần 1: chốt contract (mục 5 + 7) — đã có trong tài liệu gốc và bộ tài liệu này.
> **Cần Thịnh xác nhận techstack mới** (Bun/Elysia/Drizzle/WS/Redis) trước khi code (xem README mục 2).

| Tuần | Việc của Nguyên | Giao diện với người khác | Mốc kiểm tra |
|---|---|---|---|
| 1 | Dựng project Bun + Elysia, schema DB (Drizzle + migration), kết nối MQTT lưu DB | Công: chốt contract MQTT (mục 5). Thịnh: broker + mock_node | Contract chốt, có migration |
| 2 | REST: `nodes`, `latest`, `readings`, auth (login JWT) | Hải: Swagger + dữ liệu mẫu để gọi API thật | **Cuối tuần 2:** dữ liệu giả lên dashboard (mock → broker → backend → DB → FE) |
| 3 | WebSocket realtime, alert engine (cooldown), node offline | Hải: dùng WS. Thịnh: ACL Mosquitto | Alert + WS hoạt động với mock |
| 4 | Zalo, API command/thresholds/alerts | Hải: trang Điều khiển/Cảnh báo/Cài đặt. Thịnh: test E2E node thật | **Cuối tuần 4:** 1 node thật chạy trọn vòng + gửi được Zalo |
| 5 | Tối ưu, xử lý lỗi, hoàn thiện tài liệu API | Thịnh: deploy VPS + HTTPS | **Cuối tuần 5:** hệ thống chạy trên server thật |
| 6 | Sửa lỗi | Cả nhóm: đóng băng tính năng, tập demo | Demo chạy được |

## 3. Định nghĩa "xong" (Definition of Done) cho backend

Một việc chỉ tính xong khi (mục 10 tài liệu gốc):

1. Đã **merge vào `main`** (nhánh `feature/*`, PR ≥ 1 review).
2. **Chạy được trên môi trường chung** (docker compose, có healthcheck xanh).
3. Có **ghi chú trong `docs/`** (tài liệu này hoặc mục 7 cập nhật).
4. Có **test** đi kèm cho logic mới (theo [10-test-plan](10-test-plan.md)).
5. **Không lệch Swagger**: sau khi sửa route, chạy `bun test` và kiểm tra `/swagger/json` khớp.

## 4. Checklist triển khai backend (nhắc lại khi merge)

- [ ] `.env.example` đầy đủ; `.env` không commit; không secret trong source.
- [ ] `bun run db:migrate` chạy sạch từ đầu (fresh DB).
- [ ] `bun test` xanh toàn bộ (unit + integration).
- [ ] Swagger mở được tại `/swagger`, OpenAPI tại `/swagger/json`.
- [ ] Healthcheck `GET /api/health` trả `ok`.
- [ ] Dockerfile build được; backend chạy trong compose với redis.
- [ ] Đã thông báo PM về techstack mới (Bun/Elysia/Drizzle/WS/Redis) nếu có thay đổi mục 4/7.
- [ ] Đã cập nhật bản đề xuất (mục 7.2, 7.3) cho khớp nếu contract đổi.
