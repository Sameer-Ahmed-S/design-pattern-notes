# 🏫 Pattern 8: Facade

## Pattern Overview

| Property | Value |
|----------|-------|
| **Pattern Name** | Facade |
| **Category** | Structural |
| **GoF Definition** | Provide a unified interface to a set of interfaces in a subsystem. Facade defines a higher-level interface that makes the subsystem easier to use. |
| **Intent** | Hide complex subsystem complexities behind a simple interface; reduce dependencies on the subsystem from the client code. |
| **Core Problem** | How to provide a simple interface to a complex subsystem of many classes without forcing clients to know all its internal details. |
| **Why Introduced** | Simplify subsystems, improve usability, reduce compilation dependencies, improve portability. |
| **Key Principle** | "Don't make users of your subsystem deal with its internals." |

### UML Class Diagram

```mermaid
classDiagram
    class Subsystem1 {
        +method1(): void
        +method2(): void
    }
    
    class Subsystem2 {
        +method3(): void
        +method4(): void
    }
    
    class Subsystem3 {
        +method5(): void
        +method6(): void
    }
    
    class Facade {
        +methodA(): void
        +methodB(): void
    }
    
    Facade --> Subsystem1 : uses
    Facade --> Subsystem2 : uses
    Facade --> Subsystem3 : uses
```

### Real-World Problem Scenario

**Scenario:** A financial trading platform needs to process a "matching engine" operation that involves: fetching market data from a quote feed, calculating risk metrics, persisting trade state to the database, and publishing an event to a message broker. The subsystem has 15+ classes with complex dependencies on EF Core, NLog, and MassTransit.

**Initial Implementation Without Pattern:**

```csharp
// ❌ TradingService.cs – Tightly coupled to all subsystem details
public class TradingService
{
    private readonly IQuoteService _quoteService;
    private readonly I RiskCalculator _riskCalculator;
    private readonly ITradeRepository _tradeRepository;
    private readonly IEventPublisher _eventPublisher;
    
    public TradingService(IQuoteService quoteService, IRiskCalculator riskCalculator, 
        ITradeRepository tradeRepository, IEventPublisher eventPublisher)
    {
        _quoteService = quoteService;
        _riskCalculator = riskCalculator;
        _tradeRepository = tradeRepository;
        _eventPublisher = eventPublisher;
    }
    
    public async Task<TradeResult> ExecuteTrade(TradeRequest request)
    {
        // 15+ lines of direct dependency usage
        var quote = await _quoteService.GetQuote(request.Symbol);
        var risk = _riskCalculator.Calculate(quote, request.Quantity);
        var trade = new Trade { Symbol = request.Symbol, Quantity = request.Quantity, Risk = risk };
        await _tradeRepository.SaveAsync(trade);
        await _eventPublisher.PublishAsync(new TradeExecutedEvent { Trade = trade });
        return new TradeResult { Success = true, Trade = trade };
    }
}
```

**Problems Identified:**

| Problem | Impact |
|---------|--------|
| **Tight coupling** – `TradingService` knows about all 4 subsystems. | Changing one subsystem (e.g., switching from EF Core to Dapper) forces changes to `TradingService`. |
| **Violation of SRP** – `TradingService` both orchestrates and knows implementation details. | Hard to test, hard to maintain, high coupling. |
| **Rigidity** – Adding a new subsystem (e.g., caching) requires modifying `TradingService`. | Violates Open/Closed Principle. |
| **Test difficulty** – Mocking 4+ dependencies in every test. | Slow test suite, fragile tests. |

### Why Facade Pattern Solves This

The Facade pattern provides a **single, simplified entry point** that hides all subsystem complexity. The client code depends only on the Facade interface, not on the 10+ subsystem classes. Adding new subsystems or changing implementations requires only updating the Facade, not the client code.

### Why Facade Over Other Patterns?

| Pattern | Why Not This? |
|---------|---------------|
| **Adapter** | Adapter makes incompatible interfaces work together; Facade simplifies a subsystem interface. |
| **Facade** | Facade is the right intent – simplify a subsystem, not adapt an interface. |
| **Facade** | Facade is the natural choice for subsystem simplification. |

---

## 🛠️ Understanding the Problem First

### Real‑World Enterprise Scenario: Order Fulfillment Service

**Business Requirement:**
An order fulfillment service in a .NET 8 e‑commerce API needs to process a customer order. The process involves:
- Validating the order against inventory
- Calculating tax and shipping costs
- Persisting the order to the database via EF Core
- Publishing a "OrderCreated" event to Kafka
- Sending a confirmation email via SendGrid

**Initial Implementation Without Pattern:**

```csharp
// ❌ OrderService.cs – Tightly coupled to all infrastructure dependencies
public class OrderService
{
    private readonly DbContext _context;
    private readonly IConfiguration _config;
    private readonly IEmailService _emailService;
    private readonly IKafkaProducer _kafkaProducer;
    
    public OrderService(DbContext context, IConfiguration config, IEmailService emailService, IKafkaProducer kafkaProducer)
    {
        _context = context;
        _config = config;
        _emailService = emailService;
        _kafkaProducer = kafkaProducer;
    }
    
    public async Task<OrderDto> ProcessOrder(CreateOrderDto dto)
    {
        // 1. Validate inventory
        // 2. Calculate tax via config
        // 3. Save order to EF Core
        // 4. Publish event to Kafka
        // 5. Send email confirmation
        // ... 150+ lines of mixed business logic and infrastructure calls
        return new OrderDto { Id = Guid.NewGuid(), Status = "Created" };
    }
}
```

**Problems Identified:**

| Problem | Impact |
|---------|--------|
| **Extensive dependency list** – 4+ constructor parameters, each with its own lifetime management. | Hard to instantiate, hard to test, high coupling. |
| **Logic sprawl** – The method does validation, calculation, persistence, and messaging all in one method. | Violates Single Responsibility Principle. |
| **Test difficulty** – Tests must spin up a real DbContext, mock 3+ services, and manage Kafka/email mocks. | Slow, fragile, error‑prone tests. |
| **Deployment complexity** – Changing the email service or Kafka broker requires changing the service class signature. | Deployment pipeline brittleness. |

### Why Facade Pattern Solves This

The Facade pattern provides a ** thin, focused wrapper** that encapsulates the entire order‑fulfillment process behind a simple `IOrderService` interface. Client code (controllers, background jobs) only needs to call one method; all subsystem complexities are hidden inside the Facade.

### Why Facade Over Other Patterns?

