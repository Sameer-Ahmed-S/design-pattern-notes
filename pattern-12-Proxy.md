# 🧑‍🏫 **Senior Software Architecture Mentor: GoF Design Patterns Learning Journey**
## Pattern 1: Proxy  
*Structural Pattern*  

I've adjusted the roadmap so we begin with **Proxy** as Pattern 1, per your request. All subsequent patterns will follow in the standard GoF order. Below is the complete, adapted structure for every section you specified.

---
## 📖 Start Here (Adjusted Roadmap)
Begin with: An introduction to the Gang of Four and why design patterns matter. The three categories of design patterns. How to think about patterns as solutions to recurring design problems. The relationship between SOLID principles and GoF patterns. A roadmap for completing all 23 patterns. **Then start with Pattern 1: Proxy.**

Teach one pattern at a time. Do not rush. Explain concepts using simple language first, followed by technical depth. Use C# as the primary programming language. Use realistic enterprise examples. Always show the problem before the solution. Provide complete working code. Explain the code line by line where necessary. Use Mermaid diagrams. Highlight common interview questions. Give exercises before revealing solutions. Connect each new pattern to previously learned patterns. Maintain a learning progress tracker. Do not move to the next pattern until you confirm understanding or explicitly ask to proceed.

---
## 1️⃣ **Pattern 1: Proxy**
### Pattern Overview
| Attribute | Details |
|-----------|---------|
| **Pattern Name** | Proxy |
| **Category** | Structural |
| **GoF Definition** | "Provide a surrogate or placeholder for another object to control access to it." |
| **Intent (Plain English)** | Stand in for a real object so you can add a layer of control, caching, or lazy initialization without the client needing to know it’s there. |
| **Core Problem** | Direct access to an object may be expensive, risky, or impossible (e.g., remote network call, large in-memory data, permission-restricted resource). Developers need a way to intercept and control that access. |
| **Why Introduced** | Early OO systems often created heavyweight objects immediately, causing performance bottlenecks, security gaps, or unresponsive UIs. The Proxy pattern decouples the client from the cost/risk of the real subject. |
| **Principle** | Delegate control to a wrapper that implements the same interface as the real subject, adding behavior before/after forwarding requests. |

---
### Understand the Problem
#### Real-World Business Scenario
**Enterprise Customer Service with Remote Data**: In an ASP.NET Core Web API backing a modular monolith, you need to expose customer data to Angular/AngularJS front‑ends. The real `CustomerService` fetches data from SQL Server, but some customer records are large (many related orders, addresses, audit logs). Fetching them eagerly on every request kills performance. Additionally, the real service might be replaced by a microservice endpoint later. You need a proxy that lazily loads data, caches results, and implements access control.

#### Initial Implementation (Without Pattern)
```csharp
// ❌ Direct service: always hits the DB, no caching, no lazy loading
public class CustomerService
{
    private readonly AppDbContext _db;

    public CustomerService(AppDbContext db) => _db = db;

    public CustomerDto GetCustomerById(int id) =>
        _db.Customers
           .Where(c => c.Id == id)
           .Select(c => new CustomerDto
           {
               Id = c.Id,
               Name = c.Name,
               // ❌ Loads ALL related data eagerly – even if not needed
               Orders = c.Orders.Select(o => new OrderDto { /* ... */ }).ToList(),
               AuditLogs = c.AuditLogs.Select(a => new AuditDto { /* ... */ }).ToList()
           }).FirstOrDefault();
}
```
#### Limitations & Code Smells
| Issue | Impact |
|-------|--------|
| **Eager loading of all related data** | Unnecessary I/O, memory pressure, slow API responses. |
| **Tight coupling to EF Core** | Hard to swap to a remote service or Dapper later. |
| **No access control / caching** | Every request re‑hits the database; no protection against stale data. |
| **Hard to test** | Direct DB dependency; no easy way to mock just the data shape needed. |

#### Consequences of Not Addressing
- Bloated payloads and latency in API responses.
- Repeated, unnecessary database round‑trips.
- Difficulty introducing cross‑cutting concerns (logging, caching, authorization) without modifying the service class.
- Violates **Open/Closed Principle** (add new behavior by changing existing class).

---
### Visual Architecture (Mermaid)
```mermaid
classDiagram
    class ICustomerService {
        +GetCustomerById(int): CustomerDto
    }
    class RealCustomerService {
        -AppDbContext _db
        +GetCustomerById(int): CustomerDto
    }
    class CustomerServiceProxy {
        -RealCustomerService _real
        -IDistributedCache _cache
        +GetCustomerById(int): CustomerDto
    }
    ICustomerService <|-- RealCustomerService
    ICustomerService <|-- CustomerServiceProxy
    CustomerServiceProxy --> RealCustomerService : delegates to
```
*Each class implements `ICustomerService`. The proxy holds a reference to the real service and an injected distributed cache. Client code always uses the interface, never the concrete types directly.*

