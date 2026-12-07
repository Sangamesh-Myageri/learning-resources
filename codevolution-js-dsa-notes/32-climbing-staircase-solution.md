# Video 32: Climbing Staircase Solution

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Algorithms - 32 - Climbing Staircase Solution](https://www.youtube.com/watch?v=ezWDYotcuek)
- **Duration:** 3:27

---

## 1. Step-by-Step Implementation Logic

1. **Function signature:** `function climbingStaircase(n)` where `n` is the number of steps.
2. **Initialize base array:** `const noOfWays = [1, 2]` (1 way for 1 step at index `0`, 2 ways for 2 steps at index `1`).
3. **Loop for `n > 2`:** Start at `let i = 2` up to `i <= n` (or `i < n` since index `n - 1` is returned):
   - `noOfWays[i] = noOfWays[i - 1] + noOfWays[i - 2]`.
4. **Return `noOfWays[n - 1]`:** Because steps start at `1` while arrays are 0-indexed, the answer for `n` steps is stored at `n - 1`.

---

## 2. JavaScript Implementation

```javascript
function climbingStaircase(n) {
  const noOfWays = [1, 2];
  for (let i = 2; i <= n; i++) {
    noOfWays[i] = noOfWays[i - 1] + noOfWays[i - 2];
  }
  return noOfWays[n - 1];
}

console.log(climbingStaircase(1)); // 1
console.log(climbingStaircase(2)); // 2
console.log(climbingStaircase(3)); // 3
console.log(climbingStaircase(4)); // 5
console.log(climbingStaircase(5)); // 8
```

---

## 3. Big-O Complexity Analysis

| Metric | Complexity | Reason |
| :--- | :--- | :--- |
| **Time Complexity** | **$O(n)$** (Linear) | Uses a single `for` loop up to `n`. |
| **Space Complexity** | **$O(n)$** (Linear) | Stores `noOfWays` array of size `n + 1` (can be optimized to $O(1)$ using two variables). |

---

## 4. Interview Quick Reference

- **Technique:** Iterative **Dynamic Programming** (tabulation) — avoids the $O(2^n)$ exponential blowup of naive recursion.
- **Follow-up optimization:** In an interview, you can mention reducing space to $O(1)$ by keeping just two variables (`prev1`, `prev2`) instead of the full `noOfWays` array.