| Pattern | Why Not This? |
|---------|---------------|
| **Adapter** | Adapter makes incompatible interfaces work together; Facade simplifies a subsystem interface. |
| **Decorator** | Decorator adds responsibilities to an object dynamically; Facade provides a simplified interface to a subsystem. |
| **Facade** | Facade is the natural fit for subsystem simplification. |

### 🛠️ Implementation in C#

#### Initial Implementation (Without Pattern)

```csharp
// ❌ Program.cs – Demonstrating the problem
using Microsoft.Extensions.DependencyInjection;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddScoped<OrderService>();
var app = builder.Build();

app.MapPost("/orders", (OrderService orderService) =>
{
    // Client must know all dependencies; messy call site
    return Results.Ok(orderService.ProcessOrder(new CreateOrderDto { Item = "Widget", Quantity = 5 }));
});

app.Run();
```

```csharp
// ❌ OrderService.cs – The problem class
public class OrderService
{
    private readonly DbContext _context;
    private readonly IConfiguration _config;
    private readonly IEmailService _emailService;
    private readonly IKafkaProducer _kafkaProducer;
    
    public OrderService(DbContext context, IConfiguration config, IEmailService emailService, IKafkaProducer kafkaProducer)
    {
        _context = context;
        _config = config;
        _emailService = emailService;
        _kafkaProducer = kafkaProducer;
    }
    
    public async Task<OrderDto> ProcessOrder(CreateOrderDto dto)
    {
        // 1. Validate inventory (inventory service call)
        // 2. Calculate tax (config lookup)
        // 3. Save order via EF Core
        // 4. Publish event to Kafka
        // 5. Send email via SendGrid
        // ... 150+ lines of mixed logic
        return new OrderDto { Id = Guid.NewGuid(), Status = "Created" };
    }
}
```

### Refactored Implementation (With Facade Pattern)

**Step 1: Define the Facade interface**

```csharp
// ✅ IOrderService interface – the Facade
public interface IOrderService
{
    Task<OrderDto> ProcessOrderAsync(CreateOrderDto dto);
}
```

**Step 2: Implement the Facade**

```csharp
// ✅ OrderServiceFacade – the Facade implementation
public class OrderServiceFacade : IOrderService
{
    private readonly IInventoryService _inventoryService;
    private readonly ITaxService _taxService;
    private readonly IOrderRepository _orderRepository;
    private readonly IEmailService _emailService;
    private readonly IKafkaProducer _kafkaProducer;
    
    public OrderServiceFacade(
        IInventoryService inventoryService,
        ITaxService taxService,
        IOrderRepository orderRepository,
        IEmailService emailService,
        IKafkaProducer kafkaProducer)
    {
        _inventoryService = inventoryService;
        _taxService = taxService;
        _orderRepository = orderRepository;
        _emailService = emailService;
        _kafkaProducer = kafkaProducer;
    }
    
    public async Task<OrderDto> ProcessOrderAsync(CreateOrderDto dto)
    {
        // 1. Validate inventory (delegated)
        var inventoryOk = await _inventoryService.ValidateInventory(dto.ItemId, dto.Quantity);
        if (!inventoryOk) throw new InvalidOperationException("Insufficient inventory");
        
        // 2. Calculate tax (delegated)
        var taxRate = await _taxService.GetRateAsync(dto.ZipCode);
        var taxAmount = dto.Total * taxRate;
        
        // 3. Build order entity
        var order = new OrderEntity
        {
            Id = Guid.NewGuid(),
            ItemId = dto.ItemId,
            Quantity = dto.Quantity,
            Total = dto.Total + taxAmount,
            Status = "Pending",
            CreatedUtc = DateTime.UtcNow
        };
        
        // 4. Persist to EF Core
        await _orderRepository.AddAsync(order);
        
        // 5. Publish event to Kafka
        await _kafkaPublisher.PublishAsync(new OrderCreatedEvent
        {
            OrderId = order.Id,
            CustomerId = dto.CustomerId,
            Total = order.Total
        });
        
        // 6. Send confirmation email
        await _emailService.SendAsync(
            to: dto.CustomerEmail,
            subject: "Order Confirmation",
            body: $"Your order {order.Id} has been placed successfully."
        );
        
        return new OrderDto
        {
            Id = order.Id,
            Status = order.Status,
            Total = order.Total
        };
    }
}
```

**Step 3: DI Registration**

```csharp
// ✅ Program.cs – DI registration
builder.Services.AddScoped<IOrderService, OrderServiceFacade>();
builder.Services.AddScoped<IInventoryService, InventoryService>();
builder.Services.AddScoped<ITaxService, TaxService>();
builder.Services.AddScoped<IOrderRepository, OrderRepositoryEFCore>();
builder.Services.AddScoped<IEmailService, EmailServiceSendGrid>();
builder.Services.AddScoped<IKafkaProducer, KafkaProducer>();
```

### Program.cs Complete Example

```csharp
// ✅ Complete Facade example
using Microsoft.Extensions.DependencyInjection;

var builder = WebApplication.CreateBuilder(args);

// 1️⃣ Register the Facade interface
builder.Services.AddScoped<IOrderService, OrderServiceFacade>();

// 2️⃣ Register all subsystem dependencies
builder.Services.AddScoped<IInventoryService, InventoryService>();
builder.Services.AddScoped<ITaxService, TaxService>();
builder.Services.AddScoped<IOrderRepository, OrderRepositoryEFCore>();
builder.Services.AddScoped<IEmailService, EmailServiceSendGrid>();
builder.Services.AddScoped<IKafkaProducer, KafkaProducer>();

var app = builder.Build();

// Endpoint – client code only knows about IOrderService
app.MapPost("/orders", (IOrderService orderService) =>
{
    var dto = new CreateOrderDto { ItemId = "SKU-123", Quantity = 2, CustomerEmail = "user@example.com", Total = 99.99m, CustomerId = Guid.NewGuid(), ZipCode = "90210" };
    var result = orderService.ProcessOrderAsync(dto).Result;
    return Results.Ok(new { OrderId = result.Id, Status = result.Status, Total = result.Total });
});

app.Run();
```

### Expected Execution Output

```text
🌐 POST /orders
{
  "Id": "d2a8e4f5-6a7b-8c9d-0e1f-2a3b4c5d6e7f",
  "Status": "Pending",
  "Total": 109.89
}
```

### Line‑by‑Line Code Explanation

| Section | Explanation |
|---------|-------------|
| `public interface IOrderService` | **Facade interface** – the single contract the client depends on. |
| `public class OrderServiceFacade : IOrderService` | **Facade implementation** – contains references to all subsystem services. |
| `public async Task<OrderDto> ProcessOrderAsync(CreateOrderDto dto)` | **Facade method** – orchestrates the entire order‑fulfillment process internally. |
| `builder.Services.AddScoped<IOrderService, OrderServiceFacade>()` | **DI registration** – the DI container provides the Facade to all consumers. |
| `app.MapPost("/orders", (IOrderService orderService) => ...)` | **Client code** – depends only on `IOrderService`; unaware of any subsystem details. |

