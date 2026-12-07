# Video 45 (DS 11): Circular Queue Overview

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Data Structures - 11 - Circular Queue Overview](https://www.youtube.com/watch?v=ngNJps_RUg8)
- **Duration:** 2:28

---

## 1. What is a Circular Queue?

A **Circular Queue** (also called a **Circular Buffer** or **Ring Buffer**) is an extended version of a regular queue with a **fixed maximum size**. A single block of memory is used as if the **last element is connected back to the first element**.

- Follows the **FIFO (First In, First Out)** principle.
- Unlike a regular array queue, a circular queue **reuses empty slots** freed by `dequeue` operations.
- Ideal whenever you need to manage a queue with a **fixed capacity**.

---

## 2. Core Operations & Pointers

- **`rear` pointer:** Enqueues one element at a time. When the queue is full, no more elements can be enqueued until space is freed.
- **`front` pointer:** Dequeues elements from the front, freeing slots that `rear` can wrap around and reuse.

---

## 3. Real-World Applications

1. **Clocks**
2. **Streaming data buffers** (audio/video buffering)
3. **Computer-controlled traffic lights**

*(Implementation in JavaScript is covered in Video 46 — Circular Queue Implementation.)*