---
### Implementation in C# (Complete Working Example)
#### 1️⃣ Interfaces & Real Service
```csharp
// ICustomerService.cs
public interface ICustomerService
{
    CustomerDto GetCustomerById(int id);
}

// RealCustomerService.cs
public class RealCustomerService : ICustomerService
{
    private readonly AppDbContext _db;

    public RealCustomerService(AppDbContext db) => _db = db;

    public CustomerDto GetCustomerById(int id) =>
        _db.Customers
           .Where(c => c.Id == id)
           .Select(c => new CustomerDto
           {
               Id = c.Id,
               Name = c.Name,
               // Deliberately lightweight – only needed fields
               OrdersCount = c.Orders.Count()
           }).FirstOrDefault();
}
```
#### 2️⃣ Proxy with Caching & Lazy Loading
```csharp
// CustomerServiceProxy.cs
public class CustomerServiceProxy : ICustomerService
{
    private readonly RealCustomerService _real;
    private readonly IDistributedCache _cache;

    public CustomerServiceProxy(RealCustomerService real, IDistributedCache cache)
    {
        _real = real;
        _cache = cache;
    }

    public CustomerDto GetCustomerById(int id)
    {
        // 1️⃣ Try cache first (avoids DB round‑trip)
        var cacheKey = $"customer:{id}";
        var cached = _cache.GetString(cacheKey);
        if (!string.IsNullOrEmpty(cached))
        {
            // 2️⃣ Deserialize from cache
            return System.Text.Json.JsonSerializer.Deserialize<CustomerDto>(cached)!;
        }

        // 3️⃣ Delegate to real service (expensive operation)
        var realResult = _real.GetCustomerById(id);

        // 4️⃣ Store in cache for next request (sliding expiry: 30 minutes)
        var options = new DistributedCacheEntryOptions
        {
            SlidingExpiration = TimeSpan.FromMinutes(30)
        };
        _cache.SetString(cacheKey, System.Text.Json.JsonSerializer.Serialize(realResult), options);

        return realResult;
    }
}
```
#### 3️⃣ Dependency Injection Configuration (Program.cs)
```csharp
// Program.cs (ASP.NET Core 8+)
var builder = WebApplication.CreateBuilder(args);

// Register EF Core
builder.Services.AddDbContext<AppDbContext>(opts => opts.UseSqlServer(builder.Configuration.GetConnectionString("Default")));

// Register real service
builder.Services.AddScoped<RealCustomerService>();

// Register proxy (decorator‑style: client requests ICustomerService, gets Proxy)
builder.Services.AddScoped<ICustomerService, CustomerServiceProxy>();

// Register distributed cache (Redis, in‑memory for dev, etc.)
builder.Services.AddStackExchangeRedisCache(opts =>
{
    opts.Configuration = builder.Configuration["RedisConnectionString"];
});

var app = builder.Build();

app.MapGet("/api/customers/{id}", (ICustomerService svc, int id) => 
    svc.GetCustomerById(id));

app.Run();
```
#### Expected Execution Output (via Swagger/HTTP)
```http
GET /api/customers/1
200 OK
{
  "id": 1,
  "name": "Alice Bennett",
  "ordersCount": 7
}
```
*Second request hits Redis cache; first request populates it. No eager loading of order details unless explicitly needed.*

