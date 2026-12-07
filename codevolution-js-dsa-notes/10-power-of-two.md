# Video 10: Power of Two

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Algorithms - 10 - Power of Two](https://www.youtube.com/watch?v=SZRG1bmDlx8)
- **Duration:** 8:53

---

## 1. Problem Statement

Given a positive integer `n`, determine if the number is a power of 2 or not.

An integer is a **power of 2** if there exists an integer $x$ such that:

$$n = 2^x$$

### Examples

| Input | Output | Explanation |
| :--- | :--- | :--- |
| `isPowerOfTwo(1)` | `true` | $2^0 = 1$ |
| `isPowerOfTwo(2)` | `true` | $2^1 = 2$ |
| `isPowerOfTwo(5)` | `false` | No integer $x$ satisfies $2^x = 5$ |

---

## 2. Approach 1: Repeated Division — $O(\log n)$

### Pseudocode Logic (Example: `n = 8` vs. `n = 5`)

- Repeatedly divide `n` by `2` while `n > 1`:
  - `8` → `4` → `2` → `1` (remainder is `0` at every step, reaches `1` → **`true`**).
  - If at any step `n % 2 !== 0` (e.g., `5 % 2 = 1`), return **`false`** immediately.

### JavaScript Implementation

```javascript
function isPowerOfTwo(n) {
  if (n < 1) {
    return false;
  }
  while (n > 1) {
    if (n % 2 !== 0) {
      return false;
    }
    n = n / 2;
  }
  return true;
}

console.log(isPowerOfTwo(1)); // true
console.log(isPowerOfTwo(2)); // true
console.log(isPowerOfTwo(5)); // false
```

### Dry Run (`n = 8` vs. `n = 5`)

| Input | Iteration | `n > 1` | `n % 2 !== 0` | Next `n = n / 2` | Result |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `8` | 1 | `8 > 1` (true) | `8 % 2 === 0` | `4` | Continue |
| `8` | 2 | `4 > 1` (true) | `4 % 2 === 0` | `2` | Continue |
| `8` | 3 | `2 > 1` (true) | `2 % 2 === 0` | `1` | Continue |
| `8` | Exit | `1 > 1` (false) | — | — | **`true`** |
| `5` | 1 | `5 > 1` (true) | `5 % 2 === 1` (`!== 0`) | — | **`false`** |

### Why Time Complexity is $O(\log n)$ (Not $O(n)$)

Even though there is a `while` loop, in every iteration **`n` is reduced by half** (`n = n / 2`). When input size halves on each step, the time complexity is **$O(\log n)$**.

---

## 3. Approach 2: Bitwise Optimization — $O(1)$

### How It Works

In binary, any power of 2 has a single `1` bit followed by `0`s, while `n - 1` flips that bit to `0` and all trailing bits to `1`. Performing a **bitwise AND (`&`)** between `n` and `n - 1` always produces `0` for powers of 2:

| `n` (Decimal) | `n` (Binary) | `n - 1` (Binary) | `n & (n - 1)` | Power of 2? |
| :--- | :--- | :--- | :--- | :--- |
| `1` | `0001` | `0000` | `0000` (`0`) | **Yes (`true`)** |
| `2` | `0010` | `0001` | `0000` (`0`) | **Yes (`true`)** |
| `3` | `0011` | `0010` | `0010` (`2`) | No (`false`) |
| `4` | `0100` | `0011` | `0000` (`0`) | **Yes (`true`)** |
| `5` | `0101` | `0100` | `0100` (`4`) | No (`false`) |

### JavaScript Implementation (Bitwise)

```javascript
function isPowerOfTwoBitwise(n) {
  if (n < 1) {
    return false;
  }
  return (n & (n - 1)) === 0;
}

console.log(isPowerOfTwoBitwise(1)); // true
console.log(isPowerOfTwoBitwise(2)); // true
console.log(isPowerOfTwoBitwise(5)); // false
```

---

## 4. Big-O Complexity Comparison

| Version | Time Complexity | Space Complexity | Notes |
| :--- | :--- | :--- | :--- |
| **Repeated Division** | **$O(\log n)$** | **$O(1)$** | Intuitive; halves `n` each iteration |
| **Bitwise (`n & (n - 1)`)** | **$O(1)$** | **$O(1)$** | Optimal one-liner; executes in constant time regardless of `n` |

---

## 5. Interview Quick Reference

- **Best impression in interviews:** Present the $O(\log n)$ division solution first so your logic is crystal clear, then offer the $O(1)$ `n & (n - 1) === 0` bitwise trick as an optimization.
- **Don't forget `n < 1`:** Without `if (n < 1) return false;`, `0 & (-1)` would evaluate to `0` and falsely return `true`.
