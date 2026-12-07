# Video 55 (DS 21): Linked List Search

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Data Structures - 21 - Linked List Search](https://www.youtube.com/watch?v=ZRIJuAIGJ4M)
- **Duration:** 5:42

---

## 1. Step-by-Step Logic (`search(value)`)

Returns the **0-based index** of the first node with `value`, or **`-1`** if not found:

1. If `this.isEmpty()`, return `-1`.
2. Initialize `let i = 0` and `let curr = this.head`.
3. `while (curr)`:
   - If `curr.value === value`, return `i`.
   - Otherwise, `curr = curr.next` and `i++`.
4. If the loop exits (`curr === null`), return `-1`.

---

## 2. JavaScript Implementation

```javascript
search(value) {
  if (this.isEmpty()) {
    return -1;
  }
  let i = 0;
  let curr = this.head;
  while (curr) {
    if (curr.value === value) {
      return i;
    }
    curr = curr.next;
    i++;
  }
  return -1;
}

// Assuming list: 20 -> 30 -> 40 -> 10
console.log(list.search(20)); // 0
console.log(list.search(40)); // 2
console.log(list.search(60)); // -1
```

---

## 3. Big-O Complexity

- **Time Complexity:** **$O(n)$** (Linear)
- **Space Complexity:** **$O(1)$** (Constant)
