# Video 18: Recursive Binary Search

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Algorithms - 18 - Recursive Binary Search](https://www.youtube.com/watch?v=EFXWgZJZqL8)
- **Duration:** 8:55

---

## 1. Problem Statement

Given a **sorted** array of `n` elements and a target element `t`, find the **index** of `t` in the array using **recursion**. Return **`-1`** if the target element is not found.

---

## 2. Recursive Design (Helper Function Pattern)

Because the recursive calls need `leftIndex` and `rightIndex` to track the current subarray bounds, `recursiveBinarySearch(arr, target)` delegates to a helper function `search(arr, target, leftIndex, rightIndex)`:

- **Initial call:** `search(arr, target, 0, arr.length - 1)`
- **Base cases:**
  1. If `leftIndex > rightIndex`: no elements left to search → return `-1`.
  2. Calculate `middleIndex = Math.floor((leftIndex + rightIndex) / 2)`. If `target === arr[middleIndex]` → return `middleIndex`.
- **Recursive cases:**
  1. If `target < arr[middleIndex]` → `return search(arr, target, leftIndex, middleIndex - 1)` (left half).
  2. Else → `return search(arr, target, middleIndex + 1, rightIndex)` (right half).

---

## 3. JavaScript Implementation

```javascript
function recursiveBinarySearch(arr, target) {
  return search(arr, target, 0, arr.length - 1);
}

function search(arr, target, leftIndex, rightIndex) {
  if (leftIndex > rightIndex) {
    return -1;
  }

  let middleIndex = Math.floor((leftIndex + rightIndex) / 2);
  if (target === arr[middleIndex]) {
    return middleIndex;
  }

  if (target < arr[middleIndex]) {
    return search(arr, target, leftIndex, middleIndex - 1);
  } else {
    return search(arr, target, middleIndex + 1, rightIndex);
  }
}

console.log(recursiveBinarySearch([-5, 2, 4, 6, 10], 10)); // 4
console.log(recursiveBinarySearch([-5, 2, 4, 6, 10], 6));  // 3
console.log(recursiveBinarySearch([-5, 2, 4, 6, 10], 20)); // -1
```

---

## 4. Dry Run (`arr = [-5, 2, 4, 6, 10]`, `target = 10`)

| Call | `leftIndex` | `rightIndex` | `middleIndex` | `arr[middleIndex]` | Action |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `search(arr, 10, 0, 4)` | `0` | `4` | `2` | `4` | `10 > 4` → `search(arr, 10, 3, 4)` |
| `search(arr, 10, 3, 4)` | `3` | `4` | `3` | `6` | `10 > 6` → `search(arr, 10, 4, 4)` |
| `search(arr, 10, 4, 4)` | `4` | `4` | `4` | `10` | `10 === 10` → Return **`4`** |

---

## 5. Big-O Complexity Analysis

| Metric | Complexity | Reason |
| :--- | :--- | :--- |
| **Time Complexity** | **$O(\log n)$** (Logarithmic) | There are no loops, but each recursive call to `search` halves the remaining input range. |
| **Space Complexity** | **$O(\log n)$** (Logarithmic) | Each recursive call adds a frame to the call stack (up to $\log_2 n$ frames). |

---

## 6. Interview Quick Reference

- **Common mistake:** Forgetting the `return` keyword before the recursive `search(...)` calls—without `return`, the outer call returns `undefined`.
- **Iterative vs. Recursive:** Both have $O(\log n)$ time complexity, but iterative Binary Search (Video 17) is slightly better in memory ($O(1)$ vs. $O(\log n)$ call stack).
