# Video 79 (DS 45): Graph Remove Edge and Vertex

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Data Structures - 45 - Graph Remove Edge and Vertex](https://www.youtube.com/watch?v=75JAn8ejI_I)
- **Duration:** 4:07

---

## 1. Methods Implemented

- **`removeEdge(vertex1, vertex2)`:** Deletes `vertex2` from `vertex1`'s `Set` and `vertex1` from `vertex2`'s `Set` using `Set.prototype.delete()`.
- **`removeVertex(vertex)`:**
  1. If `!this.adjacencyList[vertex]`, return immediately.
  2. Loop through every `adjacentVertex` in `this.adjacencyList[vertex]` and call `this.removeEdge(vertex, adjacentVertex)`.
  3. Delete the vertex key itself: `delete this.adjacencyList[vertex]`.

---

## 2. JavaScript Implementation

```javascript
removeEdge(vertex1, vertex2) {
  this.adjacencyList[vertex1].delete(vertex2);
  this.adjacencyList[vertex2].delete(vertex1);
}

removeVertex(vertex) {
  if (!this.adjacencyList[vertex]) {
    return;
  }
  for (let adjacentVertex of this.adjacencyList[vertex]) {
    this.removeEdge(vertex, adjacentVertex);
  }
  delete this.adjacencyList[vertex];
}

graph.removeVertex('B');
graph.display();
// A ->
// C ->
```

---

## 3. Big-O Complexity

- `addVertex`, `addEdge`, `hasEdge`, `removeEdge`: **$O(1)$** (constant time with `Set`).
- `removeVertex`: **$O(E_{\text{adjacent}})$** — depends on the number of adjacent vertices/edges connected to that vertex.
