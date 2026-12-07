# Video 41 (DS 6): Stack Overview

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Data Structures - 6 - Stack Overview](https://www.youtube.com/watch?v=a1fyufVlLmk)
- **Duration:** 2:26

---

## 1. What is a Stack?

A **Stack** is a sequential collection of elements that follows the **LIFO (Last In, First Out)** principle: the **last** element inserted into the stack is the **first** element removed.

- **Real-world analogy:** A stack of plates—the last plate placed on top is the first plate taken off.
- **Abstract Data Type (ADT):** A stack is defined by its **behavior** (how items are added/removed), not its underlying storage.

---

## 2. Core Operations

| Operation | Description |
| :--- | :--- |
| **`push(element)`** | Adds an element to the **top** of the stack |
| **`pop()`** | Removes (and returns) the **most recently added** element from the top |

*(Other common helper operations: `peek()`, `isEmpty()`, `size()`, `print()`.)*

---

## 3. Real-World Applications

Stacks are ideal whenever you need to **trace back steps**:

1. **Browser history tracking** (Back and Forward buttons)
2. **Undo / Redo** operations in text editors
3. **Expression conversions** (e.g., infix to postfix)
4. **JavaScript Runtime Call Stack** (tracks function execution)

---

## 4. Interview Quick Reference

- **Key acronym:** **LIFO** — Last In, First Out.
- **Array-based Stack in JS:** `push()` and `pop()` at the end of an array both run in **$O(1)$** time.
