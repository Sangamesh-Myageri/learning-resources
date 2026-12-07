# Video 77 (DS 43): Graph Add Vertex and Edge

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Data Structures - 43 - Graph Add Vertex and Edge](https://www.youtube.com/watch?v=Yy7T4bLhqUg)
- **Duration:** 5:33

---

## 1. Design

- Store `this.adjacencyList = {}`.
- Use a **`Set`** (instead of an array) for each vertex's neighbors for better performance and automatic duplicate prevention.
- **`addVertex(vertex)`:** If `vertex` is not in `this.adjacencyList`, initialize `this.adjacencyList[vertex] = new Set()`.
- **`addEdge(vertex1, vertex2)`:**
  - Ensure both vertices exist (calling `addVertex` if missing).
  - Add `vertex2` to `vertex1`'s `Set`, and `vertex1` to `vertex2`'s `Set` (since the graph is **undirected**).

---

## 2. JavaScript Implementation

```javascript
class Graph {
  constructor() {
    this.adjacencyList = {};
  }

  addVertex(vertex) {
    if (!this.adjacencyList[vertex]) {
      this.adjacencyList[vertex] = new Set();
    }
  }

  addEdge(vertex1, vertex2) {
    if (!this.adjacencyList[vertex1]) {
      this.addVertex(vertex1);
    }
    if (!this.adjacencyList[vertex2]) {
      this.addVertex(vertex2);
    }
    this.adjacencyList[vertex1].add(vertex2);
    this.adjacencyList[vertex2].add(vertex1);
  }
}

const graph = new Graph();
graph.addVertex('A');
graph.addVertex('B');
graph.addVertex('C');

graph.addEdge('A', 'B');
graph.addEdge('B', 'C');
```
