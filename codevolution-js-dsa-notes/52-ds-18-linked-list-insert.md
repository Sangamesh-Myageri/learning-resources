# Video 52 (DS 18): Linked List Insert

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Data Structures - 18 - Linked List Insert](https://www.youtube.com/watch?v=Sd9Nps5nAdU)
- **Duration:** 10:03

---

## 1. Three Scenarios for `insert(value, index)`

Valid indices range from `0` to `this.size` (inclusive):

1. **Invalid index (`index < 0 || index > this.size`):** Return immediately (do nothing).
2. **`index === 0`:** Reuse `this.prepend(value)` (handles both empty and non-empty lists, and increments `size`).
3. **`index > 0`:**
   - Create `const node = new Node(value)`.
   - Start `let prev = this.head` and advance `index - 1` steps so `prev` points to the node **before** the insertion index.
   - Connect `node.next = prev.next`, then `prev.next = node`.
   - Increment `this.size++`.

---

## 2. JavaScript Implementation

```javascript
insert(value, index) {
  if (index < 0 || index > this.size) {
    return;
  }
  if (index === 0) {
    this.prepend(value);
  } else {
    const node = new Node(value);
    let prev = this.head;
    for (let i = 0; i < index - 1; i++) {
      prev = prev.next;
    }
    node.next = prev.next;
    prev.next = node;
    this.size++;
  }
}

const list = new LinkedList();
list.insert(10, 0); // 10
list.insert(20, 0); // 20 10
list.insert(30, 1); // 20 30 10
list.insert(40, 2); // 20 30 40 10
list.print();       // 20 30 40 10
console.log(list.getSize()); // 4
```

---

## 3. Big-O Complexity

- **Time Complexity:** **$O(n)$** (worst case when inserting near the end), **$O(1)$** when `index === 0`.
