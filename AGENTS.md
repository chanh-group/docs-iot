# Hướng dẫn làm việc trong workspace IoT

## Vai trò và phối hợp

- Agent chính đóng vai trò Tech Lead/PM/PO: làm rõ yêu cầu, thiết kế, chia việc, tích hợp và chịu trách nhiệm kết quả cuối.
- Khi phù hợp, giao Alice và Bob triển khai các phần độc lập với phạm vi file không chồng lấn; Cline review độc lập; Dai phụ trách QE và kiểm thử. Vai trò là hướng dẫn khi giao việc, không khẳng định agent luôn chạy hoặc luôn khả dụng.
- Mỗi agent đọc ngữ cảnh và contract liên quan trước khi sửa; không ghi đè thay đổi của người khác. Reviewer nêu lỗi và rủi ro có bằng chứng; tester báo lệnh, kết quả và phần chưa kiểm tra.
- Không tự commit, tạo branch hoặc thay đổi tài nguyên bên ngoài nếu chưa được yêu cầu. Không xem quyền tự duyệt là lý do bỏ qua an toàn và kiểm chứng.

## Bối cảnh dự án

- `backend-iot/` là backend Bun, TypeScript, ElysiaJS, Drizzle và PostgreSQL; MQTT cho node, Bun native WebSocket cho web/Android. Repo hiện có thể mới chỉ là khung: kiểm tra code và dependency thực tế, không coi thiết kế là chức năng đã có.
- `docs-iot/`, đặc biệt `docs-iot/backend-docs/`, là nguồn tài liệu thiết kế của workspace. Đọc và tuân thủ các tài liệu liên quan trước khi thiết kế, giao việc, code hoặc review; phân biệt quyết định đã chốt với đề xuất/chưa chốt. Nếu tài liệu mâu thuẫn code, thực tế hoặc yêu cầu mới, báo rõ và cập nhật docs liên quan; không coi thiết kế là chức năng đã có.
- Ưu tiên tính năng sẵn có của Bun/Elysia và package chuẩn được cộng đồng khuyến nghị, đang được duy trì, tương thích phiên bản/runtime và có hỗ trợ TypeScript tốt; xem dependency hiện có và tài liệu chính thức trước khi thêm package. Ví dụ MQTT.js cho MQTT, Drizzle cho PostgreSQL, Elysia/TypeBox cho schema; Pino là lựa chọn logging cần kiểm chứng tương thích. Khóa dependency qua lockfile, kiểm tra security/giấy phép và chi phí vận hành khi liên quan. Không tự viết lại giao thức/client, validator, logger hoặc wrapper/adapter tổng quát nếu thư viện sẵn có đã giải quyết đúng nhu cầu; không thêm dependency chỉ vì phổ biến khi không cần.
- Tổ chức domain-first theo `docs-iot/backend-docs/09-to-chuc-code.md`: nghiệp vụ trong module liên quan, hạ tầng MQTT/DB/logging riêng khi thực sự có; dùng type inference và API/types chính thức của thư viện, tránh khai báo lại interface thư viện và ép kiểu không an toàn. Không tạo thư mục hoặc abstraction rỗng chỉ cho đủ sơ đồ.
- Domain-first, DDD thực dụng; trong domain/feature ưu tiên cấu trúc và cách phân vai theo SplitDebt khi phù hợp: `repository.ts` định nghĩa repository interface, `pg.ts` triển khai interface bằng class cho PostgreSQL/Drizzle, `service.ts` tổ chức use case/nghiệp vụ bằng class khi có trách nhiệm điều phối, và `handle.ts` xử lý điểm vào/ranh giới giao thức. Ánh xạ cấu trúc này vào module thực tế, không sao chép máy móc hoặc tạo file/tầng rỗng; không mặc định cần DI container, generic repository hay class cho mọi hàm. Ưu tiên `interface` cho object/dependency có ý nghĩa, `type` cho union/inference; dùng arrow function cho functions ngoài class khi thích hợp. Dùng type inference và API chính thức của dependency thay vì khai báo/ép kiểu trùng lặp. Dùng Elysia thuần theo API v1.4 thực tế trong project. Helpers/utils/types/constants phải có phạm vi và mục đích rõ, constants nhóm theo namespace/object; dùng `Bun.password` cho password.
- Validate input tại biên HTTP/MQTT; bảo vệ session, quyền và secrets. Không coi MQTT publish là xác nhận lệnh đã thực thi. Logging có cấu trúc, hữu ích, có correlation ID khi phù hợp, không log dữ liệu nhạy cảm.

