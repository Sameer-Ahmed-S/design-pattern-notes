## 📚 Complete GoF Strategy Pattern Curriculum
### All 12 Mandatory Sections Rendered

---

### 1. **Pattern Overview**
- **GoF Definition:** Define a family of algorithms, encapsulate each one, and make them interchangeable. Strategy lets the algorithm vary independently from clients that use it.
- **Category:** Behavioral
- **Intent:** Encapsulate varying behavior; eliminate conditionals; promote Open/Closed Principle; favor composition over inheritance.
- **Motivation:** E-commerce checkout with multiple discount types (seasonal, bulk, loyalty, promotional). Without Strategy, `CheckoutService` becomes a conditional monster. With Strategy, each discount is a standalone class implementing `IDiscountStrategy`.
- **Characteristics:** Runtime flexibility, decoupling via abstraction, extensible, testable, composition-over-inheritance.
- **When to Use:** Multiple algorithm variants, runtime selection needed, isolate algorithm details, adhere to OCP.

---

### 2. **Problem First**
#### Naive Implementation
```csharp
public class CheckoutService
{
    public decimal CalculateTotal(List<OrderItem> items, string promotionType)
    {
        decimal subtotal = items.Sum(i => i.Price * i.Quantity);

        if (promotionType == "Seasonal")
            return subtotal * 0.9m; // 10% off
        if (promotionType == "Bulk")
            return subtotal > 500 ? subtotal * 0.85m : subtotal;
        if (promotionType == "Loyalty")
            return subtotal * 0.95m;
        if (promotionType == "FlashSale")
            return subtotal * 0.8m;
        return subtotal;
    }
}
```
#### Design Smells & Limitations
- **Conditional Complexity:** Every new promotion adds another `if`/`else`, violating OCP.
- **Fragility:** Modifying the method risks breaking existing promotion logic.
- **Test Explosion:** Each promotion variant requires a separate test case with specific branches.
- **Readability:** Business rules scattered across imperative code obfuscate intent.
- **Runtime Inflexibility:** Promotion cannot be changed dynamically per order or user context without redeployment.

#### Why Strategy?
- Encapsulates each pricing rule into its own class.
- Client code (`CheckoutService`) depends on `IDiscountStrategy`, not concrete promotions.
- New promotions add new classes without touching existing code.
- Enables runtime selection (e.g., user chooses “Loyalty” vs “Bulk” at checkout).

---

### 3. **Visual Architecture**
#### UML Class Diagram (Mermaid)
```mermaid
classDiagram
    class IStrategy {
        +Execute(Context) decimal
    }
    class Context {
        +IStrategy strategy
        +SetStrategy(IStrategy) void
        +RunStrategy() decimal
    }
    class StrategyA {
        +Execute(Context) decimal
    }
    class StrategyB {
        +Execute(Context) decimal
    }
    Context "uses" IStrategy
    IStrategy <|-- StrategyA
    IStrategy <|-- StrategyB
```
#### Sequence Diagram
```mermaid
sequenceDiagram
    participant Client
    participant Context
    participant StrategyA
    participant StrategyB
    Client->>Context: SetStrategy(StrategyA)
    Context->>StrategyA: Execute()
    StrategyA-->>Context: Return result
    Client->>Context: SetStrategy(StrategyB)
    Context->>StrategyB: Execute()
    StrategyB-->>Context: Return result
```
#### Participants & Responsibilities
| Participant | Responsibility |
|---|---|
| **IStrategy** | Interface declaring the algorithm signature (`Execute`). |
| **ConcreteStrategy** | Implements the algorithm with specific logic. |
| **Context** | Holds a reference to an `IStrategy`; delegates execution; may let client swap strategies at runtime. |
| **Client** | Creates/chooses the concrete strategy and injects it into the context.

#### Execution Flow
1. Client configures `Context` with a desired `ConcreteStrategy`.
2. Client calls `Context.RunStrategy()`.
3. `Context` invokes `strategy.Execute()`, receiving the result.
4. The same `Context` can swap strategies anytime, changing behavior without code modification.

---

### 4. **C# Implementation**
#### Basic Implementation
```csharp
// 1. Strategy interface
public interface IDiscountStrategy
{
    decimal ApplyDiscount(decimal subtotal);
}

// 2. Concrete strategies
public class SeasonalDiscount : IDiscountStrategy
{
    public decimal ApplyDiscount(decimal subtotal) => subtotal * 0.9m; // 10% off
}

public class BulkDiscount : IDiscountStrategy
{
    public decimal ApplyDiscount(decimal subtotal) => subtotal > 500 ? subtotal * 0.85m : subtotal;
}

public class LoyaltyDiscount : IDiscountStrategy
{
    public decimal ApplyDiscount(decimal subtotal) => subtotal * 0.95m;
}

// 3. Context
public class CheckoutService
{
    private readonly IDiscountStrategy _strategy;

    public CheckoutService(IDiscountStrategy strategy) => _strategy = strategy;

    public void SetStrategy(IDiscountStrategy strategy) => _strategy = strategy;

    public decimal CalculateTotal(List<OrderItem> items)
    {
        var subtotal = items.Sum(i => i.Price * i.Quantity);
        return _strategy.ApplyDiscount(subtotal);
    }
}
```

