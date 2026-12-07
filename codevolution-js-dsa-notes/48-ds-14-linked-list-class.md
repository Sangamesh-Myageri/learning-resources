# Video 48 (DS 14): Linked List Class

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Data Structures - 14 - Linked List Class](https://www.youtube.com/watch?v=Tggvw4QlA9U)
- **Duration:** 5:26

---

## 1. Building Blocks: `Node` and `LinkedList`

1. **`Node` class:**
   - `this.value = value` — stores the node's data.
   - `this.next = null` — pointer to the next node (starts as `null` when isolated).
2. **`LinkedList` class:**
   - `this.head = null` — pointer to the first node (`null` when list is empty).
   - `this.size = 0` — tracks the number of nodes in the list.
   - `isEmpty()` — returns `this.size === 0`.
   - `getSize()` — returns `this.size`.

---

## 2. JavaScript Implementation

```javascript
class Node {
  constructor(value) {
    this.value = value;
    this.next = null;
  }
}

class LinkedList {
  constructor() {
    this.head = null;
    this.size = 0;
  }

  isEmpty() {
    return this.size === 0;
  }

  getSize() {
    return this.size;
  }
}

const list = new LinkedList();
console.log('List is empty?', list.isEmpty()); // true
console.log('List size:', list.getSize());      // 0
```
