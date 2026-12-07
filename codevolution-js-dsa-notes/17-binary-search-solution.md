# Video 17: Binary Search Solution

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Algorithms - 17 - Binary Search Solution](https://www.youtube.com/watch?v=75jGy1xAhhs)
- **Duration:** 8:22

---

## 1. Step-by-Step Approach (Two Pointers)

To track the active search range without slicing the array, use two index pointers:

1. **Initialize pointers:**
   - `let leftIndex = 0` (points to the first element)
   - `let rightIndex = arr.length - 1` (points to the last element)
2. **Loop while search space is non-empty:** `while (leftIndex <= rightIndex)`
3. **Find the middle index:** `let middleIndex = Math.floor((leftIndex + rightIndex) / 2)` (`Math.floor` handles odd sums by rounding down to a valid integer index).
4. **Compare target with `arr[middleIndex]`:**
   - If `target === arr[middleIndex]`, return `middleIndex`.
   - If `target < arr[middleIndex]`, narrow to the left half: `rightIndex = middleIndex - 1`.
   - Else (`target > arr[middleIndex]`), narrow to the right half: `leftIndex = middleIndex + 1`.
5. **Not found:** If the `while` loop ends (`leftIndex > rightIndex`), return `-1`.

---

## 2. JavaScript Implementation

```javascript
function binarySearch(arr, target) {
  let leftIndex = 0;
  let rightIndex = arr.length - 1;

  while (leftIndex <= rightIndex) {
    let middleIndex = Math.floor((leftIndex + rightIndex) / 2);
    if (target === arr[middleIndex]) {
      return middleIndex;
    }
    if (target < arr[middleIndex]) {
      rightIndex = middleIndex - 1;
    } else {
      leftIndex = middleIndex + 1;
    }
  }
  return -1;
}

console.log(binarySearch([-5, 2, 4, 6, 10], 10)); // 4
console.log(binarySearch([-5, 2, 4, 6, 10], 6));  // 3
console.log(binarySearch([-5, 2, 4, 6, 10], 20)); // -1
```

---

## 3. Dry Run (`arr = [-5, 2, 4, 6, 10]`, `target = 6`)

| Iteration | `leftIndex` | `rightIndex` | `middleIndex` | `arr[middleIndex]` | Comparison | Update |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `0` | `4` | `Math.floor((0 + 4) / 2) = 2` | `4` | `6 > 4` | `leftIndex = 2 + 1 = 3` |
| 2 | `3` | `4` | `Math.floor((3 + 4) / 2) = 3` | `6` | `6 === 6` | Return **`3`** |

---

## 4. Big-O Complexity Analysis

| Metric | Complexity | Reason |
| :--- | :--- | :--- |
| **Time Complexity** | **$O(\log n)$** (Logarithmic) | Although there is a `while` loop, the input search space is **reduced by half** in every iteration. |
| **Space Complexity** | **$O(1)$** (Constant) | Only uses three pointer/index variables (`leftIndex`, `rightIndex`, `middleIndex`). |

---

## 5. Interview Quick Reference

- **Common bug to avoid:** Always use `leftIndex <= rightIndex` (not `<`), otherwise you miss the single-element case when `leftIndex === rightIndex`.
- **Overflow note (bonus for interviews):** In languages with fixed-size integers, `leftIndex + Math.floor((rightIndex - leftIndex) / 2)` avoids integer overflow.
