### Pattern Name Validation
- **Supplied name:** `Mememto` → corrected to **Memento**
- **Valid GoF pattern:** ✅ Yes, one of the original 23
- **GoF Category:** **Behavioral**
- **Intent:** Without violating encapsulation, capture and externalize an object's internal state so that the object can be restored to this state later.
- **Also Known As:** Token

---

## 1. Pattern Overview
<details>
<summary>1. Pattern Overview</summary>

**GoF Definition:**  
Without violating encapsulation, capture and externalize an object's internal state so that the object can be restored to this state later.

**Category:** Behavioral

**Intent:**  
Enable undo/rollback/checkpoint functionality without exposing the originator's internal fields. The memento acts as a "snapshot" that can be stored and restored later.

**Motivation (Example):**  
A text editor supports **Undo (Ctrl+Z)**. When the user types a character, the editor must save the document state before the change. Two approaches fail:
- *Expose all fields publicly* → breaks encapsulation; the caretaker could corrupt state.
- *Deep-copy the entire document* → expensive for large documents, complex types, or non-copyable resources.

**Memento pattern** introduces three roles:
- **Originator:** The object whose state is captured. It knows how to create a memento from itself and restore itself from one.
- **Memento:** A thin object holding the state. It has a limited interface: the originator can access it, but external code (caretaker) cannot inspect or modify it.
- **Caretaker:** Manages the lifecycle of mementos (e.g., an undo stack). It stores and retrieves mementos but never touches their internal contents.

**Also Known As:** Token

**Key Characteristics:**
- Encapsulation preserved — mementos are opaque to the caretaker
- State capture/restore is symmetric: originator ↔ memento
- Caretaker is responsible for storage/undo-logic but not interpretation
- Commonly used for **undo**, **redo**, **checkpoint/restore**, **transaction rollback**, **session serialization**

**Structure Roles (textual UML):**
```
Originator  →  createMemento() → Memento  →  restoreFromMemento()
     ↑                                      ↖
     └───── caretaker stores mementos -----──┘
```
</details>

---

## 2. Problem First
<details>
<summary>2. Problem First</summary>

### Business Problem
In an **enterprise retail system**, orders progress through states: `Draft → Confirmed → Shipped → Delivered`. A requirement arises to support **order cancellation/rollback** at any stage, reverting the order to a previous stable state (e.g., reverting a `Shipped` order back to `Confirmed`), while also auditing what changed. Additionally, the system must support **payment transaction rollback** if inventory reservation fails mid-flow.

### Naive Implementation
1. **Expose all properties publicly** on `Order` so a caller can manually reset them.
   - *Violates encapsulation*; external code can put the object in an invalid state.
2. **Deep-copy the entire `Order` entity** before each state transition, storing copies in a `List<Order>`.
   - *Performance nightmare*: EF Core tracked entities, navigation properties, change-tracking overhead; serializing/deserializing for each edit.
3. **Use Database Snapshots** exclusively.
   - *Too coarse-grained*; can't undo a single business transaction without full DB restore.

### Design Smells
- Tight coupling between state logic and external manipulation.
- No clear ownership of "previous state" responsibility.
- Brittle state transitions; adding a new state requires modifying all callers to manually save/restore.

### Why/When to Use the Pattern
- When **undo/rollback** is needed but exposing internal state is unacceptable.
- When **snapshotting** an object is expensive or impossible (e.g., unserializable resources, DB contexts, file handles).
- When you want to **separate** the *concept of history* from the *business logic* of the object.
- In **retail/order domains** where payment, inventory, and pricing must be coherently rolled back together.

</details>

---

## 3. Visual Architecture
<details>
<summary>3. Visual Architecture</summary>

### UML Class Diagram (Mermaid)
```mermaid
classDiagram
    class Originator {
        +state: string
        +createMemento() Memento
        +setMemento(Memento m)
    }
    class Memento {
        -state: string
        +getState() string
    }
    class Caretaker {
        -history: Memento[]
        +undo(): Memento
        +redo(): Memento
    }
    Originator <|-- Memento : uses
    Caretaker --> Memento : stores
    Caretaker --> Originator : requests memento
```

### Sequence Diagram
```mermaid
sequenceDiagram
    participant C as Caretaker
    participant O as Originator
    participant M as Memento
    
    C->>O: saveState()  // want undo later
    O-->>M: createMemento()  // opaque snapshot
    C-->>M: store Memento in stack
    
    C->>O: restoreState()
    O-->>M: setMemento(M)  // internal restoration
    O->>O: internal state recovered
```

### Participants & Responsibilities
| Role | Responsibility |
|------|----------------|
| **Originator** | knows its own internal state; creates `createMemento()` and `setMemento(memento)`; memento is a friend or inner class |
| **Memento** | stores state; exposes only what originator needs; caretaker sees an opaque type |
| **Caretaker** | decides when to capture state (e.g., before transition); stores mementos in a stack/queue; implements undo/redo logic; never inspects memento internals |

### Execution Flow
1. **Caretaker** signals **Originator** to save state → `originator.createMemento()` → returns a **Memento** encapsulating the current state.
2. **Caretaker** pushes the memento onto its history stack.
3. When **undo** is requested, **Caretaker** pops the latest memento and calls `originator.setMemento(memento)` → originator restores its internal state from the memento.
4. **Redo** follows the same pattern using a forward stack.

</details>

---

## 4. C# Implementation
<details>
<summary>4. C# Implementation</summary>

### Basic Implementation (Classic GoF)
```csharp
// 1. Memento - holds state, opaque to caretaker
public class OrderMemento
{
    public string State { get; }
    public decimal Total { get; }
    public Dictionary<string, int> InventorySnapshot { get; }

    public OrderMemento(string state, decimal total, Dictionary<string, int> inventorySnapshot)
    {
        State = state;
        Total = total;
        InventorySnapshot = inventorySnapshot;
    }
}

// 2. Originator - creates & restores mementos
public class Order
{
    public string Status { get; private set; }
    public decimal Total { get; private set; }
    public Dictionary<string, int> Inventory { get; set; }

    public Order(string status, decimal total, Dictionary<string, int> inventory)
    {
        Status = status;
        Total = total;
        Inventory = inventory;
    }

    // Capture current state into a memento
    public OrderMemento CreateMemento() =>
        new OrderMemento(Status, Total, new Dictionary<string, int>(Inventory));

    // Restore from a memento (encapsulated)
    public void RestoreFromMemento(OrderMemento memento)
    {
        Status = memento.State;
        Total = memento.Total;
        Inventory = new Dictionary<string, int>(memento.InventorySnapshot);
    }

    // Business transitions that snapshot before change
    public OrderMemento Confirm() => CreateMemento(); // snapshot before mutation
    public void ApplyConfirmation()
    {
        Status = "Confirmed";
        // ... recalculate total, reserve inventory, etc.
    }
}

// 3. Caretaker - manages undo/redo stacks
public class OrderUndoRedo
{
    private readonly Stack<OrderMemento> _undoStack = new();
    private readonly Stack<OrderMemento> _redoStack = new();
    private readonly Order _order;

    public OrderUndoRedo(Order order) => _order = order;

    // Capture state before a mutation
    public void SaveForUndo()
    {
        var memento = _order.CreateMemento();
        _undoStack.Push(memento);
        _redoStack.Clear(); // new action invalidates redo
    }

    public void Undo()
    {
        if (_undoStack.Count == 0) return;
        var memento = _undoStack.Pop();
        _order.RestoreFromMemento(memento);
        _redoStack.Push(memento); // now redo is possible
    }

    public void Redo()
    {
        if (_redoStack.Count == 0) return;
        var memento = _redoStack.Pop();
        _order.RestoreFromMemento(memento);
        _undoStack.Push(memento); // restore undo capability
    }
}
```

