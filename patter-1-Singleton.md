## Pattern Name Validation ✅

- **Pattern Name:** `Singleton pattern`
- **GoF Validity:** ✅ Confirmed as one of the original 23 GoF patterns
- **Category:** `Creational`
- **Intent:** Ensure a class has only one instance and provide a global point of access to it.
- **AKA:** SingleInstance, SingleTon (note: not a typo, "Ton" refers to sound/unit, but commonly miscapitalized)

---

## 1. Pattern Overview

| Aspect | Details |
|--------|---------|
| **GoF Definition** | "Ensure a class has only one instance, and provide a global point of access to it." |
| **Category** | Creational (object creation mechanism) |
| **Intent** | Control instantiation, limit concurrent instances, provide global access |
| **Motivation** | • Expensive resources (DB connections, file handles, configuration) shared across app<br>• Coordination point (e.g., logging, caching, service factory)<br>• Avoid scattering object creation throughout the codebase |
| **Characteristics** | - Single instance lifetime (typically application domain)<br> - Thread‑safe creation (historically a challenge)<br> - Global access via static method/property<br> - Often combined with DI containers in modern .NET |
| **When NOT to use** | - When multiple instances are required (testing, concurrent processing)<br> - When statefulness per‑request is needed<br> - As a substitute for proper dependency injection |

---

## 2. Problem First

### Business Problem
In an enterprise retail system, you need a **`PriceCalculator`** that reads pricing rules from a single config source, applies discounts, and caches results. The calculator must be accessible from controllers, services, and background workers without passing it explicitly everywhere.

### Naïve Implementation
```csharp
public class PriceCalculator
{
    private static PriceCalculator _instance;
    public static PriceCalculator Get()
    {
        if (_instance == null) _instance = new PriceCalculator();
        return _instance;
    }
    // ... pricing logic
}
```
### Limitations / Design Smells
| Issue | Description |
|-------|-------------|
| **Thread safety** | Two threads can pass the `null` check and create two instances. |
| **Serialization / Deserialization** | New object created, breaking the singleton contract. |
| **Unit Testing** | Global state leaks between tests; hard to mock/substitute. |
| **Inheritance** | Sealed class prevents extension; static instance limits polymorphic behavior. |
| **Scoped Lifetime** | In web apps, a single instance lives for the app domain, not per‑request, causing stale data. |

### When to Use the Pattern
- Truly shared, stateless, or global‑state resources (logging, config, connection pools, caching).
- When the cost of creating the instance is high and it’s never needed simultaneously in multiple independent contexts.
- In combination with modern DI (scoped singleton) or when the lifecycle matches the application lifetime.

---

## 3. Visual Architecture

### UML Class Diagram
```mermaid
classDiagram
    class Singleton~T~ {
        +static T Instance { get; }
        -Singleton() { }
        +static T Create()
    }
    class Client {
        +UseSingleton()
    }
    Client --> Singleton : uses Instance
```
*Generic Singleton pattern UML*

### Sequence Diagram
```mermaid
sequenceDiagram
    participant C as Client
    participant S as Singleton
    C->>S: Request Instance
    S->>S: Check static instance
    alt Not created
        S->>S: Create instance (lock/sync)
    end
    S--C: Return instance
```
*Singleton creation flow*

### Participants & Responsibilities
| Participant | Responsibility |
|-------------|----------------|
| **Singleton** | - Private constructor<br> - Static creation mechanism<br> - Thread‑safe instance management<br> - Global access point |
| **Client** | - Request instance via static property/method<br> - Use instance without knowing creation logic |

### Execution Flow
1. Client calls `Singleton.Instance` (or `Singleton.Get()`).
2. Static check: if `_instance == null`, acquire lock/create instance.
3. Return cached instance for all subsequent calls.

---

## 4. C# Implementation

### Basic (Pre‑.NET Core)
```csharp
public sealed class BasicSingleton
{
    private static BasicSingleton _instance;
    private static readonly object _lock = new();

    private BasicSingleton() { }

    public static BasicSingleton Instance
    {
        get
        {
            lock (_lock)
            {
                if (_instance == null) _instance = new BasicSingleton();
                return _instance;
            }
        }
    }
}
```

