# Business Rules

---

## Product lifecycle

A product is always in one of four states. State changes are driven exclusively by inventory movements.

```
[Register] ──► AVAILABLE
                  │
                  ├─ INCOME ──────────────► AVAILABLE  (quantity increases)
                  │
                  ├─ DISPATCH (qty > 0) ──► AVAILABLE  (partial dispatch)
                  ├─ DISPATCH (qty = 0) ──► DISPATCHED (stock emptied)
                  │
                  ├─ RETURN ──────────────► RETURNED   (quantity increases)
                  │
                  ├─ CANCELLATION ────────► CANCELED   (quantity decreases)
                  │
                  └─ CORRECTION ──────────► AVAILABLE  (undo restores stock)
```

---

## Movement rules

### General

- **Quantity must be > 0** for any movement. Submitting 0 or a negative number throws `MovementDomainException`.
- Movements are **immutable** once created. A mistake is corrected by registering a new movement (or using undo).

### Per movement type

| Type | Quantity change | Status after |
|------|----------------|--------------|
| `INCOME` | `product.quantity += qty` | `AVAILABLE` |
| `DISPATCH` | `product.quantity -= qty` | `DISPATCHED` if qty becomes 0, otherwise `AVAILABLE` |
| `RETURN` | `product.quantity += qty` | `RETURNED` |
| `CANCELLATION` | `product.quantity -= qty` | `CANCELED` |
| `CORRECTION` | Inverse of the undone movement | `AVAILABLE` |

---

## Undo rules

1. Only the **last non-CORRECTION** movement for a given product can be undone.
2. Undoing creates a system-generated `CORRECTION` movement. This correction records the ID of the reversed movement in `previousOperationReference`.
3. `CORRECTION` movements **cannot themselves be undone**.
4. The history `Stack` holds all movements from all products interleaved. The undo search traverses from top (newest) to bottom (oldest) and stops at the first match for the given product.

---

## Dispatch queue rules

1. Every `DISPATCH` movement is automatically enqueued to the pending dispatch `Queue` when registered.
2. The queue is **FIFO** — the oldest dispatch is always processed first.
3. `processNextDispatch` removes the head of the queue. It does **not** change the product's quantity or status (those were already updated when the dispatch was registered).
4. Dispatches that are undone via `undoLastMovement` are reversed on the product, but their entry in the queue is **not automatically removed**. Queue cleanup should be handled as a future improvement.

---

## Product creation rules

1. A `ProductId` must be **unique** across all registered products. Attempting to create a product with a duplicate ID throws `ProductDomainException`.
2. There is no auto-generation of IDs — the caller supplies the string ID.
3. All string fields (name, category, supplier, location) are free-text with no format constraints enforced at the domain level.

---

## Audit trail

Every `ProductMovement` stores a `previousOperationReference` field pointing to the `MovementId` of the prior movement for the same product. This creates a linked audit chain:

```
M001 (INCOME)  ──► null
M002 (DISPATCH) ──► M001
M003 (CORRECTION of M002) ──► M002
```

This chain is preserved in the `MovementRepository` and can be queried via `getMovementsByProductId`.
