# Pattern 1: Command Pattern

---

## Pattern Overview

- **Pattern Name:** Command
- **Category:** Behavioral
- **Original GoF Definition:** Encapsulate a request as an object, thereby letting you parameterize clients with different requests, queue or log requests, and support undoable operations.
- **Intent in Plain English:** Turn any action or operation into a standalone object. This lets you treat requests as values, pass them around, queue them, schedule them, or undo them, without the sender needing to know the specifics of what actually happens.
- **Core Problem It Addresses:** Scenarios where you need to decouple who initiates an action from what action is performed. Without this, you end up with tightly coupled code, giant conditionals (`if/else` or `switch` blocks) handling different actions, and difficulty supporting features like undo/redo, logging, or queuing.
- **Why Developers Introduced This Pattern:** To achieve inversion of control for operations. Instead of calling methods directly, you encapsulate the action in an object. This enables pluggable behavior, better testability, and infrastructure concerns (logging, queuing) to be added transparently.
- **Principle Behind the Pattern:** **Dependency Inversion Principle (DIP)** – depend on abstractions (commands/interfaces), not concretions. Also aligns with **Open/Closed Principle (OCP)** – you can add new commands without modifying the invoker or the receiver.

---

## Understand the Problem First

### Realistic Business Problem
Imagine an e-commerce order processing system. The UI needs to support various actions: **Place Order**, **Cancel Order**, **Apply Discount**, **Change Shipping Address**. Each action involves different business logic, validation, and database updates. The UI layer should not directly call order service methods; it should be able to:
- Trigger actions without knowing implementation details.
- Support undo/redo for user actions.
- Log all actions for audit purposes.
- Queue commands for background processing.

### Typical Implementation Without the Pattern
```csharp
public class OrderController : ControllerBase
{
    private readonly IOrderService _orderService;

    public OrderController(IOrderService orderService) => _orderService = orderService;

    [HttpPost("place")]
    public IActionResult PlaceOrder(PlaceOrderRequest req) => 
        _orderService.PlaceAsync(req.CustomerId, req.Items);

    [HttpPost("cancel")]
    public IActionResult CancelOrder(CancelOrderRequest req) => 
        _orderService.CancelAsync(req.OrderId);

    [HttpPost("discount")]
    public IActionResult ApplyDiscount(DiscountRequest req) => 
        _orderService.ApplyDiscountAsync(req.OrderId, req.Amount);
}
```
Without commands, adding a new action requires:
- A new request DTO.
- A new endpoint/action method.
- The invoker (controller) must know about every concrete operation.
- Harder to undo, log, or queue uniformly.

### Limitations & Code Smells
- **Tight coupling** between UI/controller and service methods.
- **God method** or massive conditional logic if actions are dispatched via a single handler.
- **No uniform way** to add cross-cutting concerns (logging, transaction, auditing) without repeating code.
- **Hard to support undo/redo** or command queuing.
- **Violates DIP**: Controller depends on concrete service methods rather than abstractions.

### Consequences of Not Addressing
- Fragile UI layer; adding/removing actions ripples through controllers.
- Poor testability because each action requires integration-style setups.
- Missing infrastructure features (queuing, logging, undo) or implementing them ad-hoc and inconsistently.

---

## Visual Architecture

<details><summary>📊 Mermaid UML Class Diagram</summary>

```mermaid
classDiagram
    class ICommand {
        +Execute()
        +Undo()
    }
    class Receiver {
        +ProcessOrder()
        +CancelOrder()
    }
    class ConcreteCommand1 {
        +Receiver receiver
        +Execute()
        +Undo()
    }
    class ConcreteCommand2 {
        +Receiver receiver
        +Execute()
        +Undo()
    }
    class Invoker {
        +SetCommand(ICommand cmd)
        +ExecuteCommand()
        +UndoCommand()
    }
    class Client {
        +CreateCommand(Invoker invoker)
    }
    ICommand <|-- ConcreteCommand1
    ICommand <|-- ConcreteCommand2
    ConcreteCommand1 --> Receiver
    ConcreteCommand2 --> Receiver
    Invoker --> ICommand
    Client --> Invoker
```

**Explanation of Classes & Relationships:**
- **`ICommand`**: Abstraction declaring `Execute()` and `Undo()`. All concrete commands implement this.
- **`Receiver`**: The actual business logic object (e.g., `OrderService`, `InventoryService`). It knows *how* to perform the operation.
- **`ConcreteCommand1/2`**: Wrap a receiver and bind it to specific actions. `Execute()` delegates to the receiver; `Undo()` reverses it.
- **`Invoker`**: Requests the command to carry out the action. It doesn't know what the command does; it just calls the interface.
- **`Client`**: Creates concrete command objects and injects them into the invoker. This is where DI typically happens.

</details>

---

## Implementation in C#

### Initial Implementation Without the Pattern
```csharp
// Without Command: Controller directly calls service methods
public class OrderController : ControllerBase
{
    private readonly OrderService _service;

    public OrderController(OrderService service) => _service = service;

    [HttpPost("place")]
    public IActionResult Place(PlaceOrderRequest req) => 
        Ok(_service.PlaceOrder(req.CustomerId, req.Items));

    [HttpPost("cancel")]
    public IActionResult Cancel(CancelOrderRequest req) => 
        Ok(_service.CancelOrder(req.OrderId));
}
// Adding a new action => new endpoint + new method on OrderService + controller change.
// No uniform undo/redo, logging, or queuing support.
```

### Refactored Implementation Using the Command Pattern

**1. Define the Command Interface**
```csharp
public interface ICommand : IRequest<bool> // MediatR style, or standalone
{
    bool Execute();
    bool Undo();
}
```
*Note: Using `IRequest<bool>` from MediatR is common in .NET, but we'll keep it simple with a custom interface.*

