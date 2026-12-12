---
title: "Stop Sprinkling @Value: Why Spring Boot Configuration Belongs to Your Domain"
date: 2026-12-12T10:00:00+00:00
url: "/posts/stop-sprinkling-value-why-spring-boot-configuration-belongs-to-your-domain/"
draft: false
tags: ["spring-boot", "java", "configuration", "clean-code"]
images: ["img/image-01.jpg"]
summary: "@Value is the shortest way to read a property and the fastest way to scatter configuration across your codebase. Group it by domain with @ConfigurationProperties instead."
---

*One line to add, a week to clean up.*

![Cover. Title "Stop sprinkling @Value: group configuration by domain with @ConfigurationProperties", labelled Spring Boot configuration. Before: one key, payment.timeout, is injected with @Value into four classes, PaymentController with default 5000, PaymentService with default 3000, PaymentStatusPoller with no default and PaymentClientConfig with default 5000, meaning four owners, two different defaults and no validation. After: application.yml with payment.timeout 5s and payment.retries 3 binds to a validated PaymentProperties record annotated with @ConfigurationProperties("payment"), with @NotNull Duration timeout and @Min(0) int retries, which is injected into PaymentService as one argument: one owner, typed, validated at startup.](img/image-01.jpg)

`@Value` is the first configuration tool every Spring developer learns, and for many teams it's the only one. It's also the one I flag most often in code reviews. Not because it's broken: it does exactly what it promises. The problem is what happens to a codebase after a few hundred of them.

I've seen the same pattern many times. One property gets injected into a controller, then a service, then a scheduled job, then an HTTP client in a different module. Each copy has its own default value. Nobody owns the key. When someone finally wants to rename it, it takes a day of grep and a prayer.

This article is a follow-up to Mistake 5 in [5 Spring Boot Mistakes I See in Every Codebase](/posts/5-spring-boot-mistakes-i-see-in-every-codebase/), where I called `application.properties` a dumping ground. Here I go one level deeper: why `@Value` is what turns it into one, and why grouping configuration by domain with `@ConfigurationProperties` is the better default. Examples use an online shop, Java 21 and Spring Boot 3.x; imports are omitted.

## What @Value does, and why everyone reaches for it

`@Value` resolves a placeholder from the Spring `Environment` and injects the result:

```java
@Service
public class ShippingService {

    @Value("${shipping.free-threshold}")              // required: startup fails if missing
    private BigDecimal freeThreshold;

    @Value("${shipping.carrier-timeout:5s}")          // default after the colon
    private Duration carrierTimeout;                  // "5s" is converted to a Duration

    @Value("${shipping.countries:DE,AT,PL}")          // comma-separated → List
    private List<String> countries;

    @Value("#{${shipping.max-parcels} * 2}")          // SpEL expression
    private int maxParcelsPerDay;
}
```

It works on fields, setters and constructor parameters. It converts strings to numbers, `Duration`, `List` and more. It takes one line and zero ceremony. That's the whole appeal: you need a number, you type one annotation, you have the number.

That convenience is fine for the first property. It gets expensive once a codebase has hundreds of them and nobody is in charge of where they go.

## Problem 1: one property, many owners

When a bean reads its own properties, it becomes partly responsible for configuration. It decides the key, the type and the default value. Now multiply that by every bean that needs the same setting.

Here's what it looks like after a year:

```java
@RestController
class PaymentController {
    @Value("${payment.timeout:5000}")
    private int timeout;                  // tells the frontend how long to show the spinner
}

@Service
class PaymentService {
    PaymentService(PaymentGateway gateway,
                   @Value("${payment.timeout:3000}") int timeoutMs) { ... }   // different default
}

@Component
class PaymentStatusPoller {
    @Scheduled(fixedDelayString = "${payment.timeout}")   // reused as a polling interval
    void poll() { ... }
}

@Configuration
class PaymentClientConfig {
    @Bean
    RestClient paymentRestClient(@Value("${payment.timeout:5000}") int timeout) { ... }
}
```

![Diagram. One property key, payment.timeout, sits in the centre with arrows to four classes in three areas of the codebase: PaymentController in the web layer with default 5000, PaymentService in the payment domain with default 3000, PaymentStatusPoller in a scheduler where it is used as a polling interval with no default, and PaymentClientConfig in the HTTP client configuration with default 5000. Three classes, three different meanings and two different defaults for one key.](img/diagram-scattered-value.jpg)

Four classes, three meanings (an HTTP timeout, a UI hint and a polling interval) and two different defaults. If `payment.timeout` is missing from one environment, the service times out after 3 seconds and the client after 5. Nobody chose that. It just happened.

Why this is so hard to fix later:

