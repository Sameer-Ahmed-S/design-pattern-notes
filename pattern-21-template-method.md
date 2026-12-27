## Pattern Validation ✅

**Pattern Name:** `Template Method`  
**GoF Validity:** ✅ One of the original 23 GoF patterns  
**Category:** Behavioral  
**Intent:** Define the skeleton of an algorithm in an operation, deferring some steps to subclasses. Let subclasses redefine certain steps of an algorithm without changing the algorithm's structure.

---

## 1. Pattern Overview

| Aspect | Details |
|--------|---------|
| **GoF Definition** | "Define the skeleton of an algorithm in an operation, deferring some steps to subclasses. Let subclasses redefine certain steps of an algorithm without changing the algorithm's structure." |
| **Category** | Behavioral |
| **Intent** | Factor out common algorithm steps into a base class; let subclasses implement invariant-variant steps. Promotes code reuse and enforces algorithm structure. |
| **Motivation (Why)** | In enterprise systems, many processing pipelines share a common skeleton (e.g., validate → calculate → persist → notify) but differ in specific logic (validation rules, pricing engines, shipping methods). Without the pattern, you either duplicate the skeleton code or end up with fragile base-class issues. |
| **Also Known As** | Hollywood Principle: "Don't call us, we'll call you." The base class calls hook methods that subclasses override. |
| **Key Characteristics** | - Template method in base class defines algorithm skeleton<br>- Calls **primitive operations** (abstract or concrete)<br>- Subclasses override primitive operations<br>- Encapsulates invariant code in one place<br>- Supports the **Hollywood Principle** (inversion of control)<br>- Can be a ****`sealed`** template method** to prevent restructuring, only allowing primitive overrides |
| **When to Use** | - When you have an algorithm with invariant steps and variant steps<br>- When you want to control the order of execution across subclasses<br>- When code duplication exists across related classes that differ in specific steps<br>- In framework design (e.g., ASP.NET Core middleware, EF Core pipeline) |

**Mermaid Overview (click to expand):**

```mermaid
classDiagram
    class AbstractClass {
        +templateMethod()
        +primitiveOperation1()
        +primitiveOperation2()
    }
    class ConcreteClassA {
        +primitiveOperation1()
        +primitiveOperation2()
    }
    class ConcreteClassB {
        +primitiveOperation1()
        +primitiveOperation2()
    }
    AbstractClass *-- ConcreteClassA
    AbstractClass *-- ConcreteClassB
    AbstractClass : templateMethod() → primitiveOperation1() → primitiveOperation2()
```

**Real-World Retail Analogy:** An `OrderProcessingPipeline` with steps: `validateOrder()`, `applyDiscounts()`, `chargePayment()`, `updateInventory()`, `sendConfirmation()`. The skeleton (order of steps) is fixed, but `applyDiscounts()` and `chargePayment()` vary by customer tier, region, or payment method.

---

## 2. Problem First

### Business Problem
An ASP.NET Core Web API for order management needs to process incoming orders through a consistent pipeline:
1. Validate order data
2. Apply pricing discounts
3. Reserve inventory
4. Charge payment processor
5. Emit integration event

Different customer segments (retail, wholesale, export) have **different validation rules**, **different discount engines**, and **different payment providers**, but the **overall sequence** of steps must remain identical.

### Naive Implementation (without Template Method)

```csharp
// OrderProcessor.cs - Base class with duplicated skeleton
public abstract class OrderProcessor
{
    public void ProcessOrder(Order order)
    {
        if (!Validate(order)) throw new InvalidOperationException("Validation failed");
        var discount = CalculateDiscount(order); // varies
        var price = order.Price - discount;
        if (!ReserveInventory(order)) throw new InvalidOperationException("Inventory failed");
        var paid = ChargePayment(order, price); // varies
        if (!paid) throw new InvalidOperationException("Payment failed");
        EmitOrderProcessedEvent(order);
    }

    protected abstract bool CalculateDiscount(Order order);
    protected abstract bool ChargePayment(Order order, decimal amount);
    private bool Validate(Order order) { /* common validation */ return true; }
    private void EmitOrderProcessedEvent(Order order) { /* common SQS/ServiceBus emit */ }
}

// Concrete implementations duplicate the skeleton or miss steps
public class RetailOrderProcessor : OrderProcessor
{
    protected override bool CalculateDiscount(Order order) => ...; // specific logic
    protected override bool ChargePayment(Order order, decimal amount) => ...; // specific logic
}

// Oops! Someone forgets to reserve inventory in a subclass,
```

### Design Smells
- **Code duplication** of the algorithm skeleton across subclasses
- **Fragile base class**: Adding a new step requires updating every subclass
- **Inconsistent execution**: Subclasses might skip or reorder steps
- **Tight coupling**: Business logic scattered across classes that should share a structure

### Why / When to Use the Pattern
- When the **algorithm structure** is fixed but **individual steps vary**
- When you want to enforce that all subclasses follow the same processing sequence
- When you need a **framework** where the skeleton is fixed but extensible
- In .NET: ASP.NET Core middleware pipeline, Entity Framework change tracking, validation pipelines, decorator pipelines

### When Not To Use
- When the algorithm steps vary drastically (no common skeleton) → consider **Strategy**
- When you need runtime swappable behavior → **Strategy** is more appropriate
- When you want to avoid deep inheritance hierarchies → prefer composition over inheritance

---

## 3. Visual Architecture

### 3.1 UML Class Diagram (Mermaid)

```mermaid
classDiagram
    AbstractClass {
        +templateMethod(): void
        +primitiveOperation1(): void
        +primitiveOperation2(): void
        +primitiveOperation3(): void
    }
    ConcreteClassA {
        +primitiveOperation1()
        +primitiveOperation2()
        +primitiveOperation3()
    }
    ConcreteClassB {
        +primitiveOperation1()
        +primitiveOperation2()
        +primitiveOperation3()
    }
    AbstractClass <|-- ConcreteClassA
    AbstractClass <|-- ConcreteClassB
    AbstractClass : templateMethod() calls primitiveOperations()
```

### 3.2 Sequence Diagram (Mermaid)

```mermaid
sequenceDiagram
    participant Client
    participant AbstractClass
    participant ConcreteClassA
    Client->>AbstractClass: call templateMethod()
    AbstractClass->>AbstractClass: primitiveOperation1()
    AbstractClass->>AbstractClass: primitiveOperation2()
    AbstractClass->>AbstractClass: primitiveOperation3()
    Note over AbstractClass: invariant skeleton executed
    AbstractClass-->>Client: algorithm complete
```

### 3.3 Participants & Responsibilities

| Role | Class/Component | Responsibility |
|------|-----------------|----------------|
| **AbstractClass** | `OrderProcessingTemplate` | Defines `templateMethod()` with the algorithm skeleton. Calls `primitiveOperations()` (abstract or hook methods). May contain some concrete implementations. |
| **ConcreteClass** | `RetailOrderProcessor`, `WholesaleOrderProcessor` | Implements `primitiveOperations()` with variant behavior. Does **not** change the algorithm structure. |
| **Client** | `OrderController` | Invokes `templateMethod()` without knowing the concrete subclass. |

### 3.4 Execution Flow

1. Client calls `templateMethod()` on an `AbstractClass` reference.
2. The template method executes **invariant** code directly.
3. At designated points, it calls **primitive operations** (abstract methods or hooks).
4. Subclass provides the implementation for those primitives.
5. Control returns to the template method, which continues with the next invariant step.
6. Final step completes the algorithm.

---

## 4. C# Implementation

### 4.1 Basic Implementation

```csharp
// 1. Abstract base class defining the algorithm skeleton
public abstract class OrderProcessingTemplate
{
    // Template method: public, often sealed to prevent restructuring
    public sealed void ProcessOrder(Order order)
    {
        // Step 1: Invariant - validate
        if (!Validate(order))
            throw new InvalidOperationException("Order validation failed.");

        // Step 2: Variant - apply discounts (implemented by subclass)
        var discount = CalculateDiscount(order);
        order.AppliedDiscount = discount;

        // Step 3: Invariant - compute final price
        var finalPrice = order.OriginalPrice - discount;
        order.FinalPrice = finalPrice;

        // Step 4: Variant - reserve inventory (implemented by subclass)
        if (!ReserveInventory(order))
            throw new InvalidOperationException("Could not reserve inventory.");

        // Step 5: Variant - charge payment (implemented by subclass)
        var paymentSuccess = ChargePayment(order, finalPrice);
        if (!paymentSuccess)
            throw new InvalidOperationException("Payment processing failed.");

        // Step 6: Invariant - emit integration event
        PublishOrderProcessedEvent(order);

        // Step 7: Invariant - audit log
        Audit(order);
    }

    // Primitive operations: subclasses must implement
    protected abstract decimal CalculateDiscount(Order order);
    protected abstract bool ReserveInventory(Order order);
    protected abstract bool ChargePayment(Order order, decimal amount);

    // Hook methods: optional, have default implementation
    protected virtual bool Validate(Order order) => order != null && order.Items?.Any == true;
    protected virtual void PublishOrderProcessedEvent(Order order) { /* default: no-op or EF Core emit */ }
    protected virtual void Audit(Order order) { /* default: write to DB */ }
}
```

### 4.2 Two Concrete Implementations