### Modern C# (`Lazy<T>` + Thread Safety)
```csharp
public sealed class ModernSingleton
{
    private static readonly Lazy<ModernSingleton> _instance =
        new(() => new ModernSingleton(), LazyThreadingMode.ExecutionAndPublication);

    private ModernSingleton() { }

    public static ModernSingleton Instance => _instance.Value;
}
```

### Async‑Safe, ValueTask‑Friendly
```csharp
public sealed class AsyncSingleton
{
    private static readonly Lazy<AsyncSingleton> _lazy =
        new Lazy<AsyncSingleton>(() => new AsyncSingleton(), LazyThreadSafetyMode.ExecutionAndPublication);

    public static AsyncSingleton Value => _lazy.Value;

    // Prevent external instantiation
    private AsyncSingleton() { }
}
```

### Collaboration & Execution Example
```csharp
// Program.cs
var instance1 = ModernSingleton.Instance;
var instance2 = ModernSingleton.Instance;
Console.WriteLine(instance1 == instance2); // True — same reference
```

---

## 5. Enterprise Use Cases

### 🛠️ Use Case 1: Application‑Wide Configuration
| Aspect | Details |
|--------|---------|
| **Requirement** | Single source of truth for connection strings, feature flags, and pricing rules across microservices. |
| **Implementation** | `ConfigManager` as Singleton, loaded at startup from Azure App Configuration. |
| **Code Sketch** |
```csharp
public sealed class ConfigManager
{
    private static readonly Lazy<ConfigManager> _lazy = new(() => new ConfigManager());
    public string ConnectionString { get; }
    private ConfigManager() 
    { 
        ConnectionString = Environment.GetEnvironmentVariable("SQL_CONN")!; 
    }
    public static ConfigManager Instance => _lazy.Value;
}
```
| **Alternatives** | DI with `IConfiguration` (preferred), `Options` pattern. |
| **Trade‑offs** | ✅ Global access, ✅ Lazy‑loaded<br>⚠️ Harder to test, ⚠️ Violates “one‑instance‑per‑request” in web APIs. |

### 🛠️ Use Case 2: Thread‑Safe Message Queue Client
| Aspect | Details |
|--------|---------|
| **Requirement** | Single `AzureServiceBusClient` instance shared across producers/consumers to avoid connection thrashing. |
| **Implementation** | `BusClientSingleton` wraps `AzureServiceBusClient` with `Lazy` and exponential back‑off. |
| **Code Sketch** |
```csharp
public sealed class BusClientSingleton
{
    private static readonly Lazy<BusClientSingleton> _lazy = 
        new Lazy<BusClientSingleton>(CreateClient, LazyThreadSafetyMode.ExecutionAndPublication);
    private static BusClientSingleton CreateClient()
    {
        var client = new ServiceBusClient(Configuration["ServiceBusConnectionString"]);
        return new BusClientSingleton(client);
    }
    private readonly ServiceBusClient _client;
    private BusClientSingleton(ServiceBusClient client) => _client = client;
    public ServiceBusClient Client => _client;
    public static BusClientSingleton Instance => _lazy.Value;
}
```
| **Alternatives** | Centralized service factory, `IServiceBusClient` scoped per‑operation. |
| **Trade‑offs** | ✅ Connection pooling, ✅ Thread safety<br>⚠️ Global error state, ⚠️ Not suitable for partitioned topics. |

