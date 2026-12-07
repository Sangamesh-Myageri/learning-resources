# Video 12: Recursive Fibonacci Sequence

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Algorithms - 12 - Recursive Fibonacci Sequence](https://www.youtube.com/watch?v=wZNxLwqxu00)
- **Duration:** 8:44

---

## 1. Problem Statement

Given a number `n`, find the **`n`th element** of the Fibonacci sequence.

*(Note: Unlike Video 7, which returned an array of the first `n` elements, this problem returns only the single number at 0-based index `n`.)*

### Examples

| Input | Output | Explanation |
| :--- | :--- | :--- |
| `recursiveFibonacci(0)` | `0` | 0th element (base case) |
| `recursiveFibonacci(1)` | `1` | 1st element (base case) |
| `recursiveFibonacci(6)` | `8` | Sequence: `0, 1, 1, 2, 3, 5, 8` (index `6` is `8`) |

---

## 2. Recursive Breakdown

1. **Break into smaller subproblems:** Since each Fibonacci number is the sum of the two preceding ones:
   $$F(n) = F(n - 1) + F(n - 2)$$
   For example, $F(2) = F(1) + F(0) = 1 + 0 = 1$.
2. **Identify the base case:** From the definition, $F(0) = 0$ and $F(1) = 1$. In code, if `n < 2`, return `n`.

---

## 3. JavaScript Implementation

```javascript
function recursiveFibonacci(n) {
  if (n < 2) {
    return n;
  }
  return recursiveFibonacci(n - 1) + recursiveFibonacci(n - 2);
}

console.log(recursiveFibonacci(0)); // 0
console.log(recursiveFibonacci(1)); // 1
console.log(recursiveFibonacci(6)); // 8
```

---

## 4. Call Tree & Growth Pattern (`n = 7`)

Each call branches into **two** recursive calls until reaching the base cases (`n < 2`):

- Level 0: `F(7)` → **1** call
- Level 1: `F(6)`, `F(5)` → **2** calls ($2^1$)
- Level 2: `F(5)`, `F(4)`, `F(4)`, `F(3)` → **4** calls ($2^2$)
- Level 3: **8** calls ($2^3$)
- ...continuing `16, 32, 64, ...` up to $2^n$.

---

## 5. Big-O Complexity Analysis

| Approach | Time Complexity | Notes |
| :--- | :--- | :--- |
| **Iterative Fibonacci (Video 7)** | **$O(n)$** (Linear) | Much faster and optimal |
| **Recursive Fibonacci** | **$O(2^n)$** (Exponential) | Very poor performance as `n` grows; recalculates the same subproblems repeatedly |

---

## 6. Interview Quick Reference

- **Key takeaway:** Recursion is **not** a good solution for Fibonacci without optimization (like memoization), because $O(2^n)$ is terrible compared to the iterative $O(n)$ solution.
- **Why learn it?** It is a classic example for understanding how recursive call trees work and why you must analyze recursive time complexity.
