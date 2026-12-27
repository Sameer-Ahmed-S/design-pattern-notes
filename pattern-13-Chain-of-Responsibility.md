# 🧑‍🏫 **Pattern 2: Chain of Responsibility**  
*Behavioral Pattern*  

We now shift from Structural to Behavioral patterns. **Chain of Responsibility** is the first in the Behavioral category. As always, we follow the exact teaching structure you requested. Attempt the assessment and architecture scenario at the end; I'll evaluate your responses before we proceed.

---
## 📖 Pattern Overview
| Attribute | Details |
|-----------|---------|
| **Pattern Name** | Chain of Responsibility |
| **Category** | Behavioral |
| **GoF Definition** | "Avoid coupling the sender of a request to its receiver by giving more than one object a chance to handle the request. Chain the receiving objects and pass the request along the chain until an object handles it." |
| **Intent (Plain English)** | Pass a request up a chain of handlers. Each handler either processes the request or forwards it to the next handler. No single object needs to know the full chain or the request's ultimate destination. |
| **Core Problem** | A system has many potential handlers for a request, but the set of handlers, or the order in which they should run, changes frequently. Scattering `if/else` or `switch` logic across the codebase leads to fragile, hard‑to‑extend code. |
| **Why Introduced** | Early object‑oriented applications often used monolithic handler methods or giant `switch` statements to route requests. This violated **Open/Closed** (every new handler required modifying the same conditional) and **Single Responsibility** (one class tried to do too many things). |
| **Principle** | Decouple request senders from receivers by linking receivers into a chain. Each handler decides: “Do I handle this? If not, pass it on.” The chain can be built dynamically at runtime. |

---
## 🛠️ Understand the Problem
### Real‑World Business Scenario
**Enterprise Order Fulfillment Workflow**: An e‑commerce order must pass through several validation and processing steps: `FraudCheck`, `InventoryReservation`, `PricingEngine`, `InvoiceGeneration`, and `ShippingNotification`. Each step is a separate concern. If a fraud check fails, the order should stop; if inventory is insufficient, we skip pricing; otherwise we continue. Without a pattern, this becomes a spaghetti of `if` statements in a service method, making it impossible to add, remove, or reorder steps without code changes and redeployment.

### Initial Implementation (Without Pattern)
```csharp
// ❌ Monolithic handler with giant conditional
public class OrderProcessor
{
    public async Task ProcessAsync(Order order)
    {
        // ❌ Every new step requires modifying this method
        if (await FraudCheckAsync(order))
        {
            Console.WriteLine("✅ Fraud check passed");
            if (await InventoryReservationAsync(order))
            {
                Console.WriteLine("✅ Inventory reserved");
                if (await PricingEngineAsync(order))
                {
                    Console.WriteLine("✅ Pricing calculated");
                    if (await InvoiceGenerationAsync(order))
                    {
                        Console.WriteLine("✅ Invoice generated");
                        await ShippingNotificationAsync(order);
                    }
                }
            }
        }
    }
    // ... each private method does one thing, but the orchestration is rigid
}
```
### Limitations & Code Smells
| Issue | Impact |
|-------|--------|
| **Rigid conditional logic** | Adding/removing a step requires touching the same method; violates Open/Closed. |
| **Tight coupling** | `OrderProcessor` knows about every concrete handler; hard to test in isolation. |
| **Duplicated flow‑control code** | Each handler may need to decide “continue or stop”; duplicated `if` checks. |
| **Hard to reason about** | The execution path is implicit in the nesting; not obvious from class/method signatures. |
| **Violates SRP** | `OrderProcessor` coordinates flow + business logic; each check should be its own responsibility. |

### Consequences of Not Addressing
- Inflexible workflows that can't adapt to new business rules without redeployment.
- Increased bug surface area as nested conditionals grow.
- Poor testability: need integration tests that run the whole chain.
- Difficult to support dynamic reordering (e.g., different rule sets for B2B vs B2C).

---
### Visual Architecture (Mermaid)
```mermaid
sequenceDiagram
    participant Client
    participant CoR as Chain of Responsibility
    participant FH as FraudCheckHandler
    participant IR as InventoryHandler
    participant PE as PricingHandler
    participant IG as InvoiceHandler
    participant SN as ShippingHandler
    
    Client->>CoR: Submit Order
    CoR->>FH: Forward order
    FH-->>CoR: Handled? (yes/no)
    alt Handled
        CoR->>IR: Forward
    else Not Handled
        CoR-->>Client: Return status
    end
    IR->>PE: Forward
    PE->>IG: Forward
    IG->>SN: Forward
    SN-->>Client: Complete
```
```mermaid
classDiagram
    class IHandler {
        +SetNext(Handler): Handler
        +Handle(Request): bool
    }
    class FraudCheckHandler {
        +Handle(Request): bool
        +SetNext(Handler): Handler
    }
    class InventoryHandler {
        +Handle(Request): bool
        +SetNext(Handler): Handler
    }
    class PricingHandler {
        +Handle(Request): bool
        +SetNext(Handler): Handler
    }
    class InvoiceHandler {
        +Handle(Request): bool
        +SetNext(Handler): Handler
    }
    class ShippingHandler {
        +Handle(Request): bool
        +SetNext(Handler): Handler
    }
    IHandler <|-- FraudCheckHandler
    IHandler <|-- InventoryHandler
    IHandler <|-- PricingHandler
    IHandler <|-- InvoiceHandler
    IHandler <|-- ShippingHandler
    FraudCheckHandler --> InventoryHandler : Sets next
    InventoryHandler --> PricingHandler : Sets next
    PricingHandler --> InvoiceHandler : Sets next
    InvoiceHandler --> ShippingHandler : Sets next
```
*Each handler implements `IHandler`. The `SetNext` method links them into a chain. `Handle` returns `true` if the request was processed (chain ends), `false` if it should continue.*

