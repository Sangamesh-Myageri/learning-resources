# Video 67 (DS 33): Binary Search Tree Class

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Data Structures - 33 - Binary Search Tree Class](https://www.youtube.com/watch?v=kIVkBsfB-SM)
- **Duration:** 5:05

---

## 1. Building Blocks: `Node` and `BinarySearchTree`

- **`Node` class:** Stores `value`, `left = null`, and `right = null`.
- **`BinarySearchTree` class:** Maintains `this.root = null` (points to `null` when empty) and `isEmpty()`.

---

## 2. JavaScript Implementation

```javascript
class Node {
  constructor(value) {
    this.value = value;
    this.left = null;
    this.right = null;
  }
}

class BinarySearchTree {
  constructor() {
    this.root = null;
  }

  isEmpty() {
    return this.root === null;
  }
}

const bst = new BinarySearchTree();
console.log('Tree is empty?', bst.isEmpty()); // true
```