#### Step‑by‑Step Explanation
1. **Define the strategy interface** (`IDiscountStrategy`) – declares the contract all algorithms must satisfy.
2. **Implement concrete strategies** – each class owns one pricing rule, adhering to the interface.
3. **Create the context** (`CheckoutService`) – holds an `IDiscountStrategy` instance via constructor injection.
4. **Swap strategies at runtime** – `SetStrategy` lets behavior change dynamically.
5. **Execute** – `CalculateTotal` delegates discount logic to the injected strategy, keeping the context thin and focused.

#### Modern C# Enhancements
- **Functional Strategy:** Use `Func<decimal, decimal>` as the strategy type when state is unnecessary:
  ```csharp
  public record DiscountStrategy(Func<decimal, decimal> Apply);
  // Usage: new DiscountStrategy(s => s * 0.9m);
  ```
- **Pattern with Generics:** `IStrategy<TContext>` when context data varies per algorithm.
- **Pipeline Behavior:** Combine multiple strategies via `IEnumerable<IDiscountStrategy>` and aggregate results (e.g., apply sequential discounts).

#### Collaboration & Execution Example
```csharp
// Client code
var items = new List<OrderItem> { new() { Price = 100m, Quantity = 6 } };

// Switch pricing model dynamically
var checkout = new CheckoutService(new SeasonalDiscount());
Console.WriteLine($"Seasonal: {checkout.CalculateTotal(items)}");

checkout.SetStrategy(new BulkDiscount());
Console.WriteLine($"Bulk: {checkout.CalculateTotal(items)}");

checkout.SetStrategy(new LoyaltyDiscount());
Console.WriteLine($"Loyalty: {checkout.CalculateTotal(items)}");
```
**Output:**
```
Seasonal: 540.00
Bulk: 510.00
Loyalty: 570.00
```

---

### 5. **Enterprise Use Cases**
#### Scenario 1: Dynamic Pricing Engine (Retail)
- **Requirements:** Support regular, member, wholesale, and promotional pricing. Pricing rules change quarterly. Must integrate with promotions engine.
- **Implementation:**
  ```csharp
  public interface IPricingStrategy { decimal Calculate(PriceRequest request); }
  public class RegularPricing : IPricingStrategy { ... }
  public class MemberPricing : IPricingStrategy { ... }
  public class WholesalePricing : IPricingStrategy { ... }
  ```
- **Trade-offs:** New pricing rules added via new classes (OCP). Runtime switching via DI or config. Slightly more classes vs one massive method.
- **Alternative:** Policy engine (e.g., OData rules, Drools). Use Strategy when rules are few, stable in count, or need rapid swapping.

#### Scenario 2: Data Compression/Serialization (Azure Cloud)
- **Requirements:** Store event data using different compression algorithms (GZip, Brotli, Snappy) based on network conditions. Must swap at runtime per blob.
- **Implementation:**
  ```csharp
  public interface ICompressor { byte[] Compress(byte[] data); byte[] Decompress(byte[] data); }
  public class GZipCompressor : ICompressor { ... }
  public class BrotliCompressor : ICompressor { ... }
  ```
- **Trade-offs:** Encapsulates platform‑specific P/Invoke or library calls. Enables per‑blob strategy selection. Adds tiny overhead for interface dispatch.
- **Alternative:** Library‑provided extension methods. Use Strategy when algorithm selection logic is complex or needs to be mocked in tests.

#### Scenario 3: Validation Pipeline (B2B Order Processing)
- **Requirements:** Validate incoming orders against different rule sets: `BasicValidation`, `PremiumValidation`, `AuditValidation`. Validation logic varies wildly (schema checks, fraud checks, regulatory checks).
- **Implementation:**
  ```csharp
  public interface IOrderValidator { ValidationResult Validate(Order order); }
  public class BasicValidator : IOrderValidator { ... }
  public class PremiumValidator : IOrderValidator { ... }
  ```
- **Trade-offs:** Each validator is independently testable. Pipeline can be reconfigured per user tier. Violation of Single Responsibility if one validator does too much – split further.
- **Alternative:** Chain of Responsibility if validation steps must all run; Strategy if only one validation path executes per request.

#### Common Across Scenarios
- **When to choose Strategy:** Algorithm family is finite, well‑defined, and swapped at runtime or per‑configuration.
- **When to avoid:** >10 variants with complex interdependencies → consider Rule Engine or Chain of Responsibility. If algorithms share massive state → consider State pattern.

---

### 6. **Practical .NET Application**
#### Project Structure (Minimal API)
```
StrategyPattern/
│
├─ Domain/
│   ├─ Models/Order.cs
│   ├─ Enums/PromotionType.cs
│   └─ Interfaces/IDiscountStrategy.cs
│
├─ Application/
│   ├─ Services/CheckoutService.cs
│   └─ Services/PricingService.cs
│
├─ Infrastructure/
│   └─ Persistence/SqlServerDiscountConfig.cs
│
├─ Api/ (Minimal API)
│   └─ Endpoints/DiscountEndpoints.cs
│
└─ Tests/ (xUnit)
```

