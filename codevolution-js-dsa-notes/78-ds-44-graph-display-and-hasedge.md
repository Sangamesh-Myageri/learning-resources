# Video 78 (DS 44): Graph Display and HasEdge

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Data Structure - 44 - Graph Display and HasEdge](https://www.youtube.com/watch?v=TQ1LlaRHaow)
- **Duration:** 4:11

---

## 1. Methods Implemented

- **`display()`:** Iterates over `this.adjacencyList` using `for...in` and logs `vertex -> [...this.adjacencyList[vertex]]` (spreading the `Set` into an array).
- **`hasEdge(vertex1, vertex2)`:** Uses `Set.prototype.has()` to verify both `vertex1` has `vertex2` **and** `vertex2` has `vertex1`.

---

## 2. JavaScript Implementation

```javascript
display() {
  for (let vertex in this.adjacencyList) {
    console.log(vertex + ' -> ' + [...this.adjacencyList[vertex]]);
  }
}

hasEdge(vertex1, vertex2) {
  return (
    this.adjacencyList[vertex1].has(vertex2) &&
    this.adjacencyList[vertex2].has(vertex1)
  );
}

graph.display();
// A -> B
// B -> A,C
// C -> B

console.log(graph.hasEdge('A', 'B')); // true
console.log(graph.hasEdge('A', 'C')); // false
```
