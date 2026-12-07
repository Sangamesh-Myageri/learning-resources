# Video 30: Cartesian Product Solution

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Algorithms - 30 - Cartesian Product Solution](https://www.youtube.com/watch?v=XPpnW-WsDmQ)
- **Duration:** 4:03

---

## 1. Step-by-Step Implementation Logic

1. **Function signature:** `function cartesianProduct(arr1, arr2)`.
2. **Initialize `const result = []`** to hold the ordered pairs.
3. **Nested `for` loops:**
   - Outer loop iterates `i` over `arr1`.
   - Inner loop iterates `j` over `arr2`.
   - Push `[arr1[i], arr2[j]]` into `result`.
4. **Return `result`**.

---

## 2. JavaScript Implementation

```javascript
function cartesianProduct(arr1, arr2) {
  const result = [];
  for (let i = 0; i < arr1.length; i++) {
    for (let j = 0; j < arr2.length; j++) {
      result.push([arr1[i], arr2[j]]);
    }
  }
  return result;
}

const arr1 = [1, 2];
const arr2 = [3, 4, 5];
console.log(cartesianProduct(arr1, arr2));
// [[1, 3], [1, 4], [1, 5], [2, 3], [2, 4], [2, 5]]
```

---

## 3. Big-O Complexity Analysis

| Metric | Complexity | Reason |
| :--- | :--- | :--- |
| **Time Complexity** | **$O(m \times n)$** | The two arrays can have **different lengths** (`m = arr1.length`, `n = arr2.length`). It is only $O(n^2)$ if both arrays happen to have the same length. |
| **Space Complexity** | **$O(m \times n)$** | Stores `m * n` pairs in `result`. |

---

## 4. Interview Quick Reference

- **Common trap:** Seeing two nested `for` loops and automatically saying $O(n^2)$. Always check if the loops iterate over **two independent inputs**—if so, express complexity in terms of both input sizes ($O(m \cdot n)$).