### 🛠️ Use Case 3: Pricing Cache (Read‑Only, Expensive to Build)
| Aspect | Details |
|--------|---------|
| **Requirement** | Pre‑compute price tables at app start; serve read‑only lookups in checkout. |
| **Implementation** | `PricingCache` Singleton populated via `IHostedService` on startup. |
| **Code Sketch** |
```csharp
public sealed class PricingCache : IHostedService
{
    private static readonly Lazy<ConcurrentDictionary<string, decimal>> _cache = 
        new Lazy<ConcurrentDictionary<string, decimal>>(InitCache);
    private static ConcurrentDictionary<string, decimal> InitCache()
    {
        // Simulate expensive DB call
        return new ConcurrentDictionary<string, decimal>
        {
            ["T-Shirt"] = 19.99m,
            ["Jeans"] = 45.50m
        };
    }
    public static ConcurrentDictionary<string, decimal> Instance => _cache.Value;

    public Task StartAsync(CancellationToken ct) => Task.CompletedTask;
    public Task StopAsync(CancellationToken ct) => Task.CompletedTask;
}
```
| **Alternatives** | Distributed cache (Redis), per‑request caching with `IMemoryCache`. |
| **Trade‑offs** | ✅ Single build cost, ✅ Fast reads<br>⚠️ Stale data if rules change, ⚠️ Not suitable for per‑tenant pricing. |

---

## 6. Practical .NET Application

### Project Structure (Minimal API)
```
SingletonDemo/
├─ SingletonDemo.csproj
├─ Program.cs
├─ Singletons/
│  └─ ModernSingleton.cs
├─ Services/
│  └─ PricingService.cs
├─ Models/
│  └─ PriceQuote.cs
├─ Interfaces/
│  └─ ISingletonService.cs
└─ Extensions/
   └─ ServiceCollectionExtensions.cs
```

### Interfaces & Registration
```csharp
// Interfaces/ISingletonService.cs
public interface ISingletonService
{
    string GetIdentifyingInfo();
}

// Singletons/ModernSingleton.cs
public sealed class ModernSingleton : ISingletonService
{
    private static readonly Lazy<ModernSingleton> _lazy = new(() => new ModernSingleton());
    private ModernSingleton() { }
    public static ModernSingleton Instance => _lazy.Value;
    public string GetIdentifyingInfo() => $"Hash: {Guid.NewGuid().ToString()..Substring(0,8)}";
}
```

### ASP.NET Core DI Integration
```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);

// Modern Singleton as SINGLETON (app‑wide)
builder.Services.AddSingleton<ISingletonService>(sp => ModernSingleton.Instance);

// Alternatively, use built‑in DI singleton
// builder.Services.AddSingleton<ModernSingleton>();

var app = builder.Build();
app.MapGet("/info", () => 
{
    var svc = app.Services.GetRequiredService<ISingletonService>();
    return new { service = svc.GetType().Name, info = svc.GetIdentifyingInfo() };
});
app.Run();
```

### Configuration & Logging
```csharp
// Add logging automatically via built‑in ILogger
// Use IOptions for any config that might change; keep Singleton for truly static state.

// Error handling: wrap Singleton access in try/catch or validate on startup.
```

### Executable Example (Full `Program.cs`)
```csharp
using Microsoft.Extensions.DependencyInjection;

var builder = WebApplication.CreateBuilder(args);

// Register Singleton via Lazy pattern
builder.Services.AddSingleton<ISingletonService>(sp => 
{
    var instance = ModernSingleton.Instance;
    return instance;
});

var app = builder.Build();

app.MapGet("/", (ISingletonService svc) => 
    $"Singleton Demo: {svc.GetIdentifyingInfo()}");

app.MapGet("/health", () => "OK");

app.Run();
```

---

## 7. SOLID and Design Principles

| Principle | Relation to Singleton |
|-----------|----------------------|
| **S – Single Responsibility** | Singleton focuses on *instance control*; business logic should be separated. Violation when too much state/behavior is crammed into the singleton. |
| **O – Open/Closed** | Singleton classes are typically `sealed`, making extension hard. Use interface + singleton implementation to stay open for extension. |
| **L – Liskov Substitution** | Substituting a concrete singleton for an interface is fine *if* the contract holds. Breaking state expectations violates LSP. |
| **I – Interface Segregation** | Prefer small, focused interfaces (`ISingletonService`) over a monolithic singleton that does everything. |
| **D – Dependency Inversion** | Depend on abstractions, not concrete singletons. Register via DI container; this inverts control and improves testability. |

### Benefits When Respected
- **SRP**: Creation logic separated from business logic.
- **DIP**: DI container manages lifetime; code depends on `ISingletonService`, not `ModernSingleton`.
- **TST**: Easier to substitute with mock/stub.

