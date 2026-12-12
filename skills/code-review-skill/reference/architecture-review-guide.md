# Architecture Review Guide

Architecture design review guide to help evaluate whether code architecture is sound and design choices are appropriate.

## SOLID Principles Checklist

### S - Single Responsibility Principle (SRP)

**Check points:**
- Does this class/module have only one reason to change?
- Do the methods in the class all serve the same purpose?
- If describing this class to a non-technical person, can you explain it in one sentence?

**Signals to watch for in code review:**
```
⚠️ Class names contain vague words like "And", "Manager", "Handler", "Processor"
⚠️ A class exceeds 200-300 lines of code
⚠️ A class has more than 5-7 public methods
⚠️ Different methods operate on completely different data
```

**Review questions:**
- "What is this class responsible for? Can it be split?"
- "If requirement X changes, which methods need to change? What about requirement Y?"

### O - Open/Closed Principle (OCP)

**Check points:**
- When adding new features, must existing code be modified?
- Can new behavior be added through extension (inheritance, composition)?
- Are there large if/else or switch statements handling different types?

**Signals to watch for in code review:**
```
⚠️ switch/if-else chains handling different types
⚠️ Adding a new feature requires modifying a core class
⚠️ Type checks (instanceof, typeof) scattered through the code
```

**Review questions:**
- "If we add a new X type, which files must change?"
- "Will this switch statement grow as new types are added?"

### L - Liskov Substitution Principle (LSP)

**Check points:**
- Can a subclass fully replace its parent?
- Does a subclass change the expected behavior of a parent method?
- Does a subclass throw exceptions the parent did not declare?

**Signals to watch for in code review:**
```
⚠️ Explicit type casting
⚠️ Subclass methods throw NotImplementedException
⚠️ Subclass methods are empty or only return
⚠️ Call sites that use the base type must check the concrete type
```

**Review questions:**
- "If a subclass replaces the parent, does caller code need to change?"
- "Does this method's behavior in the subclass honor the parent's contract?"

### I - Interface Segregation Principle (ISP)

**Check points:**
- Is the interface small and focused enough?
- Are implementing classes forced to implement methods they do not need?
- Do clients depend on methods they do not use?

**Signals to watch for in code review:**
```
⚠️ Interfaces with more than 5-7 methods
⚠️ Implementing classes have empty methods or throw NotImplementedException
⚠️ Interface names are too broad (IManager, IService)
⚠️ Different clients use only part of the interface
```

**Review questions:**
- "Are all methods on this interface used by every implementing class?"
- "Can this large interface be split into smaller, purpose-specific interfaces?"

### D - Dependency Inversion Principle (DIP)

**Check points:**
- Do high-level modules depend on abstractions rather than concrete implementations?
- Is dependency injection used instead of directly constructing objects with new?
- Are abstractions defined by high-level modules rather than low-level ones?

**Signals to watch for in code review:**
```
⚠️ High-level modules directly new up low-level concrete classes
⚠️ Imports of concrete implementations instead of interfaces/abstract classes
⚠️ Configuration and connection strings hardcoded in business logic
⚠️ Hard to write unit tests for a class
```

**Review questions:**
- "Can this class's dependencies be replaced with mocks in tests?"
- "If we swap the database/API implementation, how many places must change?"

---

## Architecture Anti-Pattern Recognition

### Fatal Anti-Patterns

| Anti-Pattern | Recognition Signal | Impact |
|--------|----------|------|
| **Big Ball of Mud** | No clear module boundaries; any code may call any other code | Hard to understand, change, and test |
| **God Object** | A single class takes on too many responsibilities; knows too much, does too much | High coupling; hard to reuse and test |
| **Spaghetti Code** | Chaotic control flow, goto or deep nesting; hard to follow execution paths | Hard to understand and maintain |
| **Lava Flow** | Ancient code nobody dares touch; lacks docs and tests | Technical debt accumulates |

### Design Anti-Patterns

| Anti-Pattern | Recognition Signal | Suggestion |
|--------|----------|------|
| **Golden Hammer** | Using the same technology/pattern for every problem | Choose solutions that fit the problem |
| **Gas Factory (Over-engineering)** | Solving simple problems with complex solutions; abusing design patterns | YAGNI; start simple, add complexity later |
| **Boat Anchor** | Unused code written for "we might need it later" | Delete unused code; write it when needed |
| **Copy-Paste Programming** | The same logic appears in multiple places | Extract shared methods or modules |

### Review Comments

```markdown
🔴 [blocking] "This class is 2000 lines; recommend splitting into several focused classes"
🟡 [important] "This logic is duplicated in 3 places; consider extracting a shared method?"
💡 [suggestion] "This switch statement could be replaced with the Strategy pattern for easier extension"
```

---

## Coupling and Cohesion Assessment

### Coupling Types (Best to Worst)

| Type | Description | Example |
|------|------|------|
| **Message coupling** ✅ | Pass data via parameters | `calculate(price, quantity)` |
| **Data coupling** ✅ | Share simple data structures | `processOrder(orderDTO)` |
| **Stamp coupling** ⚠️ | Share a complex structure but use only part of it | Pass an entire User object but only use name |
| **Control coupling** ⚠️ | Pass a control flag that changes behavior | `process(data, isAdmin=true)` |
| **Common coupling** ❌ | Share global variables | Multiple modules read/write the same global state |
| **Content coupling** ❌ | Directly access another module's internals | Directly manipulate another class's private fields |