---
### Real-World Enterprise Use Cases (3 Scenarios)
| # | Business Requirement | Architectural Challenge | How Proxy Solves It | Why Appropriate | Potential Drawbacks |
|---|----------------------|-------------------------|---------------------|-----------------|---------------------|
| 1 | **Lazy‑load customer aggregates** in a high‑traffic API. | Eager EF loads cause N+1 queries & large JSON payloads. | Virtual proxy caches serialized DTOs; subsequent requests hit cache, not DB. | Reduces DB load, improves response time, respects Single Responsibility (proxy handles caching). | Cache invalidation complexity; stale data if not managed. |
| 2 | **Remote service proxy for microservice communication**. | Direct HTTP calls to external pricing service are slow, unreliable, and hard to mock in tests. | Remote proxy adds circuit‑breaker logic, retries, and a local cache of recent prices. | Decouples caller from network latency; adds resilience (Open/Closed – add new policies without changing client). | Added latency on cache miss; complexity of fallback strategies. |
| 3 | **Access‑controlled proxy for sensitive data**. | Auditors require that only authorized roles can fetch employee salary records. | Proxy checks `IAuthorizationService` before forwarding to real service; throws `UnauthorizedAccessException` if denied. | Centralizes security, auditable entry point, adheres to Dependency Inversion (depends on auth abstraction). | Must remember to always use proxy; easy to bypass if direct DI of real service occurs. |
---
### Practical .NET Application
| Integration | How Proxy Fits |
|-------------|----------------|
| **ASP.NET Core Web API** | Proxy implemented as scoped service; controller depends on `ICustomerService` (interface). |
| **Dependency Injection** | `builder.Services.AddScoped<ICustomerService, CustomerServiceProxy>()` gives clients the proxy automatically. |
| **Middleware & Filters** | Custom middleware can wrap proxy calls for logging/timing without touching business logic. |
| **EF Core / Dapper** | Real service uses EF Core; proxy could also wrap Dapper calls for raw‑SQL scenarios. |
| **Background Services** | Proxy’s cached results can be refreshed by a hosted service that monitors DB changes (SqlDependency or Cosmos change feed). |
| **Messaging & Event‑Driven** | Proxy can subscribe to domain events (e.g., `CustomerUpdated`) to invalidate related cache entries, keeping data fresh without constant polling. |
---
### SOLID Principles and Design Principles
| Principle | Relationship & Why |
|-----------|---------------------|
| **Single Responsibility** | Real service focuses on data retrieval; proxy focuses on caching, access control, and delegation. Each has one reason to change. |
| **Open/Closed** | Add new proxy behavior (e.g., logging, metrics) by subclassing or composing proxy, without modifying real service or client code. |
| **Dependency Inversion** | Client depends on `ICustomerService` abstraction; both real service and proxy implement it. Inversion enables swapping implementations freely. |
| **Composition over Inheritance** | Proxy composes (holds reference to) real service rather than inheriting from it, favoring flexible runtime behavior. |
| **Loose Coupling & High Cohesion** | Proxy decouples client from real service’s lifecycle, cost, and location; each class has high cohesion regarding its specific responsibility. |
---
### Unit Testing (xUnit + Moq)
```csharp
// CustomerServiceProxyTests.cs
public class CustomerServiceProxyTests
{
    private readonly ICustomerService _sut;
    private readonly Mock<RealCustomerService> _realMock;
    private readonly Mock<IDistributedCache> _cacheMock;

    public CustomerServiceProxyTests()
    {
        _realMock = new Mock<RealCustomerService>();
        _cacheMock = new Mock<IDistributedCache>();
        _sut = new CustomerServiceProxy(_realMock.Object, _cacheMock.Object);
    }

    [Fact]
    public async Task GetCustomerById_ReturnsCachedData_WhenCacheHit()
    {
        // Arrange
        var cachedDto = new CustomerDto { Id = 42, Name = "Bob", OrdersCount = 3 };
        _cacheMock.Setup(c => c.GetString("customer:42"))
                  .Returns(System.Text.Json.JsonSerializer.Serialize(cachedDto));

        // Act
        var result = await _sut.GetCustomerById(42);

        // Assert
        result.Should().BeEquivalentTo(cachedDto);
        _realMock.Real().GetCustomerById(42).Should().NotBeCalled(); // ensures real service not hit
    }

    [Fact]
    public async Task GetCustomerById_FetchesFromRealService_WhenCacheMiss()
    {
        // Arrange
        var realDto = new CustomerDto { Id = 1, Name = "Eve", OrdersCount = 0 };
        _realMock.Setup(r => r.GetCustomerById(1)).Returns(realDto);
        _cacheMock.Setup(c => c.GetString("customer:1")).Returns((string)null!);

        // Act
        var result = await _sut.GetCustomerById(1);

        // Assert
        result.Should().BeEquivalentTo(realDto);
        _realMock.Real().GetCustomerById(1).Should().BeCalledOnce();
        // Verify cache set (optional)
    }
}
```
---
### Advantages, Disadvantages and Trade-offs
| Aspect | Details |
|--------|---------|
| **Benefits** | - Controls object creation/lifecycle without client knowing.<br>- Adds cross‑cutting concerns (caching, logging, security) in one place.<br>- Enables lazy loading, reducing initial cost.<br>- Improves testability via interface abstraction. |
| **Drawbacks** | - One more class per pattern; slight overhead of indirection.<br>- Cache invalidation must be managed manually or via framework.<br>- Potential performance hit on first request (cache miss → real service call). |
| **Performance Implications** | - Cache hit: ~microseconds (in‑memory/distributed).<br>- Cache miss: one extra method call + real service cost (usually acceptable). |
| **Maintainability Implications** | - Clean separation of concerns; easier to modify proxy behavior without touching business logic.<br>- Risk of “proxy sprawl” if every service gets its own proxy without discipline. |
| **When Unnecessary** | - If the real object is cheap to create and immediately needed.<br>- If cross‑cutting concerns are better handled at framework level (e.g., ASP.NET Core Filters, Middleware). |
| **Common Implementation Mistakes** | - Forgetting to invalidate cache when underlying data changes.<br>- Exposing real service directly to clients, bypassing proxy.<br>- Over‑proxying trivial objects (premature optimization). |
---
### Pattern Comparison
| Aspect | Proxy | Decorator |
|--------|-------|-----------|
| **Intent** | Control access to an object (lazy init, caching, access protection). | Add behavior to an object dynamically without affecting other instances. |
| **Implementation** | Usually holds a reference to the real subject and may add state (cache, permissions). | Wraps the component, typically forwarding all calls; often stateless. |
| **When to Choose** | - You need to defer initialization, add security, or cache results.<br>- The proxy implements the same interface as the real subject. | - You want to add responsibilities (logging, validation, compression) at runtime.<br>- You prefer composition over subclassing. |
| **Real‑World Decision** | *Scenario*: API needs to lazily load a large PDF generator. Choose **Proxy** to create the PDF only when the client actually reads it. <br>*Scenario*: Same API needs to add automatic request‑timing logging to every controller action. Choose **Decorator** to wrap the action pipeline. |
---
### Architecture Decision Scenario *(Do not answer yet – attempt yourself)*
You’re designing a new microservice that will expose product catalog data to front‑ends. The catalog is stored in SQL Server, but each product record includes a rich JSON `Specifications` field that often isn’t needed. You want to:
1. Avoid fetching `Specifications` unless the client explicitly requests them.
2. Add a simple in‑memory cache for the most‑requested products.
3. Ensure the rest of the application can swap the real service with a remote GraphQL adapter later with minimal changes.

