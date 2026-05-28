# Bộ trả lời phỏng vấn Java Backend (chuyên sâu 5-10 phút/câu)

## Cách dùng tài liệu này
- **File chính để ôn phỏng vấn sâu:** mỗi mục (~5–10 phút khi nói) gồm đủ các phần dưới đây để hạn chế bị hỏi vặn.
- **Khung trả lời chuẩn (áp dụng mọi câu):**
  1) **Định nghĩa** — thuật ngữ đầy đủ + viết tắt trong ngoặc (30–45 giây)
  2) **Cơ chế hoạt động** — vì sao hệ thống hoạt động như vậy (2–3 phút)
  3) **Ví dụ thực tế** — backend Java / production (2–3 phút)
  4) **Rủi ro / lỗi hay gặp** — triệu chứng, hậu quả (1 phút)
  5) **Solution / best practice** — cách xử lý có trade-off (1–2 phút)
  6) **Bẫy phỏng vấn** — câu hỏi vặn thường gặp + cách trả lời
  7) **Câu trả lời mẫu** — đoạn nói liền mạch 3–7 phút (blockquote)
- **Mục tham chiếu độ sâu:** xem **mục 19 (Caching)** và **mục 8 (ACID/Saga)** làm chuẩn.
- **Bản tóm tắt nhanh:** file `interview.md` (ngắn hơn, dùng ôn lướt trước khi đọc file này).

---

## 1) Nguyên tắc trách nhiệm đơn nhất (Single Responsibility Principle - SRP)

### Định nghĩa
**Single Responsibility Principle (SRP)** là một nguyên lý trong bộ **SOLID**: *một lớp (hoặc module) chỉ nên có **một lý do để thay đổi***, tức gom trách nhiệm theo **một trục biến động nghiệp vụ/kỹ thuật** thay vì gom theo “một hàm”.

SRP **không** có nghĩa “mỗi class chỉ một method”; có thể nhiều method miễn là cùng phục vụ một responsibility (ví dụ chỉ persistence user).

### Cơ chế (cách nhận diện và áp dụng)
- **Trục thay đổi (axis of change):** mỗi lý do độc lập khiến class phải sửa = một responsibility khác nhau.
  - Đổi rule validate user.
  - Đổi nhà cung cấp email (SendGrid → SES).
  - Đổi schema/ORM mapping database.
- **Coupling theo chiều thay đổi:** class “ôm” nhiều trục → mọi thay đổi nhỏ đều đụng cùng file → conflict Git, test regression, review khó.
- **Cách tách thực chiến:**
  - **Domain/service layer:** rule nghiệp vụ.
  - **Infrastructure:** email, message queue, HTTP client.
  - **Persistence:** repository/DAO.
  - **Application service:** orchestration (gọi validator → repository → notifier), **không** chứa logic SMTP hay SQL chi tiết.

### Ví dụ thực tế
`UserService` monolithic:
```java
public void register(User u) {
  validate(u);           // đổi rule -> sửa class
  userRepo.save(u);      // đổi DB -> sửa class
  emailClient.send(...); // đổi provider -> sửa class
  audit.log(...);        // đổi format audit -> sửa class
}
```
**Tách SRP:**
- `UserValidator` — rule đăng ký.
- `UserRepository` — ghi/đọc DB.
- `UserNotifier` — gửi email/SMS.
- `AuditService` — log sự kiện.
- `UserRegistrationService` — chỉ điều phối luồng.

**Kết quả đo được (ví dụ team):** PR đổi template email không đụng `UserRepository`; unit test validator chạy không cần mock database.

### Rủi ro / lỗi hay gặp
- **God class:** một service 2000+ dòng “làm hết”.
- **Tách quá mức (over-split):** mỗi dòng một class → khó đọc, không giảm thay đổi thật.
- **Nhầm SRP với “một layer”:** vẫn có thể vi phạm SRP trong cùng layer (ví dụ `OrderService` vừa tính thuế vừa gọi payment SDK).
- **Ẩn responsibility trong private method:** nhìn ngoài “một public API” nhưng bên trong vẫn nhiều trục thay đổi.

### Solution / best practice
- Trước khi tách: liệt kê **“ai yêu cầu đổi class này?”** (PM rule, DevOps email, DBA schema).
- Ưu tiên tách theo **interface** ở biên module (hexagonal/clean architecture).
- Giữ `*ApplicationService` mỏng — chỉ transaction boundary + orchestration.
- Đo lợi ích: thời gian review PR, số file conflict, thời gian chạy unit test subset.

### Bẫy phỏng vấn (Interview Q&A traps)
- **“SRP = một method?”** → Sai; đúng là một **lý do thay đổi**.
- **“Controller mỏng thì đã SRP?”** → Controller mỏng chỉ là presentation; service vẫn có thể vi phạm SRP.
- **“Microservice = SRP?”** → Service boundary ≠ class SRP; service quá lớn vẫn vi phạm bên trong.
- **Hỏi vặn:** “Tách `UserService` thành 10 class có phải SRP không?” → Chỉ đúng nếu mỗi class map một trục thay đổi; nếu tách giả vì vẫn sửa chung một file orchestration thì không.

### Câu trả lời mẫu 3–5 phút
> "SRP trong SOLID nghĩa là một class chỉ nên có một lý do để thay đổi — em hiểu là một trục biến động, ví dụ rule nghiệp vụ, tích hợp bên thứ ba, hay persistence.
>
> Trong dự án, em từng gặp `UserService` vừa validate, vừa SQL, vừa gửi email; mỗi lần đổi template email hay đổi constraint DB đều sửa cùng class, dễ conflict và test nặng. Em tách thành validator, repository, notifier, audit và để application service orchestrate.
>
> Rủi ro em tránh là tách quá nhỏ không giảm lý do thay đổi, hoặc nhầm SRP với chỉ tách layer. Em không coi microservice tự động đạt SRP.
>
> Kết quả em quan sát là PR nhỏ hơn, test có thể mock từng boundary, và sửa production ít regression hơn vì thay đổi bị giới hạn đúng module."

---

## 2) Nguyên tắc đảo ngược phụ thuộc (Dependency Inversion Principle - DIP) và tiêm phụ thuộc (Dependency Injection - DI)

### Định nghĩa
- **Dependency Inversion Principle (DIP):** module **cấp cao** (business) không phụ thuộc chi tiết module **cấp thấp** (infra); cả hai phụ thuộc **abstraction** (interface/port).
- **Dependency Injection (DI):** kỹ thuật **cấp dependency từ bên ngoài** (constructor, setter, framework container) thay vì `new` cứng bên trong class — là cách triển khai phổ biến để đạt DIP.

**Quan hệ:** DIP = *nguyên lý thiết kế*; DI = *cơ chế wiring*.

### Cơ chế
1. **Định nghĩa port (interface)** ở tầng application/domain: `PaymentGateway`, `OrderRepository`.
2. **Adapter/implementation** ở infra: `VnPayGateway`, `JpaOrderRepository`.
3. **Composition root** (Spring `@Configuration`, module main) quyết định bean nào bind interface nào lúc startup/runtime.
4. **Constructor injection:** dependency `final`, bắt buộc khi tạo object → dễ test, tránh half-initialized object.
5. **Test:** thay implementation bằng fake/stub/mock cùng interface, không đổi code business.

```
OrderService (high-level)
    ↓ depends on
PaymentGateway (abstraction)
    ↑ implemented by
VnPayGateway / FakePaymentGateway (low-level detail)
```

### Ví dụ thực tế
```java
// Application layer
public class OrderService {
  private final PaymentGateway payment;
  public OrderService(PaymentGateway payment) { this.payment = payment; }
  public void checkout(Order o) { payment.charge(o); }
}

// Production: Spring inject VnPayGateway
// Test: new OrderService(new FakePaymentGateway())
```
**Đổi vendor:** chỉ đổi bean/config infra, `OrderService` không đổi.

**Spring Boot:** `@Service` + interface + `@Component` implementation; tránh `@Autowired` field trên class business thuần nếu có thể dùng constructor.

### Rủi ro / lỗi hay gặp
- **`new Concrete()` trong service** → vi phạm DIP, khó unit test, vendor lock-in.
- **Interface ở sai module:** infra định nghĩa interface → business phụ thuộc ngược chiều clean architecture.
- **Service Locator / static holder:** ẩn dependency, khó trace graph.
- **Field injection + class không final:** khó test không qua Spring context; dễ `NullPointerException` nếu tạo tay.
- **God interface:** một interface 30 method → implementation giả vẫn phải implement hết.

### Solution / best practice
- Interface đặt **cùng module use case** (application), implementation ở `infrastructure`.
- **Constructor injection** là mặc định; setter chỉ khi optional dependency thật sự.
- Interface **nhỏ** (Interface Segregation Principle - ISP): `PaymentGateway.charge()`, `refund()` tách nếu cần.
- Integration test: `@SpringBootTest` + Testcontainers; unit test: pure DI tay không container.

### Bẫy phỏng vấn
- **“DI = Spring?”** → DI là pattern; Spring là container DI.
- **“DIP = inject interface?”** → Chỉ inject interface chưa đủ nếu interface vẫn mang chi tiết infra (DTO SDK leak vào domain).
- **Hỏi:** “Tại sao không dùng `new` cho đơn giản?” → Trade-off: testability, thay implementation, module boundary.
- **Hỏi vặn `@Qualifier`:** khi nhiều implementation cùng type — cần qualifier hoặc tách interface.

### Câu trả lời mẫu 3–5 phút
> "DIP nói module cấp cao và cấp thấp cùng phụ thuộc abstraction, không phải business import trực tiếp SDK payment. DI là cách em inject implementation qua constructor từ Spring hoặc test harness.
>
> Ví dụ `OrderService` chỉ biết `PaymentGateway`. Production inject VNPay, test inject fake trả success/fail mà không chạm code order.
>
> Em tránh `new` cứng, tránh field injection trên domain class, và đặt interface ở application module chứ không để infra định nghĩa contract cho business.
>
> Khi interviewer hỏi DI có phải Spring không, em trả lời DI là kỹ thuật, Spring chỉ là IoC container giúp wire graph lúc runtime."

---

## 3) Mẫu thiết kế (Design Pattern) trong backend Java

### Định nghĩa
**Design Pattern** là giải pháp tái sử dụng cho **biến động có cấu trúc** trong code (thêm rule, thêm bước pipeline, thêm side-effect) mà không phá Open/Closed Principle (OCP). Chọn pattern theo **điểm thay đổi**, không theo buzzword.

### Cơ chế & pattern tiêu biểu

#### Strategy (chiến lược)
- **Cơ chế:** interface `Strategy` + nhiều implementation; context gọi strategy được inject/chọn runtime.
- **Khi dùng:** thuật toán/rule thay đổi theo input (phí ship, chiết khấu VIP).

#### Factory / Abstract Factory
- **Cơ chế:** object tạo object con phù hợp key (`PaymentMethod` → gateway).
- **Khi dùng:** che giấu chi tiết khởi tạo phức tạp, tránh `if-else` vendor trong service.

#### Template Method (phương thức mẫu)
- **Cơ chế:** lớp cha định skeleton algorithm; hook method `protected` cho lớp con override bước cụ thể.
- **Khi dùng:** pipeline cố định (validate → parse → persist), chỉ khác bước parse theo định dạng file.

#### Decorator (trang trí)
- **Cơ chế:** cùng interface, bọc delegate thêm behavior (log, retry, metrics).
- **Khi dùng:** cross-cutting trên client HTTP mà không sửa class gốc SDK.

#### Observer / Event-driven (quan sát / hướng sự kiện)
- **Cơ chế:** publisher phát event; subscriber độc lập (trong JVM: `ApplicationEvent`; distributed: Kafka/RabbitMQ).
- **Khi dùng:** nhiều hậu quả sau một sự kiện domain (`OrderPaid` → email, inventory, loyalty).

### Ví dụ thực tế (tổng hợp đơn hàng)
| Pattern | Case | Lợi ích đo được |
|---------|------|------------------|
| Strategy | Phí vận chuyển nội thành / liên tỉnh / hỏa tốc | Thêm loại ship = class mới, không sửa `CheckoutService` |
| Factory | MoMo / VNPay / ZaloPay | Đổi SDK một chỗ |
| Template Method | Import CSV vs Excel | Không copy 4 bước pipeline |
| Decorator | Partner API + retry + circuit breaker | Bật retry theo profile |
| Observer | Sau thanh toán | Scale consumer loyalty độc lập |

### Rủi ro / lỗi hay gặp
- **Pattern tourism:** thêm Factory/Strategy cho `if` một nhánh → over-engineering.
- **God factory:** factory biết hết domain.
- **Event storm:** quá nhiều event sync → debug khó, cần correlation id.
- **Template Method + inheritance sâu:** khó test từng bước — cân nhắc composition (pipeline object).

### Solution / best practice
- Viết **điểm thay đổi** trước: “tháng sau thêm cổng thanh toán?” → Factory + interface.
- Ưu tiên **composition** (chain of handlers) khi không cần inheritance.
- Event: schema versioned, idempotent consumer, Outbox khi cần reliability (liên hệ mục 8 Saga).
- Document **khi nào không dùng** pattern trong ADR ngắn.

### Bẫy phỏng vấn
- **“Pattern nào tốt nhất?”** → Không có; phụ thuộc biến động.
- **Strategy vs if-else:** if 2 nhánh ổn định → if đủ; rule tăng liên tục → Strategy.
- **Observer vs Saga:** Observer trong monolith; cross-service cần message + compensation (mục 8).

### Câu trả lời mẫu 3–5 phút
> "Em không chọn pattern trước rồi ép bài toán. Em nhìn chỗ hay đổi: rule tính phí thì Strategy, chọn payment gateway thì Factory, pipeline import cố định thì Template Method, gọi API đối tác cần retry/metrics thì Decorator, nhiều hậu quả sau OrderPaid thì event Observer hoặc message broker.
>
> Ví dụ checkout: `ShippingFeeStrategy` inject theo zone; `PaymentGatewayFactory` từ paymentMethod; sau paid publish event để email và inventory tách consumer.
>
> Em tránh over-pattern cho if đơn giản. Với distributed em không nhầm Observer trong JVM với Saga — cần idempotency và Outbox.
>
> Tiêu chí thành công là thêm rule mới không sửa class cũ vi phạm OCP và PR review tập trung đúng module."

---

## 4) Mẫu đơn thể (Singleton Pattern)

### Định nghĩa
**Singleton Pattern** đảm bảo một class chỉ có **một instance** trong phạm vi **một Java Virtual Machine (JVM)** (trừ khi có nhiều classloader), và cung cấp điểm truy cập toàn cục **có kiểm soát**.

**Phân biệt quan trọng:** Singleton **design pattern** (tự code) ≠ bean **singleton scope** trong Spring (một instance bean/container, có thể nhiều JVM khi scale horizontal).

### Cơ chế cài đặt
| Cách | Thread-safe | Ghi chú |
|------|-------------|---------|
| Eager static field | Có | Đơn giản, load sớm |
| Double-checked locking + `volatile` | Có nếu đúng | Dễ sai without `volatile` |
| **Holder idiom** | Có (class loading) | Lazy, ít boilerplate |
| **`enum` singleton** | Có | Chống reflection/serialization hack tốt (Effective Java) |
| Spring `@Singleton` bean | Container quản lý | Ưu tiên trong app Spring |

```java
public enum AppConfigRegistry {
  INSTANCE;
  private final Properties config = load();
}
```

### Ví dụ thực tế
- **Read-only config snapshot** sau startup (`FeatureFlagSnapshotProvider`).
- **Connection pool factory** (thực tế hay dùng pool library, không tự viết singleton thô).
- **Metrics registry** một instance per JVM.

**Không nên:** singleton giữ `HashMap` order theo `userId` mutable — thành global state, leak memory giữa request.

### Rủi ro / lỗi hay gặp
- **Global mutable state:** race condition, khó test parallel.
- **Hidden dependency:** `AppConfig.getInstance()` khắp codebase.
- **Multi-instance khi cluster:** mỗi pod một singleton → không đồng bộ in-memory cache giữa node (cần Redis).
- **Serialization phá singleton:** clone/reflection tạo instance thứ hai (enum tránh được).
- **Classloader đôi** (một số app server): có thể có >1 instance thật.

### Solution / best practice
- Ưu tiên **DI container** (Spring singleton bean) thay vì `getInstance()` static.
- Chỉ singleton cho **stateless** hoặc **immutable snapshot**.
- Stateful shared → **database / distributed cache**, không RAM một JVM.
- Test: `@MockBean` hoặc inject interface thay vì gọi static singleton.

### Bẫy phỏng vấn
- **“Singleton thread-safe luôn?”** → Chỉ nếu implement đúng; double-checked locking sai vẫn lỗi.
- **“Singleton = một instance toàn cluster?”** → Sai; mỗi JVM một instance.
- **Hỏi Spring prototype vs singleton:** prototype = mỗi inject một instance mới.

### Câu trả lời mẫu 3–5 phút
> "Singleton đảm bảo một instance trong một JVM. Em hay dùng enum singleton hoặc để Spring quản lý singleton bean thay vì tự viết getInstance.
>
> Case hợp lý: config read-only sau khi load. Case xấu: singleton map mutable theo request — thành global state, không scale cluster, khó test.
>
> Em phân biệt pattern singleton với scope Spring: scale 3 pod là 3 instance in-memory. State chia sẻ cluster phải qua Redis/DB.
>
> Trong phỏng vấn em cũng nói rõ double-checked locking cần volatile, còn enum là cách Joshua Bloch khuyên cho an toàn serialization."

---

## 5) Tối ưu API chậm do truy vấn cơ sở dữ liệu chậm

### Định nghĩa
API chậm do query là khi **phần lớn thời gian phản hồi** nằm ở tầng persistence (SQL chậm, N+1, lock DB), không phải CPU application. Mục tiêu: **đo trước — sửa có chứng cứ — đo lại**, không đoán.

### Cơ chế điều tra (workflow)
1. **Application Performance Monitoring (APM)** / metrics: p95/p99 latency theo endpoint, error rate.
2. **Phân tách thời gian:** app logic vs DB (trace span JDBC, slow query log MySQL/PostgreSQL).
3. **Xác định query thủ phạm:** correlation request id → SQL log.
4. **`EXPLAIN` / `EXPLAIN ANALYZE`:** access type, rows examined vs returned, filesort, temporary table.
5. **Sửa:** index, rewrite query sargable, batch fetch, cache read-heavy.
6. **Bảo vệ:** timeout, connection pool limit, rate limit, circuit breaker.
7. **Regression guard:** benchmark + alert p99 sau deploy.

### Ví dụ thực tế
`GET /orders?userId=1` p99 = 3s:
- APM: 2.8s trong JDBC.
- Log: 1 query list + **N query** `SELECT * FROM order_item WHERE order_id=?` (N+1 Hibernate).
- Fix: `@EntityGraph` / `JOIN FETCH` / query DTO một lần → p99 = 120ms.
- Thêm index `(user_id, created_at)` nếu filter sort theo user.

