# Video 22: Insertion Sort

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Algorithms - 22 - Insertion Sort](https://www.youtube.com/watch?v=Wu_mDUIsTVE)
- **Duration:** 5:48

---

## 1. Problem Statement

Given an array of integers, sort the array in ascending order.

- **Example Input:** `[-6, 20, 8, -2, 4]`
- **Expected Output:** `[-6, -2, 4, 8, 20]`

---

## 2. Core Idea Behind Insertion Sort

1. Virtually split the array into a **sorted part** and an **unsorted part**.
2. Assume the **first element** is already sorted (a 1-element list is always sorted) and the remaining elements are unsorted.
3. Pick the next element from the unsorted part (`numberToInsert` / `NTI`) and compare it with elements in the sorted part (`SE`) from right to left.
4. If the sorted element is **smaller** than `NTI`, stop and insert `NTI` to its right.
5. Otherwise, **shift** larger sorted elements one position to the right to make room, then insert `NTI` at the right index.
6. Repeat for all remaining unsorted elements.

---

## 3. Visual Walkthrough (`[-6, 20, 8, -2, 4]`)

| Step | `NTI` | Sorted Part Before | Comparisons & Shifts | Sorted Part After |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `20` | `[-6]` | Is `-6 > 20`? No → stays right of `-6` | `[-6, 20]` |
| 2 | `8` | `[-6, 20]` | `20 > 8` → shift `20` right; `-6 > 8`? No → insert `8` right of `-6` | `[-6, 8, 20]` |
| 3 | `-2` | `[-6, 8, 20]` | `20 > -2` (shift), `8 > -2` (shift), `-6 > -2`? No → insert `-2` right of `-6` | `[-6, -2, 8, 20]` |
| 4 | `4` | `[-6, -2, 8, 20]` | `20 > 4` (shift), `8 > 4` (shift), `-2 > 4`? No → insert `4` right of `-2` | `[-6, -2, 4, 8, 20]` |

---

## 4. Interview Quick Reference

- **Analogy:** Like sorting playing cards in your hand—pick one card at a time and slide larger cards right to insert it in order.
- *(The JavaScript implementation and Big-O analysis are covered in Video 23 — Insertion Sort Solution.)*
