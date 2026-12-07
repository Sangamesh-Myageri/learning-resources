# Video 34: Tower of Hanoi Solution

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Algorithms - 34 - Tower of Hanoi Solution](https://www.youtube.com/watch?v=bLHxrvDvL_8)
- **Duration:** 7:00

---

## 1. Step-by-Step Implementation Logic

1. **Function signature:** `function towerOfHanoi(n, fromRod, toRod, usingRod)`.
2. **Base case (`n === 1`):** When there is only 1 disk, simply log `Move disk 1 from ${fromRod} to ${toRod}` and `return`.
3. **Recursive Step 1:** Move `n - 1` disks from `fromRod` to `usingRod` (using `toRod`):
   `towerOfHanoi(n - 1, fromRod, usingRod, toRod)`
4. **Move the `n`th disk:** Log `Move disk ${n} from ${fromRod} to ${toRod}`.
5. **Recursive Step 3:** Move `n - 1` disks from `usingRod` to `toRod` (using `fromRod`):
   `towerOfHanoi(n - 1, usingRod, toRod, fromRod)`

---

## 2. JavaScript Implementation

```javascript
function towerOfHanoi(n, fromRod, toRod, usingRod) {
  if (n === 1) {
    console.log(`Move disk 1 from ${fromRod} to ${toRod}`);
    return;
  }
  towerOfHanoi(n - 1, fromRod, usingRod, toRod);
  console.log(`Move disk ${n} from ${fromRod} to ${toRod}`);
  towerOfHanoi(n - 1, usingRod, toRod, fromRod);
}

towerOfHanoi(3, 'A', 'C', 'B');
```

### Console Output (`n = 3`)

```text
Move disk 1 from A to C
Move disk 2 from A to B
Move disk 1 from C to B
Move disk 3 from A to C
Move disk 1 from B to A
Move disk 2 from B to C
Move disk 1 from A to C
```

---

## 3. Big-O Complexity Analysis

Look at the number of move statements printed as `n` grows:

- `n = 1` → **1** move ($2^1 - 1$)
- `n = 2` → **3** moves ($2^2 - 1$)
- `n = 3` → **7** moves ($2^3 - 1$)

General formula: $2^n - 1$ statements, which approximates to **$O(2^n)$**.

| Metric | Complexity | Reason |
| :--- | :--- | :--- |
| **Time Complexity** | **$O(2^n)$** (Exponential) | Each call branches into two `n - 1` recursive calls ($2^n - 1$ total moves). |
| **Space Complexity** | **$O(n)$** (Linear) | Maximum recursion depth on the call stack is `n`. |

---

## 4. Interview Quick Reference

- **Master Theorem note:** For formal derivation of recursive time complexities, look up the **Master Theorem**.
- **Key takeaway:** Tower of Hanoi is a classic example of how **recursion** turns a tricky multi-step puzzle into ~8 lines of clean code.