### Modern C# Implementation (Records + Structural Pattern)
```csharp
// Immutable memento via record (C# 9+)
public record OrderMemento(
    string Status,
    decimal Total,
    IReadOnlyDictionary<string, int> InventorySnapshot
);

// Originator returns a memento; restoration via a factory or method
public class Order
{
    public string Status { get; private init; } // init-only, set internally
    public decimal Total { get; private init; }
    public Dictionary<string, int> Inventory { get; }

    public Order(string status, decimal total, Dictionary<string, int> inventory)
    {
        Status = status;
        Total = total;
        Inventory = inventory;
    }

    // Create memento snapshot
    public OrderMemento Snapshot() =>
        new OrderMemento(Status, Total, Inventory.ToDictionary(kvp => kvp.Key, kvp => kvp.Value));

    // Restore from memento (mutates originator)
    public void Restore(OrderMemento memento)
    {
        Status = memento.Status;
        Total = memento.Total;
        // Replace inventory snapshot
        Inventory.Clear();
        foreach (var kvp in memento.InventorySnapshot)
            Inventory[kvp.Key] = kvp.Value;
    }

    // Example transition with built-in snapshot
    public OrderMemento BeginEdit() => Snapshot();
    public void EndEdit(OrderMemento before) => Restore(before);
}
```

### Collaboration & Execution Flow (Code Walkthrough)
1. **Caretaker** (e.g., ASP.NET Core filter, middleware, or application service) calls `_order.Snapshot()` before a state change.
2. The returned `OrderMemento` is pushed onto an `UndoStack` (could be `IMemoryCache`, SQL table, or Azure Blob).
3. If the user triggers **Undo**, the caretaker calls `_order.Restore(memento)`, which re-applies the previous state *without* exposing `Inventory`, `Total`, or `Status` as public setters.
4. The memento remains a **value object**; even if stored in a DB, it's just a row of primitives/JSON—no reflection needed on the live entity.

### Key C# Design Notes
- **Memento should be a value type or record**—immutable, serializable, cheap to copy.
- **Never expose memento internals to the caretaker**; the caretaker holds `IEnumerable<OrderMemento>` but calls only `originator.Restore(memento)`.
- In EF Core scenarios, the memento is **detached** from the DbContext; it's purely a state container, not an entity.
- For **Azure Service Bus / RabbitMQ** scenarios, mementos can be serialized (System.Text.Json or protobuf) and placed on a queue for "compensation" handlers to replay.

</details>

---

## 5. Enterprise Use Cases
<details>
<summary>5. Enterprise Use Cases</summary>

### Use Case 1: Order State Rollback in Retail ERP
**Requirements:**  
- An `Order` can be `Draft → Confirmed → PaymentAuthorized → Shipped → Delivered`.
- If payment fails after "Confirmed", the order must roll back to `Draft` without losing inventory reservations.
- Audit trail must record *what* state was saved and *when*.

**Implementation:**  
- `Order` exposes `Snapshot()` returning `OrderMemento` (status, reserved inventory dict, total amount).
- `OrderUndoRedo` service sits between the API layer and EF Core `DbContext`.
- Before `Order.Confirm()`, the service saves a memento.
- If payment gateway throws, `Undo()` restores the memento: inventory is released, status goes to `Draft`, total resets.
- Mementos are persisted to SQL via EF Core owned entity for audit.

**Alternatives & Trade-offs:**
| Approach | Pros | Cons |
|----------|------|------|
| Memento | Encapsulation preserved; lightweight snapshots; fine-grained rollback | Requires explicit snapshot calls; memento logic must stay in sync with business rules |
| DB Transaction Rollback | Atomic; no extra code; automatic | Too coarse; can't rollback *part* of a transaction; locks resources |
| Manual Property Copy | Simple; no new types | Breaks encapsulation; error-prone; hard to capture nested state |

---

### Use Case 2: Payment Transaction Compensation
**Requirements:**  
- A checkout flow reserves inventory, creates a payment intent, then confirms.
- If inventory reservation succeeds but payment provider returns an error, *all* changes must be compensated.
- The system must reconstruct the pre-flights state for inventory, cart, and pricing.

**Implementation:**  
- At each step (` ReserveInventory()`, `CreatePaymentIntent()`, `ConfirmPayment()` ), the service calls `SaveMemento()`.
- Mementos capture: `InventorySnapshot`, `CartState`, `PricingDetails`, `UserContext`.
- On failure, a **compensation handler** iterates mementos in reverse, calling `Restore()` on each domain object.
- Mementos are sent to an **Azure Service Bus** `compensation-topic` for asynchronous rollback in distributed systems.

**Trade-offs:**
- Memento + Compensation is **explicit** and **testable**; you can unit-test each restore path.
- Event sourcing (alternative) stores every state change as an event; rollback is rebuilding projection—overkill for simple rollback, but better for audit.

---

### Use Case 3: Document Editor Undo/Redo (Internal Tool)
**Requirements:**  
- An internal ASP.NET Core Blazor editor must support Ctrl+Z / Ctrl+Y.
- The editor hosts a `RichTextBlock` with formatting, images, and cursor position.
- Undo must be fast; storing full DOM copies is too heavy.

**Implementation:**  
- `EditorContent` (originator) has a `Snapshot()` that captures a **JSON serializable** representation of formatting runs, image IDs, and selection offset.
- `UndoStack` is kept in **memory** (per-session, via distributed cache for multi-device).
- Each snapshot is ~2KB; thousands are feasible.
- Undo/Redo buttons call `editor.RestoreSnapshot(memento)` which reinjects formatting via `ITextRange`.

