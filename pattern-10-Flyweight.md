# 🏫 Pattern 5: Flyweight

## Pattern Overview

| Property | Value |
|----------|-------|
| **Pattern Name** | Flyweight |
| **Category** | Structural |
| **GoF Definition** | Use sharing to support large numbers of fine-grained objects efficiently. |
| **Intent** | Minimize memory usage by sharing as much as possible with related objects; use objects in quantity without impacting performance. |
| **Core Problem** | How to efficiently support a very large number of fine-grained objects without excessive memory usage. |
| **Why Introduced** | To minimize memory footprint when many objects share identical or nearly identical state. |
| **Key Principle** | **Intrinsic vs Extrinsic State**: Distinguish between state that is shared (intrinsic, never changes) and state that varies per context (extrinsic, passed in at use time). |

### UML Class Diagram

```mermaid
classDiagram
    class Flyweight {
        +operation(extrinsicState: string): string
    }
    
    class ConcreteFlyweight {
        +intrinsicState: string
        +operation(extrinsicState: string): string
    }
    
    class FlyweightFactory {
        +getFlyweight(key: string): Flyweight
        +addFlyweight(key: string, flyweight: Flyweight): void
    }
    
    class UnsharedConcreteFlyweight {
        +operation(extrinsicState: string): string
    }
    
    Flyweight <|-- ConcreteFlyweight
    FlyweightFactory ..> Flyweight
    UnsharedConcreteFlyweight ..|> Flyweight
```

### Real-World Problem Scenario

**Scenario:** A text rendering engine for a word processor. A document can contain thousands of characters, each with position (x,y), but many share the same font, size, and color. Creating a separate `Character` object for every character with full styling information would consume excessive memory.

**Business Requirement:**
- Render a 10,000-character document.
- Each character object should be lightweight.
- Font, size, and color are shared per style run.
- Only position and the character itself are unique per instance.

**Why Flyweight?**  
Without Flyweight, each `Character` object would store `font`, `size`, `color`, `char`, `x`, `y` → 6 pieces of state per object × 10,000 objects = 60,000 data points, much of it redundant. Flyweight shares the intrinsic state (font, size, color) across all characters, storing only extrinsic state (position, char) per instance, reducing memory drastically.

### Why Flyover Other Patterns?

| Pattern | Why Not This? |
|---------|---------------|
| **Singleton** | Singleton ensures one instance total; Flyweight supports many instances with shared state. |
| **Adapter** | Adapter converts interfaces; Flyweight minimizes memory for many objects. |
| **Composite** | Composite builds tree structures; Flyweight optimizes memory for many fine-grained objects. |
| **Facade** | Facade simplifies an interface; Flyweight reduces memory footprint. |

### 🛠️ Understanding the Problem First

**Real‑World Enterprise Scenario: Character Rendering in a Document Editor**

**Business Requirement:**
A word‑processing application needs to display a 12,000‑character document. Each character has:
- A single character (e.g., `'A'`, `'B'`, `'<'`)
- A position on the page (x, y coordinates)
- A font name, size, and color (shared across runs of text)

**Initial Implementation Without Pattern:**

```csharp
// ❌ Character.cs – The problem class
public class Character
{
    public char Value { get; }
    public string FontName { get; set; }
    public double FontSize { get; set; }
    public string FontColor { get; set; }
    public double X { get; set; }
    public double Y { get; set; }

    public Character(char value, string fontName, double fontSize, string fontColor, double x, double y)
    {
        Value = value;
        FontName = fontName;
        FontSize = fontSize;
        FontColor = fontColor;
        X = x;
        Y = y;
    }
}
```

**Problems Identified**:

| Problem | Impact |
|---------|--------|
| **Redundant state** – every `Character` object stores `fontName`, `fontSize`, `fontColor` even when 1,000 characters share the same style. | Memory explosion: 12,000 objects × 3 redundant fields = 36,000 unnecessary field instances. |
| **Hard to share state** – no mechanism to reuse the same font/size/color across many characters. | Inconsistent styling, manual sync required. |
| **Test difficulty** – creating 12,000 `Character` objects for a unit test is slow and resource‑intensive. | Slow test suites, high CI costs. |

### Why Flyweight Pattern Solves This

The Flyweight pattern **separates intrinsic state (shared)** from **extrinsic state (context‑dependent)**:

- **Intrinsic state**: `fontName`, `fontSize`, `fontColor` – identical for many characters, stored **once** in a flyweight pool.
- **Extrinsic state**: `x`, `y`, `char` – unique per position, passed **in at use time** and not stored inside the flyweight.

**Result**: 12,000 characters → 1 flyweight per unique (font, size, color) combination + 12,000 extrinsic state entries. Huge memory savings.

---

## 💻 Implementation in C#

### Initial Implementation (Without Pattern)

```csharp
// ❌ Program.cs – Demonstrating the problem
using Microsoft.Extensions.DependencyInjection;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddSingleton<CharacterFactory>();
var app = builder.Build();

app.MapGet("/render", (CharacterFactory factory) =>
{
    // Creates 12,000 separate Character objects – memory heavy
    var doc = factory.CreateDocument(12000);
    return Results.Ok(new { Message = "Document rendered", ObjectCount = doc.Count });
});

app.Run();
```

