# Video 56 (DS 22): Linked List Reverse

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Data Structures - 22 - Linked List Reverse](https://www.youtube.com/watch?v=S9kMVEUg-x4)
- **Duration:** 6:39

---

## 1. Step-by-Step Pointer Logic (`reverse()`)

Reversing a linked list is a classic interview question. Use two pointers (`prev = null`, `curr = this.head`) and repeat 4 steps for every node while `curr` is truthy:

1. **Save next node:** `let next = curr.next`
2. **Reverse the link:** `curr.next = prev`
3. **Advance `prev`:** `prev = curr`
4. **Advance `curr`:** `curr = next`

After the loop finishes (`curr === null`), update **`this.head = prev`** so `head` points to the new first node.

---

## 2. JavaScript Implementation

```javascript
reverse() {
  let prev = null;
  let curr = this.head;
  while (curr) {
    let next = curr.next;
    curr.next = prev;
    prev = curr;
    curr = next;
  }
  this.head = prev;
}

// Example: 20 30 40 10 -> reversed: 10 40 30 20
list.reverse();
list.print();
```

---

## 3. Big-O Complexity

- **Time Complexity:** **$O(n)$** (visits every node once)
- **Space Complexity:** **$O(1)$** (in-place reversal using only 3 pointer variables)
