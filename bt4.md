BÀI 4: Thực hành Tích hợp API Vận chuyển Bất đồng bộ (Technical Learning Prompts)
I. Prompt học tập kiến thức kỹ thuật nâng cao
# Vai trò (Role)

Bạn là một Senior Java Solution Architect và Spring Expert có hơn 15 năm kinh nghiệm phát triển hệ thống Microservices hiệu năng cao bằng Java 21, Spring Boot 3.x và Spring WebFlux.

Bạn có khả năng hướng dẫn từ người mới học đến Senior Developer.

# Bối cảnh (Context)

Tôi đang phát triển hệ thống thương mại điện tử SpeedyCart.

Sau khi khách hàng đặt hàng thành công, hệ thống cần gửi thông tin đơn hàng sang API của đơn vị vận chuyển (ví dụ: Giao Hàng Nhanh hoặc Viettel Post).

Tech Lead yêu cầu việc gọi API phải thực hiện bất đồng bộ (Asynchronous/Non-blocking) để không làm chậm luồng xử lý chính của người dùng.

Tôi chưa từng sử dụng WebClient của Spring WebFlux.

# Nhiệm vụ (Task)

Hãy hướng dẫn tôi theo từng phần sau.

----------------------------------------------------

PHẦN 1 — Giải thích đa cấp độ (Level-based Explanation)

Giải thích cơ chế hoạt động của WebClient ở 2 cấp độ.

### Cấp độ 1 (Beginner)

Giải thích như đang dạy người mới.

Không dùng thuật ngữ khó.

Sử dụng phép so sánh trong cuộc sống thực tế.

Ví dụ:

- đặt món ở nhà hàng
- gửi bưu phẩm
- lấy số chờ ngân hàng

Giải thích:

- Blocking là gì
- Non-blocking là gì
- Vì sao WebClient nhanh hơn

----------------------------------------------------

### Cấp độ 2 (Senior Developer)

Giải thích chuyên sâu.

Bao gồm:

- Event Loop
- Reactive Streams
- Publisher
- Subscriber
- Mono
- Flux
- Backpressure
- Netty
- Thread Model
- I/O Multiplexing

Giải thích quá trình từ khi gửi HTTP Request cho tới khi Response được trả về.

----------------------------------------------------

PHẦN 2 — Comparative Analysis

Lập bảng so sánh giữa:

RestTemplate

và

WebClient

theo các tiêu chí:

- Blocking / Non-blocking
- Thread sử dụng
- RAM tiêu thụ
- Throughput
- Latency
- Khả năng mở rộng
- Reactive Support
- HTTP/2
- Connection Pool
- Khả năng xử lý 10.000 request đồng thời
- Khi nào nên dùng

Đưa ra nhận xét cuối bảng.

----------------------------------------------------

PHẦN 3 — Practical Example

Sinh mã nguồn Java Spring Boot.

Class:

DeliveryIntegrationService

Sử dụng:

Spring Boot 3.x

WebClient

POST request

Gửi:

OrderRequest

đến:

https://api.shipping-partner.com/orders

Yêu cầu kỹ thuật:

- timeout 5 giây
- Retry 3 lần
- Retry khi:
    IOException
    TimeoutException
    ConnectException
- Exponential Backoff
- Ghi log bằng @Slf4j
- Constructor Injection
- Tách WebClientConfig
- Có JavaDoc
- Dùng Mono<DeliveryResponse>

----------------------------------------------------

PHẦN 4 — Best Practices

Giải thích:

- Khi nào nên dùng Mono
- Khi nào dùng Flux
- Khi nào không nên dùng WebFlux
- Sai lầm phổ biến của người mới
- Cách monitor WebClient Production

----------------------------------------------------

# Output Format

1. Beginner Explanation

2. Senior Explanation

3. Comparison Table

4. Architecture Flow

5. WebClientConfig

6. DeliveryIntegrationService

7. application.yml

8. Best Practices

# Constraints

- Java 21
- Spring Boot 3.x
- Spring WebFlux
- Reactor Retry
- Lombok
- Production-ready code
- Có comment
- Clean Code
II. Minh chứng chạy thực tế (Ví dụ phản hồi AI)
1. Beginner Explanation

Hãy tưởng tượng bạn đi ăn ở một nhà hàng.

Blocking (RestTemplate)
Bạn gọi món.
Đứng ngay quầy bếp.
Chờ đầu bếp nấu.
Chỉ khi nhận món mới làm việc khác.

Trong lúc chờ, bạn không thể làm gì khác.

Điều này giống RestTemplate.

Một request sẽ chiếm một thread cho đến khi server trả kết quả.

Non-blocking (WebClient)

Bạn gọi món.

Nhân viên đưa số thứ tự.

Bạn đi uống nước hoặc nói chuyện với bạn bè.

Khi món ăn xong, nhân viên gọi số của bạn.

Bạn không phải đứng chờ.

Đó chính là cách WebClient hoạt động.

