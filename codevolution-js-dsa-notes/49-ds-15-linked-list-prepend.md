# Video 49 (DS 15): Linked List Prepend

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Data Structures - 15 - Linked List Prepend](https://www.youtube.com/watch?v=NAPQ0ua02CA)
- **Duration:** 5:39

---

## 1. Step-by-Step Logic (`prepend(value)`)

Adds a new node at the **start** of the list in three steps:

1. **Create the node:** `const node = new Node(value)`.
2. **If the list is empty (`this.isEmpty()`):** Point `this.head = node`.
3. **If the list is not empty:**
   - Point `node.next = this.head` (connect the new node to the existing list).
   - Point `this.head = node` (update `head` to the new first node).
4. **Increment `this.size++`**.

---

## 2. JavaScript Implementation

```javascript
prepend(value) {
  const node = new Node(value);
  if (this.isEmpty()) {
    this.head = node;
  } else {
    node.next = this.head;
    this.head = node;
  }
  this.size++;
}
```

---

## 3. Big-O Complexity

- **Time Complexity:** **$O(1)$** (Constant) — inserting at `head` does not depend on the number of nodes in the list.
- **Note:** The `if/else` keeps `this.head = node` explicit in both branches for readability; it can be refactored if desired, but clarity comes first when learning.
