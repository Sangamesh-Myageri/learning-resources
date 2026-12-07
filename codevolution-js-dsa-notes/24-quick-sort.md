# Video 24: Quick Sort

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Algorithms - 24 - Quick Sort](https://www.youtube.com/watch?v=ceqwscS_muA)
- **Duration:** 4:17

---

## 1. Problem Statement

Given an array of integers, sort the array in ascending order.

- **Example Input:** `[-6, 20, 8, -2, 4]`
- **Expected Output:** `[-6, -2, 4, 8, 20]`

---

## 2. Core Idea Behind Quick Sort

1. **Pick a pivot element:** You can choose the first element, last element, a random element, or the median. *(This course picks the **last element** as the pivot.)*
2. **Partition around the pivot:** Traverse the remaining elements (`0` to `length - 2`):
   - Put everything **smaller** than the pivot into a `left` array.
   - Put everything **greater** than the pivot into a `right` array.
3. **Recurse:** Repeat the process for `left` and `right` subarrays until a subarray has length `< 2` (an array of length `0` or `1` is already sorted).
4. **Concatenate:** Combine `[...quickSort(left), pivot, ...quickSort(right)]`.

---

## 3. Visual Walkthrough (`[-6, 20, 8, -2, 4]`)

1. **Initial array:** `[-6, 20, 8, -2, 4]` → Pivot = **`4`**
   - `left` (`< 4`): `[-6, -2]`
   - `right` (`> 4`): `[20, 8]`
2. **Recurse on `left` (`[-6, -2]`):** Pivot = **`-2`**
   - `left`: `[-6]` (base case, length 1)
   - `right`: `[]` (base case, length 0)
   - Combine: `[-6, -2]`
3. **Recurse on `right` (`[20, 8]`):** Pivot = **`8`**? Wait: in `[-6, 20, 8, -2, 4]`, `right` is `[20, 8]` if pushed in order, or `[8, 20]` if `8` came before `20` — in the video's slide `right` is `[8, 20]` with Pivot = **`20`**:
   - `left`: `[8]` (base case)
   - `right`: `[]` (base case)
   - Combine: `[8, 20]`
4. **Final merge at root (`pivot = 4`):**
   - `[-6, -2]` + `[4]` + `[8, 20]` = **`[-6, -2, 4, 8, 20]`**

---

## 4. Interview Quick Reference

- **Design paradigm:** Divide and Conquer + Recursion.
- *(The JavaScript implementation and Big-O analysis are covered in Video 25 — Quick Sort Solution.)*
