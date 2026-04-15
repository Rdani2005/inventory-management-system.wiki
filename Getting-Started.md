# Getting Started

## Prerequisites

| Requirement | Minimum version |
|-------------|----------------|
| JDK | 17 |
| Maven | 3.6 |

No additional tools or databases are required. The application has zero third-party dependencies.

---

## Clone the repository

```bash
git clone <repository-url>
cd InventoryManagementProject
```

---

## Build and run

### With Maven (recommended)

```bash
# Compile only
mvn clean compile

# Compile and run in one step
mvn clean compile exec:java \
  -Dexec.mainClass="edu.inventory.administrator.application.MainApplication"
```

### With javac / java

```bash
# Compile all sources
javac -d out $(find src/main/java -name "*.java")

# Run
java -cp out edu.inventory.administrator.application.MainApplication
```

---

## Build output

| Tool | Output directory |
|------|-----------------|
| Maven | `target/classes/` |
| javac | `out/` |

There is no JAR packaging step — the project is run directly from compiled `.class` files.

---

## Application window

On startup a **1280 × 760** Swing window opens with three tabs:

| Tab | Purpose |
|-----|---------|
| **Products** | Register, edit, and delete products |
| **Movements** | Record stock movements and undo the last one |
| **Dispatch Queue** | View and process the pending dispatch FIFO queue |

---

## Project structure overview

```
src/main/java/edu/inventory/administrator/
├── application/        Entry point (MainApplication)
├── datastructures/     Custom LinkedList, Stack, Queue, Node
├── domain/             Shared base types and exceptions
├── products/           Product aggregate, repository, service
├── movements/          Movement aggregate, repository, inventory service
├── services/           CompositionRoot (DI wiring)
├── ui/                 Swing frames and panels
└── utilities/          Legacy console helper (unused in GUI)
```

See [Architecture](Architecture) for a full breakdown.