**Query chậm khác:**
```sql
-- rows examined 2M, returned 20
SELECT * FROM orders WHERE DATE(created_at) = '2026-05-01';
-- Fix: range trên cột gốc (sargable) — xem mục 23.1
```

### Rủi ro / lỗi hay gặp
- Tối ưu **không đo** → thêm index thừa, write chậm.
- **Select *** + map entity nặng cho list API.
- **N+1** ORM default lazy loading.
- **Cache** che symptom: DB vẫn chết khi cache miss hàng loạt (stampede — mục 19).
- Tăng **connection pool** tưởng nhanh hơn → làm DB quá tải (mục 13).

### Solution / best practice
- SLO endpoint: ví dụ p95 < 300ms; alert khi vượt.
- Read path: pagination bắt buộc, projection/DTO, covering index khi cần.
- Write path: transaction ngắn, tránh lock dài.
- Load test với **data volume production-like**.
- Document “query contract” trong code review.

### Bẫy phỏng vấn
- **“Thêm Redis là xong?”** → Cache không thay thế query xấu; còn stale/penetration.
- **“Thêm index luôn nhanh?”** → Over-index làm INSERT/UPDATE chậm.
- **Hỏi thứ tự:** APM trước hay EXPLAIN trước? → APM chỉ endpoint/query nào; EXPLAIN trên query đó.

### Câu trả lời mẫu 3–5 phút
> "Khi API chậm em không đoán. Em dùng APM xem p99 endpoint và span JDBC chiếm bao nhiêu phần trăm.
>
> Ví dụ orders list: phát hiện N+1 — một query list rồi N query item. Em sửa fetch join hoặc query tổng hợp, từ 3s xuống ~100ms. Nếu vẫn chậm em chạy EXPLAIN ANALYZE, so rows examined với returned, rewrite điều kiện sargable, thêm composite index đúng thứ tự cột.
>
> Em tránh chỉ cache mà không sửa query gốc, và tránh tăng pool vô hạn. Sau fix em benchmark và giữ alert p99.
>
> Với read-heavy em có thể cache-aside kèm TTL jitter và singleflight cho hot key — nhưng đó là lớp bảo vệ sau khi query đã hợp lý."

---

## 6) Đánh giá truy vấn (query) nhanh hay chậy khi viết mới

### Định nghĩa
Đánh giá query là dự đoán và **chứng minh** hiệu năng trước khi merge: plan lý thuyết (`EXPLAIN`) + thực thi đo thật (`EXPLAIN ANALYZE`) trên **dữ liệu đủ lớn**, gần phân phối production.

### Cơ chế
1. **Logical plan:** optimizer chọn join order, index seek vs scan, estimated rows.
2. **Execution plan:** thời gian thực từng node, actual rows vs estimate (sai estimate → plan xấu).
3. **Chỉ số then chốt:**
   - `type` / `access`: `ALL` (full scan) vs `range` vs `ref` vs `const`.
   - **Rows examined / filtered / returned.**
   - **Extra:** `Using filesort`, `Using temporary`, buffer pool hit.
   - **Join:** nested loop vs hash join (tùy Hệ quản trị Cơ sở dữ liệu - DBMS).
4. **Cardinality & statistics:** histogram/outdated stats → plan sai.
5. **Parameter sniffing:** plan cache cho tham số đầu tiên, tham số sau chậm bất thường.

### Ví dụ thực tế
Query mới:
```sql
SELECT id, status FROM orders
WHERE user_id = ? AND status IN ('PAID','SHIPPED')
ORDER BY created_at DESC LIMIT 20;
```
**Checklist:**
- Index composite `(user_id, status, created_at)` hay `(user_id, created_at)` tùy selectivity?
- `EXPLAIN ANALYZE` trên DB staging 10M rows: full scan hay range 20 rows?
- So sánh với variant bỏ `status` trong index nếu cardinality thấp.

### Rủi ro / lỗi hay gặp
- Test trên **DB trống** → “nhanh” giả trên prod chậm.
- Chỉ xem `EXPLAIN` không `ANALYZE` → thiếu thời gian thật.
- **Implicit cast:** `WHERE phone = 901234567` (cột varchar) → mất index.
- **OR** trên cột khác nhau → khó dùng một index.
- **Leading wildcard** `LIKE '%abc'` → không dùng B-Tree prefix.

### Solution / best practice
- CI/staging: script chạy `EXPLAIN ANALYZE` cho query critical.
- Ngưỡng: rows examined / returned > 1000 → bắt buộc review DBA/senior.
- Viết query **sargable** (không bọc hàm lên cột index — mục 23.1).
- Sau deploy: slow query log + so sánh p95 JDBC.

### Bẫy phỏng vấn
- **“Có index là nhanh?”** → Sai nếu predicate không khớp leftmost prefix composite index.
- **“LIMIT 20 nên nhanh?”** → Optimizer vẫn có thể sort/filesort cả bảng trước khi limit.
- Hỏi **estimate vs actual** chênh 10x → cần `ANALYZE TABLE` hoặc index mới.

### Câu trả lời mẫu 3–5 phút
> "Khi viết query mới em không tin cảm giác. Em chạy EXPLAIN để xem optimizer định dùng index nào, rồi EXPLAIN ANALYZE trên staging có volume gần production để có thời gian thật và actual rows.
>
> Em chú ý rows examined so với returned — nếu quét hàng triệu trả 20 dòng là red flag. Em kiểm tra filesort, temporary table, và predicate sargable — tránh DATE(column).
>
> Ví dụ filter orders theo user và status: em thiết kế composite index theo selectivity, benchmark hai phương án, chọn plan ổn định khi data tăng.
>
> Em cũng biết test local DB nhỏ dễ ảo tưởng nhanh, nên bắt buộc staging trước merge query critical."

---

## 7) Sắp xếp file lớn hơn bộ nhớ truy cập ngẫu nhiên (Random Access Memory - RAM) — External Merge Sort

### Định nghĩa
**External Merge Sort** sắp xếp dữ liệu **không vừa RAM** bằng cách: sort từng **chunk** trong RAM, ghi ra file tạm đã sort, rồi **merge nhiều đường (k-way merge)** thành file kết quả. Bottleneck thường là **I/O đĩa**, không phải CPU.

### Cơ chế chi tiết
**Phase 1 — Chunk sort:**
1. Đọc stream file nguồn, gom từng block ≤ kích thước RAM (ví dụ 80MB khi RAM 100MB).
2. Sort in-memory (thường `Arrays.sort` / `Collections.sort` — O(m log m) cho chunk size m).
3. Ghi chunk đã sort ra file tạm `part-001`, `part-002`, ...

**Phase 2 — K-way merge:**
4. Mở đầu reader cho mỗi file tạm.
5. Dùng **min-heap (priority queue)** size k = số chunk: mỗi bước pop nhỏ nhất, ghi ra output, đọc dòng tiếp từ file tương ứng push lại heap.
6. Khi heap rỗng → file output đã sort toàn cục.

**Phase 2b — Multi-level merge (nếu k quá lớn):**
- Giới hạn file descriptor / heap: merge từng nhóm 100 file → file trung gian → merge tiếp (giống merge tree).

**Độ phức tạp:**
- CPU: O(n log n) tổng thể (sort chunk + merge).
- I/O: ~2–3 lần đọc/ghi full data (pass phụ thuộc số tầng merge).

### Ví dụ thực tế
- **Log aggregation:** file access log 50GB, RAM container 512MB — sort theo timestamp trước khi dedupe.
- **ETL batch:** export CSV 10 triệu dòng, sort theo `customer_id` để merge join với bảng khác.
- **MapReduce shuffle:** concept tương tự sort-merge ở reduce side.

**Tham số:** file 300GB, RAM 1GB → ~300 chunk; k-way merge với heap 300 phần tử — nếu quá lớn → merge 2 tầng (100×100).

### Rủi ro / lỗi hay gặp
- **Không buffered I/O** → syscall quá nhiều, chậm gấp chục lần.
- **So sánh string không ổn định** locale → thứ tự sai.
- **Disk đầy** khi ghi file tạm.
- Parse text line-by-line không xử lý **record vượt chunk** (line cực dài).
- Nhầm với **external hash** (group by) — bài toán khác.

### Solution / best practice
- `BufferedInputStream` / `BufferedWriter` buffer 64KB–1MB.
- Format **binary key+value** nếu cần throughput (tránh parse CSV lặp).
- Dùng **NIO**, memory-mapped file cẩn thận với file > RAM.
- Xóa file tạm trong `finally`; monitor disk.
- Parallel sort chunk (multi-thread) nếu CPU còn dư sau I/O.

### Bẫy phỏng vấn
- **“Load hết vào ArrayList sort?”** → OOM khi file > RAM.
- **“Merge pairwise từng cặp file?”** → Được nhưng nhiều pass I/O; k-way merge tối ưu hơn.
- Hỏi **bottleneck:** I/O, không phải comparison trong heap nhỏ.

### Câu trả lời mẫu 3–5 phút
> "Khi file lớn hơn RAM em không load all-and-sort. Em dùng external merge sort: chia file thành chunk vừa RAM, sort từng chunk và ghi file tạm, sau đó k-way merge bằng min-heap lấy phần tử nhỏ nhất liên tục ra file kết quả.
>
> Ví dụ log 50GB trên container 512MB: mỗi pass đọc ~400MB chunk, sort, ghi part file. Nếu có 200 part em có thể merge theo tầng để không mở quá nhiều descriptor.
>
> Em tối ưu buffered I/O và cân nhắc binary format. Bottleneck thực tế là disk I/O — CPU sort chunk thường không phải nút thắt.
>
> Em phân biệt với hash aggregation external: sort để thứ tự toàn cục, hash để group key."

---

## 8) Transaction, ACID, và Saga (trả lời sâu)
### ACID là gì?
- **Atomicity (Tính nguyên tử):** hoặc thành công toàn bộ, hoặc rollback toàn bộ.
- **Consistency (Tính nhất quán):** transaction đưa dữ liệu từ trạng thái hợp lệ này sang trạng thái hợp lệ khác theo ràng buộc.
- **Isolation (Tính cô lập):** transaction đồng thời không làm lộ trạng thái trung gian ngoài mong muốn.
- **Durability (Tính bền vững):** khi commit xong, dữ liệu tồn tại kể cả khi hệ thống crash.

### Cơ chế trong một cơ sở dữ liệu
- Atomicity/Consistency dựa vào transaction log, constraint, rollback/commit.
- Isolation dựa vào lock hoặc Multi Version Concurrency Control (MVCC) tùy hệ quản trị cơ sở dữ liệu.
- Durability dựa vào write-ahead log, fsync, replication.

### Ví dụ local transaction
Trong một transaction:
1) update user status
2) create product
Nếu bước 2 fail -> rollback -> user status trở về cũ.
Đây là tính Atomicity.

### Vì sao qua 2 service/2 database không dùng local transaction?
- Mỗi service quản lý dữ liệu riêng.
- Không có transaction manager toàn cục đáng tin cậy và rẻ.
- Mô hình distributed transaction kiểu hai pha (two-phase commit) thường phức tạp, giảm availability, khó vận hành ở quy mô lớn.

### Saga là gì?
Saga là chuỗi local transaction giữa nhiều service, mỗi bước thành công thì phát sự kiện hoặc gọi bước tiếp theo; nếu bước sau fail thì chạy **compensation transaction** để bù trừ bước trước.

### Hai kiểu Saga
- **Orchestration:** có một orchestrator điều phối bước.
- **Choreography:** các service tự phản ứng qua event.

### Ví dụ Saga cụ thể
Đặt hàng:
1) Order service tạo order `PENDING`
2) Payment service trừ tiền thành công
3) Inventory service giữ hàng thất bại
4) Compensation: Payment service hoàn tiền
5) Order service chuyển `CANCELLED`

### Outbox pattern để làm gì?
Giải quyết lỗi "đã commit DB nhưng chưa publish message".
- Ghi business data và event vào cùng local transaction (bảng outbox).
- Worker riêng đọc outbox và publish lên broker.
- Nếu publish fail thì retry.
=> tránh mất event, đạt nhất quán cuối (eventual consistency).

### Những điểm interviewer thường hỏi vặn
- Làm sao đảm bảo idempotent khi retry event?
- Compensation có luôn đảo ngược được 100 phần trăm không?
- Khi nào chấp nhận eventual consistency, khi nào không?

### Câu trả lời senior
"Trong một database em dùng ACID để đảm bảo đúng tuyệt đối theo transaction boundary. Qua nhiều service em ưu tiên Saga + Outbox + idempotency để đảm bảo eventual consistency, vì trade-off tốt hơn về tính sẵn sàng và khả năng mở rộng."

### Bổ sung ngắn (bảng so sánh nhanh — hay bị hỏi vặn)

| Khía cạnh | Local transaction (ACID) | Saga (distributed) |
|-----------|--------------------------|---------------------|
| Phạm vi | Một DB, một service | Nhiều service/DB |
| Consistency | Strong, ngay lập tức | Eventual + compensation |
| Rollback | Tự động DB | Compensation thủ công/thiết kế |
| Công cụ | `@Transactional`, isolation level | Orchestrator, message, Outbox |

**Idempotency key (khóa lũy đỷ):** mọi bước Saga/event handler nhận cùng `requestId` nhiều lần vẫn cho kết quả an toàn — bắt buộc vì message **at-least-once**.

---

## 9) Phản chiếu (Reflection): tạo đối tượng từ chuỗi tên lớp

### Định nghĩa
**Reflection (phản chiếu)** là cơ chế Java **truy vấn và thao tác metadata lúc runtime** (class, method, field, constructor) mà không cần biết tên cụ thể lúc compile. Tạo object từ tên lớp dạng chuỗi là use case điển hình của plugin/framework.

### Cơ chế
```java
Class<?> clazz = Class.forName("com.example.plugin.ReportExporter");
Constructor<?> ctor = clazz.getDeclaredConstructor();
Object instance = ctor.newInstance(); // Java 9+: getDeclaredConstructor().newInstance()
```
**Luồng JVM:**
1. **ClassLoader** load `.class` (parent delegation).
2. Lấy `Constructor` / `Method` — có thể `setAccessible(true)` cho private (Java Module System có thể chặn).
3. Gọi `invoke` / `newInstance` — **không** qua kiểm tra compile-time.

**Framework dùng reflection:** Spring scan `@Component`, Jackson/Gson deserialize polymorphic type, JPA/Hibernate proxy, JDBC `ResultSet` mapping.

### Ví dụ thực tế
- **Plugin registry:** config `exporter=csv` → load class `CsvExporter` động.
- **Rule engine:** rule class name từ database, instantiate mỗi lần deploy rule mới không rebuild core.
- **Test:** `@ParameterizedTest` + reflection mở private method (cân nhắc test behavior public thay vì).

### Rủi ro / lỗi hay gặp
- **`ClassNotFoundException` / `NoSuchMethodException` runtime** — typo tên class chỉ lộ production.
- **Hiệu năng:** reflection chậm hơn gọi trực tiếp (trừ khi cache `MethodHandle` / bytecode generation như Spring CGLIB một phần).
- **Bảo mật:** load class tùy ý từ input user → **remote code execution** nếu không whitelist.
- **Phá encapsulation:** `setAccessible` vào private field.
- **Java Platform Module System (JPMS):** `opens` package cho framework.

### Solution / best practice
- **Whitelist** class được phép instantiate từ config.
- **Cache** `Class`, `Constructor`, `Method` sau lần resolve đầu.
- Tránh reflection trong **hot path** (vòng lặp request); dùng interface + DI thay vì `Class.forName` mỗi request.
- Ưu tiên **ServiceLoader (SPI)** cho plugin chuẩn Java.
- Java 16+: cân nhắc **Records** + factory registry thay vì reflection thuần.

### Bẫy phỏng vấn
- **“Reflection chậm bao nhiêu?”** → Đủ để tránh trong inner loop; framework amortize bằng cache.
- **`Class.newInstance()` deprecated** → dùng `getDeclaredConstructor().newInstance()`.
- **Reflection vs DI:** business code nên DI; reflection để framework boundary.

### Câu trả lời mẫu 3–5 phút
> "Reflection cho phép Java inspect và gọi class/method lúc runtime. Em dùng khi tên class đến từ config hoặc framework cần scan annotation — ví dụ plugin exporter: đọc tên class từ config, Class.forName, lấy constructor no-arg, newInstance.
>
> Cơ chế đi qua ClassLoader load class, resolve constructor, invoke. Rủi ro là lỗi chỉ ra runtime, chậm hơn gọi trực tiếp, và nếu load class từ user input không whitelist thì rất nguy hiểm.
>
> Em cache metadata reflection, hạn chế hot path, ưu tiên interface + DI trong business. Với plugin em thích ServiceLoader hoặc registry map type → bean hơn Class.forName mỗi request.
>
> Spring cũng dùng reflection ở startup để wire bean, không phải mỗi request gọi Class.forName cho service thông thường."

---

## 10) `ArrayList` và `LinkedList` (cấu trúc danh sách)

### Định nghĩa
- **`ArrayList`:** mảng động (dynamic array) — phần tử liên tiếp trong heap, tăng capacity khi đầy (thường ×1.5).
- **`LinkedList`:** danh sách liên kết đôi (doubly linked list) — mỗi node có `prev/next` + reference element.

Cả hai implement `List`; `LinkedList` thêm `Deque` operations.

### Cơ chế & độ phức tạp

| Thao tác | ArrayList | LinkedList |
|----------|-----------|------------|
| `get(i)` / `set(i)` | O(1) | O(n) duyệt |
| `add` cuối | O(1) amortized | O(1) |
| `add(0)` / remove đầu | O(n) shift mảng | O(1) nếu có node |
| `add` giữa index i | O(n) shift | O(n) tìm vị trí |
| Iterate for-each | Cache-friendly, nhanh | Node nhảy, locality kém |
| Memory | ~4–8 byte/ref + overhead ít | 2 pointer + object header mỗi phần tử |

**JVM thực tế:** iterate 1 triệu phần tử — `ArrayList` thường **nhanh hơn đáng kể** nhờ CPU cache line, dù Big-O chèn đầu LinkedList “đẹp” hơn.

### Ví dụ thực tế
- **API trả list order IDs:** build `ArrayList`, sort, paginate — 99% backend.
- **Queue hai đầu in-memory nhỏ:** `ArrayDeque` thường **tốt hơn** `LinkedList` cho stack/queue (không sync).
- **LinkedList hiếm khi thắng** trong service Java hiện đại; benchmark JMH thường ủng hộ ArrayList/ArrayDeque.

### Rủi ro / lỗi hay gặp
- Chọn `LinkedList` vì “chèn O(1)” nhưng **quên cost tìm index O(n)**.
- **`Arrays.asList` fixed-size** vs `new ArrayList<>(Arrays.asList(...))` mutable.
- Concurrent modify khi iterate → `ConcurrentModificationException`.
- `subList` giữ reference list gốc → memory leak nếu giữ subList lâu.

### Solution / best practice
- **Mặc định `ArrayList`**; ước lượng size ban đầu `new ArrayList<>(expectedSize)` giảm resize.
- Queue/deque: **`ArrayDeque`**.
- Multi-thread shared list: `CopyOnWriteArrayList` (read-heavy) hoặc sync/wrapper — không dùng `LinkedList` vì “thread-safe” (nó không thread-safe).

