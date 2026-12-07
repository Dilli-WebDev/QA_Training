# QA Training — Java Learning Repository

This repository is a personal learning space for Java, built as part of QA training.
It documents my step-by-step journey from **Java basics to intermediate** concepts, with
small programs and exercises added as I progress.

> Goal: build a solid Java foundation that can later be applied to test automation
> (Selenium, RestAssured, TestNG/JUnit, etc.).

---

## Purpose

- Learn Java fundamentals through hands-on practice
- Keep every topic small, focused, and runnable
- Build good habits: clean code, naming conventions, and version control
- Create a reference I can revisit anytime

---

## Current Progress

| File | Topic | Status |
| --- | --- | --- |
| `helloWorld.java` | First program, `main` method, `System.out.println` | ✅ Done |

---

## How to Run

Requires **JDK 21 or newer** (the existing `helloWorld.java` uses the modern
`static void main()` style without `String[] args`).

```bash
# Compile
javac helloWorld.java

# Run
java helloWorld
```

Or simply run the file directly:

```bash
java helloWorld.java
```

---

## Java Roadmap: Basics ➜ Intermediate

Work through the phases in order. Each phase builds on the previous one.

### Phase 1 — Getting Started
- [ ] JDK installation and setup
- [ ] How Java works: source ➜ bytecode ➜ JVM
- [ ] Writing your first program (`helloWorld.java`)
- [ ] Compiling and running with `javac` / `java`
- [ ] Comments, code structure, and naming conventions

### Phase 2 — Java Basics
- [ ] Variables and data types (`int`, `double`, `char`, `boolean`, etc.)
- [ ] Type casting (implicit and explicit)
- [ ] Operators (arithmetic, relational, logical, assignment)
- [ ] Strings and common `String` methods
- [ ] `StringBuilder` vs `String`
- [ ] User input with `Scanner`

### Phase 3 — Control Flow
- [ ] `if`, `else if`, `else`
- [ ] `switch` (classic and arrow syntax)
- [ ] `for` loop
- [ ] `while` and `do-while` loops
- [ ] `break` and `continue`
- [ ] Nested loops and pattern printing

### Phase 4 — Methods
- [ ] Defining and calling methods
- [ ] Parameters and return values
- [ ] Method overloading
- [ ] Variable scope
- [ ] Recursion (basics)

### Phase 5 — Arrays
- [ ] Declaring and initializing arrays
- [ ] Iterating arrays
- [ ] Multi-dimensional arrays
- [ ] Common array operations (search, sum, reverse, sort)
- [ ] `Arrays` utility class

### Phase 6 — Object-Oriented Programming (OOP)
- [ ] Classes and objects
- [ ] Fields, methods, and constructors
- [ ] `this` keyword
- [ ] Access modifiers (`private`, `public`, `protected`, default)
- [ ] Encapsulation with getters/setters
- [ ] Inheritance
- [ ] Method overriding
- [ ] Polymorphism (compile-time vs runtime)
- [ ] Abstraction: abstract classes
- [ ] Interfaces
- [ ] `static` vs instance members
- [ ] `final` keyword
- [ ] `Object` class methods (`toString`, `equals`, `hashCode`)

### Phase 7 — Core Java Essentials
- [ ] Packages and imports
- [ ] Enums
- [ ] Exception handling (`try`, `catch`, `finally`, `throw`, `throws`)
- [ ] Custom exceptions
- [ ] Wrapper classes and autoboxing
- [ ] `var` and type inference
- [ ] The `java.lang` and `java.util` packages

### Phase 8 — Collections Framework
- [ ] `List` (`ArrayList`, `LinkedList`)
- [ ] `Set` (`HashSet`, `LinkedHashSet`, `TreeSet`)
- [ ] `Map` (`HashMap`, `LinkedHashMap`, `TreeMap`)
- [ ] `Queue` and `Deque`
- [ ] Iterating collections (`for-each`, `Iterator`, `forEach`)
- [ ] Sorting with `Comparable` and `Comparator`
- [ ] Choosing the right collection

### Phase 9 — Modern Java Features
- [ ] Generics (basics)
- [ ] Lambdas and functional interfaces
- [ ] Streams API (filter, map, reduce, collect)
- [ ] Optional
- [ ] Records
- [ ] Text blocks
- [ ] Enhanced `switch`
- [ ] Date and time API (`LocalDate`, `LocalDateTime`, `Duration`)

### Phase 10 — Intermediate Projects & Practice
- [ ] File I/O (`Files`, `BufferedReader`, `BufferedWriter`)
- [ ] Reading and writing CSV / properties files
- [ ] Regular expressions
- [ ] Working with JSON (e.g., Jackson / Gson)
- [ ] JUnit 5 basics (writing and running unit tests)
- [ ] Maven or Gradle project setup
- [ ] Debugging in IntelliJ IDEA
- [ ] Mini projects:
  - [ ] Student management console app
  - [ ] To-do list app
  - [ ] Bank account simulation
  - [ ] Text file parser / report generator

---

## Suggested Repository Structure

As the roadmap progresses, organize code by topic:

```text
QA_Training/
├── README.md
├── helloWorld.java
├── basics/
├── controlflow/
├── methods/
├── arrays/
├── oop/
├── collections/
├── exceptions/
├── modern-java/
└── projects/
```

---

## Learning Tips

- Type the code yourself — don't just copy and paste.
- Break programs into small experiments; change one thing at a time.
- Commit after every completed topic with a clear message.
- Read compiler errors carefully — they usually tell you exactly what's wrong.
- Revisit older topics after learning new ones; connections become clearer.

---

## Resources

- [Java Documentation](https://docs.oracle.com/en/java/)
- [Java Tutorials (Oracle)](https://docs.oracle.com/javase/tutorial/)
- [Dev.java](https://dev.java/learn/)
- [Baeldung Java Guides](https://www.baeldung.com/java-tutorial)

---

## License

This repository is for personal learning purposes only.