### Possible Violations & Fixes
| Violation | Fix |
|-----------|-----|
| God object – Singleton holds too much state | Extract state into separate services; keep singleton minimal (e.g., just a factory or config holder). |
| Hard‑coded dependency on concrete type | Always register via interface; use DI. |
| Per‑request misuse in web apps | Use `AddScoped()` or `AddTransient()` instead; or use `AsyncLocal` + singleton for request‑scoped data. |

---

## 8. Unit Testing

### Test Setup (xUnit + Moq + FluentAssertions)
```csharp
using Xunit;
using Moq;
using FluentAssertions;
using SingletonDemo.Services;
using SingletonDemo.Singletons;

public class SingletonTests
{
    [Fact]
    public void SameInstance_ReturnsTrue()
    {
        // Arrange & Act
        var s1 = ModernSingleton.Instance;
        var s2 = ModernSingleton.Instance;

        // Assert
        s1.Should().BeSameAs(s2); // Moq/FluentAssertions extension
    }

    [Fact]
    public void SingletonImplementsInterface()
    {
        var svc = ModernSingleton.Instance;
        svc.Should().BeAssignableTo<ISingletonService>();
    }

    [Fact]
    public void CanBeReplacedByMockInDI()
    {
        // This tests DI substitution, not the singleton itself
        var mock = new Mock<ISingletonService>();
        mock.Setup(x => x.GetIdentifyingInfo()).Returns("mocked");
        
        // When registered as Scoped/Singleton in test host...
        // Assert
        mock.Object.GetIdentifyingInfo().Should().Be("mocked");
    }
}
```

### Test Considerations
| Concern | Strategy |
|---------|----------|
| **Global state leakage** | Reset static fields in `Initialize`/`Dispose` or use `AsyncLocal`. |
| **Thread‑race tests** | Use `ConcurrentBag` or stress‑test `Instance` access across many threads. |
| **Serialization edge case** | Test that after `BinaryFormatter`/`System.Text.Json` round‑trip, the instance count remains 1 (or document that serialization breaks the contract). |
| **DI‑aware testing** | Register singleton via DI in `WebApplicationFactory`; inject `ISingletonService` into tests. |

---

## 9. Advantages and Trade-offs

| Dimension | Assessment |
|-----------|------------|
| **Complexity** | Low – small code footprint, but thread‑safety logic adds modest complexity. |
| **Performance** | O(1) access after initialization; lazy init adds negligible overhead. |
| **Scalability** | ✅ Excellent for shared resources (caches, configs). ❌ Bottleneck if singleton holds mutable global state under high concurrency. |
| **Maintainability** | ✅ Centralized control point. ⚠️ Can become a “god class” if not bounded. |
| **Disadvantages** | - Hidden dependencies (global access is convenient but hard to track).<br>- Testing friction without DI.<br>- Serialization/inheritance limitations.<br>- Inappropriate for per‑request state. |
| **Simpler Alternatives** | - **Static class** if no state needed (`static Utility { }`).<br> - **Scoped DI** for per‑request lifetime.<br> - **`IServiceScopeFactory`** for short‑lived services.<br> - **Built‑in .NET caching** (`IMemoryCache`) for read‑only data. |

---

## 10. Pattern Comparison

| Pattern | Singleton | Factory Method | Abstract Factory | Prototype |
|---------|-----------|----------------|------------------|-----------|
| **Category** | Creational | Creational | Creational | Creational |
| **Core Goal** | One instance, global access | Delegate object creation | Delegate family creation | Clone existing instance |
| **Instance Count** | 1 (app‑wide) | 0 or many (client decides) | 0 or many (families) | 1 per clone, but controllable |
| **When to Choose** | Global config, logger, DB pool | Object creation needs flexibility, polymorphism | Multiple related object families | Creating objects is expensive; cloning is cheap |
| **Key Difference** | Enforces *exactly one*; restricts client choice. | *Lets client choose*; may produce many instances. | *Creates families*; often works with factories. | *Copy* existing object; state may differ. |
| **Misconception** | “Singleton = static class.”<br>Static classes can’t implement interfaces, hold state via Shared members, or be mocked easily. | “Factory always returns new instance.”<br>Factories can return cached or singleton instances too. | “Abstract Factory = Singleton.”<br>Abstract Factory can be instantiated multiple times; it’s a factory *pattern*, not a single instance. |
| **Selection Criteria** | Need *one* shared, state‑less (or carefully‑scoped) resource across the app. | Need to decouple creation logic, support polymorphism. | Need to create families of related objects without coupling to concrete classes. | Object creation is expensive; you already have a valid instance to copy. |