**2. Receiver (Business Logic)**
```csharp
public class OrderService
{
    private readonly AppDbContext _db;

    public OrderService(AppDbContext db) => _db = db;

    public bool PlaceOrder(int customerId, List<OrderItem> items)
    {
        // Validation, DB ops, etc.
        _db.Orders.Add(new Order { CustomerId = customerId, Items = items, Status = OrderStatus.Placed });
        _db.SaveChanges();
        return true;
    }

    public bool CancelOrder(int orderId)
    {
        var order = _db.Orders.Find(orderId);
        if (order?.Status != OrderStatus.Placed) return false;
        order.Status = OrderStatus.Cancelled;
        _db.SaveChanges();
        return true;
    }
}
```

**3. Concrete Commands**
```csharp
public class PlaceOrderCommand : ICommand
{
    private readonly OrderService _receiver;
    private readonly int _customerId;
    private readonly List<OrderItem> _items;
    private Order _savedOrder; // for undo

    public PlaceOrderCommand(OrderService receiver, int customerId, List<OrderItem> items)
    {
        _receiver = receiver;
        _customerId = customerId;
        _items = items;
    }

    public bool Execute()
    {
        // Could add logging, transaction, etc. here
        return _receiver.PlaceOrder(_customerId, _items);
    }

    public bool Undo()
    {
        if (_savedOrder is null) return false;
        // Simplified undo: cancel the order we just placed
        return _receiver.CancelOrder(_savedOrder.Id);
    }
}

public class CancelOrderCommand : ICommand
{
    private readonly OrderService _receiver;
    private readonly int _orderId;
    private OrderStatus _previousStatus;

    public CancelOrderCommand(OrderService receiver, int orderId)
    {
        _receiver = receiver;
        _orderId = orderId;
    }

    public bool Execute()
    {
        _previousStatus = // retrieve current status from DB
        return _receiver.CancelOrder(_orderId);
    }

    public bool Undo()
    {
        // Restore previous status
        // This is a simplified example; real undo would need Memento or snapshot
        return true;
    }
}
```

**4. Invoker**
```csharp
public class CommandInvoker
{
    private ICommand? _command;

    public void SetCommand(ICommand cmd) => _command = cmd;

    public bool Execute() => _command?.Execute() ?? false;

    public bool Undo() => _command?.Undo() ?? false;
}
```

**5. Dependency Injection Configuration (Program.cs)**
```csharp
builder.Services.AddScoped<OrderService>();
builder.Services.AddScoped<ICommand, PlaceOrderCommand>();
builder.Services.AddScoped<ICommand, CancelOrderCommand>();
builder.Services.AddScoped<CommandInvoker>();
// Or register commands as decorators for pipeline behavior (logging, transaction, etc.)
```

**6. Controller Usage**
```csharp
[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private readonly CommandInvoker _invoker;

    public OrdersController(CommandInvoker invoker) => _invoker = invoker;

    [HttpPost("place")]
    public IActionResult Place(PlaceOrderRequest req)
    {
        _invoker.SetCommand(new PlaceOrderCommand(_orderService, req.CustomerId, req.Items));
        return Ok(_invoker.Execute());
    }

    [HttpPost("cancel")]
    public IActionResult Cancel(CancelRequest req)
    {
        _invoker.SetCommand(new CancelOrderCommand(_orderService, req.OrderId));
        return Ok(_invoker.Execute());
    }
}
```

**Expected Execution Output (console/log):**
```
Command executed: PlaceOrderCommand
Order placed successfully for customer 42.
Command undone: PlaceOrderCommand
Order cancelled.
```

**Line-by-Line Key Points:**
- `ICommand` encapsulates a request as an object.
- `PlaceOrderCommand` wraps `OrderService` and provides `Execute()`/`Undo()`.
- `CommandInvoker` doesn't know *what* command it holds; it just calls the interface.
- DI allows swapping commands at runtime, adding decorators for cross-cutting concerns (logging, validation, transactionScope).
- The controller is completely decoupled from the service implementation details.

---

## Real-World Enterprise Use Cases

### 1. E-Commerce Order Management
**Business Requirement:** Support placing, cancelling, and reordering orders from a web UI and mobile app. Must support undo for user actions and audit logging.
**Architectural Challenge:** Each action (place, cancel, retry payment) has different logic, and the UI needs to trigger them uniformly while being able to log/queue them.
**How the Pattern Solves:** Each action becomes a command object (`PlaceOrderCommand`, `CancelOrderCommand`, `RetryPaymentCommand`). The UI invokes the command via an invoker. Logging/decorators add audit trails automatically. Undo is native via `Undo()`.
**Why Appropriate:** Decouples UI from service layer, enables queuing (push commands to a message broker), and supports undo/redo without bloating the service methods.
**Potential Drawbacks:** Slight increase in number of classes; undo logic must be carefully designed (may need Memento for complex state).

### 2. Notification System (Send Email/SMS/Push)
**Business Requirement:** Users can trigger notifications through a dashboard. The system must log every notification attempt, support retry on failure, and allow administrators to undo/retract sent notifications.
**Architectural Challenge:** Adding new notification types (WhatsApp, in-app, email) should not require modifying the invoker or dispatcher.
**How the Pattern Solve:** `INotificationCommand` hierarchy. Each notification type implements `Execute()` (send via respective service) and `Undo()` (mark as retracted, delete logs). A command invoker in a background service processes the queue.
**Why Appropriate:** Aligns with Open/Closed — add new command classes without touching the dispatcher. Supports logging/retry as decorator responsibilities.
**Potential Drawbacks:** Undo for sent notifications may be semantically tricky; may need Memento pattern for state snapshot.

