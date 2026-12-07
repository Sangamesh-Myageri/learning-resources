# Video 42 (DS 8): Queue Overview

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Data Structures - 8 - Queue Overview](https://www.youtube.com/watch?v=ex8EHl5fq1o)
- **Duration:** 2:36

---

## 1. What is a Queue?

A **Queue** is a sequential collection of elements that follows the **FIFO (First In, First Out)** principle: the **first** element inserted into the queue is the **first** element removed.

- **Real-world analogy:** A line of people waiting—people join at the **rear (tail)** and leave from the **front (head)**.
- **Abstract Data Type (ADT):** Defined by its FIFO behavior rather than a specific internal implementation.

---

## 2. Core Operations

| Operation | Description |
| :--- | :--- |
| **`enqueue(element)`** | Adds an element to the **rear / tail** of the queue |
| **`dequeue()`** | Removes the oldest element from the **front / head** of the queue |

---

## 3. Real-World Applications

Queues are ideal for **orderly, first-come-first-served processing**:

1. **Printers** (printing multiple documents in order)
2. **CPU task scheduling**
3. **JavaScript Runtime Callback Queue** (determines the order in which asynchronous callbacks execute)

---

## 4. Interview Quick Reference

- **Key acronym:** **FIFO** — First In, First Out.
- **Note on JS arrays:** Using `arr.push()` + `arr.shift()` gives $O(n)$ `dequeue`; an object-based queue (Video 44) or linked-list queue (Video 60) achieves $O(1)$ for both `enqueue` and `dequeue`.