- **Renaming or removing a key is a text search.** The compiler doesn't know `"${payment.timeout}"` is a reference. Miss one occurrence and it silently falls back to its default.
- **Defaults drift apart.** Every copy has its own, and nobody notices until an environment is missing the key.
- **Nobody owns the property.** Is it the payment team's timeout or the frontend's? You can't tell from the code, so nobody dares change it.
- **Meanings get mixed up.** Once a key is reused for a second purpose, you can't change one behaviour without changing the other.

Each of these copies took one line to add. Undoing them means reading every usage, finding out what each one meant and testing every path. It's cheap to prevent and expensive to clean up.

> **Takeaway:** If a property key appears in more than one class, it has no owner, and its defaults will drift.

## Problem 2: constructors full of primitives

Even when a property is used in only one place, `@Value` makes the class harder to read. Here's an order service written the "right" way, with constructor injection:

```java
@Service
public class OrderService {

    public OrderService(OrderRepository orders,
                        PaymentClient payments,
                        InventoryClient inventory,
                        OrderEventPublisher events,
                        @Value("${ordering.max-items:50}") int maxItems,
                        @Value("${ordering.min-amount:10.00}") BigDecimal minAmount,
                        @Value("${ordering.cancel-window-minutes:30}") int cancelWindow,
                        @Value("${ordering.currency:EUR}") String currency,
                        @Value("${ordering.express.enabled:false}") boolean expressEnabled) {
        ...
    }
}
```

The class declares that it needs an `int`, a `BigDecimal`, another `int`, a `String` and a `boolean`. To find out what they mean, you have to look up each key in `application.yml`, then in `application-prod.yml`, then in the environment variables of your deployment, because any of them can override it.

Yes, IntelliJ can jump from a `@Value` key to the property file. That helps you navigate, but it doesn't fix the design: the values still have no grouping, no validation and no meaning beyond their key. And code review happens in GitHub or GitLab, where there's no jump-to-definition for a string.

Look at a test for this class:

```java
new OrderService(orders, payments, inventory, events, 50, new BigDecimal("10.00"), 30, "EUR", false);
```

What is `30`? Minutes? Days? Is it the cancellation window or a retry count? This is primitive obsession: business concepts ("the customer may cancel within 30 minutes") passed around as bare numbers.

> **Takeaway:** A constructor that takes `int, int, boolean` documents nothing. The meaning lives in a YAML file you have to go and find.

## Problem 3: constructor bloat

That constructor has nine parameters. Constructor injection is the right choice, and it's doing its job here: it makes the size of the problem visible. Too many constructor arguments is a smell regardless of where they come from. Four collaborators plus five settings is a class that knows too much.

`@Value` makes this worse in a sneaky way. Each new setting feels free ("it's just one more number"), so they pile up. Nobody would add five new service dependencies without a second thought, but five `@Value` parameters slip through review every day.

Grouping the settings into one object turns five arguments into one. The class goes back to declaring what it really depends on: a repository, three clients and the ordering settings.

## Seven smaller ways @Value bites

**1. Typos fail silently.** `@Value("${ordering.max-itmes:50}")` never fails. The key doesn't exist, so the default wins in every environment, and your production override in `application-prod.yml` is ignored forever.

**2. Values aren't validated.** A missing key *without* a default does fail at startup, which is good. But `max-items: -5` or `cancel-window-minutes: 0` boots happily and fails later, in production, in a confusing way.

**3. No metadata.** For your own keys, the IDE can't autocomplete them in `application.yml`, show their type or warn you about an unknown key. That support comes from metadata, which `@Value` doesn't produce.

**4. Relaxed binding only half works.** The Spring Boot docs recommend writing `@Value` keys in canonical form (kebab-case, lowercase). Then `@Value("${ordering.max-items}")` also picks up `ordering.maxItems` or `ORDERING_MAXITEMS` from the environment. Write `@Value("${ordering.maxItems}")` and those forms are no longer matched. `@ConfigurationProperties` binds all of them, always.

**5. Static fields and objects you create yourself are skipped.** Put `@Value` on a static field, or create the class with `new`, and the field stays `null` or `0`. Spring doesn't inject static fields and only mentions it at INFO level.

**6. Unit tests need tricks.** With field injection you need `ReflectionTestUtils.setField(service, "timeout", 5000)` or a Spring context just to set a number. A record of settings is passed to the constructor like any other argument.

**7. SpEL hides logic in strings.** `@Value("#{'${ordering.blocked-countries}'.split(',')}")` or `@Value("#{${ordering.max-items} * 2}")` is code that no compiler checks, no test covers and no refactoring tool understands.

![Diagram comparing @Value with @ConfigurationProperties. Grouping: @Value has one key per field scattered across classes, @ConfigurationProperties has one typed object per prefix. Validation: @Value only checks that a required key exists, @ConfigurationProperties validates with Bean Validation annotations at startup. Type safety: @Value uses strings resolved at runtime, @ConfigurationProperties binds to typed records and nested objects. Relaxed binding: limited for @Value, only when keys are written in canonical kebab-case, full for @ConfigurationProperties. IDE metadata: none for @Value, autocomplete and unknown-key warnings for @ConfigurationProperties with the configuration processor. Testability: @Value needs reflection or a Spring context, @ConfigurationProperties is a plain constructor argument. Refactoring: @Value needs a text search for keys, @ConfigurationProperties renames one record component. SpEL: supported by @Value, not supported by @ConfigurationProperties.](img/diagram-value-vs-configuration-properties.jpg)