---

## 11. Architecture Decision Scenario

### 🏢 Enterprise Problem
**Context:** A high‑throughput ASP.NET Core Web API handles order processing, pricing, and inventory updates. Multiple services (`OrderService`, `DiscountService`, `InventoryService`) need access to a **`PricingEngine`** that:
- Loads pricing rules from a database at startup.
- Caches computed prices in memory.
- Is read‑only after warm‑up.
- Must be shared across all HTTP requests and background workers.

**Requirements:**
1. Single instance for the app lifetime (no per‑request overhead).
2. Thread‑safe lazy initialization (rules loaded once).
3. Testable – should be replaceable with a mock/stub in unit tests.
4. DI‑friendly – register in ASP.NET Core container.
5. No global mutable state that could corrupt under concurrency.

### 🧐 Solution Evaluation

| Approach | Verdict |
|----------|---------|
| **Raw Static Singleton** (static field, `lock`) | ❌ Fails requirement 3 (hard to test), thread‑error‑prone, no DI integration. |
| **`Lazy<T>` + DI Container** | ✅ Meets all requirements. `services.AddSingleton<PricingEngine>()` creates one instance, container manages lifetime. |
| **`AddSingleton` of Concrete Class** | ✅ Simple, but couples code to concrete type. Better to register `IPricingEngine`. |
| **Scoped (`AddScoped`)** | ❌ Would create per‑request instance → redundant DB loads, inconsistent cache. |
| **Hybrid: Singleton Service + `IOptions` for mutable config** | ✅ Best of both: singleton for expensive engine, options for per‑request config changes. |

### 🎯 Chosen Solution
Register `PricingEngine` as a **Singleton** via the built‑in DI container, exposing `IPricingEngine` interface. Use `Lazy<T>` internally for lazy warm‑up. Configure startup rule‑loading via `IHostedService`. This satisfies:
- Single app‑wide instance.
- Thread‑safe lazy creation.
- Testable via mock `IPricingEngine`.
- Full DI integration, including `WebApplicationFactory` for integration tests.

### 📊 Alternatives & Trade‑offs
| Alternative | When to Choose |
|-------------|----------------|
| **Distributed Cache (Redis)** | If pricing rules need to be shared across multiple app instances / farm. |
| **`IMemoryCache` + `IHostedService`** | If you want expiration/refresh policies without a true singleton. |
| **Static Class with Shared State** | Only if the engine is truly stateless/no external dependencies, and testing isn’t a concern. |
| **Factory per‑request** | If pricing rules must be recomputed or vary per‑customer/promotion context. |

### ✅ Senior Architect Justification
> "We choose a DI‑controlled Singleton because the pricing engine is a **high‑cost, read‑only, app‑wide resource**. By exposing an interface and registering via `AddSingleton`, we get the performance benefit of a single instance while retaining testability, substitutability, and alignment with .NET idioms. The `Lazy<T>` inside ensures we don’t pay the initialization cost until first access, and the `IHostedService` pattern gives us control over startup sequencing. This avoids the pitfalls of a raw static singleton (testing friction, thread issues) and the waste of per‑request scoping."

---

## 12. Knowledge Assessment

### 📋 Conceptual Questions
1. What fundamental contract does the Singleton pattern enforce?  
2. How does the pattern differ from a static class in C#?  
3. In what scenario would a Singleton *violate* the Single Responsibility Principle?  

