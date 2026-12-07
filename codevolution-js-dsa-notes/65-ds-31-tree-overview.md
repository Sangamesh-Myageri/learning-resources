# Video 65 (DS 31): Tree Overview

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Data Structures - 31 - Tree Overview](https://www.youtube.com/watch?v=c-LEpmYikFY)
- **Duration:** 5:39

---

## 1. What is a Tree?

A **Tree** is a **hierarchical, non-linear** data structure consisting of **nodes** connected by **edges**, with **no loops or cycles**.

- **Why non-linear?** Searching in linear structures (arrays, linked lists, stacks, queues) scales with dataset size; trees enable much quicker and easier access.
- **Real-world applications:** File systems (directory structure), Family/Org trees, the **DOM**, chatbots, and **Abstract Syntax Trees (ASTs)**.

---

## 2. Essential Tree Terminology

| Term | Definition |
| :--- | :--- |
| **Parent / Child** | Immediate predecessor / immediate successor of a node |
| **Root Node** | Topmost node where the tree originates (has no parent) |
| **Leaf Node** | A node with **no** child nodes |
| **Siblings** | Nodes that share the same parent |
| **Ancestor** | A parent's parent (or higher) above a node |
| **Path** | Sequence of nodes and edges from one node to another |
| **Distance** | Number of edges along the shortest path between two nodes |
| **Degree of a Node** | Total number of child nodes it has |
| **Degree of a Tree** | Maximum degree of any node in the tree |
| **Depth of a Node** | Number of edges from the **root** to that node (root depth = `0`) |
| **Height of a Node** | Number of edges from the **deepest leaf** up to that node |
| **Height of a Tree** | Height of the **root** node |

---

## 3. Interview Focus

Interviews rarely ask for a generic tree—they almost always focus on **Binary Search Trees (BSTs)**, covered next.