**Questions to consider:**
- Is a Proxy required, or can you achieve this with middleware alone?
- Which proxy type (virtual, remote, protection) best fits each requirement?
- How would you structure the interface and DI registration to satisfy the Open/Closed Principle?
- What are the trade‑offs of caching inside the proxy vs. using Redis externally?

*Attempt your answers, then I’ll review and explain.*
---
### Knowledge Assessment
**5 Conceptual Questions**
1. How does the Proxy pattern differ from the Decorator pattern in intent and implementation?
2. What are the three primary reasons a developer would choose a Proxy over directly using the real subject?
3. Explain how a Proxy can help satisfy the Open/Closed Principle in an enterprise .NET application.
4. Why might you prefer a Virtual Proxy over a Remote Proxy when the real object is local but expensive to create?
5. How does the Proxy pattern assist with testability, and what must you be careful about when unit testing a proxy?

**5 Code‑Reading Questions**
Given the `CustomerServiceProxy` implementation above, answer:
1. What does the proxy check first when `GetCustomerById(5)` is called?
2. If the cache entry expires after 30 minutes, what happens on the 31st request?
3. How is the `RealCustomerService` injected into the proxy?
4. What interface does the client code depend on?
5. In the provided `Program.cs`, which method registers the distributed cache services?

**3 Scenario‑Based Questions**
1. You have an `OrderService` that queries a legacy stored procedure taking 2 seconds. A proxy is introduced that caches results for 1 minute. After a `OrderCreated` domain event, how would you invalidate the relevant cache entry?
2. In a microservices architecture, a `CustomerServiceProxy` calls a downstream `CustomerApi` that occasionally returns 503. Describe how you’d augment the proxy with a circuit‑breaker pattern.
3. Your team argues: “We don’t need a proxy; we can just add `[CacheOutput]` filter in ASP.NET Core.” Discuss the trade‑offs between filter‑based caching and a proxy‑based approach.

**2 Architecture‑Level Questions**
1. In Clean Architecture, where does the Proxy belong (Domain, Application, Infrastructure)? Justify your answer.
2. If you need to add authentication checking before any real service call across 20 different services, how would you architect a reusable proxy solution without duplicating code?

**1 Hands‑On Coding Assignment**
Implement a **Remote Proxy** for an `IProductPriceService` that:
- Calls a real service via `HttpClient` to fetch price from an external API.
- Implements a sliding‑window cache (5 min) using `MemoryCache`.
- Retries up to 3 times on transient `HttpRequestException`.
- Exposes the same `GetPrice(productId)` interface as the real service.
- Is registered in `Program.cs` with DI.
Provide the complete code for the proxy, the real service (minimal stub), and the DI configuration. Bonus: Add a simple circuit‑breaker using `Polly`.

Submit your solution, and I’ll evaluate it, highlight gaps, and explain any mistakes before we move to Pattern 2.

---
### Special Learning Requirements (Condensed Overview)
**A. Pattern Recognition** – In existing code, a proxy is likely when you see a class that implements the same interface as a heavyweight service, holds a `private readonly RealService _real`, and adds caching/logging before delegating. Refactor by extracting the interface, injecting dependencies into the proxy, and updating call sites to use the proxy via DI.

**B. Real‑World Architecture Mapping** – Proxy fits naturally into **Clean Architecture** as an **Application** layer concern (e.g., caching, validation). In **Hexagonal Architecture**, it’s an **Adapter** that translates between the port (interface) and the external resource (real service). In **CQRS**, a read‑model proxy can lazily materialize projections. In **Microservices**, a *remote proxy* (often called a *client* or *gateway*) shields callers from network details. Distinguish GoF Proxy from architectural proxies (e.g., API Gateway, Service Mesh) – GoF focuses on object‑level control, not system‑level routing.

**C. Pattern Combinations** – Proxy + Strategy: proxy can swap the underlying strategy (cache implementation, circuit‑breaker config) at runtime. Proxy + Factory: proxy may be created by a factory that decides which concrete real service to wrap based on config or environment. Proxy + Decorator: multiple proxies can be stacked (e.g., caching decorator around a logging proxy). Show code for Proxy + Strategy where the proxy accepts an `ICacheStrategy` at construction.

**D. Anti‑Patterns and Overengineering** – Misusing Proxy when the real object is cheap to instantiate; adding a proxy for every service without a tangible benefit (premature abstraction). Example: wrapping a simple `MathService.Add(a,b)` in a proxy that just forwards the call – adds zero value, increases complexity. Improved alternative: just use the direct service, or combine with a Decorator only if cross‑cutting concerns are genuinely needed.

---
### Learning Roadmap (Phase 1: Foundation)
- **Week 1**: Proxy – complete the pattern, its C# implementation, unit tests, and the architecture decision scenario.
- **Week 2**: Adapter – same deep‑dive structure.
- **Week 3**: Bridge – same deep‑dive structure.
- Continue through all 23 patterns, each taking ~1 week, building a cumulative C# repository of working examples.

---
### Teaching Methodology (Re‑stated)
- Teach one pattern at a time.
- Use simple language first, then technical depth.
- C# primary language, realistic enterprise examples.
- Always show the problem before the solution.
- Provide complete working code; explain line by line.
- Use Mermaid diagrams.
- Highlight interview questions.
- Give exercises before revealing solutions.
- Connect to previously learned patterns.
- Maintain learning progress tracker.
- Do not move on until you confirm understanding or explicitly ask to proceed.

