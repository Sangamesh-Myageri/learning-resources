# Video 60 (DS 26): Linked List Queue

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Data Structures - 26 - Linked List Queue](https://www.youtube.com/watch?v=15q-fLZqo_0)
- **Duration:** 5:43

---

## 1. Design (Reusing `LinkedList`)

A **Queue** follows **FIFO** (insert at one end, remove from the other). Using the `LinkedList` with `head` and `tail`:
- Treat **`tail`** as the **rear** and **`head`** as the **front**.
- **`enqueue(value)`** → `this.list.append(value)` ($O(1)$)
- **`dequeue()`** → `this.list.removeFromFront()` ($O(1)$)
- **`peek()`** → `this.list.head.value` ($O(1)$)

---

## 2. JavaScript Implementation

```javascript
const LinkedList = require('./linked-list');

class LinkedListQueue {
  constructor() {
    this.list = new LinkedList();
  }

  enqueue(value) {
    this.list.append(value);
  }

  dequeue() {
    return this.list.removeFromFront();
  }

  peek() {
    return this.list.head.value;
  }

  isEmpty() {
    return this.list.isEmpty();
  }

  getSize() {
    return this.list.getSize();
  }

  print() {
    return this.list.print();
  }
}

const queue = new LinkedListQueue();
console.log(queue.isEmpty()); // true
queue.enqueue(10);
queue.enqueue(20);
queue.enqueue(30);
console.log(queue.getSize()); // 3
queue.print();                // 10 20 30
console.log(queue.dequeue()); // 10
queue.print();                // 20 30
console.log(queue.peek());    // 20
```