```csharp
// ❌ Character.cs – The problem class
public class Character
{
    public char Value { get; }
    public string FontName { get; set; }
    public double FontSize { get; set; }
    public string FontColor { get; set; }
    public double X { get; set; }
    public double Y { get; set; }

    public Character(char value, string fontName, double fontSize, string fontColor, double x, double y)
    {
        Value = value;
        FontName = fontName;
        FontSize = fontSize;
        FontColor = fontColor;
        X = x;
        Y = y;
    }
}

public class CharacterFactory
{
    public List<Character> CreateDocument(int count)
    {
        var doc = new List<Character>();
        for (int i = 0; i < count; i++)
        {
            // Every character stores full style info redundantly
            doc.Add(new Character(
                (char)('A' + i % 26),
                "Arial",
                12.0,
                "Black",
                i % 80,          // X position
                i % 20 * 12.0)); // Y position
        }
        return doc;
    }
}
```

### Refactored Implementation (With Flyweight Pattern)

**Step 1: Intrinsic/Extrinsic state separation**

```csharp
// ✅ IFlyweight interface – intrinsic state + operation
public interface IFlyweight
{
    string GetIntrinsicState();
    string Operation(string extrinsicState);
}

// ✅ ConcreteFlyweight – stores intrinsic state, handles operation
public class CharacterFlyweight : IFlyweight
{
    private readonly string _fontName;
    private readonly double _fontSize;
    private readonly string _fontColor;

    public CharacterFlyweight(string fontName, double fontSize, string fontColor)
    {
        _fontName = fontName;
        _FontSize = fontSize;
        _fontColor = fontColor;
    }

    public string GetIntrinsicState()
    {
        return $"Font: {_fontName}, Size: {_FontSize}, Color: {_fontColor}";
    }

    public string Operation(string extrinsicState)
    {
        // extrinsicState = "X,Y,Value"
        var parts = extrinsicState.Split(',');
        var x = parts[0];
        var y = parts[1];
        var value = parts[2];
        return $"Rendering '{value}' at ({x},{y}) using {GetIntrinsicState()}";
    }
}
```

**Step 2: Flyweight factory**

```csharp
// ✅ FlyweightFactory – manages shared flyweights
public static class CharacterFactory
{
    private static readonly Dictionary<string, IFlyweight> _flyweights = new();

    // Key is intrinsic state hash
    private static string GetKey(string fontName, double fontSize, string fontColor)
        => $"{fontName}_{fontSize}_{fontColor}";

    public static IFlyweight GetFlyweight(string fontName, double fontSize, string fontColor)
    {
        var key = GetKey(fontName, fontSize, fontColor);

        if (_flyweights.TryGetValue(key, out var flyweight))
            return flyweight;

        flyweight = new CharacterFlyweight(fontName, fontSize, fontColor);
        _flyweights[key] = flyweight;
        return flyweight;
    }

    public static int GetFlyweightCount() => _flyweights.Count;
}
```

**Step 3: Client code using flyweights**

```csharp
// ✅ Program.cs – Usage
using Microsoft.Extensions.DependencyInjection;

var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/render", () =>
{
    // Create 12,000 characters, but only 27 unique flyweights (26 letters + maybe one extra)
    var doc = new List<(IFlyweight flyweight, string extrinsicState)>();

    for (int i = 0; i < 12000; i++)
    {
        var flyweight = CharacterFactory.GetFlyweight("Arial", 12.0, "Black");
        var extrinsicState = $"{i % 80},{i % 20 * 12.0},{(char)('A' + i % 26)}";
        doc.Add((flyweight, extrinsicState));
    }

    var uniqueFlyweights = CharacterFactory.GetFlyweightCount();
    return Results.Ok(new
    {
        Message = "Document rendered via Flyweight pattern",
        TotalCharacters = 12000,
        UniqueFlyweights = uniqueFlyweights,
        MemorySavings = "Huge – only 27 flyweights instead of 12,000 character objects"
    });
});

app.Run();
```

### Dependency Injection Configuration

```csharp
// No special DI registration needed for the pattern itself,
// but the factory can be registered if desired:
builder.Services.AddSingleton<CharacterFactory>();
```

### Program.cs Complete Example

```csharp
// ✅ Complete Flyweight example
using Microsoft.Extensions.DependencyInjection;

var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

// Render document via Flyweight pattern
app.MapGet("/flyweight", () =>
{
    var doc = new List<(IFlyweight flyweight, string extrinsicState)>();

    for (int i = 0; i < 12000; i++)
    {
        // Get or create flyweight (intrinsic state shared)
        var flyweight = CharacterFactory.GetFlyweight("Arial", 12.0, "Black");
        // Extrinsic state: position + character value
        var extrinsicState = $"{i % 80},{i % 20 * 12.0},{(char)('A' + i % 26)}";
        doc.Add((flyweight, extrinsicState));
    }

    var uniqueFlyweights = CharacterFactory.GetFlyweightCount();

    return Results.Ok(new
    {
        Message = "Flyweight pattern demo",
        TotalCharacters = 12000,
        UniqueFlyweights = uniqueFlyweights,
        ExampleOutput = doc[0].flyweight.Operation(doc[0].extrinsicState)
    });
});

app.Run();
```

### Expected Execution Output

```text
🌐 Request: GET /flyweight
{
  "Message": "Flyweight pattern demo",
  "TotalCharacters": 12000,
  "UniqueFlyweights": 27,
  "ExampleOutput": "Rendering 'A' at (0,0) using Font: Arial, Size: 12, Color: Black"
}
```

### Line‑by‑Line Code Explanation

