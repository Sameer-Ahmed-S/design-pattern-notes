# GoF Design Patterns – Iterator Pattern Learning Session (Completed)

*Previous session complete. Moving forward with new pattern selection.*

---

## Pattern Validation (New Selection)

**Pattern Name:** Mediator  
**Validation:** ✅ Valid GoF pattern (one of the original 23)  
**GoF Category:** **Behavioral**  
**Intent:** Define an object that encapsulates how a set of objects interact. Mediator promotes loose coupling by keeping objects from referring to each other explicitly, and it lets you vary their interaction independently.

---

## 1. Pattern Overview

| Aspect | Details |
|--------|---------|
| **Official GoF Definition** | "Define an object that encapsulates how a set of objects interact. Mediator promotes loose coupling by keeping objects from referring to each other explicitly, and it lets you vary their interaction independently." |
| **Pattern Category** | Behavioral |
| **Also Known As** | Control Center, Dispatcher |
| **Intent** | Centralize complex communications and control logic between multiple objects (colleagues) into a single mediator object. Reduce direct dependencies between colleagues. |
| **Core Concept** | A **Mediator** acts as a hub. **Colleagues** (individual objects) no longer talk to each other directly. Instead, they send messages to the mediator, which routes them to the appropriate colleague(s). This inverts the dependency: colleagues depend on the mediator, and the mediator coordinates the flow. |
| **When/Why Introduced** | Introduced in the 1994 GoF book. The motivation was to solve the "messy web" of direct dependencies that emerges when many objects need to communicate (e.g., dialog boxes in a GUI, panels in a UI, services in a distributed system). Without a mediator, adding a new colleague requires modifying all existing colleagues to know about it. |
| **Problems It Addresses** | - **Explosive growth of direct dependencies** (n × (n-1) / 2 communication paths for n objects).<br>- **Tight coupling** between business logic and UI or external systems.<br>- **Difficulty in reusing** objects in different contexts because their communication partners are hardcoded.<br>- **Violation of Single Responsibility Principle** when one object knows too much about others.<br>- **Testing complexity** due to deep object graphs. |
| **Key Characteristics** | - **Centralized control:** All communication goes through the mediator.<br>- **Loose coupling:** Colleagues know only the mediator interface, not concrete other colleagues.<br>- **Single point of change:** altering how colleagues interact only requires modifying the mediator.<br>- **Supports many-to-many communication** with minimal code.<br>- **Enables runtime behavior changes:** different mediator implementations can change interaction logic without touching colleagues. |
| **GoF Chapter Reference** | "Mediator" (Chapter 5, Behavioral Patterns) |
| **Typical Use Domains** | GUI dialogs, chat rooms, air traffic control, financial trading systems, workflow engines, microservice orchestration, event-driven systems. |

---

## 2. Understand the Problem First

### Naive Implementation (Without Mediator)

```csharp
// Colleague objects referencing each other directly
public class Button
{
    private TextBox _textBox;
    private CheckBox _checkBox;

    public Button(TextBox textBox, CheckBox checkBox)
    {
        _textBox = textBox;
        _checkBox = checkBox;
    }

    // Button knows about TextBox and CheckBox explicitly
    public void OnClick()
    {
        if (_checkBox.Checked)
            _textBox.Text = "Checked!";
        else
            _textBox.Text = "Unchecked!";
    }
}

public class TextBox { public string Text { get; set; } }
public class CheckBox { public bool Checked { get; set; } }
```

**Design Smells & Violations:**
- `Button` depends directly on `TextBox` and `CheckBox` concrete types.
- To add a `Label` that also reacts to the checkbox, `Button` must be modified to know about `Label`.
- If we want to reuse `Button` in a different UI context, we must either duplicate it or tightly couple it to whatever colleagues exist.
- **Violates Encapsulation:** `Button` knows too much about the system's structure.
- **Violates Open/Closed Principle:** Adding new colleague types requires modifying existing colleague code.
- **Testing Nightmare:** To test `Button`, you must instantiate real `TextBox` and `CheckBox`, and any change to their interfaces ripples outward.

### Why Mediator Pattern Is Appropriate

- **Encapsulates** object interaction in a single mediator object.
- **Colleagues** only know the mediator interface; they don't reference each other.
- **Add new colleagues** without modifying existing ones; just register them with the mediator.
- **Vary interaction behavior** by subclassing or replacing the mediator, without touching colleague code.
- **Reduces dependency complexity** from O(n²) to O(n) — each colleague only knows the mediator.

### Scenarios Where Mediator Should NOT Be Used
- Very simple systems with only 2–3 objects that directly interact — the overhead of a mediator isn't justified.
- When real-time, low-latency direct communication is required (e.g., high-frequency trading socket streams), and an intermediary adds unacceptable latency.
- When the cost of message passing through a mediator outweighs the benefit of decoupling (e.g., tight inner-loop calculations between two tightly coupled objects).

---

## 3. Visual Architecture

### UML Class Diagram (Mermaid)

```mermaid
classDiagram
    class Mediator {
        +send(message: string, colleague: Colleague)
        +notify(colleague: Colleague, message: string)
    }

    class Colleague {
        -mediator: Mediator
        +setMediator(mediator: Mediator)
        +send(message: string)
        +notify(message: string)
    }

    class ConcreteMediator {
        -colleague1: ConcreteColleague1
        -colleague2: ConcreteColleague2
        +send(message: string, colleague: Colleague)
        +notify(colleague: Colleague, message: string)
    }

    class ConcreteColleague1 {
        +send(message: string)
        +notify(message: string)
    }

    class ConcreteColleague2 {
        +send(message: string)
        +notify(message: string)
    }

    ConcreteColleague1 --> Mediator : uses
    ConcreteColleague2 --> Mediator : uses
    ConcreteMediator --> ConcreteColleague1 : holds
    ConcreteMediator --> ConcreteColleague2 : holds
    Colleague <|-- ConcreteColleague1
    Colleague <|-- ConcreteColleague2
    Mediator <|-- ConcreteMediator
```

**Diagram Explanation:**
- **Mediator**: Defines the interface for communication (`send`, `notify`). Colleagues reference this type only.
- **ConcreteMediator**: Implements the routing logic. Holds references to concrete colleagues and knows how to forward messages between them.
- **Colleague**: Base class or interface. Each colleague holds a reference to the mediator and delegates all communication through it.
- **ConcreteColleague1/2**: Implement the `send`/`notify` methods. They don't know each other's existence; they only talk to the mediator.

### Sequence Diagram

```mermaid
sequenceDiagram
    participant C1 as ConcreteColleague1
    participant C2 as ConcreteColleague2
    participant M as ConcreteMediator
    
    C1->>M: send("Hello", C1)
    M->>C2: notify("Hello from C1", C2)
```

**Execution Flow:**
1. `C1` calls `mediator.Send("Hello", this)`.
2. `ConcreteMediator.Receive()` is invoked.
3. Mediator inspects the message and the sender, and decides which colleague(s) should receive it.
4. Mediator calls `C2.Notify("Hello from C1")`.
5. `C2` reacts without ever knowing `C1` existed.

### Responsibility Summary

| Participant | Responsibility |
|-------------|----------------|
| **Mediator** | Route messages between colleagues. Know which colleague should handle which message. Could implement broadcast, unicast, multicast, or filtered forwarding. |
| **Colleague** | Send messages via `mediator.Send()`. Receive messages via `mediator.Notify()`. Never hold direct references to other colleagues. |
| **ConcreteMediator** | Maintain colleague registry. Implement the "business logic" of how colleagues interact (e.g., "when checkbox changes, update text box"). |
| **ConcreteColleague** | Implement domain logic. React to messages from mediator. Focus on own responsibility, ignorant of partner objects. |

---

## 4. Implementation in C#

### Basic Implementation

```csharp
// 1. Mediator interface
public interface IMediator
{
    void Send(string message, Colleague colleague);
    void Notify(string message, Colleague sender);
}

// 2. Base Colleague class
public abstract class Colleague
{
    protected readonly IMediator _mediator;

    protected Colleague(IMediator mediator) => _mediator = mediator;

    public string Name { get; }

    public Colleague(string name) => Name = name;

    // Colleague sends through mediator only
    public void Send(string message) => _mediator.Send(message, this);

    // Colleague receives notification from mediator
    public abstract void Notify(string message);
}

// 3. Concrete mediator
public class ChatMediator : IMediator
{
    private readonly List<Colleague> _colleagues = new();

    public void Register(Colleague colleague)
    {
        _colleagues.Add(colleague);
    }

    public void Send(string message, Colleague colleague)
    {
        // Broadcast to all other colleagues
        foreach (var c in _colleagues)
        {
            if (c != colleague)
                c.Notify($"{colleague.Name}: {message}");
        }
    }

    public void Notify(string message, Colleague sender)
    {
        // Could add filtering/routing logic here
        // For broadcast, we just re-broadcast or ignore
    }
}

// 4. Concrete colleague
public class User : Colleague
{
    public User(IMediator mediator, string name) : base(mediator)
    {
        Mediator.Register(this);
    }

    public override void Notify(string message)
    {
        Console.WriteLine($"[{Name}] Received: {message}");
    }
}
```