```csharp
public class RetailOrderProcessor : OrderProcessingTemplate
{
    protected override decimal CalculateDiscount(Order order)
    {
        // Retail: 5% if over $50, else 0
        return order.OriginalPrice > 50m ? order.OriginalPrice * 0.05m : 0m;
    }

    protected override bool ReserveInventory(Order order)
    {
        // Simulate inventory reservation
        Console.WriteLine($"[Retail] Reserving {order.Items.Sum(i => i.Quantity)} items...");
        return true;
    }

    protected override bool ChargePayment(Order order, decimal amount)
    {
        Console.WriteLine($"[Retail] Charging credit card ${amount:F2}...");
        return true; // assume success
    }
}

public class WholesaleOrderProcessor : OrderProcessingTemplate
{
    protected override decimal CalculateDiscount(Order order)
    {
        // Wholesale: tiered discount based on quantity
        var totalQty = order.Items.Sum(i => i.Quantity);
        return totalQty switch
        {
            > 100 => order.OriginalPrice * 0.20m,
            > 50 => order.OriginalPrice * 0.10m,
            _ => 0m
        };
    }

    protected override bool ReserveInventory(Order order)
    {
        Console.WriteLine($"[Wholesale] Allocating {order.Items.Sum(i => i.Quantity)} items to palette...");
        return true;
    }

    protected override bool ChargePayment(Order order, decimal amount)
    {
        Console.WriteLine($"[Wholesale] Invoicing net-30, amount ${amount:F2}...");
        // In reality, this might not charge immediately
        return true;
    }
}
```

### 4.3 Modern C# 12 / .NET 8 Enhancements

- **`protected sealed override`** on template method to prevent further overriding while allowing primitive overrides.
- **Primary constructors** with records for immutable order data.
- **Functional options** pattern can be combined: the template method accepts an `Action<Order>` or `IPriceStrategy` via constructor injection for even more flexibility, but the core skeleton stays.

### 4.4 Collaboration & Execution Flow (Code Walkthrough)

```csharp
// Controller or service usage
public class OrderController : ControllerBase
{
    [HttpPost]
    public IActionResult PlaceOrder(PlaceOrderRequest req)
    {
        var order = req.MapToOrder();
        
        // Polymorphic call – the template method skeleton runs, subclasses provide steps
        var processor = req.CustomerSegment switch
        {
            "retail"    => new RetailOrderProcessor(),
            "wholesale" => new WholesaleOrderProcessor(),
            _ => throw new ArgumentException("Unknown segment")
        };

        processor.ProcessOrder(order); // skeleton executes, variants run
        return Ok(new { order.Id, order.FinalPrice });
    }
}
```

**Execution Trace (Retail):**
1. `ProcessOrder(order)` entered
2. `Validate(order)` → true (common)
3. `CalculateDiscount(order)` → retail-specific 5% applied
4. `ReserveInventory(order)` → retail inventory logic
5. `ChargePayment(order, finalPrice)` → credit card charge
6. `PublishOrderProcessedEvent(order)` → Service Bus message
7. `Audit(order)` → DB log
8. Return to client

---

## 5. Enterprise Use Cases

### Use Case 1: Multi-Step Order Fulfillment Pipeline
**Requirement:** An e-commerce platform needs to process orders through a rigid sequence: validate → apply pricing → reserve inventory → charge payment → send confirmation email → emit analytics event. Retail, corporate, and wholesale customers have different discount engines, payment providers, and inventory rules.

**Template Method Application:**
- `OrderProcessingTemplate` defines the skeleton.
- `RetailOrderProcessor` implements discount via percentage, payment via Stripe.
- `WholesaleOrderProcessor` implements discount via tiered pricing, payment via net-30 invoicing.
- `ExportOrderProcessor` adds an extra variant step: customs classification (via hook method or extension point).

**Alternatives Considered:**
- **Strategy pattern**: Would swap the entire algorithm, not suitable when the sequence must remain fixed.
- **Chain of Responsibility**: Each step is a separate handler; order of execution must be manually configured, error-prone.

**Trade-offs:**
- ✅ Guarantees execution order, eliminates duplicated skeleton code.
- ⚠️ Subclasses are coupled to the base class hierarchy; changing the skeleton requires touching the abstract class.
- 💡 *Mitigation*: Make template method `sealed` and only allow primitive overrides; use code reviews to manage skeleton changes.

---

### Use Case 2: ASP.NET Core Middleware Pipeline Extension
**Requirement:** An API needs a consistent request-processing pipeline: authenticate → rate-limit → validate payload → business logic → log response. Different API versions or feature flags may skip or alter certain steps.

**Template Method Application:**
- `BaseRequestMiddleware` defines `InvokeAsync(HttpContext context)` as the template.
- Fixed steps: `Authenticate(context)`, `RateLimit(context)`, `ValidatePayload(context)`.
- Variant steps: `BusinessLogic(context)` injected via delegate or subclass.
- Hook: `LogResponse(context)` with optional override.

**Code Sketch:**

```csharp
public abstract class BaseRequestMiddleware
{
    public async Task InvokeAsync(HttpContext context, RequestDelegate next)
    {
        if (!Authenticate(context)) { context.Response.StatusCode = 401; return; }
        if (!RateLimit(context)) { context.Response.StatusCode = 429; return; }
        if (!ValidatePayload(context)) { context.Response.StatusCode = 400; return; }

        // Variant
        await BusinessLogic(context);

        LogResponse(context);
        await next(context);
    }

    protected virtual bool Authenticate(HttpContext c) => ...;
    protected virtual bool RateLimit(HttpContext c) => ...;
    protected virtual bool ValidatePayload(HttpContext c) => ...;
    protected virtual void LogResponse(HttpContext c) => ...;
    protected abstract Task BusinessLogic(HttpContext c); // must be implemented
}
```

**Alternatives:** Standard ASP.NET Core middleware composition (`UseWhen`, pipeline branching) is often better for truly conditional branching. Template Method is best when the **sequence** is the constant, not the presence of steps.

**Trade-offs:** ✅ Clean, testable skeleton; ⚠️ Less flexible than full middleware composition for dynamic branching.

---

### Use Case 3: Financial Settlement Pipeline (Payments, Reconciliation, Reporting)
**Requirement:** A payment services platform processes transactions through: **fraud check** → **card authorization** → **settlement** → **general ledger posting** → **notification**. Different payment methods (credit card, ACH, crypto) have different authorization and settlement steps, but the post-authorization sequence is identical.

**Template Method Application:**
- `PaymentSettlementTemplate` skeleton.
- `CreditCardSettlement` → `Authorize()` via gateway, `Settlement()` via acquirer.
- `ACH Settlement` → `VerifyBankAccount()`, `SubmitSettlement()` (different timing, no card authorization).
- `Crypto Settlement` → `ConfirmConfirmations()`, `ConvertToFiat()`.

**Alternatives:** **Strategy pattern** could swap the whole settlement process, but would lose the guaranteed post-authorization steps (ledger posting, notifications).

**Trade-offs:** ✅ Ensures compliance steps (ledger, audit) always run; ⚠️ Rigid if a new payment method needs to insert a step before authorization.

---

## 6. Practical .NET Application

### 6.1 Project Structure (Minimal API + Clean Architecture Lite)

```
OrderService/
├── Domain/
│   └── Order.cs
│   └── OrderStatus.cs
├── Application/
│   ├── Interfaces/
│   │   ├── IOrderProcessor.cs
│   │   └── IOrderRepository.cs
│   └── Services/
│   │   └── OrderProcessingTemplate.cs
├── Infrastructure/
│   ├── DbContexts/
│   │   └── AppDbContext.cs
│   └── Persistence/
│       └── OrderProcessorConfig.cs
├── API/
│   └── Endpoints/
│       └── OrderEndpoints.cs
├── Middleware/
│   └── RequestValidationMiddleware.cs
└── appsettings.json
```

### 6.2 Interfaces & Template Class

```csharp
// Application/Services/OrderProcessingTemplate.cs
public abstract class OrderProcessingTemplate
{
    // Template method - sealed to prevent restructuring
    public sealed async Task ProcessOrderAsync(Order order, CancellationToken ct = default)
    {
        if (!Validate(order))
            throw new OrderValidationException("Order failed validation.");

        // Variant step 1
        var discount = CalculateDiscount(order);
        order.AppliedDiscount = discount;

        // Invariant step - compute price
        order.FinalPrice = order.OriginalPrice - discount;

        // Variant step 2
        var inventoryReserved = await ReserveInventoryAsync(order, ct);
        if (!inventoryReserved)
            throw new InventoryReservationException("Could not reserve inventory.");

        // Variant step 3
        var paymentSuccess = await ChargePaymentAsync(order, order.FinalPrice, ct);
        if (!paymentSuccess)
            throw new PaymentException("Payment failed.");

        // Invariant step - publish event
        await PublishOrderProcessedAsync(order, ct);

        // Invariant step - audit
        await AuditOrderAsync(order, ct);
    }

    // Primitives: must be implemented by subclasses
    protected abstract decimal CalculateDiscount(Order order);
    protected abstract Task<bool> ReserveInventoryAsync(Order order, CancellationToken ct);
    protected abstract Task<bool> ChargePaymentAsync(Order order, decimal amount, CancellationToken ct);

    // Hooks: optional, default implementations
    protected virtual bool Validate(Order order) => order != null && order.Items?.Count > 0;
    
    protected virtual async Task PublishOrderProcessedAsync(Order order, CancellationToken ct)
    {
        // Default: no-op. Subclasses or DI can override.
        await Task.CompletedTask;
    }

    protected virtual async Task AuditOrderAsync(Order order, CancellationToken ct)
    {
        // Example: EF Core save changes, or emit to Service Bus
        await Task.CompletedTask;
    }
}
```

### 6.3 Concrete Processors

