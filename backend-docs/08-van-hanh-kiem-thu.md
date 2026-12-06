# 08. Vận hành và kiểm thử

> **Trạng thái:** kế hoạch và hợp đồng triển khai, không phải mô tả deployment đang chạy. Backend có các lát cắt đã được phát triển và hiện đang triển khai DB alert humidity; Compose, schema/migration, broker, firmware và Android vẫn cần kiểm chứng theo đúng phạm vi từng phần. Các điểm **chưa chốt** không được coi là cam kết đã có.

## 1. Quy mô và hợp đồng Compose

Mục tiêu 5–10 node, gồm 2 node thật, gửi telemetry mỗi 10 giây bằng hằng số. Chỉ coi telemetry có thể quan sát sau SUBACK subscribe telemetry thành công; trước SUBACK, trong reconnect/resubscribe, connection close hoặc offline là `unknown`. Sau SUBACK, quá 30 giây không có telemetry hợp lệ là `stale`, không suy ra offline; node chưa có telemetry được phân biệt riêng. Stack dự kiến: Bun + Elysia, Drizzle + PostgreSQL, MQTT Mosquitto và Docker Compose. Yêu cầu sản phẩm là realtime telemetry/alert (`open`/`ack`/`resolved`) qua Bun native WebSocket cho web + Android. Lát cắt môn học trước mắt là browser với session auth, Origin check và ACL per-node; WS best-effort, REST resync, không cam kết replay/ordering. Android native auth/WebSocket là bước tiếp theo, chưa triển khai. Android push khi app nền/đóng vẫn là yêu cầu; FCM đã được chọn nhưng chưa triển khai. Trigger đã chốt là alert thực sự chuyển sang `opened`, `acknowledged` hoặc `resolved`; ACK lặp không gửi thêm. Payload và recipients chưa chốt. Push best-effort, không bảo đảm giao hàng hay exactly-once; credential phải được quản lý ngoài repo.

Compose cần thể hiện và được kiểm thử theo hợp đồng sau, không giả định tên service, biến môi trường hay cổng cụ thể đã tồn tại:

- Backend kết nối PostgreSQL và broker bằng địa chỉ nội bộ Compose; cấu hình, credential và URL từ môi trường/secrets, không hardcode. Áp dụng toàn bộ migration Drizzle đã đóng gói, tối thiểu gồm `0005_alert_events`, trước khi backend khởi động/nhận traffic; startup readiness yêu cầu có bảng `alert_events` và từ chối chạy nếu thiếu. `0005_alert_events` không backfill transition cũ. Phiên bản image và quy trình rollback **chưa chốt**.
- PostgreSQL có volume bền vững; Mosquitto có cấu hình, ACL, credentials và persistence phù hợp được mount bền vững. Restart container không xóa dữ liệu. Kiểm tra quyền đọc secrets và quyền ghi volume.
- Healthcheck phản ánh khả năng phục vụ; thứ tự khởi động không thay thế retry/backoff khi DB hoặc broker mất rồi phục hồi. Backend báo degraded khi phụ thuộc lỗi; giới hạn retry, timeout và readiness **chưa chốt**.
- Chỉ công bố cổng cần thiết; mạng nội bộ cách ly DB, quản trị và broker tùy mô hình truy cập. TLS cho đường truyền từ node/client và HTTPS/WSS cho app khi qua mạng không tin cậy. Không public DB để tiện demo.
- Chính sách restart, log có giới hạn dung lượng, múi giờ/thời gian và giám sát dung lượng đĩa phải cấu hình rõ. Logging JSON, correlation ID, xoay vòng và kiểm thử backpressure xem [10-logging.md](10-logging.md). Tên service, port, image/tag, health endpoint, proxy/TLS termination và file Compose cụ thể **chưa chốt**; không coi `docker compose up -d` là bằng chứng tích hợp thành công.

## 2. Bảo mật broker và dữ liệu

Mosquitto bắt buộc xác thực, không cho anonymous; cấp tài khoản riêng cho từng node và backend, mật khẩu mạnh, tách môi trường. ACL theo node: node chỉ publish telemetry/status/event của chính nó và subscribe cmd/config của chính nó; backend chỉ có quyền cần thiết. Topic thực tế và đặc quyền quản trị **chưa chốt**. Không dùng chung tài khoản node hoặc tin `node_id` trong payload nếu không khớp topic được cấp quyền. Kiểm thử cả publish/subscribe bị từ chối, kể cả wildcard và topic node khác.

Dùng TLS MQTT, xác minh CA và hostname ở client; quản lý cấp phát, gia hạn, thu hồi chứng chỉ, mật khẩu và xoay secrets. Mô hình CA, mTLS hay username/password trên TLS, hostname, cổng và cấp chứng chỉ cho ESP32 **chưa chốt**. Không tắt xác minh TLS để đưa vào vận hành. HTTPS/WSS cần xác thực và phân quyền API/WebSocket; không ghi token, mật khẩu, payload nhạy cảm vào log hoặc repo. Giới hạn quyền truy cập DB, bản sao lưu và dashboard. Cơ chế auth, phân quyền và chính sách lưu log **chưa chốt**.