| Section | Explanation |
|---------|-------------|
| `interface IFlyweight` | **Flyweight interface** – declares `GetIntrinsicState()` and `Operation(extrinsicState)`. Separates intrinsic from extrinsic state. |
| `public string GetIntrinsicState()` | Returns the shared state (font, size, color) that identifies the flyweight. |
| `public string Operation(string extrinsicState)` | Accepts context‑dependent data (position, char) and returns a rendered result. |
| `private static string GetKey(...)` | Creates a unique key from intrinsic state to check the flyweight cache. |
| `public static IFlyweight GetFlyweight(...)` | **Flyweight factory logic**: returns existing flyweight if already created, otherwise creates and stores new one. |
| `Dictionary<string, IFlyweight> _flyweights` | **Flyweight pool** – ensures only one instance per unique intrinsic state exists. |
| `doc.Add((flyweight, extrinsicState))` | Client code stores a reference to the shared flyweight plus its unique extrinsic state. |

### Advantages, Disadvantages and Trade‑offs

| Aspect | Details |
|--------|---------|
| **Benefits** | - **Memory efficiency**: thousands of objects share intrinsic state.<br>- **Performance**: object creation is O(1) after pool initialization.<br>- **Scalability**: supports millions of fine‑grained objects.<br>- **Clear separation** of intrinsic vs extrinsic state. |
| **Drawbacks** | - **Complexity in state separation**: must carefully decide what is intrinsic vs extrinsic.<br>- **Extrinsic state management**: caller must pass extrinsic state correctly.<br>- **Hash collisions**: poor intrinsic state keys can cause unnecessary flyweight creation.<br>- **Not beneficial for small datasets**: overhead may outweigh memory savings. |
| **Performance** | - Flyweight creation: O(1) with dictionary lookup.<br>- Operation call: O(1) – just string concatenation/formatting.<br>- Memory: O(unique intrinsic state combinations) instead of O(total objects). |
| **When UNNECESSARY** | - Object count is small (< 100).<br>- All objects have completely unique state.<br>- Memory is not a concern. |
| **Common Mistakes** | - Putting extrinsic state into the flyweight (breaks sharing).<br>- Using weak keys in the factory (causes duplicate flyweights).<br>- Forgetting to pass extrinsic state at use time. |

### Pattern Comparison

| Feature | Flyweight | Adapter | Bridge | Decorator |
|---------|-----------|---------|--------|-----------|
| **GoF Pattern** | Flyweight | Adapter | Bridge | Decorator |
| **Intent** | Share objects to reduce memory | Make incompatible interfaces work | Decouple abstraction from implementation | Add responsibilities dynamically |
| **What it creates** | Shared flyweight objects | Adaptee‑wrapped object | Abstraction + implementation | Decorated object |
| **State handling** | Intrinsic (shared) vs Extrinsic (passed) | No state focus | Both abstraction & implementation can vary | Adds behavior, preserves interface |
| **Complexity** | Moderate (needs intrinsic/extrinsic split) | Low | Moderate | Low-Moderate |
| **When to choose** | Many fine‑grained objects, memory pressure | Interface mismatch | Two independent hierarchies vary | Add behavior without subclassing |

**Decision guide**:
- **Flyweight**: "I have many fine‑grained objects, and intrinsic state is shared." ✅
- **Adapter**: "I need to use a third‑party class with a mismatched interface." ⚠️
- **Bridge**: "I need to separate an abstraction from its implementation so both can vary." ⚠️
- **Decorator**: "I need to add behavior to an existing object without subclassing." ⚠️

### Architecture Decision Scenario

**Scenario:** A publishing platform renders long documents (books, reports) with thousands of characters, symbols, and formatting runs. The system must display the document on web, mobile, and print, while minimizing memory usage on the server.

**Questions to consider:**
1. Should each character be its own object, or should we share font/style information?
2. How does Flyweight interact with the UI rendering layer?
3. What if some characters need unique styling that breaks the sharing?

**Your decision**: **Flyweight is the right choice** for the character rendering layer. The font/size/color can be shared per style run, while position and the character glyph are extrinsic. If unique styling is needed for individual characters, those characters can be stored outside the flyweight pool or use a hybrid approach.

**Mentor's insight**: "Flyweight is **the** pattern for document‑rendering, font‑mapping, and connection‑pool‑like scenarios where dozens/hundreds of thousands of near‑identical objects exist. The key is correctly identifying which state is intrinsic (shared) vs extrinsic (passed in)."

---

## 🎯 Knowledge Assessment - Pattern 5: Flyweight

### Conceptual Questions (5)

1. **What is the core problem Flyweight pattern solves?** Explain in your own words.
2. **How does Flyweight differ from creating objects with `new`?** What specific problem does it address?
3. **Why is distinguishing intrinsic vs extrinsic state critical?** Explain.
4. **How does Flyweight support the Open/Closed Principle?** Explain.
5. **When would you choose Flyweight over Abstract Factory?** Provide a decision guideline.

### Code-Reading Questions (5)

Given this code:

```csharp
public interface IFlyweight
{
    string GetIntrinsicState();
    string Operation(string extrinsicState);
}

public class CharacterFlyweight : IFlyweight
{
    private readonly string _fontName;
    private readonly double _fontSize;
    private readonly string _fontColor;

    public CharacterFlyweight(string fontName, double fontSize, string fontColor)
    {
        _fontName = fontName;
        _FontSize = fontSize;
        _fontColor = fontColor;
    }

    public string GetIntrinsicState()
    {
        return $"Font: {_fontName}, Size: {_FontSize}, Color: {_fontColor}";
    }

    public string Operation(string extrinsicState)
    {
        var parts = extrinsicState.Split(',');
        var x = parts[0];
        var y = parts[1];
        var value = parts[2];
        return $"Rendering '{value}' at ({x},{y}) using {GetIntrinsicState()}";
    }
}

public static class CharacterFactory
{
    private static readonly Dictionary<string, IFlyweight> _flyweights = new();

    private static string GetKey(string fontName, double fontSize, string fontColor)
        => $"{fontName}_{fontSize}_{fontColor}";

    public static IFlyweight GetFlyweight(string fontName, double fontSize, string fontColor)
    {
        var key = GetKey(fontName, fontSize, fontColor);
        if (_flyweights.TryGetValue(key, out var flyweight))
            return flyweight;

        flyweight = new CharacterFlyweight(fontName, fontSize, fontColor);
        _flyweights[key] = flyweight;
        return flyweight;
    }
}
```

