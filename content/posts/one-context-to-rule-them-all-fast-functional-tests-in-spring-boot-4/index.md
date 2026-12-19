---
title: "One Context to Rule Them All: Fast Functional Tests in Spring Boot 4"
date: 2026-12-19T10:00:00+00:00
url: "/posts/one-context-to-rule-them-all-fast-functional-tests-in-spring-boot-4/"
draft: false
tags: ["spring-boot", "java", "testing", "clean-code"]
images: ["img/image-01.jpg"]
summary: "In a fast-moving project the API contract is the only stable thing, so I test through it. Here is how to keep Spring Boot 4 functional tests fast: one abstract base class, shared spy beans, and a single application context for the whole suite."
---

*Test the contract, start Spring once.*

![Cover. Title "One context for the whole suite", labelled Spring Boot 4 testing. Before: three test classes, OrderApiTest with @MockitoBean PaymentGateway, CatalogApiTest with @MockitoBean StockService and ShippingApiTest with @TestPropertySource, each start their own application context of about 10 seconds, so 3 contexts and 30 seconds of startup. After: the same three classes extend AbstractFunctionalTest, which holds @SpringBootTest and the shared @MockitoSpyBean fields, and all of them reuse one context started once in about 10 seconds.](img/image-01.jpg)

A few months ago a colleague renamed one interface and split one service into two. The behaviour of the application didn't change at all: same endpoints, same requests, same responses. Thirty unit tests went red. The next two hours went into rewiring mocks, not into finding bugs, because there were no bugs.

That's the moment I stopped pretending that a wall of mock-based unit tests protects a fast-moving project. In this article I explain why I prefer functional tests that go through the API, why Spring Boot tests have a reputation for being slow, and the trick that keeps a whole suite on a single Spring context. Examples use an online shop, Java 21 and Spring Boot 4.x (Spring Framework 7); imports are omitted.

## Why I test the API, not the classes

In a project that develops fast, almost everything inside the application is temporary. Controllers get split, services get merged, interfaces appear and disappear, a repository becomes a client to another service. We refactor every sprint because we learn every sprint.

The only thing that is stable is the API contract. Mobile apps, the frontend and partner systems depend on `POST /api/orders` returning `201` with a certain body. Nobody outside the team cares whether that is handled by `OrderService` or by three classes with a facade.

A classic unit test is glued to the inside:

```java
@Test
void placesOrder() {
    when(stockService.reserve("SKU-42", 2)).thenReturn(true);
    when(paymentGateway.charge(any(), any())).thenReturn(PaymentResult.ok());

    orderService.place(new CreateOrderRequest("SKU-42", 2));

    verify(orderRepository).save(any(Order.class));
}
```

This test knows which classes exist, which methods they have and in which order they are called. Rename `reserve`, move the payment call into a new `CheckoutService`, and it breaks, even though a customer would see no difference. A test that fails on every refactoring without catching any bug doesn't protect refactoring. It makes refactoring more expensive, so people do less of it.

A functional test only knows the contract:

```java
@Test
void placesOrder() {
    client.post().uri("/api/orders")
            .contentType(MediaType.APPLICATION_JSON)
            .body(new CreateOrderRequest("SKU-42", 2))
            .exchange()
            .expectStatus().isCreated()
            .expectBody().jsonPath("$.status").isEqualTo("CREATED");
}
```

HTTP in, response out. I can rewrite everything behind the controller and this test stays green as long as the behaviour is right, and goes red the moment the behaviour is wrong. That's exactly what I want from a test.

This doesn't mean I delete every unit test. Pure logic with many edge cases, such as a discount calculation, is stable and cheap to test directly. But the bulk of my tests goes through the API.

## The catch: Spring Boot tests are slow, especially when used wrong

Functional tests in Spring Boot mean `@SpringBootTest`, and `@SpringBootTest` means starting the application context: scanning, creating beans, connecting to the database, running migrations. In my projects that's about 10 seconds per context.

Ten seconds once is fine. The problem is that most suites don't start the context once.

### How the context cache works

The Spring TestContext Framework caches application contexts. When a test class needs a context, Spring builds a key from the test's configuration and looks it up in the cache. Same key, same context, no startup cost. Different key, a new context is started and also put into the cache.

The key includes much more than people expect:

- the `@SpringBootTest` attributes, including `webEnvironment` and `properties`
- `@ActiveProfiles` and `@TestPropertySource`
- `@Import` and other configuration classes
- `@AutoConfigure*` annotations such as `@AutoConfigureMockMvc`
- every `@MockitoBean` and `@MockitoSpyBean`: the bean type, name and where it is declared
- context customizers contributed by Spring Boot and libraries