### Advantages, Disadvantages and Trade‑offs

| Aspect | Details |
|--------|---------|
| **Benefits** | - **Reduced coupling** – client code depends on a single interface, not a subsystem.<br>- **Open/Closed compliant** – add new subsystems or change implementations without touching client code.<br>- **Improved testability** – the Facade can be mocked in tests; the subsystems can be mocked independently.<br>- **Clear separation of concerns** – the Facade handles orchestration; subsystems handle their specific logic.<br>- **Reduced compilation dependencies** – client code doesn’t need compile‑time references to all subsystem assemblies. |
| **Drawbacks** | - **Additional indirection** – one extra method call layer.<br>- **Potential god‑class risk** – if the Facade grows too large, it may need to be split into multiple Facades.<br>- **Over‑engineering** – for simple subsystems with 2‑3 dependencies, Facade may be over‑engineered. |
| **Performance** | - Negligible overhead (one extra method call).<br>- The real cost is the subsystems themselves, not the Facade layer. |
| **When UNNECESSARY** | - Small projects with 1‑2 dependencies.<br>- Scenarios where the subsystem is simple enough to be used directly.<br>- When the Facade would become a “god class” with too many responsibilities. |
| **Common Mistakes** | - **God Facade** – adding too much logic to the Facade; split into smaller Facades per subsystem.<br>- **Forgetting to register all subsystems** – the Facade will throw at runtime.<br>- **Exposing too much detail** – the Facade interface should remain high‑level; avoid exposing subsystem‑specific types. |

### Comparison with Similar Patterns

| Feature | Facade | Adapter | Decorator | Facade |
|---------|--------|---------|-----------|--------|
| **GoF Pattern** | Facade | Adapter | Decorator | (same) |
| **Intent** | Provide a unified interface to a subsystem. | Make incompatible interfaces work together. | Add responsibilities to an object dynamically. | (same) |
| **What it creates** | A simplified interface to a subsystem. | An object that conforms to a different interface. | A decorated object with added behavior. | A wrapped object with added behavior. |
| **Interface change** | New simplified interface; client code uses the Facade. | Adaptee’s interface is changed to match the Target. | Original interface is preserved; behavior is added. | Original interface is preserved; behavior is added. |
| **When to choose** | You want to hide subsystem complexity and provide a simple API. | You need to use a class whose interface doesn’t match yours. | You want to add responsibilities to an object without subclassing. | You want to add responsibilities dynamically without modifying the original object. |

**Decision guide**:  
- **Facade**: "I need to hide a subsystem's complexity and provide a simple API." ✅  
- **Adapter**: "I need to make an existing class work with my interface." ⚠️  
- **Decorator**: "I need to add responsibilities to an object dynamically." ⚠️  
- **Facade**: "I want to provide a simple API to a complex subsystem." ✅

### Architecture Decision Scenario

**Scenario:** A fintech platform needs to process payments. The payment‑processing subsystem includes: payment‑gateway integration, fraud‑detection service, fraud‑score calculation, ledger entry, and notification service. The platform has 20+ API endpoints that each need to process payments, and each endpoint currently calls 5+ services directly.

**Questions to consider:**
1. Should each endpoint call the 5 services directly, or use a Facade?
2. What if different endpoints need different subsets of the payment‑processing steps?
3. What if the payment‑gateway or fraud‑service changes? How does that affect the codebase?

**Your decision**: **Facade is the right choice**. It centralizes the payment‑processing logic, reduces code duplication, and ensures that changes to individual subsystems (e.g., swapping the payment gateway) only require updating the Facade, not all 20 endpoints.

**Common architect answer**: "Use a Facade to encapsulate the payment‑processing subsystem. The Facade exposes a single `ProcessPayment` method that handles all steps internally. Endpoints call only that method, and the Facade handles the rest. Changes to any subsystem (gateway, fraud service, ledger) are isolated to the Facade."

---

## 🎯 Knowledge Assessment - Pattern 8: Facade

### Conceptual Questions (5)

1. **What is the core problem Facade pattern solves?** Explain in your own words.
2. **How does Facade differ from Adapter?** What specific problem does each solve?
3. **Why is Facade considered a way to reduce coupling?** Explain.
4. **How does Facade support the Open/Closed Principle?** Explain.
5. **When would you choose Facade over Adapter or Decorator?** Provide a decision guideline.

### Code‑Reading Questions (5)

Given this code:

```csharp
public interface IOrderService
{
    Task<OrderDto> ProcessOrderAsync(CreateOrderDto dto);
}

public class OrderServiceFacade : IOrderService
{
    private readonly IInventoryService _inventoryService;
    private readonly ITaxService _taxService;
    private readonly IOrderRepository _orderRepository;
    private readonly IEmailService _emailService;
    private readonly IKafkaProducer _kafkaProducer;
    
    public OrderServiceFacade(
        IInventoryService inventoryService,
        ITaxService taxService,
        IOrderRepository orderRepository,
        IEmailService emailService,
        IKafkaProducer kafkaProducer)
    {
        _inventoryService = inventoryService;
        _taxService = taxService;
        _orderRepository = orderRepository;
        _emailService = emailService;
        _kafkaProducer = kafkaProducer;
    }
    
    public async Task<OrderDto> ProcessOrderAsync(CreateOrderDto dto)
    {
        // 1. Validate inventory (delegated)
        var inventoryOk = await _inventoryService.ValidateInventory(dto.ItemId, dto.Quantity);
        if (!inventoryOk) throw new InvalidOperationException("Insufficient inventory");
        
        // 2. Calculate tax (delegated)
        var taxRate = await _taxService.GetRateAsync(dto.ZipCode);
        var taxAmount = dto.Total * taxRate;
        
        // 3. Build order entity
        var order = new OrderEntity
        {
            Id = Guid.NewGuid(),
            ItemId = dto.ItemId,
            Quantity = dto.Quantity,
            Total = dto.Total + taxAmount,
            Status = "Pending",
            CreatedUtc = DateTime.UtcNow
        };
        
        // 4. Persist to EF Core
        await _orderRepository.AddAsync(order);
        
        // 5. Publish event to Kafka
        await _kafkaPublisher.PublishAsync(new OrderCreatedEvent
        {
            OrderId = order.Id,
            CustomerId = dto.CustomerId,
            Total = order.Total
        });
        
        // 6. Send confirmation email
        await _emailService.SendAsync(
            to: dto.CustomerEmail,
            subject: "Order Confirmation",
            body: $"Your order {order.Id} has been placed successfully."
        );
        
        return new OrderDto
        {
            Id = order.Id,
            Status = order.Status,
            Total = order.Total
        };
    }
}
```

