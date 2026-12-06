# 9. Tổ chức code: DDD thực dụng với Elysia và TypeScript

## Mục tiêu và phạm vi

Tài liệu này là **định hướng đề xuất**, không phải danh sách đầy đủ chức năng đã triển khai. `backend-iot/` hiện dùng Bun, Elysia và Drizzle; có các module nghiệp vụ cùng hạ tầng DB, MQTT, logging, realtime và push trong source. Composition root `index.ts` nối telemetry MQTT ingestion vào runtime; MQTT consumer hiện chỉ subscribe telemetry. Push routes và worker được mount/chạy khi cấu hình đồng thời `FCM_PROJECT_ID` và `FCM_TOKEN_ENCRYPTION_KEY`; nếu không, worker không chạy dù alert transitions vẫn enqueue task pending. Các chi tiết implementation và giới hạn vận hành cần được đối chiếu theo source hiện tại; source không chứng minh đã deploy hoặc FCM live hoạt động. Tên file và cách chia module có thể điều chỉnh khi triển khai, không tạo sẵn thư mục rỗng chỉ để giống sơ đồ.

Ưu tiên tổ chức theo **nghiệp vụ** (domain-first) và ánh xạ cách phân vai feature của SplitDebt khi phù hợp. Dùng class ở những vai trò có trách nhiệm rõ, như service điều phối nghiệp vụ và PostgreSQL adapter; không áp đặt class, kế thừa hay framework DI cho mọi trường hợp. SOLID là công cụ để giảm phụ thuộc và làm code dễ thay đổi, không phải lý do tạo thêm tầng.

## Nguyên tắc chính

1. **Nghiệp vụ trước kỹ thuật:** code về node, reading, cảnh báo và tài khoản được tìm thấy theo tính năng; không gom toàn bộ controller/service/repository của hệ thống vào ba thư mục lớn.
2. **Elysia thuần ở ranh giới HTTP:** dùng plugin, route, schema, lifecycle và context của Elysia; không bọc Elysia trong controller framework tự viết. Elysia dùng `new Elysia()` để khởi tạo plugin là bình thường, không mâu thuẫn với việc tránh OOP hóa nghiệp vụ.
3. **Tách rule khỏi I/O:** rule tính cảnh báo nhận input và trả output; không query DB, publish MQTT hoặc đọc biến môi trường trong rule. Không cố biến I/O thành hàm thuần.
4. **Interface cho hợp đồng có ý nghĩa:** ưu tiên `interface` cho object shape và dependency/port; dùng `type` cho union, intersection, mapped/inferred type. Không tạo interface cho từng hàm hoặc mọi repository chỉ để đủ mẫu.
5. **Dependency tường minh:** nối dependency tại composition root và phụ thuộc vào contract có ý nghĩa; không cần container DI, decorator hay singleton ẩn. Không đưa đối tượng DB/Elysia vào domain rule.
6. **Một nguồn sự thật cho validation:** dùng cơ chế schema tương thích Elysia ở HTTP và validate MQTT riêng tại ranh giới. Tận dụng type inference khi có thể; tránh khai báo hai schema giống hệt nhau rồi để chúng lệch. Contract HTTP và MQTT khác nhau thì không ép dùng chung.
7. **Phân vai feature theo nhu cầu:** ưu tiên `repository.ts` làm repository interface, `pg.ts` triển khai interface bằng class cho PostgreSQL/Drizzle, `service.ts` làm class điều phối use case/nghiệp vụ, và `handle.ts` làm điểm vào/ranh giới giao thức, khi các trách nhiệm đó hiện diện. Không tạo file/tầng rỗng hoặc abstraction chỉ để khớp sơ đồ; với feature rất nhỏ có thể gộp phần đơn giản. Không cần generic repository hay class cho mọi hàm.
8. **Type/model theo nguồn sự thật:** ưu tiên suy luận kiểu từ schema Drizzle và schema Elysia/TypeBox (ví dụ `typeof table.$inferSelect`, `typeof table.$inferInsert`, `typeof schema.static`) thay vì khai báo lại các shape tương đương. Chỉ định nghĩa type/interface riêng cho contract hoặc model nghiệp vụ có ý nghĩa; không để kiểu DB tự động trở thành response API nếu khác contract.
9. **Quy ước code mới:** ưu tiên arrow function, nhất quán với ngữ cảnh và API thư viện; không đổi code cũ chỉ để đổi kiểu khai báo. Gom hằng số liên quan theo feature vào object/namespace dễ tìm, tránh một danh sách hằng số toàn cục không phân nhóm.

