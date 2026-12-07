# Video 47 (DS 13): Linked List Overview

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Data Structures - 13 - Linked List Overview](https://www.youtube.com/watch?v=3OsxH-huRc4)
- **Duration:** 2:34

---

## 1. What is a Linked List?

A **Linked List** is a linear data structure consisting of a series of **connected nodes**. Each node contains:
1. A **data value**
2. A **pointer (`next`)** pointing to the next node in the sequence (the last node points to `null`).

Unlike arrays, nodes are **not** stored contiguously in memory—order is maintained purely through the `next` pointers.

---

## 2. Pros and Cons vs. Arrays

| Aspect | Linked List | Array |
| :--- | :--- | :--- |
| **Insertion / Removal** | Easy without reallocating or reorganizing the entire structure | Shifting elements required at start/middle ($O(n)$) |
| **Random Access** | **Not feasible** — accessing an element by index takes **$O(n)$** | **$O(1)$** direct index lookup |
| **Memory layout** | Non-contiguous nodes linked via pointers | Contiguous block |

---

## 3. Main Operations & Applications

### Core Operations

1. **Insertion:** Add an element at the beginning, end, or a given index.
2. **Deletion:** Remove an item given its index or value.
3. **Search:** Find an element given its value.

### Real-World Applications

- Implementing **Stacks** and **Queues** (so all stack/queue applications also apply).
- **Image viewer slideshow** (navigating continuously from one photo to the next).
