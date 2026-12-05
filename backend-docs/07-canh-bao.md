# 07. Cảnh báo và điều khiển an toàn

> **Trạng thái:** tài liệu thiết kế/hợp đồng; không phải bằng chứng triển khai hay deployment. Rule humidity phía backend đã được chốt và lát cắt lưu DB đang được triển khai; các loại alert khác và contract firmware/client còn chờ xác nhận. Quyết định mới trong tài liệu này thay thế phần Zalo của tài liệu triển khai cũ.

## 1. Phạm vi và trách nhiệm

Hệ thống dự kiến có 5–10 node, trong đó 2 node thật; telemetry mỗi 10 giây bằng hằng số. Firmware điều khiển quạt và buzzer tại chỗ ngay cả khi mất mạng. Backend Bun/Elysia nhận MQTT qua Mosquitto, lưu PostgreSQL bằng Drizzle, đánh giá quy tắc và có thể phát thay đổi hệ thống cho app Android qua WebSocket khi app đang chạy và kết nối. Riêng danh sách và ACK alert chỉ qua REST, không có cập nhật realtime/WebSocket; client tải lại danh sách khi cần. App đóng: push **chưa chốt**, không cam kết thông báo nền hay giao hàng. App phải tải lại trạng thái/lịch sử từ API sau kết nối lại. Không dùng Zalo.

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

Backend đang được chỉnh để ghi `humidity_high` trong cùng transaction DB với reading: khi `sensor_ok=true`, dùng rule humidity ở trên; khi `sensor_ok=false`, không mở hoặc hồi phục alert. Đây là trạng thái công việc đang triển khai, chưa khẳng định migration đã áp dụng, service đã chạy/deployed, hay có API/UI/WebSocket để đọc hoặc ack alert. MQTT telemetry hiện không cung cấp cam kết giao đủ mọi mẫu.

## 3. Một sự cố, một cảnh báo

Backend là nguồn sự thật cho vòng đời cảnh báo; firmware event là bằng chứng bổ sung, không tự tạo một cảnh báo thứ hai cho cùng node, loại và đợt sự cố. Đề xuất khóa tương quan `(node_id, alert_type)` cho mỗi sự cố đang hoạt động; ánh xạ event firmware sang loại cụ thể **chưa chốt**. Event `ALARM` tổng quát không đủ để kết luận gas hay nhiệt độ: lưu event thô, chỉ tương quan khi có nguyên nhân đáng tin cậy; không tự bịa loại hoặc bỏ qua nguy hiểm.

Đề xuất xử lý trong transaction DB, có ràng buộc unique phù hợp cho tối đa một alert chưa resolved theo khóa trên; upsert/khóa và thử lại khi xung đột để telemetry, event và worker đồng thời không tạo bản ghi trùng. Lưu thời điểm nhận server, nguồn, giá trị/bằng chứng và thay đổi trạng thái. QoS 1 có thể giao lặp: event cần ID ổn định qua retry và phạm vi ID/boot; nếu chưa có ID, không thể bảo đảm loại trùng chính xác. Telemetry QoS 0 có thể mất; không hứa có đủ mọi lần vượt ngưỡng.

Chống spam: chỉ phát thông báo khi mở, ack, resolve hoặc thay đổi quan trọng đã được định nghĩa; không phát lại mỗi mẫu vượt ngưỡng. Ngưỡng nhắc lại, thời gian debounce/cooldown, thay đổi mức độ và hành vi khi dao động **chưa chốt**. Hysteresis không thay thế cơ chế loại trùng. Sau resolve, một lần vượt mới tạo sự cố mới; lưu đầy đủ lịch sử thay vì ghi đè sự cố cũ.

## 4. Vòng đời và đồng thời

- `open`: sự cố đang xảy ra, chưa xác nhận.
- `ack`: người dùng đã xác nhận đã thấy, không có nghĩa là đã xử lý hay điều kiện đã hết. Lưu người xác nhận và thời điểm.
- `resolved`: điều kiện hồi phục đã được xác nhận theo quy tắc. Có thể chuyển từ `open` hoặc `ack`; lưu thời điểm và lý do. Điều kiện lỗi/mất dữ liệu không tự resolve.

