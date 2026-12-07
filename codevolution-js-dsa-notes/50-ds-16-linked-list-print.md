# Video 50 (DS 16): Linked List Print

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Data Structures - 16 - Linked List Print](https://www.youtube.com/watch?v=A-9tzPuE1eA)
- **Duration:** 5:45

---

## 1. Step-by-Step Logic (`print()`)

1. **If the list is empty (`this.isEmpty()`):** Log `'List is empty'`.
2. **If the list is not empty:**
   - Initialize a temporary pointer `let curr = this.head` and `let listValues = ''`.
   - Traverse `while (curr)`:
     - Append `${curr.value} ` to `listValues`.
     - Advance `curr = curr.next`.
   - Once `curr` becomes `null` (past the last node), log `listValues`.

---

## 2. JavaScript Implementation

```javascript
print() {
  if (this.isEmpty()) {
    console.log('List is empty');
  } else {
    let curr = this.head;
    let listValues = '';
    while (curr) {
      listValues += `${curr.value} `;
      curr = curr.next;
    }
    console.log(listValues);
  }
}
```

### Example Usage (with `prepend`)

```javascript
const list = new LinkedList();
list.print();      // List is empty
list.prepend(10);
list.print();      // 10
list.prepend(20);
list.prepend(30);
list.print();      // 30 20 10
```

---

## 3. Big-O Complexity

- **Time Complexity:** **$O(n)$** (Linear) — must visit every node from `head` to `null`.