## Ngôn ngữ nghiệp vụ và ranh giới

| Module | Trách nhiệm | Không chịu trách nhiệm |
|---|---|---|
| `auth` | Đăng nhập, session, quyền và quản lý tài khoản theo chính sách đã chốt; dùng `Bun.password.hash()`/`Bun.password.verify()` cho mật khẩu | Cấp quyền MQTT trực tiếp nếu chưa có quy trình vận hành |
| `nodes` | Danh tính node, đăng ký, trạng thái và cấu hình/ngưỡng | Tự điều khiển phần cứng thay firmware |
| `readings` | Ingest telemetry hợp lệ, đọc latest/lịch sử | Xem bản tin QoS 0 là chắc chắn không mất |
| `alerts` | Rule, vòng đời, chống trùng và xác nhận cảnh báo | Coi ack của người dùng là nguy hiểm đã hết |
| `commands` | Kiểm tra quyền/lệnh, lưu audit và publish MQTT | Coi publish thành công là node đã thực thi |

Các module là **ranh giới code thực dụng**, chưa khẳng định từng module là bounded context độc lập. `thresholds` có thể nằm trong `nodes` ở giai đoạn đầu. Tách riêng khi thật sự phức tạp. Định nghĩa khái niệm dùng chung trong domain phù hợp; tránh tạo `shared` chứa toàn bộ logic.

## Tổ chức file trong feature

Ưu tiên cách phân vai file theo feature ở repo SplitDebt: `handle.ts` cho điểm vào/ranh giới giao thức, `service.ts` cho class điều phối use case/nghiệp vụ, `repository.ts` định nghĩa repository interface, `pg.ts` cho class adapter PostgreSQL/Drizzle implements interface đó, `schema.ts` cho schema runtime tại biên, và `dto/` cho DTO có contract riêng. Ánh xạ theo trách nhiệm và cấu trúc module thực tế; chỉ tạo file khi có trách nhiệm thực, gộp phần đơn giản và không tạo file/thư mục rỗng.

Đặt helper, utility, type và constant gần feature/phạm vi sử dụng. Mỗi helper/utility phải có mục đích cụ thể, không biến `utils.ts` thành nơi gom code tùy tiện; chỉ đưa type riêng khi biểu đạt contract/model có ý nghĩa thay vì lặp kiểu suy luận từ schema/API. Nhóm constants liên quan trong object/namespace có tên rõ ràng, tránh kho constants toàn cục. Ưu tiên arrow function cho functions ngoài class khi thích hợp; dùng type inference và API chính thức của thư viện để tránh khai báo/ép kiểu trùng lặp. Dùng cấu trúc SplitDebt làm ưu tiên phân vai, không sao chép máy móc; không thêm abstraction khi chưa có trách nhiệm thực.

## Cấu trúc gợi ý

```text
backend-iot/
├── src/
│   ├── index.ts                  # khởi động, xử lý shutdown
│   ├── app.ts                    # composition root: nối plugin và dependency
│   ├── config.ts                 # đọc và validate cấu hình khi khởi động
│   ├── modules/
│   │   ├── auth/                 # session, account, quyền
│   │   ├── nodes/
│   │   ├── readings/
│   │   │   ├── readings.routes.ts
│   │   │   ├── ingest-reading.ts
│   │   │   └── readings.repository.ts
│   │   ├── alerts/
│   │   │   ├── alert-rules.ts    # nghiệp vụ thuần
│   │   │   └── alerts.repository.ts
│   │   └── commands/
│   ├── infrastructure/
│   │   ├── db/                   # kết nối Drizzle, schema và migration
│   │   ├── mqtt/                 # kết nối, subscribe, parse topic, dispatch
│   │   ├── logging/              # structured logging và context
│   │   └── websocket/            # xác thực kết nối, gửi theo quyền
│   └── shared/                   # chỉ đặt code thật sự dùng chung
├── test/
│   ├── unit/                     # test theo module, tách khỏi src
│   ├── integration/              # DB/broker cô lập khi cần
│   └── e2e/
├── package.json
└── Dockerfile
```