**Why Memento Here?**  
- Avoids re-querying the database for previous versions.
- Keeps the editor **stateless** regarding history; history is a separate concern.
- Simpler than full-blown **Event Sourcing** for a single-user internal tool.

</details>

---

## 6. Practical .NET Application
<details>
<summary>6. Practical .NET Application</summary>

### Project Structure (Minimal API + Clean Architecture Lite)
```
MementoDemo/
├─ MementoDemo.Api/           ← ASP.NET Core Minimal API
├─ MementoDemo.Application/   ← Use cases, services
├─ MementoDemo.Domain/        ← Order, Memento, enums
└─ MementoDemo.Infrastructure/← EF Core, persistence
```

### Key Interfaces & DI Registration
```csharp
// Domain: Order + Memento
public class Order
{
    public int Id { get; set; }
    public string Status { get; private set; } = "Draft";
    public decimal Total { get; private set; }
    public Dictionary<string, int> Inventory { get; } = new();

    public OrderMemento Snapshot() =>
        new OrderMemento(Status, Total, Inventory);

    public void Restore(OrderMemento memento)
    {
        Status = memento.Status;
        Total = memento.Total;
        Inventory.Clear();
        foreach (var kvp in memento.InventorySnapshot)
            Inventory[kvp.Key] = kvp.Value;
    }
}

public record OrderMemento(string Status, decimal Total, IReadOnlyDictionary<string, int> InventorySnapshot);

// Application: UndoRedo Service
public interface IOrderUndoRedo
{
    void SaveForUndo();
    void Undo();
    void Redo();
}

public class OrderUndoRedo : IOrderUndoRedo
{
    private readonly Order _order;
    private readonly Stack<OrderMemento> _undoStack = new();
    private readonly Stack<OrderMemento> _redoStack = new();

    public OrderUndoRedo(Order order) => _order = order;

    public void SaveForUndo()
    {
        var memento = _order.Snapshot();
        _undoStack.Push(memento);
        _redoStack.Clear();
    }

    public void Undo()
    {
        if (_undoStack.Count == 0) return;
        var memento = _undoStack.Pop();
        _order.Restore(memento);
        _redoStack.Push(memento);
    }

    public void Redo()
    {
        if (_redoStack.Count == 0) return;
        var memento = _redoStack.Pop();
        _order.Restore(memento);
        _undoStack.Push(memento);
    }
}

// Minimal API registration (Program.cs)
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddSingleton<Order>(s => new Order());
builder.Services.AddScoped<IOrderUndoRedo, OrderUndoRedo>();

var app = builder.Build();

app.MapPost("/order/confirm", (Order order, IOrderUndoRedo undoRedo) =>
{
    undoRedo.SaveForUndo(); // capture state before mutation
    order.ApplyConfirmation(); // hypothetical method that changes Status, Total
    return Results.Ok(new { order.Status, order.Total });
});

app.MapPost("/order/undo", (IOrderUndoRedo undoRedo) =>
{
    undoRedo.Undo();
    return Results.Ok(new { order.Status }); // simplified
});
```

### ASP.NET Core Integration (Filter/Middleware)
```csharp
public class UndoRedoFilter : IAsyncActionFilter
{
    private readonly IOrderUndoRedo _undoRedo;

    public UndoRedoFilter(IOrderUndoRedo undoRedo) => _undoRedo = undoRedo;

    public async Task OnActionFilterAsync(ActionExecutingContext context, ActionExecutionDelegate next)
    {
        // Save state before action executes (pre-mutation snapshot)
        _undoRedo.SaveForUndo();
        await next();
        // Optional: after success, you might clear redo or keep stack
    }
}

// Apply globally
builder.Services.AddMvc(options =>
{
    options.Filters.Add<UndoRedoFilter>();
});
```

### Configuration & Logging
- **appsettings.json:** configure stack capacity (e.g., keep last 50 undos).
```json
"OrderUndoRedo": { "MaxUndoStack": 50 }
```
- **IOptions:** `OptionsMonitor<OrderUndoRedoSettings>` injected into `OrderUndoRedo` constructor.
- **Serilog/Console:** log each undo/redo action with memento hash (not full state) for audit.
```csharp
_logger.Information("Undo executed. Previous status: {Status}", memento.Status);
```

### Error Handling
- Wrap `Undo()` in a `try/catch`; if restore fails, re-throw a domain-specific exception (`OrderStateCorruptionException`).
- Ensure memento is **captured before** the mutation attempt; if the action itself throws before state changes, the memento is still valid (no-op undo is fine).
- Use `IResult` error responses: `Results.Problem($"Undo failed: {ex.Message}")`.

### Executable Example (Unit-Testable Console Snippet)
```csharp
var order = new Order("Draft", 0m, new Dictionary<string, int> { {"Widget", 10} });
var undoRedo = new OrderUndoRedo(order);

// Simulate: reserve inventory, then confirm
order.Inventory["Widget"] = 5;
undoRedo.SaveForUndo(); // snapshot: Status=Draft, Inventory={Widget=5}

// Mutate
order.Status = "Confirmed";
order.Total = 9.99m;

// Undo should restore Draft state
undoRedo.Undo();
Console.WriteLine($"After Undo: Status={order.Status}, Inventory={order.Inventory.Count} items");
// Expected: Status=Draft, Inventory={Widget=5} (total resets as per restore logic)
```

</details>

---

## 7. SOLID and Design Principles
<details>
<summary>7. SOLID and Design Principles</summary>

### Single Responsibility Principle (SRP)
- **Originator** focuses on business logic & state management; it doesn't need to know *how* history is stored.
- **Caretaker** focuses solely on storage/undo-logic; it doesn't know the originator's internal structure.
- *Benefit:* Changes to undo strategy (e.g., from in-memory stack to Azure Table) don't require modifying the order business logic.

### Open/Closed Principle (OCP)
- New undo behaviors (e.g., **Redo** with branching, or **Versioning** with snapshots) can be added by extending the Caretaker or introducing a new `IMementoProvider` interface, without changing `Originator` or `Memento`.
- *Example:* Introduce `UndoRedoWithComment` that captures a user comment alongside each memento—add a class, don't modify existing ones.

### Liskov Substitution Principle (LSP)
- `OrderMemento` can be substituted for any `IMemento` interface without breaking the Caretaker's expectations (it only stores/restores via the originator).
- If you create `PremiumOrderMemento` with extra fields, the Caretaker must still work with the base `Order` unless you redesign the interface.

### Interface Segregation Principle (ISP)
- The **Memento** exposes a *minimal* interface: the originator can create/restore it; the caretaker only sees an opaque type.
- Caretaker doesn't need methods like `GetState()` or `SetState()`—those belong to the originator only.
- *Result:* Clean separation; caretaker stays ignorant.

