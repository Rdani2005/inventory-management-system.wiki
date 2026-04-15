# Products Module

Package root: `edu.inventory.administrator.products`

---

## Product (Aggregate Root)

`edu.inventory.administrator.products.domain.entity.Product`

### Immutable fields (set at construction)

| Field | Type | Description |
|-------|------|-------------|
| `id` | `ProductId` | Unique string identifier |
| `name` | `String` | Product name |
| `category` | `String` | Product category |
| `createdAt` | `LocalDateTime` | Timestamp when the product was registered |
| `supplier` | `String` | Supplier name |
| `location` | `String` | Storage location |

### Mutable fields (changed by inventory operations)

| Field | Type | Description |
|-------|------|-------------|
| `quantity` | `int` | Current stock count |
| `status` | `ProductStatus` | Current lifecycle state |

### Builder

Products are created through the inner `Builder` to prevent partially-initialized instances from escaping:

```java
Product product = new Product.Builder()
    .id(new ProductId("P001"))
    .name("Widget")
    .category("Hardware")
    .quantity(100)
    .supplier("ACME Corp")
    .location("Shelf A3")
    .build();
```

### Mutation methods

| Method | Effect |
|--------|--------|
| `addQuantity(int amount)` | Increases quantity by `amount` |
| `removeQuantity(int amount)` | Decreases quantity by `amount` |
| `setQuantity(int quantity)` | Sets quantity to an exact value |
| `setStatus(ProductStatus status)` | Updates lifecycle state |

---

## ProductStatus

`edu.inventory.administrator.products.domain.valueobject.ProductStatus`

```java
enum ProductStatus {
    AVAILABLE,
    DISPATCHED,
    RETURNED,
    CANCELED
}
```

| Value | Meaning |
|-------|---------|
| `AVAILABLE` | Product is in stock and ready |
| `DISPATCHED` | All units have been dispatched (quantity = 0) |
| `RETURNED` | Product was returned after dispatch |
| `CANCELED` | Product was canceled or removed from circulation |

---

## ProductRepository / ProductRepositoryImpl

`edu.inventory.administrator.products.domain.service.repository`

### Interface

```java
void saveProduct(Product product);
Product getProduct(ProductId id);
LinkedList<Product> getAllProducts();
void deleteProduct(ProductId id);
```

### Implementation details (`ProductRepositoryImpl`)

Backed by a `LinkedList<Product>` held in memory.

| Method | Behavior |
|--------|----------|
| `saveProduct` | Appends if ID is new; updates in-place if ID exists |
| `getProduct` | Linear search by ID; throws `ProductNotFoundException` if missing |
| `getAllProducts` | Returns a copy of the internal list |
| `deleteProduct` | Linear search + remove; throws `ProductNotFoundException` if missing |

---

## ProductDomainService / ProductDomainServiceImpl

`edu.inventory.administrator.products.domain.service`

Adds business validation on top of the repository.

### Interface

```java
void createProduct(Product product);
Product getProduct(ProductId id);
LinkedList<Product> getAllProducts();
void deleteProduct(ProductId id);
```

### Validation

`createProduct` checks that no product with the same `ProductId` already exists before delegating to `saveProduct`. Throws `ProductDomainException` on a duplicate ID.

---

## Exceptions

| Class | Parent | When thrown |
|-------|--------|-------------|
| `ProductDomainException` | `DomainException` | Duplicate product ID on create |
| `ProductNotFoundException` | `ProductDomainException` | Requested product ID not found in repository |
