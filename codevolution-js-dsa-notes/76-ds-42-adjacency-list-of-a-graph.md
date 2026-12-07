# Video 76 (DS 42): Adjacency List of a Graph

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Data Structures - 42 - Adjacency List of a Graph](https://www.youtube.com/watch?v=O7BtCGkkPBY)
- **Duration:** 3:19

---

## 1. What is an Adjacency List?

In an **Adjacency List**, vertices are stored in a map-like structure (e.g., a JavaScript Object), and each vertex maps to a list (array or `Set`) of its adjacent vertices.

```javascript
const adjacencyList = {
  A: ['B'],
  B: ['A', 'C'],
  C: ['B'],
};

console.log(adjacencyList['A']); // ['B']
console.log(adjacencyList['B']); // ['A', 'C']
console.log(adjacencyList['C']); // ['B']
```

---

## 2. Adjacency List vs. Adjacency Matrix

| Aspect | Adjacency List | Adjacency Matrix |
| :--- | :--- | :--- |
| **Storage efficiency** | Stores **only existing edges** (more space-efficient) | Stores $V \times V$ cells even for missing edges |
| **Insert / Find adjacent nodes** | **$O(1)$** | **$O(n)$** |
| **Extra edge data (weights)** | Easy to store alongside edges | Must be stored externally |

Because of these advantages, the Graph class in Videos 77–79 uses an **Adjacency List**.