## 3. Dữ liệu, backup và phục hồi

Lịch sử alert `open/ack/resolved` và chuyển trạng thái cần được giữ **vô hạn**, không tự xóa theo TTL; không nhầm ack với resolve. Phạm vi giữ vô hạn đối với telemetry, event thô và log **chưa chốt**. Vô hạn là yêu cầu logic, không phải dung lượng vật lý vô hạn: theo dõi tốc độ tăng và dung lượng, cảnh báo sớm, lập kế hoạch mở rộng/lưu trữ dài hạn mà vẫn truy xuất được; không âm thầm xóa khi đầy. Phân trang lịch sử và index theo node/thời gian/trạng thái cần được xác định theo truy vấn thực tế.

Backup PostgreSQL nhất quán, lưu bản mã hóa ngoài máy/volume đang chạy, kiểm soát truy cập và kiểm tra khả năng giải mã; sao lưu cấu hình broker, ACL, chứng chỉ/secrets bằng kênh an toàn riêng. Volume không phải backup. Lịch backup, số bản, nơi lưu, RPO/RTO và quy trình quản lý khóa **chưa chốt**; retention backup riêng với retention dữ liệu đang phục vụ, không tự suy ra phải giữ mọi bản backup vô hạn.

Định kỳ phục hồi vào môi trường cô lập: kiểm tra schema/migration, số lượng và trạng thái alert, lịch sử ack/resolve, dữ liệu gần nhất và quyền truy cập; ghi lại thời gian, kết quả và xử lý thất bại. Trước migration/sự cố phải có bản backup kiểm chứng và phương án phục hồi; không thử restore đè DB sản xuất. Kiểm thử đầy đĩa và mất backup trong môi trường thử nghiệm.

## 4. Kế hoạch kiểm thử

Kiểm tra backend từ `backend-iot/` bằng `bun run test`, `bun run typecheck`, `bun run lint` (Oxlint, `.oxlintrc.json`) và `bun run fmt:check` (Oxfmt, `.oxfmtrc.json`). Báo cả warning lint và giới hạn coverage; `bun run fmt` và `bun run lint:fix` có thể ghi file. Oxfmt không đọc `.oxfmt.toml`.

Chạy từ unit/integration đến end-to-end trên Compose, simulator rồi hai node thật; ghi phiên bản, cấu hình, thời gian và bằng chứng. Không đánh dấu đạt chỉ vì service khởi động hoặc nhận một bản tin. Đo độ trễ và tỷ lệ mất trên mạng thực tế; mục tiêu định lượng và ngưỡng chấp nhận **chưa chốt**.

| Kịch bản | Kết quả cần kiểm tra |
|---|---|
| 5–10 node giả, 2 node thật; chu kỳ 10 giây | Định danh đúng, lưu và hiển thị theo node, không lẫn dữ liệu; quan sát tải DB, broker, backend và dung lượng. Kiểm tra freshness chỉ sau SUBACK subscribe telemetry thành công; trước SUBACK, trong reconnect/resubscribe hoặc khi connection close/offline là `unknown`. Sau SUBACK, quá 30 giây là `stale`, không đồng nhất với offline; node chưa có telemetry có trạng thái riêng. |
| Ẩm 80, trên 80, 70, dưới 70 và dao động | Chỉ mở khi >80, giữ trạng thái trong dải và tại biên; resolve khi <70; quạt auto theo hysteresis cục bộ. |
| Gas 1500/trên 1500, nhiệt 45/trên 45 | Không mở tại biên, mở trên biên; buzzer cục bộ; kiểm thử hồi phục sau khi ngưỡng hồi phục được chốt. Không tự bật quạt vì khói. |
| Khởi động MQ-2 | Contract telemetry hiện không có trường warmup gas và `sensor_ok` chỉ phản ánh DHT; xác nhận đây là giới hạn, không giả định backend phân biệt được mẫu gas warmup. Kiểm thử/đặc tả mở rộng firmware trước khi yêu cầu backend loại mẫu warmup. |
| Lỗi DHT/MQ-2, thiếu trường, NaN, sai đơn vị, payload sai/node_id giả | Không đánh giá mẫu không hợp lệ như bình thường; ghi nhận lỗi theo hợp đồng, không crash, không làm lộ dữ liệu node khác. |
| Firmware event và telemetry đồng thời; gửi lặp QoS 1 | Một alert đang hoạt động cho cùng sự cố; lưu bằng chứng, không spam; kiểm tra event tổng quát không bị gán nhầm nguyên nhân. |
| Ack đồng thời resolve; retry ack; vượt lại sau resolve | Không hồi sinh alert đã resolve; kiểm tra transition mới trong `alert_events`; không kỳ vọng backfill lịch sử trước migration `0005_alert_events`. Timestamp/identity ID không chứng minh thứ tự commit; replay/order guarantee chưa được giải quyết. |
| Ngừng telemetry quá 30 giây; backend mất kết nối broker; node chưa từng gửi telemetry; rút nguồn node | Phân biệt `stale`, `unknown` và chưa có telemetry; không kết luận offline chỉ từ stale. LWT/offline và retained status được kiểm thử sau khi contract status/LWT được chốt. |
| Mất broker/backend/mạng, restart giữa sự cố | Điều khiển cục bộ vẫn hoạt động; freshness là `unknown` từ reconnect/connection close/offline cho tới SUBACK subscribe telemetry thành công, không suy ra hàng loạt node offline; khôi phục và đối soát không nhân bản/resolve sai. Kiểm tra dữ liệu trễ khi hợp đồng replay đã chốt. |
| Browser WS kết nối, ngắt rồi kết nối lại | Kiểm tra session + Origin trước upgrade, ACL per-node khi gửi, telemetry và alert transition sau commit. Sau reconnect resync qua REST; xác nhận WS best-effort có thể mất/lặp event, không replay/ordering guarantee. Android native auth/WebSocket thuộc bước tiếp theo, chưa triển khai. |
| Android app nền/đóng | Push là yêu cầu production; thử token lifecycle, revoke, retry, giới hạn và mở app fetch/resync REST. Push chỉ được phát khi alert thực sự transition sang `opened`, `acknowledged` hoặc `resolved`; ACK lặp/idempotent không tạo push. Payload và recipients chưa chốt, không suy diễn. FCM đã được chọn nhưng chưa implement; xác minh điều kiện nền tảng, bảo mật, quotas/chi phí và vận hành, đồng thời thử delivery thất bại mà không giả định chắc chắn nhận. Không commit credential. |
| ACL/TLS, credential sai, chứng chỉ hết hạn/sai hostname | Kết nối hoặc thao tác trái phép bị từ chối; node không truy cập topic node khác; không lộ secrets trong log. |
| Restart container, backup/restore cô lập, đầy đĩa giả lập | Dữ liệu bền vững, cảnh báo/lỗi vận hành rõ ràng; phục hồi và kiểm tra lịch sử, không âm thầm mất dữ liệu. |

