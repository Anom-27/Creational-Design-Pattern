# Creational Design Patterns: A Study Guide

**Student ID:** IT24061  
**Course Title:** Software Engineering and Project Management  
**Course Code:** ICT3106

**Academic Level:** B.Sc. Engineering, 3rd Year  
**Language used for examples:** Java 17+  
**Code note:** The five main pattern examples are complete, standalone Java programs. Save each using the public class name shown in its code block (for example, `SingletonExample.java`) and run it with Java 17 or later. Short snippets in the problem descriptions are illustrative fragments.  
**References:** See [Section 9](#9-references).

> A structured academic study of the five Creational Design Patterns in the *Gang of Four (GoF)* catalogue. It explains their purposes, problems, internal working mechanisms, Java implementations, advantages, limitations, and appropriate use cases.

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

Creational patterns **abstract or centralise decisions about object creation**. Rather than allowing client code to depend everywhere on concrete classes and their constructors, these patterns provide controlled ways to decide which objects to create and how to construct them. This can make a system more flexible and less dependent on concrete implementations.

**Important:** Creational patterns do not mean that the `new` keyword must never be used. They are useful when direct construction creates a real design problem; for simple objects, an ordinary constructor is often the clearest solution.

### 1.3 Why do we need them?

Direct instantiation creates problems:

- **Tight coupling:** client code depends on concrete classes (`new MySQLConnection()`).
- **Rigidity:** changing the class being created means editing many places.
- **Complex construction:** objects with many parameters or setup steps become hard to create and read.
- **Uncontrolled instances:** sometimes only one instance should exist.

Creational patterns can help a design follow important object-oriented principles, depending on how they are applied:

- **Open/Closed Principle (OCP):** software entities should be open for extension but closed for modification.
- **Dependency Inversion Principle (DIP):** high-level policy should depend on abstractions rather than concrete implementation details.

A pattern does not automatically guarantee these principles. The result depends on the surrounding design and implementation.

---

## 2. Overview of the Five Patterns

| # | Pattern | One-line Intent |
|---|---|---|
| 1 | **Singleton** | Ensure a class has only **one instance** and provide a global access point to it. |
| 2 | **Factory Method** | Define a creation method in a Creator, allowing **subclasses to choose** the concrete product. |
| 3 | **Abstract Factory** | Create **families of related objects** without specifying their concrete classes. |
| 4 | **Builder** | **Construct a complex object step by step**, separating construction from representation. |
| 5 | **Prototype** | Create new objects by **copying (cloning) an existing object**. |

---

## 3. Singleton

### 3.1 Intent
Guarantee that a class has **exactly one instance within the relevant class-loader scope** and provide a **global point of access** to it. In a normal application this is commonly treated as one shared instance; however, separately loaded copies of the same class can have separate Singleton instances because each class loader defines its own class identity.

### 3.2 Problem
Some application services may need one shared instance within a defined scope, such as an application-wide configuration registry or a coordinated logging service. Multiple independent instances could create inconsistent state or duplicated coordination. However, a thread pool or database connection pool is not automatically a Singleton; its lifecycle and scope should be chosen according to the application's architecture.

### 3.3 Solution / How It Works
1. Make the **constructor `private`**, so no outside class can call `new`.
2. Hold the single instance in a **`private static` field**.
3. Expose a **`public static getInstance()`** method that creates the instance on the first call and returns the same one afterwards.

The Singleton guarantee must also account for concurrency, serialization, reflection, and class loading. In the Holder idiom, the Java Virtual Machine synchronizes class initialization, so the nested holder's static instance is initialized safely once. A private constructor and static field are the basic structure, but advanced applications may need additional safeguards.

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
public class SingletonExample {

    private SingletonExample() {
        System.out.println("SingletonExample created");
    }

    // The nested class is initialized only when getInstance() is first called.
    private static class Holder {
        private static final SingletonExample INSTANCE = new SingletonExample();
    }

    public static SingletonExample getInstance() {
        return Holder.INSTANCE;
    }

    public static void main(String[] args) {
        SingletonExample first = SingletonExample.getInstance();
        SingletonExample second = SingletonExample.getInstance();

        System.out.println(first == second); // true: both references point to the same object
    }
}
```

**Other common implementations:**

*For an enum Singleton, the instance is created when the enum class is initialized; it is not created on demand by a `getInstance()` method.*

| Approach | Thread-safe? | Lazy? | Note |
|---|---|---|---|
| Eager initialization | Yes | No | Simple, but instance is created even if unused |
| `synchronized getInstance()` | Yes | Yes | Safe; each access uses synchronization |
| Double-checked locking (`volatile`) | Yes | Yes | Correct only with `volatile` |
| Holder idiom (above) | Yes | Yes | Recommended, no explicit locking |
| `enum` Singleton | Yes | No* | A strong Java option for a simple Singleton; serialization-safe and resistant to reflective instantiation through normal enum rules |

### 3.5 Pros and Cons

| Pros | Cons |
|---|---|
| Controlled access to the sole instance | Acts like a **global variable** (hidden dependencies) |
| Avoids creating duplicate instances when a single shared instance is genuinely required | Can make **unit testing harder** because dependencies are globally accessed |
| Lazy initialization is possible | Can introduce hidden global dependencies and complicate lifecycle management |
| | Needs care in multi-threaded code |

### 3.6 When to Use
- Exactly one instance is truly required (logger, configuration, cache, device driver).
- Stricter control than a plain global variable is needed.

### 3.7 Real-world Examples
- `java.lang.Runtime.getRuntime()` — the Java API documents one `Runtime` instance for each Java application.
- Application configuration or shared registries, when a single instance is an actual requirement.
- **Spring singleton beans:** the default scope is one instance per bean definition per Spring IoC container. This differs from the GoF Singleton, whose instance is associated with a class loader. Spring's singleton scope is container-managed; it does not require a class to implement the Singleton pattern.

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
3. Declare a **Creator** that contains a factory method returning the Product abstraction. The Creator is often an abstract class, but it may also be a concrete class with a default implementation.
4. Each **Concrete Creator** overrides the factory method when it needs to return a particular Concrete Product.
5. The Creator's business logic works with the Product interface, so it does not need to depend directly on the concrete product class.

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
public class FactoryMethodExample {

    // Product
    interface Notification {
        void send(String message);
    }

    // Concrete Products
    static class EmailNotification implements Notification {
        public void send(String message) {
            System.out.println("Email: " + message);
        }
    }

    static class SMSNotification implements Notification {
        public void send(String message) {
            System.out.println("SMS: " + message);
        }
    }

    // Creator
    abstract static class NotificationService {
        protected abstract Notification createNotification(); // Factory Method

        public void notifyUser(String message) {
            Notification notification = createNotification();
            notification.send(message);
        }
    }

    // Concrete Creators
    static class EmailService extends NotificationService {
        protected Notification createNotification() {
            return new EmailNotification();
        }
    }

    static class SMSService extends NotificationService {
        protected Notification createNotification() {
            return new SMSNotification();
        }
    }

    public static void main(String[] args) {
        NotificationService service = new SMSService();
        service.notifyUser("Your OTP is 4821");
        // Output: SMS: Your OTP is 4821
    }
}
```

> **Simple Factory vs Factory Method:** a *Simple Factory* is commonly a method (often static) that chooses a product using a condition such as `switch`; it is a useful idiom, but it is **not one of the 23 GoF patterns**. GoF *Factory Method* relies on an overridable creation method, inheritance, and polymorphism. Also, not every method named `getInstance()` or `newInstance()` is a GoF Factory Method.

### 4.5 Pros and Cons

| Pros | Cons |
|---|---|
| Loose coupling between creator and products | Needs a **new subclass** for every new product, so more classes |
| Can support the **Open/Closed Principle** when new products are added through new Creator subclasses | Can make the hierarchy more complex |
| Keeps creation decisions in the Creator hierarchy, supporting separation of responsibilities | |

### 4.6 When to Use
- A superclass should define a creation workflow while subclasses choose the concrete product.
- A framework or library should allow extension by adding new product types through new Creator subclasses.
- The client should depend on a product abstraction rather than selecting concrete product classes itself.

### 4.7 Real-world Examples
- Frameworks that provide an overridable creation hook, such as a `createProduct()` or `createView()` method, are closer to the classic GoF Factory Method structure.
- Java APIs such as `Calendar.getInstance()` and `NumberFormat.getInstance()` are useful examples of **static factory-style methods**, but they are not necessarily textbook GoF Factory Method implementations: the GoF pattern specifically centres on a Creator's overridable method and polymorphism.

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
    class WindowsFactory
    class MacFactory
    class Button { <<interface>> +paint() }
    class Checkbox { <<interface>> +paint() }
    class WindowsButton
    class MacButton
    class WindowsCheckbox
    class MacCheckbox

    GUIFactory <|.. WindowsFactory
    GUIFactory <|.. MacFactory
    Button <|.. WindowsButton
    Button <|.. MacButton
    Checkbox <|.. WindowsCheckbox
    Checkbox <|.. MacCheckbox
    WindowsFactory ..> WindowsButton
    WindowsFactory ..> WindowsCheckbox
    MacFactory ..> MacButton
    MacFactory ..> MacCheckbox
```

### 5.4 Java Example

```java
public class AbstractFactoryExample {

    // Abstract Products
    interface Button {
        void paint();
    }

    interface Checkbox {
        void paint();
    }

    // Concrete Products: Windows family
    static class WindowsButton implements Button {
        public void paint() {
            System.out.println("Windows Button");
        }
    }

    static class WindowsCheckbox implements Checkbox {
        public void paint() {
            System.out.println("Windows Checkbox");
        }
    }

    // Concrete Products: macOS family
    static class MacButton implements Button {
        public void paint() {
            System.out.println("macOS Button");
        }
    }

    static class MacCheckbox implements Checkbox {
        public void paint() {
            System.out.println("macOS Checkbox");
        }
    }

    // Abstract Factory
    interface GUIFactory {
        Button createButton();
        Checkbox createCheckbox();
    }

    // Concrete Factories
    static class WindowsFactory implements GUIFactory {
        public Button createButton() {
            return new WindowsButton();
        }

        public Checkbox createCheckbox() {
            return new WindowsCheckbox();
        }
    }

    static class MacFactory implements GUIFactory {
        public Button createButton() {
            return new MacButton();
        }

        public Checkbox createCheckbox() {
            return new MacCheckbox();
        }
    }

    // Client: depends only on abstractions
    static class Application {
        private final Button button;
        private final Checkbox checkbox;

        Application(GUIFactory factory) {
            button = factory.createButton();
            checkbox = factory.createCheckbox();
        }

        void render() {
            button.paint();
            checkbox.paint();
        }
    }

    public static void main(String[] args) {
        String os = System.getProperty("os.name").toLowerCase(java.util.Locale.ROOT);
        GUIFactory factory = os.contains("mac")
                ? new MacFactory()
                : new WindowsFactory();

        new Application(factory).render();
    }
}
```

### 5.5 Pros and Cons

| Pros | Cons |
|---|---|
| Guarantees **compatibility** among products of a family | Many new interfaces and classes, so more complexity |
| Isolates concrete classes from the client | **Adding a new product type** (e.g., `Slider`) requires changing all factories |
| Easy to **swap whole families** | |
| Can support Open/Closed and Single Responsibility when the product families and extension points are designed appropriately | |

### 5.6 When to Use
- The system must work with **multiple families of related products**.
- Products from one family must be **used together**.
- You want to expose a library of products revealing only their interfaces.

### 5.7 Real-world Examples
- Cross-platform UI toolkits (Swing Look-and-Feel, JavaFX)
- Database access layers can use this idea to select compatible groups of database-specific components; the exact JDBC APIs are not, by themselves, a canonical GoF Abstract Factory example.
- Java's `TransformerFactory` is a factory-style API that creates XML transformation components; treat it as a related API example rather than assuming every static factory class is a complete GoF Abstract Factory implementation.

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
2. The builder offers **step-by-step configuration methods** that return `this` (*fluent interface* / method chaining) in a common modern implementation.
3. A final `build()` method can validate the accumulated values and return the completed Product. When the Product uses final fields and does not expose mutable internal state, it can be made immutable.
4. *(Optional in the classic GoF structure)* A **Director** defines a reusable construction sequence (for example, a standard meal). Modern fluent builders often let the client call builder methods directly without a separate Director.

> **Classic vs modern form:** the classic GoF Builder separates a Director, Builder interface, Concrete Builders, and Product. Many Java APIs use a simpler fluent-builder variation in which the client configures one builder object and calls `build()`.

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
public class BuilderExample {

    public static final class User {
        // Required fields
        private final String firstName;
        private final String lastName;

        // Optional fields
        private final int age;
        private final String phone;
        private final String address;

        private User(Builder builder) {
            this.firstName = builder.firstName;
            this.lastName = builder.lastName;
            this.age = builder.age;
            this.phone = builder.phone;
            this.address = builder.address;
        }

        public static final class Builder {
            private final String firstName;
            private final String lastName;
            private int age;
            private String phone;
            private String address;

            public Builder(String firstName, String lastName) {
                this.firstName = java.util.Objects.requireNonNull(firstName, "firstName");
                this.lastName = java.util.Objects.requireNonNull(lastName, "lastName");
            }

            public Builder age(int age) {
                this.age = age;
                return this;
            }

            public Builder phone(String phone) {
                this.phone = phone;
                return this;
            }

            public Builder address(String address) {
                this.address = address;
                return this;
            }

            public User build() {
                if (age < 0) {
                    throw new IllegalArgumentException("Age cannot be negative");
                }
                return new User(this);
            }
        }

        @Override
        public String toString() {
            return firstName + " " + lastName
                    + ", age=" + age
                    + ", phone=" + phone
                    + ", address=" + address;
        }
    }

    public static void main(String[] args) {
        User user = new User.Builder("Rahim", "Khan")
                .age(22)
                .address("Mymensingh")
                .build();

        System.out.println(user);
    }
}
```

### 6.5 Pros and Cons

| Pros | Cons |
|---|---|
| Readable, self-documenting construction | More code (extra Builder class) |
| Avoids telescoping constructors | A builder is often product-specific, adding another type to maintain |
| Can create **immutable** objects when the Product is designed accordingly | Slight overhead from creating a separate builder object |
| Supports step-by-step configuration and validation in `build()` | |
| In the classic GoF form, a Director and interchangeable builders can produce different representations | |

### 6.6 When to Use
- A constructor would have **many parameters**, especially optional ones.
- Building the object requires **multiple steps** or complex assembly (e.g., HTML/SQL/Meal/Document).
- You need **immutable** objects with many fields.

### 6.7 Real-world Examples
- `java.net.http.HttpRequest.newBuilder()` (Java 11+) provides a clear modern builder-style API: configure the request and call `build()` to obtain an immutable `HttpRequest`.
- `java.util.Locale.Builder` and `java.util.stream.Stream.Builder`.
- Lombok's `@Builder`, and builder APIs in libraries such as Retrofit and OkHttp.

> **Clarification:** `StringBuilder` is primarily a mutable character-sequence accumulator. Despite its name, it is not a representative implementation of the GoF Builder pattern, which separates the construction of a more complex product from its representation.

---

## 7. Prototype

### 7.1 Intent
Specify the kinds of objects to create using a **prototypical instance**, and create new objects by **copying (cloning)** this prototype.

### 7.2 Problem
Creating and configuring an object may be **expensive** (for example, parsing a large template, loading complex configuration, or performing heavy computation), or you may want a copy of an object whose concrete class is hidden behind an interface. Rebuilding an equivalent object from scratch may be wasteful. Copying live external resources such as open sockets or database connections requires special care and is not automatically safe.

### 7.3 Solution / How It Works
1. Declare a **Prototype interface** with a `clone()`/`copy()` method.
2. Concrete classes implement it and **copy their own fields** (they know their internals, including private ones).
3. The client asks an existing object to **copy itself** through the Prototype abstraction, without depending on its concrete class.
4. *(Optional)* A **Prototype Registry** stores ready-made prototypes by name.

> **Shallow vs Deep copy:** a *shallow* copy copies references to nested objects, so those objects may remain shared. A *deep* copy also copies the nested objects that need independent state. Choose the copy depth according to the class's requirements: immutable nested objects can often be shared, while mutable nested state may need deep copying.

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
import java.util.HashMap;
import java.util.Map;
import java.util.Objects;

public class PrototypeExample {

    interface Shape {
        Shape copy();
        void draw();
    }

    static class Point {
        int x;
        int y;

        Point(int x, int y) {
            this.x = x;
            this.y = y;
        }

        Point(Point source) {
            this(source.x, source.y);
        }
    }

    static class Circle implements Shape {
        private final int radius;
        private final Point center;

        Circle(int radius, Point center) {
            this.radius = radius;
            this.center = new Point(Objects.requireNonNull(center, "center"));
        }

        private Circle(Circle source) {
            this.radius = source.radius;
            this.center = new Point(source.center); // Deep-copy the mutable Point
        }

        @Override
        public Shape copy() {
            return new Circle(this);
        }

        public void moveTo(int x, int y) {
            center.x = x;
            center.y = y;
        }

        @Override
        public void draw() {
            System.out.println("Circle r=" + radius + " at (" + center.x + "," + center.y + ")");
        }
    }

    // Prototype Registry
    static class ShapeRegistry {
        private final Map<String, Shape> prototypes = new HashMap<>();

        void register(String key, Shape prototype) {
            prototypes.put(Objects.requireNonNull(key, "key"),
                    Objects.requireNonNull(prototype, "prototype"));
        }

        Shape create(String key) {
            Shape prototype = prototypes.get(key);
            if (prototype == null) {
                throw new IllegalArgumentException("Unknown prototype: " + key);
            }
            return prototype.copy();
        }
    }

    public static void main(String[] args) {
        ShapeRegistry registry = new ShapeRegistry();
        registry.register("default-circle", new Circle(10, new Point(0, 0)));

        Circle first = (Circle) registry.create("default-circle");
        Circle second = (Circle) registry.create("default-circle");
        first.moveTo(5, 5);

        first.draw();  // Circle r=10 at (5,5)
        second.draw(); // Circle r=10 at (0,0): the copies are independent
    }
}
```

> **Java note:** `Cloneable` is a marker interface; it does not declare a `clone()` method. The default `Object.clone()` performs a **shallow copy** (field values are copied, but referenced objects are not cloned), and it can throw `CloneNotSupportedException`. A class that needs independent nested mutable state must implement copying carefully. For many Java applications, explicit copy constructors or `copy()` methods are easier to understand and maintain.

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
- Copy constructors or explicit `copy()` methods in Java domain classes are often the clearest way to implement Prototype-style copying.
- Game development: creating configured enemies, particles, or level objects by copying prepared templates.
- A registry of preconfigured objects can act as a catalogue of prototypes from which copies are produced.

> **Related concepts, not direct proof of the GoF pattern:** Java's `Object.clone()` is a low-level copying mechanism; Python's `copy.deepcopy()` is a general copying utility; JavaScript's `Object.create()` supports prototypal inheritance; and Spring's `prototype` bean scope creates a new bean instance each time the container is asked for that bean. These are related to copying or object creation, but they are not automatically implementations of the GoF Prototype pattern.

---

## 8. Comparison and Selection Guide

### 8.1 Side-by-Side Comparison

| Aspect | Singleton | Factory Method | Abstract Factory | Builder | Prototype |
|---|---|---|---|---|---|
| **Goal** | One instance only | Delegate creation to subclasses | Create product **families** | Build complex objects step by step | Create by **cloning** |
| **Focus** | Instance control | A **single** product | **Multiple** related products | Construction **process** | Copying existing state |
| **Mechanism** | Private constructor + controlled accessor | Overridable creation method + polymorphism | Factory interface with multiple product-creation methods | Builder configuration + final `build()` | Prototype's copy/clone operation |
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
    E -- No --> F{Should subclasses choose the product type?}
    F -- Yes --> FM[Factory Method]
    F -- No --> N[Use a constructor or simple factory; a GoF pattern may not be needed]
```

### 8.3 Relationships Between Patterns

- **Abstract Factory** is often implemented using a set of **Factory Methods** (sometimes using **Prototype** instead).
- **Factories, Builders, and Prototype registries** may themselves be shared as Singleton objects, but they do not have to be.
- **Builder** focuses on *how* a complex object is assembled; **Abstract Factory** focuses on creating a compatible *family* of related products.
- Factory Method and Abstract Factory both use factory concepts, but Factory Method typically delegates the creation of one product to a Creator subclass, whereas Abstract Factory exposes methods for creating several related product types.
- A design should evolve toward a more elaborate pattern only when new requirements justify the extra flexibility and complexity.

### 8.4 Key Takeaways

1. Creational patterns **decouple** *what* is created from *how/where/when* it is created.
2. They promote programming to **interfaces**, not implementations.
3. Use patterns to solve **real problems**, not for the sake of using them. Over-engineering is also a design flaw.
4. Always weigh the **trade-offs** (extra classes and complexity vs flexibility).

---

## 9. References

1. E. Gamma, R. Helm, R. Johnson, and J. Vlissides, *Design Patterns: Elements of Reusable Object-Oriented Software*, Addison-Wesley, 1994. (Primary GoF catalogue and pattern definitions.)
2. E. Freeman and E. Robson, *Head First Design Patterns*, 2nd ed., O'Reilly, 2020.
3. J. Bloch, *Effective Java*, 3rd ed., Addison-Wesley, 2018. (See the discussions of static factory methods, constructors/builders, and singleton implementation.)
4. A. Shvets, *Dive Into Design Patterns*, Refactoring.Guru, 2019: <https://refactoring.guru/design-patterns/creational-patterns>.
5. Oracle, *Java SE 17 API Documentation*: [Runtime](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Runtime.html), [HttpRequest](https://docs.oracle.com/en/java/javase/17/docs/api/java.net.http/java/net/http/HttpRequest.html), [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html), [Calendar](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Calendar.html), and [NumberFormat](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/text/NumberFormat.html).
6. Spring Framework Reference Documentation, [Bean Scopes](https://docs.spring.io/spring-framework/reference/core/beans/factory-scopes.html).
7. Oracle, *The Java Tutorials*, [The StringBuilder Class](https://docs.oracle.com/javase/tutorial/java/data/buffers.html).
8. Oracle, *The Java Language Specification, Java SE 21 Edition*, [§12.4.2: Detailed Initialization Procedure](https://docs.oracle.com/javase/specs/jls/se21/html/jls-12.html#jls-12.4.2).

---

## Academic Note

**Preparation date:** December 5, 2026

> *This document is prepared for academic study. The Java examples are illustrative and focus on explaining each pattern's structure and behaviour; production systems may require additional validation, error handling, concurrency controls, and testing.*