---
### Final Deliverables (After All 23 Patterns)
- Comprehensive GoF reference guide.
- Comparison matrix of all 23 patterns.
- Pattern selection decision tree.
- Mermaid diagram mapping patterns to enterprise use cases.
- C# repository with working examples for all 23 patterns.
- Unit tests for all implementations.
- 50 real‑world architecture scenarios.
- 50 design‑pattern interview questions with answers.
- Practical enterprise case study combining multiple patterns.
- Architect‑level assessment to evaluate real‑project application.

---

**🛠️ Next Step:** Attempt the **Architecture Decision Scenario** and the **Knowledge Assessment** questions above. Post your answers, and I’ll evaluate them, explain gaps, and then we’ll proceed to Pattern 2 (or continue with whichever pattern you choose next). Let me know when you’re ready or if you’d like any section expanded!

# 🧑‍🏫 **Knowledge Assessment — Pattern 1: Proxy**  
*Detailed Model Answers Aligned with Your .NET Enterprise Context*

Below are comprehensive answers to every question in the assessment. I've followed the teaching structure we've established: real-world C#/.NET code, GoF intent, SOLID connections, and enterprise considerations.

---
## 🧠 5 Conceptual Questions

### 1. How does the Proxy pattern differ from the Decorator pattern in intent and implementation?
| Aspect | Proxy | Decorator |
|--------|-------|-----------|
| **Primary Intent** | Control *access* to an object (lazy initialization, access protection, caching, remote shielding). | Add *behavior* or responsibilities to an object dynamically without changing its interface. |
| **State** | May hold state (e.g., cache, reference count, auth context). Typically a single wrapper. | Generally stateless; focuses on wrapping and forwarding. May accumulate multiple decorators, each adding a concern. |
| **Relationship to Subject** | Implements the *same interface* as the real subject; often replaces it entirely for the client. | Also implements the same interface, but is meant to *wrap* and enhance, not replace. |
| **Typical Use-Case** | "I need to defer creation, protect, or cache this heavyweight object." | "I need to add logging, validation, compression, or tracing to this object dynamically." |
| **Key Takeaway** | Proxy = *access control / lifecycle management*. Decorator = *dynamic responsibility addition*. |

> **Interview-Ready Answer:** "The Proxy pattern is about **controlling access** to an object—handling lazy init, access protection, caching, or remote shielding. It implements the same interface as the real subject but adds a layer of indirection before the real object is touched. The Decorator pattern, by contrast, is about **adding behavior** dynamically. You can stack multiple decorators around a core object, each adding a concern like logging or encryption, without altering the core class. structurally they look similar (both wrap an object and implement the same interface), but the *why* is different: Proxy answers 'how do I control/protect/initialize this?' while Decorator answers 'how do I add new functionality to this without subclassing?'"

---
### 2. What are the three primary reasons a developer would choose a Proxy over directly using the real subject?
1. **Lazy Initialization / Performance** – The real object is expensive to create (e.g., large EF aggregates, file handles, graphics objects). The proxy delays instantiation until the client actually needs it.
2. **Access Control / Protection** – You need to enforce authentication, authorization, or permission checks *before* the real object is used. The proxy is the single choke point for these policies.
3. **Caching / Virtualization** – Repeated calls to the real object are redundant (DB hits, network APIs). The proxy can cache results, serve stale data safely, or even virtualize a remote resource as if it were local.

> **Bonus Fourth:** Remote proxy to hide network details (marshaling, stubbing, service endpoint changes) from the client.

---
### 3. Explain how a Proxy can help satisfy the Open/Closed Principle in an enterprise .NET application.
The Open/Closed Principle (OCP) states: *"software entities should be open for extension, but closed for modification."*

- The proxy implements the **same interface** as the real service.
- To add a new concern (e.g., switch from in‑memory cache to Redis, add circuit‑breaker, change logging level), you **create a new proxy class or configure the existing one**—without touching the real service or the client code that depends on the interface.
- The client code remains closed to change: it always calls `ICustomerService.GetCustomerById(id)`.
- New proxy behaviors are added by *extension* (new class, new DI registration, new configuration), not by modifying existing production code.

> **Example:** You have `RealCustomerService` and `CustomerServiceProxy` (with cache). Later you need a `TracingCustomerProxy`. You add a new class, register it in DI, and clients can switch by changing one line in `Program.cs`. No `RealCustomerService` code is modified.

---
### 4. Why might you prefer a Virtual Proxy over a Remote Proxy when the real object is local but expensive to create?
- **Virtual Proxy** is designed for *local, costly initialization*. It defers creation until first access, often doing minimal validation or loading a lightweight stand‑in first. The overhead is just the extra method call and a conditional check.
- **Remote Proxy** is designed for *objects residing in a different address space* (another process, machine, or cloud service). It adds network marshalling, serialization, connection management, latency, and fallback strategies.
- If your real object is an `EF DbContext`, a large `Bitmap`, or a compiled report—all local—in‑process—you use a **Virtual Proxy** to avoid paying the creation cost until necessary. Using a Remote Proxy in that scenario would unnecessarily introduce network‑level complexity, serialization overhead, and connection handling for no benefit.

> **Rule of Thumb:** If the real object is in the same app domain → Virtual Proxy. Across process/machine/network → Remote Proxy.

