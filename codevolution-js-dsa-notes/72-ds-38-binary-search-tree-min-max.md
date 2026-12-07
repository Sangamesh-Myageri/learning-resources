# Video 72 (DS 38): Binary Search Tree Min & Max

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Data Structures - 38 - Binary Search Tree Min Max](https://www.youtube.com/watch?v=mrzE5SqzoQY)
- **Duration:** 4:00

---

## 1. Core Logic

Because a BST always places smaller values to the left and larger values to the right:
- **Minimum value:** Keep moving left (`root.left`) until you reach the **leftmost leaf node** (`!root.left`).
- **Maximum value:** Keep moving right (`root.right`) until you reach the **rightmost leaf node** (`!root.right`).

*(Finding `min` is also a prerequisite for deleting a node with two children in Video 73.)*

---

## 2. JavaScript Implementation

```javascript
min(root) {
  if (!root.left) {
    return root.value;
  } else {
    return this.min(root.left);
  }
}

max(root) {
  if (!root.right) {
    return root.value;
  } else {
    return this.max(root.right);
  }
}

// For tree [10, 5, 15, 3, 7]:
console.log(bst.min(bst.root)); // 3
console.log(bst.max(bst.root)); // 15
```