---
### Implementation in C# (Complete Working Example)
#### 1️⃣ Interface & Base Handler
```csharp
// IOrderHandler.cs
public interface IOrderHandler
{
    IOrderHandler SetNext(IOrderHandler handler);
    bool Handle(Order order);
}
```
#### 2️⃣ Concrete Handlers
```csharp
// FraudCheckHandler.cs
public class FraudCheckHandler : IOrderHandler
{
    private IOrderHandler _next;

    public IOrderHandler SetNext(IOrderHandler handler)
    {
        _next = handler;
        return handler; // enables fluent chaining
    }

    public bool Handle(Order order)
    {
        Console.WriteLine($"🛡️ Running FraudCheck for Order {order.Id}...");
        // Simulate fraud check logic
        bool isFraud = order.Customer?.IsBlacklisted ?? false;

        if (isFraud)
        {
            Console.WriteLine("❌ Fraud detected – stopping chain.");
            return false; // request not handled; chain stops
        }

        Console.WriteLine("✅ Fraud check passed.");
        // Pass to next handler if one exists
        return _next?.Handle(order) ?? true; // if no next, treat as handled
    }
}

// InventoryHandler.cs
public class InventoryHandler : IOrderHandler
{
    private IOrderHandler _next;

    public IOrderHandler SetNext(IOrderHandler handler)
    {
        _next = handler;
        return handler;
    }

    public bool Handle(Order order)
    {
        Console.WriteLine($"📦 Running InventoryCheck for Order {order.Id}...");
        bool hasStock = order.Items.All(i => i.Quantity <= i.Product.StockLevel);

        if (!hasStock)
        {
            Console.WriteLine("⚠️ Insufficient inventory – stopping chain.");
            return false;
        }

        Console.WriteLine("✅ Inventory sufficient.");
        return _next?.Handle(order) ?? true;
    }
}

// PricingHandler.cs
public class PricingHandler : IOrderHandler
{
    private IOrderHandler _next;

    public IOrderHandler SetNext(IOrderHandler handler)
    {
        _next = handler;
        return handler;
    }

    public bool Handle(Order order)
    {
        Console.WriteLine($"💰 Running PricingEngine for Order {order.Id}...");
        // Compute total, apply discounts, etc.
        order.Total = order.Items.Sum(i => i.Product.Price * i.Quantity);
        Console.WriteLine($"💵 Calculated total: {order.Total:C}");

        return _next?.Handle(order) ?? true;
    }
}

// InvoiceHandler.cs
public class InvoiceHandler : IOrderHandler
{
    private IOrderHandler _next;

    public IOrderHandler SetNext(IOrderHandler handler)
    {
        _next = handler;
        return handler;
    }

    public bool Handle(Order order)
    {
        Console.WriteLine($"🧾 Generating Invoice for Order {order.Id}...");
        // EF Core / Dapper would persist invoice
        Console.WriteLine("✅ Invoice generated.");
        return _next?.Handle(order) ?? true;
    }
}

// ShippingHandler.cs
public class ShippingHandler : IOrderHandler
{
    private IOrderHandler _next;

    public IOrderHandler SetNext(IOrderHandler handler)
    {
        _next = handler;
        return handler;
    }

    public bool Handle(Order order)
    {
        Console.WriteLine($"🚚 Scheduling shipment for Order {order.Id}...");
        // Background service or message queue publish
        Console.WriteLine("✅ Shipping notification sent.");
        return true; // last handler, always returns true
    }
}
```
#### 3️⃣ Client Code / Chain Assembly (Program.cs)
```csharp
// Program.cs
var order = new Order
{
    Id = 1001,
    Customer = new Customer { IsBlacklisted = false },
    Items = new List<OrderItem>
    {
        new() { Product = new Product { Price = 25m, StockLevel = 10 }, Quantity = 2 }
    }
};

// Build chain: FraudCheck -> Inventory -> Pricing -> Invoice -> Shipping
var fraud = new FraudCheckHandler();
var inventory = new InventoryHandler();
var pricing = new PricingHandler();
var invoice = new InvoiceHandler();
var shipping = new ShippingHandler();

fraud.SetNext(inventory).SetNext(pricing).SetNext(invoice).SetNext(shipping);

// Execute
Console.WriteLine(">>> Starting order processing chain <<<\n");
var handled = fraud.Handle(order);
Console.WriteLine($"\n>>> Chain stopped – request handled: {handled} <<<");
```
#### Expected Output
```
>>> Starting order processing chain <<<

🛡️ Running FraudCheck for Order 1001...
✅ Fraud check passed.
📦 Running InventoryCheck for Order 1001...
✅ Inventory sufficient.
💰 Running PricingEngine for Order 1001...
💵 Calculated total: $50.00
🧾 Generating Invoice for Order 1001...
✅ Invoice generated.
🚚 Scheduling shipment for Order 1001...
✅ Shipping notification sent.

>>> Chain stopped – request handled: True <<<
```
*If `IsBlacklisted = true`, output stops after "Fraud check passed." → "❌ Fraud detected – stopping chain." and returns `false`.*