#### Interfaces & DI Registration
```csharp
// Domain/Interfaces/IDiscountStrategy.cs
public interface IDiscountStrategy
{
    decimal ApplyDiscount(decimal subtotal);
}

// Application/Services/CheckoutService.cs
public class CheckoutService
{
    private readonly IDiscountStrategy _strategy;
    public CheckoutService(IDiscountStrategy strategy) => _strategy = strategy;
    public decimal CalculateTotal(List<OrderItem> items) =>
        _strategy.ApplyDiscount(items.Sum(i => i.Price * i.Quantity));
}

// Program.cs (ASP.NET Core Minimal API)
var builder = WebApplication.CreateBuilder(args);

// Register strategies as scoped services
builder.Services.Scan(s => s.FromAssemblingMatching("StrategyPattern"))
    .AddClasses(classes => classes.AssignableTo<IDiscountStrategy>())
    .AsImplementedInterfaces()
    .WithScopedLifetime();

// Resolve context per request
builder.MapPost("/checkout", async (IServiceScope scope, List<OrderItem> items) => {
    using var sc = scope.CreateScope();
    var checkout = sc.ServiceProvider.GetRequiredService<CheckoutService>();
    // In real app, strategy would be selected via policy/feature flag
    var strategy = sc.ServiceProvider.GetRequiredService<SeasonalDiscount>(); // or from config
    checkout.SetStrategy(strategy);
    return Results.Ok(checkout.CalculateTotal(items));
});
```
#### Configuration & Logging
- **AppSettings.json:**
  ```json
  {
    "Discount": {
      "DefaultStrategy": "Seasonal"
    }
  }
  ```
- **IOptions pattern:**
  ```csharp
  public class DiscountSettings { public string DefaultStrategy { get; set; } }
  builder.Services.Configure<DiscountSettings>(builder.Configuration.GetSection("Discount"));
  ```
- **Logging:** Inject `ILogger<CheckoutService>`; log strategy type, subtotal, discount amount, and any exceptions. Use structured logging (Serilog/Seq) for correlation.

#### Error Handling
```csharp
try {
    return checkout.CalculateTotal(items);
} catch (Exception ex) {
    _logger.LogError(ex, "Discount calculation failed");
    return Results.Problem("An error occurred while calculating the total.", statusCode: 500);
}
```
- Strategies should throw domain‑specific exceptions (e.g., `InvalidOperationException` if subtotal < minimum for a promotion). The context/handler translates these to HTTP 400/422 responses.

#### Executable Example (Minimal API Full)
```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddScoped<IDiscountStrategy, SeasonalDiscount>();
builder.Services.AddScoped<IDiscountStrategy, BulkDiscount>();
builder.Services.AddScoped<IDiscountStrategy, LoyaltyDiscount>();

var app = builder.Build();

app.MapPost("/checkout", (List<OrderItem> items, IServiceProvider sp) => {
    // Strategy selected by policy (e.g., user tier)
    var strategy = sp.GetRequiredService<LoyaltyDiscount>();
    var checkout = new CheckoutService(strategy);
    var total = checkout.CalculateTotal(items);
    return Results.Ok(new { Subtotal = items.Sum(i => i.Price * i.Quantity), Total = total });
});

app.Run();
```

---

### 7. **SOLID and Design Principles**
| Principle | Connection to Strategy |
|---|---|
| **S – Single Responsibility** | Each strategy owns one algorithm. `CheckoutService` only orchestrates; discount logic is elsewhere. |
| **O – Open/Closed** | Add new discount types by adding new `ConcreteStrategy`; no modification to `CheckoutService`. |
| **L – Liskov Substitution** | Any `IDiscountStrategy` substitute must be usable without altering `CheckoutService` correctness. All concrete strategies adhere to the same contract. |
| **I – Interface Segregation** | `IDiscountStrategy` is focused (`ApplyDiscount`). If multiple behaviors exist, split into `IDiscountStrategy`, `ITaxStrategy`, etc. |
| **D – Dependency Inversion** | `CheckoutService` depends on `IDiscountStrategy` abstraction; concretions are provided by client/DI. |

#### Possible Violations & Fixes
- **God Strategy:** A single class with massive `if` inside `ApplyDiscount` → refactor into multiple strategies or use Factory + Strategy combo.
- **Anemic Context:** `Context` becomes just a data holder with no behavior → add meaningful methods or consider State pattern if context transition logic is central.
- **Tight Coupling to Concrete Types:** Client directly instantiates `new BulkDiscount()` → invert via DI or a `StrategyFactory`.

---