Đây là ví dụ định hướng, không bắt buộc tạo tất cả file hay thư mục rỗng. Mọi test đặt dưới `test/`, không đặt cạnh source; coverage unit phải lớn hơn 85% cho cả lines và functions theo `IoT/AGENTS.md`. Khi một file lớn, tách theo use case hoặc theo domain rule/I/O. Không đặt mọi logic vào `utils.ts` hay `shared/`. Repository nằm cạnh module để dễ tìm; hạ tầng DB chung chỉ quản lý kết nối/schema, không được import ngược vào domain rule. Một module khác nên dùng hàm/use case hoặc contract công khai của module thay vì truy cập trực tiếp file nội bộ; không dựng package/public API phức tạp khi chưa cần.

## Hướng phụ thuộc

```text
HTTP route / MQTT handler / WebSocket
                ↓
        Use case / hàm điều phối
           ↓             ↓
     Domain rule     Port (interface khi cần)
                           ↑
                    Adapter Drizzle / MQTT
```

- Route và handler làm việc với giao thức: validate, xác thực, phân quyền, chuyển lỗi sang response/event. Không nhét SQL hay toàn bộ rule vào route.
- Use case điều phối các bước và transaction; phụ thuộc các thao tác cần thiết thay vì chi tiết HTTP.
- Domain rule là hàm/kiểu không phụ thuộc Elysia, MQTT, Drizzle hay environment.
- Adapter hiện thực I/O; composition root tạo và nối dependency thực tế.
- Không import từ adapter lên domain; không truy cập bảng nội bộ module khác một cách tùy tiện. Nếu transaction phải cập nhật nhiều bảng/module, định nghĩa ranh giới transaction và thao tác cần thiết rõ ràng tại use case; không giả định nhiều lời gọi repository tự động atomic.

## Ví dụ rule thuần

Ví dụ minh họa cách viết, **không phải toàn bộ rule sản phẩm**. Ngưỡng, hysteresis cho nhiệt/khí, MQ-2 warm-up, độ tin cậy sensor và thứ tự xử lý event/telemetry cần theo [quy tắc cảnh báo](07-canh-bao.md) và contract firmware đã thống nhất.

```ts
// modules/alerts/alert-rules.ts
export interface TemperatureRuleInput {
  temperature: number;
  tempAlarm: number;
}

export type TemperatureCondition = 'normal' | 'high';

export function evaluateTemperature(
  input: TemperatureRuleInput,
): TemperatureCondition {
  return input.temperature > input.tempAlarm ? 'high' : 'normal';
}
```

Hàm trả về **điều kiện tức thời**, không tự tạo hoặc resolve alert, không suy ra rằng sensor hợp lệ. Rule đầy đủ có thể cần trạng thái cũ để áp dụng hysteresis. Validate số hữu hạn và quyền tin cậy dữ liệu trước khi gọi.

## Ví dụ dependency bằng interface và function

Ví dụ rút gọn dưới đây minh họa hướng phụ thuộc, không phải implementation ingest hoàn chỉnh; chưa gồm transaction, cập nhật node, rule/cảnh báo và WebSocket sau commit.

```ts
// modules/readings/ingest-reading.ts
export interface ReadingInput {
  nodeId: string;
  temperature: number;
  receivedAt: Date;
}

export interface IngestReadingDependencies {
  nodeExists: (nodeId: string) => Promise<boolean>;
  saveReading: (reading: ReadingInput) => Promise<void>;
}

export function createIngestReading(deps: IngestReadingDependencies) {
  return async function ingestReading(reading: ReadingInput): Promise<void> {
    if (!(await deps.nodeExists(reading.nodeId))) return;
    await deps.saveReading(reading);
  };
}
```

