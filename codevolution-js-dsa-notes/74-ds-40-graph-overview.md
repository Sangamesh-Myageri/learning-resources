# Video 74 (DS 40): Graph Overview

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Data Structures - 40 - Graph Overview](https://www.youtube.com/watch?v=bLtm94mvfjE)
- **Duration:** 3:23

---

## 1. What is a Graph?

A **Graph** is a **non-linear** data structure consisting of a finite number of **vertices (nodes)** connected by **edges**. Unlike trees, graphs have **no hierarchy** and no single fixed reading order. *(In fact, a tree is a special type of graph.)*

---

## 2. Directed vs. Undirected Graphs

| Type | Edges | Traversal |
| :--- | :--- | :--- |
| **Directed Graph** | Edges have a **direction** (arrows) | Can only traverse in the arrow's direction (e.g., `A → B → C`, not `C → B → A`) |
| **Undirected Graph** | Edges are **bi-directional** (no arrows) | Can traverse in either direction (`A ↔ B ↔ C`) |

### Other Graph Variations

Graphs can also have vertices with no edges, multiple edges between nodes, **cycles**, **self-loops**, **disconnected** components, and **weighted edges** (representing traversal cost).

---

## 3. Real-World Applications

1. **Google Maps / Navigation:** Cities as vertices, roads as edges.
2. **Social Networks (Facebook, Instagram, LinkedIn):** Users as vertices, connections as edges (mutual friends, recommendations).