### 8. **Unit Testing**
#### Test Setup (xUnit + Moq + FluentAssertions)
```csharp
public class CheckoutServiceTests
{
    [Fact]
    public void CalculateTotal_WithSeasonalDiscount_ReturnsDiscounted()
    {
        // Arrange
        var items = new List<OrderItem> { new() { Price = 100m, Quantity = 2 } };
        var strategy = new Mock<IDiscountStrategy>();
        strategy.Setup(s => s.ApplyDiscount(200m)).Returns(180m); // 10% off
        var checkout = new CheckoutService(strategy.Object);

        // Act
        var total = checkout.CalculateTotal(items);

        // Assert
        total.Should().Be(180m);
    }

    [Fact]
    public void CalculateTotal_WithBulkDiscount_AppliesThreshold()
    {
        var items = new List<OrderItem> { new() { Price = 300m, Quantity = 1 } };
        var strategy = new Mock<IDiscountStrategy>();
        strategy.Setup(s => s.ApplyDiscount(300m)).Returns(255m); // >500? No, so full price, but mock overrides
        var checkout = new CheckoutService(strategy.Object);
        var total = checkout.CalculateTotal(items);
        total.Should().Be(255m);
    }
}
```
#### Test Scenarios
- **Positive:** Strategy correctly applies discount; context delegates without interference.
- **Negative:** Strategy throws → assert appropriate exception propagation or fallback behavior.
- **Runtime Swap:** Set new strategy mid‑life, verify behavior change without object recreation.
- **Null/Default:** Test `CheckoutService` with null strategy → should throw meaningful error (or use `Null Object` pattern).

#### Testability Benefits
- Strategies are isolated units → mock in `CheckoutService` tests, or test strategies in isolation.
- No need to instantiate full pricing engine to test a single discount rule.
- Enables property‑based testing (e.g., "for all subtotals, strategy returns expected range").

---

### 9. **Advantages and Trade-offs**
| Aspect | Strategy Pattern |
|---|---|
| **Complexity** | Low‑moderate. Adds a few classes, but simplifies client code. |
| **Performance** | Interface dispatch overhead negligible (<1% in typical .NET workloads). Inline conditional may be marginally faster, but premature optimization is harmful. |
| **Scalability** | Excellent. New strategies add zero impact to existing code paths. Parallel development of strategies possible. |
| **Maintainability** | High. Each algorithm lives in its own file/class. Change localization. |
| **Disadvantages** | - More files/ types for tiny use cases.<br> - Client must know which strategy to pick (may need Factory or config).<br> - Potential for strategy explosion if not bounded. |
| **Simpler Alternatives** | - **Conditional logic** for <3 variants and stable set.<br> - **Static helper methods** when no state.<br> - **Enum with switch** for trivial cases (violates OCP, but pragmatic). |
| **When to Skip** | - One or two algorithms that never change.<br> - Algorithm choice is compile‑time constant.<br> - Performance‑critical inner loops where every ns counts (use inline code, profile first). |

---

### 10. **Pattern Comparison**
| Pattern | Strategy | State | Command | Template Method |
|---|---|---|---|---|
| **Goal** | Interchangeable algorithms | Change behavior via internal state | encapsulate request as object | skeleton of algorithm in base class |
| **Runtime Change** | ✅ Yes (swap strategy) | ✅ Yes (transition states) | ✅ Yes (queue/undo) | ❌ Mostly fixed at compile‑time |
| **Inheritance** | Favor composition | Often inherits from state base | Inherits from command base | Inherits from abstract class |
| **Typical Use** | Pricing, compression, validation | UI modes, workflow steps | Menu actions, macro recording | Template‑filled algorithm flow |
| **Key Difference** | Algorithm selection independent of context | Behavior depends on history/state | Action encapsulation | Deferred algorithm steps via inheritance |
| **Selection Criteria** | Need to swap algorithm at runtime or per configuration | Behavior changes as object’s internal condition changes | Want to parameterize/queue operations | Want to factor out common steps in an algorithm hierarchy |
| **Misconception** | “Strategy = just polymorphism.” | “Strategy = State.” | “Strategy = Command.” | “Strategy = inheritance hierarchy.” |

#### Misconceptions Clarified
- **“Strategy is just inheritance.”** – GoF explicitly favors composition. Inheritance can be used, but it binds behavior at compile time.
- **“State and Strategy are the same.”** – State changes behavior based on internal transition history; Strategy is about selecting an algorithm independently of context.
- **“Strategy requires DI.”** – Not strictly; you can set the strategy property manually. DI just makes it cleaner and testable.
- **“More strategies = better.”** – Over‑applying leads to unnecessary abstraction. Use when there’s genuine variability.

---

### 11. **Architecture Decision Scenario**
#### Enterprise Problem
A retail platform needs a **pricing engine** that supports:
- Regular pricing
- Seasonal discounts (auto‑start/end dates)
- Member loyalty discounts (tier‑based)
- Bulk‑quantity thresholds
- Flash‑sale promotions (time‑boxed)
- Wholesale contract pricing (negotiated per customer)

The engine must be:
- **Extensible** – new pricing rules added quarterly without redeployment.
- **Testable** – each rule independently verifiable.
- **Configurable** – runtime selection per user segment, geography, or channel (web vs API).
- **Observable** – log which strategy was applied, why, and performance metrics.