### 3. Financial Trading Platform (Order Execution)
**Business Requirement:** Traders can submit buy/sell orders. The system must support order cancellation, partial fill undo, and regulatory audit trail. Every order action must be logged with who, when, what.
**Architectural Challenge:** High-throughput, need for reliable queuing, undo support for cancel/replace, and strict auditability.
**How the Pattern Solve:** `TradeCommand`, `CancelOrderCommand`, `AmendOrderCommand` all implement `ICommand`. An invoker/queue processor runs them. Decorators add transaction handling, logging, and idempotency. Undo reverts the order state change.
**Why Appropriate:** Fits CQRS + Mediator pipeline. Commands can be persisted to a journal for replay/recovery. DIP ensures the trading engine depends on abstractions.
**Potential Drawbacks:** Command objects can become bloated if they carry too much state; must be careful with thread-safety and transaction boundaries.

---

## Practical .NET Application

### ASP.NET Core Web API Integration
```csharp
// Minimal API endpoint using command pattern
app.MapPost("/orders", async (PlaceOrderReq req, ISender sender) => 
{
    var command = new PlaceOrderCommand(req.CustomerId, req.Items);
    var result = await sender.Send(command); // MediatR or custom sender
    return result ? Ok() : BadRequest("Failed");
});
```
**Note:** If using MediatR, `IRequest<T>` replaces the custom `ICommand`, but the structure is identical. Decorators in MediatR pipeline can inject logging, transaction behavior, validation, etc.

### DI & Middleware
```csharp
// Custom middleware to log command execution
app.Use(async (context, next) =>
{
    if (context.Request.Path == "/api/orders")
    {
        var command = context.GetCommandFromBody(); // custom extension
        // Log command type before execution
        await next();
        // Log result after execution
    }
    else await next();
});
```
**Middleware makes sense** when you want to add cross-cutting logging/timing without decorating every command class.

### EF Core & Dapper
- **EF Core:** Commands often call `await _context.SaveChangesAsync()` inside `Execute()`. For undo, you can track changes via `ChangeTracker` or use `Memento` snapshots.
- **Dapper:** Commands execute stored procedures or raw SQL. `Execute()` wraps `await _connection.ExecuteAsync(sql, params)`. Undo may require separate rollback scripts or ORM-level snapshot.

### Background Services & Messaging
```csharp
public class CommandProcessingBackgroundService : BackgroundService
{
    private readonly IServiceProvider _provider;

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            var command = // dequeue from Azure Service Bus / RabbitMQ
            using var scope = _provider.CreateScope();
            var invoker = scope.ServiceProvider.GetService<CommandInvoker>();
            invoker?.SetCommand(command);
            await invoker.Execute();
            // On success, remove from queue; on failure, retry/dead-letter
        }
    }
}
```
**Fits naturally:** Commands become messages. The invoker processes them. Undo/retry logic lives in the command or a surrounding pipeline behavior.

---

## SOLID Principles and Design Principles

| Principle | Relation to Command Pattern |
|-----------|-----------------------------|
| **Single Responsibility Principle (SRP)** | Each command class has one responsibility: encapsulate a specific action. Receiver contains business logic; command contains wiring/undo. |
| **Open/Closed Principle (OCP)** | New commands can be added without modifying the invoker, controller, or dispatcher. Just add a new `ICommand` implementation. |
| **Liskov Substitution Principle (LSP)** | Any `ICommand` subclass should be substitutable without breaking the invoker. `Execute()`/`Undo()` contracts must be consistent across all commands. |
| **Interface Segregation Principle (ISP)** | `ICommand` is a focused interface (`Execute`, `Undo`). Clients dependent only on undo need not depend on execute and vice versa (though usually both are needed). |
| **Dependency Inversion Principle (DIP)** | High-level modules (controller, invoker) depend on `ICommand` abstraction. Low-level modules (concrete commands, receiver) implement the abstraction. This is the pattern's core. |
| **Composition over Inheritance** | Commands are composed around a receiver; you compose behavior by injecting different commands into the same invoker, rather than deep inheritance hierarchies. |
| **Encapsulation** | All details of *how* the action is performed, undone, logged, or queued are encapsulated inside the command object. |
| **Loose Coupling / High Cohesion** | The invoker is loosely coupled to the action being performed. High cohesion resides within each command class (it owns what it does and how to reverse it). |

---

## Unit Testing

### xUnit Test Cases (using Moq)

```csharp
public class CommandTests
{
    [Fact]
    public void PlaceOrderCommand_Execute_ShouldCallReceiver()
    {
        // Arrange
        var mockReceiver = Mock.Of<OrderService>();
        var cmd = new PlaceOrderCommand(mockReceiver, 1, new List<OrderItem> { new() { ProductId = 1, Qty = 2 } });
        
        // Act
        var result = cmd.Execute();
        
        // Assert
        Assert.True(result);
        // Verify receiver method was called (if using Moq setup, ensure PlaceOrder was invoked)
    }

    [Fact]
    public void PlaceOrderCommand_Undo_ShouldReverse()
    {
        // Arrange
        var mockReceiver = Mock.Of<OrderService>();
        var cmd = new PlaceOrderCommand(mockReceiver, 1, new());
        cmd.Execute(); // Assume it succeeds
        
        // Act
        var result = cmd.Undo();
        
        // Assert
        Assert.True(result);
    }

    [Fact]
    public void CommandInvoker_Execute_ShouldDelegate()
    {
        // Arrange
        var mockCmd = Mock.Of<ICommand>();
        Mock.Setup(c => c.Execute()).Returns(true);
        var invoker = new CommandInvoker { _command = mockCmd };

        // Act
        var result = invoker.Execute();

        // Assert
        Assert.True(result);
    }

    [Fact]
    public async Task MediatR_Pipeline_Decorator_ShouldLog()
    {
        // Arrange - typical MediatR decorator test
        var behavior = new RequestPreProcessorBehavior<OrderCommand, bool>(next: null);
        var command = new OrderCommand();
        
        // Act & Assert - test that decorator calls next behavior and logs
    }
}
```

