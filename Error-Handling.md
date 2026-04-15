# Error Handling

---

## Exception hierarchy

All domain errors are unchecked exceptions that extend `DomainException`:

```
RuntimeException
└── DomainException
        ├── ProductDomainException
        │       └── ProductNotFoundException
        └── MovementDomainException
                └── MovementNotFoundException
```

No checked exceptions (`throws` declarations) are used anywhere in the domain layer.

---

## Exception reference

| Exception | Package | When thrown |
|-----------|---------|-------------|
| `DomainException` | `domain.exception` | Base class — not thrown directly |
| `ProductDomainException` | `products.domain.exception` | Duplicate product ID on `createProduct` |
| `ProductNotFoundException` | `products.domain.exception` | `getProduct` or `deleteProduct` called with an unknown ID |
| `MovementDomainException` | `movements.domain.exception` | Movement quantity ≤ 0; general movement rule violation |
| `MovementNotFoundException` | `movements.domain.exception` | `getMovement` called with an unknown ID |

---

## How errors surface in the UI

Each panel wraps its service calls in a `try/catch`. On a `DomainException`, the panel calls:

```java
UiMessages.error(this, e.getMessage());
```

This shows a modal `JOptionPane` error dialog with the exception message. The panel state is left unchanged so the user can correct their input and retry.

---

## Design rationale

- **Unchecked exceptions** keep the service interfaces clean and avoid forcing callers to handle cases they cannot meaningfully recover from.
- **Narrow exception types** (`ProductNotFoundException` vs. `ProductDomainException`) let the UI or future callers distinguish between "not found" (recoverable) and "rule violation" (invalid input).
- **Message-first approach** — every exception is constructed with a human-readable message that is safe to display directly in a dialog box.