```csharp
public class RetailOrderProcessor : OrderProcessingTemplate
{
    private readonly IOrderRepository _repo;
    private readonly ILogger<RetailOrderProcessor> _logger;

    public RetailOrderProcessor(IOrderRepository repo, ILogger<RetailOrderProcessor> logger)
    {
        _repo = repo;
        _logger = logger;
    }

    protected override decimal CalculateDiscount(Order order)
    {
        return order.Total > 100m ? order.Total * 0.10m : 0m;
    }

    protected override async Task<bool> ReserveInventoryAsync(Order order, CancellationToken ct)
    {
        _logger.LogInformation("Reserving inventory for retail order {Id}", order.Id);
        await Task.Delay(50, ct); // simulate
        return true;
    }

    protected override async Task<bool> ChargePaymentAsync(Order order, decimal amount, CancellationToken ct)
    {
        _logger.LogInformation("Charging retail card ${Amount} for order {Id}", amount, order.Id);
        await Task.Delay(30, ct);
        return true; // simplified
    }

    // Optional override of hook
    protected override async Task PublishOrderProcessedAsync(Order order, CancellationToken ct)
    {
        await _repo.EmitIntegrationEventAsync(order, ct);
        await base.PublishOrderProcessedAsync(order, ct);
    }
}

public class WholesaleOrderProcessor : OrderProcessingTemplate
{
    private readonly IOrderRepository _repo;
    private readonly ILogger<WholesaleOrderProcessor> _logger;

    public WholesaleOrderProcessor(IOrderRepository repo, ILogger<WholesaleOrderProcessor> logger)
    {
        _repo = repo;
        _logger = logger;
    }

    protected override decimal CalculateDiscount(Order order)
    {
        // Tiered: 15% > 500, 10% > 200
        return order.Total switch
        {
            > 500m => order.Total * 0.15m,
            > 200m => order.Total * 0.10m,
            _ => 0m
        };
    }

    protected override async Task<bool> ReserveInventoryAsync(Order order, CancellationToken ct)
    {
        // Warehouse logic
        await Task.Delay(100, ct);
        return true;
    }

    protected override async Task<bool> ChargePaymentAsync(Order order, decimal amount, CancellationToken ct)
    {
        // Net-30 invoicing, no immediate charge
        _logger.LogInformation("Wholesale invoicing ${Amount} for order {Id}", amount, order.Id);
        return await Task.FromResult(true);
    }
}
```

### 6.4 ASP.NET Core Minimal API Integration

```csharp
// API/Endpoints/OrderEndpoints.cs
public static class OrderEndpoints
{
    public static IEndpointMap MapOrderEndpoints(this IEndpointRouteBuilder app)
    {
        app.MapPost("/api/orders", async (
            [FromBody] PlaceOrderRequest req,
            IOrderProcessorFactory factory,
            CancellationToken ct) =>
        {
            var order = req.ToOrder();
            var processor = factory.CreateProcessor(req.CustomerSegment);
            
            await processor.ProcessOrderAsync(order, ct);

            return Results.Ok(new { order.Id, order.FinalPrice, Status = order.Status });
        })
        .WithName("PlaceOrder")
        .WithOpenApi();

        return app;
    }
}
```

### 6.5 DI Registration

```csharp // Program.cs
builder.Services.AddScoped<IOrderProcessorFactory, OrderProcessorFactory>();
builder.Services.Decorate<OrderProcessingTemplate>((next, sp) => 
{
    // Logging decorator example
    var logger = sp.GetRequired<ILogger<LoggingOrderProcessorDecorator>>();
    return new LoggingOrderProcessorDecorator(next, logger);
});

builder.Services.AddScoped<OrderProcessingTemplate>(sp =>
{
    // Resolve concrete based on config or context
    var segment = sp.GetRequiredService<IConfiguration>("CustomerSegment")?.GetValue<string>("Segment") ?? "retail";
    return segment switch
    {
        "wholesale" => sp.GetRequiredService<WholesaleOrderProcessor>(),
        _ => sp.GetRequiredService<RetailOrderProcessor>()
    };
});
```

### 6.6 Logging Decorator (optional, demonstrates combination)

```csharp
public class LoggingOrderProcessorDecorator : OrderProcessingTemplate
{
    private readonly OrderProcessingTemplate _decorated;
    private readonly ILogger<LoggingOrderProcessorDecorator> _logger;

    public LoggingOrderProcessorDecorator(OrderProcessingTemplate decorated, ILogger<LoggingOrderProcessorDecorator> logger)
    {
        _decorated = decorated;
        _logger = logger;
    }

    // We can either redirect templateMethod call, or just wrap specific steps
    // For brevity, we'll just log before/after
    public sealed override async Task ProcessOrderAsync(Order order, CancellationToken ct)
    {
        _logger.LogInformation("Starting order processing for {Id}", order.Id);
        await _decorated.ProcessOrderAsync(order, ct);
        _logger.LogInformation("Order processing complete for {Id}", order.Id);
    }

    // Primitives are still delegated
    protected override decimal CalculateDiscount(Order order) => _decorated.CalculateDiscount(order);
    protected override Task<bool> ReserveInventoryAsync(Order order, CancellationToken ct) => _decorated.ReserveInventoryAsync(order, ct);
    protected override Task<bool> ChargePaymentAsync(Order order, decimal amount, CancellationToken ct) => _decorated.ChargePaymentAsync(order, amount, ct);
    // ... etc
}
```

### 6.7 Error Handling & Configuration

- **Configuration**: `appsettings.json` -> `CustomerSegment` or use environment variables to select processor at runtime.
- **Error Handling**: Template method throws domain-specific exceptions (`OrderValidationException`, `InventoryReservationException`, `PaymentException`). Middleware centralizes handling.
- **Pipeline**: ASP.NET Core exception handler maps these to appropriate HTTP status codes (400, 409, 422, 500).

---

## 7. SOLID and Design Principles

| Principle | Relation to Template Method |
|-----------|-----------------------------|
| **S – Single Responsibility** | The `AbstractClass` has one responsibility: defining and executing the algorithm skeleton. Subclasses have their own responsibility: implementing variant steps. |
| **O – Open/Closed** | New processing variants are added by **extending** (new subclass) without **modifying** the base template. The skeleton is closed for modification but open for extension. |
| **L – Liskov Substitution** | Any `ConcreteClass` should be substitutable for `AbstractClass` without breaking the algorithm's contract. The template method's preconditions/postconditions must hold for all subclasses. |
| **I – Interface Segregation** | Not directly applicable (inheritance-based), but the primitive operations should be **focused** – each method should do one thing (e.g., `CalculateDiscount`, not `CalculateDiscountAndValidate`). |
| **D – Dependency Inversion** | High-level module (client) depends on `OrderProcessingTemplate` abstraction. Low-level modules (concrete processors) depend on the abstraction (they implement it). DI further inverts control. |

### Benefits from SOLID Perspective
- **SRP**: Skeleton logic vs. variant logic are separated.
- **OCP**: Add new order types (retail, wholesale, export) by adding new classes, not changing existing skeleton code.
- **LSP**: As long as subclasses honor the template's contract (execute steps in order, accept same input/output types), they're interchangeable.
- **DIP**: The API/controller depends on `OrderProcessingTemplate`, not concrete processors. DI container resolves the concrete at runtime.

### Potential Violations & Fixes
- **Violation**: Subclass calls `base.ProcessOrder()` but also executes steps out of order or skips some.
  - **Fix**: Make template method `sealed`; document that only primitive operations may be overridden; use static analysis or code reviews.
- **Violation**: Base class has too many abstract primitives, forcing subclasses to implement unnecessary steps.
  - **Fix**: Use **hook methods** with default no-op implementations for truly optional steps. Distinguish between *required* primitives and *optional* hooks.

---

## 8. Unit Testing

### 8.1 Test Infrastructure

```csharp
// xUnit test base
public abstract class OrderProcessingTemplateTests
{
    protected OrderOrder Order { get; }
    
    protected OrderProcessingTemplate TestsSubject { get; init; }
    
    protected OrderProcessingTemplateTests()
    {
        Order = new Order { Id = Guid.NewGuid(), Items = new[] { new OrderItem { ProductId = 1, Quantity = 2 } }, OriginalPrice = 200m };
    }
}
```

### 8.2 Positive Scenario Test (Retail)

```csharp
public class RetailOrderProcessorTests : OrderProcessingTemplateTests
{
    public RetailOrderProcessorTests()
    {
        TestsSubject = new RetailOrderProcessor(/* mocks */);
    }

    [Fact]
    public async Task ProcessOrderAsync_ValidRetailOrder_AppliesDiscountAndReservesInventory()
    {
        // Act
        await TestsSubject.ProcessOrderAsync(Order, CancellationToken.None);

        // Assert
        Order.AppliedDiscount.Should().Be(20m); // 10% of 200
        Order.FinalPrice.Should().Be(180m);
        // Inventory reservation was called via primitive
    }

    [Fact]
    public async Task ProcessOrderAsync_NullOrder_ThrowsOrderValidationException()
    {
        // Arrange
        Order = null!;

        // Act & Assert
        await FluentAwaiting.AssertThat(() => TestsSubject.ProcessOrderAsync(Order!, CancellationToken.None))
            .ThrowsAsync<OrderValidationException>();
    }
}
```

### 8.3 Negative Scenario Test (Wholesale, missing inventory)