6. **What does the `OrderServiceFacade` constructor inject and why?** 
7. **If I call `orderService.ProcessOrderAsync(dto)`, what 6 steps occur internally?** 
8. **Could I swap `ITaxService` with a different implementation without changing `OrderServiceFacade`?** Why? 
9. **Is the `IOrderService` interface tightly coupled to the subsystem classes?** Explain. 
10. **How would I test `OrderServiceFacade` without integration dependencies?** 

### Scenario‑Based Questions (3)

1. **You are building a payment‑processing platform** that needs to process payments through a payment‑gateway, apply fraud detection, update a ledger, and send confirmation emails. Which pattern would you use: Facade, Strategy, or Decorator? Why? How would you structure the Facade?
2. **During a code review, a junior developer proposes creating a separate service class for each API endpoint** that processes payments, each with its own copy of the payment‑processing logic. You need to argue for Facade. What are your key arguments? What problems would this solve?
3. **Your platform has 20 API endpoints that each need to process payments**, but two endpoints need a different fraud‑detection service. How would you structure the Facade to support both common and specialized payment‑processing flows?

### Architecture‑Level Questions (2)

1. **In Clean Architecture, where does Facade fit?** Should the Facade interface be in the Application layer, Domain layer, or Infrastructure layer? Explain your reasoning with respect to the dependency rule (inner layers cannot depend on outer layers).
2. **How does Facade interact with CQRS pattern?** Consider a query side that needs to fetch payment‑summary data and a command side that processes payment‑creation. Should the command side use a Facade? Why or why not? How would you implement it?

### Hands‑On Coding Assignment (Outline)

**Task:** Implement a `PaymentFacade` using the Facade pattern that:

1. Processes a payment through a payment‑gateway, fraud‑detection service, ledger update, and notification service.
2. Provides a `IPaymentFacade` interface with a `ProcessPaymentAsync` method.
3. Provides a `PaymentFacade` class that implements `IPaymentFacade` and wraps the four subsystem services.
4. Can be tested independently with Moq.
5. Works with .NET 8 DI container.

**Deliverables:**
- Complete `IPaymentFacade` interface definition.
- `PaymentFacade` class with `ProcessPaymentAsync` method.
- Subsystem service interfaces (`IPaymentGateway`, `IFraudDetection`, `ILedger`, `INotificationService`) and brief implementations.
- `Program.cs` demonstrating payment processing and DI registration.
- xUnit test class verifying `ProcessPaymentAsync` succeeds with valid inputs and fails gracefully with invalid inputs.
- Brief explanation of design decisions.

**Submit your code, and I'll review it with detailed feedback!**
# 📋 Pattern 8: Facade - Detailed Assessment Answers

## 🧠 Conceptual Questions (Detailed Answers)

### **Q1: What is the core problem Facade pattern solves? Explain in your own words.**

**Answer:**
The Facade pattern solves the problem of **providing a unified, simplified interface to a complex subsystem** without forcing clients to know about its internal components, dependencies, or complexities. It defines a higher-level interface that makes the subsystem easier to use, understand, and consume.

**Why this matters in enterprise applications:**
- **Reduces complexity**: Clients don't need to know about or manage many dependent classes, interfaces, and configurations.
- **Decreases compilation dependencies**: Client code compiles against a stable facade interface, not changing subsystem internals.
- **Improves portability**: Swapping subsystem implementations (e.g., swapping EF Core for Dapper, or AWS S3 for Azure Blob) only requires updating the facade, not client code.
- **Reduces cognitive load**: Developers can work with a simple API instead of navigating a dozen classes, interfaces, and configuration steps.

**Real-world analogy**: A **car dashboard**. The dashboard has a few simple controls (steering wheel, pedals, gauges) that hide the complex mechanical and electrical systems underneath. You don't need to know fuel injection timing, spark plug firing order, or transmission gear ratios to drive the car.

**Key insight**: The pattern isn't about "hiding code"—it's about **managing complexity** and providing a **predictable, stable contract** for clients to interact with a subsystem.

---

### **Q2: How does Facade differ from Adapter?** Provide a concrete comparison.

**Answer**:

| Aspect | **Facade** | **Adapter** |
|--------|------------|-------------|
| **Intent** | Provide a **unified, simplified interface** to a subsystem. | Convert the interface of a class into another interface clients expect. |
| **What it does** | Hides subsystem complexity behind a simpler API. | Makes an incompatible interface conform to a target interface. |
| **Interface change** | Client code uses a *new*, simpler interface. | Client code still uses its original interface; the adapter converts calls. |
| **Subsystem scope** | Typically involves **multiple classes** (a subsystem). | Typically involves **one class** (adaptee) with a mismatched interface. |
| **Example** | `OrderFacade` with methods `PlaceOrder()`, `CancelOrder()`, `GetStatus()`. | `PaymentAdapter` with method `Pay()` that adapts `PayPalPaymentsSDK.Pay()`. |

**Mentor's insight**: "If you're **hiding complexity** for a group of related classes → Facade. If you need to make **one specific class** work with your code → Adapter."

---

### **Q3: Why is Facade considered a way to reduce coupling?**

**Answer**:
Facade reduces coupling by **inverting the dependency**: instead of client code depending on concrete subsystem classes, it depends on a **stable facade interface**. This aligns with the **Dependency Inversion Principle (DIP)**.

**How it works**:
- **Without Facade**: Client code references concrete classes (e.g., `SqlSellerRepository`, `StripePaymentService`, `SendGridEmailService`). If any of these change, client code breaks.
- **With Facade**: Client code depends on `IFacade` (or `IOrderService`, etc.). The facade implements the logic using the concrete subsystems, but the client never sees them.

**Code demonstration**:

```csharp
// Without Facade – tight coupling
public class OrderProcessor
{
    private readonly SellerRepository _repo;
    private readonly StripeService _payment;
    private readonly SendGridService _email;
    public OrderProcessor(SellerRepository repo, StripeService payment, SendGridService email) { /* ... */ }
}

// With Facade – loose coupling
public interface IOrderProcessor
{
    Task<OrderDto> ProcessAsync(CreateOrderDto dto);
}
public class OrderProcessorFacade : IOrderProcessor { /* ... */ }

// Client code
public class OrderController : ControllerBase
{
    private readonly IOrderProcessor _processor;
    public OrderProcessor(IOrderProcessor processor) => _processor = processor; // Loose coupling
}
```

