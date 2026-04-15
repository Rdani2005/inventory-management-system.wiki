# Architecture

## Overview

The application follows a **Domain-Driven Design (DDD)**-inspired layered architecture with a **Composition Root** for dependency injection. There are no external DI frameworks — all wiring is done manually in `CompositionRoot`.

---

## Layers

```
┌──────────────────────────────────────────────────┐
│                    UI Layer                      │
│   MainFrame → ProductsPanel                      │
│            → MovementsPanel                      │
│            → DispatchQueuePanel                  │
├──────────────────────────────────────────────────┤
│               Application Layer                  │
│   MainApplication  (bootstrap / entry point)     │
│   CompositionRoot  (wires all dependencies)      │
├──────────────────────────────────────────────────┤
│                Domain Layer                      │
│   ProductDomainService                           │
│   InventoryDomainService                         │
│   Product, ProductMovement  (aggregates)         │
│   Value objects, domain exceptions               │
├──────────────────────────────────────────────────┤
│              Infrastructure Layer                │
│   ProductRepositoryImpl   (LinkedList-backed)    │
│   MovementRepositoryImpl  (LinkedList-backed)    │
│   Stack<ProductMovement>  (undo history)         │
│   Queue<ProductMovement>  (dispatch queue)       │
└──────────────────────────────────────────────────┘
```

---

## Dependency graph

```
MainApplication
    └─ CompositionRoot (singleton)
           ├─ ProductRepositoryImpl
           ├─ ProductDomainServiceImpl ──── ProductRepositoryImpl
           ├─ MovementRepositoryImpl
           ├─ InventoryDomainServiceImpl ── MovementRepositoryImpl
           │                             ── ProductRepositoryImpl
           │                             ── Stack<ProductMovement>
           │                             ── Queue<ProductMovement>
           └─ MainFrame
                  ├─ ProductsPanel     ── ProductDomainService
                  ├─ MovementsPanel    ── InventoryDomainService
                  │                    ── ProductDomainService
                  └─ DispatchQueuePanel ── InventoryDomainService
```

---

## Key design patterns

### Aggregate Root
`Product` and `ProductMovement` are aggregate roots. They encapsulate all mutations to their state and are the only objects persisted through their respective repositories.

### Repository pattern
Each aggregate has an interface (`ProductRepository`, `MovementRepository`) and an in-memory implementation. Swapping to a database only requires a new implementation class wired in `CompositionRoot`.

### Value Objects
`ProductId`, `MovementId`, `ProductStatus`, and `MovementType` are immutable value objects. Identity types extend `BaseId<T>`; equality is based on the wrapped value.

### Builder pattern
Both `Product` and `ProductMovement` are constructed via inner `Builder` classes, preventing partially-initialized objects from escaping.

### Composition Root (manual DI)
`CompositionRoot` is a singleton that instantiates all concrete classes in the correct order and exposes accessor methods. No annotations, no reflection, no framework.

---

## Cross-panel refresh callbacks

Panels communicate through `Runnable` callbacks passed by `MainFrame`. When a panel mutates data, it calls the appropriate callback to trigger a refresh in dependent panels.

| Panel that changes data | Panels refreshed                    |
|-------------------------|-------------------------------------|
| ProductsPanel           | MovementsPanel, DispatchQueuePanel  |
| MovementsPanel          | ProductsPanel, DispatchQueuePanel   |
| DispatchQueuePanel      | MovementsPanel                      |

This avoids shared mutable state between panels.

---

## Package layout

```
edu.inventory.administrator
├── application          MainApplication (entry point)
├── datastructures       Node, LinkedList, Stack, Queue
├── domain
│   ├── entity           BaseEntity, AggregateRoot
│   ├── exception        DomainException
│   └── valueobject      BaseId
├── products
│   ├── application      ProductsMenu (legacy console, unused)
│   └── domain
│       ├── entity       Product
│       ├── exception    ProductDomainException, ProductNotFoundException
│       ├── service      ProductDomainService(Impl), ProductRepository(Impl)
│       └── valueobject  ProductId, ProductStatus
├── movements
│   ├── application      MovementsMenu (legacy console, unused)
│   └── domain
│       ├── entity       ProductMovement
│       ├── exception    MovementDomainException, MovementNotFoundException
│       ├── service      InventoryDomainService(Impl), MovementRepository(Impl)
│       └── valueobject  MovementId, MovementType
├── services             CompositionRoot
├── ui
│   ├── panels           ProductsPanel, MovementsPanel, DispatchQueuePanel
│   └── support          UiMessages, Formatters
└── utilities            Console (legacy, unused in GUI)
```