---
### 5. How does the Proxy pattern assist with testability, and what must you be careful about when unit testing a proxy?
**How it helps:**
- The proxy introduces an **abstraction layer** (`ICustomerService`). You can mock or stub the real service in tests.
- You can verify that the proxy correctly checks the cache, delegates to the real service on miss, and updates the cache.
- Tests can isolate the *proxy logic* (caching, validation) without hitting the database or network.

**Careful considerations:**
- **Don't test the real service *through* the proxy** unless you're specifically testing the proxy's integration with the real service. Keep unit tests focused on the proxy's behavior.
- **Cache invalidation logic** must be tested independently—mock the cache, assert `SetString` is called on hit, `Remove` on invalidation events.
- **Avoid over‑mocking** internal proxy state (e.g., testing private fields). Prefer testing public behavior via the interface.
- Ensure the proxy's **dependencies** (cache, real service) are properly injected; otherwise, tests become coupled to concrete types, defeating the purpose.

> **Test Pattern:** Arrange → Act (call proxy method) → Assert (verify cache hit/miss, real service call count, returned data). Use `xUnit` + `Moq` or `NSubstitute` as you indicated in your background.

---
## 🔍 5 Code‑Reading Questions (based on the `CustomerServiceProxy` example)

### 1. What does the proxy check first when `GetCustomerById(5)` is called?
The proxy first attempts to retrieve a cached entry:
```csharp
var cached = _cache.GetString("customer:5");
if (!string.IsNullOrEmpty(cached)) return JsonSerializer.Deserialize<CustomerDto>(cached);
```
If a cached string exists (and hasn't expired), it deserializes and returns it **without touching the real service**.

### 2. If the cache entry expires after 30 minutes, what happens on the 31st request?
A **cache miss** occurs. The proxy then:
1. Calls `_real.GetCustomerById(5)` to fetch fresh data from the database.
2. Serializes the result and stores it back in the cache with a new 30‑minute sliding expiration.
3. Returns the fresh data to the caller.

### 3. How is the `RealCustomerService` injected into the proxy?
Via the **constructor**:
```csharp
public CustomerServiceProxy(RealCustomerService real, IDistributedCache cache)
{
    _real = real;
    _cache = cache;
}
```
In DI (Program.cs), both `RealCustomerService` and the proxy are registered, and the container resolves them together when `ICustomerService` is requested.

### 4. What interface does the client code depend on?
The client depends on **`ICustomerService`**. Both `RealCustomerService` and `CustomerServiceProxy` implement this interface, so the client never needs to know which concrete type it receives.

### 5. In the provided `Program.cs`, which method registers the distributed cache services?
```csharp
builder.Services.AddStackExchangeRedisCache(opts =>
{
    opts.Configuration = builder.Configuration["RedisConnectionString"];
});
```
(If using in‑memory fallback: `builder.Services.AddDistributedMemoryCache();` followed by `builder.Services.AddSingleton<IDistributedCache, MemoryDistributedCache>();`)

---
## 🎯 3 Scenario‑Based Questions

### 1. You have an `OrderService` that queries a legacy stored procedure taking 2 seconds. A proxy is introduced that caches results for 1 minute. After a `OrderCreated` domain event, how would you invalidate the relevant cache entry?
**Approach:**
- Subscribe to the `OrderCreated` domain event (via MediatR, built‑in event bus, or Azure Service Bus topic).
- In the event handler, identify the cache key(s) associated with the new order (e.g., `"order:{orderId}"`, `"customer:{customerId}:orders"`).
- Call the distributed cache's removal method:
```csharp
public class OrderCreatedHandler : INotificationHandler<OrderCreated>
{
    private readonly IDistributedCache _cache;
    public OrderCreatedHandler(IDistributedCache cache) => _cache = cache;

    public async Task Handle(OrderCreated event, CancellationToken ct)
    {
        await _cache.RemoveAsync($"order:{event.OrderId}");
        // Optionally also invalidate related keys:
        // await _cache.RemoveAsync($"customer:{event.CustomerId}:orders");
    }
}
```
- Alternatively, use **cache tagging** or **versioned keys** so you can invalidate a whole group at once.
- If using Redis, you could also publish an invalidation message that other cache instances consume.

### 2. In a microservices architecture, a `CustomerServiceProxy` calls a downstream `CustomerApi` that occasionally returns 503. Describe how you’d augment the proxy with a circuit‑breaker pattern.
**Approach using Polly:**
```csharp
public class CustomerServiceProxy : ICustomerService
{
    private readonly HttpClient _http;
    private readonly ILogger<CustomerServiceProxy> _log;
    // Polly circuit‑breaker
    private readonly AsyncPolicy<HttpResponseMessage> _circuitBreaker;

    public CustomerServiceProxy(HttpClient http, ILogger<CustomerServiceProxy> log)
    {
        _http = http;
        _log = log;

        _circuitBreaker = Policy<HttpResponseMessage>
            .HandleResult(msg => msg.StatusCode == HttpStatusCode.ServiceUnavailable)
            .Or<TimeoutRejectedException>()
            .CircuitBreakerAsync(
                exceptionsAllowedBeforeFailure: 3,
                durationOfBreak: TimeSpan.FromSeconds(30));
    }

    public async Task<CustomerDto> GetCustomerById(int id)
    {
        // Execute with circuit‑breaker; on fallback, return cached/default data
        return await _circuitBreaker.ExecuteAsync(async _ =>
        {
            var response = await _http.GetAsync($"/api/customers/{id}");
            response.EnsureSuccessStatusCode();
            return await response.Content.ReadFromJsonAsync<CustomerDto>();
        }, HttpCompletionOption.ResponseContentRead);
    }
}
```
**Fallback Strategy:** If the circuit is open, return a cached version (if any) or a default "customer not available" DTO, and log the trip. Optionally use `PolicyWrapper` to combine retry → circuit‑breaker → fallback.

### 3. Your team argues: "We don’t need a proxy; we can just add `[CacheOutput]` filter in ASP.NET Core." Discuss the trade‑offs between filter‑based caching and a proxy‑based approach.
| Aspect | `[CacheOutput]` Filter (Middleware/Attribute) | Proxy‑Based Caching |
|--------|-----------------------------------------------|----------------------|
| **Granularity** | Caches **entire HTTP responses** keyed by route + query string. Fine for whole‑page caching, but coarse for object‑level needs. | Caches **domain objects or business data** (e.g., a `CustomerDto`, an `Order` aggregate). Much finer granularity. |
| **Control Point** | Applied at the action/controller level; runs after the action executes. | Runs **before** or **instead** of business logic; can short‑circuit expensive operations early. |
| **Invalidation** | Harder to invalidate precisely; often relies on time‑based sliding expirations or manual `ISubscriber` patterns. | Easier to tie invalidation to domain events, repository writes, or explicit `Remove` calls. |
| **Testability** | Tested at the HTTP layer; harder to unit‑test the caching logic in isolation. | Proxy is a regular class with injected dependencies → straightforward xUnit/Moq tests. |
| **Composition** | One filter per action; stacking many filters can become messy. | Multiple proxies can be stacked (e.g., logging proxy → caching proxy → authorization proxy) via decorator pattern. |
| **When to Choose** | - Response is embarrassingly parallelizable.<br>- You want zero‑code change caching across many actions.<br>- Cache key is simply "route + query". | - You need to cache **specific business data** (not whole HTTP responses).<br>- Cache invalidation must tie into domain logic/events.<br>- You want the caching decision made **before** hitting the database/service. |
| **Bottom Line** | Use the filter for **HTTP‑level, response‑wide caching** (e.g., "GET /api/customers?page=1" for 60 s). Use the proxy for **object‑level, business‑logic caching** with fine‑grained invalidation and testability. |

---
## 📐 2 Architecture‑Level Questions

### 1. In Clean Architecture, where does the Proxy belong (Domain, Application, Infrastructure)? Justify your answer.
**Answer: The Proxy belongs in the **Application** layer.**

**Justification:**
- **Domain layer** contains pure business entities, value objects, and domain events. It knows nothing of caching, remote services, or access control—those are cross‑cutting concerns.
- **Application layer** orchestrates use‑cases, defines interfaces (e.g., `ICustomerService`), and implements logic that coordinates between domains and external systems. A proxy that adds caching, lazy loading, or access control is an **application‑level concern** because it affects *how* a use‑case executes, not *what* the business rule is.
- **Infrastructure layer** implements the concretions: the real `CustomerService` (EF Core, Dapper, HTTP client), the actual Redis connection, the real database. The proxy **depends on** abstractions from Application and **uses** implementations from Infrastructure.
- **Dependency Flow**: `Application → Domain` (entities), `Application → Infrastructure` (real service, cache). The proxy sits between the Application's use‑case code and the Infrastructure's concretions, implementing the Application‑defined interface.

> **Diagram Mental Model:**  
> `Controller` → `IService (Application)` → `Proxy (Application)` → `RealService (Infrastructure)` → `DbContext / HttpClient`

### 2. If you need to add authentication checking before any real service call across 20 different services, how would you architect a reusable proxy solution without duplicating code?
**Architecture Options:**

**Option A: Base Proxy Class with Injectable Auth Service**
```csharp
public abstract class AuthorizedProxy<TReal> : ICustomerService where TReal : class
{
    protected readonly TReal _real;
    protected readonly IAuthorizationService _auth;

    protected AuthorizedProxy(TReal real, IAuthorizationService auth)
    {
        _real = real;
        _auth = auth;
    }

    private bool Authorize(int id) => _auth.IsGranted(User, "ViewCustomer", id);

    public async Task<CustomerDto> GetCustomerById(int id)
    {
        if (!Authorize(id)) throw new UnauthorizedAccessException();
        // Delegate to real service (could be virtual for further overriding)
        return await ((dynamic)_real).GetCustomerById(id);
    }
}
```
Then create concrete proxies: `public class CustomerServiceProxy : AuthorizedProxy<RealCustomerService> { }`. Register each with DI. Zero code duplication of the auth check.

**Option B: Generic Proxy Behavior via Decorator + Policy**
Use a single generic `AuthenticatedProxy<T>` that takes a policy name:
```csharp
services.AddScoped<IServiceProxy<RealCustomerService>>(sp =>
{
    var auth = sp.GetRequiredService<IAuthorizationService>();
    return new AuthenticatedProxy<RealCustomerService>(sp.GetService<RealCustomerService>(), auth, "CustomerViewPolicy");
});
```
The proxy intercepts the call, checks `await _auth.AuthorizeAsync(User, policyName)`, and proceeds or throws.

**Option C: Cross‑Cutting via Middleware + Pipeline Behavior** (if the check is per‑request, not per‑service). Use an ASP.NET Core middleware that extracts the user/session once, and downstream services/validators decide. But if you *must* use proxies (as per the exercise), Option A or B is cleanest.

**Key Principle:** Centralize the auth logic **once** (in the proxy base/generic), then *configure* each service's proxy with its required policy. This satisfies **Single Responsibility** (proxy handles access) and **Open/Closed** (add new policies without changing existing proxies).

---
## 🛠️ 1 Hands‑On Coding Assignment
### Remote Proxy for `IProductPriceService` with MemoryCache, Retries, and Polly Circuit‑Breaker

**1️⃣ Define the Interface**
```csharp
// IProductPriceService.cs
public interface IProductPriceService
{
    Task<decimal> GetPriceAsync(int productId, CancellationToken ct = default);
}
```

**2️⃣ Minimal Real Service (External API Stub)**
```csharp
// RealProductPriceService.cs
public class RealProductPriceService : IProductPriceService
{
    private readonly HttpClient _http;

    public RealProductPriceService(HttpClient http) => _http = http;

    public async Task<decimal> GetPriceAsync(int productId, CancellationToken ct = default)
    {
        // Simulate a call to an external pricing API
        var response = await _http.GetAsync($"/api/prices/{productId}", ct);
        response.EnsureSuccessStatusCode();
        var body = await response.Content.ReadAsStringAsync(ct);
        return decimal.Parse(body); // e.g., returns "19.99"
    }
}
```

**3️⃣ Remote Proxy Implementation**
```csharp
// ProductPriceProxy.cs
using Microsoft.Extensions.Caching.Memory;
using Polly;
using Polly.CircuitBreaker;

public class ProductPriceProxy : IProductPriceService
{
    private readonly IProductPriceService _real;
    private readonly IMemoryCache _cache;
    private readonly AsyncPolicy<HttpResponseMessage> _circuitBreaker;

    public ProductPriceProxy(IProductPriceService real, IMemoryCache cache)
    {
        _real = real;
        _cache = cache;

        _circuitBreaker = Policy<HttpResponseMessage>
            .Handle<HttpRequestException>()          // transient network errors
            .Or<TimeoutRejectedException>()          // request timeout
            .CircuitBreakerAsync(
                exceptionsAllowedBeforeFailure: 3, // open after 3 failures
                durationOfBreak: TimeSpan.FromMinutes(5)); // stay open 5 min
    }

    public async Task<decimal> GetPriceAsync(int productId, CancellationToken ct = default)
    {
        // 1️⃣ Try cache first
        var cacheKey = $"price:{productId}";
        if (_cache.TryGetValue(cacheKey, out decimal cachedPrice))
        {
            return cachedPrice;
        }

        // 2️⃣ Execute real service under circuit‑breaker
        var price = await _circuitBreaker
            .ExecuteAsync(() => _real.GetPriceAsync(productId, ct), ct);

        // 3️⃣ Store in cache with sliding expiration (5 minutes)
        var options = new MemoryCacheEntryOptions
        {
            SlidingExpiration = TimeSpan.FromMinutes(5),
            AbsoluteExpirationRelativeToNow = TimeSpan.FromHours(1)
        };
        _cache.Set(cacheKey, price, options);

        return price;
    }
}
```

**4️⃣ DI Registration in `Program.cs`**
```csharp
var builder = WebApplication.CreateBuilder(args);

// HttpClient with base address for the pricing API
builder.Services.AddHttpClient<IProductPriceService, RealProductPriceService>()
    .SetHandlerLifetime(TimeSpan.FromMinutes(5)); // reuse connections

// MemoryCache (built‑in, no extra NuGet needed)
builder.Services.AddMemoryCache();

// Register the proxy (decorator style: client asks for IProductPriceService → gets Proxy)
builder.Services.Decorate<IProductPriceService, ProductPriceProxy>();

// Add controllers, etc.
builder.Services.AddControllers();

var app = builder.Build();

app.MapGet("/api/price/{id}", (IProductPriceService svc, int id) => 
    svc.GetPriceAsync(id));

app.Run();
```

**5️⃣ Expected Behavior**
- **First call** (cache miss) → circuit‑breaker allows call → `RealProductPriceService` hits external API → result cached for 5 min.
- **Subsequent calls within 5 min** → cache hit → no network call, instant response.
- **After 3 consecutive `HttpRequestException`s** → circuit‑breaker trips → following calls immediately fallback (you could add a fallback return, e.g., `-1` or a cached stale value, and log).
- After the 5‑minute break, the circuit resets to “half‑open” and allows a single probe call.

**6️⃣ Bonus: Adding a Fallback (if circuit open)**
```csharp
price = await _circuitBreaker
    .ExecuteAsync(() => _real.GetPriceAsync(productId, ct), ct)
    .WrapAsync(Policy<decimal>.Handle<Exception>().Return(-1.0m)); // fallback on any exception
```
Or use Polly's `OnCircuitBreakerOpened` to return a stale cached value.

---
**Submit your solution** (code + a brief explanation of your approach), and I’ll evaluate it, highlight any gaps, explain mistakes, and then we’ll decide whether to proceed to Pattern 2 (Adapter) or review any area you’d like to deepen. Let me know when you’re ready!