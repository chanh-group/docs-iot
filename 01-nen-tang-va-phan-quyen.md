# Phase 1 — Nền tảng, session và phân quyền

## Mục tiêu

Dựng nền `iot-new`, cho admin quản lý user, node và quyền; user đăng nhập và chỉ thấy node được cấp. `rbac-iot` chỉ dành cho admin, giao tiếp với backend qua HTTP.

## Phạm vi

- Khởi tạo Bun, ElysiaJS, PostgreSQL, Drizzle, cấu hình môi trường và migration.
- Có đúng **một admin** được cấu hình bằng `admin_username` và `admin_password` trong môi trường. Password trong `.env` là bản rõ; khi lưu database phải hash bằng Argon2. Không commit `.env`, không log password hoặc hash.
- Dùng cấu hình Argon2 nhẹ phù hợp tài nguyên, nhưng phải đo thực tế và không hạ thấp tùy tiện. Cần chốt chính sách đồng bộ khi đổi username/password trong `.env` và xử lý session cũ trước khi triển khai.
- Admin có quyền quản lý user và mật khẩu, tạo/quản lý node và gán hoặc thu hồi user–node. Ưu tiên các thao tác cần thiết cho IoT, không mở rộng hệ thống tài khoản không cần thiết.
- User đăng nhập app và lấy danh sách node đã được cấp. User có quyền đổi mật khẩu, nhưng triển khai chức năng này có thể được ưu tiên sau các luồng IoT chính.
- Xác thực dùng session truyền thống lưu trong PostgreSQL, không JWT. Android gửi session token qua `Authorization: Bearer <token>`; web dùng cùng cơ chế session, cách truyền cookie hay Bearer cho web cần chốt khi tích hợp.
- Token phải khó đoán, được bảo vệ khi lưu và truyền; session có thời hạn, có thể thu hồi, không ghi token vào log. Kiểm tra session và quyền ở mọi API cần bảo vệ; web admin và API admin chỉ cho admin.
- Bảng dữ liệu tối thiểu theo nghiệp vụ: tài khoản, session, node, quan hệ user–node; schema chi tiết và chính sách xóa/khóa được chốt khi thiết kế migration.

## Ranh giới quyền

- Admin gán user vào node theo quan hệ nhiều-nhiều; user chỉ được đọc và thao tác trên node được gán. Khi thu hồi quyền, xóa mọi session của user trong cùng transaction để buộc đăng nhập lại; sau đó node đã thu hồi không còn trong danh sách.
- HTTP kiểm tra quyền phía backend, không dựa vào danh sách node phía client.
- MQTT cần cơ chế xác thực và ACL theo user/node tương ứng với phân quyền trong DB. Khi gán, thu hồi hoặc khóa user phải cập nhật quyền MQTT; thời điểm có hiệu lực và cách ngắt kết nối đang hoạt động cần chốt theo broker. Không coi việc ẩn UI là kiểm soát quyền.
- Broker, cơ chế cấp credential và đồng bộ ACL **chưa được chốt**. Không đưa mật khẩu broker dùng chung hoặc secret backend vào app.

## Hoàn thành khi

- Admin đăng nhập được vào `rbac-iot`; user thường không gọi được chức năng admin.
- Admin tạo user/node, gán và thu hồi quyền; user chỉ lấy được node được cấp qua HTTP.
- Session sai, hết hạn hoặc đã thu hồi bị từ chối; mật khẩu được hash và bí mật không xuất hiện trong log.
- Có test cho đăng nhập, session, quyền admin và truy cập node; migration chạy được trên database mới.