Change any of these in one test class, and that class gets its own context.

Cached contexts don't go away when the test class finishes. They stay in memory with everything they own: Hikari connection pools, Kafka consumers, caches, thread pools. The cache holds up to 32 contexts by default (`spring.test.context.cache.maxSize`). With a few dozen distinct configurations, your CI agent holds dozens of complete applications in one JVM. That's how a pipeline that was fine last month starts dying with `OutOfMemoryError` or "too many connections" from the database.

Spring Framework 7 softens one part of this. A cached context that is not in use can be paused: its `Lifecycle` beans, such as scheduled tasks and message listeners, are stopped, and they are restarted when a test needs that context again. By default this happens on a context switch, and you can tune it with `spring.test.context.cache.pause`. It stops paused contexts from consuming messages or running jobs in the background, which removes a whole class of flaky tests. But a paused context still takes memory, and it still cost 10 seconds to start. Pausing doesn't fix the problem.

![Diagram "One context per test class". Four test classes each declare a different configuration: OrderApiTest with @MockitoBean PaymentGateway, CatalogApiTest with @MockitoBean StockService, ShippingApiTest with @TestPropertySource free-shipping-threshold=0, and InvoiceApiTest with @DirtiesContext. Each gets its own application context of about 10 seconds startup, and memory grows with every cached context until the cache limit of 32 is reached.](img/diagram-context-per-class.jpg)

### The anti-pattern

This is what I see in most codebases. Every test class configures exactly what it needs:

```java
@SpringBootTest
@AutoConfigureMockMvc
class OrderApiTest {

    @MockitoBean
    PaymentGateway paymentGateway;
    // ...
}

@SpringBootTest
@AutoConfigureMockMvc
class CatalogApiTest {

    @MockitoBean
    StockService stockService;
    // ...
}

@SpringBootTest
@AutoConfigureMockMvc
@TestPropertySource(properties = "shop.free-shipping-threshold=0")
class ShippingApiTest {
    // ...
}
```

Each class looks reasonable on its own. Together they create three contexts. Multiply by the number of features in the shop and you get thirty or forty contexts and several minutes of pure startup time.

Two details make it worse. First, `@MockitoBean` replaces the real bean with a mock that returns `null`, `false` or empty values for every method. So `CatalogApiTest` has to stub every `StockService` call that any of its tests touches, even the ones it doesn't care about. Second, there's `@DirtiesContext`, the worst offender. It doesn't create a different key, it throws the context away, so the next test class that needs it pays the startup again.

## The trick: one abstract base class

The fix is simple to describe: make every functional test use exactly the same configuration. Then the cache key is always the same, and the whole suite runs on one context.

I put that configuration into one abstract class:

```java
@SpringBootTest
@AutoConfigureMockMvc
@ActiveProfiles("test")
public abstract class AbstractFunctionalTest {

    @Autowired
    protected RestTestClient client;

    @MockitoSpyBean
    protected StockService stockService;

    @MockitoSpyBean
    protected PaymentGateway paymentGateway;

    @MockitoSpyBean
    protected OrderEventPublisher orderEventPublisher;
}
```

Every functional test extends it, and the rules are strict:

- Concrete test classes don't declare `@MockitoBean`, `@MockitoSpyBean`, `@TestPropertySource`, `@ActiveProfiles` or `@DirtiesContext`.
- When a test needs to control a bean, the spy is added to the base class as a `protected` field, and every test can use it.
- Test-specific properties go into the shared `test` profile, not into individual classes.

`RestTestClient` is new in Spring Framework 7. With `@SpringBootTest` and `@AutoConfigureMockMvc` you can inject it, and it runs requests against the underlying `MockMvc`. If you prefer a real server, `@SpringBootTest(webEnvironment = RANDOM_PORT)` also gives you an injectable `RestTestClient` that targets the running port. Pick one and use it in the base class, because a different web environment is a different context.

### Why spies, not mocks

`@MockitoSpyBean` wraps the real bean in a Mockito spy. Until a test says otherwise, every call goes to the real implementation. So the context behaves like the real application, and each test stubs only the one call that it cares about.

Here are two test classes that share the same spies:

