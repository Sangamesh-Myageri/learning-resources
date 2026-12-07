# Video 20: Bubble Sort

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Algorithms - 20 - Bubble Sort](https://www.youtube.com/watch?v=gqMjdM8FsrE)
- **Duration:** 4:47

---

## 1. Problem Statement

Given an array of integers, sort the array (ascending or descending; ascending order is used in this course).

### Example

- **Input:** `[-6, 20, 8, -2, 4]`
- **Expected Output:** `[-6, -2, 4, 8, 20]`

> **Note:** Bubble sort is a poor sorting algorithm in real-world production use. It is taught primarily for **interviews** and as a **stepping stone** to understanding more efficient sorting algorithms.

---

## 2. Core Idea Behind Bubble Sort

1. Compare **adjacent elements** in the array and **swap** their positions if they are not in the intended order.
2. Repeat this process as you step through every element in the array.
3. Once you complete a full pass through the entire array with **no swaps**, the array is sorted.

*Why it's called "Bubble Sort":* In each pass, the largest unsorted number "bubbles" up to the top (end) of the array (`20` in pass 1, `8` in pass 2, and so on).

---

## 3. Step-by-Step Visual Walkthrough (`[-6, 20, 8, -2, 4]`)

### Pass 1 (Swaps occur → repeat)

| Pair Compared | In Order? | Action | Array After Step |
| :--- | :--- | :--- | :--- |
| `-6` and `20` | Yes (`-6 < 20`) | No swap | `[-6, 20, 8, -2, 4]` |
| `20` and `8` | No (`20 > 8`) | Swap `20` and `8` | `[-6, 8, 20, -2, 4]` |
| `20` and `-2` | No (`20 > -2`) | Swap `20` and `-2` | `[-6, 8, -2, 20, 4]` |
| `20` and `4` | No (`20 > 4`) | Swap `20` and `4` | `[-6, 8, -2, 4, 20]` |

### Pass 2 (Swaps occur → repeat)

| Pair Compared | In Order? | Action | Array After Step |
| :--- | :--- | :--- | :--- |
| `-6` and `8` | Yes | No swap | `[-6, 8, -2, 4, 20]` |
| `8` and `-2` | No (`8 > -2`) | Swap `8` and `-2` | `[-6, -2, 8, 4, 20]` |
| `8` and `4` | No (`8 > 4`) | Swap `8` and `4` | `[-6, -2, 4, 8, 20]` |
| `8` and `20` | Yes | No swap | `[-6, -2, 4, 8, 20]` |

### Pass 3 (No swaps → sorted!)

| Pair Compared | In Order? | Action |
| :--- | :--- | :--- |
| `-6` and `-2` | Yes | No swap |
| `-2` and `4` | Yes | No swap |
| `4` and `8` | Yes | No swap |
| `8` and `20` | Yes | No swap |

Zero swaps occurred in Pass 3, so the algorithm stops and the array is **`[-6, -2, 4, 8, 20]`**.

---

## 4. Interview Quick Reference

- **Stopping condition:** Track whether a swap happened during a pass (e.g., a `swapped` boolean). As soon as a pass finishes with zero swaps, the array is sorted.
- *(The JavaScript implementation and Big-O analysis are covered in the next video: Video 21 — Bubble Sort Solution.)*
