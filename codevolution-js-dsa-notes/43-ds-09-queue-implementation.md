# Video 43 (DS 9): Queue Implementation

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Data Structures - 9 - Queue Implementation](https://www.youtube.com/watch?v=NuBWJ7kIlDg)
- **Duration:** 6:28

---

## 1. Methods Implemented

| Method | Purpose |
| :--- | :--- |
| `enqueue(element)` | Adds an element to the rear of the queue (`push`) |
| `dequeue()` | Removes and returns the oldest element from the front (`shift`) |
| `peek()` | Returns the front element without removing it (`null` if empty) |
| `isEmpty()` | Returns `true` if the queue has no elements |
| `size()` | Returns the number of elements in the queue |
| `print()` | Logs the elements in the queue |

---

## 2. JavaScript Implementation (Array-Based)

```javascript
class Queue {
  constructor() {
    this.items = [];
  }

  enqueue(element) {
    this.items.push(element);
  }

  dequeue() {
    return this.items.shift();
  }

  isEmpty() {
    return this.items.length === 0;
  }

  peek() {
    if (!this.isEmpty()) {
      return this.items[0];
    }
    return null;
  }

  size() {
    return this.items.length;
  }

  print() {
    console.log(this.items.toString());
  }
}

const queue = new Queue();
console.log(queue.isEmpty()); // true

queue.enqueue(10);
queue.enqueue(20);
queue.enqueue(30);
console.log(queue.size());    // 3
queue.print();                // 10,20,30

console.log(queue.dequeue()); // 10
console.log(queue.peek());    // 20
```

---

## 3. Big-O Limitation

- `enqueue` (`push`) is **$O(1)$**, **but** `dequeue` (`shift`) is **$O(n)$** because every remaining element in the array must be re-indexed.
- Video 44 fixes this by implementing the queue with an **Object** so both `enqueue` and `dequeue` run in **$O(1)$**.