**Mocking Examples:**
- `Mock<OrderService>` to verify `PlaceOrder`/`CancelOrder` calls.
- `Mock<ICommand>` to verify invoker delegation.
- For MediatR tests, use `ServiceCollection.AddMediatR()` and `provider.GetService<ISender>()`.

**Edge Cases:**
- `Execute()` called multiple times (idempotency).
- `Undo()` called without prior `Execute()` (guard Clauses).
- Receiver throws; command should handle or propagate appropriately.
- Concurrency: commands should be thread-safe or scoped per-request.

---

## Advantages, Disadvantages and Trade-offs

### Benefits
- **Decoupling:** Sender (invoker/client) never references concrete action classes; only the `ICommand` abstraction.
- **Undo/Redo Support:** Native `Undo()` method provides reversible actions without special-casing in business logic.
- **Logging/Queuing/Auditing as Decorators:** Cross-cutting concerns can be injected via decorator pattern around commands, keeping commands thin.
- **Testability:** Commands are easily mocked; units of behavior (execute/undo) are isolated.
- **Open/Closed Friendly:** Add new command types without touching existing code that dispatches them.

### Drawbacks
- **Class Proliferation:** Every action becomes a new class. For very simple actions, this can feel boilerplaty.
- **Undo Complexity:** True undo often requires capturing state (Memento) or knowing how to reverse business rules, which can be non-trivial.
- **Error Handling:** If `Execute()` partially fails, `Undo()` may leave state inconsistent. Must design carefully (transaction boundaries, idempotency).
- **Boilerplate:** Even with code generation or source generators, there's initial setup cost.

### Performance Implications
- Negligible overhead. The pattern adds one extra indirection (interface call), which is insignificant compared to DB, network, or business logic costs.
- Potential benefit: queued commands can be persisted/replayed asynchronously, improving resilience over synchronous calls.

### Maintainability Implications
- **Positive:** Clear separation of concerns. New developers can add a new command class in minutes without touching controllers or services.
- **Negative:** If commands become bloated with too much logic, they become hard to maintain. Keep business logic in receivers; commands should be "thin wrappers."

### Common Implementation Mistakes
- **Anemic commands:** Commands that just call a method with no encapsulation or undo support — defeats the purpose.
- **Leaking receiver state:** Commands holding too much receiver internals; prefer passing only needed data via constructor/parameters.
- **Missing Undo Implementation:** Adding `ICommand` interface but only implementing `Execute()`, leaving `Undo()` throwing `NotImplementedException`. Either implement fully or make both optional via separate interfaces (`IExecCommand`, `IUndoCommand`).
- **Using commands for everything:** Applying command pattern to trivial in-process actions where a direct call or strategy pattern would be simpler.

### When Not to Use It
- Simple scripts or prototypes where the overhead of class creation isn't justified.
- Actions that are never undone, logged, or queued.
- When the action set is fixed and tiny (2-3 actions); a simple strategy or even direct calls may be cleaner.
- If the cost of creating/managing command objects outweighs the benefits for your domain complexity.

---

## Pattern Comparison

### Command vs. Strategy
| Aspect | Command | Strategy |
|--------|---------|----------|
| **Intent** | Encapsulate a request/action as an object; supports undo/redo, queuing, logging. | Encapsulate an algorithm/variant of behavior; switchable at runtime. |
| **Key Methods** | `Execute()`, `Undo()` (often) | `Execute()` or algorithm method |
| **State** | Often carries state needed for undo (e.g., previous value). | Typically stateless; uses context data to execute. |
| **When to Choose** | Need undo, logging, queuing, audit trail; actions as first-class objects. | Algorithm selection, interchangeable behaviors (e.g., sorting, compression). |
| **Real-World Decision** | "I need to queue this action for background processing and be able to undo it." | "I need to swap sorting algorithms based on data size." |

### Command vs. Observer
- **Command:** Imperative action invocation. You *tell* an object to do something.
- **Observer:** Declarative subscription. Objects *notify* interested parties when state changes.
- **Decision:** Use Command when you want to parameterize, queue, or reverse an action. Use Observer when you need to maintain consistency across objects or react to state changes.

### Command vs. Mediator ( .NET MediatR )
- **Command:** The raw pattern; interface + implementations. Can be used with or without a mediator.
- **Mediator:** Adds a pipeline layer (behaviors: validation, transaction, logging, caching) around commands. In .NET, MediatR is the de facto mediator, but the underlying pattern is still Command.
- **Decision:** Use the Command interface for simplicity. Add MediatR (mediator) when you need cross-cutting concerns applied uniformly across all commands.

---

## Architecture Decision Scenario 🛠️

**Scenario:** You are designing a new **Returns Management System** for a retail e-commerce platform. The system must allow warehouse staff to:
- Submit a return request.
- Approve/reject returns.
- Restock items inventory.
- Cancel a return in progress.

The UI must support **Undo** for the "Submit Return" action (if the user changes their mind before admin review), and all actions must be **audit-logged** for compliance. The team debates whether to put the logic directly in the API controllers or encapsulate each action as a command.

**Your Task:** Decide whether the Command Pattern is required for this scenario. If yes, which specific commands would you define? What additional infrastructure (logging, undo state, queueing) would be needed? Are there alternatives you'd consider first?

*(Do not reveal the answer yet — attempt your reasoning, and I'll evaluate or provide guidance when you're ready.)*

---

## Knowledge Assessment

### Conceptual Questions (5)
1. What is the primary purpose of the Command Pattern, and how does it differ from simply calling a method on an object?
2. How does the Command Pattern support the Dependency Inversion Principle? Explain.
3. What are the key components of a Command pattern implementation, and what responsibility does each have?
4. How can you implement undo/redo using the Command Pattern without violating the Single Responsibility Principle?
5. In what scenarios might the Command Pattern add unnecessary complexity, and what simpler alternative would you choose?

