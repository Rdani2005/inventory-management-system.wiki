# Domain Layer

The shared domain layer lives in `edu.inventory.administrator.domain` and provides the base types used by every module.

---

## BaseEntity\<ID\>

Abstract base for all entities. Equality and `hashCode` are determined solely by the `id` field, making entity identity independent of field values.

```java
public abstract class BaseEntity<ID> {
    protected final ID id;
}
```

---

## AggregateRoot\<ID\>

Extends `BaseEntity<ID>`. Acts as a marker for aggregate roots. Currently empty — reserved for future capabilities such as domain event publishing.

```java
public abstract class AggregateRoot<ID> extends BaseEntity<ID> { }
```

Concrete aggregate roots:
- `Product` (Products module)
- `ProductMovement` (Movements module)

---

## BaseId\<T\>

Abstract, immutable value object for all identity types. Equality and `hashCode` are based on the wrapped `value`.

```java
public abstract class BaseId<T> {
    private final T value;
    public T getValue() { return value; }
    // equals / hashCode based on value
}
```

Concrete subclasses:

| Class | Wrapped type | Used by |
|-------|-------------|---------|
| `ProductId` | `String` | `Product`, repositories, services |
| `MovementId` | `String` | `ProductMovement`, repositories |

---

## DomainException

Base unchecked exception for all domain-level errors. All module exceptions extend this class, allowing callers to catch broadly (`DomainException`) or narrowly (`ProductNotFoundException`).

```java
public class DomainException extends RuntimeException {
    public DomainException(String message) { super(message); }
}
```

### Exception hierarchy

```
RuntimeException
└── DomainException
        ├── ProductDomainException
        │       └── ProductNotFoundException
        └── MovementDomainException
                └── MovementNotFoundException
```

See [Error Handling](Error-Handling) for details on when each is thrown.
