# Video 3: Time and Space Complexity

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Algorithms - 3 - Time and Space Complexity](https://www.youtube.com/watch?v=Fo2Qnw5pMGo)
- **Duration:** 4:21

---

## 1. Why Not Measure Absolute Running Time?

In everyday life, performance is measured in absolute terms (e.g., running 100 meters in 12 seconds vs. 15 seconds). For algorithms, **absolute running time cannot be reliably predicted** because it depends on external factors:

- The programming language used
- The hardware/computer running the program
- Other programs running simultaneously
- The quality of the operating system

Instead, we evaluate an algorithm's performance **in terms of its input size**, making the analysis **machine-independent** and fair across different input scales.

---

## 2. Time Complexity vs. Space Complexity

| Metric | Definition | When to Prioritize |
| :--- | :--- | :--- |
| **Time Complexity** | Amount of **time** taken by an algorithm to run as a function of input size | When speed is critical and plenty of memory is available |
| **Space Complexity** | Amount of **memory** taken by an algorithm to run as a function of input size | When memory is constrained and slightly slower execution is acceptable |

> **Key Takeaway:** There is no single solution that works best in every situation. Knowing multiple algorithms for the same problem lets you choose the best fit for your time vs. memory constraints.

---

## 3. Asymptotic Notations

**Asymptotic notations** are mathematical tools used to represent time and space complexity:

| Notation | Name | Represents | Practical / Interview Focus |
| :--- | :--- | :--- | :--- |
| **$O$** | **Big-O Notation** | **Worst-case** complexity | **Primary focus** in practice and technical interviews |
| **$\Omega$** | **Big-Omega Notation** | **Best-case** complexity | Rarely used in interviews |
| **$\Theta$** | **Big-Theta Notation** | **Average-case** complexity | Rarely used in interviews |

### Practical Rule for Beginners

Focus on **Big-O (worst-case complexity)**. In real-world engineering and coding interviews, you are almost always asked: *"What is the Big-O (worst-case) complexity of the algorithm you just wrote?"*

---

## 4. Interview Quick Reference

- **Why input size over seconds?** Because wall-clock time varies by CPU, OS, and background load; growth rate relative to input size ($n$) is universal.
- **Time vs. Space trade-off:** You can often trade extra memory for faster execution (e.g., caching/hash maps) or save memory at the cost of more computation.