### Bẫy phỏng vấn
- **“LinkedList luôn tốt cho insert?”** → Chỉ tốt nếu có **iterator tại node** (không có trong `List` API index-based thông thường).
- **Big-O vs thực tế:** phỏng vấn senior muốn nghe **locality và constant factor**.

### Câu trả lời mẫu 3–5 phút
> "ArrayList backed by dynamic array: random access O(1), iterate nhanh nhờ memory locality. LinkedList là doubly linked list: chèn đầu O(1) nhưng get theo index O(n) và iterate chậm hơn do pointer chasing.
>
> Trong backend Java em gần như luôn dùng ArrayList cho collection trong memory. Ví dụ aggregate order lines vào list rồi sort — ArrayList đủ và nhanh.
>
> LinkedList em chỉ cân nhắc khi thật sự thao tác hai đầu với iterator, hoặc dùng ArrayDeque thay cho queue. Em không chọn LinkedList vì sách nói insert O(1) mà quên phải duyệt tới index.
>
> Khi phỏng vấn em nói thêm constant factor và cache line — đó là lý do benchmark thực tế khác Big-O trên giấy."

---

## 11) Đối tượng bất biến (Immutable Object)

### Định nghĩa
**Immutable object** là object mà **trạng thái không đổi sau khi khởi tạo** — mọi field chỉ gán một lần, không có setter công khai thay đổi nội bộ.

### Cơ chế xây dựng (Java)
1. Class `final` (chặn subclass phá invariant).
2. Field `private final`.
3. Không setter; khởi tạo qua constructor / builder.
4. **Defensive copy** cho field mutable (`Date`, `List`, `byte[]`):
   ```java
   public ImmutableProfile(String name, List<String> roles) {
     this.name = name;
     this.roles = List.copyOf(roles); // Java 10+
   }
   public List<String> getRoles() { return roles; } // unmodifiable
   ```
5. **Java 16+ Record:** compiler sinh constructor, equals, hashCode — vẫn cần copy nếu field mutable.

**Thread-safety:** không cần `synchronized` trên read vì không có write sau publish (nếu `this` không escape khỏi constructor).

### Ví dụ thực tế
- **Value object domain:** `Money(amount, currency)`, `EmailAddress(value)`.
- **Key `Map`/`Set`:** `ConcurrentHashMap` key immutable → hashCode ổn định.
- **Message/event:** `OrderPaidEvent` gửi queue — consumer không sửa shared state.
- **Configuration snapshot** sau startup.

### Rủi ro / lỗi hay gặp
- **Shallow immutable:** field `final` nhưng list bên trong vẫn bị sửa từ bên ngoài nếu không copy.
- **Getter trả reference mutable** (`return internalList`).
- **Builder không copy** khi `build()`.
- Nhầm **String immutability** với object chứa `StringBuilder` mutable.

### Solution / best practice
- `List.copyOf`, `Collections.unmodifiableList`, `Arrays.copyOf` cho array.
- Ưu tiên **Record** + components immutable.
- Không expose mutable collection; trả bản copy hoặc unmodifiable view có document rõ.
- Kết hợp immutable + **functional style** giảm lock (mục 15).

### Bẫy phỏng vấn
- **“final field = immutable class?”** → Sai nếu object referenced mutable.
- **“Immutable chậm vì copy?”** → Trade-off nhỏ so với lợi thread-safety và reasoning.
- **String pool vs new String:** khác immutability object design.

### Câu trả lời mẫu 3–5 phút
> "Immutable object là object không đổi state sau khi tạo. Em làm bằng final class, private final field, không setter, và defensive copy với List hay Date — ví dụ List.copyOf trong constructor.
>
> Lợi ích: tự nhiên thread-safe khi publish, dễ reasoning trong concurrent code, và an toàn làm key map vì hashCode không đổi. Em dùng value object như Money, event message immutable gửi Kafka.
>
> Bẫy em tránh là shallow immutable — field final nhưng list bên trong vẫn bị caller sửa nếu getter trả reference gốc. Java Record giúp boilerplate nhưng em vẫn copy collection mutable.
>
> Em không nhầm final keyword trên một field với cả class immutable."

---

## 12) Chặn ghi đè phương thức (`final` method / `final` class)

### Định nghĩa
- **`final` method:** lớp con **không thể override** method đó.
- **`final` class:** **không thể kế thừa** class (ví dụ `String`, `Integer` wrapper — một số class JDK).

Mục đích: **khóa invariant**, bảo vệ thuật toán, hoặc thiết kế **Template Method** cố định skeleton.

### Cơ chế (JVM & OOP)
- Compiler kiểm tra override `final` → lỗi compile.
- **Late binding (virtual method):** non-final instance method dispatch theo runtime type; `final`/`static`/`private` không virtual override động theo nghĩa polymorphism instance.
- **`final` class + composition:** thay vì extend, dùng delegate (favor composition over inheritance).

**Liên hệ Liskov Substitution Principle (LSP):** override sai có thể phá contract lớp cha — `final` method bảo vệ bước quan trọng trong pipeline.

### Ví dụ thực tế
```java
public abstract class BaseImporter {
  public final void importFile(Path p) {  // skeleton khóa
    validate(p);
    parse(p);
    persist(p);
  }
  protected abstract void parse(Path p);
}
```
- `importFile` **final** — không cho subclass bỏ bước validate.
- `parse` override được — biến thể CSV/Excel.

**JDK:** `java.lang.Enum` — không extend enum tùy ý; methods critical có thể final.

### Rủi ro / lỗi hay gặp
- Lạm dụng `final` mọi method → **không mở rộng** khi cần Template Method/Strategy.
- `final` class nhưng test cần mock → khó (Mockito có thể mock interface, không extend class final — mock interface thay thế).
- Nhầm **`final` reference** vs **immutable object:** `final List x` vẫn sửa nội dung list.

### Solution / best practice
- `final` cho **bước invariant** trong template pipeline.
- `final class` cho value type / utility `*Utils` không cần subclass.
- Cần test double → **interface** thay vì final concrete class.
- Document method nào **intentionally non-overridable**.

### Bẫy phỏng vấn
- **“final = performance?”** → JVM có thể inline nhỏ; không phải lý do chính — lý do thiết kế.
- **final vs sealed (Java 17):** sealed giới hạn hierarchy có kiểm soát, linh hoạt hơn final class tuyệt đối.

### Câu trả lời mẫu 3–5 phút
> "final method ngăn subclass override; final class ngăn kế thừa hẳn. Em dùng khi cần khóa invariant — ví dụ Template Method: method importFile final gọi validate, parse, persist, chỉ cho override parse.
>
> Khác với final reference: final List field vẫn add/remove được. Em dùng final method để không ai bỏ bước validate trong pipeline import.
>
> Rủi ro là final class concrete khó mock — em thường depend interface. JDK dùng final cho String để immutability và security ổn định.
>
> Java 17 sealed class là lựa chọn giữa mở hoàn toàn và final class — cho phép chỉ một số subclass permitted."

---

## 13) Bể kết nối (Connection Pool)

### Định nghĩa
**Connection Pool** giữ một tập **kết nối cơ sở dữ liệu (database connection) đã mở sẵn**, tái sử dụng cho nhiều request/thread thay vì `DriverManager.getConnection()` mỗi lần (TCP + auth + session setup tốn kém).

Thư viện phổ biến Java: **HikariCP** (Spring Boot default), cũng có Tomcat JDBC Pool, etc.

### Cơ chế
1. Pool khởi tạo **minimum idle** connection (tùy config).
2. Thread gọi `dataSource.getConnection()`:
   - Có connection rảnh trong pool → trả ngay.
   - Không có → tạo mới đến **maximum pool size**, hoặc **chờ** trong `connectionTimeout`.
   - Hết timeout → `SQLException` / pool exhausted.
3. `connection.close()` với pooled connection → **trả về pool** (không đóng TCP thật), trừ khi stale/invalid.
4. **Housekeeping:** `maxLifetime`, `idleTimeout` đóng connection cũ, tránh DB/firewall drop ngầm.

```
[App Thread 1..N] --> borrow --> [Pool: conn1..connM] --> [Database]
                      return (close())
```

### Ví dụ thực tế — 1000 request đồng thời
- **Sai:** 1000 thread = 1000 connection DB → PostgreSQL/MySQL thường khuyên **vài trăm** connection tổng; context switch + lock nội bộ DB.
- **Đúng:** pool `maximumPoolSize = 50` (tune theo CPU DB), 1000 request **chờ queue** tối đa `connectionTimeout` 30s; phần còn lại fail fast hoặc scale app instance.
- **Công thức tham khảo (HikariCP blog):** `connections ≈ ((core_count * 2) + effective_spindle_count)` cho OLTP — chỉ điểm xuất phát, phải đo.

**Spring + Hikari:**
```properties
spring.datasource.hikari.maximum-pool-size=50
spring.datasource.hikari.connection-timeout=30000
spring.datasource.hikari.max-lifetime=1800000
```

### Rủi ro / lỗi hay gặp
- **Pool quá lớn:** DB CPU 100%, lock contention, chậm hơn pool nhỏ hơn.
- **Connection leak:** quên `close()` / không try-with-resources → pool cạn dần.
- **Transaction dài giữ connection:** gọi HTTP bên ngoài trong `@Transactional`.
- **Không set `maxLifetime`:** connection bị DB kill → lỗi ngẫu nhiên lúc nửa đêm.
- Nhầm **pool size app × số instance** — 10 pod × 100 conn = 1000 conn tới DB.

### Solution / best practice
- Luôn **try-with-resources** hoặc Spring `@Transactional` quản lý lifecycle.
- Giữ transaction **ngắn**; tách read-only không cần transaction dài.
- Monitor: active connections, pending threads, timeout count (Micrometer + Hikari metrics).
- Tune theo **DB max_connections** và số replica app.
- Read replica: pool riêng cho read traffic.

### Bẫy phỏng vấn
- **“1000 user = 1000 connection?”** → Sai; queue + pool.
- **“Tăng pool luôn giảm latency?”** → Sai sau ngưỡng; DB trở thành bottleneck.
- **close() có đóng TCP?** → Với pool, trả connection; không phải destroy mỗi lần.

### Câu trả lời mẫu 3–5 phút
> "Connection pool tái sử dụng kết nối DB đã mở. Thread borrow connection, xong gọi close thực chất trả về pool chứ không mở TCP mới mỗi request.
>
> Ví dụ 1000 request đồng thời: em không mở 1000 connection. Em cấu hình Hikari maximumPoolSize có thể 30–50 tùy DB, phần còn lại chờ connectionTimeout. Nếu pool exhausted em nhìn metric và tối ưu query hoặc scale app, không chỉ tăng pool vô hạn.
>
> Em tránh leak bằng try-with-resources, tránh giữ connection khi gọi API ngoài trong transaction. maxLifetime giúp rotate connection trước khi firewall/DB drop.
>
> Khi scale nhiều pod em nhân pool size với số instance để không vượt max_connections của database."

---

## 14) Bể luồng (Thread Pool) / `ExecutorService`

### Định nghĩa
**Thread Pool** (thường qua `java.util.concurrent.ExecutorService`) duy trì **tập worker thread cố định** + **hàng đợi tác vụ (task queue)**, tái sử dụng thread thay vì `new Thread()` mỗi task — giảm chi phí tạo/hủy thread và kiểm soát mức song song.

### Cơ chế
**`ThreadPoolExecutor` tham số chính:**
- `corePoolSize`: số thread tối thiểu duy trì.
- `maximumPoolSize`: trần thread khi queue đầy (tùy policy).
- `workQueue`: `LinkedBlockingQueue` (có giới hạn hoặc không), `ArrayBlockingQueue`, `SynchronousQueue`.
- `RejectedExecutionHandler`: `AbortPolicy`, `CallerRunsPolicy`, `DiscardPolicy`, `DiscardOldestPolicy`.

**Factory tiện dụng (cẩn thận):**
- `Executors.newFixedThreadPool(n)` — queue vô hạn → risk OOM.
- `Executors.newCachedThreadPool()` — unbounded threads → risk sập khi spike.
- **Khuyến nghị:** `new ThreadPoolExecutor(...)` explicit + named thread factory.

**Sizing heuristic:**
- **CPU-bound** (tính toán thuần): ~ số **CPU core** (hoặc core + 1).
- **I/O-bound** (HTTP, DB chờ): có thể **core × (1 + wait/compute)** hoặc thử nghiệm — thường lớn hơn core nhưng không vô hạn.

### Ví dụ thực tế
```java
ExecutorService pool = new ThreadPoolExecutor(
  8, 32, 60, TimeUnit.SECONDS,
  new ArrayBlockingQueue<>(500),
  new ThreadFactoryBuilder().setNameFormat("export-%d").build(),
  new ThreadPoolExecutor.CallerRunsPolicy()
);
```
- Batch gửi email: submit 10k task — queue 500, max 32 thread, vượt → `CallerRuns` làm chậm producer thay vì OOM.
- **Không** dùng `newCachedThreadPool` cho production spike không kiểm soát.

**Spring `@Async`:** pool riêng cấu hình `TaskExecutor` bean.

### Rủi ro / lỗi hay gặp
- **Unbounded queue + fixed pool** → task chồng → **OutOfMemoryError**.
- **Không shutdown** pool khi stop app → thread leak.
- **Blocking trong pool nhỏ** → deadlock gián tiếp (task A chờ task B cùng pool).
- **ForkJoin vs ThreadPool** nhầm use case.
- Context **ThreadLocal** (security user) không propagate sang worker — cần `TaskDecorator` Spring.

### Solution / best practice
- Queue **có giới hạn** + reject policy có chủ đích.
- Monitor: pool size, active count, queue depth, rejected count.
- Tách pool: **CPU task** vs **I/O task** vs **scheduled**.
- `shutdown()` + `awaitTermination` graceful on deploy.
- Virtual threads (Java 21 Project Loom): thread nhẹ cho I/O-heavy — vẫn cần giới hạn semaphore cho DB.

### Bẫy phỏng vấn
- **“Thread càng nhiều càng nhanh?”** → Context switch, lock — có điểm bão hòa.
- **`Executors.newFixedThreadPool` an toàn?** → Queue unbounded ẩn — senior hay cảnh báo.
- **CallerRunsPolicy là gì?** → Thread submit tự chạy task → backpressure.

### Câu trả lời mẫu 3–5 phút
> "Thread pool tái sử dụng worker thread và đưa task vào queue. Em cấu hình explicit ThreadPoolExecutor: core, max, bounded queue, reject policy — không dùng Executors.newFixedThreadPool production vì queue unbounded dễ OOM.
>
> CPU-bound em đặt pool gần số core. I/O-bound có thể cao hơn nhưng em đo metric queue depth và latency. Ví dụ export batch: queue 500, max 32 thread, CallerRunsPolicy để backpressure khi quá tải.
>
> Rủi ro em tránh: submit task blocking chờ nhau cùng pool, không shutdown khi deploy, và ThreadLocal security không copy sang async — Spring TaskDecorator.
>
> Java 21 virtual thread phù hợp I/O wait nhiều nhưng em vẫn giới hạn tài nguyên DB phía dưới bằng connection pool và semaphore."

---

## 15) An toàn luồng (Thread-safe), vòng đời luồng (Thread life cycle), và deadlock

### Định nghĩa
**Thread-safe** nghĩa là nhiều luồng (thread) truy cập cùng tài nguyên chia sẻ mà hệ thống vẫn giữ **invariant nghiệp vụ** đúng.

"Đúng" không chỉ là không crash:
- Không mất cập nhật (lost update)
- Không đọc dữ liệu nửa chừng (torn read)
- Không vi phạm quy tắc nghiệp vụ (ví dụ số dư âm)

### Ba vấn đề cốt lõi (phải nói rõ khi phỏng vấn)

| Vấn đề | Mô tả | Ví dụ |
|--------|--------|--------|
| **Atomicity (tính nguyên tử)** | Thao tác `count++` thực ra là read → add → write | Hai thread cùng tăng từ 10, kết quả 11 thay vì 12 |
| **Visibility (tính hiển thị)** | Luồng A ghi, luồng B không thấy ngay do cache CPU / reorder | Flag `done=true` nhưng thread khác vẫn thấy `false` |
| **Ordering (thứ tự thực thi)** | Trình biên dịch/CPU sắp xếp lại lệnh nếu không có happens-before | Double-checked locking sai nếu thiếu `volatile` |

### Cơ chế đồng bộ trong Java (khi nào dùng gì)

| Cơ chế | Giải quyết gì | Hạn chế |
|--------|----------------|---------|
| **`synchronized`** | Mutual exclusion + visibility (monitor lock) | Dễ lock quá rộng, deadlock nếu lock nhiều object |
| **`volatile`** | Visibility + ordering cho một biến | Không atomic cho `i++` |
| **`java.util.concurrent.locks.Lock`** | `tryLock`, timeout, fair lock | Phải `unlock()` trong `finally` |
| **Atomic* (CAS)** | Counter/flag lock-free | Không đủ cho logic nhiều bước |
| **Concurrent collections** | Map/queue thread-safe | Vẫn cần lock nếu invariant trên nhiều key |

**Ví dụ sai phổ biến:**
```java
private int count = 0;
public void increment() { count++; } // không thread-safe
```

**Ví dụ đúng (tùy mức độ):**
```java
private final AtomicInteger count = new AtomicInteger(0);
public void increment() { count.incrementAndGet(); }
```

---

### Vòng đời luồng Java (Thread life cycle) — chi tiết

#### Các trạng thái
1) **NEW** — đã tạo `Thread` object, chưa `start()`.
2) **RUNNABLE** — sẵn sàng chạy hoặc đang chạy trên CPU (OS scheduler quyết định).
3) **BLOCKED** — chờ monitor lock để vào khối `synchronized` trên object đang bị luồng khác giữ.
4) **WAITING** — chờ vô hạn: `Object.wait()`, `Thread.join()`, `LockSupport.park()`.
5) **TIMED_WAITING** — chờ có hạn: `Thread.sleep(ms)`, `wait(timeout)`, `join(timeout)`.
6) **TERMINATED** — `run()` kết thúc hoặc uncaught exception.

#### Chuyển trạng thái quan trọng (hay bị hỏi vặn)
| Từ | Sang | Sự kiện |
|----|------|---------|
| NEW | RUNNABLE | `thread.start()` (chỉ gọi một lần) |
| RUNNABLE | BLOCKED | Vào `synchronized` khi lock đang bị giữ |
| RUNNABLE | WAITING | `wait()` / `join()` / `park()` |
| RUNNABLE | TIMED_WAITING | `sleep()` / `wait(timeout)` |
| WAITING | RUNNABLE | `notify()` / `notifyAll()` / `unpark()` |
| RUNNABLE | TERMINATED | Kết thúc `run()` |

**Lưu ý:** `sleep()` **không** nhả monitor lock; `wait()` **có** nhả lock và phải nằm trong `synchronized`.

