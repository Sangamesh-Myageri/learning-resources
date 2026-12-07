# Video 51 (DS 17): Linked List Append

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Data Structures - 17 - Linked List Append](https://www.youtube.com/watch?v=3e6Xfnr5ME8)
- **Duration:** 7:40

---

## 1. Step-by-Step Logic (`append(value)`)

Adds a new node at the **end** of the list:

1. **Create the node:** `const node = new Node(value)`.
2. **If the list is empty (`this.isEmpty()`):** Point `this.head = node`.
3. **If the list is not empty:**
   - Start `let prev = this.head`.
   - Advance `while (prev.next)` until `prev` lands on the **last** node (where `prev.next === null`).
   - Set `prev.next = node`.
4. **Increment `this.size++`**.

---

## 2. JavaScript Implementation

```javascript
append(value) {
  const node = new Node(value);
  if (this.isEmpty()) {
    this.head = node;
  } else {
    let prev = this.head;
    while (prev.next) {
      prev = prev.next;
    }
    prev.next = node;
  }
  this.size++;
}
```

---

## 3. Big-O Complexity Comparison (`prepend` vs. `append`)

| Operation | Time Complexity | Reason |
| :--- | :--- | :--- |
| **`prepend(value)`** | **$O(1)$** (Constant) | Inserts directly at `head` |
| **`append(value)`** (without `tail`) | **$O(n)$** (Linear) | Must traverse from `head` to the last node |

> **Preview:** Maintaining a `tail` pointer reduces `append` to **$O(1)$** (covered in Videos 57–58).
