<!-- GitAds-Verify: N92P1U5QSENLR27E8QLBBCAMZ6Z5LFAL -->

# Spring Boot Advanced Roadmap (2026)

## GitAds Sponsored

[![Sponsored by GitAds](https://gitads.dev/v1/ad-serve?source=atryx/spring-boot-advanced-roadmap@github)](https://gitads.dev/v1/ad-track?source=atryx/spring-boot-advanced-roadmap@github)

You've done the tutorials. You've built CRUD APIs. This roadmap covers everything **after** the basics — the production patterns, performance techniques, and architectural decisions that separate mid-level from senior Spring Boot engineers.

> **Star this repo** ⭐ — you'll keep coming back to this.

**Prerequisites:** You should already know Spring Boot basics (controllers, services, repositories, dependency injection, Spring Data JPA).

---

## Table of Contents

- [Architecture & Project Structure](#architecture--project-structure)
- [Spring Security Deep Dive](#spring-security-deep-dive)
- [Reactive Spring (WebFlux)](#reactive-spring-webflux)
- [Database Mastery](#database-mastery)
- [Testing Like a Pro](#testing-like-a-pro)
- [Observability & Monitoring](#observability--monitoring)
- [Performance & Optimization](#performance--optimization)
- [Spring Modulith](#spring-modulith)
- [GraalVM Native Images](#graalvm-native-images)
- [Messaging & Event-Driven](#messaging--event-driven)
- [Distributed Systems Patterns](#distributed-systems-patterns)
- [Spring AI](#spring-ai)
- [Deployment & DevOps](#deployment--devops)
- [Related Repos](#related-repos)

---

## Architecture & Project Structure

### Beyond Layered Architecture

Most tutorials teach: Controller → Service → Repository. In production, this becomes a mess at scale.

**Hexagonal Architecture (Ports & Adapters):**

```
src/main/java/com/myapp/
├── domain/                    # Pure business logic (no Spring annotations)
│   ├── model/
│   │   ├── Order.java
│   │   └── OrderStatus.java
│   ├── port/
│   │   ├── in/OrderUseCase.java          # Inbound port (interface)
│   │   └── out/OrderRepository.java       # Outbound port (interface)
│   └── service/
│       └── OrderService.java              # Implements use case
├── adapter/
│   ├── in/
│   │   ├── web/OrderController.java       # REST adapter
│   │   └── messaging/OrderEventListener.java
│   └── out/
│       ├── persistence/
│       │   ├── OrderJpaRepository.java    # Spring Data
│       │   ├── OrderJpaEntity.java        # DB entity (separate from domain)
│       │   └── OrderPersistenceAdapter.java
│       └── messaging/
│           └── OrderEventPublisher.java
└── config/
    └── BeanConfiguration.java
```

**Why this matters:**
- Domain logic has **zero Spring dependencies** — testable with plain JUnit
- Swapping databases or messaging systems doesn't touch business logic
- Clear boundaries prevent the "big ball of mud"

### Spring Modulith ⭐

The sweet spot between monolith and microservices.

```java
// Module structure (convention-based)
com.myapp
├── order/           // Module boundary
│   ├── Order.java
│   ├── OrderService.java         // Only this is public
│   └── internal/                 // Package-private internals
│       ├── OrderRepository.java
│       └── OrderMapper.java
├── inventory/
│   ├── InventoryService.java
│   └── internal/
└── shared/          // Shared kernel
    └── events/
```

```java
// Event-based inter-module communication
@Service
@Transactional
public class OrderService {

    private final ApplicationEventPublisher events;

    public void completeOrder(OrderId id) {
        // ... business logic
        events.publishEvent(new OrderCompleted(id));  // Async, loosely coupled
    }
}

// In the inventory module — reacts to order events
@Service
public class InventoryEventHandler {

    @ApplicationModuleListener  // Spring Modulith annotation
    void on(OrderCompleted event) {
        // Reserve inventory — no direct dependency on OrderService
    }
}
```

**Key tools:**
- [ ] `@ApplicationModule` verification tests
- [ ] Module dependency diagrams (auto-generated)
- [ ] Event publication log (for debugging async flows)
- [ ] Moments (externalized events to Kafka/RabbitMQ when you need to split)

---

## Spring Security Deep Dive

### OAuth 2.0 Resource Server (JWT)

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        return http
            .csrf(csrf -> csrf.disable())  // Stateless API — CSRF not needed
            .sessionManagement(sm -> sm.sessionCreationPolicy(STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/actuator/health").permitAll()
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .requestMatchers("/api/**").authenticated()
                .anyRequest().denyAll()  // Deny by default
            )
            .oauth2ResourceServer(oauth2 -> oauth2
                .jwt(jwt -> jwt.jwtAuthenticationConverter(jwtConverter()))
            )
            .build();
    }

    private JwtAuthenticationConverter jwtConverter() {
        var converter = new JwtAuthenticationConverter();
        converter.setJwtGrantedAuthoritiesConverter(jwt -> {
            // Extract roles from Keycloak/Auth0 claims
            var roles = jwt.getClaimAsStringList("roles");
            return roles.stream()
                .map(role -> new SimpleGrantedAuthority("ROLE_" + role.toUpperCase()))
                .collect(Collectors.toList());
        });
        return converter;
    }
}
```

### Method-Level Security

```java
@Service
public class OrderService {

    @PreAuthorize("hasRole('ADMIN') or #userId == authentication.name")
    public Order getOrder(String userId, Long orderId) { ... }

    @PostAuthorize("returnObject.owner == authentication.name")
    public Order findOrder(Long id) { ... }

    @PreAuthorize("@orderSecurity.canAccess(#orderId, authentication)")
    public void cancelOrder(Long orderId) { ... }
}
```

### Security Checklist

- [ ] Always deny by default (`.anyRequest().denyAll()`)
- [ ] Use `@PreAuthorize` for business rules, not URL patterns
- [ ] Validate JWT issuer and audience
- [ ] Rotate secrets/keys regularly
- [ ] Enable CORS properly (not `*` in production)
- [ ] Rate limit auth endpoints
- [ ] Audit log all admin actions

---

## Reactive Spring (WebFlux)

### When to Use WebFlux (and When NOT to)

| Use WebFlux When | Stick with MVC When |
|------------------|---------------------|
| High-concurrency, I/O-bound (API gateway, proxy) | CPU-bound processing |
| Streaming data (SSE, WebSocket feeds) | Traditional CRUD apps |
| You need backpressure control | Your team doesn't know reactive |
| Integration with reactive databases (R2DBC) | You use JPA/Hibernate |

### Reactive Controller

```java
@RestController
@RequestMapping("/api/orders")
public class OrderController {

    private final OrderService service;

    @GetMapping(produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public Flux<Order> streamOrders() {
        return service.streamNewOrders();  // Real-time SSE stream
    }

    @GetMapping("/{id}")
    public Mono<ResponseEntity<Order>> getOrder(@PathVariable Long id) {
        return service.findById(id)
            .map(ResponseEntity::ok)
            .defaultIfEmpty(ResponseEntity.notFound().build());
    }

    @PostMapping
    public Mono<Order> createOrder(@Valid @RequestBody OrderRequest request) {
        return service.create(request)
            .onErrorResume(DuplicateKeyException.class,
                e -> Mono.error(new ConflictException("Order already exists")));
    }
}
```

### R2DBC (Reactive Database Access)

```java
public interface OrderRepository extends ReactiveCrudRepository<Order, Long> {

    @Query("SELECT * FROM orders WHERE status = :status ORDER BY created_at DESC")
    Flux<Order> findByStatus(OrderStatus status);

    @Query("SELECT * FROM orders WHERE user_id = :userId")
    Flux<Order> findByUserId(String userId);
}
```

**Gotchas:**
- No lazy loading — everything is explicit
- No `@Transactional` the way you're used to — use `TransactionalOperator`
- Debugging stack traces is painful — use `Hooks.onOperatorDebug()` in dev
- Testcontainers + R2DBC works great

---

## Database Mastery

### JPA Performance Optimization

```java
// ❌ N+1 problem — fetches orders, then one query PER order for items
@Entity
public class Order {
    @OneToMany(mappedBy = "order", fetch = FetchType.LAZY)
    private List<OrderItem> items;
}

// ✅ Fix: Entity graph
@EntityGraph(attributePaths = {"items", "items.product"})
@Query("SELECT o FROM Order o WHERE o.userId = :userId")
List<Order> findByUserIdWithItems(String userId);

// ✅ Fix: JOIN FETCH in JPQL
@Query("SELECT DISTINCT o FROM Order o JOIN FETCH o.items WHERE o.status = :status")
List<Order> findByStatusWithItems(OrderStatus status);
```

### Flyway Migrations (Production)

```sql
-- V1__create_orders.sql
CREATE TABLE orders (
    id BIGSERIAL PRIMARY KEY,
    user_id VARCHAR(255) NOT NULL,
    status VARCHAR(50) NOT NULL DEFAULT 'PENDING',
    total_amount DECIMAL(19,2) NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_orders_user_id ON orders(user_id);
CREATE INDEX idx_orders_status ON orders(status);

-- V2__add_orders_audit.sql
ALTER TABLE orders ADD COLUMN version INTEGER NOT NULL DEFAULT 0;
ALTER TABLE orders ADD COLUMN created_by VARCHAR(255);
```

**Migration rules:**
- [ ] Never modify an existing migration file
- [ ] Always test migrations on a copy of production data
- [ ] Use `@Transactional(readOnly = true)` for read queries
- [ ] Enable `spring.jpa.open-in-view=false` (avoid lazy loading in controllers)
- [ ] Use `@Version` for optimistic locking
- [ ] Prefer `@NaturalId` over generated IDs for cross-service references

### Connection Pooling (HikariCP)

```yaml
# application.yml — production settings
spring:
  datasource:
    hikari:
      maximum-pool-size: 20        # Start small, monitor, increase
      minimum-idle: 5
      idle-timeout: 300000         # 5 minutes
      max-lifetime: 1800000        # 30 minutes (< DB timeout)
      connection-timeout: 30000    # 30 seconds
      leak-detection-threshold: 60000  # Log connections held > 60s
```

---

## Testing Like a Pro

### Testcontainers ⭐

```java
@SpringBootTest
@Testcontainers
class OrderServiceIntegrationTest {

    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:17-alpine")
        .withDatabaseName("testdb");

    @Container
    static KafkaContainer kafka = new KafkaContainer(
        DockerImageName.parse("confluentinc/cp-kafka:7.7.0"));

    @DynamicPropertySource
    static void configure(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
        registry.add("spring.kafka.bootstrap-servers", kafka::getBootstrapServers);
    }

    @Test
    void shouldCreateOrderAndPublishEvent() {
        // Full integration test with real Postgres + Kafka
    }
}
```

### Architecture Tests (ArchUnit)

```java
@AnalyzeClasses(packages = "com.myapp")
class ArchitectureTest {

    @ArchTest
    static final ArchRule domainShouldNotDependOnSpring =
        noClasses().that().resideInAPackage("..domain..")
            .should().dependOnClassesThat().resideInAPackage("org.springframework..");

    @ArchTest
    static final ArchRule servicesShouldNotAccessControllers =
        noClasses().that().resideInAPackage("..service..")
            .should().dependOnClassesThat().resideInAPackage("..controller..");

    @ArchTest
    static final ArchRule repositoriesShouldOnlyBeAccessedByServices =
        noClasses().that().resideInAPackage("..controller..")
            .should().dependOnClassesThat().resideInAPackage("..repository..");
}
```

### Testing Pyramid for Spring Boot

| Level | What | Tools | Speed |
|-------|------|-------|-------|
| Unit | Domain logic, services (mocked deps) | JUnit 5, Mockito | ⚡ Fast |
| Slice | Single layer (`@WebMvcTest`, `@DataJpaTest`) | Spring Test slices | 🔶 Medium |
| Integration | Full context, real DB (Testcontainers) | `@SpringBootTest` + Testcontainers | 🐢 Slow |
| Contract | API contracts between services | Spring Cloud Contract, Pact | 🔶 Medium |
| E2E | Full system, deployed | REST Assured, Playwright | 🐢 Slowest |

---

## Observability & Monitoring

### Micrometer + Prometheus + Grafana

```yaml
# application.yml
management:
  endpoints:
    web:
      exposure:
        include: health, info, prometheus, metrics
  metrics:
    tags:
      application: ${spring.application.name}
    distribution:
      percentiles-histogram:
        http.server.requests: true
  tracing:
    sampling:
      probability: 1.0  # 100% in dev, 10-20% in prod
```

### Custom Business Metrics

```java
@Service
public class OrderService {

    private final MeterRegistry metrics;
    private final Counter ordersCreated;
    private final Timer orderProcessingTime;

    public OrderService(MeterRegistry metrics) {
        this.metrics = metrics;
        this.ordersCreated = Counter.builder("orders.created")
            .tag("type", "standard")
            .description("Total orders created")
            .register(metrics);
        this.orderProcessingTime = Timer.builder("orders.processing.time")
            .description("Order processing duration")
            .register(metrics);
    }

    public Order createOrder(OrderRequest request) {
        return orderProcessingTime.record(() -> {
            Order order = processOrder(request);
            ordersCreated.increment();
            return order;
        });
    }
}
```

### OpenTelemetry Tracing

```xml
<!-- pom.xml -->
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-tracing-bridge-otel</artifactId>
</dependency>
<dependency>
    <groupId>io.opentelemetry</groupId>
    <artifactId>opentelemetry-exporter-otlp</artifactId>
</dependency>
```

```yaml
management:
  tracing:
    sampling:
      probability: 0.1  # 10% of requests in production
  otlp:
    tracing:
      endpoint: http://otel-collector:4318/v1/traces
```

---

## Performance & Optimization

### Virtual Threads (Project Loom) ⭐

```yaml
# application.yml — Spring Boot 3.2+
spring:
  threads:
    virtual:
      enabled: true  # That's it. All request handlers now use virtual threads.
```

**What this changes:**
- 1 virtual thread per request (no thread pool exhaustion)
- Blocking I/O is fine again (no need for reactive for concurrency)
- 10x more concurrent connections with same memory
- Works with JDBC, RestClient, WebClient

**When NOT to use:**
- CPU-intensive workloads (virtual threads don't help)
- Libraries using `synchronized` blocks (pin carrier threads)
- Explicitly reactive pipelines (WebFlux already non-blocking)

### Caching

```java
@Configuration
@EnableCaching
public class CacheConfig {

    @Bean
    public CacheManager cacheManager() {
        var caffeine = Caffeine.newBuilder()
            .maximumSize(10_000)
            .expireAfterWrite(Duration.ofMinutes(10))
            .recordStats();  // For metrics

        return new CaffeineCacheManager("products", "users") {{
            setCaffeine(caffeine);
        }};
    }
}

@Service
public class ProductService {

    @Cacheable(value = "products", key = "#id")
    public Product findById(Long id) { ... }

    @CacheEvict(value = "products", key = "#product.id")
    public Product update(Product product) { ... }

    @CacheEvict(value = "products", allEntries = true)
    @Scheduled(fixedRate = 3600000)  // Invalidate hourly
    public void evictAllProducts() {}
}
```

### GraalVM Native Images

```xml
<!-- pom.xml — Spring Boot 3.x -->
<plugin>
    <groupId>org.graalvm.buildtools</groupId>
    <artifactId>native-maven-plugin</artifactId>
</plugin>
```

```bash
# Build native image
./mvnw -Pnative native:compile

# Result: ~50ms startup, ~80MB RSS (vs ~2s startup, ~300MB with JVM)
```

**Trade-offs:**
- ✅ Instant startup (great for serverless, scale-to-zero)
- ✅ Lower memory footprint
- ❌ Longer build times (5-10 minutes)
- ❌ No runtime reflection without hints
- ❌ Limited library compatibility (improving rapidly)

---

## Messaging & Event-Driven

### Spring Kafka

```java
// Producer
@Service
public class OrderEventPublisher {

    private final KafkaTemplate<String, OrderEvent> kafka;

    public void publish(OrderEvent event) {
        kafka.send("orders", event.orderId().toString(), event)
            .whenComplete((result, ex) -> {
                if (ex != null) log.error("Failed to publish event", ex);
            });
    }
}

// Consumer with error handling
@Component
public class OrderEventConsumer {

    @KafkaListener(topics = "orders", groupId = "inventory-service")
    @RetryableTopic(
        attempts = "3",
        backoff = @Backoff(delay = 1000, multiplier = 2),
        dltTopicSuffix = "-dlt"  // Dead letter topic
    )
    public void handle(OrderEvent event) {
        inventoryService.reserveStock(event);
    }

    @DltHandler
    public void handleDlt(OrderEvent event) {
        log.error("Failed to process after retries: {}", event);
        // Alert, store for manual review, etc.
    }
}
```

---

## Distributed Systems Patterns

### Circuit Breaker (Resilience4j)

```java
@Service
public class PaymentService {

    @CircuitBreaker(name = "payment", fallbackMethod = "fallback")
    @Retry(name = "payment")
    @TimeLimiter(name = "payment")
    public CompletableFuture<PaymentResult> processPayment(PaymentRequest request) {
        return CompletableFuture.supplyAsync(() -> paymentGateway.charge(request));
    }

    private CompletableFuture<PaymentResult> fallback(PaymentRequest request, Throwable t) {
        return CompletableFuture.completedFuture(PaymentResult.pending(request.orderId()));
    }
}
```

```yaml
# application.yml
resilience4j:
  circuitbreaker:
    instances:
      payment:
        slidingWindowSize: 10
        failureRateThreshold: 50
        waitDurationInOpenState: 30s
        permittedNumberOfCallsInHalfOpenState: 3
  retry:
    instances:
      payment:
        maxAttempts: 3
        waitDuration: 500ms
        exponentialBackoffMultiplier: 2
```

---

## Spring AI

```java
// Chat with structured output
@Service
public class ProductDescriptionService {

    private final ChatClient chatClient;

    public ProductDescription generate(Product product) {
        return chatClient.prompt()
            .system("You are a product copywriter. Be concise and persuasive.")
            .user(u -> u.text("Write a description for: {product}")
                .param("product", product.getName()))
            .call()
            .entity(ProductDescription.class);  // Structured output
    }
}

// RAG with vector store
@Service
public class DocumentSearchService {

    private final VectorStore vectorStore;
    private final ChatClient chatClient;

    public String answerQuestion(String question) {
        List<Document> docs = vectorStore.similaritySearch(
            SearchRequest.query(question).withTopK(5)
        );

        return chatClient.prompt()
            .system(s -> s.text("Answer based on these documents: {docs}")
                .param("docs", docs))
            .user(question)
            .call()
            .content();
    }
}
```

---

## Deployment & DevOps

### Production application.yml

```yaml
spring:
  application:
    name: myapp
  jpa:
    open-in-view: false           # Always disable in production
    hibernate:
      ddl-auto: validate          # Never auto-create in prod
    properties:
      hibernate:
        default_batch_fetch_size: 20
  jackson:
    default-property-inclusion: non_null
    serialization:
      write-dates-as-timestamps: false

server:
  shutdown: graceful               # Finish in-flight requests
  tomcat:
    max-threads: 200
    accept-count: 100
    connection-timeout: 5s

management:
  server:
    port: 8081                     # Separate port for actuator
  endpoint:
    health:
      show-details: when_authorized
  endpoints:
    web:
      exposure:
        include: health, info, prometheus

logging:
  pattern:
    console: '{"time":"%d","level":"%p","logger":"%logger","msg":"%m","trace":"%X{traceId}","span":"%X{spanId}"}%n'
```

### Production Checklist

- [ ] `ddl-auto: validate` (never `update` or `create` in prod)
- [ ] `open-in-view: false`
- [ ] Actuator on separate port
- [ ] Graceful shutdown enabled
- [ ] Structured JSON logging
- [ ] Health checks configured (liveness + readiness)
- [ ] Secrets in Vault / env vars (never in application.yml)
- [ ] Profile-specific configs (`application-prod.yml`)
- [ ] Connection pool sized correctly (start small, monitor)
- [ ] Request timeout configured
- [ ] CORS locked down
- [ ] Rate limiting enabled

---

## Related Repos

| Repo | What's Inside |
|------|---------------|
| [backend-developer-roadmap-2026](https://github.com/atryx/backend-developer-roadmap-2026) | Full backend developer learning path |
| [devops-learning-path](https://github.com/atryx/devops-learning-path) | DevOps from zero to production |
| [postgres-vs-mysql](https://github.com/atryx/postgres-vs-mysql) | Database comparison |
| [kafka-vs-rabbitmq](https://github.com/atryx/kafka-vs-rabbitmq) | Messaging systems compared |
| [docker-cheatsheet](https://github.com/atryx/docker-cheatsheet) | Docker commands quick reference |
| [production-ready-snippets](https://github.com/atryx/production-ready-snippets) | Production configs you can copy-paste |
| [awesome-dev-errors](https://github.com/atryx/awesome-dev-errors) | Real error messages + fixes |

---

## Contributing

See something outdated? Know a better pattern? PRs welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