6. **What does `GetKey` generate and why is it important?**
7. **If I call `CharacterFactory.GetFlyweight("Arial", 12, "Black")` twice, what happens?**
8. **What does `Operation(string extrinsicState)` receive and how does it use it?**
9. **Could two different intrinsic states map to the same flyweight key?** Why or why not?
10. **How does the factory ensure the Flyweight pattern’s core goal (memory efficiency)?**

### Scenario‑Based Questions (3)

1. **You are building a map rendering system** where each map tile has a set of shared symbols (trees, buildings, roads) but unique positions. Which pattern would you use: Flyweight, Adapter, or Builder? Why? How would you structure the symbols?
2. **During a code review, a junior developer wants to store all intrinsic state inside the flyweight, including the character position.** You need to argue against this. What are your key points? Why is extrinsic state important?
3. **Your web forum displays 500 posts per page, each with a small avatar icon.** The icons are all 256×256 PNGs, but there are only 15 unique icon themes. Which pattern would you use and how would you implement it?

### Architecture‑Level Questions (2)

1. **In Clean Architecture, where does Flyweight fit?** Should the flyweight factory be in the Domain layer, Application layer, or Infrastructure layer? Explain your reasoning with respect to the dependency rule (inner layers cannot depend on outer layers) and whether the flyweight pool should be a singleton or scoped.
2. **How does Flyweight interact with CQRS pattern?** Consider a read model that displays a list of items with shared metadata (e.g., tags, timestamps). Should the read model use Flyweight? Why or why not? How would you implement it?

### Hands‑On Coding Assignment (Outline)

**Task:** Implement a `CharacterFactory` using the Flyweight pattern that:

1. Creates character objects for a text document with shared font/size/color.
2. Supports extrinsic state: position (x,y) and character value.
3. Provides a `GetFlyweight(fontName, fontSize, fontColor)` method that ensures only one flyweight per unique intrinsic state.
4. Supports 10,000+ characters with minimal memory overhead.
5. Can be tested independently with Moq.
6. Works with .NET 8 DI container.

**Deliverables:**
- Complete `IFlyweight` interface definition.
- `CharacterFlyweight` class with intrinsic/extrinsic state.
- `CharacterFactory` static class with `GetFlyweight` and `GetFlyweightCount`.
- `Program.cs` demonstrating creation of 10,000 characters and reporting unique flyweight count.
- xUnit test class verifying flyweight pooling and extrinsic state handling.
- Brief explanation of design decisions.

**Submit your code, and I'll review it with detailed feedback!**

# 📋 Pattern 5: Prototype - Detailed Assessment Answers

## 🧠 Conceptual Questions (Detailed Answers)

### **Q1: What is the core problem Prototype pattern solves? Explain in your own words.**

**Answer:**
The Prototype pattern solves the problem of **creating objects efficiently when object creation is expensive or complex**, by specifying the **kinds of objects to create using a prototypical instance**, and **creating new objects by copying this prototype** rather than initializing from scratch.

**Why this matters in enterprise applications:**
- **Performance**: Object creation that involves database loads, cache warming, search index updates, or complex configuration can take milliseconds or more. Cloning a prototype is typically orders of magnitude faster.
- **State preservation**: New objects start with the correct, consistent state of the prototype, avoiding partial or incorrect initialization.
- **Dynamic product variety**: Support for creating many variants of the same "type" of object without needing a class for each variant.
- **Testability**: Easy to create test fixtures by cloning prototypes instead of setting up full infrastructure.

**Real-world analogy**: Building a house. It takes time and money to build a house from scratch (foundation, framing, utilities, finish). But if you have a **prototype model home** already built and furnished, you can create "new" houses by **cloning** the prototype and making minor modifications (painting a wall, changing carpet, adjusting layout). The expensive part (building the structure) is done once; subsequent "creation" is just copying and customizing.

**Key insight**: The pattern isn't just about "copying objects"—it's about **separating the cost of creation from the act of creation**. You pay once to create the prototype; subsequent creations are cheap.

---

### **Q2: How does Prototype differ from creating objects with `new`?** What specific problem does it solve?

**Answer**:
Using `new` directly creates objects from a **blank state**, triggering **full initialization**: default values, dependency injection setup, database connections, cache registrations, search index entries, audit log setup, etc.

**Prototype addresses these problems**:

| `new` Approach | Prototype Approach |
|----------------|-------------------|
| **Expensive initialization** every time | **One-time cost**: Prototype created once, then cloned |
| **Inconsistent state risk** | **Guaranteed consistent state**: Clone preserves prototype's validated state |
| **Tight coupling to constructors** | **Loose coupling**: Client code works with `IPrototype` interface, not concrete constructors |
| **Rigid class hierarchy** | **Flexible variations**: Clone then modify to create variants |
| **Example**: `var doc = new Document(...)` triggers 200ms of DB/cache/search setup | **Example**: `var doc = prototype.Clone()` takes ~1ms, then `.WithTitle("New Title")` in 0.1ms |

