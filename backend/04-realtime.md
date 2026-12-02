# 04 — Realtime qua WebSocket (Bun native)

> Bám sát **mục 7.3** tài liệu gốc ("WebSocket (Socket.IO): reading, node_status, alert").
> **Thay Socket.IO bằng WebSocket native của Bun** — client dùng `WebSocket` chuẩn, không cần thư viện.

## 1. Quyết định kỹ thuật

- Dùng plugin `@elysiajs/websocket` (nền tảng `Bun.serve` WebSocket native) trên cùng instance Elysia
  → **một cổng duy nhất** cho REST + WS.
- **Không dùng giao thức Socket.IO**: client là `new WebSocket('wss://host/ws?token=...')`. Sự kiện
  là JSON đơn giản (xem mục 3), dễ debug, không phụ thuộc engine.
- Nếu muốn zero-dependency hơn nữa có thể dùng `Bun.serve({ websocket })` riêng ở cổng khác —
  nhưng một cổng duy nhất đơn giản hơn cho deploy.

## 2. Kết nối và xác thực

- **Endpoint:** `GET /ws` (upgrade HTTP → WebSocket).
- **Auth:** JWT qua query `?token=<jwt>` (hoặc header `Sec-WebSocket-Protocol`). Backend verify JWT
  khi upgrade; sai/thiếu ⇒ từ chối kết nối (`403`).
  > Query string dễ rò trong log proxy; trong môi trường production cân nhắc gửi JWT ở tin nhắn
  > đầu tiên thay vì query. Với demo + HTTPS, dùng query là chấp nhận được.
- **Ping/pong**: server gửi ping mỗi 30 s, client trả pong; quá 2 chu kỳ không pong ⇒ đóng kết nối.
- **Thông báo khi client ngắt**: huỷ subscription của client đó, không ảnh hưởng client khác.

## 3. Khung sự kiện (envelope)

Mọi tin nhắn server → client là JSON:

```jsonc
{
  "type": "reading",        // "reading" | "node_status" | "alert" | "hello" | "error"
  "node_id": "kho_A_01",    // node liên quan (bỏ trống với "hello"/"error")
  "data": { },              // tuỳ loại
  "ts": "2026-11-28T08:30:00.000Z"
}
```

| `type` | Khi nào | `data` |
|---|---|---|
| `hello` | sau khi kết nối thành công | `{ "message": "connected", "server_time": "..." }` |
| `reading` | mỗi telemetry hợp lệ được lưu | object `latest` (như REST 3.2) |
| `node_status` | đổi online/offline hoặc `state` (NORMAL/WARNING/ALARM) | `{ "status": "online", "state": "WARNING", "last_seen": "..." }` |
| `alert` | cảnh báo mới `open`, được `ack`, hoặc `resolved` | object alert (như REST 3.5) |
| `error` | lỗi xử lý phía server | `{ "code": "...", "message": "..." }` |

> **Thứ tự sự kiện được bảo toàn** trên từng kết nối (TCP). Client áp dụng `last-write-wins` theo
> `ts` để tránh dữ liệu cũ đè dữ liệu mới sau khi reconnect.

## 4. Cơ chế subscribe

- Mặc định client nhận **tất cả** sự kiện (phù hợp trang tổng quan).
- Client có thể **giới hạn theo node**: gửi tin nhắn client → server:
  ```jsonc
  { "type": "subscribe", "nodes": ["kho_A_01"] }   // rỗng/thiếu = tất cả
  { "type": "unsubscribe" }
  ```
- Server lưu map `ws → Set<node_id>`; broadcast chỉ gửi cho client đăng ký node đó (hoặc tất cả).
- Đây là lựa chọn đơn giản cho 2 node; nếu mở rộng nhiều node, có thể tách kênh theo topic
  (vd `/ws?nodes=kho_A_01,kho_A_02`).

## 5. Vòng đời dữ liệu trên dashboard (Hải)

1. **Khi mở trang**: gọi REST lấy dữ liệu ban đầu (danh sách node, latest, cảnh báo mở).
2. **Mở kết nối WS** `/ws?token=...`, lắng nghe `reading`/`node_status`/`alert`.
3. **Cập nhật UI** từ sự kiện (không cần tải lại trang).
4. **Khi WS mất kết nối**: giữ UI cũ, tự reconnect (backoff 1s→2s→4s… tối đa 15s); khi nối lại
   gọi lại REST để đồng bộ dữ liệu còn thiếu.

## 6. Lưu ý với reverse proxy

- Proxy phải bật `Upgrade` cho `/ws` (Caddy/Nginx đều hỗ trợ sẵn khi proxy WebSocket).
- Nếu chạy sau HTTPS, client dùng `wss://`.

## 7. Kiến trúc hub (trích)

```ts
// realtime/hub.ts
const clients = new Map<WebSocket, Set<string>>(); // ws → nodes (rỗng = tất cả)

export function broadcast(type: string, nodeId: string, data: unknown) {
  const msg = JSON.stringify({ type, node_id: nodeId, data, ts: new Date().toISOString() });
  for (const [ws, nodes] of clients) {
    if (!ws.readyState === WebSocket.OPEN) { clients.delete(ws); continue; }
    if (nodes.size === 0 || nodes.has(nodeId)) ws.send(msg);
  }
}
```
