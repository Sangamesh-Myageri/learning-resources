# Video 57 (DS 23): Linked List with Tail Overview

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Data Structures - 23 - Linked List with Tail Overview](https://www.youtube.com/watch?v=sw7fCZeFTdc)
- **Duration:** 4:58

---

## 1. Why Add a `tail` Pointer?

With only a `head` pointer, `append` takes **$O(n)$** time because you must traverse to the end. Adding a **`tail` pointer** (which always points to the last node) reduces `append` to **$O(1)$**.

---

## 2. Head-Only vs. Head + Tail Comparison

| Operation | Head Only | Head + Tail |
| :--- | :--- | :--- |
| **Empty list** | `head = null` | `head = null`, `tail = null` |
| **Insert 1st node** | `head = node` | `head = node`, `tail = node` |
| **Prepend** | $O(1)$ | $O(1)$ |
| **Append** | $O(n)$ (traverse to end) | **$O(1)$** (`tail.next = node; tail = node`) |
| **Remove 1st (only) node** | `head = null` | `head = null`, `tail = null` |
| **Remove from front** | $O(1)$ | $O(1)$ |
| **Remove from end** | $O(n)$ | $O(n)$ (still need `prev` before `tail` in a singly linked list) |

*(Insert at index, remove at index, search, and reverse remain the same.)*