### Dependency Inversion Principle (DIP)
- High-level modules (`OrderUndoRedo`) depend on abstractions (`IOrderUndoRedo`, not concrete stacks).
- Low-level modules (`Order`, `OrderMemento`) depend on abstractions too (e.g., `ISnapshotProvider` if you want to plug in DB-backed mementos).
- *Practice:* Define `IMementoSerializer` for JSON/binary serialization; inject into caretaker for persistence.

### Possible Violations & Fixes
| Violation | Symptom | Fix |
|-----------|---------|-----|
| Caretaker inspects memento fields | State corruption; tight coupling | Make memento `private set`/internal; expose only via originator methods |
| Originator creates memento in multiple places | Inconsistent state snapshots | Centralize snapshot logic in a **Memento Factory** or as the *first line* of each business transition |
| Memento serializes EF Core change tracker | Runtime exceptions, tracked entities | Project to a **pure value object** (records/DTO) before snapping; use `AsNoTracking()` context |

### Abstractions Summary
- **`IMemento`** (opaque to caretaker)
- **`IOriginator`** (`CreateMemento()`, `RestoreFromMemento(IMemento)`)
- **`ICaretaker`** (`SaveMemento(IMemento)`, `Undo()`, `Redo()`)
- These interfaces allow **plugging in** different history strategies (linear undo, branching undo, time-travel debug) without touching domain logic.

</details>

---

## 8. Unit Testing
<details>
<summary>8. Unit Testing</summary>

### Test Framework Setup
- xUnit + Moq + FluentAssertions
- Tests verify: undo restores correct state, redo re-applies, stack limits, idempotency.

### Sample Test Class
```csharp
public class OrderUndoRedoTests
{
    private readonly Order _order;
    private readonly OrderUndoRedo _sut;

    public OrderUndoRedoTests()
    {
        _order = new Order("Draft", 0m, new Dictionary<string, int> { {"A", 10}, {"B", 5} });
        _sut = new OrderUndoRedo(_order);
    }

    [Fact]
    public void SaveForUndo_CapturesCurrentState()
    {
        // Act
        _sut.SaveForUndo();

        // Assert
        var memento = _sut.GetUndoMemento(); // internal helper or expose via protected/internal for testing
        // In production, you'd test via observable effects; here we test internals for brevity
        _order.Status.ShouldBe("Draft");
    }

    [Fact]
    public void Undo_RestoresPreviousState()
    {
        // Arrange: save, then mutate
        _sut.SaveForUndo();
        _order.Status = "Confirmed";
        _order.Total = 29.99m;

        // Act
        _sut.Undo();

        // Assert
        _order.Status.ShouldBe("Draft");
        _order.Total.ShouldBe(0m);
    }

    [Fact]
    public void Redo_ReAppliesUndoedState()
    {
        _sut.SaveForUndo();
        _order.Status = "Shipped";
        _sut.Undo(); // now Draft

        // Act
        _sut.Redo();

        // Assert
        _order.Status.ShouldBe("Shipped");
    }

    [Fact]
    public void Undo_WhenNoHistory_DoesNothing()
    {
        // Act
        var ex = Record.Exception(() => _sut.Undo());

        // Assert
        ex.ShouldBeNull(); // no exception, just no-op
    }

    [Fact]
    public void Undo_ThenRedo_ThenUndo_WorksStack()
    {
        _sut.SaveForUndo();
        _order.Status = "Confirmed";
        _sut.Undo();      // Draft
        _sut.Redo();      // Confirmed
        _sut.Undo();      // Draft again

        _order.Status.ShouldBe("Draft");
    }
}
```

### Testing Memento Serialization (Integration-Level)
```csharp
[Fact]
public void Memento_CanBeSerializedAndDeserialized()
{
    var original = new OrderMemento("Confirmed", 19.99m, new Dictionary<string, int> { {"Widget", 3} });
    var json = JsonSerializer.Serialize(original);
    var restored = JsonSerializer.Deserialize<OrderMemento>(json);

    restored.Should().BeEquivalentTo(original);
    restored.Status.ShouldBe("Confirmed");
}
```

