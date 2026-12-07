# Video 8: Factorial of a Number

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Algorithms - 8 - Factorial of a Number](https://www.youtube.com/watch?v=vAgzuS3u6W0)
- **Duration:** 4:42

---

## 1. Problem Statement

Given an integer `n`, find the factorial of that integer.

### What is the Factorial of a Number?

In mathematics, the **factorial** of a non-negative integer `n`, denoted $n!$, is the product of all positive integers less than or equal to `n`.

- By definition, the factorial of `0` is **`1`** ($0! = 1$).
- Factorial of `1` is **`1`** ($1! = 1$).

### Examples

| Input | Calculation | Output |
| :--- | :--- | :--- |
| `factorial(0)` | Base definition | `1` |
| `factorial(1)` | Base definition | `1` |
| `factorial(4)` | `4 * 3 * 2 * 1` | `24` |
| `factorial(5)` | `5 * 4 * 3 * 2 * 1` | `120` |

---

## 2. Step-by-Step Explanation

1. **Function signature:** Define `function factorial(n)` where `n` is the non-negative integer.
2. **Initialize `result`:** Since both `factorial(0)` and `factorial(1)` equal `1`, initialize `let result = 1`.
3. **Loop from `2` to `n`:** If `n > 1`, multiply `result` by every integer from `2` up to `n` (starting at `2` because multiplying by `1` has no effect):
   - Loop condition: `for (let i = 2; i <= n; i++)`
   - Update: `result = result * i`
4. **Return `result`:** Once the loop ends, return `result`. (If `n` is `0` or `1`, the loop does not execute and `1` is returned immediately.)

---

## 3. JavaScript Implementation

```javascript
function factorial(n) {
  let result = 1;
  for (let i = 2; i <= n; i++) {
    result = result * i;
  }
  return result;
}

console.log(factorial(0)); // 1
console.log(factorial(1)); // 1
console.log(factorial(5)); // 120
```

---

## 4. Dry Run / Execution Trace (`n = 5`)

| Step | `i` | Condition (`i <= 5`) | Calculation (`result * i`) | `result` |
| :--- | :--- | :--- | :--- | :--- |
| Init | — | — | Initialized to `1` | `1` |
| Iter 1 | `2` | `2 <= 5` (true) | `1 * 2` | `2` |
| Iter 2 | `3` | `3 <= 5` (true) | `2 * 3` | `6` |
| Iter 3 | `4` | `4 <= 5` (true) | `6 * 4` | `24` |
| Iter 4 | `5` | `5 <= 5` (true) | `24 * 5` | `120` |
| Exit | `6` | `6 <= 5` (false) | Loop ends, returns `result` | **`120`** |

---

## 5. Big-O Complexity Analysis

| Metric | Complexity | Reason |
| :--- | :--- | :--- |
| **Time Complexity** | **$O(n)$** (Linear) | Contains a single `for` loop that runs `n - 1` times. As `n` increases, the loop body executes proportionally more times. |
| **Space Complexity** | **$O(1)$** (Constant) | Only uses a fixed `result` variable regardless of `n`. |

---

## 6. Interview Quick Reference

- **Loop bounds:** Remember to use `i <= n` (inclusive), unlike Fibonacci where `i < n` was used.
- **Follow-up:** Interviewers often follow this up by asking for a **recursive** version (covered in Video 13).