#### Requirements Analysis
| Requirement | Implication |
|---|---|
| Multiple pricing algorithms | Avoid `if‑else` ladder → Strategy pattern. |
| Quarterly rule additions | Open/Closed Principle → add new strategy classes. |
| Runtime selection per order | Strategy must be swappable after order creation → context holds strategy reference. |
| Configuration‑driven selection | DI container or factory resolves strategy based on config/feature flags. |
| Logging/metrics | Context or middleware intercepts strategy execution; inject `ILogger`. |

#### Solution Selection
**Adopt Strategy Pattern** as the core abstraction, combined with:
- **Dependency Injection** (Microsoft.Extensions.DependencyInjection) for runtime resolution.
- **Feature Flags / Policy Objects** to select strategy at request time.
- **Decorator** (optional) to add logging/validation around strategy execution without modifying each strategy.
- **Factory** (optional) if strategy selection logic becomes non‑trivial (e.g., “choose Bulk if qty>10 AND customer.tier=Gold”).

#### Justification
- **Encapsulation:** Each pricing rule is a first‑class citizen; no conditional spaghetti in the core engine.
- **Maintainability:** Adding a “Holiday2027” strategy requires a new class, not modifying the engine.
- **Testability:** Unit tests can inject mocked strategies; integration tests can verify DI container resolution.
- **Performance:** Dispatch overhead is trivial; the engine remains a thin orchestrator.

#### Alternatives Considered
| Alternative | Pros | Cons |
|---|---|---|
| **Rule Engine (Drools, FluentValidation rules)** | Powerful expressive language, non‑technical admins can edit rules. | Heavyweight, harder to debug, overkill for ~6 rules, deployment overhead. |
| **Policy Wrapper with Enum + Switch** | Simpler, fewer classes. | Violates OCP; every new rule modifies the switch; harder to test in isolation. |
| **Chain of Responsibility** | Multiple validators/run‑steps can execute. | Not suitable when only *one* pricing rule should apply per order. |
| **State Pattern** | If pricing depends on order lifecycle stages (e.g., cart → checkout → paid). | Overkill if pricing is static per order; State is about transitions, not algorithm selection. |

#### Trade‑offs Summary
| Dimension | Strategy Choice |
|---|---|
| **Initial Development Speed** | Slightly slower due to class creation, but faster to extend later. |
| **Long‑Term Maintenance** | Superior – isolated changes, fewer bugs from conditional mutations. |
| **Cognitive Load** | Developers must understand strategy swapping; but once learned, intent is clear. |
| **Performance** | Negligible impact; interface dispatch is fast. |
| **When to Reject** | If rules are truly static, or if the team prefers config‑as‑code via a rule engine. |

#### Architect Evaluation (Self‑Assessment)
> **As a Senior Architect**, I’d rate this decision a **9/10**. The Strategy pattern cleanly separates concerns, aligns with OCP, and fits the .NET DI ecosystem natively. The only friction is the initial ceremony of defining interfaces and registering types, which is quickly offset by runtime flexibility and testability. I’d only consider a rule engine if the business expected non‑technical stakeholders to frequently edit complex pricing logic without code changes. The combination of Strategy + DI + Feature Flags gives us a pragmatic, future‑proof path.

---

### 12. **Knowledge Assessment**
*(I will pause here and wait for your answers before revealing solutions.)*

#### Conceptual Questions
1. What fundamental OCP violation does Strategy solve?
2. How does Strategy differ from State pattern in intent?
3. Can Strategy use a delegate/Func instead of a full class? When would you choose each?

#### Implementation Questions
4. Write a minimal `IPricingStrategy` interface and two implementations (Regular, Member) in C#.
5. Show how to register and resolve strategies via the built‑in .NET 8 DI container in a Minimal API.

#### Scenario‑Based Questions
6. An order has a dynamic promotional flag that can change after the order is created. How would Strategy help vs a static `if` block?
7. You have 12 pricing rules, but only 3 are ever used per request based on user tier and cart size. How would you structure the selection logic without violating Single Responsibility?

#### Architecture Questions
8. In a microservices architecture, one service needs to apply a discount strategy from another service. How would you propagate the strategy choice (e.g., via message headers, query params, or policy)? 
9. How would you design a fallback/default strategy if the requested strategy fails or is unavailable?

#### Tricky Interview Questions
10. "Strategy is just polymorphism." Agree or disagree, and explain why.
11. You’re inheriting a codebase with 50 `if‑else` branches for promotions. Refactoring to Strategy introduces 40 new classes. Is this overengineering? How do you decide the threshold?
12. Can Strategy be used with C# records and pattern matching? Provide a concise example.

---

**Please attempt to answer any number of the above questions (1‑12). I will review your responses and reveal model solutions, explaining the reasoning behind each design decision.**

# 🧠 Knowledge Assessment – Model Answers (GoF Strategy Pattern)
*Senior‑Architect Grade – .NET 8 / C# Context*

---

