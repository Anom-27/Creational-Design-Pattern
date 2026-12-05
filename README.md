# Creational Design Patterns: A Study Guide

> A structured analysis of the five Creational Design Patterns from the *Gang of Four (GoF)* catalogue: what they are, how they work, and when to use them. Includes Java examples.

**Course Context:** Software Engineering / Object-Oriented Design (3rd Year, B.Sc.)
**Language used for examples:** Java 17+
**References:** see [Section 9](#9-references)

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Overview of the Five Patterns](#2-overview-of-the-five-patterns)
3. [Singleton](#3-singleton)
4. [Factory Method](#4-factory-method)
5. [Abstract Factory](#5-abstract-factory)
6. [Builder](#6-builder)
7. [Prototype](#7-prototype)
8. [Comparison and Selection Guide](#8-comparison-and-selection-guide)
9. [References](#9-references)

---

## 1. Introduction

### 1.1 What is a Design Pattern?

A **design pattern** is a reusable, well-documented solution to a commonly occurring problem in software design. It is not finished code that can be copied directly. It is a *template* describing how to structure classes and objects to solve a problem in a given context.

Design patterns were popularised by the book *Design Patterns: Elements of Reusable Object-Oriented Software* (Gamma, Helm, Johnson, Vlissides, 1994), known as the **Gang of Four (GoF)** book. It describes **23 patterns** in three categories:

| Category | Concern | Count |
|---|---|---|
| **Creational** | How objects are *created* | 5 |
| **Structural** | How objects/classes are *composed* | 7 |
| **Behavioral** | How objects *communicate* and share responsibility | 11 |

### 1.2 What are Creational Patterns?

Creational patterns **abstract the object-creation process**. Instead of instantiating objects directly with `new` all over the codebase, they give flexible and controlled ways to create objects. This makes a system **independent of how its objects are created, composed, and represented**.

### 1.3 Why do we need them?

Direct instantiation creates problems:

- **Tight coupling:** client code depends on concrete classes (`new MySQLConnection()`).
- **Rigidity:** changing the class being created means editing many places.
- **Complex construction:** objects with many parameters or setup steps become hard to create and read.
- **Uncontrolled instances:** sometimes only one instance should exist.

Creational patterns address these issues and support two core OOP principles:

- **Open/Closed Principle:** open for extension, closed for modification.
- **Dependency Inversion Principle:** depend on abstractions, not concrete classes.

---

## 2. Overview of the Five Patterns

| # | Pattern | One-line Intent |
|---|---|---|
| 1 | **Singleton** | Ensure a class has only **one instance** and provide a global access point to it. |
| 2 | **Factory Method** | Define an interface for creating an object, but let **subclasses decide** which class to instantiate. |
| 3 | **Abstract Factory** | Create **families of related objects** without specifying their concrete classes. |
| 4 | **Builder** | **Construct a complex object step by step**, separating construction from representation. |
| 5 | **Prototype** | Create new objects by **copying (cloning) an existing object**. |

---

## 3. Singleton

### 3.1 Intent
Guarantee that a class has **exactly one instance** and provide a **global point of access** to it.

### 3.2 Problem
Some resources should exist only once in an application, for example a configuration manager, logger, thread pool, or database connection pool. Creating multiple instances can cause inconsistent state, wasted resources, or conflicts.

### 3.3 Solution / How It Works
1. Make the **constructor `private`**, so no outside class can call `new`.
2. Hold the single instance in a **`private static` field**.
3. Expose a **`public static getInstance()`** method that creates the instance on the first call and returns the same one afterwards.

```mermaid
classDiagram
    class Singleton {
        -static Singleton instance
        -Singleton()
        +static getInstance() Singleton
        +businessMethod()
    }
    Client ..> Singleton : getInstance()
```

### 3.4 Java Example (Thread-safe, Bill Pugh / Holder idiom)

```java
public class AppConfig {

    private AppConfig() {                 // 1. private constructor
        System.out.println("AppConfig created");
    }

    // 2. Holder class is loaded only when getInstance() is first called
    private static class Holder {
        private static final AppConfig INSTANCE = new AppConfig();
    }

    // 3. Global access point
    public static AppConfig getInstance() {
        return Holder.INSTANCE;
    }
}

// Usage
AppConfig a = AppConfig.getInstance();
AppConfig b = AppConfig.getInstance();
System.out.println(a == b);   // true: same object
```

**Other common implementations:**

| Approach | Thread-safe? | Lazy? | Note |
|---|---|---|---|
| Eager initialization | Yes | No | Simple, but instance is created even if unused |
| `synchronized getInstance()` | Yes | Yes | Safe but slower due to locking |
| Double-checked locking (`volatile`) | Yes | Yes | Correct only with `volatile` |
| Holder idiom (above) | Yes | Yes | Recommended, no explicit locking |
| `enum` Singleton | Yes | No | Joshua Bloch's recommendation; also safe against serialization and reflection |

### 3.5 Pros and Cons

| Pros | Cons |
|---|---|
| Controlled access to the sole instance | Acts like a **global variable** (hidden dependencies) |
| Saves memory and resources | Makes **unit testing harder** (hard to mock) |
| Lazy initialization possible | Violates **Single Responsibility Principle** (manages its own lifecycle plus business logic) |
| | Needs care in multi-threaded code |

### 3.6 When to Use
- Exactly one instance is truly required (logger, configuration, cache, device driver).
- Stricter control than a plain global variable is needed.

### 3.7 Real-world Examples
- `java.lang.Runtime.getRuntime()`
- Logging frameworks, application configuration, connection pools
- Spring beans (default scope is *singleton*, though managed by the container)

> **Note:** Singleton is often called an *anti-pattern* when overused. Prefer **Dependency Injection** where possible.

---

## 4. Factory Method

### 4.1 Intent
Define an **interface for creating an object**, but let **subclasses decide which class to instantiate**. Factory Method lets a class defer instantiation to subclasses.

### 4.2 Problem
Suppose a notification app initially supports only Email. The code is full of `new EmailNotification()`. When SMS and Push are added, `if/else` or `switch` blocks spread everywhere, so every new type means modifying existing code.

### 4.3 Solution / How It Works
1. Declare a **Product interface** common to all objects.
2. Create **Concrete Products** implementing it.
3. Declare a **Creator** (abstract class) with an abstract **factory method** returning the Product.
4. Each **Concrete Creator** overrides the factory method to return a specific Concrete Product.
5. The Creator's other logic works only with the Product interface, so it never knows the concrete class.

```mermaid
classDiagram
    class Notification {
        <<interface>>
        +send(message)
    }
    class EmailNotification
    class SMSNotification
    class NotificationService {
        <<abstract>>
        +createNotification() Notification
        +notifyUser(message)
    }
    class EmailService
    class SMSService

    Notification <|.. EmailNotification
    Notification <|.. SMSNotification
    NotificationService <|-- EmailService
    NotificationService <|-- SMSService
    NotificationService ..> Notification : creates
```

### 4.4 Java Example

```java
// Product
interface Notification {
    void send(String message);
}

// Concrete Products
class EmailNotification implements Notification {
    public void send(String message) { System.out.println("Email: " + message); }
}
class SMSNotification implements Notification {
    public void send(String message) { System.out.println("SMS: " + message); }
}

// Creator
abstract class NotificationService {
    protected abstract Notification createNotification();   // FACTORY METHOD

    public void notifyUser(String message) {
        Notification n = createNotification();               // uses product via interface
        n.send(message);
    }
}

// Concrete Creators
class EmailService extends NotificationService {
    protected Notification createNotification() { return new EmailNotification(); }
}
class SMSService extends NotificationService {
    protected Notification createNotification() { return new SMSNotification(); }
}

// Usage
NotificationService service = new SMSService();
service.notifyUser("Your OTP is 4821");   // SMS: Your OTP is 4821
```

> **Simple Factory vs Factory Method:** a *Simple Factory* is just a static method with a `switch`. It is **not** a GoF pattern. *Factory Method* relies on **inheritance and polymorphism**.

### 4.5 Pros and Cons

| Pros | Cons |
|---|---|
| Loose coupling between creator and products | Needs a **new subclass** for every new product, so more classes |
| Follows **Open/Closed Principle** | Can make the hierarchy more complex |
| Follows **Single Responsibility Principle** (creation code in one place) | |

### 4.6 When to Use
- The exact types and dependencies of objects are not known in advance.
- You want to let users or subclasses **extend** the internal components of a library or framework.
- You want to reuse existing objects (pooling) instead of always rebuilding them.

### 4.7 Real-world Examples
- `java.util.Calendar.getInstance()`, `NumberFormat.getInstance()`
- `javax.xml.parsers.DocumentBuilderFactory`
- Frameworks calling a hook such as `createView()` or `onCreateDialog()` (e.g., Android)

---

## 5. Abstract Factory

### 5.1 Intent
Provide an interface for creating **families of related or dependent objects** without specifying their concrete classes.

### 5.2 Problem
A cross-platform UI toolkit needs `Button`, `Checkbox`, etc. for **Windows** and **macOS**. Mixing a Windows button with a Mac checkbox would look inconsistent. We need to guarantee that products from the **same family** are used together.

### 5.3 Solution / How It Works
1. Declare an interface for each **Abstract Product** (`Button`, `Checkbox`).
2. Implement each in **Concrete Products** per family (`WinButton`, `MacButton`).
3. Declare an **Abstract Factory** interface with a creation method for each product type.
4. Implement one **Concrete Factory** per family (`WinFactory`, `MacFactory`).
5. The client works **only with the abstract factory and abstract products**; it picks a factory once (e.g., based on the OS).

> **Key idea:** Abstract Factory is a "factory of factories": a set of Factory Methods grouped together.

```mermaid
classDiagram
    class GUIFactory {
        <<interface>>
        +createButton() Button
        +createCheckbox() Checkbox
    }
    class WinFactory
    class MacFactory
    class Button { <<interface>> +paint() }
    class Checkbox { <<interface>> +paint() }
    class WinButton
    class MacButton
    class WinCheckbox
    class MacCheckbox

    GUIFactory <|.. WinFactory
    GUIFactory <|.. MacFactory
    Button <|.. WinButton
    Button <|.. MacButton
    Checkbox <|.. WinCheckbox
    Checkbox <|.. MacCheckbox
    WinFactory ..> WinButton
    WinFactory ..> WinCheckbox
    MacFactory ..> MacButton
    MacFactory ..> MacCheckbox
```

### 5.4 Java Example

```java
// Abstract Products
interface Button   { void paint(); }
interface Checkbox { void paint(); }

// Concrete Products: Windows family
class WinButton   implements Button   { public void paint() { System.out.println("Windows Button"); } }
class WinCheckbox implements Checkbox { public void paint() { System.out.println("Windows Checkbox"); } }

// Concrete Products: Mac family
class MacButton   implements Button   { public void paint() { System.out.println("Mac Button"); } }
class MacCheckbox implements Checkbox { public void paint() { System.out.println("Mac Checkbox"); } }

// Abstract Factory
interface GUIFactory {
    Button createButton();
    Checkbox createCheckbox();
}

// Concrete Factories
class WinFactory implements GUIFactory {
    public Button createButton()     { return new WinButton(); }
    public Checkbox createCheckbox() { return new WinCheckbox(); }
}
class MacFactory implements GUIFactory {
    public Button createButton()     { return new MacButton(); }
    public Checkbox createCheckbox() { return new MacCheckbox(); }
}

// Client: depends only on abstractions
class Application {
    private final Button button;
    private final Checkbox checkbox;

    Application(GUIFactory factory) {
        button = factory.createButton();
        checkbox = factory.createCheckbox();
    }
    void render() { button.paint(); checkbox.paint(); }
}

// Usage
String os = System.getProperty("os.name").toLowerCase();
GUIFactory factory = os.contains("mac") ? new MacFactory() : new WinFactory();
new Application(factory).render();
```

### 5.5 Pros and Cons

| Pros | Cons |
|---|---|
| Guarantees **compatibility** among products of a family | Many new interfaces and classes, so more complexity |
| Isolates concrete classes from the client | **Adding a new product type** (e.g., `Slider`) requires changing all factories |
| Easy to **swap whole families** | |
| Follows Open/Closed and Single Responsibility | |

### 5.6 When to Use
- The system must work with **multiple families of related products**.
- Products from one family must be **used together**.
- You want to expose a library of products revealing only their interfaces.

### 5.7 Real-world Examples
- Cross-platform UI toolkits (Swing Look-and-Feel, JavaFX)
- Database access layers (`Connection`, `Statement`, `ResultSet` for MySQL vs PostgreSQL)
- `javax.xml.transform.TransformerFactory`

---

## 6. Builder

### 6.1 Intent
**Separate the construction of a complex object from its representation**, so that the same construction process can create different representations.

### 6.2 Problem
Consider a class with many optional parameters. The *telescoping constructor* anti-pattern appears:

```java
new User("Rahim", "Khan", 22, null, null, "Dhaka", true, false, null);  // unreadable!
```

It is hard to read, easy to mix up argument order, and requires many constructor overloads.

### 6.3 Solution / How It Works
1. Create a separate **Builder** class (often a `static` nested class).
2. The builder offers **step-by-step setter-like methods** that return `this` (*fluent interface* / method chaining).
3. A final `build()` method validates and returns the finished **immutable Product**.
4. *(Optional)* A **Director** class defines common build sequences (e.g., "standard pizza").

```mermaid
classDiagram
    class Director {
        +construct(builder)
    }
    class Builder {
        <<interface>>
        +buildPartA()
        +buildPartB()
        +getResult() Product
    }
    class ConcreteBuilder
    class Product
    Director --> Builder
    Builder <|.. ConcreteBuilder
    ConcreteBuilder ..> Product : builds
```

### 6.4 Java Example (Fluent Builder)

```java
public class User {
    // Required
    private final String firstName;
    private final String lastName;
    // Optional
    private final int age;
    private final String phone;
    private final String address;

    private User(Builder b) {                    // private: only Builder can construct
        this.firstName = b.firstName;
        this.lastName  = b.lastName;
        this.age       = b.age;
        this.phone     = b.phone;
        this.address   = b.address;
    }

    public static class Builder {
        private final String firstName;          // required
        private final String lastName;
        private int age;                         // optional
        private String phone;
        private String address;

        public Builder(String firstName, String lastName) {
            this.firstName = firstName;
            this.lastName  = lastName;
        }
        public Builder age(int age)           { this.age = age;         return this; }
        public Builder phone(String phone)    { this.phone = phone;     return this; }
        public Builder address(String addr)   { this.address = addr;    return this; }

        public User build() {
            if (age < 0) throw new IllegalStateException("Invalid age");
            return new User(this);
        }
    }

    @Override public String toString() {
        return firstName + " " + lastName + ", age=" + age + ", phone=" + phone + ", address=" + address;
    }
}

// Usage: readable and flexible
User user = new User.Builder("Rahim", "Khan")
        .age(22)
        .address("Mymensingh")
        .build();
System.out.println(user);
```

### 6.5 Pros and Cons

| Pros | Cons |
|---|---|
| Readable, self-documenting construction | More code (extra Builder class) |
| Avoids telescoping constructors | Builder must be **duplicated** for each product |
| Produces **immutable** objects safely | Slight overhead of creating the builder object |
| Step-by-step, with validation in `build()` | |
| Same process can create different representations | |

### 6.6 When to Use
- A constructor would have **many parameters**, especially optional ones.
- Building the object requires **multiple steps** or complex assembly (e.g., HTML/SQL/Meal/Document).
- You need **immutable** objects with many fields.

### 6.7 Real-world Examples
- `StringBuilder`
- `java.util.stream.Stream.Builder`, `Locale.Builder`
- `HttpRequest.newBuilder()` (Java 11+)
- Lombok's `@Builder`, Retrofit and OkHttp builders

---

## 7. Prototype

### 7.1 Intent
Specify the kinds of objects to create using a **prototypical instance**, and create new objects by **copying (cloning)** this prototype.

### 7.2 Problem
Creating an object may be **expensive** (database queries, network calls, heavy computation), or you may want a copy of an object whose class you don't know (you only hold an interface reference). Rebuilding from scratch is wasteful.

### 7.3 Solution / How It Works
1. Declare a **Prototype interface** with a `clone()`/`copy()` method.
2. Concrete classes implement it and **copy their own fields** (they know their internals, including private ones).
3. The client asks an existing object to **clone itself** without depending on its concrete class.
4. *(Optional)* A **Prototype Registry** stores ready-made prototypes by name.

> **Shallow vs Deep copy:** a *shallow* copy duplicates references to nested objects (shared state), while a *deep* copy duplicates nested objects too. Prototype implementations usually need a **deep copy** to avoid unintended sharing.

```mermaid
classDiagram
    class Prototype {
        <<interface>>
        +copy() Prototype
    }
    class Circle {
        -radius
        -Point center
        +copy() Prototype
    }
    class Rectangle {
        +copy() Prototype
    }
    Prototype <|.. Circle
    Prototype <|.. Rectangle
    Client --> Prototype : clone()
```

### 7.4 Java Example (Copy method with deep copy + Registry)

```java
import java.util.*;

interface Shape {
    Shape copy();
    void draw();
}

class Point {
    int x, y;
    Point(int x, int y) { this.x = x; this.y = y; }
    Point(Point p)      { this(p.x, p.y); }          // copy constructor
}

class Circle implements Shape {
    private int radius;
    private Point center;                             // nested mutable object

    Circle(int radius, Point center) { this.radius = radius; this.center = center; }

    private Circle(Circle source) {                   // deep copy
        this.radius = source.radius;
        this.center = new Point(source.center);
    }

    public Shape copy() { return new Circle(this); }

    void moveTo(int x, int y) { center.x = x; center.y = y; }

    public void draw() {
        System.out.println("Circle r=" + radius + " at (" + center.x + "," + center.y + ")");
    }
}

// Prototype Registry
class ShapeRegistry {
    private final Map<String, Shape> prototypes = new HashMap<>();
    void register(String key, Shape s) { prototypes.put(key, s); }
    Shape create(String key)           { return prototypes.get(key).copy(); }
}

// Usage
ShapeRegistry registry = new ShapeRegistry();
registry.register("default-circle", new Circle(10, new Point(0, 0)));

Circle c1 = (Circle) registry.create("default-circle");
Circle c2 = (Circle) registry.create("default-circle");
c1.moveTo(5, 5);

c1.draw();   // Circle r=10 at (5,5)
c2.draw();   // Circle r=10 at (0,0): unaffected, because of the deep copy
```

> **Java note:** Java provides `Cloneable` and `Object.clone()`, but it is widely considered **flawed** (it bypasses constructors, does a shallow copy by default, and has awkward exception handling). **Copy constructors / copy methods** (as above) are preferred.

### 7.5 Pros and Cons

| Pros | Cons |
|---|---|
| Clone objects **without coupling** to their concrete classes | Cloning objects with **circular references** is tricky |
| Avoids repeated, **expensive initialization** | **Deep copy** must be implemented carefully |
| Alternative to subclassing for presets/configurations | Java's `Cloneable` is problematic |
| Can add/remove prototypes at **runtime** | |

### 7.6 When to Use
- Object creation is **costly** and similar objects are needed repeatedly.
- The system should be independent of how its products are created.
- Classes to instantiate are specified **at runtime**.
- You need many objects that differ only slightly in state.

### 7.7 Real-world Examples
- `Object.clone()` in Java, `copy.deepcopy()` in Python
- JavaScript **prototype-based inheritance** (`Object.create`)
- Game development: spawning many enemies or particles from a template
- Spring's `prototype` bean scope

---

## 8. Comparison and Selection Guide

### 8.1 Side-by-Side Comparison

| Aspect | Singleton | Factory Method | Abstract Factory | Builder | Prototype |
|---|---|---|---|---|---|
| **Goal** | One instance only | Delegate creation to subclasses | Create product **families** | Build complex objects step by step | Create by **cloning** |
| **Focus** | Instance control | A **single** product | **Multiple** related products | Construction **process** | Copying existing state |
| **Mechanism** | Private ctor + static accessor | Inheritance + polymorphism | Composition of factories | Fluent steps + `build()` | `clone()` / copy method |
| **Returns** | Same object every time | New object | New objects (family) | Finished object at the end | Copy of an object |
| **Complexity** | Low | Medium | High | Medium | Medium |
| **Typical use** | Config, logger | Frameworks, plugins | UI toolkits, DB drivers | DTOs, requests, documents | Templates, costly objects |

### 8.2 Quick Decision Flow

```mermaid
flowchart TD
    A[Need to create objects?] --> B{Only ONE instance allowed?}
    B -- Yes --> S[Singleton]
    B -- No --> C{Many parameters / multi-step construction?}
    C -- Yes --> BU[Builder]
    C -- No --> D{Create by copying an existing object?}
    D -- Yes --> P[Prototype]
    D -- No --> E{Families of related products?}
    E -- Yes --> AF[Abstract Factory]
    E -- No --> FM[Factory Method]
```

### 8.3 Relationships Between Patterns

- **Abstract Factory** is often implemented using a set of **Factory Methods** (sometimes using **Prototype** instead).
- **Factories, Builders, and Prototypes** can all be implemented as **Singletons**.
- **Builder** focuses on *how* an object is assembled, while **Abstract Factory** focuses on *which family* of objects is produced and returns them immediately.
- Many designs start with **Factory Method** (simple, subclass-based) and evolve toward Abstract Factory, Prototype, or Builder as flexibility needs grow.

### 8.4 Key Takeaways

1. Creational patterns **decouple** *what* is created from *how/where/when* it is created.
2. They promote programming to **interfaces**, not implementations.
3. Use patterns to solve **real problems**, not for the sake of using them. Over-engineering is also a design flaw.
4. Always weigh the **trade-offs** (extra classes and complexity vs flexibility).

---

## 9. References

1. E. Gamma, R. Helm, R. Johnson, J. Vlissides, *Design Patterns: Elements of Reusable Object-Oriented Software*, Addison-Wesley, 1994.
2. E. Freeman, E. Robson, *Head First Design Patterns*, 2nd ed., O'Reilly, 2020.
3. J. Bloch, *Effective Java*, 3rd ed., Addison-Wesley, 2018 (Items 1, 2, 3 on static factories, builders, and singletons).
4. A. Shvets, *Dive Into Design Patterns*, Refactoring.Guru, 2019, <https://refactoring.guru/design-patterns/creational-patterns>
5. Oracle, *The Java Tutorials* and *Java SE API Documentation*, <https://docs.oracle.com/en/java/>
6. SourceMaking, *Design Patterns*, <https://sourcemaking.com/design_patterns/creational_patterns>

---

## Author

**Name:** *Your Name*
**Student ID:** *Your ID*
**Department:** *Your Department, Your University*
**Date:** December 2026

> *This document is prepared for academic purposes. All code examples are simplified for learning and are written for clarity rather than production use.*