```csharp
public class WholesaleOrderProcessorTests : OrderProcessingTemplateTests
{
    public WholesaleOrderProcessorTests()
    {
        TestsSubject = new WholesaleOrderProcessor(/* mocks */);
    }

    [Fact]
    public async Task ProcessOrderAsync_InventoryReservationFails_ThrowsInventoryException()
    {
        // Arrange: make ReserveInventoryAsync always fail
        var mockRepo = new Mock<IOrderRepository>();
        mockRepo.Setup(r => r.ReserveInventoryAsync(It.IsAny<Order>(), It.IsAny<CancellationToken>()))
                .ReturnsAsync(false);

        var processor = new WholesaleOrderProcessor(mockRepo.Object, NullLogger<WholesaleOrderProcessor>.Instance);

        // Act & Assert
        await Assert.ThrowsAsync<InventoryReservationException>(() =>
            processor.ProcessOrderAsync(Order, CancellationToken.None));
    }

    [Fact]
    public async Task ProcessOrderAsync_PaymentSucceeds_EmitsIntegrationEvent()
    {
        // Arrange & Act
        await TestsSubject.ProcessOrderAsync(Order, CancellationToken.None);

        // Assert - verify event was published (mocked repo)
        // ...
    }
}
```

### 8.4 Testing the Template Method Itself (Structure, Not Implementation)

```csharp
public class TemplateMethodStructureTests
{
    [Fact]
    public void TemplateMethod_IsSealed_PreventsRestructuring()
    {
        // Reflect or just verify design intent via code review
        var method = typeof(OrderProcessingTemplate).GetMethod("ProcessOrderAsync", BindingFlags.Public | Instance);
        // In modern C# we can't easily detect 'sealed' at runtime without reflection,
        // but we can enforce via code analysis or unit test that checks inheritance.
        
        // Example: ensure no concrete subclass overrides ProcessOrderAsync
        foreach (var type in AssemblyLoader.LoadAll())
        {
            foreach (var method in type.GetMethods())
            {
                if (method.Name == nameof(OrderProcessingTemplate.ProcessOrderAsync))
                    Assert.False(method.IsOverridByConcrete, "Subclass should not override template method");
            }
        }
    }
}
```

### 8.5 Testability Tips
- **Dependency Injection**: Inject repositories, loggers, external clients via constructor; template method doesn't service them directly.
- **Mock Primitives**: Since primitives are the only abstract members, mock those in tests.
- **Template Method Testing**: Focus on integration-style tests that verify the **full flow** runs in the correct order, plus unit tests for each primitive in isolation.
- **Negative Cases**: Test that exceptions from primitives propagate correctly and that invariant steps after a failing primitive are **not executed** (or are executed only if the template handles rollback).

---

## 9. Advantages and Trade-offs

| Aspect | Details |
|--------|---------|
| **Advantages** | ✅ **Code reuse**: Invariant algorithm code lives in one place.<br>✅ **Enforced structure**: Guarantees steps execute in the correct order across all variants.<br>✅ **Open/Closed compliant**: New subclasses add behavior without modifying existing skeleton.<br>✅ **Clear separation**: Skeleton vs. primitives are distinctly delineated.<br>✅ **Testability**: Each primitive can be tested in isolation; the template flow can be integration-tested.<br>✅ **Framework-friendly**: Used extensively in .NET (EF Core, ASP.NET Core middleware, validation pipelines). |
| **Trade-offs / Disadvantages** | ⚠️ **Inheritance coupling**: Subclasses are tied to the base class hierarchy; changing the skeleton (adding/removing a step) requires modifying the abstract class and all subclasses.<br>⚠️ **Rigidity**: If the algorithm needs to change drastically per variant, the pattern may feel forced; Strategy may be better.<br>⚠️ **Haskell-like "template method" anti-pattern**: Overusing inheritance for what could be composition; can lead to deep, fragile hierarchies.<br>⚠️ **Testing complexity**: Requires testing both the template flow and each primitive; however, this is a minor overhead given the structure benefits. |
| **Performance** | Negligible overhead. The template method is a direct method call; primitive invocations are virtual/abstract calls, which JIT in .NET 8 inlines aggressively. No significant performance impact. |
| **Scalability** | ✅ High. The pattern promotes stable skeletons that can be extended independently. In microservices, each service can have its own template pipeline without affecting others. |
| **Maintainability** | ✅ Improved. Bugs in the skeleton (e.g., missed step, wrong order) are fixed once in the abstract class. Variant bugs are isolated to subclasses. |
| **Simpler Alternatives** | - **Strategy pattern**: When the entire algorithm should be swap-pluggable, not just steps.<br>- **Pipeline / Handler chain**: When steps are independently composable and order may change dynamically.<br>- **Functional composition**: In F# or with delegates/C# `Action<T>`, a series of functions can mimic the template without inheritance. |

**When to Choose Template Method:**
- The algorithm structure is **fixed** and **critical** (e.g., compliance, audit, reporting).
- You have **multiple related** variants that share most steps.
- You want to **encapsulate** the invariant code and prevent its duplication.

**When to Avoid:**
- Variants differ **fundamentally** (different sequences, different numbers of steps).
- You need **runtime** swappable behavior (Strategy + DI).
- You want to **avoid inheritance** entirely (favor composition/delegates).

---

## 10. Pattern Comparison

| Pattern | Template Method | Strategy | State | Visitor |
|---------|-----------------|----------|-------|---------|
| **Intent** | Define algorithm skeleton, defer steps to subclasses. | Swap entire algorithm behavior at runtime. | Allow an object to alter its behavior when its internal state changes. | Operate on elements of an object structure. |
| **Code Structure** | Inheritance-based. Base class calls abstract/hook methods in subclasses. | Composition-based. Client selects a strategy object; context delegates to it. | State pattern uses context-object delegation to concrete state objects. | Visitor uses double-dispatch on element types. |
| **Execution Flow** | Fixed skeleton, variant steps called at specific points. | Entire algorithm replaced; caller doesn't control order. | Behavior changes with state transitions; often linear. | Traversal of structure, operation applied per element. |
| **When to Use** | Fixed sequence, variant steps; enforce order; code reuse across related classes. | Entire algorithm interchangeable at runtime; different architectures for same problem. | Object's behavior changes over time based on internal condition. | Need to perform many different operations on complex object structures. |
| **Inheritance** | Uses inheritance (is-a relationship). | Favors composition (has-a). | Uses inheritance for states, but often combined with composition. | Uses inheritance for element classes, visitors operate on them. |
| **Open/Closed** | ✅ Extend by adding subclasses; skeleton closed for modification. | ✅ Extend by adding new strategy classes; context unchanged. | ✅ Extend by adding new state classes. | ✅ Extend by adding new visitor classes; element structure may change. |
| **Typical Example** | Order processing pipeline (validate → price → pay → ship). | Payment strategy (credit card vs ACH vs crypto). | UI widget behavior (expanded/collapsed, editing mode). | AST traversal for type checking, code generation. |
| **C#/.NET Manifestations** | `FileStream`, `StreamWriter` write methods; ASP.NET Core middleware skeleton; EF Core change tracking pipeline. | `SqlConnection` vs `OleDbConnection` (different implementations, same interface). | `Context` objects in finite-state machines. | `ExpressionVisitor`, `CSharpSyntaxVisitor`. |
| **Misconceptions** | "It's just inheritance." → It's about **encapsulating invariant behavior** and **controlling extension points**. | "It's the same as Template Method." → Strategy swaps the **whole** algorithm; Template Method only steps. | "It's always a replacement for Strategy." → State manages **lifecycle** of behavior; Template manages **algorithm structure**. | "It's only for compilers." → Used anytime you need to add operations to a structure without modifying it. |

### Selection Criteria Cheat-Sheet

| Situation | Recommended Pattern |
|-----------|---------------------|
| Fixed sequence of steps, some vary | **Template Method** |
| entire algorithm may change at runtime | **Strategy** |
| behavior changes with object state over time | **State** |
| need to add operations to existing object structures | **Visitor** |
| want to avoid inheritance, use delegates | **Functional / Delegate-based pipeline** |

### Misconceptions & Clarifications
- **"Template Method is just inheritance."** → It's about **encapsulating invariant logic** and **defining extension points**. You can implement the "template" effect in C# without deep inheritance using delegates/pipelines, but the GoF pattern specifically uses inheritance to enforce structure.
- **"Always use Strategy over Template Method."** → Strategy is for **algorithm selection**; Template Method is for **algorithm structure enforcement**. If the step order matters for correctness (compliance, audit, reporting), Strategy won't guarantee it.
- **"Template Method leads to class explosion."** → Only if you create a subclass for every tiny variation. Use **hook methods** with defaults for optional steps, and combine with **Strategy** for truly variant segments.

---

## 11. Architecture Decision Scenario

### Enterprise Problem
A growing retail digital platform introduces three new customer segments: **Retail**, **Wholesale**, and **Export**. Each segment has a different order fulfillment lifecycle, but all must comply with company-wide requirements:
1. **Validate** order data (company-wide rules: SKU existence, quantity limits, address format).
2. **Calculate** discounts (segment-specific: retail % discount, wholesale tiered, export tax-exempt).
3. **Reserve** inventory (different warehouses, allocation rules).
4. **Charge** payment (different providers: Stripe for retail, invoicing for wholesale, crypto gateway for export).
5. **Emit** integration event (company-wide: OrderProcessed event to Service Bus).
6. **Audit** to immutable storage (company-wide: append-only log to Azure Table Storage).

**Constraints:**
- The **order of steps must never change** – compliance auditors require the exact sequence.
- New segments may be added in the future; adding a new segment should **not** require modifying existing processing code (Open/Closed).
- Each segment's steps have **different implementations** (different APIs, different data models).
- The system must be **testable** in isolation and **observable** (logging, metrics).

