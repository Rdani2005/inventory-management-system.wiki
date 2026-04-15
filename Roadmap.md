# Roadmap

Known limitations and suggested improvements.

---

## Data persistence

**Current state:** All data lives in memory and is lost when the application closes.

**Suggested improvement:** Implement new classes for `ProductRepository` and `MovementRepository` that persist to a file (JSON / CSV) or an embedded database (SQLite via JDBC). Wire them in `CompositionRoot` — the domain layer requires no changes.

---

## Testing

**Current state:** The project has no test files.

**Suggested improvement:** Add JUnit 5 unit tests. High-value targets:
- `InventoryDomainServiceImpl` — movement registration, undo logic, dispatch queue
- `ProductDomainServiceImpl` — uniqueness validation
- All four data structures — add, remove, find, edge cases (empty, single element)

---

## ID generation

**Current state:** Product and movement IDs are manually typed strings. Duplicate IDs throw at runtime.

**Suggested improvement:** Auto-generate UUIDs (`UUID.randomUUID().toString()`) in the service layer before calling `createProduct` / `registerMovement`. Keep manual IDs as an optional override.

---

## Concurrency

**Current state:** Repositories and data structures are not thread-safe.

**Suggested improvement:** If background processing (e.g., auto-import, scheduled jobs) is added, synchronize access to `LinkedList`, `Stack`, and `Queue`, or replace them with `java.util.concurrent` equivalents.

---

## Multi-level undo

**Current state:** Only the last non-correction movement per product can be undone.

**Suggested improvement:** Track an undo stack per product ID (a `Map<ProductId, Stack<ProductMovement>>`) to support multi-level undo with a dedicated undo history panel.

---

## Dispatch queue / undo interaction

**Current state:** Undoing a `DISPATCH` movement reverses the product stock but leaves the entry in the dispatch queue.

**Suggested improvement:** When `undoLastMovement` reverses a `DISPATCH`, also remove the corresponding entry from the `Queue` by movement ID.

---

## Legacy console UI

**Current state:** `ProductsMenu` and `MovementsMenu` exist in the `application` packages but are not connected to any entry point.

**Options:**
- **Remove** them if a console interface is not needed.
- **Integrate** them by adding a CLI entry point that instantiates the `CompositionRoot` and launches the menus — useful for headless environments.

---

## Input validation

**Current state:** Validation is minimal (non-empty ID/name, positive integer quantity).

**Suggested improvement:** Add domain-level constraints:
- Maximum quantity limits per movement
- Category allow-list or validation
- Supplier / location format rules

---

## Look and feel

**Current state:** The system native look-and-feel is applied at startup with no user control.

**Suggested improvement:** Add a settings dialog to allow the user to select from available Swing look-and-feel themes at runtime.