#### Ý nghĩa khi debug production
- Nhiều thread **BLOCKED** trên cùng lock → lock contention, critical section quá lớn.
- Nhiều thread **WAITING** lâu trên cùng resource → có thể deadlock hoặc pool/queue cạn.
- Dùng **thread dump** (`jstack`, VisualVM, APM) xem stack trace + trạng thái từng thread.

---

### Deadlock (khóa chết)

#### Định nghĩa
Hai hay nhiều luồng chờ nhau vòng tròn tài nguyên, không ai tiến được.

#### Bốn điều kiện Coffman (đủ cả bốn mới deadlock)
1) Mutual exclusion — tài nguyên exclusive
2) Hold and wait — giữ lock này chờ lock kia
3) No preemption — không cưỡng chế lấy lock
4) Circular wait — vòng chờ

#### Ví dụ code
```java
// Thread 1: lock A -> lock B
// Thread 2: lock B -> lock A
// => deadlock
```

#### Solution
- **Lock ordering** toàn hệ thống: luôn lock A trước B.
- **Giảm phạm vi lock**: không gọi HTTP/DB khi đang giữ lock.
- **`tryLock` + timeout**: fail fast thay vì treo vô hạn.
- **Tránh nested lock** nhiều object.
- **Thiết kế lock-free** khi có thể: immutable, concurrent collection, message queue.

---

### Rủi ro / lỗi hay gặp
- Tưởng `Collections.synchronizedMap` đủ cho `get` rồi `put` (read-modify-write vẫn race).
- Dùng `volatile` cho `count++` (vẫn không atomic).
- `notify()` một thread khi cần đánh thức tất cả (`notifyAll`).
- Starvation: thread fair lock hoặc thread ưu tiên thấp không bao giờ chạy.

### Best practice
- Ưu tiên **immutable** + **single-writer** (một luồng xử lý queue).
- Dùng `java.util.concurrent` thay vì tự `synchronized` mọi nơi.
- Đo: thread dump, metric lock wait time, CPU vs blocked threads.

### Bẫy phỏng vấn
- **"Thread-safe có nghĩa là synchronized mọi method không?"** → Không; lock quá nhiều giảm throughput, dễ deadlock.
- **"volatile thay synchronized được không?"** → Chỉ khi cần visibility cho biến đơn, không thay mutual exclusion phức tạp.
- **"BLOCKED và WAITING khác gì?"** → BLOCKED chờ monitor lock; WAITING chờ tín hiệu/join/sleep theo API cụ thể.

### Câu trả lời mẫu 5–7 phút
> "Thread-safe em tách thành atomicity, visibility và ordering. Với counter đơn giản em dùng AtomicInteger; với critical section em dùng synchronized hoặc ReentrantLock có tryLock và giữ vùng lock nhỏ.
>
> Về vòng đời luồng, em nắm NEW → RUNNABLE → BLOCKED/WAITING/TIMED_WAITING → TERMINATED. Khi incident, em lấy thread dump: nếu nhiều thread BLOCKED cùng lock thì contention; nếu WAITING vòng tròn thì nghi deadlock.
>
> Deadlock cần đủ bốn điều kiện Coffman; em phòng bằng lock ordering, timeout, và tránh giữ lock khi gọi I/O. Ưu tiên thiết kế immutable và concurrent collection để giảm lock thủ công."

---

## 16) HashMap nhiều thread (concurrent access)

### Định nghĩa ngắn
`java.util.HashMap` **không** đảm bảo thread-safe khi nhiều luồng **cùng sửa** (put/remove/rehash). Đọc đồng thời với ghi có thể thấy dữ liệu sai; ghi đồng thời có thể làm cấu trúc bảng băm (hash table) hỏng vĩnh viễn (vòng lặp vô hạn khi duyệt).

### Cơ chế bên trong (vì sao vỡ khi concurrent modify)
1) **Bucket + linked list / tree (Java 8+):** key được hash -> index bucket -> danh sách node (hoặc cây đỏ-đen khi bucket quá dài).
2) **Resize (rehash):** khi `size > capacity * loadFactor`, tạo mảng bucket mới gấp đôi, **di chuyển từng node** sang bucket mới.
3) **Race khi resize:** Thread A đang migrate bucket; Thread B put/remove cùng lúc -> con trỏ `next` có thể tạo **cycle** trong linked list -> `get()` treo vô hạn hoặc mất entry.
4) **Check-then-act không atomic:** `if (!map.containsKey(k)) map.put(k, v)` giữa hai luồng có thể **ghi đè** hoặc **mất cập nhật** (lost update) dù không crash.

### Ví dụ thực tế
- **Bộ đếm request theo IP trong memory:** 50 thread cùng `map.merge(ip, 1, Integer::sum)` trên `HashMap` -> số liệu sai, đôi khi JVM treo khi monitor duyệt map.
- **Cache local trong service:** nhiều thread populate cache khi miss -> dùng `HashMap` dễ corrupt; production nên `ConcurrentHashMap` hoặc cache có sẵn (Caffeine).

### Rủi ro / lỗi hay gặp
| Triệu chứng | Nguyên nhân |
|-------------|-------------|
| Số đếm sai | Lost update, không atomic |
| `get()` treo / CPU 100% | Cycle sau resize đồng thời |
| `size()` không khớp thực tế | Không có memory visibility đảm bảo giữa thread |
| Test pass, prod fail | Ít thread trong test, race hiếm |

### Solution và best practice
| Nhu cầu | Cách làm |
|---------|----------|
| Map đọc/ghi đồng thời | `ConcurrentHashMap` |
| Chỉ đọc sau khi build xong | `Collections.unmodifiableMap` bọc map đã fill single-thread |
| Ghi hiếm, đọc nhiều | `ReadWriteLock` + `HashMap` (cân nhắc overhead) |
| Toàn bộ snapshot nhất quán | Copy-on-write hoặc clone dưới lock ngắn |
| Thao tác nhiều key một invariant | Lock ngoài theo business key (ví dụ `orderId`) |

**API nên dùng trên `ConcurrentHashMap`:**
- `putIfAbsent`, `compute`, `computeIfAbsent`, `merge` — gom read-modify-write thành một thao tác atomic trên một key.

### Bẫy phỏng vấn (interview traps)
- "Chỉ đọc thì `HashMap` an toàn?" — **Không chắc:** đọc song song với **ghi** vẫn không được đảm bảo; có thể thấy giá trị cũ hoặc cấu trúc đang resize.
- "`Hashtable` là giải pháp hiện đại?" — **Không:** lock toàn bảng (coarse-grained), throughput kém; dùng `ConcurrentHashMap`.
- "`Collections.synchronizedMap` nhanh hơn `ConcurrentHashMap`?" — Thường **chậm hơn** vì synchronize cả map; CHM lock theo bucket/segment.
- "Dùng CHM là hết lo race?" — **Chưa:** `get` rồi `put` hai bước trên **hai key** vẫn cần transaction/lock nghiệp vụ.

### Câu trả lời mẫu (phỏng vấn)
> "`HashMap` không an toàn khi concurrent modify vì resize và cập nhật bucket không đồng bộ, có thể corrupt cấu trúc. Trong backend em dùng `ConcurrentHashMap` với `compute`/`merge` cho counter và cache local. Nếu invariant trải nhiều key — ví dụ chuyển tiền giữa hai tài khoản — em khóa theo id có thứ tự cố định hoặc dùng transaction database, không chỉ trông chờ map thread-safe."

---

## 17) ConcurrentHashMap (CHM) và HashMap

### Định nghĩa ngắn
- **HashMap:** cấu trúc băm một luồng (single-threaded) hoặc chỉ đọc sau khi publish an toàn; cho phép **một** key `null` và **nhiều** value `null`.
- **ConcurrentHashMap (CHM):** bản đồ băm thread-safe, tối ưu đọc/ghi đồng thời; **không** cho phép `null` key/value (tránh nhầm "không có" với "giá trị null").

### Cơ chế CHM (Java 8+)
1) **Không lock cả map khi đọc:** `get` hầu hết không lock; dựa vào `volatile` node và quy tắc happens-before khi publish.
2) **Ghi theo bucket:** `put`/`remove` synchronize hoặc CAS trên **đầu bucket** (hoặc bin), không chặn toàn bộ map.
3) **Resize hỗ trợ đồng thời:** nhiều thread có thể **cùng transfer** bucket (chia việc), giảm pause so với `Hashtable`.
4) **Atomic per-key:** `compute`, `merge`, `computeIfAbsent` chạy atomic trên một key (callback không nên gọi lại cùng map — tránh deadlock).

### So sánh nhanh

| Tiêu chí | HashMap | ConcurrentHashMap |
|----------|---------|-------------------|
| Thread-safe | Không (khi concurrent modify) | Có |
| `null` | Cho phép | Không (`NullPointerException`) |
| Iterator | Fail-fast (ConcurrentModificationException) | Weakly consistent (phản ánh trạng thái tại/sau thời điểm tạo) |
| `size()` / `isEmpty()` | Chính xác nếu không đồng thời sửa | **Ước lượng** khi đang có ghi — không dùng làm invariant nghiêm |
| Throughput đọc nhiều | Cao nếu single-thread | Cao, gần HashMap |
| Throughput ghi nhiều | N/A (unsafe) | Tốt hơn `Hashtable` / `synchronizedMap` |

### Ví dụ thực tế
```java
// Đếm số lần gọi API theo path — thread-safe, một dòng
metrics.merge(path, 1L, Long::sum);

// Cache session token -> userId
cache.computeIfAbsent(token, t -> loadUserFromDb(t));
```
- **Rate limiter in-memory:** CHM lưu `clientId -> window count`, worker dọn TTL.
- **Feature flag snapshot:** build `HashMap` single-thread lúc startup, wrap `unmodifiableMap` — không cần CHM nếu không ai ghi sau deploy.

### Trade-offs
| Chọn HashMap | Chọn CHM |
|--------------|----------|
| Object chỉ dùng trong một thread | Shared state giữa thread pool |
| Map build một lần, read-only | Counter, cache, registry động |
| Cần `null` value có nghĩa nghiệp vụ | Không cần null (hoặc dùng `Optional`) |

### Rủi ro khi dùng CHM sai
- **Compound action:** `if (!map.containsKey(k)) map.put(k, expensive())` — hai thread cùng chạy `expensive()`. **Sửa:** `computeIfAbsent`.
- **Callback nặng trong `compute`:** giữ lock bucket lâu -> nghẽn. **Sửa:** tính trước, chỉ `put` kết quả; hoặc lock ngoài theo key.
- **Duyệt `values()` rồi sửa map:** iterator weakly consistent nhưng logic nghiệp vụ có thể lệch. **Sửa:** snapshot hoặc stream có filter rõ.
- **Tin `size()` chính xác lúc peak traffic:** có thể sai vài phần trăm — không dùng làm điều kiện billing.

### Bẫy phỏng vấn
- "CHM dùng lock toàn map?" — **Sai** (Java 8+): lock/CAS theo bin.
- "Iterator CHM throw ConcurrentModificationException?" — **Không** theo kiểu fail-fast; weakly consistent.
- "CHM thay database transaction?" — **Không:** CHM chỉ đồng bộ **một key** (hoặc vài API gom); invariant đa key cần lock/DB.

### Câu trả lời mẫu
> "Em chọn HashMap khi map thuộc một luồng hoặc immutable sau init. Khi state dùng chung giữa request thread, em dùng ConcurrentHashMap vì đọc không khóa cả map và ghi lock hạt mịn theo bucket. Em tránh get-then-put, ưu tiên `computeIfAbsent`/`merge`, và không dùng `size()` làm điều kiện nghiệp vụ nghiêm khi có ghi đồng thời."

---

## 18) Lập trình bất đồng bộ (Asynchronous programming)

### Định nghĩa ngắn
**Đồng bộ (synchronous):** thread gọi API **chờ** đến khi có kết quả rồi mới làm bước tiếp — thread bị **block** trong lúc chờ I/O.
**Bất đồng bộ (asynchronous):** gửi tác vụ, nhận kết quả sau qua **callback**, **Future**, **event**, hoặc **polling** — thread có thể làm việc khác hoặc trả tài nguyên cho pool.

### Cơ chế (trong Java backend)
1) **`CompletableFuture` / `ExecutorService`:** submit task I/O; `thenApply` / `thenCompose` nối pipeline; `allOf` / `anyOf` gom nhiều nguồn.
2) **Reactive (Project Reactor — `Mono`/`Flux`):** non-blocking I/O trên event loop (Netty); **backpressure** (áp lực ngược) khi producer nhanh hơn consumer.
3) **Async job + polling/webhook:** API trả `jobId` ngay; client poll `GET /jobs/{id}` hoặc server gọi webhook khi xong — phù hợp xử lý **dài** (export, OCR).
4) **Message queue (hàng đợi tin nhắn):** producer gửi event; consumer xử lý nền — tách thời gian phản hồi HTTP khỏi thời gian xử lý.

### Khi nên dùng
| Bối cảnh | Lý do |
|----------|-------|
| Fan-out nhiều dịch vụ độc lập | Giảm latency tổng = max(latency_i) thay vì sum |
| I/O-bound (HTTP, DB, file) | Tăng throughput trên cùng số thread |
| Tác vụ dài, không cần kết quả ngay trong request | Tránh timeout gateway, trải tải qua queue |
| Crawler / aggregation | Timeout từng nguồn, vẫn trả partial result |

### Khi **không** nên ép async
- Logic **CPU-bound** thuần trên cùng máy — thêm thread/future chỉ tăng context switch.
- Team/stack toàn blocking (JDBC blocking, servlet) mà không đổi end-to-end — **nửa vời** async dễ phức tạp hơn lợi ích.
- Cần **strong consistency** trong một request đơn giản — sync + transaction rõ ràng hơn.

### Ví dụ thực tế: crawler tổng hợp giá
```
1) Client POST /aggregate-prices { skus: [...] }
2) Service tạo CompletableFuture cho từng nguồn (shop A, B, C)
3) Mỗi future timeout 2s; lỗi -> Optional.empty()
4) CompletableFuture.allOf(...) -> merge kết quả có
5) Trả 200 với partial data + flag "source B timeout"
```
- **Spring `@Async`:** method trả `Future`; cần `@EnableAsync` và pool riêng — **không** dùng chung pool HTTP mặc định không giới hạn.
- **Reactive:** `Flux.fromIterable(sources).flatMap(this::fetchPrice).collectList()` — cần WebClient, không block trên `RestTemplate`.

### Rủi ro / lỗi hay gặp
| Vấn đề | Hậu quả |
|--------|----------|
| Không timeout từng nhánh | Một dependency chậm kéo cả request |
| `ForkJoinPool.commonPool()` cho I/O nặng | Nghẽn pool dùng chung |
| Exception trong `thenApply` không handle | Mất lỗi, CompletableFuture complete exceptionally muộn |
| Thiếu correlation id qua async | Không trace được log |
| Blocking call trên reactive thread | **Block event loop** — sập latency cả service |

### Solution và best practice
- Thread pool **riêng** cho async I/O; tách khỏi pool xử lý HTTP nếu dùng servlet blocking.
- Luôn **timeout** + **circuit breaker** (cầu dao) cho từng dependency.
- Propagate **correlation id** / **MDC** (Mapped Diagnostic Context) sang thread con (`TaskDecorator`).
- Với job dài: **idempotency key**, lưu trạng thái job DB/Redis, retry an toàn.
- Chọn mô hình trả về: sync JSON, `202 Accepted` + `jobId`, hoặc Server-Sent Events (SSE) nếu cần stream tiến độ.

### Bẫy phỏng vấn
- "Async = luôn nhanh hơn?" — **Không:** chỉ tốt khi chờ I/O song song được; CPU-bound hoặc overhead quản lý future có thể chậm hơn.
- "`@Async` tự tạo thread mới mỗi lần?" — Dùng **executor** cấu hình; cần hiểu pool size và queue.
- "Reactive không cần thread pool?" — Vẫn có event loop + scheduler; blocking phải `subscribeOn` pool riêng.

### Câu trả lời mẫu
> "Em dùng async khi request cần gom nhiều I/O độc lập để giảm latency tổng, hoặc khi tác vụ vượt timeout HTTP thì chuyển sang job queue. Em dùng CompletableFuture có timeout từng nhánh, pool riêng, và giữ correlation id. Em không ép reactive nếu stack vẫn JDBC blocking end-to-end vì dễ block event loop và khó vận hành."

---

## 19) Caching (bộ nhớ đệm) — vấn đề và solution chi tiết

### Pattern cache-aside (đọc qua cache)
**Luồng đọc:**
1) Ứng dụng đọc cache trước.
2) Nếu hit: trả luôn, không gọi cơ sở dữ liệu.
3) Nếu miss: đọc cơ sở dữ liệu, ghi vào cache (thường kèm thời gian sống - Time To Live), rồi trả kết quả.

**Luồng ghi:**
1) Cập nhật cơ sở dữ liệu trước (nguồn sự thật).
2) Xóa hoặc cập nhật cache tương ứng (invalidate/update).

**Vì sao phổ biến:** đơn giản, cache không bắt buộc phải đúng 100% mọi lúc; khi cache lỗi hệ thống vẫn sống được nhờ database.

---

### Ba vấn đề hay gặp (phải nói rõ trước khi nói solution)

#### 1) Cache stampede (tấn công bầy đàn / thundering herd)
**Hiện tượng:** Một key cache hết hạn (hoặc bị xóa) đúng lúc traffic cao. Hàng trăm/nghìn request cùng miss cache, cùng lao vào database để load lại cùng một dữ liệu.

**Hậu quả:** Database bị spike tải đột ngột, latency tăng vọt, có thể sập cục bộ dù “chỉ” một key.

**Ví dụ:** Key `product:12345` hết TTL lúc flash sale, 5000 request/giây cùng miss -> 5000 query giống nhau vào bảng `products`.

#### 2) Cache penetration (xuyên thủng cache)
**Hiện tượng:** Request hỏi dữ liệu **không tồn tại** (id giả, id đã xóa). Cache không có gì để trả (miss), mỗi request vẫn đánh database.

**Hậu quả:** Attacker hoặc bug client có thể tạo vô số key “ma”, cache không chặn được, database luôn bị query.

**Ví dụ:** `GET /user/999999999` — user không có trong DB, không bao giờ được cache (vì không có gì để cache), mỗi lần gọi đều full query.

#### 3) Stale data (dữ liệu cũ)
**Hiện tượng:** Cache còn giá trị cũ trong khi database đã đổi (do invalidate chậm, quên invalidate, hoặc race giữa đọc/ghi).

**Hậu quả:** User thấy số dư sai, tồn kho sai, giá sản phẩm cũ.

**Khác stampede/penetration:** đây là vấn đề **đúng/sai dữ liệu**, không chỉ hiệu năng.

---

### Solution 1: Mutex / Singleflight (chống cache stampede)

#### Mutex (khóa) trên cache miss
**Cơ chế:**
- Khi miss cache cho key `K`, không cho mọi thread cùng load DB.
- Chỉ **một** thread (hoặc một request) được phép “đi mua hàng” (load DB + set cache).
- Các thread còn lại **chờ** (block) hoặc **thử lại** cache sau vài ms cho đến khi key đã được fill.