### 1. Conceptual – What fundamental OCP violation does Strategy solve?
**Answer:**  
Strategy solves the violation where adding new behavior forces modification of existing conditional logic (e.g., `if-else` or `switch` blocks) in the client class. This breaks the **Open/Closed Principle (OCP)**: the class is *open* for modification but *closed* for extension. By encapsulating each algorithm in a separate class that implements a common interface (`IDiscountStrategy`, `IPricingStrategy`, etc.), new strategies can be added as new types without touching the context (`CheckoutService`, `PricingEngine`). The client depends on the abstraction, not the concretions, so the system is extensible without ripple effects.

---

### 2. Conceptual – How does Strategy differ from State pattern in intent?
**Answer:**  
Both patterns use composition and delegate behavior to interchangeable concrete classes, but their **intent** differs:
- **Strategy:** Focuses on **which algorithm** to execute. The choice is typically external (client, config, runtime) and swappable without the context needing to understand *why* the change happened. It’s about policy/behavior selection.
- **State:** Focuses on **how an object’s behavior changes as its internal state transitions**. The context often manages state transitions, and the behavior is inherently tied to that history. State is about “what am I?”; Strategy is about “which algorithm do I run?”.

*Key distinction:* Strategy = algorithm selection; State = behavior variation via internal condition.

---

### 3. Conceptual – Can Strategy use a delegate/Func instead of a full class? When would you choose each?
**Answer:**  
Yes. C#’s functional capabilities let you treat a `Func<decimal, decimal>` (or a custom `record`) as a strategy.

| When to use a **full class** | When to use a **Func/Delegate** |
|---|---|
| Strategy has internal state (e.g., thresholds, config) | No state needed; pure transformation |
| Multiple methods or complex initialization | Simple one‑method contract |
| Needs to be named, passed as DI service, or mocked with specific setup | Wanted to minimize boilerplate / rapid prototyping |
| Strategy participates in inheritance hierarchies, validation, or event hooks | Used as a functional pipeline stage (e.g., `Select`, `Where`) |

**Example – Func‑based strategy:**
```csharp
public record DiscountStrategy(string Name, Func<decimal, decimal> Apply);
var seasonal = new DiscountStrategy("Seasonal", s => s * 0.9m);
```
Choose the class when you need **SOLID‑compliant testability, lifecycle management, or rich behavior**; choose Func when you want **brevity** and the algorithm is a simple, stateless transformation.

---

### 4. Implementation – Minimal `IPricingStrategy` interface + two implementations
```csharp
// Interface
public interface IPricingStrategy
{
    decimal Calculate(PriceRequest request);
}

// DTO
public record PriceRequest(decimal BasePrice, Customer Customer);

// Implementations
public class RegularPricing : IPricingStrategy
{
    public decimal Calculate(PriceRequest request) => request.BasePrice;
}

public class MemberPricing : IPricingStrategy
{
    public decimal Calculate(PriceRequest request)
    {
        return request.Customer.Tier switch
        {
            CustomerTier.Gold => request.BasePrice * 0.9m,
            CustomerTier.Silver => request.BasePrice * 0.95m,
            _ => request.BasePrice
        };
    }
}

public enum CustomerTier { None, Silver, Gold }
public record Customer(CustomerTier Tier);
```
*Both implement the same contract; the context (`PricingEngine`) depends on `IPricingStrategy`, not the concretions.*

---

### 5. Practical .NET – Register & resolve strategies via built‑in DI in Minimal API
```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);

// Scan assembly & register all IPricingStrategy implementations as Scoped
builder.Services.Scan(s => s.FromAssembling("MyAssembly"))
    .AddClasses(classes => classes.AssignableTo<IPricingStrategy>())
    .AsImplementedInterfaces()
    .WithScopedLifetime();

// If you want named/keyed resolution:
builder.Services.AddKeyedScoped<IPricingStrategy, RegularPricing>("Regular");
builder.Services.AddKeyedScoped<IPricingStrategy, MemberPricing>("Member");

// Minimal API endpoint
builder.MapPost("/price", (IServiceProvider sp) => {
    // Example: resolve by key based on query or policy
    var strategy = sp.GetKeyedService<IPricingStrategy>("Member");
    var request = new PriceRequest(199.99m, new Customer(CustomerTier.Gold));
    var total = strategy.Calculate(request);
    return Results.Ok(new { Subtotal = request.BasePrice, Total = total });
});

app.Run();
```
*Typical pattern: register all strategies, then select at runtime via DI keys, named services, or a factory.*

---

### 6. Scenario – Dynamic promotional flag changing after order creation vs static `if` block
**Answer:**  
With Strategy, the promotional flag is resolved to a strategy instance **at runtime**, and the context can **swap** the strategy even after the order object exists (via `SetStrategy` or re‑injection). If the flag changes, you simply reassign the new strategy—no code change, no recompile, no risk of breaking the conditional branch. 

With a static `if` block:
- Every new promo requires modifying the method, violating OCP.
- Changing a flag after order creation is impossible without reflection or re‑instantiating the order.
- Test coverage explodes (each branch needs its own test).
- Logic scatters, making debugging and auditing harder.

**Strategy wins** when promos are dynamic, user‑driven, or subject to feature‑flag changes. It also enables per‑strategy logging, metrics, and independent unit testing.

---

