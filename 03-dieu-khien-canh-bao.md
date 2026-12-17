# Phase 3 — Điều khiển và cảnh báo

## Mục tiêu

Android có thể gửi lệnh trực tiếp tới node qua MQTT; node gửi cảnh báo realtime trực tiếp tới app qua MQTT theo best effort. Backend chạy trên Raspberry Pi cùng LAN với firmware, ghi nhận sự kiện lệnh và lưu lịch sử cảnh báo khi nhận được vào PostgreSQL cloud. MQTT hiện không dùng TLS theo quyết định cho môi trường LAN. Các thao tác cơ bản cũng có thể dùng HTTP; không WebSocket.

## Điều khiển node

1. User đăng nhập, app chỉ được thao tác với node đã được cấp quyền.
2. App publish lệnh MQTT trực tiếp tới node. Nếu giữ kết nối app trực tiếp, broker phải xác thực client và áp dụng ACL theo topic để giới hạn app ở node user được cấp quyền; node chỉ nhận lệnh từ topic hợp lệ.
3. Backend subscribe sự kiện lệnh để biết lệnh đã xảy ra và lưu thông tin cần thiết. Backend không nằm trên đường truyền trực tiếp nên không thể chặn app gửi lệnh thẳng tới broker. Relay qua backend là một lựa chọn nếu cần backend kiểm tra trước lệnh, nhưng chưa chốt.
4. Trạng thái thực thi cần dựa trên phản hồi node, không mặc định lệnh gửi thành công là đã thực thi. Tên lệnh, payload, mã sự kiện và phản hồi node cần chốt với firmware.

Chấp nhận mất lệnh hoặc sự kiện khi mất kết nối, không yêu cầu retry. Nếu backend không nhận được sự kiện khi offline thì lịch sử có thể thiếu; không khẳng định backend luôn biết mọi lệnh. Phải kiểm tra thu hồi quyền có hiệu lực cả với phiên MQTT đang kết nối theo cơ chế broker được chọn.

## Cảnh báo

- Node publish cảnh báo qua MQTT; app subscribe trực tiếp để hiển thị realtime theo best effort, backend subscribe độc lập để lưu lịch sử cảnh báo. Không yêu cầu retry khi không nhận hoặc không lưu được.
- Khi app kết nối trực tiếp, broker cần xác thực và ACL để chỉ cho app subscribe cảnh báo của node có quyền; ACL cũng cần ngăn node giả mạo node khác. Backend xác thực nguồn khi lưu nhưng không thể chặn truy cập trực tiếp của app tới broker. Relay qua backend là lựa chọn thay thế, chưa chốt.
- App lấy lịch sử đã lưu qua HTTP theo quyền node. Loại cảnh báo, payload, thời gian, xử lý trùng và có cần xác nhận/đóng cảnh báo hay không **chưa được chốt**.
- App và backend nhận MQTT độc lập, nên app có thể hiển thị cảnh báo trước khi backend lưu hoặc khi backend không lưu được. Đây là best effort, không bảo đảm lưu trước khi hiển thị. Nếu cần backend làm relay, đó là phương án có thể cân nhắc nhưng chưa chốt.

## Nhận thông báo khi chạy nền

App nhận cảnh báo trực tiếp qua MQTT là best effort: không bảo đảm khi Android mất mạng hoặc hệ điều hành dừng app, và sự kiện có thể mất. Cần kiểm thử trên thiết bị thật ở foreground, background và sau khi app bị dừng. Nếu foreground/background không đáp ứng, phương án backend về sau chưa chốt. Webhook/WebSocket không tự đánh thức app bị hệ điều hành dừng; không thêm các kênh này vào phạm vi hiện tại.

## Hoàn thành khi

- User có quyền gửi lệnh tới node; user không có quyền bị broker từ chối. Backend ghi nhận được sự kiện khi đang kết nối; node phản hồi trạng thái theo contract đã chốt.
- App đang kết nối nhận và hiển thị cảnh báo; backend lưu và cho truy vấn lịch sử theo quyền. Kiểm thử cả cảnh báo không hợp lệ và thu hồi quyền.
- Kiểm thử mất kết nối app, backend, node và broker; ghi rõ sự kiện có thể mất. Kiểm thử Android background và báo cáo giới hạn thực tế, không tuyên bố giao nhận bảo đảm khi chưa có giải pháp đáp ứng.