---
### Real-World Enterprise Use Cases (3 Scenarios)
| # | Business Requirement | Architectural Challenge | How Chain of Responsibility Solves It | Why Appropriate | Potential Drawbacks |
|---|----------------------|-------------------------|----------------------------------------|-----------------|---------------------|
| 1 | **Modifiable order validation pipeline** in a retail API. | Adding/removing validation steps (tax, age‑verification, fraud) requires code changes. | Each validator implements `IOrderHandler`; chain assembled via DI. New validators added without touching existing code. | Open/Closed Principle: extend behavior by adding handlers, not modifying orchestration. | If chain order is critical, accidental reordering can change business logic. |
| 2 | **Authentication & authorization middleware pipeline** in ASP.NET Core. | Each middleware (auth, rate‑limit, logging) must run in order; some may short‑circuit. | Middleware can be modeled as handlers; `await _next()` mirrors chain continuation. | Fits ASP.NET Core's built-in middleware model; each piece has single responsibility. | Must ensure every handler calls `next()`; forgetting breaks the chain. |
| 3 | **Request logging & metrics collection** across microservices. | Different services need to log start/end time, add custom metrics, but some requests should skip logging. | Handlers for `LogStartHandler`, `MeasureHandler`, `LogEndHandler`; conditional `SetNext` based on feature flags. | Decouples cross‑cutting concerns from business services; easy to enable/disable. | Complexity if too many handlers; need clear documentation of chain order. |
---
### Practical .NET Application
| Integration | How Chain of Responsibility Fits |
|-------------|-----------------------------------|
| **ASP.NET Core Web API** | Middleware pipeline is effectively a chain of responsibility. You can model custom handlers as `IOrderHandler` and inject them into controllers or use the built‑in `Use` pattern. |
| **Dependency Injection** | Register each handler as `Scoped`; assemble chain in `Program.cs` or a dedicated `ServiceRegistration` class using `fraud.SetNext(inventory)...`. |
| **Middleware & Filters** | Action filters or result filters can be viewed as handlers; `next()` is the invocation of the next filter in the pipeline. |
| **EF Core / Dapper** | Handlers may fetch data (e.g., `InventoryCheckHandler` queries DB); ensure each handler manages its own scope or uses a shared `DbContext` via `DbContextScope` pattern. |
| **Background Services** | A queue processor can have handlers for deserialization, validation, business logic, and publishing; each step is a handler in the chain. |
| **Messaging & Event‑Driven** | Azure Service Bus / RabbitMQ message processors: `DeserializeHandler` → `ValidateHandler` → `ProcessHandler` → `AckHandler`. Each step passes the message (or context) to the next. |
---
### SOLID Principles and Design Principles
| Principle | Relationship & Why |
|-----------|---------------------|
| **Single Responsibility** | Each handler owns one concern (fraud check, inventory, pricing). No class tries to do everything. |
| **Open/Closed** | Add new handling steps by creating a new handler class and linking it into the chain; existing handlers stay untouched. |
| **Liskov Substitution** | Any handler can replace another in the chain without breaking the client, as long as it respects the `IOrderHandler` contract (`Handle` returns `bool`). |
| **Dependency Inversion** | High‑level modules (client code) depend on `IOrderHandler` abstraction; low‑level handlers implement it. Inversion enables swapping handlers freely. |
| **Composition over Inheritance** | Handlers are composed via `SetNext` links at runtime, rather than deep inheritance hierarchies trying to model every possible workflow. |
| **Loose Coupling & High Cohesion** | Handlers are loosely coupled (only know about the next handler in the chain). Each has high cohesion regarding its specific responsibility. |
---
### Unit Testing (xUnit + Moq)
```csharp
// OrderHandlerTests.cs
public class OrderHandlerTests
{
    [Fact]
    public void Handle_WhenFraudDetected_ReturnsFalseAndStopsChain()
    {
        // Arrange
        var fraud = new FraudCheckHandler();
        var inventory = new InventoryHandler();
        fraud.SetNext(inventory);

        var order = new Order { Id = 1, Customer = new Customer { IsBlacklisted = true } };

        // Act
        var result = fraud.Handle(order);

        // Assert
        result.Should().BeFalse();
        // Inventory should never have Handle called
        // (Mock verification possible if we mock IOrderHandler, but concrete for simplicity)
    }

    [Fact]
    public void Handle_WhenAllPass_ReturnsTrueAndRunsAll()
    {
        // Arrange
        var fraud = new FraudCheckHandler();
        var inventory = new InventoryHandler();
        var pricing = new PricingHandler();
        var invoice = new InvoiceHandler();
        var shipping = new ShippingHandler();

        fraud.SetNext(inventory).SetNext(pricing).SetNext(invoice).SetNext(shipping);

        var order = new Order
        {
            Id = 1,
            Customer = new Customer { IsBlacklisted = false },
            Items = new List<OrderItem>
            {
                new() { Product = new Product { Price = 10m, StockLevel = 5 }, Quantity = 1 }
            }
        };

        // Act
        var result = fraud.Handle(order);

        // Assert
        result.Should().BeTrue();
    }
}
```
*If you want to verify that `InventoryHandler.Handle` was never called when fraud fails, mock `IOrderHandler` and set up `fraud.SetNext(Mock.Of<IOrderHandler>()); assert `Moq` received calls.*

---
### Advantages, Disadvantages and Trade-offs
| Aspect | Details |
|--------|---------|
| **Benefits** | - Decouples sender from receiver.<br>- Open/Closed friendly: add/remove handlers without modifying core logic.<br>- Runtime flexibility: chain can be built/changed dynamically.<br>- Clear separation of concerns; each handler has one job. |
| **Drawbacks** | - Debugging can be trickier when chain length grows (where did this get handled?).<br>- Requires disciplined handling of the `bool` return: forgetting to pass to `next()` breaks the chain.<br>- Not ideal for linear, fixed‑sequence workflows where a simple sequence method would be clearer. |
| **Performance Implications** | - Negligible overhead of an extra method call and boolean check.<br>- If chain is very long (20+ handlers), consider pipeline caching or compiling the chain into a delegate. |
| **Maintainability Implications** | - Much easier to modify: add a new handler, reposition in chain, or remove entirely.<br>- Risk of “chain drift” if documentation doesn’t capture the intended order. |
| **When Unnecessary** | - Simple linear workflows with fixed order (just use a method sequence).<br>- Where the number of possible handlers is small and static. |
| **Common Implementation Mistakes** | - Forgetting to return `_next?.Handle(order) ?? true` when no next exists (causes NullReference or skipped handling).<br>- Not handling the `false` return in the caller (ignoring “chain stopped” semantics).<br>- Over‑chaining: too many handlers make the flow opaque. |
---
### Pattern Comparison
| Aspect | Chain of Responsibility | Strategy |
|--------|-------------------------|----------|
| **Intent** | Pass a request along a chain of handlers; each may handle or pass it. | Select an algorithm or behavior at runtime; the context uses the selected strategy. |
| **Structure** | Linear chain; each handler knows only its successor. | Class hierarchy (or composition) of interchangeable algorithms; context holds a reference to the current strategy. |
| **When to Choose** | - You have a pipeline of optional checks/validations.<br>- The request may be handled by any handler in the chain, or none.<br>- You want to dynamically reorder or skip steps. | - You need to switch algorithms dynamically (e.g., different sorting, different pricing rules).<br>- The choice of behavior is known at configuration or startup, not per‑request. |
| **Real‑World Decision** | *Scenario*: Order validation where fraud check may stop the pipeline, or inventory check may skip pricing. Choose **Chain of Responsibility**. <br>*Scenario*: Calculating order total using different pricing rules ( seasonal, wholesale, retail). Choose **Strategy**. |
---
### Architecture Decision Scenario *(Attempt before reading answer)*
You’re building a **modular monolith** that processes incoming API requests through a series of middle‑step validators: `AuthorizationValidator`, `RateLimitValidator`, `InputSanitizer`, `BusinessRuleValidator`, and `AuditLogger`. The requirements are:
1. **Authorization must always be first.**<br>
2. **Rate limiting and input sanitization can be reordered** based on feature flags.<br>
3. **If any validator rejects the request, the chain stops** and an appropriate error is returned.<br>
4. **Audit logging always runs last**, even if earlier validators fail (log the rejection attempt).<br>
5. The system should allow **adding new validators** (e.g., `CaptchaValidator`) without modifying existing code.

**Questions to consider:**
- How would you model each validator as a Chain of Responsibility handler?
- How would you enforce that `AuthorizationValidator` is always first, and `AuditLogger` is always last?
- Should the chain be built at application startup (DI) or per‑request? Why?
- What happens to the `bool` return value in the controller/action if a handler returns `false`?
- How would you test that the chain respects the required order and short‑circuit behavior?

*Attempt your answers, then I’ll review and explain.*
---
### Knowledge Assessment
**5 Conceptual Questions**
1. How does Chain of Responsibility differ from a simple `if/else` or `switch` chain in terms of open/closed compliance?
2. What must a handler do with the `bool` return value to properly pass the request to the next handler? What happens if it’s ignored?
3. Explain how you would enforce that one handler always runs first and another always runs last in a Chain of Responsibility.
4. In what scenarios would you prefer Chain of Responsibility over the Strategy pattern?
5. How does the pattern help with the Single Responsibility Principle, and what is the risk of “handler bloat”?

**5 Code‑Reading Questions** (based on the `IOrderHandler` / `FraudCheckHandler` example above)
1. What does `fraud.SetNext(inventory).SetNext(pricing)` return, and how is it used fluently?
2. In `FraudCheckHandler.Handle`, what does `return _next?.Handle(order) ?? true;` accomplish?
3. If `InventoryHandler.Handle` returns `false`, what happens to subsequent handlers in the chain?
4. Which interface must every chain handler implement?
5. In the provided `Program.cs`, how is the chain assembled, and what would happen if you forgot to call `SetNext` on the last handler?

**3 Scenario‑Based Questions**
1. You have a `PaymentProcessingChain` with handlers: `CardValidator`, `FraudCheck`, `InvoiceGenerator`, `ReceiptSender`. During a `CardValidator` failure, the chain stops. Later, product team wants to add a `GiftCardValidator` that should run *before* `FraudCheck` but *after* `CardValidator`. How would you restructure the chain without touching `CardValidator` or `FraudCheck` code?
2. In an ASP.NET Core API, you model auth, rate‑limit, and logging as CoR handlers. The rate‑limit handler needs access to the current `HttpContext`. How would you inject `IHttpContextAccessor` into the handler without violating the pattern’s intent or creating tight coupling?
3. Your chain includes a handler that throws an unhandled exception. Discuss the impact on the chain and how you’d design a robust error‑handling strategy (e.g., try/catch in the caller, middleware, or a dedicated `ErrorHandler` at the chain’s end).

**2 Architecture‑Level Questions**
1. In Clean Architecture, where does the Chain of Responsibility reside (Application, Domain, Infrastructure)? Justify your answer.
2. If you need to support multiple independent workflows (e.g., B2B order flow vs B2C order flow) within the same application, how would you structure the chains to avoid conflicts and maintain testability?

**1 Hands‑On Coding Assignment**
Implement a **dynamic validation pipeline** for an `InvoiceGenerationService` using Chain of Responsibility. Requirements:
- Define an `IInvoiceHandler` interface with `SetNext` and `Handle(Invoice invoice)` methods.
- Create three concrete handlers: `TaxCalculatorHandler`, `DiscountApplierHandler`, `PaymentMethodValidatorHandler`.
- Each handler must decide whether to process or pass based on simple business rules (e.g., tax handler always processes; discount handler only if invoice total > $100; payment validator only if payment term is "Net30").
- Build the chain in `Program.cs` via DI: `Tax -> Discount -> Payment`.
- The chain should stop (return `false`) if any handler decides the invoice is invalid, and continue if all pass (return `true`).
- Write xUnit unit tests verifying: (a) all handlers pass → chain returns true, (b) discount handler blocks → chain stops early, (c) payment validator blocks → chain stops early.
- Bonus: Allow the chain to be rebuilt at runtime based on a configuration enum (`Workflow.Basic`, `Workflow.Premium`) without restarting the app.

Submit your solution, and I’ll evaluate it, highlight gaps, explain mistakes, and then we’ll decide whether to proceed to the next Behavioral pattern (Command) or revisit any area. Let me know when you’re ready!
# 🧑‍🏫 **Knowledge Assessment — Pattern 2: Chain of Responsibility**  
*Detailed Model Answers Aligned with Your .NET Enterprise Context*

Below are comprehensive, interview-ready answers to every question in the Chain of Responsibility assessment. I've followed the teaching structure we've established: real-world C#/.NET code, GoF intent, SOLID connections, and enterprise considerations.

---
## 🧠 5 Conceptual Questions

### 1. How does Chain of Responsibility differ from a simple `if/else` or `switch` chain in terms of open/closed compliance?
| Aspect | `if/else` / `switch` Chain | Chain of Responsibility |
|--------|----------------------------|--------------------------|
| **Extensibility** | Adding a new handler requires modifying the same conditional method → **violates Open/Closed**. | Add a new handler class and link it into the chain → **open for extension, closed for modification**. |
| **Coupling** | The orchestrator (e.g., `OrderProcessor`) knows about every concrete handler; tight coupling. | Orchestrator depends only on the handler interface; individual handlers know only about their successor. |
| **Readability** | Deeply nested `if`s become a "arrow code"; hard to follow the execution path. | Linear chain; each handler’s responsibility is clear from its class name and `Handle` method. |
| **Runtime Flexibility** | Order of checks is fixed at compile time; changing order requires code change + redeploy. | Chain can be rebuilt at runtime (via DI config, builder pattern, or fluent assembly); order is configurable. |
| **Single Responsibility** | One class tries to orchestrate + contain all business checks → violates SRP. | Each handler owns one concern (validation, calculation, logging); orchestration is delegated to the chain links. |

> **Interview-Ready Answer:** "The classic `if/else` or `switch` chain is **closed for extension**—every new rule forces a change to the same method, risking regression. Chain of Responsibility decouples the sender from the receiver by linking handlers into a dynamic list. Each handler decides `if (I can handle) return true; else pass to next`. This satisfies **Open/Closed**: you add new handlers without touching existing code. It also satisfies **Single Responsibility** because each handler focuses on one concern, and the chain composition happens externally (via DI or a builder)."

---
### 2. What must a handler do with the `bool` return value to properly pass the request to the next handler? What happens if it’s ignored?
**Correct Pattern:**
```csharp
public bool Handle(Order order)
{
    // ... perform check ...
    if (/* condition met, request handled */)
        return true; // chain stops, request considered processed

    // If not handled, pass to next
    return _next?.Handle(order) ?? true; // if no next, treat as handled
}
```
**What the code does:**
- Returns `true` → the current handler processed the request; the chain stops. No further handlers execute.
- Returns `false` → the handler couldn't (or didn't want to) process it; the request **must** be forwarded to the next handler via `_next?.Handle(order)`.
- The `?? true` null-coalescing ensures that if a handler is the **last in the chain** (`_next == null`), the chain terminates gracefully and is considered "handled."

**Consequences of Ignoring the Return Value:**
- If a handler calls `_next?.Handle(order)` but discards the result, the chain still moves forward, but the caller loses the ability to know whether any handler actually processed the request.
- If a handler **simply returns `false` without passing to `next`**, the chain **stops immediately**, and subsequent handlers never execute. This is often the desired "short-circuit" behavior (e.g., fraud detected → stop).
- If the caller ignores the returned `bool` entirely, they may assume the request fully processed when actually it stopped early, leading to silent business logic failures (e.g., invoice generated but shipping never notified because the chain stopped at inventory check and the caller didn't check the flag).

> **Key Takeaway:** The `bool` return is the **protocol** for chain communication. `true` = "I handled it, chain ends." `false` = "I can't/won't; please pass on." Always propagate the result upward to the caller.

---
### 3. Explain how you would enforce that one handler always runs first and another always runs last in a Chain of Responsibility.
**Approaches:**

**A. Fluently Assembled Chain in DI (Compile-Time Enforcement)**
- Define "marker" handlers or use a `ChainBuilder` that enforces order.
- Example: `TaxHandler` inherits from `FirstHandler<Invoice>`; `AuditHandler` inherits from `LastHandler<Invoice>`. Base classes assert in constructor or `Handle` that they are positioned correctly.
- Better: Use a dedicated `ChainAssembler` class that only accepts handlers in a specific order via configuration or fluent API, throwing `InvalidOperationException` if order is violated.

**B. Runtime Order via Configuration/Enum**
- Handlers are registered but **agnostic** of position.
- A `ChainBuilder` service reads a `WorkflowOrder` config (e.g., `["Authorization", "RateLimit", "Audit"]`) and wires them: `auth.SetNext(ratelimit).SetNext(audit)`.
- To enforce "always first/last," the builder validates the configured list against expected markers, or you add `[FirstHandler]` / `[LastHandler]` attributes that the builder reads.

**C. Explicit Interface/Contract**
- Define `IChainFirst` and `IChainLast` interfaces.
- Handlers implement them if they must be at the boundaries.
- The chain composition code checks: `if (handler is IChainFirst && !chain.StartsWith(handler)) throw;` etc.

**Practical .NET Approach:** Use **DI-assembled fluent chains** with a **Guard Clause** in a static `ChainValidator` class that ensures `first.GetType() == ExpectedFirstType` and `last.GetType() == ExpectedLastType`. This gives compile-time safety if types are fixed, or runtime safety if configured.

---
### 4. In what scenarios would you prefer Chain of Responsibility over the Strategy pattern?
| Choose CoR When... | Choose Strategy When... |
|--------------------|-------------------------|
| You have a **pipeline** of optional, side-effectful steps that may short‑circuit. | You need to **swap an algorithm** at runtime (e.g., different sorting, different compression). |
| The request **may be handled by any handler**, or **none** handles it. | The choice of behavior is **known once** (config/startup) and then applied uniformly. |
| You want **dynamic reordering** of steps without redeploy. | You want a **pluggable family** of behaviors that are mutually exclusive, not cumulative. |
| Handlers **decide independently** whether to process or pass. | The context **holds one strategy** and delegates the whole request to it. |
| You need **open/closed friendly** addition of new steps. | You need to **swap entire behaviors** (e.g., switch from in‑memory cache to Redis cache globally). |

> **Real‑World Decision:** *Scenario:* Order validation where fraud check may stop the pipeline, inventory check may skip pricing → **Chain of Responsibility**. *Scenario:* Calculating order total using seasonal, wholesale, or retail pricing rules → **Strategy**.

---
### 5. How does the pattern help with the Single Responsibility Principle, and what is the risk of “handler bloat”?
**SRP Benefits:**
- Each handler class has **one reason to change**: e.g., `FraudCheckHandler` changes only when fraud rules change; `InvoiceHandler` changes only when invoicing logic changes.
- The orchestration code (client, DI builder, middleware) changes when the **workflow structure** changes, not when individual business rules change.
- Testing is easier: each handler can be unit‑tested in isolation, mocking only its dependency (usually the next handler or a data service).

**Handler Bloat Risk:**
- If you create a handler for **every tiny validation** (e.g., `CheckIfNameIsNotEmptyHandler`, `CheckIfDomainIsNotNullHandler`, `CheckIfTimeIsBetween9And5Handler`), the chain becomes **20+ links long**.
- **Debugging difficulty:** When a request fails, you may not know which handler stopped the chain or why.
- **Cognitive overhead:** New developers must read the entire chain to understand the flow.
- **Performance:** Although minimal, 20+ method calls + boolean checks add up in high‑throughput paths.
- **Loss of pattern intent:** If every handler simply forwards to the next without meaningful logic, you’ve effectively built a `switch` in disguise.

**Mitigation:** Keep handlers focused on **business-relevant decisions**. If you have many cross‑cutting concerns, consider combining some via **Decorator** or consolidating small checks into a single `PreConditionValidator` handler. Document the expected chain order and keep it under ~7±2 handlers (Miller's law for cognitive load).

---
## 🔍 5 Code‑Reading Questions (based on the `IOrderHandler` / `FraudCheckHandler` example)

### 1. What does `fraud.SetNext(inventory).SetNext(pricing)` return, and how is it used fluently?
- `fraud.SetNext(inventory)` returns the `inventory` handler instance.
- Because `SetNext` returns `IOrderHandler`, you can chain another call: `.SetNext(pricing)`.
- The full expression `fraud.SetNext(inventory).SetNext(pricing)` links three handlers: fraud → inventory → pricing.
- The return value of the last `SetNext` call (the final handler in the fluency) is typically discarded or stored if you need to reference the chain's tail later.

### 2. In `FraudCheckHandler.Handle`, what does `return _next?.Handle(order) ?? true;` accomplish?
- If `_next` is not null: it invokes the next handler's `Handle` method and **returns its boolean result** up the chain. The current handler does not decide the final outcome; it delegates.
- If `_next` is null (this handler is the last in the chain): the null‑coalescing operator `?? true` ensures the method returns `true`, signaling that the request has been processed (chain terminated successfully).
- Effectively, it **passes the decision responsibility** to the next handler, or defaults to "handled" if there is no next.

### 3. If `InventoryHandler.Handle` returns `false`, what happens to subsequent handlers in the chain?
- The `false` return **stops the chain** at that point. The caller of `InventoryHandler.Handle` receives `false`.
- `FraudCheckHandler`'s call `return _next?.Handle(order) ?? true;` will propagate that `false` upward, **preventing** `PricingHandler`, `InvoiceHandler`, and `ShippingHandler` from ever having their `Handle` methods invoked.
- In practice, the order processing halts (e.g., "Insufficient inventory – stopping chain"), and an appropriate error/response is sent to the client.

### 4. Which interface must every chain handler implement?
```csharp
public interface IOrderHandler
{
    IOrderHandler SetNext(IOrderHandler handler);
    bool Handle(Order order);
}
```
- Every concrete handler (`FraudCheckHandler`, `InventoryHandler`, `PricingHandler`, etc.) must implement **both** methods.
- The interface enforces the **chain protocol**: set the next link, and decide whether to handle or pass on the request.

### 5. In the provided `Program.cs`, how is the chain assembled, and what would happen if you forgot to call `SetNext` on the last handler?
- Assembly is done via fluent configuration:
  ```csharp
  fraud.SetNext(inventory).SetNext(pricing).SetNext(invoice).SetNext(shipping);
  ```
- Each `SetNext` call links the handlers together; the final `shipping` handler has its `_next` field set to `null`.
- **If you forget `SetNext` on the last handler** (e.g., `shipping` is created but `SetNext` is never called), its `_next` remains `null`.
- When `shipping.Handle(order)` executes, ` _next?.Handle(order)` evaluates to `null`, and the method hits the `?? true`, returning `true` immediately. The chain still "completes" but the last handler has **no successor**—it simply runs and returns success. This is usually fine, but if you expect the last handler to forward somewhere, you'd want to validate the chain during startup.

---
## 🎯 3 Scenario‑Based Questions

### 1. You have a `PaymentProcessingChain` with handlers: `CardValidator`, `FraudCheck`, `InvoiceGenerator`, `ReceiptSender`. During a `CardValidator` failure, the chain stops. Later, product team wants to add a `GiftCardValidator` that should run *before* `FraudCheck` but *after* `CardValidator`. How would you restructure the chain without touching `CardValidator` or `FraudCheck` code?
**Solution: Runtime Chain Reconfiguration via a Chain Builder**
- Keep handler classes **stateless regarding chain position**; they only implement `SetNext` and `Handle`.
- Introduce a `PaymentChainBuilder` service (or static methods) that accepts an ordered list of handler types/instances and wires them:
  ```csharp
  public static class PaymentChainBuilder
  {
      public static IOrderHandler BuildBasicChain()
      {
          var card = new CardValidator();
          var gift = new GiftCardValidator();
          var fraud = new FraudCheck();
          var invoice = new InvoiceGenerator();
          var receipt = new ReceiptSender();

          card.SetNext(gift).SetNext(fraud).SetNext(invoice).SetNext(receipt);
          return card; // return head of chain
      }
  }
  ```
- In `Program.cs` or a startup configurator, call `PaymentChainBuilder.BuildBasicChain()` to assemble the chain `Card → Gift → Fraud → Invoice → Receipt`.
- **Why this works without touching `CardValidator` or `FraudCheck`:** Their `SetNext` methods are still called externally; the classes themselves don't know or care about the overall chain shape. You only modify the builder/assembly code.
- **Alternative:** Use a **configuration‑driven** approach where a JSON/YAML file lists the desired order, and a fluent mapper reads it at startup to wire `SetNext`. Adding `GiftCardValidator` later only requires adding its type to the config, not recompiling handler logic.

### 2. In an ASP.NET Core API, you model auth, rate‑limit, and logging as CoR handlers. The rate‑limit handler needs access to the current `HttpContext`. How would you inject `IHttpContextAccessor` into the handler without violating the pattern’s intent or creating tight coupling?
**Approach: Constructor Injection of Abstraction**
```csharp
public class RateLimitHandler : IOrderHandler
{
    private readonly IHttpContextAccessor _ctxAccessor;
    private IOrderHandler _next;

