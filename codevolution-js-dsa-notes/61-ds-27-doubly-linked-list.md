# Video 61 (DS 27): Doubly Linked List

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Data Structures - 27 - Doubly Linked List](https://www.youtube.com/watch?v=MZhQB8R33xw)
- **Duration:** 4:20

---

## 1. Singly vs. Doubly Linked List

- **Singly Linked List:** Each node has `value` and `next`.
- **Doubly Linked List:** Each node has `value`, **`prev`** (pointer to previous node), and **`next`** (pointer to next node).
- **Trade-off:** Enables **$O(1)$ insertion and removal at both ends** (including `removeFromEnd`!), at the cost of extra memory for the `prev` pointer.

---

## 2. Core Operations (Conceptual Walkthrough)

| Operation | Empty List | Non-Empty List | Time Complexity |
| :--- | :--- | :--- | :--- |
| **`prepend(val)`** | `head = node; tail = node` | `node.next = head; head.prev = node; head = node` | **$O(1)$** |
| **`append(val)`** | `head = node; tail = node` | `tail.next = node; node.prev = tail; tail = node` | **$O(1)$** |
| **`removeFromFront()`** | Return `null` | `head = head.next` (and `head.prev = null` if non-empty) | **$O(1)$** |
| **`removeFromEnd()`** | Return `null` | If 1 node: `head = null; tail = null`; else `tail = tail.prev; tail.next = null` | **$O(1)$** |
| **`print()` / `printReverse()`** | — | Forward from `head` via `.next`; Reverse from `tail` via `.prev` | **$O(n)$** |

*(The full code is linked in the video's Replit description.)*
