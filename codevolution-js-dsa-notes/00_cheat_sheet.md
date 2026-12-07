# Big-O & Data Structures Interview Cheat Sheet

Quick-reference summary for the [JavaScript Algorithms and Data Structures](https://www.youtube.com/playlist?list=PLC3y8-rFHvwjPxNAKvZpdnsr41E0fCMMP) series by Codevolution.

## 1. Big-O Time Complexity Hierarchy (Best → Worst)

| Complexity | Name | Example | 
| ----- | ----- | ----- | 
| $O(1)$ | Constant | Direct array index access, object property lookup, `push`/`pop` | 
| $O(\log n)$ | Logarithmic | Binary Search, balanced BST search | 
| $O(\sqrt{n})$ | Square Root | Optimized Primality Test (`i <= Math.sqrt(n)`) | 
| $O(n)$ | Linear | Linear Search, single loop, `shift`/`unshift`, `map`/`filter`/`reduce` | 
| $O(n \log n)$ | Linearithmic | Merge Sort, Quick Sort (average case) | 
| $O(n^2)$ | Quadratic | Bubble Sort, Insertion Sort, nested loops over same array | 
| $O(2^n)$ | Exponential | Naive Recursive Fibonacci, Tower of Hanoi | 

## 2. Search Algorithms

| Algorithm | Prerequisite | Time (Worst) | Space | Notes | 
| ----- | ----- | ----- | ----- | ----- | 
| [Linear Search](https://www.google.com/search?q=https://github.com/Sangamesh-Myageri/learning-resources/blob/main/codevolution-js-dsa-notes/15-linear-search.md) | None | $O(n)$ | $O(1)$ | Works on unsorted arrays | 
| [Binary Search (Iterative)](https://www.google.com/search?q=https://github.com/Sangamesh-Myageri/learning-resources/blob/main/codevolution-js-dsa-notes/17-binary-search-solution.md) | **Sorted array** | $O(\log n)$ | $O(1)$ | Best space efficiency | 
| [Binary Search (Recursive)](https://www.google.com/search?q=https://github.com/Sangamesh-Myageri/learning-resources/blob/main/codevolution-js-dsa-notes/18-recursive-binary-search.md) | **Sorted array** | $O(\log n)$ | $O(\log n)$ | Uses call stack frames | 

## 3. Sorting Algorithms

| Algorithm | Time (Best) | Time (Average) | Time (Worst) | Space | Notes | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| [Bubble Sort](https://www.google.com/search?q=https://github.com/Sangamesh-Myageri/learning-resources/blob/main/codevolution-js-dsa-notes/21-bubble-sort-solution.md) | $O(n)$ | $O(n^2)$ | $O(n^2)$ | $O(1)$ | Educational; stops early if no swaps | 
| [Insertion Sort](https://www.google.com/search?q=https://github.com/Sangamesh-Myageri/learning-resources/blob/main/codevolution-js-dsa-notes/23-insertion-sort-solution.md) | $O(n)$ | $O(n^2)$ | $O(n^2)$ | $O(1)$ | Good for small or nearly sorted arrays | 
| [Quick Sort](https://www.google.com/search?q=https://github.com/Sangamesh-Myageri/learning-resources/blob/main/codevolution-js-dsa-notes/25-quick-sort-solution.md) | $O(n \log n)$ | $O(n \log n)$ | $O(n^2)$ | $O(n)$\* | Worst case if already sorted (last-element pivot) | 
| [Merge Sort](https://www.google.com/search?q=https://github.com/Sangamesh-Myageri/learning-resources/blob/main/codevolution-js-dsa-notes/27-merge-sort-solution.md) | $O(n \log n)$ | $O(n \log n)$ | $O(n \log n)$ | $O(n)$ | Guaranteed $O(n \log n)$ worst case | 

*\*In-place Quick Sort uses* $O(\log n)$ *stack space; the course's `left`/`right` array version uses* $O(n)$*.*

## 4. Built-in JavaScript Data Structures

| Data Structure | Key Characteristics | Key Complexities | 
| ----- | ----- | ----- | 
| [Array](https://www.google.com/search?q=https://github.com/Sangamesh-Myageri/learning-resources/blob/main/codevolution-js-dsa-notes/37-ds-02-array.md) | Ordered, 0-indexed, iterable, allows duplicates | `push`/`pop`/access: $O(1)$ · `shift`/`unshift`/search: $O(n)$ | 
| [Object](https://www.google.com/search?q=https://github.com/Sangamesh-Myageri/learning-resources/blob/main/codevolution-js-dsa-notes/38-ds-03-object.md) | Unordered key-value pairs (`string`/`Symbol` keys), not iterable | Insert/remove/access by key: $O(1)$ · Value search/`keys`/`values`: $O(n)$ | 
| [Set](https://www.google.com/search?q=https://github.com/Sangamesh-Myageri/learning-resources/blob/main/codevolution-js-dsa-notes/39-ds-04-set.md) | Unique values only, iterable, no index access | Fast `has`/`add`/`delete` ($O(1)$ avg) | 
| [Map](https://www.google.com/search?q=https://github.com/Sangamesh-Myageri/learning-resources/blob/main/codevolution-js-dsa-notes/40-ds-05-map.md) | Ordered key-value pairs, **any** key type, iterable, `.size` | Fast `get`/`set`/`has`/`delete` ($O(1)$ avg) | 

## 5. Custom Data Structures

| Data Structure | Principle / Structure | Key Operations & Complexity | 
| ----- | ----- | ----- | 
| [Stack](https://www.google.com/search?q=https://github.com/Sangamesh-Myageri/learning-resources/blob/main/codevolution-js-dsa-notes/41-ds-06-stack-overview.md) | **LIFO** (Last In, First Out) | `push`, `pop`, `peek`: $O(1)$ | 
| [Queue (Optimized)](https://www.google.com/search?q=https://github.com/Sangamesh-Myageri/learning-resources/blob/main/codevolution-js-dsa-notes/44-ds-10-queue-implementation-optimised.md) | **FIFO** (First In, First Out) | `enqueue`, `dequeue`, `peek`: $O(1)$ (Object or Linked List) | 
| [Circular Queue](https://www.google.com/search?q=https://github.com/Sangamesh-Myageri/learning-resources/blob/main/codevolution-js-dsa-notes/46-ds-12-circular-queue-implementation.md) | Fixed-capacity FIFO ring buffer | `enqueue`, `dequeue`, `peek`: $O(1)$ | 
| [Linked List (Head + Tail)](https://www.google.com/search?q=https://github.com/Sangamesh-Myageri/learning-resources/blob/main/codevolution-js-dsa-notes/58-ds-24-linked-list-with-tail-implementation.md) | Nodes linked via `.next` | `prepend`, `append`, `removeFromFront`: $O(1)$ · `removeFromEnd`, `search`: $O(n)$ | 
| [Doubly Linked List](https://www.google.com/search?q=https://github.com/Sangamesh-Myageri/learning-resources/blob/main/codevolution-js-dsa-notes/61-ds-27-doubly-linked-list.md) | Nodes with `.prev` and `.next` | Insert/remove at **both** ends: $O(1)$ | 
| [Hash Table](https://www.google.com/search?q=https://github.com/Sangamesh-Myageri/learning-resources/blob/main/codevolution-js-dsa-notes/64-ds-30-hash-table-collisions.md) | Key → Hash → Array bucket | `set`, `get`, `remove`: $O(1)$ avg, $O(n)$ worst (collisions) | 
| [Binary Search Tree](https://www.google.com/search?q=https://github.com/Sangamesh-Myageri/learning-resources/blob/main/codevolution-js-dsa-notes/66-ds-32-binary-search-tree-overview.md) | Left $<$ Root $<$ Right | `insert`, `search`, `delete`: $O(\log n)$ avg, $O(n)$ worst · DFS/BFS: $O(n)$ | 
| [Graph (Adjacency List)](https://www.google.com/search?q=https://github.com/Sangamesh-Myageri/learning-resources/blob/main/codevolution-js-dsa-notes/76-ds-42-adjacency-list-of-a-graph.md) | Vertices + Edges (`Set` neighbors) | `addVertex`, `addEdge`, `hasEdge`, `removeEdge`: $O(1)$ · `removeVertex`: $O(E_{\text{adj}})$ | 

[Index](https://www.google.com/search?q=https://github.com/Sangamesh-Myageri/learning-resources/blob/main/codevolution-js-dsa-notes/https%253A%252F%252Fwww.google.com%252Fsearch%253Fq%253D.%252FREADME.md) | [Start at Video 1 →](https://www.google.com/search?q=https://github.com/Sangamesh-Myageri/learning-resources/blob/main/codevolution-js-dsa-notes/01-introduction.md)