    public RateLimitHandler(IHttpContextAccessor ctxAccessor)
    {
        _ctxAccessor = ctxAccessor; // DI-provided, loosely coupled
    }

    public IOrderHandler SetNext(IOrderHandler handler) => _next = handler;

    public bool Handle(HttpRequest request) // or your custom context bag
    {
        var httpCtx = _ctxAccessor.HttpContext;
        if (httpCtx == null) throw new InvalidOperationException("HttpContext not available");

        // Example rate‑limit logic
        var key = httpCtx.Connection.RemoteIpAddress?.ToString();
        if (IsRateLimited(key)) return false; // short‑circuit

        return _next?.Handle(request) ?? true;
    }
}
```
**Why this doesn't violate the pattern:**
- The pattern's intent is **decoupling the sender from the receiver**. Adding a concrete dependency (`IHttpContextAccessor`) via constructor is standard .NET DI and does **not** tie the sender (client) to it.
- The handler still follows the **same protocol** (`SetNext` + `Handle` + `bool` return). The extra dependency is an **implementation detail** needed for its specific concern.
- **Testability:** In unit tests, mock `IHttpContextAccessor` and provide a fake `HttpContext`; the handler's chain behavior remains testable in isolation.
- **Alternative (if you want to avoid the abstraction):** Pass a custom `HandlerContext` object via the `Handle` method signature: `bool Handle(HandlerContext ctx, T request)`. This keeps the handler self‑contained but slightly changes the interface. Constructor injection is preferred for minimal interface disruption.

### 3. Your chain includes a handler that throws an unhandled exception. Discuss the impact on the chain and how you’d design a robust error‑handling strategy.
**Impact:**
- An unhandled exception **breaks the chain immediately**. The `bool` return is never propagated; the exception bubbles up to whatever called the first handler (controller, middleware, background worker).
- If no try/catch exists, the request may result in a 500 error, and **subsequent handlers never execute** (including any `ErrorHandler` you may have intended).
- In production, this can lead to unobserved failures, partial state changes, and poor user experience.

**Robust Error‑Handling Strategies:**

**A. Try/Catch in the Caller (Recommended)**
```csharp
try
{
    var handled = fraud.Handle(order);
    // handle result
}
catch (Exception ex)
{
    // log, return standardized error response, maybe fallback
    _logger.LogError(ex, "Chain broke at {Handler}", ex.GetType().Name);
    return StatusCode(500, "An error occurred while processing your request.");
}
```
- The caller owns the "what happens if chain breaks" logic.
- Allows you to differentiate: if a handler returned `false` → business rule failure; if an exception threw → technical failure.

**B. Dedicated `ErrorHandler` at Chain's End**
- Add a handler that **always** runs last, wrapping the entire chain execution in a try/catch internally, or at least logging and returning a standardized `false`/`error DTO`.
- Example: `public class ErrorHandler : IOrderHandler { private IOrderHandler _next; public IOrderHandler SetNext(IOrderHandler h) { _next = h; return h; } public bool Handle(Order o) { try { return _next?.Handle(o) ?? true; } catch { return false; } } }`
- **Pros:** Guarantees that even if a middle handler throws, the chain doesn't crash the app; you can return a consistent error response.
- **Cons:** Masks the exact point of failure; may hide business vs technical errors.

**C. Polly or Middleware Wrap**
- Wrap the entire chain execution in a Polly `CircuitBreaker` or `Retry` policy, or in an ASP.NET Core middleware that catches exceptions globally.
- Example: `app.Use(async (context, next) => { try { await _chain.ExecuteAsync(); } catch { ... } })`
- This is more **cross‑cutting** and keeps handlers pure, but adds another layer of abstraction.

**Best Practice for Enterprise .NET:** Use **approach (A)** in controllers/actions, and optionally add a **sentinel `ErrorHandler`** as the very last link in the chain if you want a guaranteed cleanup/logger. Document which handlers are allowed to throw (typically none) and which are expected to return `false` (validation, business rules).

---
## 📐 2 Architecture-Level Questions

### 1. In Clean Architecture, where does the Chain of Responsibility reside (Application, Domain, Infrastructure)? Justify your answer.
**Answer: The Chain of Responsibility pattern *itself* is a behavioral structural pattern; it doesn’t belong to a specific layer inherently. However, the **orchestration and composition** of the chain typically reside in the **Application layer**, with individual handlers potentially distributed across layers.**

**Justification:**
- **Domain Layer:** Contains pure business rules, entities, and value objects. Handlers that encapsulate pure domain logic (e.g., `IsCustomerBlacklisted`, `ValidateOrderTotalAgainstRules`) can live here. They have **no dependency** on EF, DI, or ASP.NET.
- **Application Layer:** Defines the interfaces (`IOrderHandler`), assembles the chain, and coordinates the flow. This layer wires together domain handlers and infrastructure services (DB, external APIs). The chain builder, DI registration, and the `bool` return handling logic belong here because they affect **use‑case execution**, not core domain rules.
- **Infrastructure Layer:** Implements concrete handlers that depend on external systems (e.g., `SqlInventoryChecker`, `EmailServiceReceiptSender`). These handlers still implement the `IOrderHandler` interface, but their *realization* is in infrastructure.
- **Typical Architecture Flow:**  
  `Controller` → `ApplicationService` → `IOrderHandler` (chain head) → `[Domain Handlers] → [Infrastructure Handlers]` → Response.
- **Why not put the chain in Domain?** The domain shouldn’t know about request pipelines, middleware, or ASP.NET specifics. Putting chain assembly there would couple domain logic to infrastructure concerns.
- **Why not put it in Infrastructure?** Infrastructure should focus on "how to persist/communicate," not "in what order business rules execute."

> **Rule of Thumb:** Put the **interface and chain assembly** in **Application**; put **handler implementations** (both domain‑pure and infrastructure‑dependent) wherever they make sense, as long as they adhere to the application‑defined interface.

### 2. If you need to support multiple independent workflows (e.g., B2B order flow vs B2C order flow) within the same application, how would you structure the chains to avoid conflicts and maintain testability?
**Approach: Named/Keyed Chain Registrations + Workflow Enum**
```csharp
// Enumeration of supported workflows
public enum OrderWorkflow { B2C, B2B }

