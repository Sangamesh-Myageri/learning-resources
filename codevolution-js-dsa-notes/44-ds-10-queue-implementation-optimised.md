# Video 44 (DS 10): Queue Implementation Optimised

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Data Structures - 10 - Queue Implementation Optimised](https://www.youtube.com/watch?v=ba15sgOiAOg)
- **Duration:** 7:38

---

## 1. Why Optimize?

In the array-based queue (Video 43), `dequeue()` used `Array.prototype.shift()`, which has **$O(n)$** linear time complexity. By backing the queue with an **Object** and two numeric pointers (`front` and `rear`), both **`enqueue` and `dequeue` achieve $O(1)$ constant time complexity**.

---

## 2. How It Works

- `this.items = {}` stores elements keyed by integer index (`0`, `1`, `2`, ...).
- `this.rear = 0` tracks the next insertion key.
- `this.front = 0` tracks the oldest element key to dequeue.
- **`enqueue(element)`:** Sets `this.items[this.rear] = element` and increments `this.rear++`.
- **`dequeue()`:** Reads `item = this.items[this.front]`, deletes `this.items[this.front]`, increments `this.front++`, and returns `item`.
- **`size()` / `isEmpty()`:** `this.rear - this.front` gives the exact item count.

---

## 3. JavaScript Implementation (Object-Based)

```javascript
class Queue {
  constructor() {
    this.items = {};
    this.rear = 0;
    this.front = 0;
  }

  enqueue(element) {
    this.items[this.rear] = element;
    this.rear++;
  }

  dequeue() {
    const item = this.items[this.front];
    delete this.items[this.front];
    this.front++;
    return item;
  }

  isEmpty() {
    return this.rear - this.front === 0;
  }

  peek() {
    return this.items[this.front];
  }

  size() {
    return this.rear - this.front;
  }

  print() {
    console.log(this.items);
  }
}

const queue = new Queue();
console.log(queue.isEmpty()); // true

queue.enqueue(10);
queue.enqueue(20);
queue.enqueue(30);
console.log(queue.size());    // 3
queue.print();                // { '0': 10, '1': 20, '2': 30 }

console.log(queue.dequeue()); // 10
console.log(queue.peek());    // 20
```

---

## 4. Big-O Complexity

| Operation | Time Complexity |
| :--- | :--- |
| `enqueue(element)` | **$O(1)$** |
| `dequeue()` | **$O(1)$** |
| `peek()`, `isEmpty()`, `size()` | **$O(1)$** |
