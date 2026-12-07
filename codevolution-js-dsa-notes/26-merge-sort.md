# Video 26: Merge Sort

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Algorithms - 26 - Merge Sort](https://www.youtube.com/watch?v=qInXNtKaf4Q)
- **Duration:** 6:26

---

## 1. Problem Statement

Given an array of integers, sort the array in ascending order.

- **Example Input:** `[-6, 20, 8, -2, 4]`
- **Expected Output:** `[-6, -2, 4, 8, 20]`

---

## 2. Two-Part Idea Behind Merge Sort

1. **Divide:** Repeatedly split the array in half at the middle until every subarray contains **only 1 element** (an array of length 1 is sorted by definition).
2. **Merge:** Repeatedly merge pairs of sorted subarrays into new sorted subarrays until only **one** sorted array remains.

### How Merging Two Sorted Arrays Works

- Given `left` and `right` sorted arrays and an empty `temp` array:
  1. While both `left` and `right` are non-empty, compare their **first elements**.
  2. Remove the smaller first element and push it onto `temp`.
  3. Once one array becomes empty, append all remaining elements from the other array onto `temp`.

---

## 3. Visual Walkthrough (`[-6, 20, 8, -2, 4]`)

### Step 1: Divide

- `[-6, 20, 8, -2, 4]` → `[-6, 20]` and `[8, -2, 4]`
- `[-6, 20]` → `[-6]` and `[20]`
- `[8, -2, 4]` → `[8]` and `[-2, 4]` → `[8]`, `[-2]`, `[4]`

### Step 2: Merge

| Left | Right | Merged Result |
| :--- | :--- | :--- |
| `[-6]` | `[20]` | `[-6, 20]` |
| `[-2]` | `[4]` | `[-2, 4]` |
| `[8]` | `[-2, 4]` | `[-2, 4, 8]` |
| `[-6, 20]` | `[-2, 4, 8]` | **`[-6, -2, 4, 8, 20]`** |

---

## 4. Interview Quick Reference

- **Design paradigm:** Divide and Conquer.
- *(The JavaScript implementation and Big-O analysis are covered in Video 27 — Merge Sort Solution.)*