// Interface remains the same, but chains are registered with keys
services.AddScoped<IOrderHandler>(sp => OrderWorkflow.B2C switch
{
    OrderWorkflow.B2C => BuildB2CChain(sp),
    OrderWorkflow.B2B => BuildB2BChain(sp),
    _ => throw new InvalidOperationException("Unknown workflow")
});

// Or using keyed services (Microsoft.Extensions.DependencyInjection)
services.AddKeyedScoped<IOrderHandler>("B2C", sp => BuildB2CChain(sp));
services.AddKeyedScoped<IOrderHandler>("B2B", sp => BuildB2BChain(sp));
```
**Handler Separation:**
- Each workflow gets **its own set of handlers**. Handlers for B2C (e.g., `PromoCodeValidator`) are distinct from B2B (e.g., `DealerContractValidator`).
- If handlers share logic, extract a **base class** or **mixin** in a shared library, but keep the `SetNext`/`Handle` contract identical.

**Chain Building per Workflow:**
```csharp
private static IOrderHandler BuildB2CChain(IServiceProvider sp)
{
    var auth = new AuthHandler(sp.GetRequiredService<IUserContext>());
    var rate = new RateLimitHandler(sp.GetRequiredService<IHttpContextAccessor>());
    var promo = new PromoCodeHandler();
    var audit = new AuditLogHandler(sp.GetRequiredService<ILogger>());
    auth.SetNext(rate).SetNext(promo).SetNext(audit);
    return auth;
}
```
**Testability:**
- Each chain can be constructed and tested in isolation via `xUnit` tests that create the head handler and assert the `bool` return sequence.
- Since handlers are **stateless** (they only depend on injected abstractions), you can mock dependencies and verify that the correct short‑circuit occurs for each workflow.
- **Avoid shared mutable state** in handlers; if a handler needs workflow‑specific config, inject it via constructor (e.g., `maxRequestsPerMinute` for rate‑limit).

**Key Points to Prevent Conflicts:**
1. **Never share the same chain instance** across concurrent requests of different workflows (use scoped/per‑request lifetime).
2. **Name chains explicitly** in logs/metrics (`"B2C-OrderChain"` vs `"B2B-OrderChain"`).
3. **Document the expected order** for each workflow; consider a `ChainDescription` attribute or config file.
4. **Use a factory/builder** that selects the chain based on the incoming request’s payload, route, or user context, rather than the client choosing manually.

---
## 🛠️ 1 Hands‑On Coding Assignment
### Dynamic Validation Pipeline for `InvoiceGenerationService` using Chain of Responsibility

**Requirements Recap:**
- Interface `IInvoiceHandler` with `SetNext` + `Handle(Invoice invoice)`.
- Three concrete handlers: `TaxCalculatorHandler`, `DiscountApplierHandler`, `PaymentMethodValidatorHandler`.
- Business rules:
  - Tax handler **always** processes (calculates tax, always passes to next).
  - Discount handler **only** processes if `invoice.Total > $100`; if not, it short‑circuits (returns `false`).
  - Payment validator **only** processes if `invoice.PaymentTerm == "Net30"`; otherwise returns `false`.
- Chain in `Program.cs` via DI: `Tax -> Discount -> Payment`.
- Chain stops (`return false`) if any handler decides invalid; continues if all pass (`return true`).
- xUnit tests: (a) all pass → true, (b) discount blocks → early stop, (c) payment blocks → early stop.
- Bonus: Rebuild chain at runtime based on config enum (`Workflow.Basic`, `Workflow.Premium`) without restart.

Below is a complete, production‑quality solution matching all requirements.

---
### 1️⃣ Domain Models
```csharp
// Invoice.cs
public class Invoice
{
    public int Id { get; set; }
    public decimal Total { get; set; }
    public string PaymentTerm { get; set; } = string.Empty;
    public decimal TaxAmount { get; set; }
    public decimal DiscountAmount { get; set; }
    public bool IsValid { get; set; }
}
```
---
### 2️⃣ Interface & Base Contract
```csharp
// IInvoiceHandler.cs
public interface IInvoiceHandler
{
    IInvoiceHandler SetNext(IInvoiceHandler handler);
    bool Handle(Invoice invoice);
}
```
---
### 3️⃣ Concrete Handlers
```csharp
// TaxCalculatorHandler.cs
public class TaxCalculatorHandler : IInvoiceHandler
{
    private IInvoiceHandler _next;

