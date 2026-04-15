# Data Structures

All four data structures live in `edu.inventory.administrator.datastructures`. They are generic, implement `Iterable<T>`, and have **no dependency on `java.util.Collection`** or any third-party library.

---

## Node\<T\>

The primitive building block used by all other structures.

```java
class Node<T> {
    T value;
    Node<T> next;
}
```

---

## LinkedList\<T\>

A singly-linked list with head and tail pointers. Used by both repository implementations as the primary storage.

### API

| Method | Description |
|--------|-------------|
| `add(T value)` | Append to tail — O(1) |
| `get(int index)` | Access by index — O(n) |
| `first()` | Return head value |
| `last()` | Return tail value |
| `find(Predicate<T>)` | First element matching predicate, or `null` |
| `findAll(Predicate<T>)` | New `LinkedList` with all matching elements |
| `update(Predicate<T>, T replacement)` | Replace first matching element |
| `remove(Predicate<T>)` | Remove first matching element |
| `copy()` | Shallow copy of the list |
| `size()` | Number of elements |
| `isEmpty()` | True if size is 0 |

### Internal state

| Field | Type | Purpose |
|-------|------|---------|
| `head` | `Node<T>` | Points to first element |
| `tail` | `Node<T>` | Points to last element (enables O(1) append) |
| `size` | `int` | Cached count |

### Usage in the project

```
ProductRepositoryImpl  → LinkedList<Product>
MovementRepositoryImpl → LinkedList<ProductMovement>
Queue.toLinkedList()   → converts dispatch queue for UI display
```

---

## Stack\<T\>

LIFO structure backed by a `Node<T>` chain (does not wrap `LinkedList`).

### API

| Method | Description |
|--------|-------------|
| `push(T value)` | Add to top |
| `pop()` | Remove and return top |
| `peek()` | Return top without removing |
| `isEmpty()` | True if empty |

### Usage in the project

```
InventoryDomainServiceImpl → Stack<ProductMovement>
```

Every registered movement is pushed here. `undoLastMovement` traverses the stack top-to-bottom to find the last non-`CORRECTION` movement for the target product.

---

## Queue\<T\>

FIFO structure backed by head/tail `Node<T>` pointers.

### API

| Method | Description |
|--------|-------------|
| `enqueue(T value)` | Add to tail |
| `dequeue()` | Remove and return head |
| `peek()` | Return head without removing |
| `isEmpty()` | True if empty |
| `toLinkedList()` | Snapshot of queue contents as `LinkedList<T>` |

### Usage in the project

```
InventoryDomainServiceImpl → Queue<ProductMovement>
```

Every `DISPATCH` movement is enqueued automatically. `processNextDispatch` dequeues the oldest entry. `toLinkedList()` is called by `DispatchQueuePanel` to render the table.

---

## Comparison summary

| Structure | Order | Key operation | Used for |
|-----------|-------|--------------|----------|
| `LinkedList` | Insertion | find / findAll | Repository storage |
| `Stack` | LIFO | push / pop | Movement undo history |
| `Queue` | FIFO | enqueue / dequeue | Pending dispatch queue |
