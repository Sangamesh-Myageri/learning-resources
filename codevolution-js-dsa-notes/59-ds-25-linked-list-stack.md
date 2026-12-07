# Video 59 (DS 25): Linked List Stack

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Data Structures - 25 - Linked List Stack](https://www.youtube.com/watch?v=-0ZIresFUZI)
- **Duration:** 6:36

---

## 1. Design (Reusing `LinkedList`)

A **Stack** follows **LIFO** (insert and remove from the same end). Using the `LinkedList` with `head` and `tail`:
- Treat **`head`** as the **top of the stack**.
- **`push(value)`** → `this.list.prepend(value)` ($O(1)$)
- **`pop()`** → `this.list.removeFromFront()` ($O(1)$)
- **`peek()`** → `this.list.head.value` ($O(1)$)

---

## 2. JavaScript Implementation

```javascript
const LinkedList = require('./linked-list');

class LinkedListStack {
  constructor() {
    this.list = new LinkedList();
  }

  push(value) {
    this.list.prepend(value);
  }

  pop() {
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

const stack = new LinkedListStack();
console.log(stack.isEmpty()); // true
stack.push(20);
stack.push(10);
stack.push(30);
console.log(stack.getSize()); // 3
stack.print();                // 30 10 20
console.log(stack.pop());     // 30
console.log(stack.peek());    // 10
```
