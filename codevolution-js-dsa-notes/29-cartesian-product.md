# Video 29: Cartesian Product

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Algorithms - 29 - Cartesian Product](https://www.youtube.com/watch?v=C2HuBFYgyM8)
- **Duration:** 1:58

---

## 1. Problem Statement

Given two finite, non-empty sets, find their **Cartesian Product**.

### What is the Cartesian Product?

In mathematics (set theory), the **Cartesian product** of two sets $A$ and $B$, denoted $A \times B$, is the set of all ordered pairs $(a, b)$ where $a \in A$ and $b \in B$.

In JavaScript, each set is represented as an array.

### Examples

| Set `A` | Set `B` | Output ($A \times B$) |
| :--- | :--- | :--- |
| `[1, 2]` | `[3, 4]` | `[[1, 3], [1, 4], [2, 3], [2, 4]]` |
| `[1, 2]` | `[3, 4, 5]` | `[[1, 3], [1, 4], [1, 5], [2, 3], [2, 4], [2, 5]]` |

---

## 2. Idea Behind the Solution

- Traverse the first array and, for each element, pair it with every element in the second array.
- *(The JavaScript implementation and Big-O analysis are covered in Video 30 — Cartesian Product Solution.)*