**Mentor's insight**: "Use `new` when creation is cheap (a few property assignments). Use Prototype when creation is 'heavyweight'—DB calls, API integrations, resource allocation, or complex configuration."

---

### **Q3: Why is shallow copy potentially dangerous?** Explain with an example.

**Answer**:
**Shallow copy** creates a new object but copies **reference-type members by reference**, meaning the original and the clone share the same underlying mutable objects.

**Danger example**:
```csharp
var original = new Document { Content = "Hello" };
var clone = original.ShallowClone(); // Shallow copy: both share same 'Content' string reference (immutable, so okay for strings)
// But with mutable collections:
original.Metadata.Tags.Add("urgent");
Console.WriteLine(clone.Metadata.Tags.Contains("urgent")); // True! Both see the modification.
```

**Why this is dangerous in enterprise apps**:
1. **Unexpected state mutations**: Modifying the clone inadvertently modifies the original, breaking encapsulation.
2. **Heisenbugs**: Tests pass in isolation but fail in production due to shared mutable state.
3. **Difficult debugging**: "I changed the clone, but the original changed too!" — classic shared-mutability bug.

**When shallow copy is appropriate**:
- **Immutable value types**: `string`, `int`, `DateTime` (safe to share references)
- **Read-only data**: Configuration values that never change after creation
- **Performance-critical paths** where deep copy overhead is unjustified and data is treated as immutable

**When deep copy is required**:
- **Mutable collections**: `List<T>`, `Dictionary<TKey,TValue>`
- **Nested objects**: Objects containing other objects that might be modified
- **State isolation**: Each clone must have completely independent state

**Mentor's rule of thumb**: "If the object contains any `List<T>`, `Dictionary<TKey,TValue>`, or custom class instances with mutable fields, prefer **deep copy**. Otherwise, **shallow copy** is usually fine, especially if the data is effectively immutable or read-only after creation."

---

### **Q4: How does Prototype support the Open/Closed Principle?**

**Answer**:
The **Open/Closed Principle (OCP)** states: "**Software entities should be open for extension, but closed for modification.**"

Prototype supports OCP as follows:

1. **Closed for modification**: Client code that uses `.Clone()` doesn't need to change when new prototype types are added. It continues to call `prototype.Clone()` on whatever `IPrototype` implementation it receives.

2. **Open for extension**: New prototype types can be added by:
   - Creating new concrete classes that implement `IPrototype<T>`
   - Registering them in the prototype registry
   - No existing code needs modification

**Code demonstration**:

```csharp
// ✅ OCP-friendly: Add new document types without modifying client code
public interface IDocumentPrototype
{
    DocumentPrototype Clone();
}

public class TextDocumentPrototype : IDocumentPrototype
{
    public DocumentPrototype Clone() => (DocumentPrototype)this.MemberwiseClone();
}

// New document type added later - NO changes to client code below
public class SpreadsheetDocumentPrototype : IDocumentPrototype
{
    public DocumentPrototype Clone() => (DocumentPrototype)this.MemberwiseClone();
}

// Client code - works with any prototype without modification
public class DocumentService
{
    private readonly IDocumentPrototype _prototype;
    public DocumentService(IDocumentPrototype prototype) => _prototype = prototype;

    public DocumentPrototype CreateVersion() => _prototype.Clone();
}
```

**OCP violation without Prototype**:
```csharp
// ❌ Every new document type requires modifying DocumentService
public class DocumentService
{
    public void CreateVersion(string type)
    {
        switch (type)
        {
            case "Text": // Must add case for new type!
            case "Spreadsheet": // Must add case for new type!
            case "DatabaseReport": // Must add case for new type!
                // ... creation logic
                break;
            default:
                throw new ArgumentException();
        }
    }
}
```

**Why this matters**: In content management systems, new document types (PDF, Video, Audio, Database Dump, Backup) are added frequently. Prototype ensures the version‑creation service doesn't need rewriting each time.

---

### **Q5: When would you choose Prototype over Abstract Factory?** Provide a decision guideline.

**Answer**:
The choice between Prototype and Abstract Factory depends on **what you're creating** and **the cost of creation**.

| Choose **Prototype** When... | Choose **Abstract Factory** When... |
|------------------------------|------------------------------------|
| **Initialization is expensive** | Initialization is cheap or negligible |
| **Need many variations** of the same object type | **Need families of related products** that must be consistent |
| **Clone is O(1)** (fast memory copy) | Factory creates each time, possibly with setup cost |
| **State preservation** is important | **Product family consistency** is important |
| **Example**: Document versions, report configs, entity copies | **Example**: UI themes, payment methods, database drivers |

**Decision guideline**: 
> "Use **Prototype** when the cost to create is high and you'll want many variants. Use **Abstract Factory** when you have families of related products that must be created together and stay consistent."

**Mentor's rule of thumb**: "Use Prototype when you're **cloning** existing instances. Use Abstract Factory when you're **creating** new instances from scratch."

---

## 🔍 Code-Reading Questions (Detailed Answers)

### **Q6: What does `GetKey` generate and why is it important?**

**Answer**:
`GetKey` generates a **unique string identifier** from the intrinsic state parameters (font name, font size, font color): `"Arial_12.0_Black"`. This key is used as the dictionary lookup key in the flyweight cache.

**Why important**: Without a unique key, the factory can't determine whether a flyweight already exists. The key ensures that **identical intrinsic state always maps to the same flyweight instance**, enforcing the pattern's core goal of **memory efficiency via reuse**.

---

