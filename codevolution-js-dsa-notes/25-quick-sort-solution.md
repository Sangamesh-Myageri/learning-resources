# Video 25: Quick Sort Solution

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Algorithms - 25 - Quick Sort Solution](https://www.youtube.com/watch?v=lWLTHsQnHDI)
- **Duration:** 5:35

---

## 1. Step-by-Step Implementation Logic

1. **Base case:** `if (arr.length < 2) return arr` — arrays with 0 or 1 element are already sorted.
2. **Choose pivot:** `let pivot = arr[arr.length - 1]` (last element).
3. **Partition:** Create `left = []` and `right = []`. Loop `i = 0` to `arr.length - 2` (`i < arr.length - 1`):
   - If `arr[i] < pivot`, push to `left`.
   - Else, push to `right`.
4. **Recurse & combine:** `return [...quickSort(left), pivot, ...quickSort(right)]`.

---

## 2. JavaScript Implementation

```javascript
function quickSort(arr) {
  if (arr.length < 2) {
    return arr;
  }
  let pivot = arr[arr.length - 1];
  let left = [];
  let right = [];
  for (let i = 0; i < arr.length - 1; i++) {
    if (arr[i] < pivot) {
      left.push(arr[i]);
    } else {
      right.push(arr[i]);
    }
  }
  return [...quickSort(left), pivot, ...quickSort(right)];
}

const arr = [8, 20, -2, 4, -6];
console.log(quickSort(arr)); // [-6, -2, 4, 8, 20]
```

---

## 3. Big-O Complexity Analysis

| Case | Time Complexity | Reason |
| :--- | :--- | :--- |
| **Worst Case** | **$O(n^2)$** | Occurs when the array is **already sorted** (picking the last element creates one empty subarray and one of size `n - 1` every time). |
| **Average Case** | **$O(n \log n)$** | Recursively divides the array ($\log n$ levels) and partitions with a `for` loop ($O(n)$ per level). |
| **Space Complexity** | **$O(n)$** (this version) | Allocates `left` and `right` arrays at each recursive step (an in-place partition version exists using $O(\log n)$ stack space). |

---

## 4. Interview Quick Reference

- **Why is Quick Sort popular despite $O(n^2)$ worst case?** Its average case is $O(n \log n)$, and it rarely hits the worst case in practice (especially with randomized or median pivots).
- **Space trade-off:** This implementation returns a **new** sorted array using extra memory; mention that in-place partitioning (Lomuto/Hoare) avoids creating `left`/`right` arrays if space is constrained.
