# UI Layer

Package root: `edu.inventory.administrator.ui`

All UI classes use **Java Swing**. No external component libraries are used.

---

## MainFrame

`edu.inventory.administrator.ui.MainFrame`

The root `JFrame`. Created by `MainApplication` and passed a `CompositionRoot` instance.

| Property | Value |
|----------|-------|
| Size | 1280 × 760 px |
| Layout | `JTabbedPane` (3 tabs) |
| Look & feel | System native (set in `MainApplication`) |

`MainFrame` constructs all three panels and passes `Runnable` refresh callbacks so that a data change in one tab automatically updates dependent tabs. No shared mutable state flows between panels directly.

### Refresh callback wiring

| Panel that triggers | Panels that refresh |
|--------------------|---------------------|
| `ProductsPanel` | `MovementsPanel`, `DispatchQueuePanel` |
| `MovementsPanel` | `ProductsPanel`, `DispatchQueuePanel` |
| `DispatchQueuePanel` | `MovementsPanel` |

---

## ProductsPanel

`edu.inventory.administrator.ui.panels.ProductsPanel`

### Form fields

| Field | Input type | Notes |
|-------|------------|-------|
| Product ID | Text field | Must be non-empty |
| Name | Text field | Must be non-empty |
| Category | Text field | |
| Quantity | Text field | Must be a non-negative integer |
| Supplier | Text field | |
| Location | Text field | |
| Status | Dropdown | Values from `ProductStatus` enum |

### Buttons

| Button | Action |
|--------|--------|
| **Save Product** | Creates a new product or updates an existing one (by ID) |
| **Delete by ID** | Removes the product with the ID currently in the form field |
| **Clear** | Resets all form fields to empty |
| **Reload Table** | Re-fetches all products from `ProductDomainService` |

### Table columns

`ID` · `Name` · `Category` · `Quantity` · `Created At` · `Supplier` · `Location` · `Status`

### Interactions

- **Row click** — populates the form with the selected row's data for quick editing.
- **Save** — if the ID already exists the product is updated; if not, it is created.
- After any mutating action the panel fires its refresh callbacks.

---

## MovementsPanel

`edu.inventory.administrator.ui.panels.MovementsPanel`

### Form fields

| Field | Input type | Notes |
|-------|------------|-------|
| Product | Dropdown | Populated dynamically from `ProductDomainService` |
| Movement Type | Dropdown | Values from `MovementType` enum |
| Quantity | Text field | Must be a positive integer |
| Reason | Text area | Free text |

### Buttons

| Button | Action |
|--------|--------|
| **Register Movement** | Calls `InventoryDomainService.registerMovement()` |
| **Undo Last** | Calls `InventoryDomainService.undoLastMovement()` for the selected product |
| **View by Product** | Filters the right-side table to show only movements for the selected product |
| **Reload** | Refreshes both tables and repopulates the product dropdown |

### Tables

Two tables are shown side-by-side:

| Table | Content |
|-------|---------|
| Left | All movements across all products |
| Right | Movements for the product currently selected in the dropdown |

### Columns

`Movement ID` · `Type` · `Product ID` · `Quantity` · `Created At` · `Reason`

---

## DispatchQueuePanel

`edu.inventory.administrator.ui.panels.DispatchQueuePanel`

Displays the current FIFO dispatch queue. The top row is always the next dispatch to be processed.

### Buttons

| Button | Action |
|--------|--------|
| **Process Next Dispatch** | Calls `InventoryDomainService.processNextDispatch()`, then reloads |
| **Reload Queue** | Re-fetches the queue via `getPendingDispatches()` |

### Table columns

`Movement ID` · `Product ID` · `Quantity` · `Created At` · `Reason`

---

## Support Classes

### UiMessages

`edu.inventory.administrator.ui.support.UiMessages`

Static wrappers around `JOptionPane` for consistent dialog display:

```java
UiMessages.info(parentComponent, "Operation completed successfully.");
UiMessages.error(parentComponent, "Product not found.");
```

### Formatters

`edu.inventory.administrator.ui.support.Formatters`

Static helpers for normalizing display values:

```java
Formatters.dateTime(localDateTime);  // → "yyyy-MM-dd HH:mm:ss"
Formatters.text(string);             // → trimmed string; null becomes ""
```