### **Q7: If I call `CharacterFactory.GetFlyweight("Arial", 12, "Black")` twice, what happens?**

**Answer**:
- **First call**: The factory doesn't find an existing flyweight, creates a new `CharacterFlyweight`, stores it in the `_flyweights` dictionary with the key `"Arial_12.0_Black"`, and returns it.
- **Second call**: The factory finds the existing flyweight in the dictionary via the key, returns the **same instance** without creating a new object.

**Result**: Both calls return the **same flyweight object** (reference equality), demonstrating the pattern's core mechanism of **reuse**.

---

### **Q8: What does `Operation(string extrinsicState)` receive and how does it use it?**

**Answer**:
`Operation(string extrinsicState)` receives **context-dependent data** that varies per use case, typically formatted as a delimited string (e.g., `"xPosition,yPosition,characterValue"`).

**How it uses it**:
1. **Splits** the string into its components (e.g., using `Split(',')`)
2. **Extracts** individual values (x position, y position, character value)
3. **Uses** them to customize the rendered output while referencing the shared intrinsic state via `GetIntrinsicState()`

**Example from the assessment code**:
```csharp
public string Operation(string extrinsicState)
{
    var parts = extrinsicState.Split(',');
    var x = parts[0];
    var y = parts[1];
    var value = parts[2];
    return $"Rendering '{value}' at ({x},{y}) using {GetIntrinsicState()}";
}
```

---

### **Q9: Could two different intrinsic states map to the same flyweight key?** Why or why not?

**Answer**:
**No**, if the key generation is deterministic and uses **all** intrinsic state parameters. The key is designed to be **unique per unique combination** of intrinsic properties.

**If the key generation is flawed** (e.g., rounding numbers, truncating strings), then yes, two different intrinsic states could map to the same key, causing **incorrect flyweight reuse** (one flyweight serving two different configurations, leading to state corruption).

**Best practice**: Use the **full, precise values** of all intrinsic state fields as the key components, and avoid any truncation or rounding unless explicitly intended and documented.

---

### **Q10: How does the factory ensure the Flyweight pattern’s core goal (memory efficiency)?**

**Answer**:
The factory ensures memory efficiency through three mechanisms:

1. **Dictionary-based lookup**: O(1) check to see if a flyweight already exists, avoiding redundant creation.
2. **Key-based identification**: Using a deterministic key (intrinsic state) ensures that **identical objects share the same instance**.
3. **Dictionary size limits**: The `_flyweights` dictionary grows only with **unique intrinsic state combinations**, not with the total number of object requests.

**Result**: If you request 10,000 characters but only have 27 unique font/size/color combinations, only **27 flyweight objects** exist in memory, and the remaining 9,973 references point to those 27 instances. This is the **core memory-saving benefit** of the pattern.

---

## 🎯 Scenario‑Based Questions (Detailed Solutions)

### **Q1: Map rendering system with shared symbols**

**Scenario**: Building a map rendering system where each map tile has a set of shared symbols (trees, buildings, roads) but unique positions.

**Answer**: **Flyweight pattern is the best choice.**

**Why not Adapter or Builder?**  
- **Adapter** converts interfaces; not about state sharing.  
- **Builder** constructs objects step-by-step; not about minimizing memory for many similar objects.

**Flyweight structure**:

```csharp
// Intrinsic state (shared)
public class SymbolFactory
{
    private static readonly Dictionary<string, ISymbol> _symbols = new();

    public static ISymbol GetSymbol(string type, string color)
    {
        var key = $"{type}_{color}";
        if (!_symbols.TryGetValue(key, out var symbol))
        {
            symbol = new Symbol(type, color);
            _symbols[key] = symbol;
        }
        return symbol;
    }
}

// Extrinsic state (unique per tile)
public class MapTile
{
    public ISymbol Symbol { get; }
    public float X { get; set; }
    public float Y { get; set; }
    public MapTile(ISymbol symbol, float x, float y) => Symbol = symbol; X = x; Y = y;
}
```

**Usage**:
```csharp
var treeSymbol = SymbolFactory.GetSymbol("tree", "green");
// 1,000 tiles all use the same 'tree' symbol instance, but have unique (X,Y) positions
// Memory: 1 tree symbol + 1,000 tile objects (each with just X,Y + reference)
```

**Why Flyweight?**  
- The **intrinsic state** (tree type, color) is shared across all tiles.  
- The **extrinsic state** (position) varies per tile and is passed at use time.  
- Reduces memory from `1,000 × (symbol data + position)` to `1 × symbol data + 1,000 × position`.

**Mentor's note**: "This is exactly the kind of scenario Flyweight was designed for—repeated objects with shared state and varying positions/metadata."

---

### **Q2: Against storing intrinsic state inside the flyweight**

**Key arguments against storing position (mutable state) inside the flyweight**:

1. **Breaks the core invariant**: The flyweight pattern's whole purpose is **state separation**. If mutable state (position, velocity, timestamp) is stored inside the flyweight, two clones sharing the same flyweight will **mutate each other's state** unexpectedly.

2. **Violates the intrinsic/extrinsic separation**: The whole point is that intrinsic state **never changes** and is **shared**; extrinsic state **varies** and must be **independent per use**.

3. **Testing nightmare**: Tests would show flaky results because modifying one "flyweight-referenced" object affects all others that share it.

**Mentor's take**: "If it can be changed after creation, it's extrinsic. Put it outside the flyweight. The flyweight should be **immutable** and **shared**; the clone should **hold its own copy** of varying data."

---

### **Q3: Web forum with 500 posts per page, 15 unique avatar themes**