### Cohesion Types (Best to Worst)

| Type | Description | Quality |
|------|------|------|
| **Functional cohesion** | All elements complete a single task | ✅ Best |
| **Sequential cohesion** | Output becomes the next step's input | ✅ Good |
| **Communicational cohesion** | Operate on the same data | ⚠️ Acceptable |
| **Temporal cohesion** | Tasks that happen to run at the same time | ⚠️ Poor |
| **Logical cohesion** | Logically related but functionally different | ❌ Bad |
| **Coincidental cohesion** | No clear relationship | ❌ Worst |

### Metric Reference

```yaml
Coupling metrics:
  CBO (Coupling Between Objects):
    Good: < 5
    Warning: 5-10
    Danger: > 10

  Ce (Efferent Coupling):
    Description: how many external classes are depended on
    Good: < 7

  Ca (Afferent Coupling):
    Description: how many classes depend on this one
    High value means: changes have wide impact; needs stability

Cohesion metrics:
  LCOM4 (Lack of Cohesion of Methods):
    1: single responsibility ✅
    2-3: may need splitting ⚠️
    >3: should be split ❌
```

### Review Questions

- "How many other modules does this module depend on? Can that be reduced?"
- "How many other places will changing this class affect?"
- "Do this class's methods all operate on the same data?"

---

## Layered Architecture Review

### Clean Architecture Layer Checks

```
┌─────────────────────────────────────┐
│         Frameworks & Drivers        │ ← outermost: Web, DB, UI
├─────────────────────────────────────┤
│         Interface Adapters          │ ← Controllers, Gateways, Presenters
├─────────────────────────────────────┤
│          Application Layer          │ ← Use Cases, Application Services
├─────────────────────────────────────┤
│            Domain Layer             │ ← Entities, Domain Services
└─────────────────────────────────────┘
          ↑ dependencies point only inward ↑
```

### Dependency Rule Checks

**Core rule: source-code dependencies may only point inward**

```typescript
// ❌ violates the dependency rule: Domain depends on Infrastructure
// domain/User.ts
import { MySQLConnection } from '../infrastructure/database';

// ✅ correct: Domain defines the interface; Infrastructure implements it
// domain/UserRepository.ts (interface)
interface UserRepository {
  findById(id: string): Promise<User>;
}

// infrastructure/MySQLUserRepository.ts (implementation)
class MySQLUserRepository implements UserRepository {
  findById(id: string): Promise<User> { /* ... */ }
}
```

### Review Checklist

**Layer boundary checks:**
- [ ] Does the Domain layer have external dependencies (database, HTTP, filesystem)?
- [ ] Does the Application layer directly operate on the database or call external APIs?
- [ ] Does the Controller contain business logic?
- [ ] Are there cross-layer calls (UI calling Repository directly)?

**Separation of concerns checks:**
- [ ] Is business logic separated from presentation logic?
- [ ] Is data access encapsulated in a dedicated layer?
- [ ] Is configuration and environment-related code centrally managed?

### Review Comments

```markdown
🔴 [blocking] "Domain entity directly imports a database connection; violates the dependency rule"
🟡 [important] "Controller contains business calculation logic; move it to the Service layer"
💡 [suggestion] "Consider dependency injection to decouple these components"
```

---

## Design Pattern Usage Assessment

### When to Use Design Patterns

| Pattern | Suitable Scenarios | Unsuitable Scenarios |
|------|----------|------------|
| **Factory** | Need to create different object types decided at runtime | Only one type, or the type never changes |
| **Strategy** | Algorithms must switch at runtime; multiple interchangeable behaviors | Only one algorithm, or it will not change |
| **Observer** | One-to-many dependency; state changes must notify many objects | A simple direct call is enough |
| **Singleton** | Truly needs a globally unique instance, e.g. config management | An object that can be passed via dependency injection |
| **Decorator** | Need to add responsibilities dynamically; avoid inheritance explosion | Responsibilities are fixed; no dynamic composition needed |

### Over-Design Warning Signs

```
⚠️ Patternitis recognition signals:

1. A simple if/else replaced by Strategy + Factory + Registry
2. An interface with only one implementation
3. Abstraction layers added for "we might need it later"
4. Line count balloons due to pattern application
5. Newcomers take a long time to understand the structure
```

### Review Principles

```markdown
✅ Correct pattern use:
- Solves a real extensibility problem
- Code is easier to understand and test
- Adding new features becomes simpler

❌ Overusing patterns:
- Using a pattern for its own sake
- Adds unnecessary complexity
- Violates YAGNI
```

### Review Questions

- "What concrete problem does this pattern solve?"
- "If this pattern were not used, what would go wrong?"
- "Does the value of this abstraction outweigh its complexity?"

---

## Extensibility Assessment

### Extensibility Checklist

