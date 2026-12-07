# Video 5: Objects and Arrays Big-O

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Algorithms - 5 - Objects and Arrays Big-O](https://www.youtube.com/watch?v=XkhLTlFXxbI)
- **Duration:** 3:41

---

## 1. Why This Matters

Before solving problems, you need to know the Big-O complexity of built-in JavaScript **Object** and **Array** operations. Otherwise, calling a seemingly simple method inside a loop can silently turn an $O(n)$ solution into $O(n^2)$.

---

## 2. Objects (Key-Value Pairs)

An object is an unordered collection of key-value pairs.

```javascript
const person = {
  firstName: 'Bruce',
  lastName: 'Wayne',
};
```

### Object Operations & Methods

| Operation / Method | Time Complexity | Explanation |
| :--- | :--- | :--- |
| **Insert** a property | **$O(1)$** | Constant time regardless of object size |
| **Remove** a property | **$O(1)$** | Constant time regardless of object size |
| **Access** a value by key (`person.firstName`) | **$O(1)$** | Direct lookup, independent of other properties |
| **Search** for a value | **$O(n)$** | May need to check every property in the worst case |
| `Object.keys()` | **$O(n)$** | Returns an array of all keys |
| `Object.values()` | **$O(n)$** | Returns an array of all values |
| `Object.entries()` | **$O(n)$** | Returns an array of `[key, value]` pairs |

---

## 3. Arrays (Ordered Lists)

An array is an **ordered** collection indexed from `0` upward. Maintaining index order affects insertion and removal costs.

```javascript
const odd = [1, 3, 5, 7, 9];
```

### Array Operations & Methods

| Operation / Method | Time Complexity | Explanation |
| :--- | :--- | :--- |
| **Insert / Remove at end** (`push`, `pop`) | **$O(1)$** | No other elements need to be re-indexed |
| **Insert / Remove at beginning** (`unshift`, `shift`) | **$O(n)$** | Every remaining element's index must be shifted/reset |
| **Access** by index (`odd[2]`) | **$O(1)$** | Direct index lookup regardless of array length |
| **Search** for an element | **$O(n)$** | Element could be at the very end |
| `concat`, `slice`, `splice` | **$O(n)$** | Must copy or re-index elements |
| `forEach`, `map`, `filter`, `reduce` | **$O(n)$** | Iterates through every element in the array |

---

## 4. Interview Warning: Hidden Quadratic Complexity

Be careful when nesting loops inside array iteration methods:

- If you use `.forEach()`, `.map()`, or `.filter()` ($O(n)$) **and** put a `for` loop ($O(n)$) inside its callback function, your overall time complexity becomes **$O(n^2)$**!
- Always account for the Big-O of built-in methods when analyzing your code in an interview.