## The fix: one properties record per domain

`@ConfigurationProperties` binds a whole prefix to one typed, immutable, validated object:

```java
@ConfigurationProperties(prefix = "ordering")
@Validated
public record OrderingProperties(
        @NotBlank @Pattern(regexp = "[A-Z]{3}") String currency,
        @Valid @NotNull Limits limits,
        @Valid @NotNull Cancellation cancellation
) {
    public record Limits(
            @Min(1) @Max(500) int maxItemsPerOrder,
            @NotNull @DecimalMin("0.00") BigDecimal minOrderAmount
    ) {}

    public record Cancellation(
            @NotNull Duration window
    ) {}
}
```

```yaml
ordering:
  currency: EUR
  limits:
    max-items-per-order: 50
    min-order-amount: 10.00
  cancellation:
    window: 30m
```

Register it once, for example on the application class:

```java
@SpringBootApplication
@ConfigurationPropertiesScan
public class ShopApplication { ... }
```

And add the configuration processor, so your IDE gets autocomplete and warnings for the `ordering.*` keys:

```kotlin
annotationProcessor("org.springframework.boot:spring-boot-configuration-processor")
```

Now a broken value stops the application before it serves a single request:

```text
***************************
APPLICATION FAILED TO START
***************************

Description:

Binding to target ... OrderingProperties failed:

    Property: ordering.limits.max-items-per-order
    Value: "-5"
    Origin: class path resource [application-prod.yml] - 4:28
    Reason: must be greater than or equal to 1
```

The record gives you one place for keys, types, defaults and validation. The `@Valid` on the nested records matters: it makes validation cascade into `limits` and `cancellation`.

The service from Problem 2 now takes one argument instead of five:

```java
@Service
public class OrderService {

    private final OrderingProperties ordering;
    ...

    public OrderService(OrderRepository orders, PaymentClient payments, InventoryClient inventory,
                        OrderEventPublisher events, OrderingProperties ordering) { ... }

    public Order place(Cart cart) {
        if (cart.itemCount() > ordering.limits().maxItemsPerOrder()) {
            throw new OrderRuleViolation("An order can contain at most "
                    + ordering.limits().maxItemsPerOrder() + " items");
        }
        ...
    }
}
```

In a test, `new OrderingProperties("EUR", new Limits(50, new BigDecimal("10.00")), new Cancellation(Duration.ofMinutes(30)))` says exactly what each number means. No Spring context, no `ReflectionTestUtils`.

The rule I use: **one domain → one prefix → one properties object → injected once, at the boundary of that domain.** A prefix maps naturally to a bounded context: `ordering.*`, `payment.*` and `shipping.*`. If a key seems to belong to two contexts, decide which one owns it instead of copying it into both, as I described in [Your AI Assistant Is Just Another Team That Ignores Your Bounded Context](/posts/your-ai-assistant-is-just-another-team-that-ignores-your-bounded-context/).

> **Takeaway:** Configuration is a contract. Give it a type, validate it at startup and keep it in one place.

## When @Value is fine

I'm not arguing for banning `@Value` everywhere. It's a good tool in a few places:

- **A single, truly local value** used in exactly one class, with no related settings. For example, `@Value("${spring.application.name}")` to tag log lines or metrics.
- **Small apps, prototypes, scripts and one-off tools**, where a properties record would be more code than the app itself.
- **Tests.** `@LocalServerPort` (which is a `@Value("${local.server.port}")` under the hood) and similar test-only wiring are fine.
- **A quick SpEL need** where a properties class would really be overkill. Use it sparingly, and never for business logic.

My rule of thumb: the moment a second property for the same concern appears, or a second class needs the same key, move to `@ConfigurationProperties`. That's the cheapest point to do it.

## Conclusion

`@Value` isn't evil. It's just too easy. Each use costs one line, and the bill arrives later: scattered keys, drifting defaults, constructors full of primitives and configuration nobody owns. `@ConfigurationProperties`, grouped by domain, costs a few more lines on day one and saves you that cleanup.

A quick self-audit for your codebase:

- **Count:** how many `@Value` annotations are in `src/main`?
- **Duplicates:** is any key injected in more than one class?
- **Defaults:** does any key have different default values in different places?
- **Constructors:** does any class take more than about five arguments, several of them `@Value` settings?
- **Validation:** would a negative timeout or an empty currency stop your application at startup, or reach production?
- **Ownership:** for each prefix, can you name the bounded context that owns it?

If this was useful, follow me for the next article.
