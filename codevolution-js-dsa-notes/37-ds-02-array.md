# Video 37 (DS 2): Array

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Data Structures - 2 - Array](https://www.youtube.com/watch?v=txjmvEPlAtU)
- **Duration:** 7:08

---

## 1. Characteristics of JavaScript Arrays

1. Holds a **collection of values**.
2. Can contain a **mix of different data types** (strings, booleans, numbers, objects) in the same array.
3. **Resizable:** No need to declare a fixed size beforehand.
4. **Zero-indexed** and **maintains insertion order** (first element at `0`, last at `arr.length - 1`).
5. **Iterable:** Can be looped over using `for...of`.

---

## 2. Code Examples

```javascript
const arr = [1, 2, 3, 'Vishwas'];

console.log(arr[0]); // 1 (access by index)

arr.push(4);         // Add to end -> [1, 2, 3, 'Vishwas', 4]
arr.unshift(0);      // Add to beginning -> [0, 1, 2, 3, 'Vishwas', 4]
arr.pop();           // Remove from end -> [0, 1, 2, 3, 'Vishwas']
arr.shift();         // Remove from beginning -> [1, 2, 3, 'Vishwas']

for (const item of arr) {
  console.log(item);
}
```

Other important built-in methods to review: `map`, `filter`, `reduce`, `concat`, `slice`, `splice`.

---

## 3. Big-O Time Complexity of Array Operations

| Operation / Method | Time Complexity | Reason |
| :--- | :--- | :--- |
| **Insert / Remove at end** (`push`, `pop`) | **$O(1)$** | No re-indexing needed |
| **Insert / Remove at start** (`unshift`, `shift`) | **$O(n)$** | Must reset the index of every remaining element |
| **Access** (`arr[i]`) | **$O(1)$** | Direct index lookup |
| **Search** | **$O(n)$** | Element may be at the end |
| `concat`, `slice`, `splice` | **$O(n)$** | Copies or shifts elements |
| `forEach`, `map`, `filter`, `reduce` | **$O(n)$** | Iterates over every element |

---

## 4. Interview Quick Reference

- **Hidden quadratic trap:** Putting a `for` loop inside `.forEach()`, `.map()`, or `.filter()` results in **$O(n^2)$** time complexity.
