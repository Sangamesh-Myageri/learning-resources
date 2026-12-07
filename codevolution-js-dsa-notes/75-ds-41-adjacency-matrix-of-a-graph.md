# Video 75 (DS 41): Adjacency Matrix of a Graph

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Data Structures - 41 - Adjacency Matrix of a Graph](https://www.youtube.com/watch?v=Gqwt45cHyoQ)
- **Duration:** 3:32

---

## 1. What is an Adjacency Matrix?

An **Adjacency Matrix** is a **2D array** of size $V \times V$ (where $V$ is the number of vertices in the graph).
- Each row and column represents a vertex.
- `matrix[i][j] === 1` means an edge connects vertex `i` and vertex `j`.
- `matrix[i][j] === 0` means no edge exists.

---

## 2. JavaScript Example (Undirected Graph: `A — B — C`)

```javascript
// Indices: 0 = A, 1 = B, 2 = C
const matrix = [
  [0, 1, 0], // A connected to B
  [1, 0, 1], // B connected to A and C
  [0, 1, 0], // C connected to B
];

console.log(matrix[0][1]); // 1 (A -> B exists)
console.log(matrix[1][2]); // 1 (B -> C exists)
console.log(matrix[0][0]); // 0 (no self-loop on A)
```