### 🛠️ Implementation Tasks
1. Write a thread‑safe Singleton using `Lazy<T>` that also implements `IDisposable`.  
2. Show how to register a Singleton via both the **old `services.AddSingleton<I, T>()`** and the **new **`services.AddSingleton<T>()`** (with factory) in .NET 8.  

### 🏛️ Architecture Scenario
You have an `OrderProcessingService` that uses a `DiscountCalculator` Singleton. During load testing, you notice stale discount values after a configuration change. Propose a mitigation strategy that retains the Singleton benefit but allows configuration refresh without restarting the app.

### 🧩 Tricky Interview Questions
1. "Can a Singleton be serialized and still remain a Singleton?"  
2. "How do you unit test a class that internally uses a Singleton without modifying its source?"  
3. "Is the `IServiceProvider` itself a Singleton in ASP.NET Core? Explain."  

### 🔄 Your Answers Welcome
Post your responses for any or all of the above. I’ll review them, provide feedback, and reveal model solutions **only after you’ve attempted them.**
## 🛠️ Knowledge Assessment – Fast‑Track Model Solutions

Below are the complete, documented answers to all 4 assessment questions, formatted for your architecture mastery notes.

---

### 1. Conceptual Question
**Q:** What fundamental contract does the Singleton pattern enforce? How does it differ from a static class in C#?

**A:** 
- **Fundamental Contract:** The Singleton pattern enforces that a class has **exactly one instance** in its lifetime and provides a **global point of access** to it. The instance is typically lazily created and thread‑safe. It supports interface implementation, inheritance (if not sealed), mocking, and lifetime control via DI containers.
- **Difference from Static Class:**
  | Aspect | Singleton | Static Class |
  |--------|-----------|--------------|
  | **Instance Control** | One instance, controllable via DI, lazy init, `Lazy<T>` | No instances; only static members |
  | **Interface Support** | Can implement interfaces → polymorphic, testable | Cannot implement interfaces |
  | **Inheritance** | Can be sealed or inherited (if designed) | Sealed implicitly; no inheritance |
  | **Mocking/Testing** | Can be mocked/substituted via DI | Hard to mock; global state leaks into tests |
  | **Lifecycle** | Configurable: transient, scoped, singleton | Lives for the entire app domain; cannot be scoped |
  | **State** | Can hold mutable instance state | State is shared static state only |
  | **Serialization** | Custom logic needed; can break singleton if not careful | Not applicable (no instance) |

> **Architect Takeaway:** Use a Singleton when you need a single, lazily‑created, interchangeable service (e.g., logger, config cache). Use a static class only for pure utility methods with no state and no need for testing/DI.

---

### 2. Implementation Question
**Q:** Write a thread‑safe Singleton using `Lazy<T>` that also implements `IDisposable`.

**A:** 
```csharp
public sealed class SingletonWithDispose : IDisposable
{
    // Lazy with execution + publication thread safety
    private static readonly Lazy<SingletonWithDispose> _lazy =
        new Lazy<SingletonWithDispose>(CreateSingleton, LazyThreadingMode.ExecutionAndPublication);

    private static SingletonWithDispose CreateSingleton()
    {
        return new SingletonWithDispose();
    }

    // Private constructor to prevent external instantiation
    private SingletonWithDispose() { }

    public static SingletonWithDispose Instance => _lazy.Value;

    // Example managed resource
    private readonly SomeDisposableResource _resource = new();

    public void Dispose()
    {
        // Dispose the underlying resource
        _resource?.Dispose();

        // Note: .NET's Lazy does not support re‑creation after dispose easily.
        // In practice, either do not dispose the Singleton, or use a scoped/multi‑instance approach.
    }
}
```
**Key Points:**
- `LazyThreadingMode.ExecutionAndPublication` ensures the instance is created once, thread‑safely, and the value is published atomically.
- `IDisposable` is implemented, but note: once disposed, the Singleton cannot be “re‑created” easily without redesign (commonly, singletons are **not** disposed in favor of app‑domain lifetime, or disposal is handled via `IHostedService`/app shutdown hooks).
- If true lifecycle control is needed, consider `AddScoped()`/`AddTransient()` via DI instead of the classic Singleton pattern.