Hợp đồng thiết kế slice đầu API alert đã được duyệt: cả danh sách và ACK chỉ dành cho admin; user-scoped alert access là thiết kế tương lai, chưa triển khai. ACK chỉ chuyển `open` → `ack`. ACK lặp trên alert `ack` thành công idempotent và giữ actor/thời điểm ACK đầu tiên; ACK alert `resolved` trả `409 Conflict`. ACK và resolve vẫn phải kiểm tra trạng thái hiện tại trong transaction/cập nhật có điều kiện, không đưa `resolved` trở lại `ack`. Không phát ACK/alert list updates realtime qua WebSocket; client lấy danh sách qua REST và tải lại khi cần. Việc mở lại thủ công và biểu diễn lịch sử chuyển trạng thái **chưa chốt**. Hợp đồng này là thiết kế, không chứng minh API hay cơ chế DB đã được triển khai.

## 5. Trạng thái quan sát, thứ tự và khởi động lại

Chu kỳ telemetry đã chốt là 10 giây bằng hằng số. Backend chỉ quan sát được telemetry sau khi SUBACK subscription telemetry thành công; trước mốc đó và trong reconnect/resubscribe, connection close hoặc offline, freshness là `unknown`. Khi subscription được xác nhận còn hiệu lực, quá 30 giây kể từ telemetry hợp lệ gần nhất theo thời gian nhận server thì trạng thái quan sát là `stale`; điều này không chứng minh node offline và không tự quyết định tạo alert. Node chưa từng có telemetry hợp lệ phải phân biệt riêng (`no_telemetry`), kể cả khi subscription chưa sẵn sàng. Lát cắt freshness trong `GET /api/nodes` được implement trong thay đổi backend tương ứng và đã có unit/integration tests; điều này không khẳng định đã deploy. Các semantics REST này không đồng nghĩa có alert hoặc WebSocket status. Khi backend nối lại broker, cần đối soát trạng thái theo telemetry mới; retained status cũ không tự chứng minh node hiện sống. Payload status, LWT, MQTT session, grace khi khởi động và cách phân biệt status cũ với kết nối mới **chưa chốt**. Các trạng thái freshness ngoài API/UI/DB, cũng như định nghĩa telemetry hợp lệ ngoài lát cắt hiện tại, vẫn cần thiết kế.

Sau restart, đọc alert chưa resolved, cấu hình và thời điểm nhận đã lưu từ DB, subscribe lại và đối soát với dữ liệu mới; không tạo lại alert chỉ vì khởi động. Không resolve chỉ từ việc thiếu event hoặc nhận lại retained status. Nếu DB/broker chưa sẵn sàng, báo lỗi/sức khỏe suy giảm và thử kết nối lại; không giả vờ dữ liệu đã được lưu. Lưu timestamp server giúp tránh phụ thuộc đồng hồ ESP32 nhưng không xác định thứ tự thực tế của dữ liệu gửi bù: nhận diện boot/sequence, dữ liệu trễ, replay và chính sách reorder **chưa chốt**. Mẫu trễ không được tự ý đảo trạng thái hiện tại.

## 6. Hợp đồng event cần chốt

Tài liệu triển khai cũ mô tả `granary/<node_id>/telemetry` QoS 0 không retain, `status` QoS 1 retained (online và LWT offline), `event` QoS 1 không retain. Đây là cơ sở tích hợp, cần kiểm chứng cấu hình thực tế. Trước khi triển khai phải chốt schema/version, danh tính node so với topic, event ID và boot ID/sequence, loại/nguyên nhân, chuyển trạng thái, sensor cụ thể, warmup, giá trị hợp lệ, đơn vị, timestamp và retry. Đặc biệt cần event bắt đầu/kết thúc cho từng nguyên nhân hoặc quy tắc tương quan rõ ràng; `NORMAL/WARNING/ALARM` tổng quát không đủ. Chốt quyền publish/subscribe, kích thước, validate và xử lý event không biết phiên bản.