    public IInvoiceHandler SetNext(IInvoiceHandler handler)
    {
        _next = handler;
        return handler;
    }

    public bool Handle(Invoice invoice)
    {
        // Tax is always calculated (business rule: every invoice gets tax)
        const decimal taxRate = 0.20m; // 20% example
        invoice.TaxAmount = invoice.Total * taxRate;
        Console.WriteLine($"🧾 TaxCalculator: Calculated {invoice.TaxAmount:C} tax at {taxRate:P}");

        // Always pass to next handler
        return _next?.Handle(invoice) ?? true;
    }
}

// DiscountApplierHandler.cs
public class DiscountApplierHandler : IInvoiceHandler
{
    private IInvoiceHandler _next;

    public IInvoiceHandler SetNext(IInvoiceHandler handler)
    {
        _next = handler;
        return handler;
    }

    public bool Handle(Invoice invoice)
    {
        // Discount only if total > $100
        if (invoice.Total > 100)
        {
            invoice.DiscountAmount = invoice.Total * 0.10m; // 10% example
            Console.WriteLine($"💳 DiscountApplier: Applied 10% discount → {invoice.DiscountAmount:C}");
        }
        else
        {
            Console.WriteLine($"🚫 DiscountApplier: Invoice total {invoice.Total:C} ≤ $100; no discount applied.");
            // Short‑circuit: do NOT pass to next; return false
            return false;
        }

        // Pass to next only if we applied discount (or you could always pass; here we short‑circuit on ineligibility)
        return _next?.Handle(invoice) ?? true;
    }
}