---

### 3. Architecture Scenario Question
**Q:** You have an `OrderProcessingService` that uses a `DiscountCalculator` Singleton. During load testing, stale discount values appear after a config change. Propose a mitigation strategy that retains the Singleton benefit but allows config refresh without restart.

**A:** 
**Problem:** A true Singleton holds state for the app lifetime. If pricing rules change, the Singleton still serves stale values unless a refresh mechanism exists.

**Solution – “Singleton + Reloadable Config” Pattern:**
1. **Separate State from Behavior:** The Singleton holds the *calculation engine* (pure logic), but reads pricing data from an `IConfiguration` or `IMemoryCache` that can be refreshed.
2. **Use `IOptionsMonitor<T>`:** Register pricing rules as `Options<T>` and use `IOptionsMonitor` which automatically picks up config changes and notifies listeners.
3. **Cache with Invalidation:** Keep a `ConcurrentDictionary<string, decimal>` inside the Singleton, but wrap access with a version stamp or timestamp. On each request/compute, check if the cache version matches the config version; if not, rebuild.
4. **Explicit Refresh Endpoint/API:** Add an internal `Refresh()` method on the Singleton that re-reads the source (DB, Redis, app config). Call it via an admin endpoint or background trigger when config changes are detected.
5. **Hybrid Approach (Recommended):** 
   - Singleton holds the **engine** (expensive to build, stateless logic).
   - Pricing **data** lives in `IMemoryCache` with `AbsoluteExpirationRelativeToNow` + a `ChangeToken` (e.g., from Azure App Configuration or SQL change notifications).
   - When config updates, the cache auto-invalidation triggers, and the next compute uses fresh data—all without restarting the app.

**Code Sketch:**
```csharp
public sealed class DiscountCalculator : IDiscountCalculator
{
    private readonly IMemoryCache _cache;
    private readonly IConfiguration _cfg;
    private static readonly TimeSpan _cacheExpiration = TimeSpan.FromMinutes(5);

    public DiscountCalculator(IMemoryCache cache, IConfiguration cfg)
    {
        _cache = cache;
        _cfg = cfg;
        // Seed cache on first access or via IHostedService
    }

    public decimal GetPrice(string sku)
    {
        return _cache.GetOrCreate(sku, entry =>
        {
            entry.AbsoluteExpirationRelativeToNow = _cacheExpiration;
            // Optional: set ChangeToken from config provider
            return ComputePriceFromSource(sku);
        });
    }

    private decimal ComputePriceFromSource(string sku)
    {
        // Read from DB, service, or file
        return ...;
    }

    // Optional explicit refresh (e.g., called by background task on config change)
    public void Refresh() => _cache.Compact(_ => true); // forces next GetOrCreate to rebuild
}
```
**Why This Works:**
- **Singleton benefit:** One engine, shared logic, DI‑controlled lifetime.
- **Config refresh:** Cache/invalidation mechanism updates data without app restart.
- **Testability:** Mock `IMemoryCache` and `IConfiguration` independently.
- **Scalability:** In‑process cache is fast; change tokens can propagate from distributed config sources.

---

### 4. Tricky Interview Questions
**Q1:** Can a Singleton be serialized and still remain a Singleton? Why or why not?

**A:** 
- **Generally:** No, not automatically. Serialization/deserialization creates a **new instance**, breaking the singleton contract.
- **Why:** The deserializer instantiates a new object via the constructor or `FormatterServices.GetUninitializedObject`, bypassing the static instance check.
- **Workarounds:**
  - **`ISerializationCallbackReceiver`:** Implement `OnSerializing`/`OnDeserialized` to replace the new instance with the existing singleton: `Instance = this;` inside `OnDeserialized`.
  - **`NonSerialized` + custom `GetObjectData`:** Serialize a key, on deserialization look up the existing singleton.
  - **`System.Text.Json` custom converter:** Write/read the singleton’s hash/key, return cached instance.
  - **`FormatterServices`:** Use `GetUninitializedObject` + manually copy fields—rarely used and fragile.
- **Bottom Line:** Serialize *state* if needed, but the *instance reference* must be manually restored to preserve the Singleton contract.

