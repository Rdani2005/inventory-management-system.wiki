# Inventory Administrator — Wiki

Welcome to the **Inventory Administrator** project wiki.  
This is a Java 17 desktop application for managing product inventory through a Swing GUI.

---

## Quick navigation

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | Prerequisites, build, and run the app |
| [Architecture](Architecture) | Layered design, dependency graph, DDD overview |
| [Data Structures](Data-Structures) | Custom LinkedList, Stack, and Queue |
| [Domain Layer](Domain-Layer) | Base types, entities, value objects, exceptions |
| [Products Module](Products-Module) | Product aggregate, repository, domain service |
| [Movements Module](Movements-Module) | Movement types, inventory service, undo logic |
| [UI Layer](UI-Layer) | MainFrame, panels, support classes |
| [Business Rules](Business-Rules) | Product lifecycle, movement rules, dispatch queue |
| [Error Handling](Error-Handling) | Exception hierarchy and how errors surface |
| [Roadmap](Roadmap) | Known limitations and suggested improvements |

---

## Project at a glance

- **Language:** Java 17
- **GUI:** Java Swing (no external UI libraries)
- **Persistence:** In-memory (custom LinkedList — no database)
- **Build:** Maven 3.x, zero third-party dependencies
- **Architecture:** Domain-Driven Design + Composition Root DI

## One-liner to run

```bash
mvn clean compile exec:java -Dexec.mainClass="edu.inventory.administrator.application.MainApplication"
```