### Code-Reading Questions (5)
Given the following interface and class, answer questions 6–10:

```csharp
public interface ICommand
{
    bool Execute();
    bool Undo();
}

public class CancelOrderCommand : ICommand
{
    private readonly OrderService _service;
    private readonly int _orderId;
    private OrderStatus _previousStatus;

    public CancelOrderCommand(OrderService service, int orderId)
    {
        _service = service;
        _orderId = orderId;
    }

    public bool Execute()
    {
        _previousStatus = _service.GetStatus(_orderId);
        return _service.Cancel(_orderId);
    }

    public bool Undo()
    {
        if (_previousStatus == null) return false;
        return _service.RestoreStatus(_orderId, _previousStatus.Value);
    }
}
```

6. Identify the **Receiver** in this implementation.
7. What is the purpose of `_previousStatus` field?
8. If `Execute()` is called twice on the same command instance, what potential issue arises? How would you fix it?
9. How would you test the `Undo()` method in isolation using Moq?
10. Which SOLID principle is most strongly demonstrated by the separation of `Execute` and `Undo` in this class? Explain.

### Scenario-Based Questions (3)
11. You are building a workflow engine where each step (approve, reject, escalate) must be logged, retried on failure, and support rollback. Which pattern(s) would you combine with Command to achieve this? Sketch the class interactions.
12. An e-commerce cart system needs to support "Undo LineItem Removal" and "Redo" after a user accidentally removes an item. How would you design the commands for this? What state must be captured?
13. A team wants to add a new "QuickReorder" feature to an existing order system without modifying the order controller. Using the Command Pattern, describe the steps to add this feature and how it integrates with the existing API.

### Architecture-Level Questions (2)
14. In a microservices architecture, how would you serialize/transfer commands between services? Discuss the trade-offs of making commands data-transfer-object-friendly versus keeping them as rich domain objects.
15. How does the Command Pattern interact with CQRS (Command Query Responsibility Segregation)? When would you model commands as events, and when as direct commands?

### Hands-On Coding Assignment (1)
**Assignment:** Implement a complete `ICommand`-based system for a **Text Editor Undo/Redo** feature.
- Define `ICommand` interface.
- Create two concrete commands: `InsertTextCommand` and `DeleteTextCommand`.
- Implement a `CommandInvoker` that maintains a history stack for undo/redo.
- Write a minimal `Program.cs` that demonstrates typing a sentence, undoing the last action, and redoing it.
- Use dependency injection (simple container or manual) to wire components.
- **Output expected:** Console showing text being built, then undone, then redone.
- **Bonus:** Add a `ClearHistoryCommand` that removes all undone actions.
- Submit your `Program.cs` and a brief (2–3 sentence) explanation of how you ensured the invoker remains decoupled from concrete command types.

*Attempt the assignment, and I'll review your code, evaluate correctness, and explain any gaps in your understanding.*

# Knowledge Assessment — Command Pattern (Pattern 1)

Here are detailed answers to all assessment questions. Each is crafted to reinforce the conceptual, practical, and architectural understanding of the Command Pattern in C#/.NET enterprise contexts.

---

## 🟦 Conceptual Questions (5)

### Q1: What is the primary purpose of the Command Pattern, and how does it differ from simply calling a method on an object?
**A:** The primary purpose is to **encapsulate a request as an object**, thereby letting you parameterize clients with different requests, queue or log requests, and support undoable operations. 

*vs. direct method call:* A direct call (`service.PlaceOrder()`) tightly couples the caller to the receiver's method signature and behavior. The Command Pattern inserts an `ICommand` abstraction layer, so the caller only knows about the command interface, not the actual action. This enables:
- **Decoupling** of invocation from execution.
- **Uniform treatment** of actions as objects (can be passed around, stored, serialized).
- **Cross-cutting concerns** (logging, transactions, queuing) to be added via decorators or invoker logic, without touching business logic.
- Native **undo/redo** support via an `Undo()` method that a direct call doesn't have.

---

### Q2: How does the Command Pattern support the Dependency Inversion Principle? Explain.
**A:** The Command Pattern **inverts dependencies** so that high-level modules (invoker, controller, UI) depend on the **abstraction (`ICommand`)**, while low-level modules (concrete commands, receivers) implement that abstraction.

```
High-level (Controller/Invoker)       Abstraction (ICommand)
        ^                                        |
        |                                        |
Low-level (ConcreteCommands/Receiver)  implements ICommand
```

This means the controller doesn't need to know *which* action is being performed or *how* it's done. It merely calls `Execute()` on the injected `ICommand`. New commands can be added without modifying the controller — satisfying the **Open/Closed Principle** as a direct benefit of **DIP**.

---

### Q3: What are the key components of a Command pattern implementation, and what responsibility does each have?
**A:** The core components are:

| Component | Responsibility |
|-----------|----------------|
| **`ICommand`** (Abstraction) | Declares `Execute()` and optionally `Undo()`. Defines the contract all commands must follow. |
| **`Receiver`** (Business Logic) | Contains the actual domain logic (e.g., `OrderService`, `TextEditor`). Knows *how* to perform/undo the operation. |
| **`ConcreteCommand`** (Implementation) | Wraps a receiver and binds it to a specific action. Constructor receives needed data/dependencies. `Execute()` delegates to receiver; `Undo()` reverses it. |
| **`Invoker`** (Requester) | Calls `Execute()`/`Undo()` on a command object. It's completely ignorant of *what* the command does — it just knows the interface. May maintain history stacks for undo/redo. |
| **`Client`** (Composer) | Creates concrete command instances and injects them into the invoker. This is where DI containers typically wire things up. |