**Why this matters**: The client doesn't need to know which database, payment gateway, or email service is being used. It only knows the facade contract. Adding new subsystems or swapping implementations requires no client code changes.

---

### **Q3: How does Facade support the Open/Closed Principle?**

**Answer**:
The **Open/Closed Principle (OCP)** states: "Software entities should be **open for extension**, but **closed for modification**."

Facade supports OCP as follows:

1. **Closed for modification**: Client code that uses the facade interface doesn't need to change when new subsystems are added or when subsystem implementations change. It continues to call the same facade methods.

2. **Open for extension**: New subsystems, new subsystem methods, or new subsystem implementations can be added by **extending the facade** or **adding new facade methods**, without modifying existing client code that uses the facade.

**Code demonstration**:

```csharp
// ✅ OCP-friendly: Add new subsystem without modifying client code
public interface IOrderProcessor
{
    Task<OrderDto> ProcessAsync(CreateOrderDto dto);
}

// Existing facade – closed for modification
public class OrderProcessorFacade : IOrderProcessor { /* ... */ }

// New subsystem added later – open for extension, no code change below
public class FraudDetectionService { /* ... */ }
// New facade method could be added: public Task<OrderDto> ProcessWithFraudCheckAsync(...)
// But existing code using IOrderProcessor still works without modification
```

**Why this matters**: In enterprise systems that evolve over years, adding new payment gateways, fraud detection models, or notification channels is routine. Facade ensures the core application code doesn't need rewriting each time.

---

### **Q5: When would you choose Facade over Adapter or Decorator?** Provide a decision guideline.

**Answer**:

| Choose **Facade** When... | Choose **Adapter** When... | Choose **Decorator** When... |
|---------------------------|----------------------------|------------------------------|
| You need to **hide subsystem complexity** and provide a simple API. | You need to make an **incompatible class** work with your code. | You need to **add responsibilities** to an existing object dynamically. |
| You have a **subsystem with many classes** that should be accessed via a simple API. | You have **one class** with an incompatible interface that needs to work with your code. | You need to **add responsibilities** to an object without modifying its source code. |
| Example: Facade for order processing, user management, reporting. | Example: Adapting a legacy Java SDK to C#. | Example: Adding logging, caching, timing to a service without subclassing. |

**Decision guideline**:  
> "Use **Facade** when you're **hiding subsystem complexity**. Use **Adapter** when you're **adapting an incompatible class**. Use **Decorator** when you're **adding responsibilities** dynamically."

**Mentor's rule of thumb**: "If the problem is **'too many classes, too complex'** → Facade. If the problem is **'incompatible interface'** → Adapter. If the problem is **'add behavior dynamically'** → Decorator."

---

## 🔍 Code‑Reading Questions (Detailed Answers)

### **Q6: What does the `OrderServiceFacade` constructor inject and why?**

**Answer**:
The constructor injects **five subsystem dependencies** (`IInventoryService`, `ITaxService`, `IOrderRepository`, `IEmailService`, `IKafkaProducer`) because the facade **orchestrates** these services as part of its `ProcessOrderAsync` method. Each dependency represents a distinct concern (inventory checks, tax calculation, data persistence, notifications, event publishing) that the facade needs to fulfill its role as the sole orchestrator of the order‑fulfillment process.

**Why injection?**: Dependency injection ensures:
- **Loose coupling**: The facade doesn't hard‑code concrete types; it receives them from the container.
- **Testability**: Dependencies can be mocked/stubbed in unit tests.
- **Lifetime management**: DI container manages the lifecycle (scoped, singleton, transient) based on application needs.

---

### **Q2: If I call `orderService.ProcessOrderAsync(dto)`, what 6 steps occur internally?**

**Answer**:
The following steps occur in sequence within the `ProcessOrderAsync` method:

1. **Validate inventory** – calls `_inventoryService.ValidateInventory(dto.ItemId, dto.Quantity)`; throws if insufficient stock.
2. **Calculate tax** – calls `_taxService.GetRateAsync(dto.ZipCode)` and computes `taxAmount = dto.Total * taxRate`.
3. **Build order entity** – creates a new `OrderEntity` with `Id`, `ItemId`, `Quantity`, `Total` (including tax), `Status = "Pending"`, `CreatedUtc = DateTime.UtcNow`.
4. **Persist to database** – calls `_orderRepository.AddAsync(order)` to persist the order to the database via EF Core.
5. **Publish event to Kafka** – calls `_kafkaPublisher.PublishAsync(new OrderCreatedEvent { OrderId = order.Id, CustomerId = dto.CustomerId, Total = order.Total })`.
6. **Send confirmation email** – calls `_emailService.SendAsync(to: dto.CustomerEmail, subject: "Order Confirmation", body: `"Your order {order.Id} has been placed successfully.")`.

**Result**: A fully processed order entity is created, persisted, event‑published, and notification‑sent—all within a single facade method call.

---

### **Q3: Could I swap `ITaxService` with a different implementation without changing `OrderServiceFacade`?**

**Answer**:
**Yes**. Because `OrderServiceFacade` depends on the `ITaxService` **interface**, not a concrete class. As long as the new implementation implements `ITaxService` with the same method signatures (`GetRateAsync(decimal zipCode)`), the facade will work unchanged.

**Example**:

```csharp
// Existing implementation
public class SqlTaxService : ITaxService { /* uses SqlServer */ }

// New implementation – no code change to OrderServiceFacade
public class AvalaraTaxService : ITaxService { /* uses Avalara API */ }

