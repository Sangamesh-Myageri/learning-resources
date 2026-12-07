# Video 11: Recursion

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Algorithms - 11 - Recursion](https://www.youtube.com/watch?v=Oz4Y4psjG7w)
- **Duration:** 3:42

---

## 1. What is Recursion?

**Recursion** is a problem-solving technique where the solution depends on solutions to **smaller instances of the same problem**.

In technical terms, **recursion is when a function calls itself**.

### Why Use Recursion?

Recursion is a great technique to simplify your solution whenever you find yourself breaking down a problem into smaller versions of the exact same problem.

---

## 2. Real-World Analogy: Counting Students in a College

Suppose you ask a college Principal: *"How many students are in your college?"*

1. **Principal:** Total students = students under **Professor A (Science)** + **Professor B (Commerce)**.
2. **Professors:**
   - Professor A: Total = students under **Teacher A + Teacher B**.
   - Professor B: Total = students under **Teacher C + Teacher D**.
3. **Teachers (Lowest Level):** Each teacher counts their own students and reports back up to their Professor.
4. **Return Upward:** Professors sum the counts and report back to the Principal, who returns the total.

At every level, the problem is the exact same (*"find the number of students"*), just on a smaller group until it reaches the simplest level.

---

## 3. Essential Points to Remember About Recursion

1. **Every recursive solution needs a base case:** A **base case** is a condition that terminates the recursion. Without a base case, the function enters an infinite loop and crashes your program (stack overflow).
2. **Simpler code does not always mean faster code:** A recursive solution can be **far slower** than an iterative solution (as demonstrated with Recursive Fibonacci in Video 12).
3. **Expect a learning curve:** Recursion is not immediately intuitive for most people (e.g., classic problems like Tower of Hanoi). Practicing on simpler problems like Fibonacci and Factorial and tracing them on paper helps build the mental model.

---

## 4. Interview Quick Reference

- **Two-step mental checklist for any recursive problem:**
  1. **Break down the problem** into smaller versions of the same problem (recursive case).
  2. **Identify the base case** to stop the recursion.