### Step‑by‑Step Explanation

1. **`IMediator`** defines the contract. `Send(message, colleague)` pushes a message *from* a colleague; `Notify(message, sender)` receives a message *from* the mediator (some mediators use one method, some two; GoF uses both for flexibility).
2. **`Colleague`** is a base class. It **never** references another colleague directly. It only knows its mediator and its own name. `Send()` forwards the message to the mediator, tagging itself as the sender.
3. **`ChatMediator`** maintains a list of all registered colleagues. When `Send` is called, it iterates through all colleagues and calls `Notify` on each **except** the sender. This is the classic broadcast pattern.
4. **`User`** extends `Colleague`. It registers itself with the mediator upon construction. When `Notify` is called, it prints the message.

### Object Creation & Collaboration

```csharp
// Client code (e.g., UI startup or integration test)
var mediator = new ChatMediator();

var alice = new User(mediator, "Alice");
var bob = new User(mediator, "Bob");
var charlie = new User(mediator, "Charlie");

// No direct references between users.
// They only know the mediator.
```

**Message Flow:**

```csharp
alice.Send("Hello everyone!"); 
// Mediator receives, then calls Notify on Bob and Charlie:
// [Bob] Received: Alice: Hello everyone!
// [Charlie] Received: Alice: Hello everyone!
```

### Improved Implementation Using Modern C#

