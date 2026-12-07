# Video 39 (DS 4): Set

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Data Structures - 4 - Set](https://www.youtube.com/watch?v=vfPd6_H7W4Q)
- **Duration:** 4:34

---

## 1. Characteristics of JavaScript Sets

1. Holds a collection of **unique values** (duplicates are ignored).
2. Can contain a **mix of different data types** (strings, booleans, numbers, objects).
3. **Dynamically sized** (no fixed size declaration needed).
4. **Does not maintain insertion order** conceptually for indexed access (no index lookup like `set[0]`).
5. **Iterable:** Works with `for...of`.

### Set vs. Array

| Feature | Array | Set |
| :--- | :--- | :--- |
| **Duplicates** | Allowed | **Not allowed** (automatically ignored) |
| **Insertion order / Indexing** | Maintained (`arr[0]`) | No index-based access |
| **Search & Delete speed** | Slower ($O(n)$) | **Faster** |

---

## 2. Code Examples & Methods

```javascript
const set = new Set([1, 2, 3]);

set.add(4);               // Adds 4
set.add(4);               // Ignored (duplicate)
console.log(set.has(4));  // true (check existence)
set.delete(3);            // Removes 3
console.log(set.size);    // 3 (count of items)

for (const item of set) {
  console.log(item);      // 1, 2, 4
}

set.clear();              // Removes all values
```

---

## 3. Interview Quick Reference

- **Common interview uses:** Removing duplicates from an array (`[...new Set(arr)]`) and $O(1)$ membership checks (`set.has(val)`).
