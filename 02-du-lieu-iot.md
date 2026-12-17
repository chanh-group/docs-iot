# Phase 2 — Dữ liệu IoT

## Mục tiêu

Nhận dữ liệu định kỳ từ node qua MQTT, backend chạy trên Raspberry Pi cùng LAN với firmware, lưu bền vững vào PostgreSQL cloud và cho Android truy vấn qua HTTP. Không dùng MQTT để đẩy trực tiếp telemetry chưa lưu cho app. MQTT hiện không dùng TLS theo quyết định cho môi trường LAN.

## Luồng dữ liệu

1. Node publish telemetry qua MQTT, mặc định mỗi **10 giây**.
2. Backend nhận, xác thực nguồn theo khả năng broker, kiểm tra topic/payload và node đã đăng ký; bản tin không hợp lệ bị từ chối và ghi log phù hợp.
3. Backend lưu dữ liệu vào PostgreSQL. Chỉ dữ liệu đã lưu thành công mới được trả về client qua HTTP.
4. Android dùng session và gọi HTTP để lấy dữ liệu của node user được cấp quyền. `rbac-iot` dùng HTTP cho nhu cầu quản trị; có thể polling hoặc long polling nếu cần, không WebSocket.

Tên topic, payload, danh sách cảm biến, đơn vị đo, giới hạn giá trị và cách xác định sensor stale **chưa chốt**; cần thống nhất với firmware trước khi triển khai. Không tự tạo node từ telemetry. Thời điểm đo và thời điểm backend nhận cần được định nghĩa trong contract; không giả định đồng hồ node chính xác. Không coi telemetry cũ là trạng thái cảm biến hiện tại nếu chưa có quy tắc stale.

## Chu kỳ gửi

- User được cấp quyền có thể cấu hình chu kỳ gửi cho node: số giây từ **5 đến 30**, mặc định **10**.
- Backend kiểm tra quyền và giới hạn; thay đổi được lưu và chuyển xuống node. Phương thức chuyển cấu hình, phản hồi áp dụng thành công và trạng thái khi node offline cần chốt với firmware.
- Không coi cấu hình đã lưu hoặc đã gửi là bằng chứng node đã áp dụng. Retained status/config trên MQTT không bảo đảm node đã nhận hoặc áp dụng cấu hình; phản hồi xác nhận và trạng thái cần chốt với firmware. App phải phân biệt trạng thái nếu cần hiển thị.

## Truy vấn và lưu trữ

- Lưu dữ liệu **vĩnh viễn**, không tự xóa theo tuổi dữ liệu.
- Chỉ cho truy vấn dữ liệu trong **6 tháng gần nhất**, kể cả khi dữ liệu cũ hơn vẫn còn trong DB. Kiểm tra giới hạn ở backend.
- Người dùng được chọn khoảng thời gian; mỗi lần truy vấn tối đa **một tháng lịch**. Ý nghĩa chính xác của giới hạn này (một tháng tính từ ngày bắt đầu hay chỉ trong cùng tháng lịch), múi giờ và xử lý ngày cuối tháng **cần chốt** trước khi triển khai.
- Phân trang hoặc giới hạn kết quả để truy vấn có giới hạn tài nguyên; định dạng tham số và thứ tự kết quả sẽ được chốt trong HTTP contract.
- Mất kết nối MQTT có thể làm thiếu dữ liệu; không yêu cầu retry hoặc gửi bù. Không tuyên bố lịch sử đầy đủ khi bản tin chưa được lưu.

## Hoàn thành khi

- Telemetry hợp lệ từ node được đăng ký được lưu; payload sai và node lạ không tạo dữ liệu hợp lệ.
- App chỉ đọc được dữ liệu đã lưu của node được cấp quyền; bản ghi ngoài cửa sổ 6 tháng và khoảng vượt giới hạn tháng bị từ chối theo quy tắc đã chốt.
- Cấu hình 5 và 30 giây được chấp nhận; giá trị ngoài khoảng bị từ chối. Có test quyền, validation, lưu/truy vấn và trường hợp DB hoặc broker mất kết nối.