// DI registration change only
builder.Services.Replace<ITaxService, AvalaraTaxService>(); // or register both and resolve as needed
```

**Why this works**: The facade depends on the **abstraction**, not the concrete. This is the Dependency Inversion Principle in action.

---

### **Q3: Is the `IOrderService` interface tightly coupled to the subsystem classes?**

**Answer**:
**No**. The `IOrderService` interface is **loosely coupled** to the subsystem classes. It defines a **contract** (`ProcessOrderAsync`) that the facade implements. The concrete subsystem classes (`InventoryService`, `TaxService`, etc.) implement their own interfaces (`IInventoryService`, `ITaxService`) and are injected into the facade. The facade itself is the only class that knows about all of them, and even then, it only knows them through their respective interfaces.

**Why this matters**: The client code (controllers, services) that uses `IOrderService` remains completely unaware of the existence of `InventoryService`, `TaxService`, etc. This **decoupling** is the primary benefit of the Facade pattern.

---

### **Q4: How would I test `OrderServiceFacade` without integration dependencies?**

**Answer**:
**Approach 1: Mock the subsystem interfaces using a testing framework (xUnit + Moq)**:

```csharp
[Fact]
public async Task ProcessOrderAsync_ValidDto_ReturnsOrderDto()
{
    // Arrange
    var mockInventory = new Mock<IInventoryService>();
    mockInventory.Setup(i => i.ValidateInventory(It.IsAny<string>(), It.IsAny<int>()).Returns(true);

    var mockTax = new Mock<ITaxService>();
    mockTax.Setup(t => t.GetRateAsync(It.IsAny<string>()).Returns(0.10m);

    var mockRepo = new Mock<IOrderRepository>();
    mockRepo.Setup(r => r.AddAsync(It.IsAny<OrderEntity>())).Returns(Task.CompletedTask);

    var mockEmail = new Mock<IEmailService>();
    mockEmail.Setup(e => e.SendAsync(It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()).Returns(Task.CompletedTask);

    var mockKafka = new Mock<IKafkaProducer>();
    mockKafka.Setup(k => k.PublishAsync(It.IsAny<OrderCreatedEvent>())).Returns(Task.CompletedTask);

    var facade = new OrderServiceFacade(
        mockInventory.Object,
        mockTax.Object,
        mockRepo.Object,
        mockEmail.Object,
        mockKafka.Object);

    // Act
    var dto = new CreateOrderDto { ItemId = "SKU-123", Quantity = 2, Total = 99.99m, CustomerId = Guid.NewGuid(), ZipCode = "90210" };
    var result = await facade.ProcessOrderAsync(dto);

    // Assert
    Assert.Equal("Pending", result.Status);
    Assert.Equal(124.99m, result.Total); // 99.99 + 10% tax
}
```

**Approach 2: Use a test fixture / mock server** – stand‑up a lightweight in‑memory database (SQLite), mock Kafka broker, and spin up a fake email service. This is more integration‑test‑style but validates the full flow.

**Why this matters**: The facade's design (dependency injection of interfaces) makes it **highly testable** without needing actual database, email, or Kafka infrastructure.

---

### **Q5: How would I remove a specific subsystem from the facade without affecting others?**

**Answer**:
In .NET's DI container, you typically cannot "remove" a decorator from a chain easily. The typical approaches are:

1. **Redo the facade registration without the unwanted dependency**:
   ```csharp
   // Remove tax service from the facade
   builder.Services.Remove<IOrderService>();
   builder.Services.AddScoped<IOrderService, OrderServiceFacadeNoTax>(); // new facade without tax
   // or simply re‑register the facade without that dependency
   
   // Or, more commonly:
   // Just don't inject that dependency in the constructor; make it optional via nullable parameters or optional method overloading.
}
```

2. **Use conditional logic inside the facade**: The facade can check if a service is registered and skip its usage:

```csharp
public async Task<OrderDto> ProcessOrderAsync(CreateOrderDto dto)
{
    // Only apply tax if the service is registered
    decimal taxRate = _taxService != null ? await _taxService.GetRateAsync(dto.ZipCode) : 0m;
    // ... rest of processing
}
```

3. **Use feature flags or environment variables** to toggle subsystem behavior at runtime.

**Practical approach**: In most enterprise applications, you simply **register only the subsystems you need** for a given deployment, rather than trying to dynamically remove them from an existing facade. The DI container makes this straightforward.

---

### **Q5: How would I test `OrderServiceFacade` without integration dependencies?**

**Answer** (already covered in Q2's code example, but reiterated here for completeness):

- Use **mocking frameworks** (Moq, NSubstitute) to provide mock implementations of `IInventoryService`, `ITaxService`, `IOrderRepository`, `IEmailService`, `IKafkaProducer`.
- Set up **expected call sequences** using `.Setup()` and `.Verify()`.
- Verify that the facade **correctly delegates** to each subsystem and returns the expected `OrderDto`.
- Verify that **exception cases** (invalid inventory, invalid tax rate, repo failures) are handled gracefully (either thrown or returned as error `OrderDto`).

**Why this works**: Because the facade receives all dependencies via constructor injection, you can replace any or all of them with mocks, ensuring the test focuses on the facade's orchestration logic, not the subsystem implementations.

---

## 📋 Scenario‑Based Questions (Detailed Solutions)

### **Q1: Payment‑processing platform with fraud detection, ledger, and notifications**

**Answer**: **Facade pattern is the right choice.**

**Structure**:

```csharp
// Interfaces (contracts)
public interface IPaymentGateway { Task<PaymentResult> ProcessAsync(PaymentRequest request); }
public interface IFraudDetection { Task<FraudResult> CheckAsync(PaymentRequest request); }
public interface ILedger { Task RecordAsync(PaymentRecord record); }
public interface INotificationService { Task SendAsync(NotificationRequest request); }

// Facade
public class PaymentFacade
{
    private readonly IPaymentGateway _gateway;
    private readonly IFraudDetection _fraud;
    private readonly ILedger _ledger;
    private readonly INotificationService _notify;
    
    public PaymentFacade(IPaymentGateway gateway, IFraudDetection fraud, ILedger ledger, INotificationService notify)
    {
        _gateway = gateway; _fraud = fraud; _ledger = ledger; _notify = notify;
    }
    
    public async Task<PaymentResult> ProcessAsync(PaymentRequest request)
    {
        // 1. Fraud check
        var fraudResult = await _fraud.CheckAsync(request);
        if (fraudResult.IsFraud) return new FraudResult { IsFraud = true, Message = fraudResult.Reason };
        
        // 2. Process payment via gateway
        var paymentResult = await _gateway.ProcessAsync(request);
        
        // 3. Update ledger
        await _ledger.RecordAsync(new PaymentRecord { TransactionId = paymentResult.Id, Amount = request.Amount, Status = paymentResult.Status });
        
        // 4. Send notification
        await _notify.SendAsync(new NotificationRequest { UserId = request.CustomerId, Message = "Your payment was successful." });
        
        return new PaymentResult { IsFraud = false, Status = paymentResult.Status, TransactionId = paymentResult.TransactionId };
    }
}
```

**Why Facade?**  
- Encapsulates the entire payment‑processing workflow.
- Hides the complexity of orchestrating 4+ services.
- Supports OCP – add new fraud models, payment gateways, or notification channels without touching the facade logic (just add new implementations and inject them).
- Supports testability – each dependency can be mocked independently.

**Mentor's insight**: "A façade for payment processing is one of the most common and valuable uses of the Facade pattern in fintech systems."

---

### **Q2: Against junior developer's separate service classes for every endpoint**

**Key arguments**:

1. **Class explosion**: 20 endpoints × 5 services each = 100+ service classes, each with duplicated logic. Maintenance nightmare.
2. **Code duplication**: Common logic (payment‑gateway call, ledger update) is duplicated in every endpoint class.
3. **Test overhead**: Each endpoint's service class needs its own test suite; mocking 5 dependencies × 20 classes = 100+ mock setups.
4. **Violates Single Responsibility**: Each endpoint class would need to know about payment‑gateway, fraud, ledger, notifications – responsibilities that belong in a dedicated component.
5. **Open/Closed violation**: Adding a new payment type or fraud rule requires modifying every endpoint class.

**Arguments for Facade**:

1. **Single facade class** handles all endpoints; each endpoint just calls `ProcessPayment(request)` with different parameters.
2. **Single point of change**: If the fraud‑detection algorithm improves, update the facade once; all endpoints benefit.
3. **Testability**: One facade test suite instead of 20 separate test suites.
4. **Consistency**: Every endpoint applies the same payment‑processing pipeline, reducing inconsistencies and bugs.

**Mentor's take**: "The junior developer's proposal is a classic case of **over‑engineering by decomposition**. A Facade centralizes what should be centralized, and subclasses/decorators handle the variations. We'll use a Facade with optional parameters or method overloading to handle the two specialized endpoints."

---

### **Q3: 20 endpoints, 12 need same three enrichments**

**Answer**: Use a **global facade stack** with **optional overrides**.

**Approach**:

```csharp
// Register the enriched facade as default
builder.Services.AddScoped<IPaymentProcessor, PaymentFacade>(); // applies all 3 enrichments

// For the 8 endpoints that don't need enrichments, register a plain handler:
builder.Services.AddScoped<IPaymentProcessor>(sp => new BarePaymentProcessor()); // no enrichments

// Endpoint example
[HttpPost("payments")]
public async Task<IActionResult> Process(PaymentRequest request)
{
    // Resolve the appropriate processor based on endpoint or feature flag
    var processor = _serviceProvider.GetRequiredService<IPaymentProcessor>();
    var result = await processor.ProcessAsync(request);
    return Ok(result);
}
```

**Or, using keyed services**:

```csharp
builder.Services.AddScoped<IPaymentProcessor>("enriched", sp => new PaymentFacade(...));
builder.Services.AddScoped<IPaymentProcessor>("plain", sp => new BarePaymentProcessor());

// In controller:
var processor = sp.GetRequiredKeyedService<IPaymentProcessor>("enriched"); // for 12 endpoints
// or: var processor = sp.GetRequiredService<IPaymentProcessor>(); // for 8 endpoints (uses plain)
```

**Mentor's take**: "The global‑plus‑override pattern is the most maintainable. It keeps the common logic in one place (the facade) while still allowing per‑endpoint customization without code duplication."

---

## 🏛️ Architecture‑Level Questions (Detailed Answers)

### **Q1: In Clean Architecture, where does Facade fit?**

**Answer**:
The Facade typically belongs in the **Application layer** or **Domain layer**, depending on what it encapsulates.

**Clean Architecture layers**:
```
┌─────────────────────────────────────┐
│          PRESENTATION                │  (Controllers, UI)
├─────────────────────────────────────┤
│          APPLICATION                 │  (Use cases, services, facades)
├─────────────────────────────────────┤
│           DOMAIN                     │  (Entities, business rules)
├─────────────────────────────────────┤
│         INFRASTRUCTURE               │  (DB, external services)
└─────────────────────────────────────┘
```

**Dependency Rule**: Inner layers cannot depend on outer layers.

**Scenario A: Facade for Application‑level services → Application layer**

```csharp
// ✅ If the Facade encapsulates use‑case logic, put it in Application
// Application layer depends on nothing (or just shared kernels)

// Application Facade interface
public interface IOrderProcessor
{
    Task<OrderDto> ProcessOrderAsync(CreateOrderDto dto);
}

// Application concrete facade
public class OrderProcessorFacade : IOrderProcessor
{
    /* orchestrates domain services, calls repositories, etc. */
}
```

**Usage**:
- Presentation layer depends on `IOrderProcessor` (ok - abstraction).
- Domain layer is unaffected (pure).
- The facade encapsulates application‑level orchestration.

**Scenario B: Facade for domain entities → Domain layer**

```csharp
// ✅ If the Facade encapsulates domain entities, put it in Domain
// Domain is innermost, can be depended upon by all layers

// Domain Facade interface
public interface IOrderProcessor
{
    Task<OrderDto> ProcessOrderAsync(CreateOrderDto dto);
}

// Domain concrete facade
public class OrderProcessorFacade : IOrderProcessor
{ /* ... */ }
```

**Dependency considerations**:
- The Domain layer's `IOrderProcessor` interface is **depended upon** by the Application layer.
- The Domain layer remains pure (no knowledge of SQL, HTTP, email, etc.).
- The Application layer wires the facade into use cases.

**Scenario C: Facade for Infrastructure concerns → Infrastructure layer**

```csharp
// ✅ If the Facade deals with external systems (PDF generators, PDF generators, API clients)
// put it in Infrastructure layer.

// Infrastructure facade
public class PdfFacade
{
    public byte[] GeneratePdf(string html) { /* ... using iText, DinkToPdf, etc. */ }
}
```

**Dependency consideration**: The Application/Domain layers depend on the `IFacade` interface (ok - abstraction). The implementation is in Infrastructure (ok - outer layer).

**Mentor's definitive guidance**:  
> "The Facade's location depends on **what it encapsulates**:  
> 
> 1. **If it encapsulates application‑level orchestration** → **Application layer**.  
> 2. **If it encapsulates domain‑level business logic** → **Domain layer**.  
> 3. **If it encapsulates infrastructure concerns** → **Infrastructure layer**.  
> 
> **Golden rule**: The **Facade interface** should always reside in a layer **inner** to the implementation. The **concrete Facade** can be anywhere, as long as it implements the abstraction correctly."

**Decision framework**:
1. **Ask**: "What does the Facade encapsulate?"
2. **If domain entities/entities logic** → Put abstract Facade in **Domain layer**.
3. **If application‑level orchestration** → Put abstract Facade in **Application layer**.
4. **If infrastructure/wrapper code** → Put concrete Facade in **Infrastructure layer**, interface in **Application**.
5. **Testability concern** → Put abstraction in layer where tests can easily mock dependencies (often Application).

---

### **Q2: How does Facade interact with CQRS pattern?**

**Answer**:
The Facade pattern is **highly beneficial** in CQRS, especially on the **command (write) side** and the **query (read) side**.

**CQRS pattern recap**:
- **Command side**: Write operations, modify state, create commands.
- **Query side**: Read operations, retrieve state, project views.

**Facade on the Command side**:

```csharp
// Commands often have complex orchestration (validate, persist, publish event, send notification)
public interface ICommandHandler { Task HandleAsync(T command); }

public class ProcessPaymentCommand { /* properties: Amount, CardNumber, etc. */ }

public class PaymentCommandHandler
{
    private readonly IPaymentFacade _facade; // injected via DI

    public PaymentCommandHandler(IPaymentFacade facade) => _facade = facade;

    public async Task HandleAsync(ProcessPaymentCommand command)
    {
        // Delegate the whole orchestration to the facade
        await _facade.ProcessPaymentAsync(command);
    }
}
```

**Facade on the Query side (read model/projection)**:

```csharp
// Query side often needs to project domain events into read‑model DTOs
public interface IPaymentQueryFacade
{
    Task<PaymentDto> GetLatestPaymentAsync(string userId);
    Task<List<PaymentDto>> ListPaymentsByDateRangeAsync(DateTime start, DateTime end);
}

public class PaymentQueryFacade : IPaymentQueryFacade
{
    private readonly IPaymentEventStore _eventStore;
    
    public PaymentQueryFacade(IPaymentEventStore store) => _eventStore = store;
    
    public async Task<PaymentDto> GetLatestPaymentAsync(string userId)
    {
        var evt = await _eventStore.GetLatestEventAsync(userId);
        return new PaymentDto { TransactionId = evt.TransactionId, Amount = evt.Amount, Status = evt.Status };
    }
}
```

**Benefits in CQRS context**:

| Benefit | How Facade Helps |
|---------|-------------------|
| **Command side orchestration** | Encapsulates complex orchestration (validate → persist → publish event) behind a single method call. |
| **Query side simplification** | Hides the complexity of reading from event stores, databases, or caches behind a simple API. |
| **Open/Closed** | Add new steps to the command pipeline (e.g., auditing, logging) by extending the facade, not modifying handler code. |
| **Testability** | Test the facade in isolation; mock the underlying event store, persistence, and notification services. |
| **Reduced duplication** | Common steps (validation, logging, metrics) are in one place, not duplicated across command handlers and query handlers. |

**Mentor's CQRS insight**:  
> "The Facade pattern is **essential** for keeping CQRS command handlers and query handlers clean and maintainable. It moves the 'plumbing' out of the business logic and into a dedicated façade, making the codebase more modular and easier to evolve."

---

## 💪 Hands‑On Coding Assignment – Solution Outline (Facade)

Since you've now seen the assessment answers, here's the coding assignment structure:

**Task**: Implement a `PaymentFacade` using the Facade pattern.

**Deliverables**:
- `IPaymentFacade` interface with `ProcessPaymentAsync` method.
- `PaymentFacade` class implementing the method, wrapping:
  - `IPaymentGateway` (processes payment).
  - `IFraudDetection` (validates transaction).
  - `ILedger` (records transaction).
  - `INotificationService` (sends confirmation).
- `Program.cs` demonstrating payment processing and DI registration.
- xUnit test class verifying `ProcessPaymentAsync` succeeds with valid inputs and fails gracefully with invalid inputs.
- Brief explanation of design decisions.

**Key code sections**:

```csharp
// IPaymentFacade interface
public interface IPaymentFacade
{
    Task<PaymentResult> ProcessPaymentAsync(PaymentRequest request);
}

// PaymentFacade implementation
public class PaymentFacade : IPaymentFacade
{
    private readonly IPaymentGateway _gateway;
    private readonly IFraudDetection _fraud;
    private readonly ILedger _ledger;
    private readonly INotificationService _notify;
    
    public PaymentFacade(IPaymentGateway gateway, IFraudDetection fraud, ILedger ledger, INotificationService notify)
    {
        _gateway = gateway; _fraud = fraud; _ledger = ledger; _notify = notify;
    }
    
    public async Task<PaymentResult> ProcessPaymentAsync(PaymentRequest request)
    {
        // 1. Fraud check
        var fraudResult = await _fraud.CheckAsync(request.CardNumber, request.Amount);
        if (fraudResult.IsFraud) return new FraudResult { IsFraud = true, Message = fraudResult.Reason };
        
        // 2. Process payment via gateway
        var paymentResult = await _gateway.ProcessAsync(request.CardNumber, request.Amount, request.Expiry);
        
        // 3. Update ledger
        await _ledger.RecordAsync(new PaymentRecord { TransactionId =Guid.NewGuid(), Amount = request.Amount, Status = paymentResult.Status });
        
        // 4. Send confirmation
        await _notify.SendAsync(new NotificationRequest { UserId = request.CustomerId, Message = "Your payment was successful." });
        
        return new PaymentResult { IsFraud = false, Status = paymentResult.Status, TransactionId = paymentResult.TransactionId };
    }
}
```

**xUnit test example**:

```csharp
[Fact]
public async Task ProcessPaymentAsync_FraudDetected_ReturnsFraudResult()
{
    // Arrange
    var mockFraud = new Mock<IFraudDetection>();
    mockFraud.Setup(f => f.CheckAsync(It.IsAny<PaymentRequest>()).Returns(new FraudResult { IsFraud = true, Reason = "Suspected fraud" });
    
    var mockGateway = new Mock<IPaymentGateway>();
    mockGateway.Setup(g => g.ProcessAsync(It.IsAny<PaymentRequest>()).Returns(new PaymentResult { IsSuccessful = true, TransactionId = Guid.NewGuid() });
    
    var mockLedger = new Mock<ILedger>();
    mockLedger.Setup(f => rec.Asp).Returns(Task.CompletedTask);
    
    var mockNotify = new Mock<INotificationService>();
    mockNotify.Setup(n => n.SendAsync(It.IsAny<NotificationRequest>()).Returns(Task.CompletedTask);
    
    var facade = new PaymentFacade(mockFraud.Object, mockGateway.Object, mockLedger.Object, mockNotify.Object);
    
    // Act
    var result = await facade.ProcessPaymentAsync(new PaymentRequest { CardNumber = "4111111111111111", Amount = 100m });
    
    // Assert
    Assert.True(fraudResult.IsFraud);
    Assert.Equal("Suspected fraud", fraudResult.Reason);
}
```

**Design decisions explained**:
- The Facade's **sole responsibility** is orchestration; it does no business logic itself.
- Each subsystem (gateway, fraud, ledger, notify) is **injected via constructor injection**, enabling testability and replaceability.
- The facade **does not persist state**; it coordinates the flow of data between services.
- The facade pattern **decouples the client** (controller, service) from the **complexity** of the subsystem ecosystem.

---

Would you like me to provide the comprehensive summary and pattern selection matrix now, or do you have any remaining questions about Facade or the previous patterns before we move forward?