The beauty: the invoker can switch commands at runtime, queue them, or log them — without any knowledge of the underlying business logic.

---

### Q4: How can you implement undo/redo using the Command Pattern without violating the Single Responsibility Principle?
**A:** Keep the **command's responsibility** focused on encapsulating one action *and* its reverse. The **receiver** retains responsibility for the business logic. 

Undo implementation strategies that preserve SRP:
- **Command holds minimal state** needed for reversal (e.g., previous value, item ID, snapshot ID). This state is specific to the action, so the command has a reason to change only when that action changes.
- **Memento Pattern** can be used if full state restoration is needed; the memento object (outside the command) holds state, and the command just triggers `Restore(memento)`.
- **Undo/Redo stacks** live in the invoker, not in the command itself. The command just knows *how* to undo; the invoker manages *when* and *how many* times.

Example: `PlaceOrderCommand.Execute()` calls `_receiver.PlaceOrder()`. `PlaceOrderCommand.Undo()` calls `_receiver.CancelOrder(_orderId)`. The command doesn't decide *what* to undo — it delegates to the receiver, keeping SRP intact.

---

### Q5: In what scenarios might the Command Pattern add unnecessary complexity, and what simpler alternative would you choose?
**A:** Scenarios where Command is overkill:
- **Trivial actions** with 2–3 variants and no need for undo/queue/logging.
- **Prototypes or scripts** where class overhead isn't justified.
- **Stateless, single-use operations** that don't need parameterization or lifecycle management.

**Simpler alternatives:**
- **Direct method calls** — if the action is always invoked the same way, no abstraction needed.
- **Strategy Pattern** — if you're swapping algorithms/behaviors at runtime and don't need command-like features (undo, queuing).
- **Delegates/Func<T>** — for simple in-process callbacks where full object encapsulation isn't required.
- **Functional pipeline** — in .NET, a chain of `middleware` or `handler` delegates can achieve similar decoupling without the command class boilerware.

---

## 🟨 Code-Reading Questions (5)

*Based on the provided `CancelOrderCommand` implementation:*

```csharp
public interface ICommand
{
    bool Execute();
    bool Undo();
}

public class CancelOrderCommand : ICommand
{
    private readonly OrderService _service;
    private readonly int _orderId;
    private OrderStatus _previousStatus;

    public CancelOrderCommand(OrderService service, int orderId)
    {
        _service = service;
        _orderId = orderId;
    }

    public bool Execute()
    {
        _previousStatus = _service.GetStatus(_orderId);
        return _service.Cancel(_orderId);
    }

    public bool Undo()
    {
        if (_previousStatus == null) return false;
        return _service.RestoreStatus(_orderId, _previousStatus.Value);
    }
}
```

### Q6: Identify the **Receiver** in this implementation.
**A:** The **Receiver** is `OrderService`. It's the class that knows how to perform the actual business logic: `GetStatus()`, `Cancel()`, and `RestoreStatus()`. The command merely delegates to it.

### Q7: What is the purpose of the `_previousStatus` field?
**A:** It captures the order's status **before** cancellation, so that `Undo()` can restore it later. Without this field, there's no way to reverse the action — the command would have no recollection of what the state was.

### Q8: If `Execute()` is called twice on the same command instance, what potential issue arises? How would you fix it?
**A:** Calling `Execute()` twice could cause **double-cancellation**, throw an exception (if the order is already cancelled), or leave the system in an inconsistent state. 

**Fix options:**
- Add a `bool _executed` flag and guard: `if (_executed) return false; _executed = true;`
- Make `Execute()` **idempotent** — check current state before acting.
- Use the **Memento Pattern** to snapshot state, allowing undo to work regardless of how many times execute is called.
- Reset the flag in `Undo()` if you want to allow re-execute after undo.

### Q9: How would you test the `Undo()` method in isolation using Moq?
**A:** Arrange a mock `OrderService`, set up expectations for `GetStatus` and `RestoreStatus`, instantiate `CancelOrderCommand` with the mock, call `Execute()`, then call `Undo()` and verify `RestoreStatus` was called with the expected previous status.

```csharp
[Fact]
public void CancelOrderCommand_Undo_ShouldRestorePreviousStatus()
{
    // Arrange
    var mockService = new Mock<OrderService>();
    mockService.Setup(s => s.GetStatus(It.IsAny<int>())).Returns(OrderStatus.Placed);
    mockService.Setup(s => s.RestoreStatus(It.IsAny<int>(), It.IsAny<OrderStatus>())).Returns(true);

    var cmd = new CancelOrderCommand(mockService.Object, 42);

    // Act
    cmd.Execute(); // captures OrderStatus.Placed
    var result = cmd.Undo();

    // Assert
    result.Should().BeTrue();
    mockService.Verify(s => s.RestoreStatus(42, OrderStatus.Placed), Times.Once);
}
```

### Q10: Which SOLID principle is most strongly demonstrated by the separation of `Execute` and `Undo` in this class? Explain.
**A:** The **Liskov Substitution Principle (LSP)**. 

The `ICommand` interface defines a contract: any type implementing it must provide both `Execute()` and `Undo()` with consistent semantics. A `CancelOrderCommand` is a valid substitution for `ICommand` — client code expecting `ICommand` can call `Execute()` and `Undo()` without knowing the concrete type, and behavior remains correct. This substitutability is the essence of LSP: "Subtypes must be substitutable for their base types without altering any of the desirable properties of the program."

(If the interface were split into `IExecCommand` and `IUndoCommand`, that would demonstrate **Interface Segregation Principle** instead. But with a single `ICommand` exposing both, LSP is the primary principle at play.)

---

## 🟩 Scenario-Based Questions (3)