---

**Q2:** How do you unit test a class that internally uses a Singleton without modifying its source?

**A:** 
- **Option A – Dependency Injection (Preferred):** Refactor the class to accept the singleton (or its interface) via constructor/parameter injection. Then register a mock/stub in the DI container during testing.
  ```csharp
  public class OrderProcessor
  {
      private readonly IDiscountCalculator _calc;
      public OrderProcessor(IDiscountCalculator calc) => _calc = calc;
  }
  // Test: var mock = new Mock<IDiscountCalculator>(); var svc = new ServicesProvider().AddSingleton(mock.Object); ...
  ```
- **Option B – `Nullable` / `AsyncLocal` Resetting:** If the singleton is static, you can reset its state in `TestClass.Initialize` or use `AsyncLocal<T>` to isolate context per test. *Not recommended for production code.*
- **Option C – External Configuration:** Use `System.Runtime.Serialization.Formatters.Binary` or `System.Text.Json` to deserialize a “reset” state, but this is hacky and risks breaking encapsulation.
- **Best Practice:** Always design with **Dependency Inversion** (`ISingletonService`) so the singleton is an injected dependency, not a hidden global.

---

**Q3:** Is the `IServiceProvider` itself a Singleton in ASP.NET Core? Explain.

**A:** 
- **Yes, but with nuance.** In a typical ASP.NET Core app, there is **one `IServiceProvider`** instance per application lifetime (the root container).
- **Where it lives:** Created in `Program.cs`/ `Startup.cs` via `BuildServiceProvider()`, stored in `IHost.Services` or `WebApplication.Services`.
- **Lifetime scope:**
  - **Root container:** Singleton for the whole app.
  - **Created scopes:** `using var scope = app.Services.CreateScope();` gives a **new** `IServiceProvider` per scope (request‑scoped in web apps, via the middleware pipeline).
- **Why it matters:** Services registered as `AddSingleton()` share the *same* instance across all scopes until the app restarts. Services registered `AddScoped()` differ per scope. Services registered `AddTransient()` are new every time, regardless of scope.
- **Architect Implication:** When you `AddSingleton<SingletonService>()`, that **one instance** is resolved from the root `IServiceProvider` and injected everywhere. If you need per‑request isolation, use `AddScoped()` or manually manage `using var scope = ...`.

---

## 📄 Quick Revision Sheet – Singleton Pattern (GoF Creational)

| Category | Creational |
|----------|------------|
| **Intent** | Ensure a class has only one instance; provide global access |
| **Key Participants** | `Singleton` (private constructor, static instance, lazy init), `Client` (access via `Instance`/`Get()`) |
| **UML** | `class Singleton { +static Instance: Singleton; -Singleton( ) }` |
| **C# Core** | `Lazy<T>` + `LazyThreadingMode.ExecutionAndPublication` <br> or `double‑checked locking` with `lock` |
| **DI Integration** | `builder.Services.AddSingleton<ISingleton, Singleton>()` <br> or manual `Lazy` inside the service |
| **Pros** | Global control, lazy init, thread‑safe (with pattern), single point of coordination |
| **Cons** | Hard to test, serialization pitfalls, not per‑request, can become a “god object” |
| **When to Use** | Shared config, logging, DB connection pools, expensive‑to‑create read‑only caches |
| **When to Avoid** | Per‑request state, highly testable codebases preferring DI, when multiple instances are needed |
| **Related Patterns** | Factory Method (can return Singleton), Abstract Factory (families), Prototype (clone instead of single), `IOptionsMonitor` (refreshable config) |
| **Anti‑Patterns** | Using Singleton as a replacement for DI; static classes when interface/mocking needed; over‑singletonizing low‑cost objects |

---

### ✅ Ready for Your Documentation

You can copy the **Conceptual**, **Implementation**, **Architecture**, and **Interview** sections directly into your notes. The revision sheet at the bottom serves as a quick‑reference bookmark.

If you’d like any section expanded, code compiled, or a different pattern covered next, just say the word. Happy to keep the architecture mastery going!