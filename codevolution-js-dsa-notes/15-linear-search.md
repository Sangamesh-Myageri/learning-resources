# Video 15: Linear Search

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Algorithms - 15 - Linear Search](https://www.youtube.com/watch?v=EvRdNdOfRl8)
- **Duration:** 5:21

---

## 1. Problem Statement

Given an array of `n` elements and a target element `t`, find the **index** of `t` in the array. Return **`-1`** if the target element is not found.

### Examples (`arr = [-5, 2, 10, 4, 6]`)

| Target `t` | Output | Explanation |
| :--- | :--- | :--- |
| `10` | `2` | `10` is at index `2` |
| `6` | `4` | `6` is at index `4` |
| `20` | `-1` | `20` is not present in the array |

---

## 2. Pseudocode & Step-by-Step Explanation

1. Start at the **first element** in the array (index `0`) and move toward the last element.
2. At each element, check if `arr[i] === target`.
3. If it matches, return the current index `i`.
4. If the loop finishes without finding `target`, return `-1`.

*(Note: A basic `for` loop is used instead of `for...of` because we need to return the element's index.)*

---

## 3. JavaScript Implementation

```javascript
function linearSearch(arr, target) {
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] === target) {
      return i;
    }
  }
  return -1;
}

console.log(linearSearch([-5, 2, 10, 4, 6], 10)); // 2
console.log(linearSearch([-5, 2, 10, 4, 6], 6));  // 4
console.log(linearSearch([-5, 2, 10, 4, 6], 20)); // -1
```

---

## 4. Dry Run (`arr = [-5, 2, 10, 4, 6]`, `target = 10`)

| Iteration | `i` | `arr[i]` | `arr[i] === 10` | Action |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `0` | `-5` | `false` | Continue |
| 2 | `1` | `2` | `false` | Continue |
| 3 | `2` | `10` | `true` | Return **`2`** |

---

## 5. Big-O Complexity Analysis

| Metric | Complexity | Reason |
| :--- | :--- | :--- |
| **Time Complexity** | **$O(n)$** (Linear) | Contains a single `for` loop. In the worst case (element at the end or not present), it checks all `n` elements. |
| **Space Complexity** | **$O(1)$** (Constant) | Only uses the loop index variable `i`. |

---

## 6. Interview Quick Reference

- **Works on unsorted arrays:** Unlike Binary Search, Linear Search does **not** require the array to be sorted.
- **Built-in equivalent:** JavaScript's `arr.indexOf(target)` performs a linear search under the hood.
