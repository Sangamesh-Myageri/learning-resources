# Video 68 (DS 34): Binary Search Tree Insert

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Data Structures - 34 - Binary Search Tree Insert](https://www.youtube.com/watch?v=zOgsIjM-a7g)
- **Duration:** 9:19

---

## 1. Step-by-Step Logic (`insert(value)`)

1. Create `const newNode = new Node(value)`.
2. **If tree is empty (`this.isEmpty()`):** Set `this.root = newNode`.
3. **If tree is not empty:** Call recursive helper `this.insertNode(this.root, newNode)`:
   - **If `newNode.value < root.value`:**
     - If `root.left === null`, set `root.left = newNode`.
     - Else recurse: `this.insertNode(root.left, newNode)`.
   - **Else (`newNode.value > root.value`):**
     - If `root.right === null`, set `root.right = newNode`.
     - Else recurse: `this.insertNode(root.right, newNode)`.

---

## 2. JavaScript Implementation

```javascript
insert(value) {
  const newNode = new Node(value);
  if (this.isEmpty()) {
    this.root = newNode;
  } else {
    this.insertNode(this.root, newNode);
  }
}

insertNode(root, newNode) {
  if (newNode.value < root.value) {
    if (root.left === null) {
      root.left = newNode;
    } else {
      this.insertNode(root.left, newNode);
    }
  } else {
    if (root.right === null) {
      root.right = newNode;
    } else {
      this.insertNode(root.right, newNode);
    }
  }
}

const bst = new BinarySearchTree();
bst.insert(10);
bst.insert(5);
bst.insert(15);
bst.insert(3);
bst.insert(7);
```