**Ví dụ pseudo-flow:**
```
Thread 1: miss -> acquire lock(K) -> query DB -> set cache -> release lock
Thread 2: miss -> wait lock(K) -> sau khi unlock, đọc lại cache -> hit
Thread 3: tương tự Thread 2
```

**Ưu điểm:** Giảm mạnh số query trùng lặp xuống còn 1 (hoặc rất ít) cho mỗi key trong một đợt miss.

**Nhược điểm:**
- Thread chờ lock -> tăng latency cho request “thua cuộc”.
- Cần timeout để tránh treo nếu thread “thắng” load DB fail.
- Phải cẩn thận deadlock nếu lock nhiều key không có thứ tự.

**Khi dùng:** Hot key (sản phẩm bán chạy, config hệ thống), TTL ngắn, traffic cao.

#### Singleflight (một chuyến bay duy nhất)
**Cơ chế (khái niệm từ Go, áp dụng tư duy ở Java/backend):**
- Với cùng key đang load, **gom** tất cả caller vào **một** future/promise chung.
- Chỉ một lần gọi DB thực sự chạy; kết quả được broadcast cho mọi caller đang chờ.

**Khác mutex một chút:**
- Mutex: “ai vào trước lock, người sau đợi rồi tự đọc cache”.
- Singleflight: “mọi người đăng ký cùng một inflight request, chia sẻ kết quả”.

**Ví dụ Java (tư duy):** `ConcurrentHashMap<String, CompletableFuture<Data>> inflight` — miss thì `computeIfAbsent` tạo future load DB; các thread khác `future.join()` cùng kết quả.

**Ưu điểm:** Gọn, tránh thundering herd hiệu quả, ít query trùng.

**Nhược điểm:** Nếu load fail, tất cả caller cùng fail; cần xử lý error và không cache lỗi vĩnh viễn (trừ khi cố ý negative cache ngắn).

**Câu trả lời phỏng vấn:**
> "Khi key hot hết TTL, em dùng singleflight hoặc distributed lock (Redis SET NX) để chỉ một instance load DB, các request còn lại chờ kết quả hoặc đọc lại cache. Mục tiêu là biến N query giống nhau thành 1."

---

### Solution 2: Negative cache (chống cache penetration)

#### Negative cache là gì?
**Cơ chế:** Khi database **không có** bản ghi, vẫn **ghi vào cache** một marker đặc biệt (null object, chuỗi rỗng, flag `NOT_FOUND`) với **TTL ngắn**.

**Luồng:**
1) Request `user:999` -> cache miss.
2) Query DB -> không có.
3) Set cache: `user:999 = NOT_FOUND`, TTL = 60 giây (ví dụ).
4) Request tiếp theo trong 60s -> cache hit “không tồn tại” -> **không** query DB.

**Ví dụ giá trị cache:**
```json
{ "exists": false }
```
hoặc sentinel value mà application hiểu là “đã kiểm tra, không có”.

**Ưu điểm:** Chặn penetration cho id không tồn tại, giảm tải DB rõ rệt khi bị scan id ngẫu nhiên.

**Nhược điểm / rủi ro:**
- **Tạo mới sau đó:** Nếu trong TTL ngắn user `999` được tạo trên DB, cache vẫn báo “không có” -> user không thấy đến khi TTL hết hoặc invalidate thủ công.
  - **Cách xử lý:** TTL negative cache ngắn (30s–5 phút); khi `INSERT` user thì xóa key cache tương ứng.
- **Không dùng TTL quá dài** cho negative entry.

**Phân biệt với “cache null vĩnh viễn”:** Negative cache luôn có TTL và có chiến lược invalidate khi dữ liệu xuất hiện.

**Câu trả lời phỏng vấn:**
> "Với key không tồn tại, em cache kết quả 'not found' với TTL ngắn để request lặp lại không xuyên thủng xuống DB. Khi record được tạo, em invalidate key đó ngay."

**Bổ sung liên quan (hay bị hỏi thêm):**
- **Bloom filter** (trước cache): filter nhanh “chắc chắn không có” / “có thể có”. Giảm miss vô ích nhưng có false positive nhỏ, cần sync khi thêm dữ liệu.
- **Validate input** (id phải đúng format UUID/số) để giảm key rác.

---

### Solution 3: Time To Live (TTL) jitter (giảm stampede do hết hạn đồng loạt)

#### Vấn đề khi TTL cố định
Nhiều key được set cache **cùng lúc** (deploy, warmup, batch job) với TTL = 300 giây.
-> Đúng phút thứ 300, **hàng loạt key cùng expire** -> wave miss đồng thời -> stampede trên nhiều key hoặc cùng shard Redis.

#### TTL jitter là gì?
**Cơ chế:** Thay vì `TTL = 300` cố định, dùng:
```
TTL = baseTTL + random(0 .. jitterMax)
```
Ví dụ: base 300s, jitter 0–60s -> mỗi key sống 300–360s, **rải thời điểm expire**.

**Ưu điểm:** Phân tán refresh theo thời gian, giảm spike đồng thời lên DB.

**Nhược điểm:** Thời điểm expire khó đoán chính xác (thường chấp nhận được).

**Kết hợp tốt với:** singleflight/mutex cho từng key khi vẫn còn hot key đơn lẻ.

**Câu trả lời phỏng vấn:**
> "Em không set TTL cứng cho mọi key cùng giá trị. Em dùng base TTL cộng random jitter để tránh nhiều key hết hạn cùng một giây gây thundering herd."

---

### Solution cho stale data (bổ sung vì hay đi cùng TTL)

| Cách | Cơ chế | Khi dùng |
|------|--------|----------|
| **Invalidate on write** | Sau UPDATE/DELETE, xóa cache key | Chuẩn cache-aside |
| **Write-through** | Ghi DB và cache cùng lúc | Cần cache luôn mới hơn |
| **Version / ETag** | Cache kèm version; đọc so version DB | Giảm race đọc-ghi |
| **TTL ngắn + chấp nhận eventual** | Dữ liệu không critical | Dashboard, feed |

---

### Bảng tóm tắt: vấn đề -> solution

| Vấn đề | Triệu chứng | Solution chính |
|--------|-------------|----------------|
| Stampede | Nhiều request cùng miss một key hot | Mutex, Singleflight, TTL jitter |
| Penetration | Key không tồn tại, luôn miss | Negative cache (TTL ngắn), Bloom filter, validate input |
| Stale | Cache cũ, DB mới | Invalidate on write, version, TTL phù hợp |

---

### Câu trả lời mẫu 5–7 phút (gộp cả ba solution)

> "Em dùng cache-aside: đọc cache trước, miss thì load DB rồi set cache; ghi thì update DB và invalidate.
>
> Với **stampede**, khi key hot hết TTL nhiều request cùng miss, em dùng **singleflight** hoặc lock phân tán để chỉ một luồng load DB, các request khác chờ hoặc đọc lại cache sau khi fill. Em cũng dùng **TTL jitter** để không cho hàng nghìn key expire cùng một thời điểm.
>
> Với **penetration**, request vào id không tồn tại khiến cache không giúp được gì. Em dùng **negative cache**: cache marker 'not found' với TTL ngắn, và invalidate ngay khi record được tạo. Có thể thêm Bloom filter hoặc validate id trước khi query DB.
>
> Với **stale data**, em ưu tiên invalidate đúng lúc write, và với dữ liệu nhạy cảm thì không chỉ trông chờ TTL mà có version hoặc đọc thẳng DB khi cần strong consistency."

---

## 20) Giám sát và khả năng quan sát (Monitoring và Observability)

### Định nghĩa ngắn
- **Monitoring (giám sát):** thu thập số liệu, cảnh báo khi vượt ngưỡng — trả lời "hệ thống có đang sống và có vấn đề không?"
- **Observability (khả năng quan sát):** khả năng **suy luận trạng thái nội tại** từ dữ liệu bên ngoài (metrics, logs, traces) — trả lời "tại sao chậm / lỗi ở đâu?"

Ba trụ cột: **Metrics**, **Logs**, **Traces** (thường gọi chung **MLT** hoặc **three pillars of observability**).

### Cơ chế: bộ ba quan sát

#### 1) Metrics (số liệu) — USE / RED / Four Golden Signals
| Framework | Áp dụng | Ví dụ chỉ số |
|-----------|---------|--------------|
| **USE** (Utilization, Saturation, Errors) | Tài nguyên (CPU, disk, DB) | CPU 80%, disk queue depth |
| **RED** (Rate, Errors, Duration) | Dịch vụ request/response | 2k RPS, 0.5% 5xx, p99 400ms |
| **Four Golden Signals** (Google SRE) | Hệ thống phân tán | Latency, Traffic, Errors, Saturation |

**Loại metric:**
- **Counter:** chỉ tăng (tổng request, tổng lỗi).
- **Gauge:** lên xuống (số connection pool đang dùng).
- **Histogram / Summary:** phân vị (p50, p95, p99 latency).

**Stack phổ biến:** Micrometer -> Prometheus -> Grafana; hoặc Datadog, New Relic.

#### 2) Logs (nhật ký)
- Ghi **có cấu trúc** (JSON): `timestamp`, `level`, `service`, `traceId`, `spanId`, `userId`, `message`, `exception`.
- **Correlation ID (mã tương quan):** một id xuyên suốt request qua gateway -> service A -> B -> message queue — grep log theo một id.
- **Log level đúng chỗ:** ERROR có stack và ngữ cảnh; INFO cho business milestone; tránh DEBUG tràn production.

#### 3) Distributed Tracing (theo dõi phân tán)
- Mỗi request = **trace**; mỗi hop (HTTP, DB, Kafka) = **span** với parent-child.
- Thấy **call graph**: service Payment gọi Bank mất 2.8s trong tổng 3s.
- Chuẩn **OpenTelemetry (OTel)**; backend Jaeger, Zipkin, Tempo.

### Ví dụ thực tế: API checkout chậm đột ngột
1) **Alert SLO:** p99 latency > 800ms trong 5 phút (không alert chỉ CPU 70%).
2) **Metrics:** RED cho `POST /checkout` — traffic tăng gấp đôi, error rate ổn, duration tăng.
3) **Trace:** 90% thời gian ở span `inventory.reserve` — DB connection pool **saturated** (USE).
4) **Logs:** correlation id `a1b2` — `Timeout waiting for connection from pool`.
5) **Hành động:** tăng pool có kiểm soát + tối ưu query; không chỉ scale pod.

### Service Level Objective (SLO) và alerting
- **SLI (Service Level Indicator):** chỉ số đo (ví dụ tỷ lệ request < 500ms).
- **SLO (Service Level Objective):** mục tiêu (99.9% request < 500ms / 30 ngày).
- **SLA (Service Level Agreement):** cam kết với khách (có penalty).
- **Alert trên burn rate / error budget:** cảnh báo khi **đang tiêu hết** ngân sách lỗi nhanh, không chỉ "CPU > 80%".

### Rủi ro / anti-pattern
| Sai lầm | Hậu quả |
|---------|----------|
| Chỉ alert CPU/RAM | User vẫn thấy lỗi 5xx nhưng "server xanh" |
| Log không correlation id | Không nối được luồng microservice |
| Quá nhiều metric cardinality | `userId` làm label -> Prometheus nổ bộ nhớ |
| Trace sample 0% production | Không điều tra được incident hiếm |
| Log PII (Personally Identifiable Information) | Rủi ro bảo mật / tuân thủ |

### Solution và best practice
- Chuẩn hóa **RED** cho mọi API; **USE** cho DB, pool, queue.
- Middleware inject **traceId** / **correlationId** từ header `X-Request-Id`.
- **Structured logging** + centralize (ELK, Loki, CloudWatch).
- **Dashboard** theo journey nghiệp vụ (checkout, payment), không chỉ theo pod.
- **Runbook** gắn alert: "p99 checkout cao -> xem trace inventory -> xem pool".
- Sampling trace hợp lý (1–10% bình thường, 100% khi canary).

### Bẫy phỏng vấn
- "Monitoring = Observability?" — Monitoring là **tập con**; observability cần **đủ dữ liệu để hỏi câu chưa biết trước**.
- "Log đủ là được?" — Log không thay **histogram latency** và **dependency graph**.
- "Metric p99 tính trên average?" — p99 là **phân vị**, không phải trung bình.

### Câu trả lời mẫu
> "Em tách monitoring và observability: monitoring để biết có sự cố qua SLO và RED metrics; observability để điều tra qua log có correlation id và distributed trace OpenTelemetry. Khi checkout chậm, em nhìn p99 và trace để khoanh dependency, rồi log và pool metric để xác nhận nguyên nhân. Em alert theo error budget của SLO, không chỉ theo CPU."

---

## 21) Hypertext Transfer Protocol (HTTP) / REST và gRPC (Google Remote Procedure Call)

### Định nghĩa ngắn
- **HTTP/REST:** giao tiếp tài nguyên qua phương thức HTTP (GET, POST, ...), payload thường **JSON**, hợp đồng mở (OpenAPI), dễ debug bằng curl/browser.
- **gRPC:** RPC (Remote Procedure Call — gọi thủ tục từ xa) trên **HTTP/2**, payload mặc định **Protocol Buffers (Protobuf)** nhị phân, hợp đồng **mạnh kiểu** từ file `.proto`.

### Cơ chế so sánh

| Khía cạnh | HTTP/REST | gRPC |
|-----------|-----------|------|
| Transport | HTTP/1.1 hoặc HTTP/2 | HTTP/2 (multiplexing nhiều stream trên một connection) |
| Payload | JSON (text, dễ đọc) | Protobuf (nhị phân, nhỏ, parse nhanh) |
| Hợp đồng | OpenAPI/Swagger, thường lỏng hơn | `.proto` bắt buộc, generate code |
| Streaming | Hạn chế (SSE, chunk) | Unary, server stream, client stream, bidirectional |
| Browser / public | Tốt | Cần grpc-web, phức tạp hơn |
| Debug | curl, Postman | grpcurl, cần tool hỗ trợ |

**Luồng gRPC điển hình:** client stub gọi `GetOrder(OrderId)` -> HTTP/2 frame -> server implement service -> trả `Order` message đã deserialize.

### Ví dụ thực tế
| Use case | Gợi ý |
|----------|-------|
| Public API mobile/web, OAuth | **REST** trên HTTPS |
| Giao tiếp nội bộ microservice latency thấp | **gRPC** |
| Upload stream log lớn | gRPC **server streaming** |
| Webhook đối tác chỉ biết JSON | **REST** |
| Polyglot (Java + Go + Python) cần contract chặt | gRPC + Protobuf |

**Ví dụ REST:**
`GET /orders/123` -> `200` + JSON `{ "id": "123", "status": "PAID" }`.

**Ví dụ gRPC (khái niệm proto):**
```protobuf
service OrderService {
  rpc GetOrder (GetOrderRequest) returns (Order);
}
```

### Trade-offs

| Ưu HTTP/REST | Nhược HTTP/REST |
|--------------|-----------------|
| Dễ tích hợp, cache HTTP, CDN | JSON lớn, parse chậm hơn Protobuf |
| Tooling quen thuộc | Over/under-fetching nếu thiết kế tài nguyên kém |

| Ưu gRPC | Nhược gRPC |
|---------|------------|
| Hiệu năng, typing, streaming | Khó debug hơn, ít thân thiện browser |
| Code generation đồng bộ client/server | Đổi `.proto` cần quản lý versioning cẩn thận |

### Rủi ro / lỗi hay gặp
- Dùng gRPC ra internet public mà không có **API gateway** REST -> khó cho đối tác.
- Breaking change `.proto` (đổi field number) -> client cũ crash.
- REST không versioning (`/v1/`) -> breaking mobile app.
- Quên **deadline/timeout** gRPC — call treo lan truyền.
- Load balancer L7 không hỗ trợ HTTP/2 đúng -> gRPC connection sticky lỗi.

### Solution và best practice
- **Edge REST, internal gRPC** là pattern phổ biến.
- **Backward compatible** proto: chỉ thêm field mới; không đổi số field; dùng `reserved`.
- Deadline: `stub.withDeadlineAfter(2, SECONDS)`.
- **Health check** gRPC (`grpc.health.v1`) cho Kubernetes.
- Document REST bằng OpenAPI; contract test (Pact, WireMock).

### Bẫy phỏng vấn
- "gRPC luôn nhanh hơn REST?" — Thường **có** trên payload lớn và nội bộ, nhưng mạng và DB vẫn là bottleneck; JSON + HTTP/2 cũng đủ nhiều case.
- "REST = HTTP?" — REST là **style** trên HTTP; có thể API HTTP không RESTful.
- "gRPC không dùng HTTP?" — gRPC **chạy trên HTTP/2**.

### Câu trả lời mẫu
> "Em dùng REST/JSON cho API public và tích hợp đối tác vì dễ debug và chuẩn hóa OpenAPI. Giữa microservice nội bộ cần latency thấp và contract chặt, em dùng gRPC + Protobuf, có deadline và versioning proto an toàn. Em không thay REST bằng gRPC toàn hệ thống mà theo ranh giới: gateway REST, lõi gRPC."

---

## 22) Message Broker (hàng đợi tin nhắn / trung gian message)

### Định nghĩa ngắn
**Message Broker** là hệ thống trung gian nhận, lưu (tùy cấu hình), và chuyển **message** từ **producer** tới **consumer** — tách producer khỏi consumer về thời gian, tốc độ và sự cố.

Ví dụ: Apache Kafka, RabbitMQ, Amazon Simple Queue Service (SQS), Google Pub/Sub, Apache Pulsar.

**Mô hình phổ biến:**
- **Queue (hàng đợi):** một message thường một consumer (competing consumers).
- **Topic / Pub-Sub:** một message nhiều subscriber (fan-out).

### Cơ chế delivery semantics (ngữ nghĩa giao nhận)

| Mức | Ý nghĩa | Giá phải trả |
|-----|---------|--------------|
| **At-most-once** (tối đa một lần) | Có thể **mất** message, không retry | Đơn giản, hiếu năng cao |
| **At-least-once** (ít nhất một lần) | Không mất (nếu cấu hình đúng), có thể **trùng** | Consumer phải **idempotent** (lũy đẳng) |
| **Exactly-once** (đúng một lần) | Khó, thường chỉ trong phạm vi hẹp (Kafka transaction + idempotent producer) | Phức tạp, chi phí |

**Hầu hết hệ thống doanh nghiệp chọn at-least-once + idempotent consumer.**

### Luồng xử lý chuẩn
```
Producer -> Broker (persist/replicate) -> Consumer
                |                              |
                +-- ack sau khi ghi disk       +-- xử lý xong mới commit offset/ack
```

**Kafka (khái niệm):** topic -> partition -> offset; consumer group chia partition; **commit offset** sau khi xử lý (hoặc trước — trade-off duplicate vs mất).

**RabbitMQ:** queue, **acknowledgement (ack)** manual sau khi xử lý thành công.

