# Video 7: Fibonacci Sequence

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Algorithms - 7 - Fibonacci Sequence](https://www.youtube.com/watch?v=tQjd29Rmo_A)
- **Duration:** 6:09

---

## 1. Problem Statement

Given a number `n`, find the first `n` elements of the Fibonacci sequence.

### What is the Fibonacci Sequence?

In mathematics, the **Fibonacci sequence** is a sequence in which each number is the sum of the two preceding ones. The first two numbers in the sequence are always `0` and `1`.

### Examples

| Input | Output | Explanation |
| :--- | :--- | :--- |
| `fibonacci(2)` | `[0, 1]` | First two base numbers |
| `fibonacci(3)` | `[0, 1, 1]` | 3rd number is `0 + 1 = 1` |
| `fibonacci(7)` | `[0, 1, 1, 2, 3, 5, 8]` | Each subsequent number is the sum of the previous two |

---

## 2. Step-by-Step Explanation

1. **Function signature:** Define `function fibonacci(n)` where `n` represents how many numbers from the sequence to return as an array.
2. **Initialize the base array:** Since the first two numbers are always `0` and `1`, initialize `const fib = [0, 1]`.
3. **Loop from index `2` to `n - 1`:** Indices `0` and `1` are already filled, so start a `for` loop at `let i = 2` and continue while `i < n`.
4. **Calculate each element:** In every iteration, set `fib[i] = fib[i - 1] + fib[i - 2]` (the sum of the two preceding elements).
5. **Return the result:** Once the loop completes, return `fib`.

---

## 3. JavaScript Implementation

```javascript
function fibonacci(n) {
  const fib = [0, 1];
  for (let i = 2; i < n; i++) {
    fib[i] = fib[i - 1] + fib[i - 2];
  }
  return fib;
}

console.log(fibonacci(2)); // [0, 1]
console.log(fibonacci(3)); // [0, 1, 1]
console.log(fibonacci(7)); // [0, 1, 1, 2, 3, 5, 8]
```

---

## 4. Dry Run / Execution Trace (`n = 5`)

Tracing `fibonacci(5)` step by step:

| Step | `i` | Condition (`i < 5`) | Calculation (`fib[i - 1] + fib[i - 2]`) | `fib` Array State |
| :--- | :--- | :--- | :--- | :--- |
| Init | — | — | Initialized with base values | `[0, 1]` |
| Iter 1 | `2` | `2 < 5` (true) | `fib[2] = fib[1] + fib[0]` → `1 + 0 = 1` | `[0, 1, 1]` |
| Iter 2 | `3` | `3 < 5` (true) | `fib[3] = fib[2] + fib[1]` → `1 + 1 = 2` | `[0, 1, 1, 2]` |
| Iter 3 | `4` | `4 < 5` (true) | `fib[4] = fib[3] + fib[2]` → `2 + 1 = 3` | `[0, 1, 1, 2, 3]` |
| Exit | `5` | `5 < 5` (false) | Loop ends, returns `fib` | **`[0, 1, 1, 2, 3]`** |

---

## 5. Big-O Complexity Analysis

| Metric | Complexity | Reason |
| :--- | :--- | :--- |
| **Time Complexity** | **$O(n)$** (Linear) | The function contains a single `for` loop. As `n` increases, the loop body executes proportionally more times. |
| **Space Complexity** | **$O(n)$** (Linear) | Stores an array `fib` of length `n`. |

---

## 6. Interview Quick Reference

- **Core Pattern:** Iterative dynamic programming (bottom-up array building) using the previous two stored values.
- **Note for Edge Cases:** The video's implementation assumes `n >= 2`. In an interview, mention handling `n === 0` (`[]`) or `n === 1` (`[0]`) if invalid/small inputs are possible.
