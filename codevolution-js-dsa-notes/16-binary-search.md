# Video 16: Binary Search

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Algorithms - 16 - Binary Search](https://www.youtube.com/watch?v=oVj5ZvZd-cU)
- **Duration:** 4:21

---

## 1. Problem Statement

Given a **sorted** array of `n` elements and a target element `t`, find the **index** of `t` in the array. Return **`-1`** if the target element is not found.

> **Important Prerequisite:** Binary search **only works on a sorted array**. If your array is unsorted, either use Linear Search or sort the array first.

### Examples (`arr = [-5, 2, 4, 6, 10]`)

| Target `t` | Output | Explanation |
| :--- | :--- | :--- |
| `10` | `4` | `10` is at index `4` |
| `6` | `3` | `6` is at index `3` |
| `20` | `-1` | `20` is not present in the array |

---

## 2. Binary Search Pseudocode

1. If the array is empty, return `-1` (element cannot be found).
2. If the array has elements, find the **middle element** in the array.
3. If `target === middleElement`, return the **middle element index**.
4. If `target < middleElement`, binary search the **left half** of the array (discard the right half).
5. If `target > middleElement`, binary search the **right half** of the array (discard the left half).

---

## 3. Visual Walkthrough (`arr = [-5, 2, 4, 6, 10]`, `target = 6`)

| Step | Search Range | Middle Element | Comparison | Next Action |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `[-5, 2, 4, 6, 10]` | `4` (index `2`) | `6 > 4` | Discard left half; search right half `[6, 10]` |
| 2 | `[6, 10]` | `6` (index `3`)* | `6 === 6` | Target found! Return index **`3`** |

*\*When there are two items in a subarray, the first item is chosen as the middle item (via `Math.floor`).*

---

## 4. Interview Quick Reference

- **Core idea:** Every comparison eliminates **half** of the remaining search space using the middle element as a pivot.
- *(The JavaScript implementation and Big-O analysis are covered in the next video: Video 17 — Binary Search Solution.)*
