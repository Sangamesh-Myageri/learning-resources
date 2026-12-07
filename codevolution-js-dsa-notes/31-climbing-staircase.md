# Video 31: Climbing Staircase

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Algorithms - 31 - Climbing Staircase](https://www.youtube.com/watch?v=jrY7eONLHZs)
- **Duration:** 3:10

---

## 1. Problem Statement

Given a staircase of `n` steps, count the number of **distinct ways** to climb to the top.

**Constraint:** At any time, you can climb either **1 step** or **2 steps**.

### Examples

| Steps (`n`) | Distinct Ways | Combinations |
| :--- | :--- | :--- |
| `1` | `1` | `(1)` |
| `2` | `2` | `(1, 1)`, `(2)` |
| `3` | `3` | `(1, 1, 1)`, `(1, 2)`, `(2, 1)` |
| `4` | `5` | `(1, 1, 1, 1)`, `(1, 1, 2)`, `(1, 2, 1)`, `(2, 1, 1)`, `(2, 2)` |

---

## 2. Idea Behind the Solution

From the constraint (you can only take `1` or `2` steps at a time):

- To reach step `n`, you can **only** arrive from step `n - 1` (by taking 1 step) or from step `n - 2` (by taking 2 steps).
- Therefore:
  $$\text{climbingStaircase}(n) = \text{climbingStaircase}(n - 1) + \text{climbingStaircase}(n - 2)$$
- This follows the exact same recurrence pattern as the **Fibonacci sequence**!
  - Base values: `1` step → `1` way; `2` steps → `2` ways.
  - `3` steps → `1 + 2 = 3` ways.
  - `4` steps → `2 + 3 = 5` ways.

*(The JavaScript implementation and Big-O analysis are covered in Video 32 — Climbing Staircase Solution.)*