**Feature extensibility:**
- [ ] Does adding a new feature require modifying core code?
- [ ] Are extension points provided (hooks, plugins, events)?
- [ ] Is configuration externalized (config files, environment variables)?

**Data extensibility:**
- [ ] Does the data model support adding new fields?
- [ ] Have growth-in-data-volume scenarios been considered?
- [ ] Do queries have appropriate indexes?

**Load extensibility:**
- [ ] Can the system scale horizontally (add more instances)?
- [ ] Are there state dependencies (session, local cache)?
- [ ] Do database connections use a connection pool?

### Extension-Point Design Checks

```typescript
// ✅ good extension design: use events/hooks
class OrderService {
  private hooks: OrderHooks;

  async createOrder(order: Order) {
    await this.hooks.beforeCreate?.(order);
    const result = await this.save(order);
    await this.hooks.afterCreate?.(result);
    return result;
  }
}

// ❌ poor extension design: hardcode all behavior
class OrderService {
  async createOrder(order: Order) {
    await this.sendEmail(order);        // hardcoded
    await this.updateInventory(order);  // hardcoded
    await this.notifyWarehouse(order);  // hardcoded
    return await this.save(order);
  }
}
```

### Review Comments

```markdown
💡 [suggestion] "If we later need to support a new payment method, is this design easy to extend?"
🟡 [important] "This logic is hardcoded; consider configuration or the Strategy pattern?"
📚 [learning] "Event-driven architecture can make this feature easier to extend"
```

---

## Code Structure Best Practices

### Directory Organization

**Organize by feature/domain (recommended):**
```
src/
├── user/
│   ├── User.ts           (entity)
│   ├── UserService.ts    (service)
│   ├── UserRepository.ts (data access)
│   └── UserController.ts (API)
├── order/
│   ├── Order.ts
│   ├── OrderService.ts
│   └── ...
└── shared/
    ├── utils/
    └── types/
```

**Organize by technical layer (not recommended):**
```
src/
├── controllers/     ← different domains mixed together
│   ├── UserController.ts
│   └── OrderController.ts
├── services/
├── repositories/
└── models/
```

### Naming Convention Checks

| Type | Convention | Example |
|------|------|------|
| Class names | PascalCase, nouns | `UserService`, `OrderRepository` |
| Method names | camelCase, verbs | `createUser`, `findOrderById` |
| Interface names | I prefix or none | `IUserService` or `UserService` |
| Constants | UPPER_SNAKE_CASE | `MAX_RETRY_COUNT` |
| Private fields | underscore prefix or none | `_cache` or `#cache` |

### File Size Guidelines

```yaml
Suggested limits:
  Single file: < 300 lines
  Single function: < 50 lines
  Single class: < 200 lines
  Function parameters: < 4
  Nesting depth: < 4 levels

When limits are exceeded:
  - Consider splitting into smaller units
  - Prefer composition over inheritance
  - Extract helper functions or classes
```

### Review Comments

```markdown
🟢 [nit] "This 500-line file could be split by responsibility"
🟡 [important] "Prefer organizing directories by feature domain rather than technical layer"
💡 [suggestion] "Function name `process` is unclear; consider `calculateOrderTotal`?"
```

---

## Quick Reference Checklist

### 5-Minute Architecture Review

```markdown
□ Are dependency directions correct? (outer depends on inner)
□ Are there circular dependencies?
□ Is core business logic decoupled from frameworks/UI/databases?
□ Are SOLID principles followed?
□ Are there obvious anti-patterns?
```

### Red-Flag Signals (Must Address)

```markdown
🔴 God Object — a single class exceeds 1000 lines
🔴 Circular dependency — A → B → C → A
🔴 Domain layer contains framework dependencies
🔴 Hardcoded configuration and secrets
🔴 External service calls without interfaces
```

### Yellow-Flag Signals (Should Address)

```markdown
🟡 Class coupling (CBO) > 10
🟡 Method parameters exceed 5
🟡 Nesting depth exceeds 4 levels
🟡 Duplicated code blocks > 10 lines
🟡 Interface with only one implementation
```

---

## Recommended Tools

| Tool | Purpose | Language Support |
|------|------|----------|
| **SonarQube** | Code quality, coupling analysis | Multi-language |
| **NDepend** | Dependency analysis, architecture rules | .NET |
| **JDepend** | Package dependency analysis | Java |
| **Madge** | Module dependency graphs | JavaScript/TypeScript |
| **ESLint** | Code standards, complexity checks | JavaScript/TypeScript |
| **CodeScene** | Technical debt, hotspot analysis | Multi-language |

---

## References

- [Clean Architecture - Uncle Bob](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [SOLID Principles in Code Review - JetBrains](https://blog.jetbrains.com/upsource/2015/08/31/what-to-look-for-in-a-code-review-solid-principles-2/)
- [Software Architecture Anti-Patterns](https://medium.com/@christophnissle/anti-patterns-in-software-architecture-3c8970c9c4f5)
- [Coupling and Cohesion in System Design](https://www.geeksforgeeks.org/system-design/coupling-and-cohesion-in-system-design/)
- [Design Patterns - Refactoring Guru](https://refactoring.guru/design-patterns)
