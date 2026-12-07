# Video 4: Big-O Notation

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Algorithms - 4 - Big-O Notation](https://www.youtube.com/watch?v=3yUuo7TqMW8)
- **Duration:** 10:33

---

## 1. What is Big-O Notation?

**Big-O notation** describes the worst-case complexity of an algorithm using **algebraic terms**.

### Two Important Characteristics

1. **Expressed in terms of the input:** Complexity is written as a function of input size $n$.
2. **Focuses on the bigger picture:** Drops minor/less dominant terms and constants that become insignificant as $n$ grows very large.

---

## 2. Counting Statements: Summation Example

**Problem:** Find the sum of the first $n$ natural numbers (e.g., `summation(4)` returns `1 + 2 + 3 + 4 = 10`).

### Approach 1: Using a `for` Loop — $O(n)$

```javascript
function summation(n) {
  let sum = 0; // Executed 1 time
  for (let i = 1; i <= n; i++) {
    sum += i; // Executed n times
  }
  return sum; // Executed 1 time
}
```

#### Statement Execution Count

| Input $n$ | `let sum = 0` | `sum += i` | `return sum` | Total Steps |
| :--- | :--- | :--- | :--- | :--- |
| $n = 4$ | 1 | 4 | 1 | $4 + 2 = 6$ |
| $n = 10$ | 1 | 10 | 1 | $10 + 2 = 12$ |
| $n = 1,000,000$ | 1 | 1,000,000 | 1 | $1,000,000 + 2$ |
| General $n$ | 1 | $n$ | 1 | **$n + 2$** |

- As $n$ grows to $100,000,000$, the `+ 2` is insignificant and dropped.
- Therefore, the worst-case time complexity is **$O(n)$ (Linear Time Complexity)** — as $n$ increases, execution time increases linearly.

### Approach 2: Mathematical Formula — $O(1)$

```javascript
function summation(n) {
  return (n * (n + 1)) / 2; // Executed 1 time regardless of n
}
```

- Irrespective of how large $n$ is, the calculation executes **once**.
- Time complexity is **$O(1)$ (Constant Time Complexity)**.

---

## 3. Big-O Rules of Thumb (Cheat Sheet)

Instead of counting every line manually, use these practical patterns:

| Pattern in Code | Time Complexity | Name | Notes |
| :--- | :--- | :--- | :--- |
| No loops / direct calculation | **$O(1)$** | Constant | Independent of input size |
| Single loop over input | **$O(n)$** | Linear | Worst case iterates over all $n$ elements |
| Two nested loops | **$O(n^2)$** | Quadratic | e.g., $3n^2 + 5n + 1 \rightarrow O(n^2)$ (drop less dominant terms) |
| Three nested loops | **$O(n^3)$** | Cubic | Very slow for large inputs |
| Input size halved each step | **$O(\log n)$** | Logarithmic | e.g., Binary Search |

> **Complexities to avoid when possible:** $O(2^n)$ (exponential) and $O(n!)$ (factorial) grow extremely fast and perform poorly on even moderate inputs.

---

## 4. Space Complexity Basics

The same Big-O principles apply to memory usage:

| Space Complexity | Name | Description |
| :--- | :--- | :--- |
| **$O(1)$** | Constant | Extra memory does not depend on input size (e.g., in-place sorting) |
| **$O(n)$** | Linear | Extra memory grows proportionally with input size $n$ |
| **$O(\log n)$** | Logarithmic | Extra memory grows, but much slower than $n$ |

> **Tip:** While $O(n^2)$ time complexity is sometimes acceptable, **$O(n^2)$ space complexity should generally be avoided**.

---

## 5. Key Mindset Takeaways

1. Multiple algorithms exist for the same problem—always understand the constraints before picking one.
2. Modern JavaScript features can simplify syntax, so two valid implementations of the same algorithm may look slightly different.
3. In real-world work, prioritize **readable, maintainable code** unless a function is a performance bottleneck called thousands of times per minute.
