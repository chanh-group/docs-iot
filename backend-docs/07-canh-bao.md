# 07. Cảnh báo và điều khiển an toàn

> **Trạng thái:** tài liệu thiết kế/hợp đồng; không phải bằng chứng triển khai hay deployment. Rule humidity phía backend đã được chốt và lát cắt lưu DB đang được triển khai; các loại alert khác và contract firmware/client còn chờ xác nhận. Quyết định mới trong tài liệu này thay thế phần Zalo của tài liệu triển khai cũ.

## 1. Phạm vi và trách nhiệm

Hệ thống dự kiến có 5–10 node, trong đó 2 node thật; telemetry mỗi 10 giây bằng hằng số. Firmware điều khiển quạt và buzzer tại chỗ ngay cả khi mất mạng. Backend Bun/Elysia nhận MQTT qua Mosquitto, lưu PostgreSQL bằng Drizzle và đánh giá quy tắc. Yêu cầu sản phẩm là phát telemetry cùng alert transition (`open`, `ack`, `resolved`) qua Bun native WebSocket cho web và Android. Lát cắt môn học trước mắt là browser với session auth, Origin check và ACL per-node; WS best-effort, REST resync, không cam kết replay/ordering. Android native auth/WebSocket là bước tiếp theo, chưa triển khai. Android push khi app nền/đóng vẫn là yêu cầu; FCM đã được chọn nhưng chưa triển khai. Trigger push là transition alert thực sự `opened`, `acknowledged` hoặc `resolved`; ACK lặp không gửi thêm. Payload và recipients chưa chốt. Delivery không được đảm bảo; credential FCM không được commit. App tải snapshot/resync qua REST sau reconnect/mở push. Không dùng Zalo.

Backend không phải lớp bảo vệ thời gian thực và WebSocket không thay thế buzzer tại chỗ. Không suy ra lệnh quạt từ một cảnh báo backend.

## 2. Quy tắc

| Loại | Điều kiện mở | Điều kiện hồi phục | Ghi chú |
|---|---|---|---|
| `humidity_high` | humidity > 80% | humidity < 70% | Rule backend đã chốt. Chỉ đánh giá khi `sensor_ok=true`; giữ trạng thái ở đúng 70, 80 và giữa hai ngưỡng. Firmware có dùng cùng hysteresis cho quạt auto hay không chưa được xác nhận. |
| `gas_high` | gas > 1500 | **Chưa chốt** ngưỡng/hysteresis | Đơn vị/thang ADC, hiệu chuẩn và so sánh phải thống nhất theo firmware; 1500 không mặc định là ppm. |
| `temperature_high` | temperature > 45°C | **Chưa chốt** ngưỡng/hysteresis | Không tự giả định bằng 45°C. |
| Tình trạng telemetry stale | Sau SUBACK subscribe telemetry thành công, quá 30 giây không có telemetry hợp lệ (chu kỳ cố định 10 giây) | Telemetry hợp lệ mới đến; chi tiết chuyển trạng thái **chưa chốt** | Trước SUBACK và trong reconnect/resubscribe, close hoặc offline là `unknown`. `stale` không đồng nghĩa `offline`; chưa chốt đây có phải alert hay chỉ trạng thái quan sát. Không coi LWT là quyết định đã chốt. |
| `sensor_error` | Firmware báo lỗi hoặc dữ liệu cảm biến không hợp lệ theo hợp đồng | Firmware báo hồi phục và có mẫu hợp lệ; số mẫu **chưa chốt** | Cần xác định lỗi theo từng cảm biến, tiêu chí và quyền tạo cảnh báo. |

Ngưỡng và điều kiện `sensor_ok=true` ở trên là quyết định cho rule humidity phía backend; `sensor_ok` trong contract hiện tại chỉ phản ánh DHT, không xác nhận trạng thái MQ-2/gas. Không suy ra firmware đã áp dụng cùng ngưỡng/hysteresis, hoặc backend đã hỗ trợ cấu hình từ xa. Với gas/nhiệt độ và các loại alert khác, nguồn cấu hình, giá trị hồi phục và đồng bộ backend–firmware **chưa chốt**. Không đánh giá giá trị thiếu, NaN, ngoài miền hợp lệ hoặc mẫu cũ; không coi chúng là bình thường để tự resolve. Quy định miền hợp lệ, tuổi mẫu và xử lý từng trường vẫn cần chốt.