// PaymentMethodValidatorHandler.cs
public class PaymentMethodValidatorHandler : IInvoiceHandler
{
    private IInvoiceHandler _next;

    public IInvoiceHandler SetNext(IInvoiceHandler handler)
    {
        _next = handler;
        return handler;
    }

    public bool Handle(Invoice invoice)
    {
        // Validator only runs if payment term is "Net30"
        if (invoice.PaymentTerm.Equals("Net30", StringComparison.OrdinalIgnoreCase))
        {
            Console.WriteLine($"✅ PaymentValidator: Term is Net30 – validation passed.");
        }
        else
        {
            Console.WriteLine($"❌ PaymentValidator: Term is '{invoice.PaymentTerm}'; expected Net30. Blocking invoice.");
            // Short‑circuit
            return false;
        }

        // Pass to next (there is no next in our simple chain, but keep pattern consistent)
        return _next?.Handle(invoice) ?? true;
    }
}
```
---
### 4️⃣ Chain Assembly & DI (Program.cs)
```csharp
// Program.cs (ASP.NET Core 8+)
var builder = WebApplication.CreateBuilder(args);

// Register handlers as Scoped (they have no per‑request state beyond what's injected)
builder.Services.AddScoped<IInvoiceHandler, TaxCalculatorHandler>();
builder.Services.AddScoped<IInvoiceHandler, DiscountApplierHandler>();
builder.Services.AddScoped<IInvoiceHandler, PaymentMethodValidatorHandler>;

// We'll assemble the chain in a service method or directly in the endpoint.
// For demo, we'll use a simple factory:
builder.Services.AddSingleton<IInvoiceChainFactory, BasicInvoiceChainFactory>;

// Optional: Configure workflow enum for bonus
builder.Services.Configure<OrderSettings>(builder.Configuration.GetSection("Order"));

var app = builder.Build();