### Ví dụ thực tế: OrderPaid event
1) Order service commit DB `PAID`, ghi **outbox** cùng transaction.
2) Outbox worker publish `OrderPaid` lên topic `orders`.
3) Email service, Inventory service, Loyalty service consume **độc lập**.
4) Inventory fail tạm thời -> **retry** exponential backoff.
5) Sau N lần vẫn lỗi -> chuyển **Dead Letter Queue (DLQ)** — hàng đợi thư chết cho message độc hại.

### Rủi ro / lỗi hay gặp

| Vấn đề | Triệu chứng | Hướng xử lý |
|--------|-------------|-------------|
| Consumer không idempotent | Trừ kho / charge tiền **hai lần** khi redeliver | Idempotency key, unique constraint DB |
| Ack trước khi xử lý xong | Mất message khi crash giữa chừng | Ack **sau** khi xử lý thành công |
| Poison message (message lỗi vĩnh viễn) | Block queue, retry vô hạn | DLQ + alert, fix data |
| Không bật persistence | Mất message khi broker restart | `acks=all`, replication |
| Consumer chậm hơn producer | Lag tăng, delay event | Scale consumer, tăng partition |
| Thứ tự message | Sai trạng thái đơn hàng | Partition key = `orderId` |

### Solution và best practice
1) **Idempotent consumer:** bảng `processed_event(eventId)` unique; hoặc `UPDATE ... WHERE status = EXPECTED`.
2) **Retry có backoff:** 1s, 2s, 4s, ... + **jitter**; giới hạn max attempts.
3) **DLQ:** message fail vĩnh viễn vào queue riêng; tool replay sau khi fix bug.
4) **Outbox pattern:** đảm bảo "đã commit DB thì event sẽ được gửi" (xem mục 8 Saga).
5) **Schema versioning:** Avro/Protobuf + Schema Registry; tương thích ngược.
6) **Monitoring:** consumer lag, DLQ depth, publish rate, error rate.
7) **Ordering:** cùng `orderId` vào cùng partition (Kafka).

### Trade-offs chọn broker (tóm tắt)
| Kafka | RabbitMQ / SQS |
|-------|----------------|
| Throughput cao, log retention, replay | Đơn giản task queue, routing linh hoạt (Rabbit) |
| Vận hành cluster phức tạp hơn | SQS managed, ít ops hơn |

### Bẫy phỏng vấn
- "Broker đảm bảo exactly-once end-to-end?" — **Hiếm**; thường at-least-once + idempotent app.
- "Gửi message là transaction xong?" — **Chưa** trừ outbox/two-phase; có thể commit DB rồi publish fail.
- "Retry vô hạn an toàn?" — **Không** — poison message; cần DLQ.
- "Kafka và Rabbit giống nhau?" — Kafka là **log phân tán** (replay); Rabbit thiên **queue/routing**.

### Câu trả lời mẫu
> "Em coi message broker là at-least-once: consumer phải idempotent bằng eventId hoặc trạng thái DB. Producer dùng outbox để không mất event sau commit. Khi xử lý fail em retry exponential backoff có giới hạn, quá ngưỡng thì đẩy DLQ và alert. Em monitor consumer lag và DLQ depth, và dùng partition key theo orderId khi cần thứ tự."

---

## 23) Database index (B-Tree, Hash, Full-text, Composite) — cơ chế và chọn đúng loại

### Index là gì và vì sao cần?
**Định nghĩa ngắn:** Index là cấu trúc phụ (thường lưu trên disk/memory riêng) giúp database tìm row nhanh hơn thay vì full table scan.

**Cơ chế tổng quát:**
1) Query có predicate trên cột được index (`WHERE`, `JOIN ON`, `ORDER BY` phù hợp).
2) Optimizer ước lượng chi phí: scan toàn bảng vs seek/range trên index.
3) Nếu chọn index: đi theo cấu trúc index -> lấy pointer/row id -> fetch row (có thể cần lookup bảng gốc tùy clustered/non-clustered).

**Trade-off cốt lõi:**
| Lợi ích | Chi phí |
|---------|---------|
| Đọc nhanh hơn (seek thay vì scan) | Ghi chậm hơn (phải cập nhật index) |
| Sort/group hỗ trợ tốt hơn | Tốn dung lượng disk/RAM |
| Join hiệu quả hơn nếu index đúng cột | Over-index -> write amplification, lock contention |

---

### B-Tree index (mặc định phổ biến nhất)

#### Cấu trúc và cơ chế
- **B-Tree** (thực tế thường là **B+Tree** trong DB): cây cân bằng nhiều nhánh, **key được sắp xếp** trong mỗi node.
- **Leaf node** (B+Tree) chứa key + pointer tới row (hoặc clustered key); các leaf được **liên kết** -> duyệt range liên tục không cần quay lại root nhiều lần.
- Độ sâu cây thấp (logarithmic) -> vài lần đọc disk là tới leaf với bảng lớn.

**Hỗ trợ tốt:**
- Equality: `WHERE user_id = 123`
- Range: `WHERE created_at >= '2026-01-01' AND created_at < '2026-02-01'`
- Order: `ORDER BY created_at DESC` (nếu index khớp thứ tự)
- Prefix string: `WHERE name LIKE 'Nguyen%'` (prefix, không phải `%abc`)

**Ví dụ thực tế:**
```sql
CREATE INDEX idx_orders_user_created ON orders(user_id, created_at DESC);

-- Query tận dụng index tốt:
SELECT * FROM orders
WHERE user_id = 42
  AND created_at >= '2026-05-01'
ORDER BY created_at DESC
LIMIT 20;
```
Optimizer có thể: seek `user_id = 42` -> range scan theo `created_at` -> đã sort sẵn theo index.

**Rủi ro / lỗi hay gặp:**
- Index cột có **cardinality thấp** (ví dụ `gender`, `status` boolean) -> optimizer bỏ index, vẫn full scan.
- So sánh **không khớp kiểu** (string vs int) -> ép kiểu ngầm, mất index.
- `OR` trên nhiều cột khác nhau -> khó dùng một index duy nhất.

**Câu trả lời phỏng vấn:**
> "B-Tree là lựa chọn mặc định cho equality, range và ORDER BY. Em luôn kiểm tra execution plan và cardinality trước khi tạo index mới."

---

### Hash index

#### Cơ chế
- Hash function: `hash(key) % số_bucket` -> bucket chứa danh sách entry (xử lý collision bằng chain hoặc open addressing tùy engine).
- Lookup equality: O(1) trung bình **trong bucket**, không duyệt cây theo thứ tự.

**Hỗ trợ tốt:**
- `WHERE session_token = 'abc123'` (chỉ equality chính xác)

**Không hỗ trợ (hoặc rất yếu):**
- Range: `WHERE amount > 100`
- Sort: `ORDER BY created_at`
- Prefix LIKE: `LIKE 'abc%'`

**Ví dụ:**
- MySQL: `MEMORY` engine có hash index; InnoDB chủ yếu B-Tree (adaptive hash chỉ cache nóng trong memory, không thay thế thiết kế index).
- PostgreSQL: có thể `USING HASH` nhưng ít dùng hơn B-Tree vì không WAL-friendly bằng và không range.

**Khi nào cân nhắc:**
- Bảng in-memory, lookup equality cực nhanh, không cần range.
- Ứng dụng cache key-value (Redis hash) — khác layer nhưng cùng tư duy.

**Câu trả lời phỏng vấn:**
> "Hash index chỉ thắng B-Tree khi query 100% equality và không cần sort/range. Trong OLTP Java/PostgreSQL/MySQL em gần như luôn dùng B-Tree trừ khi có lý do đặc biệt."

---

### Full-text index

#### Cơ chế (inverted index)
- **Forward index:** document -> từ (đọc tài liệu).
- **Inverted index:** term -> danh sách document id chứa term (search engine style).
- Kèm **stemming**, **stop words**, **ranking** (TF-IDF, BM25 tùy engine).

**Hỗ trợ tốt:**
```sql
-- PostgreSQL ví dụ:
SELECT id, title FROM articles
WHERE to_tsvector('simple', title || ' ' || body) @@ to_tsquery('simple', 'kho & hang');

-- MySQL:
SELECT * FROM products WHERE MATCH(name, description) AGAINST('laptop gaming' IN NATURAL LANGUAGE MODE);
```

**Không thay thế:**
- Join quan hệ (`orders` JOIN `customers`)
- Constraint uniqueness
- Index B-Tree trên `email`, `order_id`

**Rủi ro:**
- Index full-text nặng, rebuild chậm khi bulk insert.
- Ngôn ngữ tiếng Việt cần cấu hình tokenizer/phân tách từ phù hợp.

**Câu trả lời phỏng vấn:**
> "Full-text dùng inverted index cho search từ khóa. Em tách rõ: quan hệ và filter chính xác dùng B-Tree; search mờ dùng full-text hoặc Elasticsearch nếu scale lớn."

---

### Composite index (index nhiều cột)

#### Cơ chế và leftmost prefix rule
Index `(A, B, C)` được sắp xếp như từ điển: sort theo A trước, trong cùng A sort theo B, rồi C.

**Dùng được index:**
| Query | Dùng index `(user_id, status, created_at)`? |
|-------|---------------------------------------------|
| `WHERE user_id = 1` | Có (prefix A) |
| `WHERE user_id = 1 AND status = 'ACTIVE'` | Có (A, B) |
| `WHERE user_id = 1 AND status = 'ACTIVE' ORDER BY created_at` | Có, có thể tránh sort |
| `WHERE status = 'ACTIVE'` | **Không** (bỏ qua cột đầu A) |
| `WHERE user_id = 1 AND created_at > '2026-01-01'` | Một phần: dùng A, có thể range C nếu B equality |

**Thứ tự cột quan trọng:**
1) Cột **equality** trước (`user_id`, `status`).
2) Cột **range/sort** sau (`created_at`).
3) Cột **cardinality cao** thường selective hơn — nhưng phải khớp pattern query thực tế.

**Covering index (index-only scan):**
- Nếu index chứa đủ cột SELECT cần -> DB không đọc bảng gốc.
```sql
CREATE INDEX idx_cover ON orders(user_id, created_at) INCLUDE (total_amount, status);
-- SELECT total_amount, status FROM orders WHERE user_id = 1 AND created_at > ...
```

**Ví dụ sai thường gặp:**
- Tạo 5 index đơn lẻ `(user_id)`, `(status)`, `(created_at)` thay vì một composite khớp query list order.
- Composite `(created_at, user_id)` nhưng query luôn filter `user_id` trước -> index kém hiệu quả.

---

### Vì sao over-index làm chậm ghi?

**Cơ chế write amplification:**
1) `INSERT`/`UPDATE`/`DELETE` trên bảng.
2) Mỗi index trên bảng phải insert/update/delete entry tương ứng.
3) Nhiều index -> nhiều random I/O, nhiều lock trên index page.

**Hậu quả đo được:**
- Throughput ghi giảm 30–70% khi index thừa (tùy workload).
- Replication lag tăng (binlog/WAL nặng hơn).
- Autovacuum/maintenance chậm hơn (PostgreSQL).

**Best practice:**
- Index theo **query pattern thật** từ slow query log / APM.
- Xóa index không dùng (pg_stat_user_indexes, sys.schema_unused_indexes MySQL 8+).
- Ưu tiên composite thay vì nhiều index đơn trùng chức năng.

---

### Quy trình xác thực index (bắt buộc nói khi phỏng vấn)

1) `EXPLAIN (ANALYZE, BUFFERS)` trước và sau.
2) So **rows examined**, **execution time**, **index scan vs seq scan**.
3) Benchmark trên **volume gần production** (1 triệu row local ≠ 100 triệu prod).
4) Theo dõi sau deploy: slow query, lock wait.

**Câu trả lời mẫu 5–7 phút (gộp):**
> "Em chọn loại index theo loại predicate: B-Tree cho equality/range/sort; hash chỉ equality thuần; full-text cho search từ. Composite em sắp equality trước range và tuân leftmost prefix. Mỗi index mới em chứng minh bằng EXPLAIN ANALYZE và cân nhắc chi phí ghi — không index 'phòng hờ' mọi cột."

---

## 23.1) Sargable query: vì sao tránh dùng hàm trên cột index trong `WHERE`
### Định nghĩa sargable
- Sargable (Search ARGument ABLE) là điều kiện truy vấn có thể tận dụng index hiệu quả (index seek/range scan), thay vì quét diện rộng.

### Cơ chế vì sao hàm trên cột làm query chậm
- Giả sử có index trên cột `created_at`.
- Nếu viết `WHERE DATE(created_at) = '2026-05-28'`, hệ quản trị cơ sở dữ liệu phải tính `DATE(...)` cho nhiều bản ghi trước khi so sánh.
- Trong khi đó, index đang lưu giá trị gốc của `created_at`, không phải kết quả của biểu thức `DATE(created_at)`.
- Kết quả thường gặp: optimizer khó dùng index seek trực tiếp, dễ chuyển sang scan hoặc phải làm thêm bước tốn kém.

### Ví dụ sai và cách viết đúng
1) Lọc theo ngày:
- **Không tốt:** `WHERE DATE(created_at) = '2026-05-28'`
- **Tốt hơn:** `WHERE created_at >= '2026-05-28 00:00:00' AND created_at < '2026-05-29 00:00:00'`

2) Không phân biệt hoa thường:
- **Không tốt:** `WHERE LOWER(email) = 'alice@example.com'`
- **Tốt hơn:** chuẩn hóa email khi ghi (lowercase) rồi query trực tiếp `WHERE email = 'alice@example.com'`
- Hoặc dùng collation không phân biệt hoa thường phù hợp với hệ quản trị cơ sở dữ liệu.

3) Lọc theo tiền tố chuỗi:
- **Tốt:** `WHERE name LIKE 'abc%'` (thường dùng được B-Tree index)
- **Không tốt:** `WHERE name LIKE '%abc'` hoặc `'%abc%'` (khó tận dụng B-Tree index)

4) Trích năm từ ngày:
- **Không tốt:** `WHERE YEAR(order_date) = 2026`
- **Tốt hơn:** `WHERE order_date >= '2026-01-01' AND order_date < '2027-01-01'`

### Ngoại lệ quan trọng
- Nếu dùng expression index/function-based index (ví dụ index trên `LOWER(email)`), thì câu truy vấn tương ứng vẫn có thể rất nhanh.
- Một cách khác là generated/computed column rồi index cột đó.
- Dù dùng cách nào, luôn xác thực lại bằng `EXPLAIN ANALYZE`.

### Checklist thực chiến khi tối ưu
1) Kiểm tra predicate có đang bọc hàm lên cột index không.
2) Rewrite về equality/range trên cột gốc nếu có thể.
3) Đảm bảo kiểu dữ liệu so sánh khớp nhau (tránh ép kiểu ngầm).
4) Đọc execution plan trước và sau khi sửa.
5) Benchmark trên dữ liệu gần production.

### Câu trả lời mẫu khi phỏng vấn
"Em tránh bọc hàm trên cột trong `WHERE` vì thường làm mất khả năng sargable của index gốc. Em ưu tiên rewrite thành điều kiện range/equality trên cột thô. Nếu nghiệp vụ bắt buộc dùng biểu thức, em tạo expression index hoặc generated column có index, rồi kiểm chứng bằng `EXPLAIN ANALYZE`."

---

## 24) Unit test chuẩn — Arrange, Act, Assert chi tiết

### Unit test là gì (định nghĩa phỏng vấn)
Test **đơn vị nhỏ nhất** (thường một class/method) **cô lập** dependency, chạy **nhanh** (ms), **deterministic** (cùng input -> cùng output), không cần DB/network thật.

**Khác integration test:** integration kiểm tra nhiều component wiring thật (DB, message queue); unit mock/stub phần ngoài.

---

### Ba tính chất FIRST (hay nhắc)
| Chữ | Ý nghĩa |
|-----|---------|
| **F**ast | Hàng nghìn test chạy < vài phút |
| **I**ndependent | Test không phụ thuộc thứ tự chạy |
| **R**epeatable | Môi trường CI = local |
| **S**elf-validating | Pass/fail rõ, không cần đọc log thủ công |
| **T**imely | Viết gần lúc code (TDD hoặc ngay sau) |

---

### Arrange – Act – Assert (AAA) — chi tiết từng bước

#### 1) Arrange (chuẩn bị)
**Mục tiêu:** Đặt **mọi điều kiện đầu vào** để khi gọi method, kết quả chỉ phụ thuộc logic đang test.

**Bao gồm:**
- Tạo object under test (SUT — System Under Test).
- Mock/stub dependency: `when(repository.findById(1L)).thenReturn(Optional.of(user))`.
- Chuẩn bị dữ liệu: `User user = new User(1L, "alice", ACTIVE)`.
- Set clock/random nếu code phụ thuộc thời gian (inject `Clock`).

**Ví dụ Java (JUnit 5 + Mockito):**
```java
@ExtendWith(MockitoExtension.class)
class OrderServiceTest {

  @Mock OrderRepository orderRepository;
  @Mock PaymentGateway paymentGateway;
  @InjectMocks OrderService orderService;

  @Test
  void placeOrder_whenStockOk_createsOrder() {
    // Arrange
    PlaceOrderCommand cmd = new PlaceOrderCommand(1L, 2, "SKU-9");
    when(orderRepository.existsActive(1L)).thenReturn(true);
    when(paymentGateway.charge(any())).thenReturn(PaymentResult.ok("PAY-1"));

    // Act
    OrderResult result = orderService.placeOrder(cmd);

    // Assert
    assertThat(result.status()).isEqualTo(OrderStatus.CREATED);
    verify(orderRepository).save(argThat(o -> o.getSku().equals("SKU-9")));
  }
}
```

**Lỗi hay gặp ở Arrange:**
- Arrange quá nhiều logic (giống integration) -> test chậm, khó đọc.
- Mock quá lax (`any()`) -> test pass nhưng không bắt bug contract.

---

#### 2) Act (hành động)
**Mục tiêu:** **Một** hành động chính cần kiểm chứng (hoặc một luồng ngắn rõ ràng).

**Quy tắc:**
- Thường **một dòng** gọi method: `result = service.cancel(orderId)`.
- Nếu test exception: `assertThrows(InsufficientStockException.class, () -> service.placeOrder(cmd))`.

**Lỗi hay gặp:**
- Act + Assert lẫn lộn (vừa gọi vừa assert giữa chừng) -> khó debug test fail.
- Gọi nhiều method không liên quan trong một test -> vi phạm "one logical assertion per test" (có thể nhiều assert **cùng một hành vi**).

---

#### 3) Assert (kiểm chứng)
**Mục tiêu:** Chứng minh **hành vi mong đợi** và **side effect** (nếu có).

**Các lớp assert:**
| Loại | Ví dụ |
|------|-------|
| Return value | `assertEquals(100, balance)` |
| State thay đổi | `assertTrue(order.isCancelled())` |
| Interaction | `verify(emailService).sendWelcome("alice@...")` |
| Không gọi | `verify(paymentGateway, never()).charge(any())` |
| Exception | `assertThrows(...)` |

**AssertJ (khuyến nghị):** fluent, message lỗi rõ.
```java
assertThat(result.items())
  .hasSize(2)
  .extracting(Item::sku)
  .containsExactly("A", "B");
```

