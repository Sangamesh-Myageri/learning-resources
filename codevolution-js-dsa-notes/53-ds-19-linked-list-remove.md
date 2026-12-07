# Video 53 (DS 19): Linked List Remove

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Data Structures - 19 - Linked List Remove](https://www.youtube.com/watch?v=D_kWagEfcx8)
- **Duration:** 10:01

---

## 1. Three Scenarios for `removeFrom(index)`

1. **Invalid index (`index < 0 || index >= this.size`):** Return `null`.
2. **`index === 0` (Remove head):**
   - Save `removedNode = this.head`.
   - Move `this.head = this.head.next` (if only 1 node existed, `head` becomes `null`).
3. **`index > 0` (Remove middle/end):**
   - Start `let prev = this.head` and advance `index - 1` steps to reach the node before `index`.
   - Set `removedNode = prev.next`.
   - Bypass `removedNode`: `prev.next = removedNode.next`.
4. **Decrement `this.size--`** and return `removedNode.value`.

---

## 2. JavaScript Implementation

```javascript
removeFrom(index) {
  if (index < 0 || index >= this.size) {
    return null;
  }
  let removedNode;
  if (index === 0) {
    removedNode = this.head;
    this.head = this.head.next;
  } else {
    let prev = this.head;
    for (let i = 0; i < index - 1; i++) {
      prev = prev.next;
    }
    removedNode = prev.next;
    prev.next = removedNode.next;
  }
  this.size--;
  return removedNode.value;
}
```

---

## 3. Big-O Complexity

- **Remove from head (`index === 0`):** **$O(1)$**
- **Remove from middle/end (`index > 0`):** **$O(n)$**