### Q11: You are building a workflow engine where each step (approve, reject, escalate) must be logged, retried on failure, and support rollback. Which pattern(s) would you combine with Command to achieve this? Sketch the class interactions.
**A:** Combine **Command** with **Decorator** and **Mediator/Pipeline**.

**Class interactions sketch:**

```
Client --> ICommand (concrete: ApproveCommand, RejectCommand, EscalateCommand)
          |
          |---> [Decorator] LoggingCommandDecorator : ICommand
                          |---> [Decorator] TransactionCommandDecorator : ICommand
                                    |---> Actual Command (Execute business logic)
```

**How it works:**
1. **Command** encapsulates each workflow step.
2. **Decorators** wrap commands to add:
   - `LoggingCommandDecorator`: logs command type, parameters, start/end, success/failure.
   - `RetryCommandDecorator`: attempts execution, on failure retries N times, then fails.
   - `TransactionCommandDecorator`: scopes `Execute()` in `TransactionScope`; on undo, rolls back.
3. **Invoker/Queue Processor** runs the decorated command chain.
4. **Rollback/Memento** can be used inside the command or via a `UndoDecorator` that restores previous state.

This keeps commands thin, cross-cutting concerns orthogonal, and the pipeline reusable across all workflow steps.

---

### Q12: An e-commerce cart system needs to support "Undo LineItem Removal" and "Redo" after a user accidentally removes an item. How would you design the commands for this? What state must be captured?
**A:** Design two complementary commands:

**`RemoveItemCommand`**
- **Constructor parameters:** `cartId`, `removedItemId`, `removedQty`, `snapshotOfCartStateBeforeRemoval` (or captured delta).
- **Execute():**
  - Save current cart state (or delta) into a memento/snapshot.
  - Remove the item from the cart.
- **Undo():**
  - Restore cart from snapshot (or re-add the captured item/qty).
- **Redo():**
  - Re-execute removal (idempotent check: if item already gone, do nothing).

**State to capture:**
- Item ID and quantity that was removed.
- Cart snapshot before removal (or just the delta: what was taken out).
- Timestamp (optional, for audit).
- If using Memento: a full cart snapshot object; if using delta: just the removed item details.

**Alternative:** A single `CommandStack` that records `Execute()`/`Undo()` calls, with `Redo()` re-invoking the last executed command. This is essentially the **Command Pattern + Undo Redo Stack** pattern.

---

### Q13: A team wants to add a new "QuickReorder" feature to an existing order system without modifying the order controller. Using the Command Pattern, describe the steps to add this feature and how it integrates with the existing API.
**A:** Follow these steps — adhering to **Open/Closed Principle**:

1. **Define a new command class:**
   ```csharp
   public class QuickReorderCommand : ICommand
   {
       private readonly OrderService _receiver;
       private readonly int _customerId;
       private readonly int _productId;
       private readonly int _quantity;

       public QuickReorderCommand(OrderService receiver, int customerId, int productId, int quantity)
       {
           _receiver = receiver;
           _customerId = customerId;
           _productId = productId;
           _quantity = quantity;
       }

       public bool Execute()
       {
           // could add validation, logging here
           return _receiver.PlaceQuickOrder(_customerId, _productId, _quantity);
       }

       public bool Undo()
       {
           // cancel the quick reorder, restore previous state
           return _receiver.CancelQuickOrder(_customerId, _productId);
       }
   }
   ```

2. **Register in DI (Program.cs):**
   ```csharp
   builder.Services.AddScoped<OrderService>();
   builder.Services.AddScoped<ICommand, QuickReorderCommand>();
   ```

3. **No controller changes needed** — the existing controller structure remains untouched. A new endpoint can be added that simply uses the invoker:
   ```csharp
   [HttpPost("quick-reorder")]
   public IActionResult QuickReorder(QuickReorderReq req) => Ok(_invoker.Execute());
   ```

4. **Integration:** The invoker/mediator already knows how to handle any `ICommand`. The new command fits the abstraction seamlessly. If you already have a command invoker in the pipeline (e.g., MediatR-based), just register the new command and it'll be processable alongside all existing commands — no controller or service modifications.

---

## 🟦 Architecture-Level Questions (2)

### Q14: In a microservices architecture, how would you serialize/transfer commands between services? Discuss the trade-offs of making commands DTO-friendly versus keeping them as rich domain objects.
**A:** 

**DTO-Friendly Commands:**
- Serialize only primitive data + a `commandType` identifier.
- Example JSON: `{ "command": "QuickReorder", "customerId": 42, "productId": 101, "qty": 1 }`
- **Pros:** Easy to send over the wire, version-tolerant (add new fields without breaking old clients), works with any message broker (Kafka, RabbitMQ), enables cross-service communication.
- **Cons:** Loss of rich domain behavior, validation, invariants must be re-implemented in the receiving service; requires mapping from DTO → domain command at the service boundary.

**Rich Domain Commands:**
- The command object itself is a full-fledged domain object with methods, validation, and business rules.
- **Pros:** Keeps business logic close to data; no separate mapping layer needed within the service; easier to test in isolation.
- **Cons:** Harder to serialize (complex object graphs, EF relationships, non-serializable types); versioning becomes brittle; not practical for inter-service communication without explicit `IMessageSerializable` interfaces or framework support.

**Practical Approach:** Use **DTO commands for cross-service transport** and **rich domain commands within service boundaries**. At the inbound gateway, map DTO → domain command; at the outbound, map domain command → DTO for the queue. This hybrid approach gets the best of both worlds.

---

### Q15: How does the Command Pattern interact with CQRS (Command Query Responsibility Segregation)? When would you model commands as events, and when as direct commands?
**A:** 

**Command Pattern is the foundation of CQRS's "Command" side.** In CQRS:
- **Commands** represent *intent* — "Do X". They are typically validated, dispatched, and handled by a command handler that updates write model state.
- **Events** represent *fact* — "X happened". They are published after a command successfully changes state; other services/subscribe to them for read-model updates or side effects.

