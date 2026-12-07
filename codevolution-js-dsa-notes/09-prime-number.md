# Video 9: Prime Number

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Algorithms - 9 - Prime Number](https://www.youtube.com/watch?v=cbHMQxOuIUw)
- **Duration:** 7:31

---

## 1. Problem Statement

Given a natural number `n`, determine if the number is prime or not.

### What is a Prime Number?

A **prime number** is a natural number **greater than 1** that is **not a product of two smaller natural numbers**.

### Examples

| Input | Output | Explanation |
| :--- | :--- | :--- |
| `isPrime(1)` | `false` | Prime numbers must be greater than `1` |
| `isPrime(5)` | `true` | Only expressible as `1 * 5` or `5 * 1` |
| `isPrime(4)` | `false` | Expressible as `2 * 2` |

---

## 2. Approach 1: Basic Solution — $O(n)$

### Step-by-Step Explanation

1. **Handle numbers less than 2:** If `n < 2`, return `false` immediately (covers `1`, `0`, and negative numbers).
2. **Loop from `2` to `n - 1`:** Check if any integer `i` divides `n` evenly. Start at `2` (every number is divisible by `1`) and stop at `i < n` (not `<= n`, because every number is divisible by itself).
3. **Check divisibility:** If `n % i === 0`, `n` is not prime—return `false` right away.
4. **Return `true`:** If the loop finishes without finding any divisor, `n` is prime.

### JavaScript Implementation (Basic)

```javascript
function isPrime(n) {
  if (n < 2) {
    return false;
  }
  for (let i = 2; i < n; i++) {
    if (n % i === 0) {
      return false;
    }
  }
  return true;
}

console.log(isPrime(1)); // false
console.log(isPrime(5)); // true
console.log(isPrime(4)); // false
```

---

## 3. Approach 2: Optimized Solution — $O(\sqrt{n})$

### Why We Can Stop at $\sqrt{n}$

Integers larger than $\sqrt{n}$ do **not** need to be checked. Whenever $n = a \times b$, **at least one of the two factors ($a$ or $b$) must be less than or equal to $\sqrt{n}$**:

- For $n = 24 = 4 \times 6$: $\sqrt{24} \approx 4.89$, and $4 \le 4.89$.
- For $n = 35 = 5 \times 7$: $\sqrt{35} \approx 5.91$, and $5 \le 5.91$.

Therefore, if `n` is composite (not prime), you are guaranteed to find a divisor at `i <= Math.sqrt(n)`.

### JavaScript Implementation (Optimized)

```javascript
function isPrime(n) {
  if (n < 2) {
    return false;
  }
  for (let i = 2; i <= Math.sqrt(n); i++) {
    if (n % i === 0) {
      return false;
    }
  }
  return true;
}

console.log(isPrime(1)); // false
console.log(isPrime(5)); // true
console.log(isPrime(4)); // false
```

---

## 4. Dry Run / Execution Trace (`n = 5`, Basic Approach)

| Step | Check | Result | Action |
| :--- | :--- | :--- | :--- |
| Guard | `5 < 2` | `false` | Proceed to loop |
| `i = 2` | `5 % 2 === 0` | `false` (remainder 1) | Continue |
| `i = 3` | `5 % 3 === 0` | `false` (remainder 2) | Continue |
| `i = 4` | `5 % 4 === 0` | `false` (remainder 1) | Continue |
| Exit | `5 < 5` | `false` | Loop ends → return **`true`** |

---

## 5. Big-O Complexity Comparison

| Version | Time Complexity | Space Complexity | Scaling Example |
| :--- | :--- | :--- | :--- |
| **Basic (`i < n`)** | **$O(n)$** | **$O(1)$** | `n = 10,000` → ~10,000 checks |
| **Optimized (`i <= Math.sqrt(n)`)** | **$O(\sqrt{n})$** | **$O(1)$** | `n = 10,000` → only 100 checks |

---

## 6. Interview Quick Reference

- **Always mention the $\sqrt{n}$ optimization:** Start with the $O(n)$ loop if needed, then immediately optimize the loop boundary to `i <= Math.sqrt(n)` to show $O(\sqrt{n})$ awareness.
- **Note the `<=`:** In the optimized version, `i <= Math.sqrt(n)` **must** be inclusive (e.g., for `n = 4`, $\sqrt{4} = 2$, so `i = 2` must be checked).