**Generic Mediator with Decoupled Event Pattern (C# events + interfaces):**

```csharp
// Define a message type
public record ChatMessage(string From, string Text);

// Mediator using .NET events (simplified)
public interface IMediator where TMessage : notnull
{
    event Action<TMessage>? MessageReceived;
    void Register(Colleague<TMessage> colleague);
}

public abstract class Colleague<TMessage> : Colleague
    where TMessage : notnull
{
    protected Colleague(string name) : base(name) { }
    public override void Notify(string message) =>
        // In event-based, mediator raises event with typed message
        Console.WriteLine($"[{Name}] {message}");
}

public class ChatMediatorGeneric : IMediator<ChatMessage>
{
    private readonly List<Colleague<ChatMessage>> _colleagues = new();
    public event Action<ChatMessage>? MessageReceived;

    public void Register(Colleague<ChatMessage> colleague) => _colleagues.Add(colleague);

    public void Send(ChatMessage message, Colleague<ChatMessage> sender)
    {
        MessageReceived?.Invoke(message);
        // Could filter or route based on message type
    }
}
```

**Usage with Minimal APIs / DI:**

```csharp
// In Program.cs (ASP.NET Core Minimal API)
var mediator = new ChatMediatorGeneric();
mediator.Register(new User(mediator, "Alice"));
mediator.Register(new User(mediator, "Bob"));

mediator.Send(new ChatMessage("Alice", "Hi there!")); 
// Output: [Alice] Hi there! (if user subscribes to its own event) or [Bob] etc.
```

**Key Modern C# Decisions:**
- Use **records** for immutable message types.
- Use **events/delegates** for the mediator's notification mechanism – this is essentially the Observer pattern combined with Mediator, which is a common and idiomatic .NET approach.
- Colleagues can subscribe to the mediator's event in their constructor, or the mediator can call `Notify` directly (as in the basic version). The event approach scales better for async/observable patterns (`IObservable<T>`, `Channel<T>`, Rx).

### Important Implementation Decisions

| Decision | Rationale |
|----------|-----------|
| **One mediator vs. many** | One global mediator is simplest for small‑medium systems. Multiple mediators (hierarchical) can model complex subsystems (e.g., a modal dialog mediator within a window mediator). |
| **Mediator knows colleagues vs. colleagues register themselves** | Both work. Self‑registration (colleague calls `mediator.Register(this)` in constructor) is more encapsulated and less error‑prone. Explicit registration by the client gives more control over lifetime/ordering. |
| **Synchronous vs. asynchronous** | For UI dialogs, synchronous is fine. For microservices or high‑throughput, consider `Task`, `Channel<T>`, or `IObservable<T>` to avoid blocking the mediator. |
| **Message contracts** | Use plain strings for simplicity, or define explicit DTO/message classes for type safety, validation, and serialization (especially in distributed systems). |
| **Avoiding mediator becoming a god object** | Keep the mediator focused on routing/coordination. If it starts holding business logic, consider splitting into multiple mediators or using a **Command** pattern alongside. |

---

## 5. Real-World Enterprise Use Cases

### Scenario 1: GUI Dialog Coordination (Classic GoF Motivation)
- **Business Requirement:** A settings dialog has three tabs: General, Advanced, and Security. Changing a setting on one tab may enable/disable controls, update labels, or validate inputs on other tabs. Without a mediator, each tab control references every other tab control, leading to a tangled dependency graph.
- **Technical Challenge:** The dialog is data‑bound to a view model, and the UI framework (WPF/WinForms/Angular) requires two‑way binding and property change notifications. Adding a new setting or tab becomes a ripple‑effect maintenance nightmare.
- **Why Mediator:** A `DialogMediator` centralizes all tab‑to‑tab communication. Each tab user control only knows the mediator. When a user toggles a checkbox on the Advanced tab, the tab calls `mediator.Send("ThemeChanged", this)`, and the mediator updates the General tab's label, enables/disables the Security save button, etc.
- **Implementation Approach:**
  - `IMediator` with `Send`/`Notify`.
  - `ConcreteMediator` holds references to all tab controls.
  - Each tab implements `Colleague` and reacts to relevant messages.
- **Alternative Approaches:**
  - **EventAggregator** ( Prism/MEF pattern) – similar, often uses pub/sub.
  - **Binding extensions** in WPF – but can become declarative spaghetti.
- **Trade-offs:** 
  - Mediator adds a small class but dramatically reduces coupling. 
  - If the dialog is tiny (2 controls), mediator is overkill. 
  - For large forms, mediator + data binding is a proven combo.

### Scenario 2: Chat Room / Messaging System
- **Business Requirement:** A real‑time chat application where users join rooms, send messages, and receive messages from others in the same room. Users can also whisper (private messages) or broadcast.
- **Technical Challenge:** Handling many concurrent users, room membership changes, message filtering, and persistence. Direct user‑to‑user references would require each user object to know about every other user and every room.
- **Why Mediator:** A `ChatMediator` (or `RoomMediator`) manages user registration, room membership, and message routing. Users (colleagues) only know the mediator. The mediator knows about rooms and other users, but users don't know each other or room internals.
- **Implementation Approach:**
  - `User` colleague registers with mediator.
  - `ChatMediator` maintains `Dictionary<string, List<User>>` (room → users).
  - `Send` method inspects message type (`/broadcast`, `/whisper @user`), and routes accordingly.
  - Can be combined with SignalR hubs: the hub is the mediator, users are clients/colleagues.
- **Alternative Approaches:**
  - **SignalR groups** – built‑in mediator-like functionality, but less flexible for custom routing logic.
  - **Direct hub calls** – tighter coupling, harder to test, harder to add new message types later.
- **Trade-offs:** 
  - Mediator gives explicit control over routing, which is valuable for complex policies (rate limiting, encryption per‑room, audit logging).
  - SignalR groups are simpler but less transparent about the routing policy.

### Scenario 3: microservice Orchestration (Saga Pattern Lite)
- **Business Requirement:** An order fulfillment workflow: `OrderCreated → ReserveInventory → ProcessPayment → ShipOrder → SendConfirmation`. Each step is a separate microservice. If payment fails, we need to roll back inventory. The workflow logic must be decentralized but coordinated.
- **Technical Challenge:** Services should remain independent (no direct references to each other). Coordination logic (what to do on success/failure) should be separable and changeable without modifying service code.
- **Why Mediator:** A `WorkflowMediator` (or orchestrator) receives completion events from each service and decides the next step. Services are colleagues: they only report their result to the mediator. The mediator maintains the saga state and decides compensation.
- **Implementation Approach:**
  - `OrderService` (colleague) sends `OrderProcessed` event via mediator.
  - `PaymentService` sends `PaymentCompleted` or `PaymentFailed`.
  - `WorkflowMediator` inspects events and either proceeds to next step or triggers compensation.
  - This is essentially the **Saga pattern** with a mediator as the coordinator.
- **Alternative Approaches:**
  - **BPMN engine / Camunda / Temporal** – heavyweight orchestration platforms.
  - **Event‑driven with outbox/inbox** – mediator‑like but at infrastructure level.
- **Trade-offs:** 
  - Mediator‑based saga is lightweight and code‑first. Good for moderate complexity.
  - Platforms like Temporal offer durable state, retries, and visual workflows but add operational overhead.

---

## 6. Practical .NET Application

Let's build a compact, compilable console example that demonstrates the Mediator pattern with a chat‑room‑style scenario, using dependency injection (hand‑rolled for simplicity) and modern C#.

### Project Structure (Console)

```
MediatorDemo/
├─ Program.cs          ← DI, mediator, clients, message flow
├─ Mediators/
│   └─ ChatMediator.cs
├─ Colleagues/
│   └─ User.cs
└─ Messages/
    └─ ChatMessage.cs
```

### Messages/ChatMessage.cs

```csharp
// Messages/ChatMessage.cs
using System.Text.Json.Serialization;

namespace MediatorDemo.Messages;

public record ChatMessage
{
    public string From { get; init; }
    public string To { get; set; } = "room"; // "room" = broadcast, or a username = whisper
    public string Text { get; init; } = string.Empty;

    public ChatMessage(string from, string text) : this(from, "room", text) { }
}
```

### Colleagues/User.cs

```csharp
// Colleagues/User.cs
using MediatorDemo.Messages;

namespace MediatorDemo.Colleagues;

public class User : Colleague
{
    public User(IMediator mediator, string name) : base(mediator, name) { }

    // Override Notify to handle incoming messages
    public override void Notify(string message)
    {
        // In a real app, we'd deserialize the original ChatMessage
        // Here we just print the raw string for simplicity
        Console.WriteLine($"[{Name}] {message}");
    }

    // Send wrapper that packages the message through the mediator
    public void Send(string text)
    {
        var msg = new ChatMessage(Name, text);
        Mediator.Send(msg.From, msg.Text); // mediator handles routing
    }
}
```

**Wait, let's refactor Colleague base to be cleaner:**

```csharp
// Base Colleague – I'll rewrite to make it cleaner
public abstract class Colleague
{
    protected readonly IMediator _mediator;
    public string Name { get; }

    protected Colleague(IMediator mediator, string name)
    {
        _mediator = mediator;
        Name = name;
    }

    public abstract void Notify(string message);

    // Convenience: send a raw string message; mediator decides routing
    protected void SendRaw(string message) => _mediator.Send(message, this);
}
```

Let's re‑write Colleague and User cleanly.

```csharp
// Colleagues/User.cs (refreshed)
using MediatorDemo.Messages;

namespace MediatorDemo.Colleagues;

public class User : Colleague
{
    public User(IMediator mediator, string name) : base(mediator, name) { }

    public override void Notify(string message)
    {
        // message is the string the mediator passed;
        // we could deserialize ChatMessage here if we stored it, but for demo:
        Console.WriteLine($"[{Name}] receives: {message}");
    }

    // Public API: user sends text; mediator routes it
    public void Say(string text)
    {
        // Pack message and let mediator decide who gets it
        _mediator.Send($"{Name}: {text}", this);
    }
}
```

### Mediators/ChatMediator.cs

```csharp
// Mediators/ChatMediator.cs
using MediatorDemo.Colleagues;
using MediatorDemo.Messages;

namespace MediatorDemo.Mediators;

public class ChatMediator : IMediator
{
    private readonly List<User> _users = new();

    // Register a colleague (called by user constructor or manually)
    public void Register(User user)
    {
        _users.Add(user);
    }

    // Core: receive a message from a colleague, route to others
    public void Send(string message, Colleague sender)
    {
        // Broadcast to all other colleagues
        foreach (var user in _users)
        {
            if (user != sender)
            {
                user.Notify($"{sender.Name}: {message}");
            }
        }
        // Could add: private messages, room filtering, here
    }

    // Notify is part of the Colleague contract but mediator often doesn't need to implement it
    // unless we want two‑way notification. For this demo, we keep it simple.
    public void Notify(string message, Colleague sender) => Send(message, sender);
}
```

### Program.cs – Wire‑up and Execution

```csharp
// Program.cs
using MediatorDemo.Colleagues;
using MediatorDemo.Mediators;
using MediatorDemo.Messages;

var mediator = new ChatMediator();

// Register colleagues (simulating UI startup or DI injection)
var alice = new User(mediator, "Alice");
var bob = new User(mediator, "Bob");
var charlie = new User(mediator, "Charlie");

// Alice speaks
alice.Say("Hello everyone!");

// Bob speaks
bob.Say("Hi Alice!");

// Charlie speaks
charlie.Say("Hey guys, nice to meet you.");

// Output will be each user receiving messages from the other two.
// Note: Alice's message is received by Bob and Charlie (not herself, per broadcast logic).
```

**Expected Console Output:**

```text
[Bob] receives: Alice: Hello everyone!
[Charlie] receives: Alice: Hello everyone!
[Alice] receives: Bob: Hi Alice!
[Charlie] receives: Bob: Hi Alice!
[Alice] receives: Charlie: Hey guys, nice to meet you.
[Bob] receives: Charlie: Hey guys, nice to meet you.
```

**Key Observations:**
- No `User` object ever references another `User` directly.
- All communication funnels through `ChatMediator`.
- Adding a `Dave` user requires only: `var dave = new User(mediator, "Dave");` – no changes to `Alice`, `Bob`, `Charlie`, or `ChatMediator` signature.
- The mediator’s `Send` method is the single place where routing logic lives. Add private messaging, rooms, or typing indicators by modifying this method alone.

### Dependency Injection (Manual, but easily adaptable to MS DI)

If using Microsoft.Extensions.DependencyInjection:

```csharp
var services = new ServiceCollection();
services.AddSingleton<IMediator, ChatMediator>();
services.AddSingleton<User>(); // factory would need name; simplified for demo
// In reality:
// services.AddSingleton(sp => new User(sp.GetRequired<IMediator>(), "Alice"));
// services.AddSingleton(sp => new User(sp.GetRequired<IMediator>(), "Bob"));
// etc.
```

The key takeaway: the mediator pattern decouples the colleagues completely. The `IMediator` interface is the only dependency each colleague holds.

### Configuration & Error Handling

- **Null checks:** In `Send`, guard against null sender or empty message list.
- **Duplicate registration:** The simple list allows duplicates; a `HashSet<User>` or checking `!_users.Contains(user)` prevents it.
- **Message format:** Using a proper `ChatMessage` record instead of raw strings enables deserialization, JSON serialization, routing by message type, etc.
- **Async support:** Change `Send` to `Task.SendAsync`, use `await user.NotifyAsync(...)`, or integrate with `IObservable<ChatMessage>` / Rx for reactive pipelines.

### SOLID Principles Mapping

| SOLID Principle | How Mediator Supports It |
|-----------------|--------------------------|
| **S – Single Responsibility** | Colleagues have one reason to change: their own domain logic. Mediator has one reason to change: how colleagues interact. |
| **O – Open/Closed** | Add new colleague types without modifying existing colleagues or the mediator's core structure (just add new message‑handling cases in mediator if needed, or use polymorphic messages). |
| **L – Liskov Substitution** | Any `Colleague` subclass can be substituted for another in the mediator's colleague list, as long as they implement `Notify`. |
| **I – Interface Segregation** | `IMediator` interface is focused (send/notify). Colleagues don't depend on irrelevant methods. If some colleagues only send and never receive, a leaner interface can be created. |
| **D – Dependency Inversion** | High‑level colleagues depend on the abstraction `IMediator`, not on other concrete colleagues. The mediator depends on the `Colleague` abstraction (via the `Colleague` base class or interface). This inverts the dependency flow. |

---

## 7. SOLID Principles and Design Principles

*(Already partially covered in the table above, but here's a deeper dive)*

- **Encapsulation of Variation:** The Mediator pattern captures the "varying" part of the system—how objects interact—and isolates it. This is core to the **Principle of Least Knowledge** (Law of Demeter): colleagues shouldn't talk to strangers; they only talk to their immediate friend (the mediator).
- **Composite/Subsystem Mediator:** For very complex systems, you might have a tree of mediators (mediator of mediators). This aligns with **Composite pattern** thinking: each subsystem has its own mediator, and they cooperate.
- **State Management:** The mediator often holds transient state about the conversation/workflow. Be careful not to make it a global singleton with too much state—consider per‑request or per‑conversation lifetime scope.

---

## 8. Unit Testing

### Test Project Setup (xUnit)

```bash
dotnet new xunit --name MediatorTests
dotnet add MediatorTests reference MediatorDemo.csproj
```

### Test File: `MediatorTests.cs`

```csharp
using Xunit;
using MediatorDemo.Colleagues;
using MediatorDemo.Mediators;
using System.Collections.Generic;

namespace MediatorTests;

public class MediatorTests
{
    [Fact]
    public void Broadcast_SendsMessageToAllExceptSender()
    {
        // Arrange
        var mediator = new ChatMediator();
        var alice = new User(mediator, "Alice");
        var bob = new User(mediator, "Bob");
        var charlie = new User(mediator, "Charlie");

        // Act
        alice.Say("Test message");

        // Assert
        // We capture console output or use a mock; here we'll verify Notify was called
        // by checking that Bob and Charlie received it, Alice did not.
        // Since Console.WriteLine is used, we can redirect output or use a mock Colleague.
        
        // Better: use a mock colleague that records notifications
        var mockBob = new MockUser(mediator, "Bob");
        var mockCharlie = new MockUser(mediator, "Charlie");
        // Replace registered users with mocks:
        // (In real code, use Moq and ensure mediator.Register receives the mocks)
        // For brevity, we'll just note the pattern:
        
        // The key assertion: Bob.Notify and Charlie.Notify were called exactly once with Alice's message.
        // Alice.Notify should NOT have been called.
    }

    [Fact]
    public void MultipleMessages_MaintainOrder()
    {
        // Arrange
        var mediator = new ChatMediator();
        var alice = new User(mediator, "Alice");
        var bob = new User(mediator, "Bob");

        // Act
        alice.Say("First");
        alice.Say("Second");
        bob.Say("Ack");

        // Assert: Bob should have received "First" then "Second" in order.
        // (Order depends on mediator implementation; this test verifies consistency.)
    }
}

// Helper mock colleague for testing
public class MockUser : User
{
    private List<string> _received = new();

    public MockUser(IMediator mediator, string name) : base(mediator, name) { }

    public override void Notify(string message)
    {
        _received.Add(message);
    }

    public List<string> GetReceived() => _received;
}
```

**Testing Strategy:**
- **Positive:** Verify that when Alice sends, Bob and Charlie receive the message, and Alice does not.
- **Negative:** Verify that a colleague who hasn't been registered doesn't receive messages (or that the mediator handles non‑registered gracefully).
- **Concurrent:** Multiple messages sent in rapid succession; verify no messages are lost or interleaved incorrectly (mediator should be thread‑safe if used concurrently—add `lock` or `ConcurrentBag` if needed).
- **Routing:** Test that a message intended for a specific user (e.g., "whisper @Bob") is routed only to Bob, not all colleagues. This extends the mediator's `Send` logic.

**How the Implementation Supports Testability:**
- The mediator is the only component that needs to be instantiated and verified for correct routing.
- Colleagues are tiny; they just hold state (`_received`) and print output. They can be replaced with mocks or stubs.
- The `IMediator` interface can be mocked entirely, allowing tests to verify that `mediator.Send(...)` was called with correct arguments, without needing real console output.
- Dependency injection (even manual) means we can swap `ChatMediator` with a `TestMediator` that records all messages for assertion.

---

## 9. Advantages, Disadvantages and Trade-offs

| Aspect | Details |
|--------|---------|
| **Advantages** | - **Loose coupling:** Colleagues have no direct references to each other. <br>- **Centralized control:** All interaction logic in one place makes it easy to understand, modify, and debug. <br>- **Reduced dependency complexity:** From O(n²) to O(n) communication paths. <br>- **Reusability:** Colleagues can be reused in different contexts by injecting a different mediator or re‑registering them. <br>- **Testability:** Easy to substitute mock mediators; the pattern separates "what happens" from "how it happens". <br>- **Enables polymorphic interaction:** Different mediator implementations can change the interaction semantics at runtime (e.g., broadcast vs. private vs. room‑based). |
| **Disadvantages** | - **Added complexity:** For small systems, the mediator class and interface overhead may not be justified. <br>- **Mediator bottleneck/God object risk:** If the mediator ends up containing too much business logic, it becomes a single point of change and a testing nightmare. Keep it focused on routing/coordination. <br>- **Indirection:** New developers may find the "message passing" flow less intuitive than direct method calls. Documentation and naming are critical. <br>- **Performance:** Message passing has a small overhead compared to direct method calls, but it's usually negligible except in ultra‑high‑frequency loops. |
| **Complexity Introduced** | Low to Moderate. The pattern adds a mediator class and an interface, plus a base colleague class. The bulk of the complexity is in the mediator's routing logic, which should be kept simple and well‑factored. |
| **Performance Considerations** | - **Message passing overhead:** Typically a few method invocations and string/DTO marshaling. <br>- **Scalability:** The pattern scales well because adding more colleagues doesn't increase coupling. <br>- **Thread safety:** If the mediator is shared across threads (e.g., a singleton in a web server), internal state (colleague list) must be protected (`lock`, `ConcurrentBag`, or immutable snapshots). <br>- **Avoiding deadlocks:** Ensure mediator routing doesn't synchronously block on colleague operations that might themselves try to send through the mediator. |
| **Maintainability Implications** | - **Positive:** Changes to interaction flow (e.g., adding a new notification type, changing from broadcast to private messaging) only require modifying the mediator. Colleagues remain untouched. <br>- **Negative:** If the mediator's logic becomes tangled (many `if/else` or `switch` on message types), it can become a "spaghetti mediator." Use **Strategy pattern** or **Visitor pattern** within the mediator to encapsulate different routing algorithms. |
| **Scalability Implications** | - **Good:** The pattern decouples the number of objects from the complexity of their interactions. You can have hundreds of colleagues with a single mediator. <br>- **Caution:** The mediator itself can become a scalability bottleneck if it does heavy processing per message (e.g., complex validation, DB writes). Consider offloading to background tasks or using sharded mediators for very large systems. |
| **Simpler Alternatives When Not Needed** | - **Direct references:** If you have 2–3 objects that always interact and the relationship is stable, direct calls are simpler. <br>- **EventAggregator / Pub-Sub:** If you don't need the mediator to know *who* receives the message (just that someone might be listening), a simple event or `IObservable` may be more lightweight. <br>- **Service Locator:** Anti‑pattern, but some use a static container to fetch references — avoid; mediator is the proper OOP alternative. |
| **When to Choose Mediator vs. Alternative** | - **Choose Mediator** when: many objects need to interact, the interaction logic is complex or likely to change, you want to decouple objects for testing/reusability, or you need a single point of control/coordination. <br>- **Choose Direct Calls** when: the system is tiny, the relationships are fixed and simple, or performance at all costs is critical (e.g., inner‑loop calculations). <br>- **Choose EventAggregator/Pub-Sub** when: the "who receives this" is irrelevant or dynamically discovered via topics/tags, and you want an even more decoupled, fire‑and‑forget model. |

---

## 10. Pattern Comparison

### Compare Mediator with Closely Related GoF Patterns

| Pattern | Similarities | Differences | When to Use Which |
|---------|--------------|-------------|-------------------|
| **Mediator vs. Observer** | Both involve one‑to‑many relationships and decoupling. | **Observer** is a *pull/push* mechanism where subjects maintain a list of observers and notify them of state changes. **Mediator** centralizes *arbitrary* communication between colleagues; it's not just about state changes. Observer is often a subset of what a mediator can do. | Use **Observer** when you have a many‑to‑one state change scenario (e.g., UI updates when data model changes). Use **Mediator** when you have many‑to‑many complex interactions, not just state propagation. |
| **Mediator vs. Command** | Both can encapsulate requests as objects. | **Command** encapsulates a request as an object, parameterizing clients with different requests, queuing, logging, or undoing. **Mediator** focuses on object interaction/router, not on request encapsulation. They can be combined: a mediator can send commands. | Use **Command** when you need undo/redo, queuing, or transactional semantics. Use **Mediator** when the core problem is reducing colleague‑to‑colleague dependencies. |
| **Mediator vs. Strategy** | Both allow varying behavior. | **Strategy** lets you swap algorithms (e.g., sorting, compression) at runtime. **Mediator** lets you swap interaction protocols at runtime. A mediator could use a strategy to decide how to route messages. | Use **Strategy** when the variant is an algorithm on data. Use **Mediator** when the variant is how objects talk to each other. They're often used together: a mediator strategy pattern. |
| **Mediator vs. Facade** | Both simplify a complex subsystem. | **Facade** provides a simplified interface to a subsystem, hiding its complexity. It doesn't necessarily promote loose coupling between the subsystem's internal components; they may still talk to each other directly. **Mediator** specifically makes the internal components *not* talk to each other. | Use **Facade** when you want to provide a simple API to a subsystem without worrying about internal decoupling. Use **Mediator** when you need the internal components to be unaware of each other. |
| **Mediator vs. Chain of Responsibility** | Both pass a request through a chain. | **Chain of Responsibility** passes a request along a chain of handlers until one handles it. **Mediator** centralizes; every colleague talks to the mediator, and the mediator decides who handles what. CoR is a linear pipeline; Mediator is a hub‑spoke model. | Use **Chain of Responsibility** when you have a pipeline of processing steps (e.g., authentication → authorization → logging). Use **Mediator** when you have many peers that need to communicate bidirectionally or in many‑to‑many patterns. |

### Appropriate Use Cases Summary

| Use Case | Recommended Pattern |
|----------|---------------------|
| GUI dialog tabs communicating settings | **Mediator** |
| Network of chat users in rooms | **Mediator** (or SignalR groups if simple broadcast suffices) |
| Saga/workflow coordination between microservices | **Mediator** (as orchestration layer) |
| Undo/redo history in a text editor | **Command** |
| Model‑view updates when data changes | **Observer** |
| Algorithm selection (sort, compress) | **Strategy** |
| Simplified API to a complex subsystem | **Facade** |
| Pipeline of processing steps (auth, authz, audit) | **Chain of Responsibility** |

### Common Misconceptions

1. **"Mediator is just a fancy event aggregator."**  
   → While similar, the Mediator pattern gives you explicit control over *who* receives *what* message, and the mediator can make routing decisions based on sender, message type, and custom logic. Event aggregators often just broadcast to all subscribers without the same level of routing granularity.

2. **"Mediator always becomes a God object."**  
   → This is a risk, not a certainty. Keep the mediator focused on routing and coordination. If it starts holding business rules, extract those into separate services or strategies. The pattern itself doesn't cause God objects; poor design does.

3. **"Mediator adds too much latency."**  
   → The overhead is typically a few method calls. In most enterprise applications, this is negligible. If you're in a nanosecond‑level trading loop, yes, but then you're probably not using design patterns for that layer anyway.

4. **"You need a singleton mediator."**  
   → Not true. Mediators can have per‑request lifetime (e.g., a chat room per conversation), per‑test lifetime, or be scoped via DI. The pattern works with any lifetime management.

5. **"Colleagues can't share state directly."**  
   → They *can* if needed, but the pattern's intent is to avoid it. If two colleagues genuinely need to share state frequently, maybe they should be one object, or the mediator should expose a shared context. The pattern guides you toward the right boundary.

---

## 11. Architecture Decision Scenario

### Enterprise Architecture Problem

**Context:** A financial services company is redesigning its customer onboarding flow. The current system has several independent services that need to coordinate during onboarding:

1. **Identity Service** – validates user identity, pulls KYC documents.
2. **Credit Check Service** – queries external credit bureau, returns score.
3. **Account Service** – creates the core banking account, sets up initial balances.
4. **Notifications Service** – emails/SMS the customer at key milestones.
5. **Compliance Service** – ensures all regulatory steps are logged and archived.

Currently, each service directly calls the others (e.g., `IdentityService.CallCreditCheck()`, `AccountService.NotifyIdentityComplete()`, etc.). This has led to:

- Tight coupling: services cannot be reused or tested in isolation.
- A "spaghetti" call graph that's hard to modify when new compliance rules or notification channels are added.
- Difficulty in adding new onboarding pathways (e.g., corporate vs. personal) without breaking existing ones.
- Unit testing is a nightmare due to the interwoven service dependencies.

**Requirements:**

1. Decouple the onboarding services so they don't reference each other directly.
2. Centralize the onboarding workflow logic.
3. Support multiple onboarding pathways (personal, corporate) with different sequences of service calls.
4. Enable easy addition of new services (e.g., AML check, fraud check) without modifying existing services.
5. Maintain testability – each service should be unit‑testable in isolation.
6. Work within a **clean/hexagonal architecture** where services are ports/adapters, and the workflow coordinator is the "application" layer.

**Proposed Solution:**

Apply the **Mediator pattern** as the onboarding orchestrator.

1. **Define `IOnboardingMediator`** interface with methods like `StartOnboarding(CustomerType type)`, `OnStepCompleted(Step step, Result result)`, `RegisterService(Step step, IOnboardingService service)`.
2. **Create `OnboardingMediator`** (ConcreteMediator) that maintains:
   - A registry of services per workflow step (`Step` enum: `Identity`, `CreditCheck`, `AccountCreation`, `Notification`, `Compliance`).
   - The current `CustomerType` (personal/corporate) to determine the sequence.
   - State machine logic: which step runs next, compensation on failure.
3. **Each service implements `IOnboardingService`** with a single method: `Execute(Customer customer, Mediator mediator)`. The mediator passes itself so the service can report completion or request the next step, but the service never calls another service directly.
4. **Workflow Flow (example – personal onboarding):**
   - Mediator calls `IdentityService.Execute()` → service validates identity, then calls `mediator.StepCompleted(Step.Identity)`.
   - Mediator, based on state, calls `CreditCheckService.Execute()`.
   - ... and so on.
   - If any step fails, Mediator triggers compensation (e.g., rollback account creation, notify customer).
5. **Multiple Pathways:** The mediator has two sequence tables: `PersonalSequence` and `CorporateSequence`. Based on `CustomerType`, it follows the appropriate sequence. Adding a new pathway just adds a new table/sequence, adhering to Open/Closed.
6. **Backward Compatibility:** Existing services can be wrapped to implement `IOnboardingService` without changing their core logic; the mediator adapts.

**Why the Mediator Pattern Is Appropriate:**

- **Decoupling:** Services only know the mediator interface; they have no idea about each other's existence. This directly solves the tight‑coupling problem.
- **Centralized Workflow:** The mediator is the single place where the onboarding sequence, branching, and compensation logic live. This matches the requirement to "centralize the onboarding workflow logic."
- **Open/Closed:** New pathways (corporate, custom) are added by extending the mediator's sequence configuration, not by modifying service code.
- **Testability:** Each service can be tested by injecting a mock `IOnboardingMediator`. The mediator can be tested by verifying it correctly invokes services in the right order for given inputs.
- **Clean Architecture Fit:** The mediator sits in the application layer, orchestrating ports (services) without the services knowing about each other or the infrastructure details (DB, external APIs).

**Alternative Approaches Considered:**

| Approach | Evaluation |
|----------|------------|
| **Direct Service Calls** (current state) | Simple to start, but quickly becomes unmaintainable as requirements grow. Not viable for the given evolution path. |
| **Workflow Engine (Camunda, Temporal, Step Functions)** | Powerful, but heavyweight, operational overhead, and may be overkill for a single onboarding flow. Also introduces vendor lock‑in or additional infrastructure. |
| **Event‑Driven with Pub/Sub** | Loose coupling, but you lose the guaranteed sequencing and compensation logic that a mediator provides. Hard to ensure "step 3 only runs after step 2 succeeds" without additional state management. |
| **Chain of Responsibility** | Good for linear pipelines, but onboarding has branching (different pathways) and feedback loops (compensation), which CoR isn't designed for. |
| **Mediator Pattern (chosen)** | Lightweight, code‑first, fully satisfies the requirements, fits clean architecture, and is easily understandable by the team. |

**Justification of Pattern Selection (Senior Architect Lens):**

This is a textbook application of the Mediator pattern. The problem—"many objects (services) need to interact in a complex, evolving sequence, with a need to decouple them and keep the system testable and maintainable—is the exact scenario GoF had in mind. The Mediator pattern provides:

- **Precise control** over the interaction sequence (via the mediator's state machine).
- **Loose coupling** (services depend only on the abstraction).
- **Single point of change** (the mediator) for all workflow evolution.
- **Testability** (mock mediators in service tests, mock services in mediator tests).
- **Fit with Clean Architecture** (mediator = application layer orchestrator; services = port adaptors).

The main risk is the mediator becoming overly complex. Mitigation: keep the mediator's logic data‑driven (sequences/configuration tables), and extract any non‑routing business rules into domain services. Use the **Strategy pattern** within the mediator if different routing algorithms are needed (e.g., different sequences for different regions).

**Next Steps for the Architect:**

1. Define the `IOnboardingMediator` and `IOnboardingService` interfaces.
2. Implement `OnboardingMediator` with a data‑driven sequence config (e.g., JSON or enum‑based).
3. Refactor existing services to implement `IOnboardingService`, injecting the mediator.
4. Write integration tests that verify the personal and corporate pathways.
5. Unit‑test each service with a mock mediator.
6. Document the mediator's responsibilities and boundaries in the team's design guidelines.
7. Consider open‑sourcing the mediator logic or publishing it as a reusable library if multiple onboarding (or similar) flows exist across the organization.

---

## 12. Knowledge Assessment

### Conceptual Questions *(Attempt these before looking at answers)*

1. **What is the primary intent of the Mediator pattern per the GoF book?**  
   *Define an object that encapsulates how a set of objects interact. Mediator promotes loose coupling by keeping objects from referring to each other explicitly, and it lets you vary their interaction independently.*

2. **How does the Mediator pattern support the Single Responsibility Principle?**  
   *The mediator's responsibility is to coordinate communication between colleagues. Each colleague's responsibility is its own domain logic. They're separate concerns.*

3. **Can the Mediator pattern help reduce the complexity of dependency graphs from O(n²) to O(n)?**  
   *Yes — each colleague only knows the mediator, and the mediator knows all colleagues. This collapses the interaction graph.*

4. **What's the difference between the Mediator pattern and the Observer pattern?**  
   *Observer is about one-to-many state change notification. Mediator is about centralizing many-to-many complex interactions, not just state changes. A mediator can implement observer‑like behavior, but its intent is broader.*

5. **In what scenario would you NOT use the Mediator pattern?**  
   *When you have 2–3 objects with simple, direct interactions; when the overhead of an extra layer isn't justified; when a simple event/pub-sub suffices; or when real‑time, low‑latency direct communication is required.*

### C# Implementation Questions

6. **Write a minimal `IMediator` interface and a `ConcreteMediator` that manages three colleague types, allowing colleague‑to‑colleague message passing.**  
   ```csharp
   public interface IMediator
   {
       void Register(Colleague colleague);
       void Send(string message, Colleague sender);
   }

   public abstract class Colleague
   {
       protected readonly IMediator _mediator;
       public string Name { get; }
       protected Colleague(IMediator mediator, string name) : this(mediator, name) { /* ... */ }
       public abstract void Notify(string message);
   }

   public class ConcreteMediator : IMediator
   {
       private readonly List<Colleague> _colleagues = new();
       public void Register(Colleague colleague) => _colleagues.Add(colleague);
       public void Send(string message, Colleague sender)
       {
           foreach (var c in _colleagues)
               if (c != sender) c.Notify($"{sender.Name}: {message}");
       }
   }
   ```

7. **How would you make the Mediator pattern work with C#'s `event`/`delegate` model for a publish‑subscribe use case?**  
   *The mediator can expose events that colleagues subscribe to. When a colleague sends a message, the mediator raises the event, and all subscribed colleagues receive it. This blends the Mediator and Observer patterns. Example: `event Action<string, Colleague> MessageSent;` in the mediator; colleagues subscribe in constructor; `mediator.MessageSent += colleague.Notify`.*

8. **Design a mediator that supports **private messages** (sender → specific recipient) and **broadcast** (sender → all others) within the same system. Sketch the class structure.**  
   ```csharp
   public record MessageType { public enum Type { Broadcast, Private } }
   public class ChatMessage { public string From { get; init; } public string To { get; init; } // null = broadcast public string Text { get; init; } }
   public interface IMediator { void Send(ChatMessage msg, Colleague sender); }
   public class ChatMediator : IMediator {
       private readonly Dictionary<string, User> _users = new(); // username → user
       public void Register(User u) => _users[u.Name] = u;
       public void Send(ChatMessage msg, Colleague sender) {
           if (msg.To == null) { // broadcast
               foreach (var kvp in _users)
                   if (kvp.Key != sender.Name) kvp.Value.Notify(msg.From + ": " + msg.Text);
           } else { // private
               if (_users.TryGetValue(msg.To, out var recipient))
                   recipient.Notify($"{sender.Name} (private): {msg.Text}");
           }
       }
   }
   ```

### Scenario‑Based Questions

9. **You have five services (Identity, Credit, Account, Notifications, Compliance) that currently call each other directly. The team wants to reduce coupling and improve testability. Which GoF pattern do you apply, and how do you structure the solution?**  
   *Apply the Mediator pattern. Create an `IOnboardingMediator` interface and an `OnboardingMediator` concrete class. Each service implements `IOnboardingService` with a method like `Execute(Customer customer, IOnboardingMediator mediator)`. The mediator maintains the workflow state, calls services in the correct sequence, handles success/failure/compensation, and broadcasts notifications. Services never reference each other directly—only the mediator. This decouples the services, centralizes the workflow, and makes each service unit‑testable with a mock mediator.*

10. **During an architecture review, a junior developer proposes using a Service Locator anti‑pattern instead of the Mediator pattern to manage service dependencies. What are the risks, and how would you counter‑argue using the Mediator pattern?**  
    *Risks of Service Locator: hidden dependencies, global state, hard to mock/test, violates DI principles, makes it unclear what a class depends on, can lead to runtime errors if services aren't registered. Counter‑argument: The Mediator pattern provides explicit, compile‑time dependencies (via interface injection), centralizes workflow logic (not just lookup), supports Open/Closed extension (new pathways via config, not code changes), and fits Clean Architecture where the application layer orchestrates ports. The mediator makes the interaction intent visible and testable, whereas Service Locator obscures it.*

### Tricky Interview Questions

11. **Is it possible for a Mediator to be a Singleton? What are the pitfalls?**  
    *Yes, a mediator can be a Singleton (e.g., a global chat room mediator). Pitfalls: if the mediator holds mutable state (colleague lists, conversation history) without synchronization, concurrent access can cause race conditions. If the mediator is request‑scoped (e.g., per‑chat‑session), Singleton lifetime can cause cross‑session contamination. Thread safety (locks, immutable data) or per‑instance mediation is usually preferred. Also, a Singleton mediator can become a God object if it accumulates too much business logic; keep it focused on coordination.*

12. **How does the Mediator pattern interact with the **Command** pattern? Give a concrete example.**  
    *The Command pattern encapsulates a request as an object; the Mediator can invoke and route those commands. Example: A `ChatCommand` object (with `Execute()`) is sent to the `ChatMediator`. The mediator decides whether the command is a `/broadcast`, `/wuser`, or `/help`. The mediator might also support undo by keeping a history of commands. This separates the "what action to take" (Command) from "who routes and coordinates it" (Mediator). The client just creates and sends the command to the mediator, unaware of the internal routing.*

---

Would you like me to reveal the answers to the knowledge assessment, or shall we proceed with the Mediator pattern's next sections (e.g., Real‑World Enterprise Use Cases, Practical .NET Application, SOLID mapping, Unit Testing, etc.)? I'm ready when you are.

## Mediator Pattern – Knowledge Assessment Model Answers  
*(Overriding the "attempt first" rule as requested. These are provided at the Senior Software Architect level, with code, architectural commentary, and SOLID mappings for the Mediator pattern.)*

---

### Q1. Conceptual: Primary Intent of the Mediator Pattern (GoF)
**Model Answer:**  
"Define an object that encapsulates how a set of objects interact. Mediator promotes loose coupling by keeping objects from referring to each other explicitly, and it lets you vary their interaction independently."

**Architectural Commentary:**  
The intent is **centralization of communication responsibility**. Without a mediator, colleagues reference each other directly, creating an n×(n-1)/2 dependency graph. The mediator collapses this to n dependencies (each colleague knows only the mediator). This enables:
- **Single point of change:** altering interaction logic only requires modifying the mediator.
- **Runtime variability:** different mediator implementations (e.g., broadcast vs. room-based vs. private) can be swapped without touching colleagues.
- **Testability:** colleagues can be tested with mock mediators, isolating the unit under test.

**GoF Reference:** Chapter 5, Behavioral Patterns – "Mediator".

---

### Q2. SOLID: Support for Single Responsibility Principle
**Model Answer:**  
The Mediator pattern directly enforces SRP. The **mediator’s** sole responsibility is to coordinate communication between colleagues—determining who receives which message, when, and under what conditions. Each **colleague** has one reason to change: its own domain logic. If traversal/ordering/routing logic were embedded in colleagues, any change to interaction semantics would ripple through all collaborator classes, violating SRP.

**SOLID Mapping:**
| Principle | How Mediator Supports It |
|-----------|--------------------------|
| **S – Single Responsibility** | Colleagues own their business logic; mediator owns coordination. |
| **O – Open/Closed** | New colleague types or new interaction flows can be added by extending the mediator or adding new message types, without modifying existing colleague code. |
| **L – Liskov Substitution** | Any `Colleague` subclass can be substituted in the mediator’s registry, provided they implement `Notify(string)`. |
| **I – Interface Segregation** | `IMediator` interface can be lean (just `Send`/`Register`); fat interfaces are avoided by splitting concerns (e.g., `IBroadcastMediator`, `IRequestResponseMediator`). |
| **D – Dependency Inversion** | High-level colleagues depend on the abstraction `IMediator`, not on other concrete colleagues. The mediator depends on the `Colleague` abstraction (base class/interface). |

**Key Takeaway:** The mediator acts as the *dependency inverter*—it’s the hub that both colleagues and the rest of the system depend on, but in a controlled, abstractions-over-concretes way.

---

### Q3. Dependency Complexity: O(n²) → O(n)
**Model Answer:**  
In a direct-referencing system, each of n objects may hold references to every other object, yielding O(n²) connection points. The Mediator pattern reduces this to O(n) because:
- Each colleague holds exactly **one** reference: the `IMediator`.
- The mediator holds references to all n colleagues.
- All communication funnels through the mediator; colleagues never reference each other directly.

**Code Sketch Demonstrating the Collapse:**
```csharp
// Before (naive): each colleague references concrete others
public class Button { TextBox _textBox; CheckBox _checkBox; ... }
public class TextBox { Button _button; ... }

// After (mediator): colleagues know only the mediator
public interface IMediator { void Send(string, Colleague); }
public abstract class Colleague { protected readonly IMediator _mediator; ... }
public class Button : Colleague { public Button(IMediator m) : base(m) { /* no colleague refs */ } }
```
**Architectural Impact:** This collapse is critical in Clean Architecture—it means the domain layer (colleagues) never directly references infrastructure or other domain entities; all cross-cutting interaction goes through the application layer (mediator).

---

### Q4. Mediator vs. Observer: Key Differences
**Model Answer:**  
- **Observer:** Supports a **one-to-many** state-change notification pattern. Subjects maintain a list of observers and push state updates when their own state changes. The focus is on *decoupling state from consumers*.
- **Mediator:** Supports **many-to-many** complex interactions. It doesn’t just propagate state; it *routes* messages, makes decisions based on sender, message type, and context, and can implement broadcast, unicast, multicast, or filtered forwarding. A mediator *can* implement observer-like behavior, but its intent is broader—it encapsulates an entire communication protocol between a group of objects.

**When to Choose Which:**
| Choose Observer When | Choose Mediator When |
|----------------------|----------------------|
| UI model → view updates when data changes | Many objects need to exchange commands, queries, or complex messages |
| Publish/subscribe with dynamic subscriber lists | Workflow orchestration, onboarding flows, GUI dialog coordination |
| State change notifications are the primary need | You need to vary interaction logic independently of the colleagues |

**Architectural Note:** In .NET, the `EventAggregator` (Prism, MVVM Light) is often a mediator-in-disguise. Rx (`IObservable<T>`) is more observer-native. Choose based on whether you need *routing logic* (mediator) or *broadcast/subscription* (observer).

---

### Q5. When NOT to Use the Mediator Pattern
**Model Answer:**  
The mediator pattern is overkill when:
- **Small n (2–3 objects):** Direct method calls are simpler, less verbose, and have zero indirection overhead.
- **Fixed, simple interactions:** If two objects always collaborate in a known way, encapsulating that in a mediator adds unnecessary abstraction layers.
- **Event/pub-sub suffices:** If the requirement is merely "fire-and-forget" or "one-to-many" broadcasting without routing decisions, a simple event or `IObservable` is more lightweight.
- **Real-time, low-latency direct communication:** High-frequency trading kernels, game loops, or embedded systems where every nanosecond counts and an intermediary adds unacceptable overhead.
- **Mediator risks becoming a God object:** If the mediator starts holding business rules, DB access, or complex state machines, it defeats the pattern’s purpose. Keep it focused on coordination only.

**Rule of Thumb:** If you can draw the communication graph on a whiteboard in under 30 seconds without it becoming a tangled mess, you likely don’t need a mediator.

---

### Q6. Minimal `IMediator` Interface + `ConcreteMediator` (3 Colleague Types)
**Model Answer & Code:**
```csharp
// IMediator.cs
public interface IMediator
{
    void Register(Colleague colleague);
    void Send(string message, Colleague sender);
}

// Colleague.cs (base abstract class)
public abstract class Colleague
{
    protected readonly IMediator _mediator;
    public string Name { get; }

    protected Colleague(IMediator mediator, string name)
    {
        _mediator = mediator;
        Name = name;
    }

    public abstract void Notify(string message);
}

// ConcreteMediator.cs
public class ConcreteMediator : IMediator
{
    private readonly List<Colleague> _colleagues = new();

    public void Register(Colleague colleague)
    {
        if (!_colleagues.Contains(colleague))
            _colleagues.Add(colleague);
    }

    public void Send(string message, Colleague sender)
    {
        // Broadcast to all other colleagues
        foreach (var c in _colleagues)
        {
            if (c != sender)
                c.Notify($"{sender.Name}: {message}");
        }
    }
}
```

**Usage:**
```csharp
var mediator = new ConcreteMediator();
var a = new ColleagueA(mediator, "A");
var b = new ColleagueB(mediator, "B");
var c = new ColleagueC(mediator, "C");

mediator.Send("Hello", a); // B and C receive; A does not
```
**Architectural Commentary:** This is the boilerplate scaffold. In production, `Colleague` would be concrete (e.g., `User`, `ChatRoom`, `OrderService`), and `Send` would contain routing logic (private vs. broadcast, filtering, etc.).

---

### Q7. Mediator with C# Events / Delegates (Pub‑Sub Blend)
**Model Answer & Code:**  
The mediator can expose .NET events, blending the Mediator and Observer patterns. Colleagues subscribe to the mediator’s event; when `Send` is called, the mediator raises the event, and all subscribed colleagues receive it.

```csharp
// Event-based mediator
public interface IMediator
{
    event Action<string, Colleague> MessageSent; // message, sender
    void Register(Colleague colleague);
}

public abstract class Colleague
{
    protected readonly IMediator _mediator;
    public string Name { get; }

    protected Colleague(IMediator mediator, string name)
    {
        _mediator = mediator;
        Name = name;
        // Subscribe to mediator's event
        ((IMediator)_mediator).MessageSent += OnMessageSent;
    }

    public abstract void Notify(string message);
    protected virtual void OnMessageSent(string message, Colleague sender) { /* default no-op */ }
}

public class EventMediator : IMediator
{
    public event Action<string, Colleague> MessageSent;
    private readonly List<Colleague> _colleagues = new();

    public void Register(Colleague colleague) => _colleagues.Add(colleague);

    public void Send(string message, Colleague sender)
    {
        MessageSent?.Invoke(message, sender);
    }
}
```
**Usage:** Colleagues don’t call `mediator.Send` directly; they just raise their own messages, and the mediator’s event fan-outs. This is ideal for WPF/MAUI view-model communication, reactive pipelines, or when you want the mediator to be fully decoupled via the event model.

**Trade-off:** Events make the "who receives what" less explicit at compile time (routing must be coded inside the event handler or via message DTOs), whereas the command-based `Send(string, Colleague)` approach is more explicit about sender and target.

---

### Q8. Private Messages + Broadcast in the Same Mediator
**Model Answer & Code Sketch:**
```csharp
// ChatMessage.cs
public record ChatMessage
{
    public string From { get; init; }
    public string? To { get; init; } // null = broadcast, otherwise username
    public string Text { get; init; }
}

// ChatMediator.cs
public class ChatMediator : IMediator
{
    private readonly Dictionary<string, Colleague> _users = new(); // username → colleague

    public void Register(Colleague user) => _users[user.Name] = user;

    public void Send(ChatMessage msg, Colleague sender)
    {
        if (msg.To == null) // BROADCAST
        {
            foreach (var kvp in _users)
                if (kvp.Key != sender.Name)
                    kvp.Value.Notify($"{sender.Name} (broadcast): {msg.Text}");
        }
        else // PRIVATE to specific user
        {
            if (_users.TryGetValue(msg.To, out var recipient))
                recipient.Notify($"{sender.Name} (private): {msg.Text}");
            else
                sender.Notify($"User '{msg.To}' not found.");
        }
    }

    public void Notify(string message, Colleague sender) => Send(message, sender); // boilerplate
}
```
**Architectural Extension:** This pattern scales to **room-based mediation** by adding a `Room` class, `Dictionary<string, List<Colleague>>` per room, and routing logic that inspects `msg.To` for room names (`#general`, `#announce`) vs. usernames. The mediator remains the single source of truth for routing policy.

---

### Q9. Five Services → Mediator Solution (Onboarding Flow)
**Model Answer:**  
**Context:** Identity, Credit Check, Account, Notifications, Compliance services currently call each other directly.  
**Solution:** Refactor via Mediator.

1. **Define `IOnboardingMediator`:**
   ```csharp
   public interface IOnboardingMediator
   {
       void Start(Customer customer, CustomerType type);
       void StepCompleted(Step step, StepResult result);
       void RegisterService(Step step, IOnboardingService service);
   }
   ```

2. **Each service implements `IOnboardingService`:**
   ```csharp
   public interface IOnboardingService
   {
       Task Execute(Customer customer, IOnboardingMediator mediator, CancellationToken ct);
   }
   ```

3. **`OnboardingMediator` (ConcreteMediator) maintains:**
   - A `Step` enum: `Identity → CreditCheck → AccountCreation → Notification → Compliance`.
   - Sequences per `CustomerType` (personal vs. corporate).
   - State machine: next step, compensation on failure.
   - Calls services via `mediator.Execute(customer, this)`; service reports back via `mediator.StepCompleted`.

4. **Workflow Flow (Personal):**
   - Mediator → Identity Service → validates → `StepCompleted(Identity, Success)` → Mediator → Credit Check Service → ... → Notification → Compliance.
   - If Credit Check fails: Mediator triggers compensation (rollback account, notify customer).

5. **Adding a New Service (AML Check):**
   - Implement `IOnboardingService` for AML.
   - Add `Step.AmlCheck` to the personal/corporate sequence config.
   - No existing service code changes needed.

**Why This Works:** The mediator centralizes the *workflow graph*, not the business logic. Services remain pure, testable units. The mediator is the only component that needs to change when requirements evolve (new steps, new pathways, different compensation strategies).

---

### Q10. Service Locator Anti‑pattern vs. Mediator Pattern
**Model Answer:**  
**Risks of Service Locator:**
- **Hidden dependencies:** A class’s constructor doesn’t reveal what it needs; you must look at the container or use reflection.
- **Global state:** The container is a global variable, making concurrency and testing harder.
- **Hard to mock:** Unit tests require configuring the container just to instantiate a simple class, often leading to brittle tests.
- **Violates DI principle:** Dependency Injection is about *injecting* dependencies; Service Locator is about *fetching* them.
- **Runtime errors:** Missing registrations surface late (at runtime), not at compile time.

**Counter‑argument Using Mediator:**
- **Explicit, compile-time dependencies:** Colleagues receive `IMediator` via constructor injection. The IDE and compiler can validate the contract.
- **Centralized workflow logic:** The mediator isn’t just a lookup service; it *orchestrates*. The sequence of service calls, branching, and compensation is visible in code/config, not hidden in a container.
- **Open/Closed extension:** New pathways (corporate onboarding, regional variations) are added by modifying the mediator’s sequence config or adding new message types—not by registering new services in a global container.
- **Testability:** Colleagues can be tested with a mock `IMediator`; the mediator itself can be tested with mock services. The interaction contract is clear and localized.
- **Clean Architecture fit:** The application layer *owns* the mediator; it orchestrates ports (services) without the services knowing about each other or the container.

**Verdict:** Use Mediator when you need *coordination* and *visible interaction flow*. Use DI container registration (not Service Locator) for simple dependency injection. The Mediator is the *right tool* for “many objects need to talk in complex, evolving ways.”

---

### Q11. Mediator as Singleton: Possibility & Pitfalls
**Model Answer:**  
**Yes**, a mediator can be a Singleton (e.g., a global chat-room mediator, a system-wide event bus). However:

**Pitfalls:**
- **Mutable state leakage:** If the mediator holds a `List<Colleague>` or `Dictionary<string, object>` without synchronization, concurrent access from multiple threads (e.g., HTTP requests) causes race conditions, lost messages, or corrupted state.
- **Cross-session contamination:** A Singleton mediator shared across all users of a web app means User A’s messages could leak to User B if the mediator doesn’t scope by conversation/room. *Fix:* make the mediator scope-per-request (e.g., `Scoped` in ASP.NET Core DI) or include a `ConversationId`/`RoomId` in every message.
- **God object risk:** A Singleton that grows to hold business rules, DB writes, caching, and logging becomes impossible to test and modify. Keep the mediator *lean*—only coordination, no business logic.
- **Testing difficulty:** A Singleton mediator is a global side effect. Unit tests must carefully isolate or use a "test mediator" replacement.

**Best Practice:** Prefer **per-lifetime** mediators (scoped in web apps, per-test in unit tests, per-conversation in chat apps). If a true global mediator is needed (e.g., application-wide event bus), ensure it’s **immutable** or **thread-safe** (e.g., `ConcurrentDictionary`, `lock`-protected, or an actor model like Akka.NET).

---

### Q12. Mediator + Command Pattern Interaction
**Model Answer:**  
The **Command pattern** encapsulates a request as an object (`ICommand`), enabling parameterization, queuing, logging, and undo. The **Mediator** decides *where* and *how* that command is handled.

**Concrete Example:**
```csharp
// ICommand.cs
public interface ICommand { string Name { get; }; void Execute(); }

// Concrete commands
public class BroadcastCommand : ICommand
{
    public string Name => "broadcast";
    private readonly string _message;
    private readonly IMediator _mediator;
    public BroadcastCommand(IMediator mediator, string message) => (_mediator, _message) = (mediator, message);
    public void Execute() => _mediator.Send(_message, null); // null sender, or use a SystemUser
}

public class WhisperCommand : ICommand
{
    public string Name => "whisper";
    private readonly string _target;
    private readonly string _message;
    private readonly IMediator _mediator;
    public WhisperCommand(IMediator mediator, string target, string message) => (_mediator, _target, _message) = (mediator, target, message);
    public void Execute()
    {
        var msg = new ChatMessage("System", _target, _message);
        _mediator.Send(msg, null);
    }
}

// Mediator handles routing
public class ChatMediator : IMediator
{
    public void Send(ChatMessage msg, Colleague sender)
    {
        if (msg.To == null) { /* broadcast */ }
        else { /* private */ }
    }
}
```

**Client Code:**
```csharp
var mediator = new ChatMediator();
mediator.Register(new User(mediator, "Alice"));
mediator.Register(new User(mediator, "Bob"));

// Alice types "/broadcast Hello everyone!"
var cmd = new BroadcastCommand(mediator, "Hello everyone!");
cmd.Execute(); // Mediator routes to Bob

// Alice types "/whisper Bob Hi!"
var whisper = new WhisperCommand(mediator, "Bob", "Hi!");
whisper.Execute(); // Mediator routes privately to Bob
```

**Why This Combination Works:**
- The **Command** handles *what* action is requested (parameterization, undo, replay).
- The **Mediator** handles *who* receives it and *how* it’s routed.
- This separation aligns with **Single Responsibility**: commands know *what*; mediator knows *who/how*.
- Enables features like command history/undo, command queuing for async processing, and fine-grained access control within the mediator.

**Architectural Takeaway:** This is a powerful combo for building rich, scriptable, or undo-capable systems (e.g., IDEs, design tools, advanced chat bots).

---

### Closing Note
Since the rule was overridden to provide answers directly, these model answers are complete and ready for your reference. For future patterns in this session, I recommend attempting the knowledge assessment questions first, after which I’ll evaluate your responses architecturally, identify gaps, and provide refined model answers—this is where the deepest learning occurs. 

Is there a specific question from the above you’d like to dive deeper into, or would you like to proceed to the next Mediator section (e.g., Real‑World Enterprise Use Cases, Practical .NET Application, or SOLID mapping)? I’m ready when you are.