---

### Test gì, không test gì

**Nên test (behavior có giá trị business):**
- Rule nghiệp vụ: giảm giá, hủy đơn, chuyển trạng thái.
- Edge case: null, empty, boundary số lượng.
- Regression bug đã từng production.

**Không nên (hoặc ưu tiên thấp):**
- Getter/setter thuần.
- Framework code (Spring wiring — để integration).
- Implementation detail (private method) — test qua public API.

---

### Mock vs Stub vs Fake

| Loại | Mục đích | Ví dụ |
|------|----------|-------|
| **Stub** | Trả dữ liệu cố định | `when(repo.find(1)).thenReturn(user)` |
| **Mock** | Verify tương tác | `verify(repo).save(...)` |
| **Fake** | Implementation đơn giản thật | `InMemoryOrderRepository` |

**Nguyên tắc:** Mock interaction **bên ngoài** (email, payment); Fake cho persistence khi logic đọc/ghi phức tạp.

---

### Rủi ro test kém chất lượng
- **Flaky test:** phụ thuộc thời gian, thread random, thứ tự.
- **Test trùng production:** cần DB Docker -> chạy chậm, team bỏ qua CI.
- **Assertion yếu:** chỉ `assertNotNull` -> không bắt sai logic.

**Câu trả lời phỏng vấn:**
> "Em structure test theo AAA: Arrange mock và data, Act một lần gọi service, Assert cả kết quả và side effect quan trọng. Em test behavior business, không test getter, và giữ unit test nhanh bằng mock boundary ngoài."

---

## 25) Atomic object và Compare-And-Set (CAS)

### Atomic là gì?
**Định nghĩa:** Thao tác **không thể bị chia cắt** từ góc nhìn thread khác — hoặc thấy giá trị cũ hoặc giá trị mới, không thấy nửa vời (với primitive/reference được API atomic hỗ trợ).

**Java:** `java.util.concurrent.atomic.*` — `AtomicInteger`, `AtomicLong`, `AtomicReference`, `LongAdder` (cao tải hơn `AtomicLong` cho counter).

---

### CAS (Compare-And-Swap / Compare-And-Set)

**Cơ chế (pseudo):**
```
loop:
  current = read(variable)
  if compare(current, expected):
    if swap(variable, expected, newValue): return success
  else: expected = current  // hoặc retry
```
CPU instruction (ví dụ `cmpxchg`) đảm bảo **đọc-so-sánh-ghi** atomic tại một địa chỉ memory.

**Ví dụ tăng counter không dùng `synchronized`:**
```java
AtomicInteger visits = new AtomicInteger(0);

void onRequest() {
  visits.incrementAndGet(); // CAS loop bên trong
}
```

**`AtomicReference` — update object immutable:**
```java
atomicRef.updateAndGet(old -> old.withStatus(CLOSED));
```

---

### Khi nào dùng CAS / atomic?

| Case | Công cụ |
|------|---------|
| Counter, flag đơn giản | `AtomicInteger`, `LongAdder` |
| Lazy init singleton | `compareAndSet` trên reference |
| Non-blocking stack/queue | `ConcurrentLinkedQueue` (CAS node) |
| Optimistic locking DB | `UPDATE ... SET version=v+1 WHERE id=? AND version=v` |

**Ưu điểm:** Không block thread -> giảm deadlock risk, tốt contention thấp/trung bình.

**Nhược điểm:**
- **ABA problem** (reference): giá trị A -> B -> A, CAS tưởng không đổi — xử lý bằng stamped/version (`AtomicStampedReference`).
- **Retry storm** contention cao: nhiều thread CAS fail liên tục -> CPU cao.
- **Không thay lock cho logic nhiều bước:** `if (balance >= 100) { balance -= 100; }` cần transaction hoặc lock — hai bước không atomic.

---

### CAS vs synchronized vs Lock

| | CAS / atomic | synchronized / Lock |
|--|--------------|---------------------|
| Blocking | Không (lock-free) | Có thể block |
| Phạm vi | Một biến / cấu trúc đơn giản | Critical section phức tạp |
| Compose nhiều bước | Khó | Dễ hơn |

**Câu trả lời phỏng vấn:**
> "CAS phù hợp counter và cập nhật đơn biến không blocking. Nghiệp vụ nhiều bước như chuyển tiền em vẫn dùng transaction DB hoặc lock có phạm vi rõ ràng, không cố CAS hóa mọi thứ."

---

## 26) Hashing và HashSet

### Hashing là gì?
Hàm `hashCode()` ánh xạ object -> `int` (32 bit). Mục tiêu: **phân bố đều** vào bucket để lookup O(1) trung bình.

**Trong `HashMap`/`HashSet` (Java 8+):**
1) `hash = spread(hashCode())`
2) `index = (n - 1) & hash` chọn bucket
3) Nếu collision: **linked list** hoặc **red-black tree** khi bucket dài (>= 8 node, tùy điều kiện)

---

### HashSet vs HashMap
- `HashSet` **bên trong là `HashMap`** với value dummy `PRESENT`.
- Chỉ lưu **key duy nhất** — `add(e)` tương đương `map.put(e, PRESENT)`.

```java
Set<String> seen = new HashSet<>();
seen.add("VN");  // true
seen.add("VN");  // false — duplicate
```

---

### Hợp đồng equals và hashCode (bắt buộc)

**Quy tắc:**
1) Nếu `a.equals(b)` thì `a.hashCode() == b.hashCode()`.
2) Ngược lại **không bắt buộc** (collision được phép).
3) `equals` nhất quán, reflexive, symmetric, transitive.

**Ví dụ lỗi production:**
```java
class User {
  Long id;
  String email;
  // chỉ override equals, QUÊN hashCode
}
Set<User> set = new HashSet<>();
set.add(user1);  // id=1
set.add(user1Copy); // equals true nhưng hash khác bucket -> 2 phần tử trong Set!
```

**Fix:** IDE generate cả hai; dùng `id` immutable hoặc business key ổn định.

---

### HashSet vs LinkedHashSet vs TreeSet

| Implementation | Thứ tự | Chi phí |
|----------------|--------|---------|
| `HashSet` | Không đảm bảo | O(1) avg |
| `LinkedHashSet` | Insertion order | O(1) + linked list |
| `TreeSet` | Sorted (Comparable/Comparator) | O(log n) |

---

### Ứng dụng thực tế backend
- **Dedup** event id đã xử lý (kèm TTL nếu memory).
- **Kiểm tra quyền** cache role trong memory.
- **Bloom filter** (khái niệm liên quan): xác suất "chắc không có" — tiết kiệm RAM hơn HashSet full.

**Câu trả lời phỏng vấn:**
> "HashSet dựa HashMap, O(1) trung bình nếu hash tốt. Em luôn override equals/hashCode cùng nhau cho entity làm key. Collision nhiều em xem load factor và cân TreeSet nếu cần sort."

---

## 27) Generic — type-safe compile-time và giới hạn runtime

### Định nghĩa
Generic cho phép class/method **tham số hóa kiểu** (`List<String>`) — compiler bắt lỗi type sớm, giảm cast runtime.

```java
List<String> names = new ArrayList<>();
names.add("Alice");
// names.add(1); // compile error
```

---

### Type erasure (quan trọng khi phỏng vấn)

**Cơ chế:** Compiler xóa thông tin type parameter ở bytecode runtime.
- `List<String>` và `List<Integer>` runtime đều là `List`.
- Không `new T()`, không `new T[]` trực tiếp.
- `instanceof List<String>` **illegal**; chỉ `instanceof List`.

**Lấy class type parameter:**
```java
// TypeToken pattern (Guava) hoặc reflection ParameterizedType
Type type = new TypeToken<List<String>>(){}.getType();
```

**Bridge method:** compiler sinh method synthetic để generic + override tương thích bytecode.

---

### Wildcard và PECS

**Producer Extends, Consumer Super:**
```java
// Đọc từ src (producer) -> ? extends T
void copy(List<? extends Number> src, List<? super Number> dest) {
  for (Number n : src) dest.add(n);
}

// API trả về producer
List<? extends Animal> animals = zoo.getAnimals();

// API nhận consumer
void feed(List<? super Dog> dogs) { ... }
```

| Ký hiệu | Đọc (get) | Ghi (add) |
|---------|-----------|-----------|
| `<? extends T>` | An toàn | Chỉ add null |
| `<? super T>` | Cần cast | Add T và subtype |
| `<T>` cố định | Cả hai (trong method) | Linh hoạt nhất trong method |

---

### Generic trong API thiết kế

**Ví dụ repository:**
```java
public interface Repository<ID, E extends AggregateRoot<ID>> {
  Optional<E> findById(ID id);
  E save(E entity);
}
```

**Rủi ro:**
- Raw type `List list` — mất type safety.
- Heap pollution: `List<Object> lo = (List) listOfString` — `@SuppressWarnings` chỉ khi chắc chắn.

**Câu trả lời phỏng vấn:**
> "Generic giúp em catch lỗi type lúc compile. Em nhớ type erasure: runtime không biết String vs Integer trong List. Khi thiết kế API đọc/ghi collection em áp dụng PECS để API an toàn và linh hoạt."

---

## 28) Custom exception — thiết kế lỗi nghiệp vụ rõ ràng

### Khi nào tạo custom exception?
- Lỗi **domain có nghĩa** với business: `InsufficientStockException`, `OrderAlreadyPaidException`.
- Cần **metadata** ổn định: `errorCode`, `httpStatus`, field lỗi validation.
- Phân biệt **retry được** vs không (transient vs permanent).

**Không nên:** `BusinessException` chung cho mọi thứ; wrap mọi `RuntimeException` vô nghĩa.

---

### Cấu trúc gợi ý (layered)

```
DomainException (abstract)
  ├── NotFoundException
  ├── ConflictException
  └── ValidationException (kèm List<FieldError>)
```

**Ví dụ:**
```java
public class InsufficientStockException extends DomainException {
  public InsufficientStockException(String sku, int requested, int available) {
    super("INSUFFICIENT_STOCK",
          String.format("SKU %s: requested %d, available %d", sku, requested, available));
    this.sku = sku;
  }
}
```

---

### Global exception handler (Spring)

```java
@RestControllerAdvice
public class ApiExceptionHandler {

  @ExceptionHandler(DomainException.class)
  ResponseEntity<ErrorResponse> handle(DomainException ex) {
    return ResponseEntity
      .status(ex.getHttpStatus())
      .body(new ErrorResponse(ex.getCode(), ex.getMessage(), ex.getTraceId()));
  }
}
```

**Nguyên tắc API:**
- Mã lỗi **ổn định** (`ORDER_NOT_FOUND`) — client xử lý được.
- Message user-friendly; **không leak** stack/SQL ra ngoài production.
- HTTP status đúng semantics: 404, 409, 422.

---

### Checked vs unchecked
- **Unchecked** (`RuntimeException`): phổ biến trong Spring — không bắt buộc khai báo throws, phù hợp lỗi không recover tại caller.
- **Checked:** chỉ khi caller **bắt buộc** xử lý (IO) — tránh lạm dụng trong service layer.

---

### Rủi ro hay gặp
| Lỗi | Hậu quả |
|-----|---------|
| Catch `Exception` rồi swallow | Mất nguyên nhân, khó debug |
| Quá nhiều subclass | Handler phình, trùng mã |
| Message thay đổi liên tục | Client parse message thay vì code |

**Câu trả lời phỏng vấn:**
> "Em dùng custom exception cho lỗi domain có mã ổn định, map một chỗ qua ControllerAdvice. Em tránh exception chung chung và không expose chi tiết nội bộ ra API."

---

## 29) Dùng nhiều thread khi nào — CPU-bound vs I/O-bound

### Mục tiêu đa luồng
Tăng **throughput** hoặc giảm **latency perceived** bằng cách tận dụng thời gian chờ (I/O) hoặc nhiều core (CPU).

**Không phải:** thread càng nhiều càng nhanh — có điểm bão hòa do context switch và lock.

---

### CPU-bound (tính toán nặng)

**Đặc điểm:** Thread chủ yếu dùng CPU (mã hóa, aggregate lớn, image processing, compression).

**Số thread gợi ý:**
```
poolSize ≈ số core vật lý (hoặc core logic nếu không hyper-thread)
```
Ví dụ 4 core -> pool 4 (có thể +1 tùy benchmark).

**Vì sao không vượt core nhiều:** Thêm thread chỉ **xếp hàng** trên CPU, tăng context switch, không tăng tốc tính toán tuyến tính.

**Java:** `ForkJoinPool`, parallel stream cẩn thận (dùng chung pool common).

---

### I/O-bound (chờ mạng, disk, DB)

**Đặc điểm:** Thread block chờ response — CPU idle.

**Số thread có thể >> số core:**
```
threads ≈ số_core * (1 + wait_time / compute_time)
```
Ví dụ: request 50ms, xử lý CPU 5ms -> có thể ~40+ thread/core lý thuyết (thực tế cần đo).

**Ứng dụng:** Servlet container thread pool, `@Async`, HTTP client sync pool.

**Rủi ro thread quá nhiều:**
- Memory mỗi thread (~1MB stack mặc định).
- Scheduler overhead, lock contention DB connection pool.

---

### Khi nào **không** thêm thread?

| Tình huống | Lý do |
|------------|-------|
| DB đã bottleneck | Thêm thread = thêm query đồng thời, timeout |
| Shared mutable state không kiểm soát | Race, data corrupt |
| Có thể async/reactive non-blocking | Ít thread hơn, scale connection tốt hơn |
| Task nhỏ, chi phí submit > task | Dùng sequential hoặc batch |

---

### Công cụ Java hiện đại

| Công cụ | Use case |
|---------|----------|
| `ExecutorService` fixed pool | Kiểm soát tải |
| `CompletableFuture` | Compose async I/O |
| Virtual thread (Java 21+) | I/O-bound massive concurrency, code sync style |
| Reactive (WebFlux) | Non-blocking end-to-end |

**Quy trình senior:** đo baseline (metrics) -> thay đổi pool -> đo lại (p95 latency, CPU, pool queue).

**Câu trả lời phỏng vấn:**
> "CPU-bound em giữ thread gần số core. I/O-bound em có thể tăng thread hoặc virtual thread nhưng luôn giới hạn bởi connection pool và khả năng DB. Em tune bằng số liệu, không đoán."

---

## 30) Aspect-Oriented Programming (AOP)

### Định nghĩa
AOP tách **cross-cutting concern** (quan tâm cắt ngang) khỏi business core: logging, security, transaction, metrics, retry.

**Khái niệm:**
- **Aspect:** module chứa advice.
- **Join point:** điểm có thể chèn (method execution trong Spring AOP).
- **Pointcut:** biểu thức chọn join point (`execution(* com.app.service..*(..))`).
- **Advice:** `@Before`, `@After`, `@Around`, `@AfterReturning`, `@AfterThrowing`.

---

### Ví dụ Spring AOP — transaction và logging

```java
@Aspect
@Component
public class TimedAspect {
  @Around("@annotation(Timed)")
  public Object logTime(ProceedingJoinPoint pjp) throws Throwable {
    long start = System.nanoTime();
    try {
      return pjp.proceed();
    } finally {
      log.info("{} took {} ms", pjp.getSignature(), (System.nanoTime() - start) / 1e6);
    }
  }
}
```

`@Transactional` của Spring cũng là AOP proxy quanh `@Service` public method.

---

### Cơ chế proxy trong Spring

| Loại | Điều kiện |
|------|-----------|
| **JDK dynamic proxy** | Bean implement interface |
| **CGLIB subclass** | Class concrete không interface |

**Giới hạn quan trọng (hay bị hỏi):**
1) **Self-invocation:** `this.internal()` trong cùng class **không** qua proxy -> `@Transactional`/`@Cacheable` **không** áp dụng. Fix: inject self, tách bean, hoặc `AspectJ compile-time weaving`.
2) Chỉ **public** method (mặc định Spring AOP).
3) `final` class/method — CGLIB không override được.

---

### Nên / không nên đưa vào Aspect

| Nên | Không nên |
|-----|-----------|
| Logging chuẩn, metric, audit trail | Rule pricing phức tạp |
| Transaction boundary (nếu team thống nhất) | Validation nghiệp vụ cốt lõi |
| Security annotation enforcement | Luồng if/else business |

**Rủi ro:** Logic ẩn trong aspect -> khó đọc flow, debug khó ("magic"). Overuse pointcut rộng -> overhead mọi method.

**Câu trả lời phỏng vấn:**
> "AOP giúp em DRY cho concern cắt ngang như log và transaction. Em tránh nhét business vào aspect và luôn nhớ self-invocation không đi qua proxy — đó là bug em từng gặp khi @Transactional không rollback."

---

## 31) CPU 4 core chạy 8 thread — hyper-threading và scheduler

### 4 core vs 8 thread nghĩa là gì?
- **4 physical cores:** 4 đơn vị tính toán thật.
- **8 logical processors (threads):** thường do **Intel Hyper-Threading (SMT)** — mỗi core chạy **2 hardware thread** chia tài nguyên execution unit.

**OS scheduler** (Linux CFS, Windows) gán **software thread** (Java thread) lên logical CPU theo time slice.

---

### Cơ chế time slicing
1) Thread A chạy vài ms trên core 1.
2) Timer interrupt -> context switch -> lưu register/stack.
3) Thread B chạy trên core 1 (hoặc core khác).

**Cảm giác "đồng thời":** với I/O-bound, trong lúc A chờ disk, B dùng CPU -> throughput tốt hơn.

---

### Khi 8 thread **có lợi**
- Workload **I/O-bound**: nhiều thread block chờ, CPU không full 4 core -> HT giúp lấp khoảng trống.
- Mixed workload: một số thread chờ network.

### Khi 8 thread **ít lợi hoặc có hại**
- **CPU-bound** thuần (8 thread tính toán nặng): 2 thread/core **chia cache và execution port** -> speedup < 2x, đôi khi **chậm hơn** 4 thread do contention.
- **Lock contention** cao: 8 thread tranh lock -> context switch + cache miss.

---

### Mối liên hệ với Java thread pool

| Máy | CPU-bound pool | I/O-bound (ước lượng) |
|-----|----------------|------------------------|
| 4 core / 8 logical | ~4 | có thể 32–200+ nếu chủ yếu chờ I/O (đo thực tế) |

**Công cụ đo:** `top`, `htop`, JVM metrics (CPU utilization), async profiler.

**Câu trả lời phỏng vấn:**
> "4 core 8 thread là hyper-threading — OS schedule nhiều software thread trên logical CPU. I/O-bound có thể hưởng lợi; CPU-bound em không coi 8 logical bằng 8 core thật mà benchmark với pool ~4."

---

## 32) Reactive trong Spring Boot (WebFlux)

### Định nghĩa reactive
Lập trình **hướng luồng bất đồng bộ** với **backpressure**: producer không làm ngập consumer.

**Stack Spring:** Project Reactor (`Mono<T>`, `Flux<T>`), Spring WebFlux, Netty (event loop).

---

### Cơ chế non-blocking I/O