### Testability Considerations
- **Memento should be a record/value object**—easy to construct in tests.
- **Caretaker logic is pure** (stack operations)—easy to unit test in isolation.
- **Originator + Memento coupling:** To avoid fragile tests, keep memento creation (`Snapshot()`) as a *single method* on the originator; tests only need to call that method, not replicate its internals.
- **Avoid testing private fields** of memento from outside; instead, test *behavior* (restore results in expected state).
- In **EF Core** scenarios, test that mementos are *detached* from the context before serialization; use `context.Entry(memento).State = EntityState.Detached` if memento were an entity (which it shouldn't be).

</details>

---

## 9. Advantages and Trade-offs
<details>
<summary>9. Advantages and Trade-offs</summary>

### Advantages
| Category | Detail |
|----------|--------|
| **Encapsulation** | Originator's internal state is never exposed to caretaker; memento is a black box. |
| **Lightweight** | Mementos typically hold only primitives or small DTOs; no heavy DB round-trips needed for in-memory history. |
| **Flexible Storage** | Mementos can be kept in memory, serialized to DB, sent to Azure Service Bus, or kept in a `ConcurrentBag` for distributed undo. |
| **Clear Separation** | History management (caretaker) is separated from business logic (originator). |
| **Undo/Redo Out of the Box** | Symmetric restore/backup without re-implementing state machines. |
| **Testability** | Each component can be tested in isolation; mementos are deterministic. |

### Trade-offs / Disadvantages
| Issue | Impact | Mitigation |
|-------|--------|------------|
| **Memory Overhead** | Each snapshot holds a copy of state; deep entity graphs can be expensive. | Snap only *changed* or *critical* fields; use incremental snapshotting; limit stack size. |
| **State Drift** | If originator's internal invariants aren't fully captured, restore may leave object in invalid state. | Ensure `Restore()` resets *all* mutable fields; use total replacement (clear then populate) rather than partial update. |
| **Not Suitable for Long-Term History** | Keeping thousands of mementos in memory is fine; persisting them long-term may require compression or event sourcing. | Use memento for *recent* undo (e.g., last 20 actions); archive older history via event sourcing or snapshots. |
| **Coupling via Memento Signature** | If originator changes fields, memento class may need regeneration. | Make memento generation automatic via **reflection** or **source generators** (rare; prefer explicit for clarity). |
| **Overengineering for Simple Apps** | A small app may never need undo; adding Memento adds classes/ceremony. | Start with manual copy; switch to Memento only when undo requirements solidify. |

### Simpler Alternatives
- **Manual Property Copy:** For 2-3 state variables, simply copy before mutation; no need for a memento class.
- **Database Transaction Rollback:** If the whole operation is a single DB transaction, `COMMIT/ROLLBACK` is sufficient; memento adds value when you need *in-memory* or *cross-service* rollback.
- **Command Pattern (with State Snapshot):** Command pattern often *uses* memento internally to capture state. If you already have commands, consider embedding memento inside the command object.

### When to Choose Memento Over Alternatives
- ✅ You need **fine-grained undo** (per-action, not just transaction-level).
- ✅ The object's state is **expensive to recreate** or **non-trivial** (EF entities, rich text, formatting).
- ✅ You need to **encapsulate** the snapshot logic; caretaker shouldn't know *how* state is saved.
- ✅ You may need to **externalize** history (e.g., send mementos to a queue for distributed compensation).
- ❌ You only need **transactional rollback** within a single DB write → use EF Core's `SaveChanges()` / `Rollback` (if using raw ADO) or ambitransaction.
- ❌ You're building **event-sourced** systems from scratch → consider Event Sourcing first; memento can coexist but is a different trade-off.

</details>

---

## 10. Pattern Comparison
<details>
<summary>10. Pattern Comparison</summary>

### Memento vs. State
| Aspect | Memento | State |
|--------|---------|-------|
| **Intent** | Without violating encapsulation, capture & restore externalized state. | Allow an object to alter its behavior when its internal state changes. |
| **Structure** | Three roles: originator, memento, caretaker. | Context + concrete states; states often have reference to context. |
| **Encapsulation** | Memento is opaque to caretaker; originator controls access. | State objects often expose context interface; less encapsulation barrier. |
| **When to Use** | Undo/rollback/checkpoint. | Dynamic behavior switching based on state (e.g., workflow states, finite automata). |
| **Misconception** | "Memento is just a snapshot for undo." | "State pattern is for behavior switching." |

### Memento vs. Command
| Aspect | Memento | Command |
|--------|---------|---------|
| **Intent** | Capture/restore object state. | Encapsulate a request as an object; parameterize clients with different requests. |
| **What They Store** | Snapshot of originator's fields at a point in time. | All information to execute/undo a business action (target, arguments). |
| **Undo Implementation** | Restore originator from memento. | Call `command.Undo()` (which may use memento internally). |
| **Combined Use** | **Command often uses Memento** to know *what* to undo. | Command may store a memento inside itself for undo. |
| **Example** | Order snapshot before confirmation. | `PlaceOrderCommand` with `Execute()` and `Undo()` that restocks inventory. |

### Memento vs. Versioning / Event Sourcing
| Aspect | Memento | Event Sourcing / Versioning |
|--------|---------|----------------------------|
| **Granularity** | Snapshots at discretionary points (before mutations). | Every domain event is persisted; full history. |
| **Storage Cost** | Low to moderate (controlled snapshots). | Higher (every change is an event). |
| **Queryability** | Restore to a specific snapshot; not easy to query "what changed between X and Y". | Rich query ability: project current state from event stream. |
| **Use Case** | Recent undo/redo, checkpoint, rollback. | Audit trail, complex rebuild, temporal queries. |
| **Misconception** | "Memento replaces event sourcing." | "Event sourcing is just memento at scale." |

### Selection Criteria cheat sheet
| Scenario | Recommended Pattern |
|----------|----------------------|
| Need Ctrl+Z in a text editor or form | **Memento** (with caretaker stack) |
| Object behaves differently in `Draft` vs `Shipped` vs `Cancelled` | **State** pattern |
| Want to encapsulate a business action (place order, ship) with undo | **Command** (often *uses* Memento internally) |
| Need full audit trail, rebuildable state, temporal queries | **Event Sourcing** |
| Simple property tweak, no real history needed | **Manual copy** (simplest) |

### Misconceptions & Gotchas
1. **"Memento is just a deep copy."**  
   - A deep copy is a *mechanism*; Memento is a *pattern* that defines the roles, encapsulation, and lifecycle. The memento may not even be a copy—it could be a reference to an immutable snapshot.

2. **"Caretaker can inspect memento."**  
   - If the caretaker needs to know *what* changed, the pattern is broken. Either add a `GetChanges()` method to the originator (breaking encapsulation) or use **Delta/Diff** pattern separately.

3. **"Memento must be serializable."**  
   - Not mandatory. In-memory only scenarios don't need serialization. If you need persistence, make it serializable, but keep the *interface* agnostic.

4. **"Undo = Memento."**  
   - Undo is the *action*; Memento is the *mechanism*. You can have undo without memento (e.g., command pattern with explicit undo methods), and memento without undo (e.g., checkpoint/restore for crash recovery).

</details>

---

## 11. Architecture Decision Scenario
<details>
<summary>11. Architecture Decision Scenario</summary>

### Enterprise Problem
A mid-sized retail chain is refactoring its order management system. The current monolithic service has **no undo/rollback** capability. If a payment is authorized but inventory reservation fails, the order enters an inconsistent state: payment is captured, inventory is not reserved, and the customer is charged without receiving goods. The business requires:
- **Fine-grained undo** per business transaction (payment, inventory, pricing).
- **Auditability**—who rolled back, when, and why.
- **Distributed compensation**—if the order service calls an external warehouse API and a payment gateway, failures must be compensated asynchronously.
- **Low latency**—undo should not trigger a full DB transaction or service restart.

### Requirements Analysis
| Requirement | Implication |
|-------------|-------------|
| Fine-grained undo per transaction | Need to capture state *before* each step (payment authorize, inventory reserve, price apply). |
| Audit trail | Mementos must store enough metadata (timestamp, operator, correlation ID) without exposing sensitive data. |
| Distributed compensation | Mementos may need to travel to a compensation service (queue/messages). |
| No full DB transaction rollback | Memento must be in-memory or lightweight external store; restore is in-process. |
| Support for future "time-travel" debugging | History should be retainable; maybe persisted to blob storage after N generations. |

### Solution Selection
**Chosen Pattern: Memento (with Command combination)**  
- **Originator:** `Order` aggregate root (status, inventory dict, total, payment status).
- **Memento:** `OrderSnapshot` record (status, frozen inventory snapshot, total, payment ID, correlation ID).
- **Caretaker:** `OrderUndoRedoService` — in-memory stack for the current HTTP request; after N undos, snapshots are offloaded to **Azure Blob Storage** or **SQL Table** for long-term retention.
- **Command Pattern** wraps each business step (`AuthorizePaymentCommand`, `ReserveInventoryCommand`). Each command *holds* a memento snapshot of the order *before* execution. On failure or explicit rollback, the command uses its captured memento to restore the order.

**Why Not Event Sourcing?**  
- Event sourcing would require replaying all events to restore state, which is overkill for per-transaction undo. Memento gives instant restore.

**Why Not Full DB Transaction?**  
- The system spans multiple bounded contexts (order, inventory, payment). A single DB transaction can't span external APIs. Memento + compensation messages can.

### Justification
- **Encapsulation preserved:** `Order` exposes `Snapshot()` and `Restore(Memento)`; the rest of the system (caretaker, commands) never touches `Inventory` or `Total` directly.
- **Performance:** Snapshotting an `Order` is just copying a `Dictionary<string, int>` and a few decimals—microseconds, not seconds.
- **Flexibility:** The same memento structure can be reused for:
  - In-process undo/redo (stack).
  - Persistence to SQL for crash recovery.
  - Serialization to JSON and sending to a compensation queue.
- **Testability:** Each command's undo logic is simply `order.Restore(itsMemento)`—easy to unit test in isolation.

### Alternatives Considered & Rejected
| Alternative | Reason for Rejection |
|-------------|----------------------|
| **Database Transaction Rollback** | Can't span external payment/gateway calls; too coarse; locks tables for duration. |
| **Manual State Copy in Caller** | Caller (API controller) would need to know every field; violates encapsulation; brittle when new fields added. |
| **Event Sourcing from Day 1** | High initial complexity; requires projection infrastructure; not needed for limited undo scope. |
| **Custom Serialization of EF Entities** | EF Core change-trackers are not serializable; requires DTO projection overhead; error-prone. |

### Trade-offs Accepted
- **Added Complexity:** New types (`OrderSnapshot`, `IUndoRedoService`) and interface contracts.
- **State Synchronization:** Developer must ensure `Snapshot()` captures *all* mutable fields that could affect business invariants; missing a field = broken undo.
- **Stack Size Limit:** In-memory undo is limited; beyond N steps, snapshots must be persisted (adds I/O latency for those steps).

### Architectural Guidelines (Senior Takeaway)
1. **Capture memento *before* mutation** — never after; the whole point is "what did things look like before?".
2. **Make memento a value object** — immutable, serializable, cheap to copy.
3. **Inject the undo service as a dependency** — allows swapping in-memory for distributed without changing business code.
4. **Combine with Command** — commands own their mementos; this gives you both "what action was performed" and "what state it captured".
5. **Persist after N generations** — don't keep infinite history in RAM; configure a threshold (e.g., every 20 undos, flush to blob storage and clear the RAM stack).

</details>

---

## 12. Knowledge Assessment
<details>
<summary>12. Knowledge Assessment</summary>

### Conceptual Questions
1. **What three roles does the Memento pattern define, and what is the primary responsibility of each?**
2. **How does Memento preserve encapsulation compared to exposing fields publicly or deep-copying the entire object?**
3. **Why is the Memento considered "opaque" to the Caretaker? What would happen if the Caretaker inspected its internal fields?**
4. **In what scenario would you choose Memento over Event Sourcing? What about the reverse?**

### Implementation Questions
5. **Write a minimal `Originator` class with a `Snapshot()` method and a `Restore(Memento)` method in C#. The Memento should be a `record`.**
6. **Write the `Caretaker` class that stores mementos in a `Stack` and implements `Undo()` and `Redo()`.**
7. **How would you modify the Memento to support serialization for storage in SQL Server? What interface changes are needed?**

### Scenario-Based Questions
8. **You have an `Order` aggregate with status, a `Dictionary<string, int>` for inventory, and a `decimal Total`. Before calling `PaymentGateway.Charge()`, you need to support undo. Sketch the code flow: snapshot → mutation → undo. Where does the memento live? Who owns it?**
9. **In a distributed system using Azure Service Bus, a `PlaceOrderCommand` fails after inventory reservation but before payment confirmation. How would you use Memento to compensate (rollback) the order state? Draw the message flow.**
10. **An ASP.NET Core Minimal API endpoint applies a discount to an order. The discount must be undoable. Describe how you would integrate Memento with a filter or middleware, and how the redo stack would be cleared on a new action.**

### Architecture Questions
11. **If the order domain grows to include subscription renewals, geographic pricing, and gift cards, how would you ensure the Memento remains focused and doesn't become a "god object" capturing unrelated state?**
12. **You're reviewing a teammate's code: the `Caretaker` class has a method `GetMementoState()` that returns the internal `Status` of a memento. What design smell does this indicate? How would you refactor?**

### Tricky / Interview Questions
13. **Can the Memento pattern work without the Caretaker? Explain a valid use case where an Originator creates and stores its own mementos.**
14. **If two originators share the same Memento type, but have different internal structures, what violation occurs? How do you prevent it?**
15. **You're told: "Memento is just a deep copy with extra steps." Defend or refute this statement with at least two technical reasons.**
16. **Design a "versioned memento" that allows branching undo (e.g., user A undoes, user B undoes independently on the same order). What changes to the pattern are required?**

---

**Please attempt to answer any 3 of the above questions (or all if you wish). I will review your answers and reveal model solutions with design rationale.**

### Knowledge Assessment – Model Answers (Senior Architect Perspective)

**1. Three GoF Memento Roles & Primary Responsibilities**

| Role | Primary Responsibility |
|------|------------------------|
| **Originator** | Knows its own internal state. Exposes `createMemento()` and `setMemento(memento)`. Guarantees that only valid state snapshots are produced and that `restoreFromMemento()` reinstates a consistent object graph. |
| **Memento** | A thin, typically immutable value object that stores the originator's state. Purposefully has a **limited interface**: the originator can read/restore from it, but external code (caretaker) cannot inspect or modify its internals. |
| **Caretaker** | Owns the memento lifecycle. Decides *when* to capture state (e.g., before a mutation), stores mementos in a stack/queue, and implements `undo()` / `redo()` by passing mementos back to the originator. **Never** inspects or mutates the memento's internal fields. |

---

**2. How Memento Preserves Encapsulation (vs. Naive Alternatives)**

- **Public fields**: Exposes every internal detail. Callers can put the object in an invalid state. Tight coupling; any change to the originator's fields forces callers to update.
- **Deep-copy**: Copies everything, including EF Core change-trackers, non-serializable resources (file handles, DB connections), and navigational properties. Expensive, error-prone, and often impossible without reflection or serialization overhead.
- **Memento**: The originator *controls* what's captured via an explicit method (`Snapshot()`). The memento only holds primitives or serializable DTOs. The caretaker receives an **opaque token**—it stores and passes it along but cannot read its contents. Restoration happens through the originator's `Restore(memento)` method, which re-establishes invariants. This decouples *what* is saved from *who* saves it.

---

**3. Why Memento Is "Opaque" to the Caretaker & Risk of Inspection**

- The memento type is designed with **no public setters** or getter methods accessible to the caretaker. In C#, this is achieved by making the memento a `record` with `init`-only properties, or by exposing a `private set`/internal API that only the originator uses.
- If the caretaker inspects memento fields (e.g., `memento.State`), it breaks the pattern's contract. Results in:
  - Tight coupling to memento's concrete structure.
  - Future refactors of the originator's state force changes to the caretaker—defeating the pattern's purpose.
  - Potential state corruption if the caretaker mutates the memento.
- The caretaker's interface should be minimal: `SaveMemento(memento)`, `Undo()`, `Redo()`. Any query about "what changed" should be handled by the originator, not the caretaker.

---

**4. Memento vs. Event Sourcing: When to Choose Which**

| Aspect | Memento | Event Sourcing |
|--------|---------|----------------|
| **Granularity** | Discretionary snapshots (e.g., before each business transaction). | Every domain event is persisted; full history. |
| **Restore Speed** | Instant: swap in a saved snapshot. | Replay events from storage to reconstruct state. |
| **Storage Cost** | Low to moderate (controlled number of snapshots). | Higher (every change is an event). |
| **Primary Use Case** | Undo/redo, checkpoints, rollback, distributed compensation. | Audit trails, temporal queries, rebuildable projections, complex domain history. |
| **Choosing Memento** | You need fast, fine-grained undo within a single process or request. You want to avoid replay overhead. | You need auditability, can tolerate replay cost, need to query "what happened over time," or you're building a CQRS/ES system from the ground up. |
| **Coexistence** | Mementos can be the *projection* of ES snapshots (e.g., periodic full-state snapshots stored alongside events). |

---

**5. Minimal `Originator` + `record` Memento in C#**

```csharp
// 1. Memento – immutable, serializable, opaque to caretaker
public record OrderMemento(
    string Status,
    decimal Total,
    IReadOnlyDictionary<string, int> InventorySnapshot);

// 2. Originator – creates & restores mementos
public class Order
{
    public string Status { get; private set; } = "Draft";
    public decimal Total { get; private set; }
    public Dictionary<string, int> Inventory { get; } = new();

    public Order(string status, decimal total, Dictionary<string, int> inventory)
    {
        Status = status;
        Total = total;
        Inventory = inventory;
    }

    // Capture current state → returns opaque memento
    public OrderMemento Snapshot() =>
        new OrderMemento(Status, Total, Inventory.ToDictionary(kvp => kvp.Key, kvp => kvp.Value).ToReadOnlyDictionary());

    // Restore from memento – originator controls invariant compliance
    public void Restore(OrderMemento memento)
    {
        Status = memento.Status;
        Total = memento.Total;
        Inventory.Clear();
        foreach (var kvp in memento.InventorySnapshot)
            Inventory[kvp.Key] = kvp.Value;
    }
}
```

---

**6. Caretaker: Stack-Based Undo/Redo**

```csharp
public class OrderUndoRedo
{
    private readonly Order _order;
    private readonly Stack<OrderMemento> _undoStack = new();
    private readonly Stack<OrderMemento> _redoStack = new();

    public OrderUndoRedo(Order order) => _order = order;

    // Capture state *before* a mutation
    public void SaveForUndo() => _undoStack.Push(_order.Snapshot());

    // Restore previous state; redo becomes possible
    public void Undo()
    {
        if (_undoStack.Count == 0) return;
        var memento = _undoStack.Pop();
        _order.Restore(memento);
        _redoStack.Push(memento);
    }

    // Re-apply the undone state
    public void Redo()
    {
        if (_redoStack.Count == 0) return;
        var memento = _redoStack.Pop();
        _order.Restore(memento);
        _undoStack.Push(memento);
    }
}
```

---

**7. Making Memento Serializable for SQL Server Storage**

- **Make it a record** (auto-serializable with `System.Text.Json` or `Newtonsoft.Json`).
- **EF Core configuration**: Map it as an `Owned` entity or JSON column.

```csharp
// In DbContext configuration
builder.Entity<Order>()
    .Property(o => o.CurrentSnapshot)
    .HasColumnType("nvarchar(max)") // JSON column
    .HasConversion(
        v => JsonSerializer.Serialize(v),
        v => JsonSerializer.Deserialize<OrderMemento>(v));
```

- **Interface change (optional)**: If you want a generic memento contract, introduce `interface IMemento<out T> { T Restore(Originator); }` but the pattern typically keeps memento concrete and originator-driven.
- **Caretaker**: Stores `IEnumerable<IMemento>` in a SQL table (owning entity with `OrderId`, `GeneratedAt`, `MementoJson`). No logic inside the memento row—just blob + metadata.

---

**8. Code Flow: Order → Payment Gateway → Undo**

```
1. API endpoint: Apply discount → before mutation:
   ├─ _undoRedo.SaveForUndo()               // calls _order.Snapshot()
   └─ Memento m = new OrderMemento(Status, Total, Inventory) → pushed to undo stack

2. Mutation executes:
   ├─ order.AppliesDiscount(10%)           // Status/Total/Inventory may change
   └─ PaymentGateway.Charge(order)         // may succeed or fail

3. User clicks "Undo":
   ├─ _undoRedo.Undo()
   ├─ memento = _undoStack.Pop()
   └─ order.Restore(memento)                // Status→previous, Total→snapshot, Inventory→frozen snapshot
```

- **Where memento lives**: In the `OrderUndoRedo` service instance, typically **scoped per HTTP request** (via DI in ASP.NET Core). If persistence across requests is needed, serialize the memento to SQL/Redis and reconstitute on next request.
- **Who owns it**: The orchestrator (command, service, or middleware) that initiates the state change. The originator (`Order`) *creates* it, but the caretaker/service *owns* the stack.

---

**9. Distributed Compensation with Azure Service Bus + Memento**

**Scenario**: `PlaceOrderCommand` runs: reserve inventory → authorize payment. Payment gateway fails *after* inventory is reserved.

**Message Flow**:

```
PlaceOrderCommand
   │
   ├─ InventoryService.Reserve(/* items */)
   │    └─ Captures memento M1: Order state BEFORE reservation
   │         (Status=Confirmed, InventorySnapshot, Total)
   │
   ├─ PaymentService.Authoryze(/* amount */)
   │     └─ Fails → compensation path triggered
   │
   └─ CompensateOrder message sent to Order Service (via SB topic/subscription)
          │
          ├─ Order Service receives message
          ├─ Retrieves M1 from command payload (or DB)
          ├─ Calls order.Restore(M1)
          │     → Releases inventory, resets Status=Draft, Total restored
          └─ Publishes OrderRollbackCompleted
```

**Key Points**:
- Each command/step **carries its own memento** of the order state *before* that step executed.
- The compensation message doesn't need a DB round-trip; the snapshot travels with the message.
- Memento ensures the restore logic is **identical** to the original undo path, without exposing internal fields to the bus.

---

**10. ASP.NET Core Minimal API: Undoable Discount Endpoint**

```csharp
// Middleware / filter that snapshots before action execution
public class UndoRedoFilter : IAsyncActionFilter
{
    private readonly IOrderUndoRedo _undoRedo;
    public UndoRedoFilter(IOrderUndoRedo undoRedo) => _undoRedo = undoRedo;

    public async Task OnActionFilterAsync(ActionExecutingContext context, ActionExecutionDelegate next)
    {
        // 1. Snapshot BEFORE the action mutates state
        _undoRedo.SaveForUndo();

        // 2. Execute action (discount applied, order modified)
        await next();

        // 3. After success: clear redo stack (new action invalidates prior redo)
        _undoRedo.ClearRedoStack(); 
    }
}

// Registration
builder.Services.AddScoped<IOrderUndoRedo, OrderUndoRedo>();
builder.Services.AddMvc(options => options.Filters.Add<UndoRedoFilter>());

// Endpoint – user applies discount
app.MapPost("/order/apply-discount", (Order order, ...) =>
{
    // _undoRedo already snapped before this method runs
    order.ApplyDiscount(10); // mutates order.Status/Total/Inventory
    return Results.Ok(order);
});

// Undo endpoint
app.MapPost("/order/undo", (IOrderUndoRedo undoRedo) =>
{
    undoRedo.Undo();
    return Results.Ok(new { Status = order.Status });
});

// Redo endpoint (optional)
app.MapPost("/order/redo", (IOrderUndoRedo undoRedo) =>
{
    undoRedo.Redo();
    return Results.Ok(new { Status = order.Status });
});
```

**Redo stack clearing on new action**: In the filter's `OnActionExecuting`, call `_undoRedo.ClearRedoStack()`. This ensures that each new business operation starts fresh undo history, which is the standard UI/UX expectation.

---

**11. Keeping Memento Focused in a Growing Domain (Subscriptions, Pricing, Gift Cards)**

- **Capture only invariants**: The memento should contain *exactly* the fields needed to restore the order to a valid pre-transaction state. If subscriptions, geographic pricing, and gift cards don't affect the specific undo scope (e.g., "undo last discount application"), **don't include them**.
- **Decompose mementos**: Instead of one giant `OrderMemento`, use **separate, focused snapshots**:
  - `DiscountSnapshot` (status, applied discount, total impact)
  - `InventorySnapshot` (reserved items, quantities)
  - `PricingSnapshot` (base price, taxes, currency)
  The caretaker holds a `List<ISnapshot>`; undo iterates in reverse, restoring each concern.
- **Project to DTO/record**: Inside `Snapshot()`, explicitly map only needed properties; exclude EF navigation properties, tracked entities, or computed fields.
- **Factory or Builder pattern**: If different transactions snapshot different fields, use a `OrderMementoFactory` that builds the appropriate memento based on the operation type.

---

**12. `GetMementoState()` on Caretaker: Design Smell & Refactor**

- **Smell**: Violates **Interface Segregation Principle (ISP)** and breaks encapsulation. The caretaker should be agnostic to memento internals. If it needs state for logging/auditing, it's a sign the pattern is being misused or the originator's snapshot method is incomplete.
- **Refactor options**:
  1. **Remove the method**. If audit info is needed, have the originator provide a `GetAuditDescription()` or use a separate `OrderAudit` service that listens to restore events.
  2. **Add a minimal, pattern-conformant accessor**: e.g., `memento.Accept(IVisitor)` but only if you truly need read-only introspection; otherwise, keep it opaque.
  3. **Repurpose the responsibility**: If the caretaker *must* know "what changed," consider the **Command pattern** instead—commands inherently know what they did and can report it.

---

**13. Can Memento Work Without a Caretaker?**

**Yes.** Valid use case: an **originator that self-manages its own mementos**. Example: a text editor's document object maintains an internal `Stack<Memento>` for undo/redo. The document creates snapshots, stores them, and restores them without a separate caretaker object. The pattern's core intent—*encapsulated state capture/restore*—still applies; the caretaker is just a **separation of concerns** choice, not a hard requirement.

---

**14. Two Originators Sharing the Same Memento Type: Violation & Prevention**

- **Violation**: Liskov Substitution Principle (LSP) breach. If `OriginatorA` and `OriginatorB` both use `OrderMemento` but with different internal state structures, restoring A's memento to B (or vice versa) corrupts state. The memento becomes a **leaky abstraction** that inadvertently shares implementation details between unrelated domains.
- **Prevention**:
  - Make memento types **per-originator** (e.g., `OrderMemento`, `SubscriptionMemento`).
  - If you need a common contract, use a **generic interface**: `IMemento<TOriginator>` where the type parameter locks the memento to its originator at compile time.
  - Favor **factory methods** inside each originator: `order.CreateSnapshot()` returns an `OrderMemento`; never pass mementors across originator boundaries.

---

**15. Defending/Refuting: "Memento is just a deep copy with extra steps"**

**Refute with two technical reasons:**

1. **Encapsulation + Invariant Guarantee**: A deep copy blindly copies memory; it may capture an inconsistent object graph (e.g., partially updated EF entities, non-serializable resources). Memento is **created via the originator's explicit method**, ensuring only valid, well-formed state is snapshot. The originator can decide *what* to expose, leaving out derived/computed fields that would make a deep copy bloated or invalid.

2. **Role Separation + Lifecycle Management**: The pattern defines three distinct roles (originator, memento, caretaker) with clear responsibilities. The caretaker can store mementos in stacks, queues, SQL, or Azure Blobs without knowing their contents. A deep copy is a mechanical operation with **no defined roles**, no inherent undo/redo orchestration, and no support for distributed compensation or versioned history. The pattern adds **architecture**, not just bytes.

---

**16. "Versioned Memento" for Branching Undo (Multiple Users/Independents on Same Order)**

- **Requirement**: User A and User B independently undo/redo on the same order without interfering.
- **Changes to the pattern**:
  1. **Memento adds a `BranchId` / `Version` field** (e.g., `Guid` per session/user).
  2. **Caretaker becomes per-user/session**: `ConcurrentDictionary<userId, Stack<Memento>>` instead of a single linear stack.
  3. **Undo navigates the user's own branch**: `undo(userId)` pops from that user's stack. If they need to merge branches, introduce a **common ancestor memento** and merge logic.
  4. **Command pattern integration**: Each command carries its `BranchId`; on undo, the command restores to the memento tagged with that branch, then pushes a new memento at the new state version.
  5. **Optional: Delta-based mementos**—instead of full state snapshots, capture diffs relative to the branch's parent, reducing storage.

- **Result**: You still have the same three roles, but the **caretaker's storage strategy** and **memento's metadata** evolve to support concurrency and branching, without touching the originator's core state logic.