MQ-2 cần warmup 60 giây sau cấp nguồn/khởi động theo firmware: trong khoảng đó không đánh giá gas và không coi giá trị gas là đã hồi phục. Giới hạn contract hiện tại: payload không có trường trạng thái warmup gas và `sensor_ok` chỉ áp dụng cho DHT; backend không thể xác định đáng tin cậy mẫu gas thuộc warmup hay đã hợp lệ. Cần mở rộng/thống nhất biểu diễn với firmware trước khi backend có thể áp dụng quy tắc này. Warmup không chứng minh cảm biến đã hiệu chuẩn hay an toàn để phát hiện cháy; kiểm chứng phần cứng thực tế là bắt buộc.

Firmware tự bật quạt theo độ ẩm trong chế độ auto và bật buzzer khi nguy hiểm do gas hoặc nhiệt độ. **Không tự bật quạt vì khói/khí**: có thể cấp thêm oxy cho đám cháy. Chính sách quạt đang chạy khi phát hiện khói, tương tác với ẩm cao, lệnh thủ công và mất cảm biến **chưa chốt**; không suy diễn rằng đã có liên động dừng quạt. Cần đánh giá an toàn và thống nhất firmware trước vận hành.

### Trạng thái lát cắt backend đang triển khai

Code hiện ghi `humidity_high` cùng transaction DB với reading theo rule trên. Migration `0004_alerts` tạo bảng trạng thái alert; migration `0005_alert_events` tạo bảng transition, và startup yêu cầu schema bao gồm `alert_events`. Các migration/code có trong workspace không chứng minh đã chạy trên môi trường hay deployed. `alert_events` chỉ nhận transition được ghi từ lúc áp dụng, không backfill alert/transition cũ; không nên xem là lịch sử đầy đủ. API alert và WS production vẫn cần đánh giá theo trạng thái triển khai thực tế. MQTT telemetry hiện không bảo đảm giao đủ mọi mẫu.

## 3. Một sự cố, một cảnh báo

Backend là nguồn sự thật cho vòng đời cảnh báo; firmware event là bằng chứng bổ sung, không tự tạo một cảnh báo thứ hai cho cùng node, loại và đợt sự cố. Đề xuất khóa tương quan `(node_id, alert_type)` cho mỗi sự cố đang hoạt động; ánh xạ event firmware sang loại cụ thể **chưa chốt**. Event `ALARM` tổng quát không đủ để kết luận gas hay nhiệt độ: lưu event thô, chỉ tương quan khi có nguyên nhân đáng tin cậy; không tự bịa loại hoặc bỏ qua nguy hiểm.

Đề xuất xử lý trong transaction DB, có ràng buộc unique phù hợp cho tối đa một alert chưa resolved theo khóa trên; upsert/khóa và thử lại khi xung đột để telemetry, event và worker đồng thời không tạo bản ghi trùng. Lưu thời điểm nhận server, nguồn, giá trị/bằng chứng và thay đổi trạng thái. QoS 1 có thể giao lặp: event cần ID ổn định qua retry và phạm vi ID/boot; nếu chưa có ID, không thể bảo đảm loại trùng chính xác. Telemetry QoS 0 có thể mất; không hứa có đủ mọi lần vượt ngưỡng.

Chống spam: không phát lặp mỗi mẫu vượt ngưỡng. FCM push được yêu cầu cho transition alert thực sự `opened`, `acknowledged` và `resolved`; điều này không quyết định payload hoặc recipients. Chỉ phát khi transaction tạo transition thành công; ACK lặp không tạo push. Ngưỡng nhắc lại, thời gian debounce/cooldown, thay đổi mức độ và hành vi khi dao động **chưa chốt**. Hysteresis không thay thế cơ chế loại trùng. Sau resolve, một lần vượt mới tạo sự cố mới; dữ liệu transition mới được ghi theo `alert_events` từ khi migration `0005_alert_events` và code ghi event được áp dụng, nhưng không backfill lịch sử cũ.

## 4. Vòng đời và đồng thời

- `open`: sự cố đang xảy ra, chưa xác nhận.
- `ack`: người dùng đã xác nhận đã thấy, không có nghĩa là đã xử lý hay điều kiện đã hết. Lưu người xác nhận và thời điểm.
- `resolved`: điều kiện hồi phục đã được xác nhận theo quy tắc. Có thể chuyển từ `open` hoặc `ack`; lưu thời điểm và lý do. Điều kiện lỗi/mất dữ liệu không tự resolve.