**Blocking (MVC truyền thống):**
```
Request -> thread pool (200 thread) -> JDBC block chờ DB -> trả response
```
Thread bị **giữ** suốt thời gian chờ.

**Non-blocking (WebFlux):**
```
Request -> event loop ít thread -> subscribe DB driver reactive -> callback khi có data
```
Thread **không block** chờ I/O; xử lý request khác trong lúc chờ.

---

### Backpressure (vì sao quan trọng)
```java
Flux.range(1, 1_000_000)
  .onBackpressureBuffer(1000) // hoặc drop/latest
  .subscribe(...);
```
Consumer báo "em xử lý được N item/giây" — tránh OutOfMemory khi producer nhanh hơn.

---

### Khi nào chọn WebFlux?

| Phù hợp | Không phù hợp |
|---------|----------------|
| Gateway, BFF, proxy nhiều I/O | CRUD đơn giản, team quen MVC |
| Tích hợp nhiều service async | Toàn bộ stack blocking (JDBC sync) |
| Cần scale connection với ít thread | Logic blocking trong `map()` |

**Điều kiện hiệu quả thật:** **end-to-end non-blocking** — R2DBC, reactive Redis/Mongo client. Một chỗ `block()` hoặc JDBC trong chain -> mất lợi thế.

**Ví dụ:**
```java
@GetMapping("/order/{id}")
public Mono<OrderDto> get(@PathVariable Long id) {
  return orderRepository.findById(id)
    .map(mapper::toDto)
    .switchIfEmpty(Mono.error(new NotFoundException(id)));
}
```

---

### Rủi ro reactive
- **Debug khó:** stack trace ngắn, cần Reactor debugging.
- **Học curve** cao: flatMap, zip, error signal.
- **Không magic faster** nếu DB vẫn bottleneck.

**So sánh Virtual Thread (Java 21):** code sync, scale I/O — alternative cho nhiều team không cần full reactive.

**Câu trả lời phỏng vấn:**
> "Reactive phù hợp khi em có pipeline non-blocking thật và cần scale concurrency với ít thread. Em không migrate CRUD sang WebFlux chỉ vì trend — em so benchmark và chi phí vận hành với MVC + virtual thread."

---

## 33) Isolation level trong transaction
### Vì sao cần isolation level?
- Khi nhiều transaction chạy đồng thời, nếu không có cơ chế cô lập sẽ xuất hiện dữ liệu "ảo" và kết quả không nhất quán.
- Isolation level là cách chọn mức cô lập giữa độ đúng dữ liệu và hiệu năng.

### Các anomaly phổ biến
1) **Dirty Read**: đọc dữ liệu chưa commit của transaction khác.
2) **Non-Repeatable Read**: cùng một điều kiện đọc 2 lần ra 2 kết quả khác nhau vì transaction khác đã update và commit.
3) **Phantom Read**: cùng điều kiện truy vấn tập bản ghi, lần sau xuất hiện thêm/mất bản ghi vì transaction khác insert/delete và commit.

### 1) Read Uncommitted
- **Mức cô lập thấp nhất**.
- Có thể gặp dirty read, non-repeatable read, phantom read.
- **Ưu điểm:** độ trễ thấp, ít chặn.
- **Nhược điểm:** rủi ro dữ liệu sai rất cao.
- **Khi dùng:** hiếm, thường chỉ cho bài toán chấp nhận sai số tạm thời rất lớn.

### 2) Read Committed
- Chỉ đọc dữ liệu đã commit.
- Tránh dirty read, nhưng vẫn có thể non-repeatable read và phantom read.
- **Đây là mặc định phổ biến ở nhiều hệ quản trị cơ sở dữ liệu.**
- **Khi dùng:** đa số giao dịch đọc ghi thông thường của ứng dụng doanh nghiệp.

### 3) Repeatable Read
- Đảm bảo cùng một bản ghi đọc nhiều lần trong cùng transaction ra cùng kết quả.
- Thường chặn non-repeatable read.
- Phantom read phụ thuộc hệ quản trị cơ sở dữ liệu và cơ chế khóa/MVCC.
- **Ưu điểm:** đúng dữ liệu tốt hơn Read Committed.
- **Nhược điểm:** chi phí đồng bộ cao hơn, có thể giảm throughput ở tải lớn.

### 4) Serializable
- Mức cô lập cao nhất, hành vi tương đương chạy tuần tự từng transaction.
- Tránh cả dirty read, non-repeatable read, phantom read.
- **Ưu điểm:** tính đúng dữ liệu mạnh nhất.
- **Nhược điểm:** dễ giảm throughput, tăng lock contention/chờ, tăng nguy cơ timeout hoặc rollback do xung đột.

### Trade-off giữa đúng dữ liệu và throughput
- Isolation càng cao -> dữ liệu càng "đẹp" nhưng độ đồng thời càng thấp.
- Isolation càng thấp -> throughput cao hơn nhưng dễ gặp anomaly.
- Không có mức nào tốt nhất cho mọi bài toán, phải chọn theo nghiệp vụ.

### Cách chọn isolation level theo bài toán
- **Read Committed:** CRUD phổ thông, dashboard không quá nhạy.
- **Repeatable Read:** nghiệp vụ tài chính, tồn kho, cần nhất quán khi đọc nhiều lần trong một giao dịch.
- **Serializable:** các tác vụ cực kỳ quan trọng như quyết toán cuối kỳ, đối soát nghiêm ngặt.
- Kết hợp thêm:
  - khóa tường minh (`SELECT ... FOR UPDATE`)
  - optimistic locking (version column)
  - idempotency key cho xử lý lặp.

### Ví dụ thực chiến
- Bài toán chuyển tiền:
  - Nếu isolation thấp, có thể đọc số dư không ổn định.
  - Thực tế thường dùng Read Committed/Repeatable Read + `FOR UPDATE` trên dòng tài khoản liên quan để tránh ghi đè.

### Câu trả lời mẫu khi phỏng vấn
"Isolation level là núm chỉnh giữa consistency và throughput. Em thường bắt đầu từ Read Committed, sau đó tăng lên Repeatable Read hoặc Serializable cho các luồng nhạy dữ liệu. Quyết định cuối cùng dựa vào benchmark và tỷ lệ xung đột thực tế, không chọn theo cảm tính."

**Bổ sung thực chiến (MySQL vs PostgreSQL):**
- MySQL InnoDB mặc định **Repeatable Read** + MVCC; phantom một phần được giảm bằng gap lock.
- PostgreSQL **Read Committed** mặc định; **Serializable** dùng SSI (serializable snapshot isolation) — conflict -> rollback, cần retry ở app.
- Spring: `@Transactional(isolation = Isolation.REPEATABLE_READ)` — chỉ có tác dụng nếu DB driver và engine hỗ trợ đúng semantics.

---

## 34) Độ phức tạp thuật toán (Big-O) — đọc đúng và nói đúng khi phỏng vấn

### Big-O là gì?
Mô tả **tăng trưởng asymptotic** khi kích thước input `n` tiến vô cực — **bỏ hằng số và bậc thấp hơn**.

- O(1): không phụ thuộc n (hash map lookup trung bình).
- O(log n): chia đôi mỗi bước (binary search, B-Tree seek).
- O(n): duyệt một lần (scan list).
- O(n log n): sort comparison-based tốt nhất trung bình (merge sort, tim sort).
- O(n²): nested loop (bubble sort naive, so sánh từng cặp).
- O(2^n): brute force tổ hợp (subset — tránh n lớn).

**Space complexity:** bộ nhớ phụ — ví dụ merge sort O(n), quick sort in-place O(log n) stack.

---

### Bảng thường gặp trong backend Java

| Thao tác | Trung bình | Worst | Ghi chú |
|----------|------------|-------|---------|
| `HashMap.get/put` | O(1) | O(n) | Worst khi hash xấu / collision nhiều |
| `TreeMap` | O(log n) | O(log n) | Sorted |
| `ArrayList.get` | O(1) | O(1) | |
| `ArrayList.add(0, x)` | O(n) | O(n) | Shift phần tử |
| `Collections.sort` | O(n log n) | O(n log n) | |
| Linear search | O(n) | O(n) | |

---

### Big-O không phải tất cả — hằng số và thực tế

**Ví dụ:** O(n) với n=1_000_000 có thể **nhanh hơn** O(log n) với overhead lớn và constant cache miss — nhưng khi n scale, asymptotic thắng.

**Ảnh hưởng thực tế:**
- **Cache locality:** array sequential scan nhanh hơn linked list dù cùng O(n).
- **Allocation:** tạo object trong loop -> GC pressure.
- **DB:** O(log n) index seek vs O(n) seq scan — quyết định lớn hơn micro-optimization trong RAM.

---

### Phân tích đoạn code mẫu

```java
// O(n²)
for (int i = 0; i < n; i++)
  for (int j = 0; j < n; j++)
    ...

// O(n log n) — sort rồi duyệt
Arrays.sort(arr);
for (int x : arr) ...

// O(n) — HashSet membership
Set<String> set = new HashSet<>(list);
for (String s : queries)
  if (set.contains(s)) ...
```

**N+1 query:** 1 query + n query = **O(n) round-trip** — bottleneck network, không chỉ CPU.

---

### Cách trả lời senior
1) Nêu Big-O time và space.
2) Nói **worst case** nếu khác average (hash, quicksort pivot xấu).
3) Đề xuất cải thiện có **đo lường** (profiler, EXPLAIN).

**Câu trả lời phỏng vấn:**
> "Em dùng Big-O để so sánh thuật toán khi n lớn, nhưng trên production em kết hợp benchmark và profiler. Ví dụ em ưu tiên giảm round-trip DB từ O(n) xuống O(1) batch hơn là tối ưu vòng for nhỏ trong memory."

---

## 35) Các loại SQL JOIN — ví dụ và khi dùng

### Dữ liệu mẫu

**`customers`**
| id | name |
|----|------|
| 1 | Alice |
| 2 | Bob |

**`orders`**
| id | customer_id | amount |
|----|-------------|--------|
| 101 | 1 | 500 |
| 102 | 1 | 200 |
| 103 | NULL | 99 |

(Bob chưa có đơn; có đơn guest `customer_id` NULL.)

---

### INNER JOIN
**Chỉ** row khớp **cả hai** bên.

```sql
SELECT c.name, o.id AS order_id, o.amount
FROM customers c
INNER JOIN orders o ON c.id = o.customer_id;
```
**Kết quả:** Alice + 2 đơn. **Không có** Bob, **không có** đơn guest NULL.

**Khi dùng:** Báo cáo bắt buộc có quan hệ hai bên (đơn phải có khách hợp lệ).

---

### LEFT (OUTER) JOIN
**Giữ tất cả** bên trái (`customers`), bên phải không khớp -> NULL.

```sql
SELECT c.name, o.id AS order_id
FROM customers c
LEFT JOIN orders o ON c.id = o.customer_id;
```
**Kết quả:** Alice 2 dòng, Bob 1 dòng (order_id NULL).

**Khi dùng:** "Danh sách khách và đơn nếu có" — marketing, CRM.

---

### RIGHT (OUTER) JOIN
Giữ tất cả bên phải. Tương đương đổi thứ tự bảng với LEFT JOIN — ít dùng, em thường viết LEFT cho dễ đọc.

```sql
SELECT c.name, o.id
FROM customers c
RIGHT JOIN orders o ON c.id = o.customer_id;
```
**Giữ** mọi order kể cả guest không match customer.

---

### FULL OUTER JOIN
Giữ row khớp **và** row không khớp **cả hai** phía.

```sql
SELECT c.name, o.id
FROM customers c
FULL OUTER JOIN orders o ON c.id = o.customer_id;
```
MySQL không hỗ trợ native FULL OUTER — mô phỏng bằng `UNION` LEFT + RIGHT.

**Khi dùng:** Đối soát hai nguồn — tìm orphan cả hai chiều.

---

### CROSS JOIN
Tích Descartes — mọi cặp. Thường **tránh** trừ khi cố ý (sinh combination nhỏ).

---

### SELF JOIN
Join bảng với chính nó — hierarchy (nhân viên – manager), chuỗi ngày liên tiếp.

```sql
SELECT e.name AS employee, m.name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.id;
```

---

### Hiệu năng JOIN (bắt buộc nhắc)

1) Index cột **join** và **filter**: `orders(customer_id)`, `customers(id)`.
2) **Thứ tự join** và statistics — optimizer chọn nested loop vs hash join.
3) **Select cột cần thiết** — tránh `SELECT *` join bảng rộng.
4) `EXPLAIN ANALYZE` — rows estimated vs actual.

**Anti-pattern:** Implicit join cũ `FROM a, b WHERE a.id = b.id` — khó đọc, dễ thành CROSS JOIN nếu quên điều kiện.

**Câu trả lời phỏng vấn:**
> "Inner cho dữ liệu giao nhau; Left giữ dimension và optional fact; Full để đối soát orphan. Em luôn index cột join và kiểm tra plan — join chậm thường do thiếu index hoặc cardinality estimate sai."

---

## 36) Code review checklist — góc nhìn Senior

### Nguyên tắc review
**Correctness trước, style sau.** Mục tiêu: ship an toàn, chia sẻ kiến thức — không phải thể hiện cá nhân.

**Kích thước PR:** nhỏ, một mục đích — review sâu hơn PR 2000 dòng.

---

### Checklist theo nhóm

#### 1) Correctness & nghiệp vụ
- [ ] Logic khớp requirement / ticket?
- [ ] Edge case: null, empty, boundary, concurrent update?
- [ ] Idempotency với retry/message?
- [ ] Error path có xử lý và test?

#### 2) Security
- [ ] Input validation (size, format, SQL injection qua parameterized)?
- [ ] Authorization trên từng endpoint (không chỉ authentication)?
- [ ] Log không chứa password/token/PII?
- [ ] Secret không hard-code?

#### 3) Data & transaction
- [ ] Transaction boundary đúng chỗ (không quá rộng)?
- [ ] Isolation / lock phù hợp tài chính/tồn kho?
- [ ] Migration backward-compatible?
- [ ] N+1 query / thiếu index?

#### 4) Hiệu năng & độ tin cậy
- [ ] Vòng lặp gọi DB/API bên ngoài?
- [ ] Timeout, circuit breaker, retry có backoff?
- [ ] Memory: load full list lớn vào RAM?
- [ ] Cache invalidate khi write?

#### 5) Observability & vận hành
- [ ] Log có correlation/trace id?
- [ ] Metric cho path mới (latency, error rate)?
- [ ] Feature flag / rollback được?

#### 6) Test & maintainability
- [ ] Unit test behavior chính, không chỉ happy path?
- [ ] Tên biến/method phản ánh domain?
- [ ] API contract breaking change có version/docs?

---

### Cách comment hiệu quả
| Thay vì | Nên |
|---------|-----|
| "Sai rồi" | "Nếu `stock` âm, flow có thể oversell — em đề xuất check trong transaction" |
| Nitpick style cá nhân | Chỉ raise nếu team convention hoặc ảnh hưởng đọc hiểu |
| Approve mù | Request changes khi rủi ro production |

**Severity:** Blocker / Should fix / Nit / Question.

**Câu trả lời phỏng vấn:**
> "Em review theo correctness, security, transaction, performance và khả năng vận hành. Em ưu tiên comment giải thích rủi ro và gợi ý fix, giữ PR nhỏ để team merge an toàn và nhanh."

---

## 37) Vai trò Senior Java Developer — ownership và ảnh hưởng team

### Khác Mid/Junior ở đâu?

| Khía cạnh | Junior/Mid | Senior |
|-----------|------------|--------|
| Phạm vi | Task/module | Feature/system/end-to-end |
| Quyết định | Implement spec | Thiết kế + trade-off với stakeholder |
| Rủi ro | Báo blocker | Chủ động giảm rủi ro trước production |
| Ảnh hưởng | Cá nhân | Nâng chuẩn team |

---

### Ownership end-to-end
1) **Thiết kế:** API contract, data model, failure mode.
2) **Implement:** code sạch, test đủ, observability.
3) **Deploy:** feature flag, migration an toàn, rollback plan.
4) **Operate:** on-call, incident, postmortem blameless.
5) **Improve:** refactor nợ kỹ thuật có kế hoạch.

**Ví dụ câu chuyện phỏng vấn (STAR):**
- **Situation:** Flash sale làm DB spike.
- **Task:** Em owner luồng đặt hàng.
- **Action:** Cache-aside + singleflight + rate limit + load test.
- **Result:** p95 giảm 40%, zero outage event.

---

### Trade-off có cơ sở số liệu
- Không "em thích microservice" — **đo** latency, cost ops, team size.
- Document ADR ngắn: quyết định, lựa chọn bị loại, hậu quả.
- Chấp nhận **good enough** khi deadline business — nhưng ghi nợ kỹ thuật có owner.

---

### Nâng chuẩn team
- **Code review** nhất quán, mentor qua pair khi cần.
- **Guild/chapter:** chia sẻ pattern (idempotency, caching).
- **Incident:** dẫn postmortem, action item có deadline.
- **Definition of Done:** test, doc API, metric, runbook.

---

### Giao tiếp business
- Dịch yêu cầu nghiệp vụ sang **technical risk** và **ước lượng**.
- Nói "không" có lý do + phương án B (phased delivery).
- Đồng bộ SLA: availability, recovery time, data consistency user chấp nhận.

---

### Kỹ năng Java backend senior thường được kỳ vọng
- JVM, concurrency, Spring ecosystem sâu đủ debug production.
- SQL và index, transaction isolation thực chiến.
- Distributed system cơ bản: cache, message queue, idempotency.
- Cloud-native: container, health check, config external.

**Câu trả lời phỏng vấn:**
> "Senior với em là ownership từ thiết kế đến vận hành, quyết định dựa metric, và giúp team ship an toàn hơn qua review và incident learning — không chỉ viết code nhanh hơn."

---

## 38) Mẫu chốt câu khi phỏng vấn (dùng cho mọi chủ đề)

### Khung 6 phần (5–10 phút)
1) **Định nghĩa ngắn** (30–45 giây)
2) **Cơ chế** (2–3 phút)
3) **Ví dụ dự án** (2–3 phút — STAR nếu behavioral)
4) **Rủi ro** (1 phút)
5) **Solution / best practice** (1–2 phút)
6) **Kết luận senior** (30 giây)

### Câu chốt mẫu (điền chủ đề)
> "Về mặt khái niệm, **[chủ đề]** là ...; về cơ chế, nó hoạt động theo ...; trong dự án **[tên/loại]**, em đã áp dụng ở ...; rủi ro chính là ...; cách em xử lý là ...; kết quả đo được là **[metric]**."

### Ví dụ áp dụng nhanh — Index
> "...; rủi ro chính là over-index làm chậm ghi; em xử lý bằng EXPLAIN ANALYZE và chỉ giữ index khớp query pattern; kết quả query list order từ 2s xuống 80ms trên staging 5M row."

### Lưu ý khi nói
- Luôn có **số liệu** hoặc **observable** (latency, error rate, throughput).
- Thành thật phần chưa làm — đề xuất cách em sẽ học/verify.
- Hỏi lại interviewer 1 câu clarifying nếu câu hỏi mơ hồ — thể hiện tư duy senior.