**When to model as direct commands:**
- You need immediate execution, undo, or transaction control within a single service boundary.
- The action is a user-triggered operation that should be atomic and reversible (e.g., `CancelOrderCommand`).
- You want the full Command Pattern benefits: parameterization, logging, queuing within the service.

**When to model as events:**
- The action is a **domain event** that other bounded contexts need to react to (e.g., `OrderPlacedEvent` published after `PlaceOrderCommand` is handled).
- You want **loose coupling** between services — the command handles the write; the event propagates to read models, analytics, downstream systems.
- You're using **Event Sourcing** — the event is the persistent record; commands are the means to create new events.

**Decision rule:** If the action is something you *do* (and might undo/redo), model as a **command**. If the action is something that *happened* and needs to be broadcast, model as an **event**. Many systems use both: commands → handlers → events → subscribers.

---

## ands-on Coding Assignment (1)

### Assignment: Text Editor Undo/Redo Feature

**Requirements:**
- Define `ICommand` interface with `Execute()` and `Undo()`.
- Create `InsertTextCommand` and `DeleteTextCommand`.
- Implement `CommandInvoker` with history stacks for undo/redo.
- Write a minimal `Program.cs` that demonstrates typing a sentence, undoing the last action, and redoing it.
- Use simple DI or manual wiring.
- **Expected output:** Console shows text being built, then undone, then redone.
- **Bonus:** Add `ClearHistoryCommand` that removes all undone actions.

### Solution

```csharp
// ICommand.cs
public interface ICommand
{
    void Execute();
    void Undo();
}
```

```csharp
// InsertTextCommand.cs
public class InsertTextCommand : ICommand
{
    private readonly StringBuilder _editor;
    private readonly int _position;
    private readonly string _text;
    private string _previousText; // snapshot for undo

    public InsertTextCommand(StringBuilder editor, int position, string text)
    {
        _editor = editor;
        _position = position;
        _text = text;
    }

    public void Execute()
    {
        // Snapshot current state before change (for undo)
        _previousText = _editor.ToString();

        // Insert text at position
        _editor.Insert(_position, _text);
    }

    public void Undo()
    {
        // Remove the text we just inserted
        _editor.Remove(_position, _text.Length);
        // Optional: restore previous state
        // _editor.Clear(); _editor.Append(_previousText);
    }
}
```

```csharp
// DeleteTextCommand.cs
public class DeleteTextCommand : ICommand
{
    private readonly StringBuilder _editor;
    private readonly int _position;
    private readonly int _deleteCount;
    private string _deletedText; // captured for undo

    public DeleteTextCommand(StringBuilder editor, int position, int deleteCount)
    {
        _editor = editor;
        _position = position;
        _deleteCount = deleteCount;
    }

    public void Execute()
    {
        // Capture what we're about to delete
        int actualLen = Math.Min(_deleteCount, _editor.Length - _position);
        _deletedText = _editor.ToString(_position, actualLen);

        // Delete
        _editor.Remove(_position, actualLen);
    }

    public void Undo()
    {
        // Re-insert the deleted text at the same position
        _editor.Insert(_position, _deletedText);
    }
}
```

```csharp
// CommandInvoker.cs
public class CommandInvoker
{
    private readonly Stack<ICommand> _undoStack = new();
    private readonly Stack<ICommand> _redoStack = new();

    public void ExecuteCommand(ICommand cmd)
    {
        cmd.Execute();
        _undoStack.Push(cmd);
        // Clear redo stack when new action is executed
        _redoStack.Clear();
    }

    public void UndoLast()
    {
        if (_undoStack.Count == 0) return;
        var cmd = _undoStack.Pop();
        cmd.Undo();
        _redoStack.Push(cmd);
    }

    public void RedoLast()
    {
        if (_redoStack.Count == 0) return;
        var cmd = _redoStack.Pop();
        cmd.Execute();
        _undoStack.Push(cmd);
    }

    public void ClearHistory()
    {
        _undoStack.Clear();
        _redoStack.Clear();
    }
}
```

```csharp
// Program.cs  (Minimal .NET 8 Console)
using System.Text;

var editor = new StringBuilder();
var invoker = new CommandInvoker;

// Type "Hello "
invoker.ExecuteCommand(new InsertTextCommand(editor, 0, "Hello "));
Console.WriteLine($"After typing: '{editor}'");

// Type "World"
invoker.ExecuteCommand(new InsertTextCommand(editor, editor.Length, "World"));
Console.WriteLine($"After typing 'World': '{editor}'");

// Undo last action (removes "World")
invoker.UndoLast();
Console.WriteLine($"After Undo: '{editor}'");

// Redo last action (restores "World")
invoker.RedoLast();
Console.WriteLine($"After Redo: '{editor}'");

// Bonus: Clear history
invoker.ClearHistory();
Console.WriteLine($"History cleared. Current text: '{editor}'");
```

**Expected Console Output:**
```
After typing: 'Hello '
After typing 'World': 'Hello World'
After Undo: 'Hello '
After Redo: 'Hello World'
History cleared. Current text: 'Hello World'
```

### Decoupling Explanation (Bonus Question Answer):
The **invoker** remains decoupled from concrete command types because it only depends on the `ICommand` abstraction. It calls `Execute()` and `Undo()` through the interface, without knowing whether the command inserts text, deletes text, or performs any other action. This is the core benefit of the pattern — the invoker can manage any command that implements the contract, making the system extensible without modifying the invoker's code.

---

**Ready when you are** — attempt the assignment, and I'll review your code, evaluate correctness, and explain any gaps in your understanding. Or, if you'd like, I can walk through any of the assessment answers in more depth before you proceed.