app.MapPost("/api/invoices", (IInvoiceChainFactory chainFactory, Invoice invoice) =>
{
    var headHandler = chainFactory.CreateChain(invoice);
    var handled = headHandler.Handle(invoice);

    if (handled)
    {
        Console.WriteLine("✅ Invoice processed successfully.");
        return Results.Ok(new { invoice.Id, invoice.TaxAmount, invoice.DiscountAmount, invoice.IsValid });
    }
    else
    {
        Console.WriteLine("⚠️ Invoice validation failed; chain stopped early.");
        return Results.BadRequest(new { invoice.Id, Reason = "Validation chain stopped" });
    }
});

app.Run();
```
---
### 5️⃣ Chain Factory Implementations
```csharp
// Basic chain: Tax -> Discount -> Payment
public class BasicInvoiceChainFactory : IInvoiceChainFactory
{
    private readonly IServiceProvider _provider;

    public BasicInvoiceChainFactory(IServiceProvider provider) => _provider = provider;

    public IInvoiceHandler CreateChain(Invoice invoice)
    {
        // Resolve handlers
        var tax = _provider.GetRequiredService<TaxCalculatorHandler>();
        var discount = _provider.GetRequiredService<DiscountApplierHandler>();
        var payment = _provider.GetRequiredService<PaymentMethodValidatorHandler>();

        // Wire chain: Tax → Discount → Payment
        tax.SetNext(discount).SetNext(payment);
        return tax; // return head
    }
}

// Bonus: Runtime rebuild based on config enum
public enum OrderWorkflow { Basic, Premium }

public class OrderSettings
{
    public OrderWorkflow CurrentWorkflow { get; set; }
}

public interface IInvoiceChainFactory
{
    IInvoiceHandler CreateChain(Invoice invoice);
}

public class WorkflowInvoiceChainFactory : IInvoiceChainFactory
{
    private readonly IServiceProvider _provider;
    private readonly OrderSettings _settings;

    public WorkflowInvoiceChainFactory(IServiceProvider provider, OrderSettings settings)
    {
        _provider = provider;
        _settings = settings;
    }

    public IInvoiceHandler CreateChain(Invoice invoice)
    {
        return _settings.CurrentWorkflow switch
        {
            OrderWorkflow.Basic => BuildBasicChain(invoice),
            OrderWorkflow.Premium => BuildPremiumChain(invoice),
            _ => throw new InvalidOperationException("Unsupported workflow")
        };
    }

    private IInvoiceHandler BuildBasicChain(Invoice invoice)
    {
        var tax = _provider.GetRequiredService<TaxCalculatorHandler>();
        var discount = _provider.GetRequiredService<DiscountApplierHandler>();
        var payment = _provider.GetRequiredService<PaymentMethodValidatorHandler>();
        tax.SetNext(discount).SetNext(payment);
        return tax;
    }

    private IInvoiceHandler BuildPremiumChain(Invoice invoice)
    {
        // Premium might add an extra handler, e.g., ShippingEstimatorHandler
        // var shipping = _provider.GetRequiredService<ShippingEstimatorHandler>();
        // tax.SetNext(discount).SetNext(shipping).SetNext(payment);
        // For this example, we'll just reuse basic but you can extend:
        return BuildBasicChain(invoice); // placeholder: implement premium logic separately
    }
}
```
---
### 6️⃣ xUnit Unit Tests
```csharp
// InvoiceHandlerTests.cs
public class InvoiceHandlerTests
{
    [Fact]
    public void Handle_AllPass_ReturnsTrueAndInvoiceHasTaxAndDiscount()
    {
        // Arrange
        var invoice = new Invoice { Id = 1, Total = 150m, PaymentTerm = "Net30" };

        // Build chain: Tax → Discount → Payment
        var tax = new TaxCalculatorHandler();
        var discount = new DiscountApplierHandler();
        var payment = new PaymentMethodValidatorHandler();
        tax.SetNext(discount).SetNext(payment);

        // Act
        var result = tax.Handle(invoice);

        // Assert
        result.Should().BeTrue();
        invoice.TaxAmount.Should().Be(30m); // 20% of 150
        invoice.DiscountAmount.Should().Be(15m); // 10% of 150
    }

    [Fact]
    public void Handle_DiscountBlock_ReturnsFalseAndChainStopsBeforePayment()
    {
        // Arrange
        var invoice = new Invoice { Id = 2, Total = 50m, PaymentTerm = "Net30" }; // total ≤ 100

        var tax = new TaxCalculatorHandler();
        var discount = new DiscountApplierHandler();
        var payment = new PaymentMethodValidatorHandler();
        tax.SetNext(discount).SetNext(payment);

        // Act
        var result = tax.Handle(invoice);

        // Assert
        result.Should().BeFalse();
        // Tax should still have been calculated (handler runs before short‑circuit)
        invoice.TaxAmount.Should().Be(10m); // 20% of 50
        // Discount should NOT have been applied (handled handler returned false before passing)
        invoice.DiscountAmount.Should().Be(0m);
    }

    [Fact]
    public void Handle_PaymentTermBlock_ReturnsFalseAndChainStopsAfterDiscount()
    {
        // Arrange
        var invoice = new Invoice { Id = 3, Total = 150m, PaymentTerm = "Net15" }; // term ≠ Net30

        var tax = new TaxCalculatorHandler();
        var discount = new DiscountApplierHandler();
        var payment = new PaymentMethodValidatorHandler();
        tax.SetNext(discount).SetNext(payment);

        // Act
        var result = tax.Handle(invoice);

        // Assert
        result.Should().BeFalse();
        invoice.TaxAmount.Should().Be(30m);
        invoice.DiscountAmount.Should().Be(15m); // discount was applied because total > 100
        // Payment validator blocked, so chain stopped; invoice.IsValid could be set by caller
    }
}
```
**Test Notes:**
- Each test constructs its own chain via `SetNext` to avoid DI container interference.
- We assert on the `Invoice` mutation (tax/discount amounts) to verify which handlers executed.
- The `bool` return correctly reflects early termination.

---
### 7️⃣ Bonus: Runtime Chain Rebuild (without restart)
You can expose an endpoint or signalR hub that reads `OrderSettings.CurrentWorkflow` and re‑creates the chain on the fly. Since handlers are resolved from DI each time `CreateChain` is called, you just need the config flag to flip:
```csharp
// Example: POST /api/switch-workflow?workflow=Premium
app.MapPost("/api/switch-workflow", (OrderSettings settings, IConfiguration cfg) =>
{
    settings.CurrentWorkflow = Enum.Parse<OrderWorkflow>(cfg["CurrentWorkflow"] ?? "Basic");
    return Results.Ok(new { CurrentWorkflow = settings.CurrentWorkflow });
});
```
Because `WorkflowInvoiceChainFactory` reads the setting **each time** `CreateChain` is invoked, no app restart is needed. The next invoice request will use the new workflow's chain.

---
### ✅ Submission & Evaluation
Submit your code (or the above complete solution), and I’ll:
- Verify the chain logic (short‑circuit behavior, return values).
- Check DI registrations and chain assembly correctness.
- Review unit test coverage and edge cases.
- Provide feedback on any gaps, naming improvements, or anti‑patterns.
- Confirm whether we proceed to Pattern 3 (**Command**) or revisit any area.

Let me know when you’re ready to submit, or if you’d like any part of the solution expanded!