Kiểm thử phần cứng an toàn: dùng dữ liệu giả hoặc nguồn tín hiệu giả lập có kiểm soát để thử ngưỡng gas/nhiệt; không tạo khói, lửa hoặc khí độc trong kho/người đang ở gần. Dùng nguồn, tải và đấu nối đúng định mức, giám sát trực tiếp; việc dùng kích thích vật lý phải có đánh giá rủi ro, thông gió và người phụ trách. Kết quả giả lập không chứng minh độ nhạy MQ-2, an toàn cháy hay hiệu chuẩn. Kiểm tra độc lập điều khiển khi mất mạng và đo ngưỡng theo phần cứng thật.

## 5. Quy trình vận hành và roadmap

1. **Chốt hợp đồng còn lại:** schema MQTT/event/status và LWT, đơn vị gas, warmup, ngưỡng hồi phục gas/nhiệt độ, tiêu chí offline và các nội dung chưa chốt trong `07-canh-bao.md`; chốt TLS/ACL, API/WebSocket browser, Compose và chính sách quạt khi khói. Rule humidity phía backend đã chốt riêng. Migration `0005_alert_events` là yêu cầu schema cho startup; transition history chỉ bắt đầu khi migration/code được áp dụng và không có backfill.
2. **Dựng nền:** cấu hình Compose, volumes/secrets, migration, broker ACL/TLS và healthcheck; kiểm thử kết nối, từ chối truy cập và backup/restore.
3. **Tích hợp:** lát cắt DB cho rule humidity đã chốt (`sensor_ok=true`, mở `>80%`, hồi phục `<70%`) lưu cùng transaction với reading. Browser WS cho telemetry và alert transition đã có implementation trong source, theo contract best-effort với REST resync; điều này không xác nhận deploy. Các alert khác và kiểm thử end-to-end với simulator vẫn cần hoàn thiện theo contract tương ứng. Android native auth/WebSocket và FCM push còn thiếu, là bước tiếp theo.
4. **Thực nghiệm:** hai node thật chạy các kịch bản an toàn; hiệu chuẩn, ghi kết quả, đo độ trễ và vận hành liên tục theo tiêu chí nhóm thống nhất; sau đó thử tải 5–10 node kết hợp simulator.
5. **Bước tiếp theo sau lát cắt môn học:** triển khai Android native auth/WebSocket và FCM push với trigger transition `opened`/`acknowledged`/`resolved`; trước đó chốt payload/recipients và hoàn thiện token lifecycle, bảo mật/quyền riêng tư, secrets và giới hạn delivery. Nếu về sau cần delivery WS bền vững, đánh giá riêng outbox/replay; contract hiện tại không hứa điều đó. Diễn tập thất bại/recovery, chốt người trực, cảnh báo hạ tầng, dung lượng và quy trình phản ứng sự cố. Push không được dùng làm bảo đảm an toàn.

Khi sự cố xảy ra: xác minh an toàn tại hiện trường trước, không dựa duy nhất vào app; kiểm tra trạng thái node, kết nối broker/backend và alert, ghi nhận thời điểm và thao tác. Không xóa lịch sử để xử lý sự cố. Người chịu trách nhiệm, kênh liên lạc và ngưỡng leo thang **chưa chốt**.