Adapter Drizzle thực hiện hai hàm trên; composition root truyền chúng vào. Với implementation thực, phải kiểm tra node đang hoạt động và toàn bộ contract telemetry; cân nhắc race giữa kiểm tra node và insert bằng FK/transaction phù hợp. Chỉ phát WebSocket sau khi transaction commit. Contract hiện tại best-effort; REST dùng để resync và không hứa replay, ordering hay exactly-once. Nếu sau này cần delivery bền vững, có thể đánh giá outbox riêng. Nếu chỉ một hàm dùng dependency, truyền object trực tiếp cũng được; không bắt buộc factory.

Ví dụ Elysia kết nối use case tại ranh giới (schema, auth và mapping lỗi chỉ là khung minh họa; endpoint thực phải có đầy đủ các phần đó):

```ts
import { Elysia } from 'elysia';

interface NodesApiDependencies {
  listNodes: () => Promise<unknown[]>;
}

export function createNodesRoutes(deps: NodesApiDependencies) {
  return new Elysia({ name: 'nodes-routes' })
    .get('/api/nodes', () => deps.listNodes());
}
```

Không đưa ví dụ này vào production nguyên trạng: route thật bắt buộc session và lọc quyền theo user, validation/response schema theo hợp đồng [REST API](05-api.md). Dựa trên Elysia v1.4 đang được project cài đặt: xác minh API và type theo phiên bản đó; không mặc định áp dụng signature `scope` của Elysia v2. Dùng `onError`, `onBeforeHandle`, `derive` hoặc macro khi giải quyết xử lý lỗi, kiểm tra trước handler, đưa context hoặc tái sử dụng hành vi route một cách cụ thể; không tạo plugin/hook/tầng rỗng chỉ để theo sơ đồ. WebSocket dùng Bun native như kiến trúc đã chọn, không thay bằng Socket.IO hay framework khác.

## SOLID áp dụng vừa đủ

- **S — Single responsibility:** hàm tính rule không gửi MQTT; route không tự viết toàn bộ SQL và cảnh báo. Nhóm các thao tác cùng mục đích trong module, không tách một file cho mỗi dòng.
- **O — Open/closed:** thêm rule hoặc adapter khi nhu cầu thực sự xuất hiện. Với vài loại cảnh báo, `switch` rõ ràng thường đủ; không dựng plugin registry cho tương lai giả định.
- **L — Liskov:** nếu có nhiều implementation của một interface, mọi implementation phải giữ cùng contract, lỗi và bảo đảm dữ liệu; TypeScript kiểm tra kiểu không đủ chứng minh hành vi.
- **I — Interface segregation:** dependency chỉ gồm những hàm use case cần, không ép module phụ thuộc một `SystemRepository` khổng lồ. Có thể dùng object shape trực tiếp nếu interface riêng không tăng rõ ràng.
- **D — Dependency inversion:** domain/use case không phụ thuộc chi tiết Elysia/Drizzle/MQTT; composition root nối adapter cụ thể. Không cần đảo mọi dependency thuần túy, ví dụ một hàm format nội bộ ổn định.

## Quy ước code và lỗi