### Requirements Analysis
| Requirement | Implication |
|-------------|-------------|
| Fixed step sequence | → Template Method is appropriate; the skeleton is non-negotiable. |
| Segment-specific logic | → Primitive operations (abstract methods) capture the variants. |
| Future segments without code changes | → Open/Closed principle; new subclasses added, base class untouched. |
| Compliance/mandated sequence | → Template method `sealed`; only primitives overridable. |
| Observability & logging | → Hook methods or decorator pattern can add cross-cutting concerns. |
| Unit testing | → Each primitive can be mocked; template flow tested via integration. |

### Solution Selection
**Pattern:** `Template Method`  
**Rationale:**
- The **algorithm skeleton** (validate → calculate → reserve → charge → emit → audit) is **fixed** by business policy and compliance.
- **Variant steps** (discount calculation, inventory reservation, payment charging) differ per segment and are best encapsulated in subclasses.
- The **base class** can enforce the sequence, invoke invariants (validation, event emission, audit), and leave variant steps to subclasses.
- **`sealed` template method** prevents any subclass from reordering or skipping steps, satisfying auditors.
- **Open/Closed** compliance: adding a new segment (e.g., DropShip, Subscription) only requires a new concrete class, no changes to the base pipeline.
- **DI integration**: The API/controller receives an `IOrderProcessor` abstraction; a factory resolves the concrete segment processor at runtime.

### Alternative Patterns Considered & Rejected

| Pattern | Why Rejected |
|---------|--------------|
| **Strategy pattern** | Would swap the entire algorithm. The step sequence (validate → charge → audit) would differ per strategy, risking non-compliant execution order. Hard to guarantee the invariant steps run in all strategies. |
| **Chain of Responsibility** | Each step is a separate handler; order must be manually configured in the pipeline. Easy to accidentally skip or reorder steps, especially as new handlers are added. No guarantee of sequence. |
| **State pattern** | Behavior changes with internal state, not per-segment variant. Overkill for this scenario; state transitions would model something like "order → paid → shipped," not "retail vs wholesale processing." |
| **Simple inheritance without template method** | Leads to duplicated skeleton code across subclasses; maintenance nightmare when a new step (e.g., fraud check) is added – every subclass must be updated. |

### Justification (Senior Architect Perspective)
- **Compliance assurance**: The `sealed` template method + primitive overrides gives us compile-time enforcement that the sequence cannot be broken by accident.
- **Extensibility**: Adding a new segment is a **pure addition** – new file, new class, register in DI. No risk of breaking existing segments.
- **Testability**: Primitives are isolated mocks; the template flow is a single integration test per segment. Cross-cutting concerns (logging, metrics) can be added via decorator without touching the skeleton.
- **Maintainability**: Bug in the sequence (e.g., audit run before payment) fixes one place. Variant bugs (e.g., wrong discount formula) are isolated.
- **Risk**: If a future requirement demands **dynamic** step insertion (e.g., "insert fraud check only for high-value orders"), we would need to revisit and possibly blend with **Strategy** or a **pipeline** approach. But for the current mandate, Template Method is the most robust, architecturally sound choice.

### Alternatives & Trade-offs (if requirements change)
- **If future needs require runtime step selection** → Consider **Strategy** for the variant segments, but keep a **fixed skeleton** for compliance steps via a hybrid: template method calls a strategy for the "variant block" within the fixed sequence.
- **If steps themselves become highly configurable** → Move to **Pipeline/Handler Chain** with explicit ordering configuration (e.g., ASP.NET Core middleware `UseWhen` or `Map` branches), but accept loss of compile-time sequence guarantees.
- **If the organization adopts CQRS/ES** → The processing pipeline could become a **command handler** with pre/post processing hooks, but the core algorithm structure may still benefit from Template Method if the sequence is rigid.

---

## 12. Knowledge Assessment

### Conceptual Questions
1. **What is the primary purpose of the Template Method pattern?**  
   *Answer:* To define the skeleton of an algorithm in a base class, deferring certain steps to subclasses. It lets subclasses redefine steps without changing the algorithm's structure.

2. **How does the Template Method differ from the Strategy pattern?**  
   *Answer:* Template Method uses inheritance and fixes the algorithm skeleton while letting subclasses implement variant steps. Strategy uses composition and swaps the entire algorithm at runtime; the caller doesn't control the internal step order.

3. **Can a Template Method be final/sealed? What's the benefit?**  
   *Answer:* Yes, making the template method `sealed` prevents subclasses from restructuring the algorithm skeleton, ensuring the execution order remains consistent across all variants. This is critical for compliance and audit scenarios.

4. **What is a "hook method" in the context of Template Method?**  
   *Answer:* A hook method is a method in the base class with a default (often no-op) implementation that subclasses may optionally override. It allows optional steps in the algorithm without forcing every subclass to implement them.

