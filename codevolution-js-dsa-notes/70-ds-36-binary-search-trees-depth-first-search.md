# Video 70 (DS 36): Binary Search Trees Depth First Search

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Data Structures - 36 - Binary Search Trees Depth First Search](https://www.youtube.com/watch?v=n6_Ruq1qvjU)
- **Duration:** 10:33

---

## 1. What is Depth-First Search (DFS)?

**DFS** starts at the root node and explores as far as possible along each branch before backtracking. Depending on the order in which you visit the **Root (N)**, **Left (L)**, and **Right (R)** subtrees, there are three DFS traversals:

| Traversal | Order | Output for Tree `[10, 5, 15, 3, 7]` |
| :--- | :--- | :--- |
| **Pre-order** | **Root** → Left → Right | `10, 5, 3, 7, 15` |
| **In-order** | Left → **Root** → Right | `3, 5, 7, 10, 15` *(always sorted ascending for a BST!)* |
| **Post-order** | Left → Right → **Root** | `3, 7, 5, 15, 10` |

---

## 2. JavaScript Implementation

```javascript
preOrder(root) {
  if (root) {
    console.log(root.value);
    this.preOrder(root.left);
    this.preOrder(root.right);
  }
}

inOrder(root) {
  if (root) {
    this.inOrder(root.left);
    console.log(root.value);
    this.inOrder(root.right);
  }
}

postOrder(root) {
  if (root) {
    this.postOrder(root.left);
    this.postOrder(root.right);
    console.log(root.value);
  }
}

bst.preOrder(bst.root);  // 10, 5, 3, 7, 15
bst.inOrder(bst.root);   // 3, 5, 7, 10, 15
bst.postOrder(bst.root); // 3, 7, 5, 15, 10
```

---

## 3. Interview Quick Reference

- **In-order traversal of a BST** always yields values in **sorted ascending order**.
- **Time Complexity:** **$O(n)$** (visits every node once).