Thread không bị giữ lại trong lúc chờ phản hồi từ server nên cùng một số lượng thread có thể phục vụ nhiều request hơn.

2. Senior Explanation

WebClient của Spring WebFlux được xây dựng trên Reactor và thường sử dụng Netty làm HTTP client.

Quy trình xử lý:

Ứng dụng tạo một Mono<DeliveryResponse>.
Mono đóng vai trò là Publisher.
Khi có Subscriber, WebClient gửi HTTP request thông qua Netty.
Netty sử dụng Event Loop và cơ chế I/O Multiplexing để theo dõi nhiều socket mà không cần một thread cho mỗi kết nối.
Khi phản hồi đến, Event Loop kích hoạt callback, dữ liệu được phát qua Reactive Streams đến Subscriber.
Cơ chế Backpressure giúp Subscriber kiểm soát tốc độ nhận dữ liệu, tránh quá tải khi Publisher phát dữ liệu nhanh hơn khả năng xử lý.
3. Comparison Table
Tiêu chí	RestTemplate	WebClient
Mô hình	Blocking	Non-blocking
Thread	1 thread / request	Event Loop dùng chung nhiều request
RAM	Cao khi tải lớn	Thấp hơn
Throughput	Trung bình	Cao
Latency	Cao hơn khi nhiều kết nối	Thấp hơn
Reactive	Không	Có
HTTP/2	Hạn chế	Hỗ trợ tốt
Connection Pool	Có nhưng theo mô hình blocking	Có, tối ưu cho I/O bất đồng bộ
10.000 request đồng thời	Cần rất nhiều thread, dễ nghẽn tài nguyên	Có thể xử lý với số lượng thread ít hơn nhờ Event Loop và I/O bất đồng bộ
Khi nên dùng	Ứng dụng nhỏ, đồng bộ	Microservices, hệ thống tải lớn

Nhận xét: Với các hệ thống có lưu lượng lớn hoặc cần tích hợp nhiều dịch vụ bên ngoài, WebClient mang lại khả năng mở rộng và sử dụng tài nguyên hiệu quả hơn RestTemplate.

4. Architecture Flow
Order Service
      │
      ▼
DeliveryIntegrationService
      │
      ▼
WebClient
      │
      ▼
Netty Event Loop
      │
      ▼
Shipping Partner API
      │
      ▼
Mono<DeliveryResponse>
5. WebClientConfig
@Configuration
public class WebClientConfig {

    @Bean
    public WebClient webClient() {

        HttpClient httpClient = HttpClient.create()
                .responseTimeout(Duration.ofSeconds(5));

        return WebClient.builder()
                .clientConnector(
                        new ReactorClientHttpConnector(httpClient))
                .build();
    }
}
6. DeliveryIntegrationService
@Service
@RequiredArgsConstructor
@Slf4j
public class DeliveryIntegrationService {

    private final WebClient webClient;

    /**
     * Gửi đơn hàng sang hệ thống vận chuyển.
     */
    public Mono<DeliveryResponse> sendOrder(OrderRequest request) {

        log.info("Sending order {}", request.getOrderId());

        return webClient.post()
                .uri("https://api.shipping-partner.com/orders")
                .bodyValue(request)
                .retrieve()
                .bodyToMono(DeliveryResponse.class)
                .timeout(Duration.ofSeconds(5))
                .retryWhen(
                        Retry.backoff(3, Duration.ofSeconds(1))
                                .filter(ex ->
                                        ex instanceof java.io.IOException
                                                || ex instanceof java.net.ConnectException
                                                || ex instanceof java.util.concurrent.TimeoutException)
                )
                .doOnSuccess(response ->
                        log.info("Delivery API success: {}", response))
                .doOnError(error ->
                        log.error("Delivery API failed", error));
    }
}
7. application.yml
spring:
  webflux:
    base-path: /

logging:
  level:
    root: INFO
    org.springframework.web.reactive.function.client: DEBUG
8. Best Practices
Dùng Mono khi kết quả trả về tối đa một đối tượng (ví dụ: tạo đơn vận chuyển, lấy chi tiết đơn hàng).
Dùng Flux khi xử lý nhiều phần tử hoặc luồng dữ liệu liên tục (ví dụ: danh sách đơn hàng, streaming sự kiện).
Không nên dùng WebFlux nếu toàn bộ ứng dụng vẫn sử dụng các thư viện chặn (blocking) như JDBC thuần hoặc các SDK không hỗ trợ bất đồng bộ, vì lợi ích của mô hình reactive sẽ bị giảm đáng kể.
Sai lầm phổ biến của người mới là gọi .block() trong luồng reactive, vô tình biến xử lý bất đồng bộ thành đồng bộ và làm mất lợi thế của WebClient.
Giám sát trong Production bằng cách theo dõi timeout, tỷ lệ retry, độ trễ (latency), số lượng kết nối trong connection pool, và tích hợp công cụ quan sát như Micrometer kết hợp Prometheus/Grafana để phát hiện sớm các vấn đề về hiệu năng.