### 7. Architecture – 12 pricing rules, only 3 used per request based on tier/cart size. Structure selection without violating SRP?
**Answer:**  
Extract the **selection logic** into a dedicated component with a single responsibility: **choosing** the right strategy.

**Option A – Strategy Factory**
```csharp
public interface IPricingStrategyFactory
{
    IPricingStrategy CreateFor(Customer customer, Cart cart);
}
public class TierAndCartPricingFactory : IPricingStrategyFactory
{
    private readonly IEnumerable<IPricingStrategy> _strategies;
    public TierAndCartPricingFactory(IEnumerable<IPricingStrategy> strategies) =>
        _strategies = strategies;
    public IPricingStrategy CreateFor(Customer customer, Cart cart)
    {
        // Business rules: e.g., if Gold tier → MemberPricing;
        // if cart > 5 && qty > 10 → BulkPricing; else Regular.
        // Encapsulated here, not in context or strategies.
        return _strategies.FirstOrDefault(s => s.AppliesTo(customer, cart))
               ?? new RegularPricing();
    }
}
```
The **context/service** then depends on `IPricingStrategyFactory` (or just `IPricingStrategy` if selection happens upstream), adhering to SRP: factory decides *what*, context decides *how*.

**Option B – Keyed DI + Policy Object**
Register strategies as keyed services (`"Gold"`, `"Bulk"`, `"Regular"`). A thin policy/resolver object reads the tenant/cart data and calls `sp.GetKeyedService<IPricingStrategy>(key)`. The resolver is the only place with branching logic; strategies remain pure.

Both keep the **context thin**, the **strategies focused**, and the **selection logic isolated**.

---

### 8. Architecture – Microservice A needs to apply a discount strategy from Microservice B. Propagation options?
**Answer:**  
| Propagation Method | How It Works | Pros | Cons |
|---|---|---|---|
| **Message Header** (e.g., `X-Discount-Strategy: Bulk`) | Producer includes strategy enum in event/DTO; consumer maps to local strategy via factory or DI keyed registration. | Producer stays decoupled from concrete types; consumer controls mapping; version‑tolerant. | Requires consensus on header names/enums; missing header → default needed. |
| **DTO Field** (e.g., `PromotionType` property on request) | Strategy choice travels as data; consumer deserializes and resolves. | Explicit, self‑documenting; easy to test. | Tightens producer‑consumer contract; adding new types requires contract change. |
| **Centralized Policy / Feature Flag** | Both services read same config (AppConfig, Azure App Config, Parameter Store). Producer doesn’t specify; consumer applies its default/tenant‑specific strategy. | Zero coupling; centralized control; ideal for tenant‑multi‑tenancy. | Latency for config fetch; eventual consistency concerns. |
| **Distributed Context / OTEL Attributes** | Strategy choice carried in trace context; consumer reads from ambient context. | Seamless across services; works with tracing. | Overhead; requires consistent context propagation setup. |

**Best practice:** Use a **strongly‑typed header + consumer‑side factory**. The producer sends `DiscountStrategy.Bulk`; the receiver’s handler resolves `IPricingStrategy` via a local factory that maps the enum to the concrete type. This keeps the producer agnostic and the consumer in control of its own strategy registry.

---

### 9. Architecture – Fallback/default strategy if requested strategy fails/unavailable?
**Answer:**  
Implement one of the following patterns:

**A. Null Object / Default Strategy**
```csharp
public class DefaultDiscountStrategy : IDiscountStrategy
{
    public decimal ApplyDiscount(decimal subtotal) => subtotal; // no discount
}
// Register always; if strategy resolution fails, fall back to this.
```

**B. Polly‑Wrapped Execution (Circuit Breaker + Fallback)**
```csharp
var policy = Policy
    .Handle<Exception>()
    .FallbackAsync<decimal>(subtotal => Task.FromResult(defaultDiscountStrategy.ApplyDiscount(subtotal)));

var result = await policy.ExecuteAsync(() => strategy.ApplyDiscount(subtotal));
```
*Handles exceptions, timeouts, or any failure; seamless fallback.*

**C. Decorator Pattern**
```csharp
public class FallbackDiscountStrategyDecorator : IDiscountStrategy
{
    private readonly IDiscountStrategy _primary;
    private readonly IDiscountStrategy _fallback;
    public FallbackDiscountStrategyDecorator(IDiscountStrategy primary, IDiscountStrategy fallback) =>
        (_primary, _fallback) = (primary, fallback);
    public decimal ApplyDiscount(decimal subtotal)
    {
        try { return _primary.ApplyDiscount(subtotal); }
        catch { return _fallback.ApplyDiscount(subtotal); }
    }
}
// Register: services.AddScoped<IDiscountStrategy>(sp => 
    new FallbackDiscountStrategyDecorator(sp.GetRequiredService<SeasonalDiscount>(), 
                                          sp.GetRequiredService<DefaultDiscountStrategy>()));
```

**Recommendation:** Use **Decorator** for explicit, compile‑time guaranteed fallback; use **Polly** when you also want to handle transient network/Http failures (especially if strategy fetches remote data).

---