Theo code trong working tree, list alert được lọc tại SQL theo grant trên node: `read`/`write` xem alert của node được gán; ACK yêu cầu `write` trên node alert; admin có toàn quyền. Không suy rộng quyền node sang alert của node khác. QE xác nhận integration permission tests pass; điều đó không xác nhận migration đã apply hoặc code đã deploy. Migration `0007_alert_ack_users` bổ sung FK để lưu actor user và phải apply trước khi chạy code mới. ACK chỉ chuyển `open` → `ack`. ACK lặp trên alert `ack` thành công idempotent và giữ actor/thời điểm ACK đầu tiên, không tạo transition mới nên không phát push thêm; ACK alert `resolved` trả `409 Conflict`. ACK và resolve vẫn phải kiểm tra trạng thái hiện tại trong transaction/cập nhật có điều kiện, không đưa `resolved` trở lại `ack`. Realtime contract yêu cầu phát alert transition qua WebSocket sau commit; trong phạm vi project browser, delivery best-effort và client dùng REST để snapshot/resync. Không có replay hoặc ordering guarantee; event có thể mất/lặp. `alert_events` ghi transition mới nhưng không backfill lịch sử cũ và không làm WS thành replay. Android native auth/WebSocket và FCM push vẫn là yêu cầu bước tiếp theo, chưa triển khai. Việc mở lại thủ công và biểu diễn lịch sử chuyển trạng thái **chưa chốt**. Phân quyền/list/ACK alert và browser WS có implementation trong working tree như mô tả trên nhưng chưa xác nhận deploy. Android/push không thuộc contract WS browser này.

## 5. Trạng thái quan sát, thứ tự và khởi động lại

Chu kỳ telemetry đã chốt là 10 giây bằng hằng số. Backend chỉ quan sát được telemetry sau khi SUBACK subscription telemetry thành công; trước mốc đó và trong reconnect/resubscribe, connection close hoặc offline, freshness là `unknown`. Khi subscription được xác nhận còn hiệu lực, quá 30 giây kể từ telemetry hợp lệ gần nhất theo thời gian nhận server thì trạng thái quan sát là `stale`; điều này không chứng minh node offline và không tự quyết định tạo alert. Node chưa từng có telemetry hợp lệ phải phân biệt riêng (`no_telemetry`), kể cả khi subscription chưa sẵn sàng. Lát cắt freshness trong `GET /api/nodes` được implement trong thay đổi backend tương ứng và đã có unit/integration tests; điều này không khẳng định đã deploy. Các semantics REST này không đồng nghĩa có alert hoặc WebSocket status. Khi backend nối lại broker, cần đối soát trạng thái theo telemetry mới; retained status cũ không tự chứng minh node hiện sống. Payload status, LWT, MQTT session, grace khi khởi động và cách phân biệt status cũ với kết nối mới **chưa chốt**. Các trạng thái freshness ngoài API/UI/DB, cũng như định nghĩa telemetry hợp lệ ngoài lát cắt hiện tại, vẫn cần thiết kế.

Sau restart, đọc alert chưa resolved, cấu hình và thời điểm nhận đã lưu từ DB, subscribe lại và đối soát với dữ liệu mới; không tạo lại alert chỉ vì khởi động. Không resolve chỉ từ việc thiếu event hoặc nhận lại retained status. Nếu DB/broker chưa sẵn sàng, báo lỗi/sức khỏe suy giảm và thử kết nối lại; không giả vờ dữ liệu đã được lưu. `alert_events` không có backfill trước thời điểm migration `0005_alert_events`; không suy ra lịch sử chuyển trạng thái cũ từ bảng này. Timestamp event và identity ID không xác định thứ tự commit giữa transaction; không dùng chúng để tuyên bố thứ tự/replay đã đảm bảo. Lưu timestamp server cũng không xác định thứ tự thực tế của dữ liệu gửi bù: nhận diện boot/sequence, dữ liệu trễ, replay và chính sách reorder **chưa chốt**. Mẫu trễ không được tự ý đảo trạng thái hiện tại.

## 6. Hợp đồng event cần chốt

Tài liệu triển khai cũ mô tả `granary/<node_id>/telemetry` QoS 0 không retain, `status` QoS 1 retained (online và LWT offline), `event` QoS 1 không retain. Đây là cơ sở tích hợp, cần kiểm chứng cấu hình thực tế. Trước khi triển khai phải chốt schema/version, danh tính node so với topic, event ID và boot ID/sequence, loại/nguyên nhân, chuyển trạng thái, sensor cụ thể, warmup, giá trị hợp lệ, đơn vị, timestamp và retry. Đặc biệt cần event bắt đầu/kết thúc cho từng nguyên nhân hoặc quy tắc tương quan rõ ràng; `NORMAL/WARNING/ALARM` tổng quát không đủ. Chốt quyền publish/subscribe, kích thước, validate và xử lý event không biết phiên bản.