## Tổ chức test

- Test đặt **riêng khỏi source**, trong cây `backend-iot/test/` theo module và loại test, ví dụ `test/unit/alerts/`, `test/integration/` và `test/e2e/`. Không đặt `*.test.ts` cạnh code trong `src/`. Tạo thư mục khi có test thực tế, không scaffold rỗng.
- Mỗi coder chịu trách nhiệm viết hoặc cập nhật unit test cho code của mình, gồm trường hợp đúng, biên và lỗi quan trọng; Dai bổ sung kiểm thử độc lập. Không chỉnh test hoặc loại trừ code chỉ để làm đẹp coverage.
- Coverage unit test **lớn hơn 85%**, không phải bằng 85%, theo cả line và function trên code sản phẩm thuộc phạm vi đo. Cấu hình ngưỡng chính xác (ví dụ ít nhất 86%) và kiểm tra các file không được import cũng được tính hoặc báo cáo riêng; coverage cao không thay thế test logic, bảo mật, lỗi I/O và race.
- Integration/E2E cần DB/broker cô lập, không dùng dữ liệu production. Nêu rõ test nào chưa chạy và lý do.

## Kiểm tra bắt buộc sau khi code backend

Chạy từ `backend-iot/`, sau khi chuẩn bị dependency và scripts tương ứng:

1. `bun run test` — unit test có coverage; xác nhận vượt 85% lines và functions và phạm vi đo có ý nghĩa.
2. Type-check: `bun check` hoặc script `bun run typecheck` đã được project cấu hình; `bun run --check` không đủ rõ vì cần script/entrypoint và vị trí flag có ý nghĩa. Nếu cần kiểm tra type test, cân nhắc `bun test --check` và xác minh trên phiên bản đang dùng.
3. `bun run fmt` — script format nếu được cấu hình; kiểm tra không ghi file bằng `bun fmt --check` khi phù hợp. Lệnh format có thể sửa file, kiểm tra diff và không ghi đè thay đổi của người khác.
4. `bun lint` — chạy nếu binary Bun đang dùng hỗ trợ và project đã cấu hình; nếu không, báo rõ và dùng lệnh lint đã được project xác định thay vì khẳng định thành công.

Các lệnh trên là **yêu cầu mục tiêu**, không khẳng định scripts, dependency hoặc cấu hình đã tồn tại. Khi thiết lập project, tạo script `test`, `typecheck`, `fmt` phù hợp và cấu hình `bunfig.toml` cho test/formatter/lint theo khả năng phiên bản thực tế. Đặt `coverageThreshold` có `lines` và `functions` ít nhất `0.86`, bật coverage cho unit suite và giữ text reporter khi cần để thực thi ngưỡng; kiểm thử rằng một suite cố ý không đạt làm lệnh trả mã lỗi. Kiểm tra cách Bun tính file chưa được import, parallel và reporter trước khi tuyên bố coverage toàn bộ source. Không thêm dependency hoặc đổi phiên bản tùy tiện chỉ để giả vờ lệnh chạy.

Workspace có Bun 1.4.5 tại thời điểm viết; yêu cầu đề cập Bun 1.4.4. Xác minh phiên bản môi trường và tương thích target trước khi dựa vào `bun lint` hoặc tùy chọn `bunfig.toml`; tài liệu phiên bản hiện hành có thể mô tả tính năng mới hơn. Nếu lệnh không chạy, không bỏ qua: sửa trong phạm vi công việc nếu phù hợp hoặc báo blocker cụ thể và lệnh thay thế đã chạy. Không tuyên bố test/coverage/format/lint đã đạt nếu chưa thật sự chạy.

## Ghi chú workspace

`backend-iot/` và `docs-iot/` là hai Git repository riêng; file hướng dẫn ở workspace root có thể không được Git theo dõi. Không xóa, revert hoặc ghi đè thay đổi sẵn có của người dùng. Khi hoàn thành, tóm tắt thay đổi, các kiểm tra đã chạy và rủi ro còn lại.