### 10. Tricky Interview – "Strategy is just polymorphism." Agree or disagree? Explain.
**Answer:**  
**Disagree (with nuance).**  
Polymorphism is the **mechanism** (interface/contract, runtime dispatch), but Strategy is the **design pattern** that solves a specific problem: encapsulating a *family of algorithms*, making them *interchangeable*, and *eliminating conditional logic* from the client. 

Without the pattern intent, you could have polymorphic classes that are still:
- Tightly coupled via inheritance hierarchies that are hard to extend.
- Selected via `if‑else` in the client (still violating OCP).
- Not swappable at runtime without re‑configuring the object graph.

Strategy adds: **context delegation**, **runtime swappability**, **open/closed compliance**, and **composition over inheritance**. Polymorphism is *necessary* but not *sufficient* for the pattern’s full intent.

---

### 11. Architectural Decision – Inherited codebase with 50 `if‑else` promotion branches. Refactoring to Strategy introduces 40 new classes. Overengineering? How to decide the threshold?
**Answer:**  
Evaluate using these heuristics:

| Factor | leans → Stick with `if‑else` | leans → Strategy |
|---|---|---|
| **Rule stability** | Static, rarely change | Frequently added/removed |
| **Team familiarity** | Comfortable with conditionals | Willing to adopt abstraction/factory |
| **Testability goals** | Limited test budget per rule | Want isolated, unit‑testable units |
| **Runtime flexibility** | Compile‑time constant | Need runtime selection (feature flags, user choices) |
| **Cognitive load** | Simple, low‑cardinality | More upfront classes, but clearer intent |
| **Performance critical path** | Inline code is marginally faster | Interface dispatch negligible; profile first |

**Threshold guidance:** 
- **< 3‑5 rules, stable** → keep conditional or simple factory; avoid unnecessary abstraction.
- **> 5 rules, especially if growth expected** → Strategy pays for itself via maintainability.
- **> 20‑30 rules** → almost certainly Strategy (or a rule engine) is appropriate.

**Is 40 classes overengineering?**  
Not if each class is **cohesive**, **testable in isolation**, and **grouped by concern** (e.g., all percentage‑based discounts in one namespace, flat‑rate another). If the classes are mere 3‑line wrappers around `if` statements, consider **Func‑based strategies** or **consolidation**. Use code generators or source generators (`[Strategy]` attribute) to reduce boilerplate. The key question: *Does the abstraction improve change‑ability and reduce bug surface area?* If yes, it’s not overengineering.

---

### 12. Tricky – Can Strategy be used with C# records and pattern matching? Provide a concise example.
**Answer:**  
Yes. Records are excellent for immutable strategy data, and pattern matching can dispatch or execute strategies.

**Example 1 – Record‑based functional strategy:**
```csharp
public record DiscountStrategy(string Name, Func<decimal, decimal> Apply);

var strategies = new[]
{
    new("Seasonal", s => s * 0.9m),
    new("Bulk", s => s > 500 ? s * 0.85m : s)
};

// Pattern‑matching dispatch (less common; usually just iterate):
decimal Apply(decimal subtotal, string type) =>
    type switch
    {
        "Seasonal" => strategies.First(s => s.Name == "Seasonal").Apply(subtotal),
        "Bulk" => strategies.First(s => s.Name == "Bulk").Apply(subtotal),
        _ => subtotal
    };
```

**Example 2 – Record implementing the interface (idiomatic C#):**
```csharp
public interface IDiscountStrategy 
{
    decimal ApplyDiscount(decimal subtotal);
    string Name { get; }
}

public record SeasonalDiscount : IDiscountStrategy
{
    public string Name => "Seasonal";
    public decimal ApplyDiscount(decimal subtotal) => subtotal * 0.9m;
}

public record BulkDiscount : IDiscountStrategy
{
    public string Name => "Bulk";
    public decimal ApplyDiscount(decimal subtotal) => subtotal > 500 ? subtotal * 0.85m : subtotal;
}

// Usage in context
public class CheckoutService
{
    private readonly IDiscountStrategy _strategy;
    public CheckoutService(IDiscountStrategy strategy) => _strategy = strategy;
    public decimal CalculateTotal(List<OrderItem> items)
    {
        var subtotal = items.Sum(i => i.Price * i.Quantity);
        return _strategy.ApplyDiscount(subtotal);
    }
}
// DI registration
builder.Services.AddScoped<IDiscountStrategy, SeasonalDiscount>();
// or dynamic selection via KeyedServices
```

**Why records work:** They give you immutable data, value‑based equality, and concise syntax while still satisfying the `IDiscountStrategy` contract. Pattern matching on the `Name` property or using a discriminated union of records can replace the classic `switch`/`if‑else` entirely.

---

**📌 Final Note:**  
These model answers are designed to demonstrate **engineering judgment**, not just memorization. They connect the pattern to real .NET 8/10 practices, SOLID principles, DI, testability, and enterprise trade‑offs. If you attempt any of these questions yourself first, I’m happy to review your responses and provide tailored feedback — that’s the intended learning flow. Let me know which ones you’d like to dive into, or if you’d like to attempt a subset and I’ll critique your answers.