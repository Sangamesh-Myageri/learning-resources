# Video 69 (DS 35): Binary Search Tree Search

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Data Structures - 35 - Binary Search Tree Search](https://www.youtube.com/watch?v=lml2E9SIJHo)
- **Duration:** 5:09

---

## 1. Step-by-Step Logic (`search(root, value)`)

1. **Base case (empty subtree):** If `!root`, return `false`.
2. **Found:** If `root.value === value`, return `true`.
3. **Go left:** If `value < root.value`, `return this.search(root.left, value)`.
4. **Go right:** Else, `return this.search(root.right, value)`.

---

## 2. JavaScript Implementation

```javascript
search(root, value) {
  if (!root) {
    return false;
  }
  if (root.value === value) {
    return true;
  } else if (value < root.value) {
    return this.search(root.left, value);
  } else {
    return this.search(root.right, value);
  }
}

console.log(bst.search(bst.root, 10)); // true
console.log(bst.search(bst.root, 5));  // true
console.log(bst.search(bst.root, 15)); // true
console.log(bst.search(bst.root, 20)); // false
```

---

## 3. Interview Quick Reference

- **Average Time Complexity:** **$O(\log n)$** (halves the remaining tree at each step in a balanced BST).
- **Worst Case (skewed tree):** **$O(n)$**.
