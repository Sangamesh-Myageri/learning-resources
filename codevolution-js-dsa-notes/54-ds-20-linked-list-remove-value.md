# Video 54 (DS 20): Linked List Remove Value

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Data Structures - 20 - Linked List Remove Value](https://www.youtube.com/watch?v=RgrIXX3E2mY)
- **Duration:** 11:40

---

## 1. Three Scenarios for `removeValue(value)`

Removes the **first node** containing `value` and returns `value` (or `null` if not found):

1. **Empty list (`this.isEmpty()`):** Return `null`.
2. **Value is in the head node (`this.head.value === value`):**
   - Point `this.head = this.head.next`, decrement `this.size--`, and return `value`.
3. **Value is in a subsequent node (or absent):**
   - Start `let prev = this.head`.
   - Advance `while (prev.next && prev.next.value !== value)` using `prev = prev.next`.
   - If `prev.next` exists: `const removedNode = prev.next`, `prev.next = removedNode.next`, `this.size--`, return `value`.
   - Else (reached the end without finding `value`): return `null`.

---

## 2. JavaScript Implementation

```javascript
removeValue(value) {
  if (this.isEmpty()) {
    return null;
  }
  if (this.head.value === value) {
    this.head = this.head.next;
    this.size--;
    return value;
  } else {
    let prev = this.head;
    while (prev.next && prev.next.value !== value) {
      prev = prev.next;
    }
    if (prev.next) {
      const removedNode = prev.next;
      prev.next = removedNode.next;
      this.size--;
      return value;
    }
    return null;
  }
}
```

---

## 3. Big-O Complexity

- **Head removal:** **$O(1)$**
- **General case:** **$O(n)$** (may have to traverse up to the last node)
