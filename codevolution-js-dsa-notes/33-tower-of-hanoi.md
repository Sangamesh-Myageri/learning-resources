# Video 33: Tower of Hanoi

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Algorithms - 33 - Tower of Hanoi](https://www.youtube.com/watch?v=_dt773ImwFw)
- **Duration:** 3:27

---

## 1. Problem Statement

The **Tower of Hanoi** is a mathematical puzzle with **three rods** (`A`, `B`, `C`) and `n` disks of various diameters stacked on rod `A` in decreasing size (largest at the bottom, smallest at the top).

**Objective:** Move the entire stack of disks from rod `A` to rod `C`, obeying three rules:

1. Only **one disk** may be moved at a time.
2. Each move consists of taking the **upper (top) disk** from one of the stacks and placing it on top of another stack or an empty rod.
3. **No disk** may be placed on top of a **smaller** disk.

---

## 2. Recursive Pattern (3-Step Breakdown)

To move `n` disks from **`A` (`fromRod`)** to **`C` (`toRod`)** using **`B` (`usingRod`)**:

1. **Shift `n - 1` disks** from `A` to `B` (using `C`).
2. **Shift the last (largest) disk** from `A` to `C`.
3. **Shift `n - 1` disks** from `B` to `C` (using `A`).

### Walkthrough for `n = 2` Disks

1. Move smaller disk from `A` → `B` *(Step 1: `n - 1` disks from `A` to `B`)*.
2. Move larger disk from `A` → `C` *(Step 2: last disk from `A` to `C`)*.
3. Move smaller disk from `B` → `C` *(Step 3: `n - 1` disks from `B` to `C`)*.

### Walkthrough for `n = 3` Disks

- **Step 1 (move top 2 disks `A` → `B` using `C`):**
  1. Smallest `A` → `C`
  2. Medium `A` → `B`
  3. Smallest `C` → `B`
- **Step 2 (move largest disk `A` → `C`):**
  4. Largest `A` → `C`
- **Step 3 (move 2 disks `B` → `C` using `A`):**
  5. Smallest `B` → `A`
  6. Medium `B` → `C`
  7. Smallest `A` → `C`

*(The JavaScript implementation and Big-O analysis are covered in Video 34 — Tower of Hanoi Solution.)*
