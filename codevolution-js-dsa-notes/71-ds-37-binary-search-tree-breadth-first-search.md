# Video 71 (DS 37): Binary Search Tree Breadth First Search

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Data Structures - 37 - Binary Search Tree Breadth First Search](https://www.youtube.com/watch?v=H0i3gk1h0lI)
- **Duration:** 5:32

---

## 1. What is Breadth-First Search (BFS / Level Order)?

**BFS** explores all nodes at the **present depth level** before moving on to nodes at the next depth level.

### Algorithm Steps

1. Create a **Queue**.
2. Enqueue the **root** node.
3. As long as a node exists in the queue:
   - Dequeue the node from the front.
   - Read/log the node's value.
   - Enqueue the node's **left child** if it exists.
   - Enqueue the node's **right child** if it exists.

---

## 2. JavaScript Implementation

```javascript
levelOrder() {
  // Use the optimized queue implementation for O(1) dequeue in production
  const queue = [];
  queue.push(this.root);
  while (queue.length) {
    let curr = queue.shift();
    console.log(curr.value);
    if (curr.left) {
      queue.push(curr.left);
    }
    if (curr.right) {
      queue.push(curr.right);
    }
  }
}

// For tree [10, 5, 15, 3, 7]:
bst.levelOrder(); // 10, 5, 15, 3, 7
```

---

## 3. Interview Quick Reference

- **BFS uses a Queue (FIFO)**; **DFS uses Recursion / a Stack (LIFO)**.
- **Performance note:** Replace `queue.shift()` with the object-based or linked-list queue from Videos 44/60 to avoid $O(n)$ array shifting.