```java
class PlaceOrderTest extends AbstractFunctionalTest {

    @Test
    void createsOrderAndPublishesEvent() {
        client.post().uri("/api/orders")
                .contentType(MediaType.APPLICATION_JSON)
                .body(new CreateOrderRequest("SKU-42", 2))
                .exchange()
                .expectStatus().isCreated()
                .expectBody().jsonPath("$.status").isEqualTo("CREATED");

        verify(orderEventPublisher).publish(any(OrderCreated.class));
    }

    @Test
    void returnsConflictWhenStockRunsOut() {
        doThrow(new OutOfStockException("SKU-42"))
                .when(stockService).reserve("SKU-42", 2);

        client.post().uri("/api/orders")
                .contentType(MediaType.APPLICATION_JSON)
                .body(new CreateOrderRequest("SKU-42", 2))
                .exchange()
                .expectStatus().isEqualTo(HttpStatus.CONFLICT);

        verify(orderEventPublisher, never()).publish(any());
    }

    @Test
    void returnsPaymentRequiredWhenCardIsDeclined() {
        doReturn(PaymentResult.declined("insufficient funds"))
                .when(paymentGateway).charge(any(), any());

        client.post().uri("/api/orders")
                .contentType(MediaType.APPLICATION_JSON)
                .body(new CreateOrderRequest("SKU-42", 2))
                .exchange()
                .expectStatus().isEqualTo(HttpStatus.PAYMENT_REQUIRED);
    }
}

class ProductAvailabilityTest extends AbstractFunctionalTest {

    @Test
    void showsProductAsUnavailableWhenStockIsEmpty() {
        doReturn(0).when(stockService).available("SKU-42");

        client.get().uri("/api/products/SKU-42")
                .exchange()
                .expectStatus().isOk()
                .expectBody().jsonPath("$.available").isEqualTo(false);
    }
}
```

The first test doesn't stub anything: the real `StockService` reserves real stock and the real publisher fires the event, and the spy only lets me verify the call. The second and third tests break exactly one collaborator to check one failure path. `ProductAvailabilityTest` reuses the same `stockService` spy for a completely different feature. None of this changes the context key.

You don't need cleanup code. A `@MockitoSpyBean` is reset after each test by default (`MockReset.AFTER`), so a stub from one test never leaks into the next.

One gotcha with spies: stub them with `doReturn(..).when(spy).method(..)` or `doThrow(..)`, not with `when(spy.method(..)).thenReturn(..)`. The second form calls the real method first, while Mockito is still recording the stub. On a spy that means a real database query, a real call to the payment provider, or an exception before your stub is even registered.

![Diagram "One shared context". Five test classes, PlaceOrderTest, ProductAvailabilityTest, ShippingApiTest, InvoiceApiTest and CatalogApiTest, all extend AbstractFunctionalTest. The base class holds @SpringBootTest, @AutoConfigureMockMvc, @ActiveProfiles("test"), RestTestClient and the shared @MockitoSpyBean fields StockService, PaymentGateway and OrderEventPublisher. All classes resolve to the same cache key and reuse one application context, started once in about 10 seconds. Spies are reset after each test.](img/diagram-single-context.jpg)

### The result

Because every class has the same configuration, the TestContext cache returns the same context for all of them. The suite pays the startup cost once.

The numbers below are an illustrative example of a mid-sized service with 40 functional test classes and the ~10 seconds of startup I see in my projects, not a benchmark:

![Diagram "Before and after: 40 functional test classes", illustrative numbers. Before, with overrides in each class: 40 contexts started, about 400 seconds of context startup, up to 32 contexts held in memory at once (the default cache limit, with older ones evicted and restarted when needed), and a high risk of OutOfMemoryError and exhausted database connections in CI. After, with one abstract base class: 1 context started, about 10 seconds of startup, 1 context in memory, and stable memory use in CI.](img/diagram-before-after.jpg)

Six and a half minutes of startup become ten seconds. Memory stays flat, because there is one application in the JVM instead of thirty-two.

## Conclusion

In a project that is refactored every sprint, tests should be coupled to the thing that doesn't change: the API contract. Functional tests give you that. Their usual cost, slow Spring startup and a memory-hungry CI, comes from creating a new context for every small difference in test configuration, not from Spring Boot itself.

A short checklist:

- Test behaviour through the API; keep unit tests for pure logic with many edge cases.
- Every functional test extends one `AbstractFunctionalTest`.
- `@SpringBootTest`, `@AutoConfigureMockMvc` and `@ActiveProfiles` live only in the base class.
- Need to control a bean? Add a `@MockitoSpyBean` to the base class and reuse it everywhere.
- Prefer spies over mocks: real behaviour by default, one stubbed call per test.
- Stub spies with `doReturn` / `doThrow`, never with `when(spy.method())`.
- No `@MockitoBean`, `@TestPropertySource` or `@DirtiesContext` in concrete test classes.

One context, started once, shared by every test. That's what makes functional tests cheap enough to be your default.
