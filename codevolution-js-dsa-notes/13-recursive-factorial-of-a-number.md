# Video 13: Recursive Factorial of a Number

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Algorithms - 13 - Recursive Factorial of a Number](https://www.youtube.com/watch?v=o5XweHW-H4Y)
- **Duration:** 6:46

---

## 1. Problem Statement

Given an integer `n`, find the factorial of that integer ($n!$) using **recursion**.

### Examples

| Input | Output | Explanation |
| :--- | :--- | :--- |
| `recursiveFactorial(0)` | `1` | $0! = 1$ (base case) |
| `recursiveFactorial(1)` | `1` | $1! = 1$ |
| `recursiveFactorial(5)` | `120` | $5 \times 4 \times 3 \times 2 \times 1 = 120$ |

---

## 2. Recursive Breakdown

Notice the repeating pattern in factorials:

- $5! = 5 \times 4 \times 3 \times 2 \times 1 = 5 \times 4!$
- $4! = 4 \times 3!$
- $3! = 3 \times 2!$
- $2! = 2 \times 1!$
- $1! = 1 \times 0!$

1. **Recursive relation:** $n! = n \times (n - 1)!$
2. **Base case:** $0! = 1$ (when `n === 0`, return `1`).

---

## 3. JavaScript Implementation

```javascript
function recursiveFactorial(n) {
  if (n === 0) {
    return 1;
  }
  return n * recursiveFactorial(n - 1);
}

console.log(recursiveFactorial(0)); // 1
console.log(recursiveFactorial(1)); // 1
console.log(recursiveFactorial(5)); // 120
```

---

## 4. Dry Run / Call Stack Trace (`n = 5`)

| Call | Evaluates | Waits For | Return Value |
| :--- | :--- | :--- | :--- |
| `recursiveFactorial(5)` | `5 * recursiveFactorial(4)` | `recursiveFactorial(4)` = `24` | `5 * 24` = **`120`** |
| `recursiveFactorial(4)` | `4 * recursiveFactorial(3)` | `recursiveFactorial(3)` = `6` | `4 * 6` = `24` |
| `recursiveFactorial(3)` | `3 * recursiveFactorial(2)` | `recursiveFactorial(2)` = `2` | `3 * 2` = `6` |
| `recursiveFactorial(2)` | `2 * recursiveFactorial(1)` | `recursiveFactorial(1)` = `1` | `2 * 1` = `2` |
| `recursiveFactorial(1)` | `1 * recursiveFactorial(0)` | `recursiveFactorial(0)` = `1` | `1 * 1` = `1` |
| `recursiveFactorial(0)` | Base case `n === 0` | — | `1` |

---

## 5. Big-O Complexity Analysis

| Metric | Complexity | Reason |
| :--- | :--- | :--- |
| **Time Complexity** | **$O(n)$** (Linear) | For input `n`, the function is called `n + 1` times (e.g., `n = 5` makes 5 recursive steps down to `0`). Execution grows linearly with `n`. |
| **Space Complexity** | **$O(n)$** (Linear) | Each recursive call adds a frame to the call stack until `n === 0`. |

---

## 6. Interview Quick Reference

- Unlike Recursive Fibonacci ($O(2^n)$), **Recursive Factorial is $O(n)$ time** because each call only makes **one** recursive call (`n - 1`), not two.
- **Iterative vs. Recursive:** Iterative factorial (Video 8) has the same $O(n)$ time complexity but uses $O(1)$ space instead of $O(n)$ call-stack space.
