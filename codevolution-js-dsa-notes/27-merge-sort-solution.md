# Video 27: Merge Sort Solution

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Algorithms - 27 - Merge Sort Solution](https://www.youtube.com/watch?v=wXZyuJqNk9U)
- **Duration:** 7:20

---

## 1. Step-by-Step Implementation Logic

### Part 1: `mergeSort(arr)` (Divide)

1. **Base case:** `if (arr.length < 2) return arr`.
2. **Split at middle:** `const mid = Math.floor(arr.length / 2)`.
   - `leftArr = arr.slice(0, mid)` (up to, not including `mid`)
   - `rightArr = arr.slice(mid)` (`mid` to end)
3. **Recurse and merge:** `return merge(mergeSort(leftArr), mergeSort(rightArr))`.

### Part 2: `merge(leftArr, rightArr)` (Conquer)

1. Create `const sortedArr = []`.
2. `while (leftArr.length && rightArr.length)`:
   - Compare `leftArr[0] <= rightArr[0]`.
   - Push the smaller element into `sortedArr` using `.shift()` (which also removes it from its array).
3. Concatenate any leftover elements: `return [...sortedArr, ...leftArr, ...rightArr]` (order matters: `sortedArr` first, then whichever array still has elements).

---

## 2. JavaScript Implementation

```javascript
function mergeSort(arr) {
  if (arr.length < 2) {
    return arr;
  }
  const mid = Math.floor(arr.length / 2);
  const leftArr = arr.slice(0, mid);
  const rightArr = arr.slice(mid);
  return merge(mergeSort(leftArr), mergeSort(rightArr));
}

function merge(leftArr, rightArr) {
  const sortedArr = [];
  while (leftArr.length && rightArr.length) {
    if (leftArr[0] <= rightArr[0]) {
      sortedArr.push(leftArr.shift());
    } else {
      sortedArr.push(rightArr.shift());
    }
  }
  return [...sortedArr, ...leftArr, ...rightArr];
}

const arr = [8, 20, -2, 4, -6];
console.log(mergeSort(arr)); // [-6, -2, 4, 8, 20]
```

---

## 3. Big-O Complexity Analysis

| Metric | Complexity | Reason |
| :--- | :--- | :--- |
| **Time Complexity** | **$O(n \log n)$** | Dividing the array in half recursively is $O(\log n)$, and merging with a `while` loop is $O(n)$ per level → $O(n \log n)$ combined. |
| **Space Complexity** | **$O(n)$** | Creates temporary subarrays (`leftArr`, `rightArr`, `sortedArr`). |

---

## 4. Interview Quick Reference

- **Consistency:** Unlike Quick Sort, Merge Sort guarantees **$O(n \log n)$ even in the worst case**, making it one of the best general-purpose sorting complexities.
- **Note on `.shift()`:** In JavaScript, `arr.shift()` is $O(n)$, so for strict $O(n \log n)$ in performance-critical interviews, you can mention using two index pointers (`i`, `j`) inside `merge` instead of `.shift()`.
