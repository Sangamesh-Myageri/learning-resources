# Video 23: Insertion Sort Solution

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Algorithms - 23 - Insertion Sort Solution](https://www.youtube.com/watch?v=OxUF23k7IcM)
- **Duration:** 6:43

---

## 1. Step-by-Step Implementation Logic

1. **Outer `for` loop (`i = 1` to `arr.length - 1`):** Index `0` is assumed sorted, so traverse the unsorted part starting at index `1`.
2. **Store `numberToInsert = arr[i]`:** Keep a copy of the current element so shifting doesn't overwrite it.
3. **Initialize `j = i - 1`:** `j` points to the rightmost index of the sorted part.
4. **Inner `while` loop (`j >= 0 && arr[j] > numberToInsert`):**
   - Shift the larger sorted element one step right: `arr[j + 1] = arr[j]`.
   - Decrement `j = j - 1` to check the next sorted element to the left.
5. **Insert:** Once the `while` loop exits, `j` points to the element smaller than `numberToInsert` (or `-1`), so place `arr[j + 1] = numberToInsert`.

---

## 2. JavaScript Implementation

```javascript
function insertionSort(arr) {
  for (let i = 1; i < arr.length; i++) {
    let numberToInsert = arr[i];
    let j = i - 1;
    while (j >= 0 && arr[j] > numberToInsert) {
      arr[j + 1] = arr[j];
      j = j - 1;
    }
    arr[j + 1] = numberToInsert;
  }
}

const arr = [8, 20, -2, 4, -6];
insertionSort(arr);
console.log(arr); // [-6, -2, 4, 8, 20]
```

---

## 3. Big-O Complexity Analysis

| Metric | Complexity | Reason |
| :--- | :--- | :--- |
| **Time Complexity** | **$O(n^2)$** (Quadratic) | A `while` loop nested inside a `for` loop. In the worst case (reverse-sorted array), every element shifts all preceding elements. |
| **Space Complexity** | **$O(1)$** (Constant) | Sorts the array **in-place** using only `numberToInsert` and `j`. |

---

## 4. Interview Quick Reference

- **Why `j + 1`?** Because the `while` loop decrements `j` one extra time before failing the condition, so the correct insertion slot is always `j + 1`.
- **Best case:** On an already-sorted array, the `while` condition fails immediately on every iteration, giving $O(n)$ best-case time.