5. **Is the Template Method pattern compatible with the Open/Closed Principle?**  
   *Answer:* Yes. The skeleton is closed for modification (you don't change the base class to add new variants), but the pattern is open for extension (you add new subclasses to introduce new behavior).

### Implementation Questions
6. **Write a C# `templateMethod` that calls three primitives, where the first and last are invariant, and the middle one is variant. Show how a subclass overrides only the middle primitive.**  
   *See Section 4.1 & 4.2 for full example.*

7. **How would you add logging to the template method execution flow without modifying the base class?**  
   *Answer:* Use a **decorator pattern** that wraps the concrete processor, or use **aspect-oriented** techniques (interceptors, middleware). The template method itself stays untouched; the decorator can call `base.ProcessOrder()` and add before/after logging.

8. **Write a unit test that verifies the template method executes primitives in the correct order.**  
   *See Section 8.4 for a structural test; also possible to use a spy that records method call order on a mock base class.*

9. **What are the risks of making all template method steps primitives (i.e., no invariant code in the base class)?**  
   *Answer:* If there's no invariant code in the base class, the pattern degenerates to just inheritance with abstract methods. The "template" benefit (enforced structure, code reuse) is lost. You'd be better off with an interface + separate implementation classes (Strategy).

10. **How can you prevent a subclass from calling `base.ProcessOrder()` in the wrong order or skipping steps?**  
    *Answer:* Make `ProcessOrder()` `sealed`. Document that only the primitive operations should be overridden. Use code analysis rules, static analysis (Roslyn analyzers), or a base class that tracks execution state internally (advanced, rarely needed).

### Scenario-Based Questions
11. **You have an order processing system where retail orders need fraud checks, wholesale orders need credit checks, and export orders need customs validation. All three must: validate → check → reserve → charge → emit event. Which pattern do you use, and how do you structure the classes?**  
    *Answer:* Use **Template Method**. The base class `OrderProcessingTemplate` defines `ProcessOrder()` with the fixed sequence, calls abstract primitives `PerformFraudCheck()`/`PerformCreditCheck()`/`PerformCustomsValidation()`, and concrete invariants like `EmitEvent()`. Each segment subclass implements its own check primitive. The template method is `sealed`.

12. **In a microservices architecture, you need to process orders in Service A, but Service B has a completely different pipeline with no shared steps. Should you still use Template Method? Why or why not?**  
    *Answer:* No. If there's **no shared skeleton**, the pattern adds unnecessary inheritance complexity. Prefer **Strategy** (each service has its own processor class, selected via DI) or even plain polymorphism with a common interface if there's any shared contract. Template Method shines when multiple services/share a common algorithm structure.

13. **You are refactoring a codebase where each order processor duplicates a 15-step initialization/shutdown sequence. How do you apply the Template Method to reduce duplication?**  
    *Answer:* Identify the 15-step sequence. Create an `OrderProcessingTemplate` with a `templateMethod()` that calls 15 primitives (or a mix of primitives and concrete steps). Each existing processor becomes a subclass implementing the primitives. The duplication vanishes; the sequence is now in one place.

14. **Design a `PaymentProcessingTemplate` that handles: authorize → capture → settle → notify. The authorize and notify steps vary by payment method, but capture and settle are always the same. Sketch the class diagram and template method.**  
    *Answer:* 
    - `PaymentProcessingTemplate` has `ProcessPayment()` (sealed) that calls `Authorize()` (abstract), then concrete `Capture()`, `Settle()`, then `Notify()` (abstract).
    - Subclasses: `CreditCardPayment`, `ACHPayment`, `CryptoPayment` implement `Authorize()` and `Notify()`.
    - `Capture` and `Settle` are concrete in the base class, same for all.
    - Diagram: Base class with template method calling 4 steps; 2 abstract, 2 concrete; subclasses implement the 2 abstracts.

### Tricky / Advanced Interview Questions
15. **Can the Template Method pattern work with interfaces instead of abstract classes? If so, how?**  
    *Answer:* Not directly, because the pattern relies on a **base class** to define the template method and invoke primitives. However, you can achieve a similar effect using a **context class** that takes a **strategy object** + a **chain of responsibility** or **pipeline** configured via delegate collection. The "template" becomes a method that iterates over a list of `Action` delegates. This loses the compile-time enforcement of step order but gains flexibility.

16. **What if a subclass needs to execute additional steps before or after the template method's skeleton?**  
    *Answer:* This is an **anti-pattern** in the classic GoF template method. The solution is to use **hook methods** for optional pre/post steps, or **decorator** to wrap the concrete processor. If a subclass *must* add a step, consider whether the skeleton is truly fixed, or if **Strategy** is more appropriate.

17. **How does the Template Method pattern interact with .NET's `sealed` keyword and why would you use it?**  
    *Answer:* In C#, you can `seal` the template method to prevent overriding while still allowing primitive overrides. This is a best practice for compliance-critical skeletons. Example: `public sealed void ProcessOrder(...) { ... }`. Subclasses still override `CalculateDiscount()` etc., but cannot rearrange the call order.

18. **Is it possible for the template method to have different behavior based on some runtime state, while still preserving the skeleton?**  
    *Answer:* Yes, but carefully. The template method itself can check state (e.g., `if (order.IsHighValue) ...`) before calling primitives, but the **structure** (which primitives are called and in what order) must remain constant. If the skeleton itself changes based on state, consider **Strategy** or a **pipeline with conditional branches** (`UseWhen`, `Map`).

19. **What are the testing challenges when using Template Method, and how do you overcome them?**  
    *Answer:* Challenges: testing the full flow requires a concrete subclass; testing each primitive in isolation is easy (mock). Overcome by: (a) writing integration tests that instantiate each concrete processor and call `ProcessOrder()`, verifying side effects (event emitted, DB updated); (b) unit testing each primitive independently with mocks; (c) using a test base that provides a concrete subclass with all primitives stubbed, allowing focus on the template's control flow.

20. **In a legacy codebase, you find duplicated order processing code across 12 classes. You want to apply Template Method, but the classes have different base classes and no common interface. What's your refactoring strategy?**  
    *Answer:* 
    1. Identify the common algorithm skeleton across the 12 classes.
    2. Create a new abstract `OrderProcessingTemplate` base class with the template method and necessary primitives.
    3. Make the 12 existing classes inherit from the new base (or compose via delegation if inheritance is impossible).
    4. Gradually move the duplicated skeleton code into the template method, replacing the old inline sequences with calls to primitives.
    5. Update DI container and rebuild.
    6. Use **strangler fig pattern**: new code goes through the template; old classes can be deprecated over time.
    *Caution:* If the 12 classes are too divergent, it may be better to apply **Strategy** with a common `IOrderProcessor` interface, and accept some duplication, or create a **pipeline** framework.

---

## 📋 Revision Sheet (Quick Reference)

| Category | Key Point |
|----------|-----------|
| **Pattern** | Template Method (GoF Behavioral) |
| **Intent** | Define algorithm skeleton, defer steps to subclasses |
| **Structure** | `AbstractClass.templateMethod()` calls `primitiveOperations()` |
| **C#** | `protected abstract` primitives; `public sealed` template method; hook methods with defaults |
| **When to Use** | Fixed step order, variant steps, code reuse, framework design |
| **When to Avoid** | Entire algorithm varies, runtime swappable behavior, no common skeleton |
| **SOLID** | SRP (skeleton vs variants), OCP (extend via subclasses), LSP (substitutable), DIP (depend on abstraction) |
| **Testing** | Unit test primitives; integration test full flow; mock hooks/dependencies |
| **Advantages** | Enforced structure, code reuse, OCP compliance, maintainable skeleton |
| **Trade-offs** | Inheritance coupling, rigidity if steps change fundamentally, overuse anti-pattern |
| **Related Patterns** | Strategy (algorithm swap), State (behavior w/ state), Pipeline (composition), Hook (optional steps) |
| **C#/.NET** | Used in EF Core change tracking, ASP.NET Core middleware, validation pipelines, file streams |
| **Anti-Patterns** | Making all steps abstract (defeats purpose), deep inheritance for tiny variants, sealed skeleton but primitive override chaos |

--- 

**End of Template Method Pattern Mastery Notes.**

## Knowledge Assessment – Detailed Answers

Below are comprehensive answers to the 20 questions from Section 12, written in the style of a Senior Software Architect & .NET Design Pattern Instructor.

---

### 1. What is the primary purpose of the Template Method pattern?
**Answer:** The primary purpose is to **define the skeleton of an algorithm in a base class** (the "Template Method"), deferring certain steps to subclasses (the "primitive operations"). This promotes code reuse by centralizing invariant logic in one place, while letting subclasses redefine variant behavior without restructuring the overall algorithm. It enforces a consistent execution order across all variants and is a cornerstone of framework design in .NET (e.g., `Stream`, `FileStream`, EF Core change tracking, ASP.NET Core middleware pipeline).

---

### 2. How does the Template Method differ from the Strategy pattern?
**Answer:** 
- **Template Method** uses **inheritance** (`is-a` relationship). The base class defines the algorithm skeleton, and subclasses implement specific steps. The structure (which steps, in what order) is fixed at compile time.
- **Strategy** uses **composition** (`has-a` relationship). The context holds a strategy object and delegates the entire algorithm to it. The caller can swap strategies at runtime, but has no control over the internal step order of the strategy itself.

**Key distinction:** Template Method = "fixed skeleton, variable steps"; Strategy = "swap entire algorithm at runtime". Use Template Method when the step sequence is critical for correctness (compliance, audit); use Strategy when the entire algorithm may change dynamically.

---

### 3. Can a Template Method be final/sealed? What's the benefit?
**Answer:** Yes. In C#, you can declare the template method as `public sealed void ProcessOrder(...)`. The `sealed` keyword prevents subclasses from overriding the template method entirely, ensuring the algorithm skeleton **cannot be restructured** accidentally. This is extremely valuable in enterprise, compliance‑driven scenarios (financial, healthcare, auditing) where the exact order of operations (validate → calculate → charge → audit → emit event) must be guaranteed across all implementations. Subclasses can still override the `protected abstract` primitive operations, but the calling sequence remains immutable.

---

### 4. What is a "hook method" in the context of Template Method?
**Answer:** A **hook method** is a method in the base class that has a **default implementation** (often a no‑op or a minimal default), and subclasses **may optionally override** it. Hook methods allow the template skeleton to include optional steps without forcing every subclass to implement them. For example, in an order processing template, you might have `LogAudit()` with a default `Console.WriteLine` implementation, or `ValidateExtraRules()` that returns `true` by default but can be overridden in a subclass that needs extra validation.

**Benefit:** Keeps the template flexible – subclasses that don't need the extra step don't have to provide a dummy implementation, and the base class maintains control over whether the step runs.

---

### 5. Is the Template Method pattern compatible with the Open/Closed Principle (OCP)?
**Answer:** **Yes**, and it's a classic OCP example. 
- **Closed for modification:** The base class's `templateMethod()` and its invariant code are never changed when new variants are added.
- **Open for extension:** To add a new customer segment or processing variant, you simply create a new subclass that implements the primitive operations. The base skeleton remains untouched.

This satisfies OCP: the system is open for extension (new subclasses) but closed for modification (the template skeleton). It also ties directly to the **Liskov Substitution Principle**, since any concrete subclass can substitute the base class without breaking the algorithm's contract.

---

### 6. Write a C# `templateMethod` that calls three primitives, where the first and last are invariant, and the middle one is variant. Show how a subclass overrides only the middle primitive.

```csharp
public abstract class ProcessingTemplate
{
    // Template method: sealed to prevent restructuring
    public sealed void Process(Order order)
    {
        // Invariant step #1
        if (!Validate(order))
            throw new InvalidOperationException("Validation failed.");

        // Variant step #2 – implemented by subclass
        var variantResult = DoVariantStep(order);

        // Invariant step #3
        FinalizeProcessing(order, variantResult);
    }

    // Invariant helper (concrete in base)
    private bool Validate(Order order) => order != null && order.Id != Guid.Empty;

    // Invariant helper (concrete in base)
    private void FinalizeProcessing(Order order, object result)
    {
        Console.WriteLine($"[Base] Finalizing with result: {result}");
    }

    // Primitive operations: subclasses must implement
    protected abstract object DoVariantStep(Order order); // variant
    // If there were more primitives, they'd be declared similarly:
    // protected abstract decimal CalculateDiscount(Order order);
}

public class ConcreteProcessor : ProcessingTemplate
{
    // Overrides ONLY the middle primitive; the rest of the skeleton runs unchanged
    protected override object DoVariantStep(Order order)
    {
        return $"Processed {order.Id} with variant logic";
    }
}
```

**How it works:** The base class calls `DoVariantStep()` at the designated point, but since `Process()` is `sealed`, no subclass can reorder or skip the invariant steps #1 and #3. Only the middle step is customizable.

---

### 7. How would you add logging to the template method execution flow without modifying the base class?
**Answer:** There are three production‑grade approaches:

1. **Decorator Pattern:** Wrap the concrete processor in a decorator that implements the same interface/abstract class and adds before/after logging around the call to `base.ProcessOrder()`. The decorator doesn't touch the template skeleton.

2. **Hook Methods with Default Empty Implementation:** Add a `protected virtual void OnStepX()` call inside the template, with a default `void OnStepX() { }`. Subclasses that need logging can override just that hook. The base class remains unchanged for subclasses that don't.

3. **Aspect/Interception (PostSharp, Castle DynamicProxy, or .NET 8 Middleware):** Intercept the method call at the IL level or via pipeline middleware, inject logging around the template execution without touching the domain code.

**Preferred in enterprise .NET:** The decorator approach keeps things DI‑friendly, testable, and respects single responsibility. Example:

```csharp
public class LoggingOrderProcessorDecorator : OrderProcessingTemplate
{
    private readonly ILogger<LoggingOrderProcessorDecorator> _log;
    private readonly OrderProcessingTemplate _decorated;

    public LoggingOrderProcessorDecorator(OrderProcessingTemplate decorated, ILogger<LoggingOrderProcessorDecorator> log)
    {
        _decorated = decorated;
        _log = log;
    }

    public sealed override void Process(Order order)
    {
        _log.LogInformation("Starting process for order {Id}", order.Id);
        _decorated.Process(order);
        _log.LogInformation("Completed process for order {Id}", order.Id);
    }

    // Primitives are delegated – the decorator doesn't change behavior
    protected override object DoVariantStep(Order order) => _decorated.DoVariantStep(order);
    // ... other primitives delegated similarly
}
```

---

### 8. Write a unit test that verifies the template method executes primitives in the correct order.
**Answer:** Since the template method itself is `sealed` and calls primitives, testing the *order* is typically done via an integration‑style test that instantiates a concrete subclass and verifies side effects, or via a test spy that records method call order on a mock base class. Here's a conceptual xUnit + Moq example using a spy base:

```csharp
public class TemplateOrderTests
{
    [Fact]
    public void Process_PrimitivesCalledInCorrectOrder()
    {
        // Arrange – create a concrete subclass that records calls
        var spy = new OrderProcessingSpy();
        var order = new Order { Id = Guid.NewGuid() };

        // Act
        spy.Process(order);

        // Assert – verify the sequence of primitive calls
        spy.VerifyCallOrder(
            "Validate",        // invariant, concrete in base
            "DoVariantStep", // primitive, overridden
            "FinalizeProcessing" // invariant, concrete in base
        );
    }
}

// Spy that records which methods were called and in what order
public class OrderProcessingSpy : OrderProcessingTemplate
{
    private readonly List<string> _called = new();

    protected override object DoVariantStep(Order order)
    {
        _called.Add("DoVariantStep");
        return base.DoVariantStep(order);
    }
    // Validate and FinalizeProcessing are concrete in the base, so we just track that they ran
    // by not overriding them; the base implementation runs automatically.

    public void VerifyCallOrder(params string[] expected)
    {
        // In a real test, you'd compare _called.SequenceEqual(expected) or use a custom comparer.
        // For brevity, just assert the count and order matches.
        Assert.Equal(expected.Length, _called.Count);
        for (int i = 0; i < expected.Length; i++)
            Assert.Equal(expected[i], _called[i]);
    }
}
```

**Alternative:** Use Moq to mock the primitives on a concrete class, call `Process()`, and assert that the mock verification context shows the primitives were invoked in the expected sequence (Moq supports `ReceivedInOrder`).

---

### 9. What are the risks of making all template method steps primitives (i.e., no invariant code in the base class)?
**Answer:** If every step is `abstract` and the base class contains **no invariant code**, the pattern effectively degenerates to a standard interface/contract with multiple implementations. The core benefits vanish:

- **Loss of code reuse:** There's no shared skeleton to maintain; every subclass reimplements the entire flow.
- **No structure enforcement:** The compiler can't guarantee that steps execute in a specific order; it's up to the developer to get it right in each subclass.
- **Fragility:** Adding a new step (e.g., audit, logging) requires modifying every subclass, defeating the purpose of the pattern.
- **Better alternative:** If the entire algorithm varies, **Strategy** is more appropriate. Template Method is designed specifically for "invariant skeleton + variant steps." If there's no invariant code, you're paying the inheritance overhead for no structural benefit.

**Rule of thumb:** At least one step in the template should be concrete (invariant) to justify the pattern's existence.

---

### 10. How can you prevent a subclass from calling `base.ProcessOrder()` in the wrong order or skipping steps?
**Answer:** The idiomatic approach in C# is to **declare the template method `sealed`**, as discussed in Q3. This prevents any subclass from overriding the entire method. Subclasses can only override the `protected abstract` (or `virtual` with default) primitive operations.

Additional safeguards (optional, rarely needed in practice):
- **Documentation + Code Review:** Enforce that only primitive methods are overridden; the template method call site should always go through `base.ProcessOrder()`.
- **Roslyn Analyzers:** Custom rules can warn or error if a subclass overrides a method named `ProcessOrder` or any method that should remain as the template.
- **Internal tracking (advanced):** The base class could maintain a private `HashSet<string>` of executed step names and throw if the sequence is violated, but this adds complexity and is usually overkill. The `sealed` keyword + clear documentation is the GoF‑recommended solution.

**Bottom line:** `sealed` on the template method + "only override primitives" in the class contract gives you compile‑time enforcement that the skeleton cannot be broken.

---

### 11. You have an order processing system where retail orders need fraud checks, wholesale orders need credit checks, and export orders need customs validation. All three must: validate → check → reserve → charge → emit event. Which pattern do you use, and how do you structure the classes?
**Answer:** **Template Method** is the right choice.

**Structure:**
- **Abstract base:** `OrderProcessingTemplate` with a `public sealed void ProcessOrder(Order order)` method.
- **The skeleton** (invariant) runs: `Validate()`, then calls abstract `PerformCheck()`, then `ReserveInventory()`, `ChargePayment()`, `EmitIntegrationEvent()`, `Audit()`.
- **The variant primitive:** `PerformCheck(Order order)` is `protected abstract`. Each subclass implements its own check:
  - `RetailOrderProcessor.PerformCheck()` → fraud check via 3rd‑party API.
  - `WholesaleOrderProcessor.PerformCheck()` → credit check via bureau service.
  - `ExportOrderProcessor.PerformCheck()` → customs validation.
- **Invariant concrete steps:** `Validate()`, `ReserveInventory()`, `ChargePayment()` (if same logic), `EmitIntegrationEvent()`, `Audit()` can be concrete in the base, or also abstract if they vary (but keep them concrete if they're truly shared to maximize reuse).

**Why not Strategy?** Strategy would swap the entire `validate → check → reserve → charge → emit` pipeline, risking non‑compliant step omission or reordering. The template method guarantees the compliance‑critical sequence.

**Why not Chain of Responsibility?** CR gives you a pipeline of handlers, but there's no compile‑time guarantee that every order goes through all steps in the right order, especially as new handlers are added.

---

### 12. In a microservices architecture, you need to process orders in Service A, but Service B has a completely different pipeline with no shared steps. Should you still use Template Method? Why or why not?
**Answer:** **No.** The Template Method pattern **requires a shared algorithm skeleton** across multiple variants. If Service A and Service B have entirely different steps with no common sequence, applying Template Method would either:
- Force a forced‑fit base class with a skeleton that doesn't match either service (violating LSP and making the code unnatural), or
- Result in an anemic base class with mostly abstract methods (defeating the pattern's purpose).

**What to use instead:**
- **Service A:** If it has internal variants (e.g., retail vs wholesale within the same service), use Template Method internally.
- **Service A vs Service B:** Use **Strategy** or plain **polymorphism** with a common interface like `IOrderProcessor`, each implemented per service. DI resolves the correct processor per service. If there's any shared logic (e.g., logging, error handling), consider a **pipeline** or **middleware** composition pattern, but not a GoF Template Method.

**Rule of thumb:** Template Method shines when *multiple* classes/share a common algorithm structure. If the structures are unrelated, prefer composition, Strategy, or separate interfaces.

---

### 13. You are refactoring a codebase where each order processor duplicates a 15‑step initialization/shutdown sequence. How do you apply the Template Method to reduce duplication?
**Answer:** Follow a structured refactoring path:

1. **Analyze the 15 steps:** Identify which steps are **invariant** (same across all 12 classes) vs. **variant** (different per class). Group them into: concrete steps in the base, abstract primitives, and hook methods.

2. **Create the abstract base:** `public abstract class OrderProcessingTemplate` with a `public sealed void ProcessOrder(Order order)` template method.

3. **Move the invariant sequence into the template:** The template method calls the 15 steps in order, using a mix of `private/protected concrete` methods for invariant steps, and `protected abstract` for the variant ones.

4. **Migrate the 12 existing classes:** Make each inherit from the new template. Replace the duplicated 15‑step inline code with a single call to `base.ProcessOrder(order)` (or the template method invoked via the base class reference).

5. **Update DI container:** Register the new abstract type and map each concrete subclass. If the old classes are heavily used, use the **Strangler Fig pattern** – new code goes through the template, old classes are deprecated over time.

6. **Run full test suite:** Ensure behavior is identical; the template method's `sealed` nature prevents accidental sequence breaks.

**If inheritance isn't possible** (e.g., the 12 classes already inherit from different bases), consider a **composition/decorator** approach: create a `OrderProcessorExecutor` that takes a list of `Action<Order>` steps, but note that you lose the compile‑time sequence guarantees that Template Method provides.

---

### 14. Design a `PaymentProcessingTemplate` that handles: authorize → capture → settle → notify. The authorize and notify steps vary by payment method, but capture and settle are always the same. Sketch the class diagram and template method.
**Answer (class diagram in text):**

```
+---------------------+          +---------------------+
| PaymentProcessing   |          | CreditCardPayment   |
| Template (abstract) |          +---------------------+
| - ProcessPayment()  |                  ^   public override|
|   : void            |                  |   Authorize()      |
| - Authorize()       |                  |   Notify()         |
|   : abstract        +------------------+----------------+
| - Capture()         |                  | Authorize logic  |
|   : concrete        +------------------+ (gateway call) |
| - Settle()          |                  ^   Notify logic   |
|   : concrete        |                  | (email/sms)      |
| - Notify()          +------------------+----------------+
|   : abstract        :                      :
+---------------------+          +---------------------+
          ^                                 ^
          |                                 |
          +---------------------+-----------+
                              |
                      +---------------------+
                      | ACHPayment          |
                      +---------------------+
                      | - Authorize()       |
                      |   : bank verification|
                      | - Notify()          |
                      |   : email receipt   |
                      +---------------------+
                              ^
                              |
                      +---------------------+
                      | CryptoPayment       |
                      +---------------------+
                      | - Authorize()       |
                      |   : blockchain check|
                      | - Notify()          |
                      |   : wallet message  |
                      +---------------------+
```

**Template method sketch (C#):**

```csharp
public abstract class PaymentProcessingTemplate
{
    // Template method: sealed → cannot restructure the skeleton
    public sealed void ProcessPayment(PaymentRequest req)
    {
        // 1. Invoke variant step
        var authResult = Authorize(req);

        // 2. Invariant step – always run
        var captureResult = Capture(req.Amount);

        // 3. Invariant step – always run
        var settleResult = Settle(req.TransactionId);

        // 4. Invoke variant step
        Notify(req.Customer, settleResult);
    }

    // Variant primitives
    protected abstract PaymentAuthResult Authorize(PaymentRequest req);
    protected abstract void Notify(PaymentCustomer customer, SettlementResult settle);

    // Invariant primitives (concrete in base)
    protected PaymentAuthResult AuthorizeFallback(PaymentRequest req) { /* common logic */ return null; }
    protected PaymentAuthResult Authorize(PaymentRequest req) => AuthorizeFallback(req); // default, overridden by subclasses
    protected bool Capture(decimal amount) { /* same for all */ return true; }
    protected bool Settle(string txId) { /* same for all */ return true; }
}
```

**Subclass example:**

```csharp
public class CreditCardPayment : PaymentProcessingTemplate
{
    protected override PaymentAuthResult Authorize(PaymentRequest req)
    {
        // Call Stripe/Adyen gateway
        return new PaymentAuthResult { Authorized = true, AuthId = "stm_123" };
    }

    protected override void Notify(PaymentCustomer customer, SettlementResult settle)
    {
        // Send email receipt
        Console.WriteLine($"Email receipt sent to {customer.Email}");
    }
}
```

**Key takeaway:** The template method guarantees that **authorize → capture → settle → notify** always runs in that order, while `Authorize` and `Notify` are the only things that vary per payment method.

---

### 15. Can the Template Method pattern work with interfaces instead of abstract classes? If so, how?
**Answer:** **Not directly**, because the pattern's core mechanic—**a base class defining a template method that calls primitive operations**—relies on **inheritance** and **method hiding/overriding**. Interfaces (in C# prior to default interface implementations in 8+) cannot contain method bodies, so they can't implement the invariant skeleton.

**Workarounds / Modern Approaches:**
- **C# 8+ Default Interface Methods:** You can provide default implementations for some steps in an interface, but you still can't declare a `sealed` method or enforce a strict calling sequence across implementers. It becomes a "mix‑in" rather than a true Template Method.
- **Strategy + Pipeline:** A context class holds a list of `Action<Order>` delegates (the "template steps") and executes them in order. This mimics the structure without inheritance. The "skeleton" is encoded in the order of delegate invocation, not in a base class.
- **Base Class + Interface:** Keep the template method and invariants in an abstract class, and have the concrete classes also implement an interface for additional capabilities. This is the most common .NET approach.

**Bottom line:** If you need compile‑time enforcement of step order + `sealed` protection, you **must** use an abstract class. If you prioritize flexibility and multiple‑inheritance friendliness, a delegate‑based pipeline is the closest interface‑compatible alternative, but it loses the GoF pattern's structural guarantees.

---

### 16. What if a subclass needs to execute additional steps before or after the template method's skeleton?
**Answer:** This is considered an **anti‑pattern** in the classic GoF Template Method. The official solutions are:

1. **Hook Methods:** Add `protected virtual void BeforeProcess()` and `protected virtual void AfterProcess()` calls inside the template, with default no‑op bodies. Subclasses that need extra steps override only those hooks.

2. **Decorator Pattern:** Wrap the concrete processor in a decorator that adds pre/post behavior around the `ProcessOrder()` call. The decorator doesn't modify the template; it just wraps the invocation.

3. **Re‑evaluate the pattern:** If a subclass *consistently* needs to add steps before/after the core skeleton, the "skeleton" may not be as fixed as assumed. In that case, **Strategy** (where the entire algorithm is provided by the subclass) or a **pipeline** with configurable stages may be more appropriate.

**Best practice in enterprise .NET:** Use hook methods for optional extensions. If a particular subclass truly needs a different sequence, that's a signal to reconsider whether Template Method is the right pattern for that use case.

---

### 17. How does the Template Method pattern interact with .NET's `sealed` keyword and why would you use it?
**Answer:** In C#, you can declare the template method as `public sealed void ProcessOrder(...)`. This:
- **Prevents** subclasses from overriding the method entirely.
- **Allows** subclasses to still override `protected abstract` (or `virtual` with default) primitive operations.
- **Enforces** that the algorithm skeleton (the `sealed` method's body) remains unchanged across all variants.

**Why use it:** 
- **Compliance/audit:** Guarantees that no subclass can skip, reorder, or add steps without a code review and a new build.
- **Framework stability:** In library code (e.g., `Stream`, `FileStream`), sealing the template method prevents downstream users from breaking the base class contract.
- **Documentation/signaling:** It signals to other developers: "This is the fixed skeleton; only plug in the variant parts here."

**Example from .NET:** `System.IO.Stream` has several template‑like methods, but Microsoft seals critical lifecycle methods to prevent corruption of the read/write contract. In your own code, sealing the template method is a best practice whenever the step sequence has business or regulatory implications.

---

### 18. Is it possible for the template method to have different behavior based on some runtime state, while still preserving the skeleton?
**Answer:** **Yes, but with caution.** The template method itself can inspect runtime state (e.g., `if (order.HighValue) ...`) **before** or **after** calling the primitives, but the **structure**—which primitives are called and in what order—must remain constant.

**Example:** 
```csharp
public sealed void ProcessOrder(Order order)
{
    if (order.IsHighValue)
        // optional extra check, but the skeleton still runs
        ExtraHighValueCheck(order);

    // invariant sequence (same for all orders)
    var disc = CalculateDiscount(order);
    Reserved = ReserveInventory(order);
    Paid = ChargePayment(order, disc);
    EmitEvent(order);
    Audit(order);

    if (order.IsHighValue)
        SendSMSNotification(order);
}
```

**Risks:** 
- If the runtime state causes **different primitives** to be called, or **different sequences**, you've effectively created multiple skeletons, violating the pattern's intent.
- If the "different behavior" is substantial, **Strategy** is more appropriate.

**Guideline:** Use runtime state for *conditional* execution of optional hooks or extra checks that don't alter the core sequence. If the core sequence itself changes, refactor to Strategy or a pipeline with `UseWhen`/branching.

---

### 19. What are the testing challenges when using Template Method, and how do you overcome them?
**Answer:** Challenges and solutions:

| Challenge | Solution |
|-----------|----------|
| **Full flow requires a concrete subclass** | Write integration tests that instantiate each concrete processor (`RetailOrderProcessor`, etc.) and call `ProcessOrder()`. Verify side effects (event emitted, DB updated, price calculated). |
| **Primitives need isolation for unit testing** | Mock the abstract primitives using Moq/FluentAssertions. Test each primitive in isolation, then compose them via the template in integration tests. |
| **Verifying correct order of execution** | Use a test spy (as in Q8) that records the order of primitive calls. Or use Moq's `ReceivedInOrder` to assert `mock.Primitive1(); mock.Primitive2();` etc. after calling `template.Process()`. |
| **Template method is `sealed` → can't easily test base behavior separately** | Don't test the base's `sealed` method directly; test the *effect* of the template by testing subclasses. The `sealed` keyword is a design guarantee, not a testing barrier. |
| **Hook methods with default behavior** | Ensure defaults are no‑op or have sensible defaults; test that when a subclass doesn't override a hook, the default executes correctly (often just a `Console.WriteLine` or empty DB call in tests). |

**Pattern:** Unit test the primitives in isolation; integration/test the template flow end‑to‑end; use spies/mocks to verify order; keep the template method `sealed` and document that only primitives may be overridden.

---

### 20. In a legacy codebase, you find duplicated order processing code across 12 classes. You want to apply Template Method, but the classes have different base classes and no common interface. What's your refactoring strategy?
**Answer:** A pragmatic, incremental refactoring plan:

1. **Duplicate code analysis:** Identify the exact 15‑step (or whatever count) sequence that's duplicated. Separate it into "common steps" vs. "unique steps."

2. **Create a new abstract base:** `public abstract class OrderProcessingTemplate` with the template method and the common skeleton. Declare the variant steps as `protected abstract`.

3. **Adapter layer (if inheritance isn't possible):** If the 12 classes already inherit from unrelated bases, don't force inheritance. Instead, create a **static helper** or **extension method** that encapsulates the common sequence, and have each class call it. This loses the `sealed`/template guarantee but reduces duplication.

4. **Gradual migration (Strangler Fig):** 
   - New code goes through the new `OrderProcessingTemplate`.
   - The 12 legacy classes are slowly rewritten to inherit from the new base.
   - DI container is updated to map the old types to the new template‑based implementations.
   - Old classes are deprecated over 2‑3 sprints.

5. **If the classes are too divergent:** Evaluate whether **Strategy** with a common `IOrderProcessor` interface is a better fit. Template Method shines when there's a *shared skeleton*; if the 12 classes have fundamentally different flows, Strategy avoids forcing a mismatched base class.

6. **Update tests and CI:** Ensure all 12 paths still pass. Add a regression test that verifies the template skeleton runs in the correct order for a "smoke" concrete subclass.

7. **Document the pattern intent:** Add a class‑level comment or design doc explaining that the template method is sealed, only primitives may be overridden, and why this change was made (compliance, maintainability).

**Bottom line:** Refactoring to Template Method is highly beneficial when there's a genuine common skeleton. If the 12 classes are too dissimilar, don't force it—opt for Strategy or a shared pipeline utility, and revisit the pattern decision after a spike/prototype phase.

---

### Final Check
All 20 questions have been answered with technical depth, C#/.NET context, enterprise‑relevant examples, and architectural judgment. The answers follow the established teaching style: practical, principle‑first, and ready for interview or code‑review discussion.