- Tên theo nghiệp vụ, ví dụ `evaluateTemperature`, `acknowledgeAlert`, `publishCommand`; phân biệt `receivedAt` với thời điểm đo và `published` với `executed`.
- Dùng `async/await` tại I/O; không nuốt lỗi. Log có cấu trúc và context cần thiết, không log mật khẩu, cookie, token hay bí mật MQTT; response lỗi theo contract thống nhất. Xem [logging](10-logging.md) về request ID, bảo mật và kiểm soát lưu lượng.
- Parse/validate dữ liệu từ HTTP, MQTT và cấu hình môi trường; TypeScript type không kiểm tra runtime. Không tin dữ liệu client để xác định quyền.
- Ưu tiên union `type` cho trạng thái hữu hạn; dùng class khi đảm nhiệm trách nhiệm feature rõ ràng thay vì chỉ vì thói quen. Ưu tiên arrow function cho functions ngoài class khi thích hợp. Gom hằng số theo feature trong object/namespace có tên rõ ràng, không tạo kho hằng số toàn cục khó quản lý. Không dùng `any` để bỏ qua kiểm tra; thu hẹp `unknown` khi xử lý input.
- Với mật khẩu, dùng `Bun.password.hash()` và `Bun.password.verify()`; không tự chọn thuật toán hash mật khẩu. Token session/nonce
- Chọn một kiểu đặt tên nhất quán giữa code và database, map rõ ở adapter khi contract bên ngoài dùng `snake_case`. Thời gian và khoảng truy vấn theo [database](04-database.md).
- Không phát WebSocket hoặc publish MQTT như thể là một phần transaction PostgreSQL. Xác định rõ xử lý lỗi và thứ tự ghi/publish; chưa có transactional outbox thì không hứa atomic hoặc exactly-once. MQTT QoS 1 có thể trùng lặp.
- Không tạo generic base repository, entity class có getter/setter, CQRS/event bus, mapper hoặc interface `IService` chỉ cho đủ mẫu. Dùng khi có vấn đề cụ thể và lợi ích rõ. Repository interface và class adapter `pg` được ưu tiên trong feature khi tạo ranh giới hữu ích; service class dùng khi thực sự điều phối use case.

## Kiểm thử và tiêu chí review

- Unit test bằng Bun test cho hàm thuần: biên `>` so với `=`, hysteresis, khôi phục, MQ-2 warm-up và lỗi cảm biến theo rule đã chốt. Dùng input/output cụ thể, không mock DB cho rule thuần.
- Test use case bằng fake dependency nhỏ: node lạ, lỗi lưu, thứ tự sau commit và chống trùng; fake không thay thế test transaction/race thực.
- Integration test với PostgreSQL/Mosquitto thật trong môi trường test: migration, constraint, transaction, reconnect, ingest và publish. Không dùng dữ liệu production; kiểm tra session, CSRF, quyền từng node và handshake WebSocket.
- E2E với node mock: MQTT → DB → browser WebSocket/REST; kiểm tra telemetry và alert `open`/`ack`/`resolved`, reconnect và REST resync. Browser WS là best-effort; có thể mất/lặp event, không có replay hoặc ordering guarantee. Native Bearer login/logout REST và `/ws/native` có trong source, nhưng Android app client chưa có/chưa xác nhận deploy. Push registration routes và FCM worker được nối vào startup khi cấu hình đồng thời `FCM_PROJECT_ID` và `FCM_TOKEN_ENCRYPTION_KEY`; khi thiếu cấu hình, task vẫn enqueue nhưng không có worker xử lý và có thể tích lũy. Source wiring không xác nhận ADC, FCM live hoặc deployment; push acceptance không đảm bảo delivery. Command chỉ xác nhận được publish, còn thực thi cần telemetry hoặc ack theo contract.
- Review hỏi: code nằm đúng module chưa? Validation ở biên chưa? Domain có phụ thuộc hạ tầng không? Lỗi I/O, cạnh tranh và quyền đã được xét chưa? Abstraction mới giải quyết vấn đề nào? Tên và test có phản ánh đúng hành vi không?

Không bắt đầu bằng cách scaffold toàn bộ sơ đồ. Ưu tiên lát cắt có giá trị theo dependency: config/kết nối → node đăng ký và ingest → lưu/đọc → auth → alert cùng browser WS realtime telemetry/alert (đã có implementation trong source, best-effort với REST resync; không xác nhận deploy) → command. Native Bearer auth/logout REST và `/ws/native` đã có trong source; Android app client chưa có và chưa xác nhận deploy. FCM routes và worker đã được nối vào startup có điều kiện theo cấu hình; khi FCM tắt, transition vẫn enqueue task pending và không có worker xử lý, nên task có thể tích lũy. Hoàn thiện client Android và xác minh tích hợp/runtime FCM là bước tiếp theo, không thuộc browser implementation hiện tại. Source wiring không xác nhận deploy hay FCM live delivery. Không yêu cầu outbox/replay trong contract WS hiện tại.
