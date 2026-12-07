# Video 21: Bubble Sort Solution

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Algorithms - 21 - Bubble Sort Solution](https://www.youtube.com/watch?v=xdCgW2a3r_Q)
- **Duration:** 6:32

---

## 1. Step-by-Step Implementation Logic

1. **Function signature:** Define `function bubbleSort(arr)` (sorts the array in-place in ascending order).
2. **Track swaps with a `do...while` loop:** We must pass through the array **at least once** to check whether it is already sorted, making a `do...while` loop ideal.
3. **Initialize `swapped = false`** at the start of each `do...while` iteration.
4. **Inner `for` loop (`0` to `arr.length - 1`):**
   - Stop at `i < arr.length - 1` because we compare `arr[i]` with `arr[i + 1]` (there is no element after the last index).
   - If `arr[i] > arr[i + 1]`, swap them using a `temp` variable and set `swapped = true`.
5. **Repeat condition:** `while (swapped)` — if any swap happened during the pass, repeat; if zero swaps happened, exit because the array is sorted.

---

## 2. JavaScript Implementation

```javascript
function bubbleSort(arr) {
  let swapped;
  do {
    swapped = false;
    for (let i = 0; i < arr.length - 1; i++) {
      if (arr[i] > arr[i + 1]) {
        let temp = arr[i];
        arr[i] = arr[i + 1];
        arr[i + 1] = temp;
        swapped = true;
      }
    }
  } while (swapped);
}

const arr = [8, 20, -2, 4, -6];
bubbleSort(arr);
console.log(arr); // [-6, -2, 4, 8, 20]
```

---

## 3. Big-O Complexity Analysis

| Metric | Complexity | Reason |
| :--- | :--- | :--- |
| **Time Complexity** | **$O(n^2)$** (Quadratic) | A `for` loop is nested inside a `do...while` loop. As the array size grows, comparisons grow quadratically. |
| **Space Complexity** | **$O(1)$** (Constant) | Sorts the array **in-place** using only `swapped` and `temp`. |

---

## 4. Interview Quick Reference

- **Best-case note:** Because of the `swapped` flag, an already-sorted array finishes in a single pass ($O(n)$), while the worst/average case remains $O(n^2)$.
- **In-place:** Mutates the original array directly without allocating a new array.