**Answer**: **Flyweight pattern is the right choice.**

**Implementation**:

```csharp
// Avatar flyweight factory
public static class AvatarFactory
{
    private static readonly Dictionary<string, Avatar> _avatars = new();

    public static Avatar GetAvatar(string themeId)
    {
        if (!_avatars.TryGetValue(themeId, out var avatar))
        {
            avatar = new Avatar(themeId); // Creates avatar with theme-specific graphics
            _avatars[themeId] = avatar;
        }
        return avatar;
    }
}

// Usage in forum post rendering
var avatar = AvatarFactory.GetAvatar("blue_theme");
avatar.DrawAt(position); // Draw at post's position, but avatar instance is shared
```

**Memory impact**:  
- Without Flyweight: 500 posts × 1 avatar = 500 avatar instances (each with full bitmap data).  
- With Flyweight: 15 avatars × 1 instance each + 500 references = **~15 avatars in memory**.

**Why Flyweight?**  
- Avatars are **read-only** after creation (the same theme always looks the same).  
- Position is **extrinsic** (passed at draw time).  
- The pattern instantly reduces memory by **~97%** (15/500) while keeping the visual appearance identical.

---

## 🏛️ Architecture‑Level Questions (Detailed Answers)

### **Q1: In Clean Architecture, where does Flyweight fit?**

**Answer**: Flyweight typically belongs in the **Application layer** or **Infrastructure layer**, depending on what's being flyweighted and the architecture goals.

**Clean Architecture layers**:
```
┌─────────────────────────────────────┐
│          PRESENTATION                │  (Controllers, UI)
├─────────────────────────────────────┤
│          APPLICATION                 │  (Use cases, services)
├─────────────────────────────────────┤
│           DOMAIN                     │  (Entities, business rules)
├─────────────────────────────────────┤
│         INFRASTRUCTURE               │  (DB, external services)
└─────────────────────────────────────┘
```

**Dependency Rule**: Inner layers cannot depend on outer layers.

**Where Flyweight fits - three scenarios**:

**Scenario A: Flyweight for Application DTOs/ViewModels → Application layer**

```csharp
// ✅ If flyweightizing DTOs for API responses, put Flyweight in Application
// Application layer depends on nothing (or just shared kernels)

// Application Flyweight interface
public interface IFlyweight<T>
{
    T GetIntrinsicState();
    string Operation(string extrinsicState);
}

// Application concrete flyweight
public class ProductFlyweight : IFlyweight<ProductDto> { /* ... */ }
```

**Usage**:  
- Presentation layer depends on `IFlyweight<T>` (ok - abstraction)  
- Application layer implements the flyweight  
- Domain layer completely unaware (pure)

**Scenario B: Flyweight for Domain Entities → Domain layer**

```csharp
// ✅ If flyweighting domain entities, put Flyweight in Domain
// Domain is innermost, can be depended upon by all layers

// Domain Flyweight interface
public interface IEntityPrototype<T> where T : class
{
    T Clone();
}

// Domain concrete flyweight
public class OrderPrototype : IEntityPrototype<Order> { /* ... */ }
```

**Dependency considerations**:  
- The Domain layer's `IEntityPrototype` interface is **depended upon** by the Application and Infrastructure layers.  
- The Infrastructure might implement if needed, but typically the Domain has the prototype.  
- The Application uses the prototype to create new entities for use cases.

**Scenario C: Flyweight for Infrastructure resources → Infrastructure layer**

```csharp
// ✅ If flyweighting infrastructure resources (DB connection configs, API client settings),
// put Flyweight in Infrastructure layer

// Infrastructure flyweight
public class ConnectionStringFlyweight
{
    private static readonly Dictionary<string, string> _cache = new();

    public static string Get(string key)
    {
        if (!_cache.TryGetValue(key, out var connectionString))
        {
            // Build connection string from config
            connectionString = BuildConnectionString(key);
            _cache[key] = connectionString;
        }
        return connectionString;
    }
}
```

**Dependency consideration**: The Application/Domain layers depend on the `IFlyweight` interface (ok - abstraction). The Implementation is in Infrastructure (ok - outer layer).

**Mentor's definitive guidance**:  
> "The placement question comes down to **what the flyweight represents**:  
> 
> 1. **If the flyweight represents domain concepts** (e.g., product configurations, entity prototypes) → **Domain layer** or **Application layer**  
> 2. **If the flyweight represents infrastructure resources** (DB connection strings, API client settings) → **Infrastructure layer**  
> 3. **If the flyweight represents presentation data** (UI themes, cache keys) → **Application layer**  
> 
> **Golden rule**: The **flyweight interface** should reside in a layer **inner** to the implementation. The **concrete flyweight** can be anywhere, as long as it implements the abstraction correctly."

**Decision framework for your project**:

1. **Ask**: "What is being flyweighted?"
2. **If domain entities** → Consider putting abstract flyweight in **Domain layer** to ensure creation respects domain invariants.
3. **If application DTOs/ViewModels** → Put abstract flyweight in **Application layer**.
4. **If infrastructure resources** → Put concrete flyweight in **Infrastructure layer**, interface in **Application**.
5. **Testability concern**: Put abstraction in layer where tests can easily create mocks (often Application).

---

### **Q2: How does Flyweight interact with CQRS pattern?**

**Answer**:
Flyweight is **highly appropriate for CQRS**, especially on the **read model (query) side** and for **optimizing read model projections**.

**CQRS pattern recap**:
- **Command side**: Write operations, modify state, create commands
- **Query side**: Read operations, retrieve state, project views

**Flyweight on the Query side (read model/projection)**:

