# Video 73 (DS 39): Binary Search Tree Delete

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Data Structures - 39 - Binary Search Tree Delete](https://www.youtube.com/watch?v=80GhW9X1MGI)
- **Duration:** 10:15

---

## 1. Three Deletion Scenarios

| Scenario | Condition | Action |
| :--- | :--- | :--- |
| **1. Leaf node** | `!root.left && !root.right` | Return `null` (remove node from tree) |
| **2. One child** | `!root.left` or `!root.right` | Return the non-null child (`root.right` or `root.left`) to replace the deleted node |
| **3. Two children** | Both `left` and `right` exist | Copy the **in-order successor** (`this.min(root.right)`) into `root.value`, then recursively delete that successor from `root.right` |

---

## 2. JavaScript Implementation

```javascript
delete(value) {
  this.root = this.deleteNode(this.root, value);
}

deleteNode(root, value) {
  if (root === null) {
    return root;
  }
  if (value < root.value) {
    root.left = this.deleteNode(root.left, value);
  } else if (value > root.value) {
    root.right = this.deleteNode(root.right, value);
  } else {
    if (!root.left && !root.right) {
      return null;
    }
    if (!root.left) {
      return root.right;
    } else if (!root.right) {
      return root.left;
    }
    root.value = this.min(root.right);
    root.right = this.deleteNode(root.right, root.value);
  }
  return root;
}
```

---

## 3. Interview Quick Reference

- **Why `this.min(root.right)`?** The **in-order successor** (smallest value in the right subtree) is guaranteed to be greater than everything in `root.left` and smaller than everything else in `root.right`, preserving the BST property.