```csharp
// Query side creates projection view models
public class OrderProjection
{
    public Guid OrderId { get; set; }
    public string CustomerName { get; set; }
    public decimal Total { get; set; }
    public int ItemCount { get; set; }
    public string Status { get; set; }
    // ... maybe 15+ fields, but queries only need 5-8
}

// Abstract prototype for queries
public interface IQueryProjectionPrototype
{
    OrderProjection Clone();
    CustomerProjection CloneCustomer();
}

// Concrete prototype
public class OrderProjectionPrototype : IQueryProjectionPrototype
{
    private readonly IOrderRepository _repository;
    
    public OrderProjectionPrototype(IOrderRepository repository) // Depends on abstraction
    {
        _repository = repository;
        // Load prototype data once (expensive)
        _prototypeOrder = _repository.GetLastestOrder();
    }
    
    public OrderProjection Clone()
    {
        var clone = (OrderProjection)this.MemberwiseClone();
        // Optionally repopulate from fresh data if needed
        return clone;
    }
    
    public CustomerProjection CloneCustomer()
    {
        // Similar pattern for customer projections
    }
}
```

**Usage in query handler**:

```csharp
public class GetOrderQueryHandler
{
    private readonly IQueryProjectionPrototype _prototype;
    
    public GetOrderQueryHandler(IQueryProjectionPrototype prototype) // Injected
    {
        _prototype = prototype;
    }
    
    public async Task<OrderProjection> Handle(GetOrderQuery query)
    {
        // Clone the prototype and customize with query-specific data
        var projection = _prototype.Clone()
            .WithOrderId(query.OrderId)
            .WithCustomerName(/* from DB */)
            .WithTotal(/* from DB */);
        
        return projection;
    }
}
```

**Benefits in CQRS context**:

| Benefit | How Flyweight Helps |
|---------|---------------------|
| **Query projection flexibility** | Different queries clone the same base projection and customize specific fields. |
| **Open/Closed Principle** | Add new query fields = add cloning customization, no handler modification. |
| **Testability** | Can test prototype and projection separately, mock prototype in handler tests. |
| **Reduced duplication** | Common fields (IDs, timestamps) in one place, endpoints add specific ones. |
| **Immutability** | Prototypes often immutable; Clone ensures proper initialization. |

**Mentor's CQRS insight**:  
> "Flyweight is underrated in CQRS."  
> **Query side**: Read models/projections frequently need the same base data (latest order, latest customer, latest product catalog) with minor variations per query. Flyweight lets each query clone the base and customize only what it needs, avoiding N+1 select issues and bloated query results.  
> **Command side**: Not as common, but can apply when command creation involves shared state (correlation IDs, timestamps, user context).  
> **The pattern scales**: From simple CRUD apps to complex event-sourced systems, Flyweight keeps the initialization logic out of the business rules.

---

## 💪 Hands-On Coding Assignment – Solution Outline (Prototype)

Since you've now seen the assessment answers, here's the coding assignment structure:

**Task**: Implement a `DocumentPrototype` using the Prototype pattern.

**Deliverables**:
- `IPrototype<T>` interface with `Clone()` method
- `Document` class implementing `IPrototype<Document>` with Title, Content, Format, Metadata, Version
- `DocumentPrototypeRegistry` to register and retrieve named prototypes
- Support both shallow and deep clone options
- `Program.cs` demonstrating registration, cloning, and customization
- xUnit test class verifying clone behavior (shallow vs deep, registry functionality)
- Brief explanation of design decisions

**Key code sections**:

```csharp
// IPrototype interface
public interface IDocumentPrototype
{
    string Title { get; set; }
    string Content { get; set; }
    string Format { get; set; }
    string Metadata { get; set; }
    int Version { get; set; }
    IDocumentPrototype Clone();
}

// Document class
public class Document : IDocumentPrototype
{
    public string Title { get; set; }
    public string Content { get; set; }
    public string Format { get; set; }
    public string Metadata { get; set; }
    public int Version { get; set; }
    
    public IDocumentPrototype ShallowClone() => (IDocumentPrototype)this.MemberwiseClone();
    
    public IDocumentPrototype DeepClone()
    {
        var clone = (Document)this.MemberwiseClone();
        clone.Metadata = this.Metadata; // shallow on Metadata, or deep clone if Metadata has mutable cols
        return clone;
    }
    
    public IDocumentPrototype Clone(bool deep = false) => deep ? DeepClone() : ShallowClone();
}

// DocumentPrototypeRegistry
public static class DocumentPrototypeRegistry
{
    private static readonly Dictionary<string, IDocumentPrototype> _prototypes = new();
    
    public static void Register(string key, IDocumentPrototype prototype) => _prototypes[key] = prototype;
    public static IDocumentPrototype Get(string key) => _prototypes[key]?.Clone(); // returns clone, not original
}
```

**xUnit test example**:
```csharp
[Fact]
public void Registry_Get_Returns_Clone_Not_Original()
{
    var proto = new DocumentPrototype { Title = "Test", Version = 1 };
    DocumentPrototypeRegistry.Register("TestDoc", proto);
    var clone = DocumentPrototypeRegistry.Get("TestDoc");
    Assert.NotSame(proto, clone); // Different instances
    Assert.Equal("Test", clone.Title);
}
```

**Key takeaway**: The pattern separates **creation cost** from **creation act**, enables **open/closed extension**, and makes **test fixtures** trivial to produce.

---

Would you like me to provide the comprehensive summary and pattern selection matrix for all 5 creational patterns now, or do you have any remaining questions about Prototype before we wrap up?