# Video 38 (DS 3): Object

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Data Structures - 3 - Object](https://www.youtube.com/watch?v=1c9CArj66mU)
- **Duration:** 7:19

---

## 1. Characteristics of JavaScript Objects

1. An **unordered** collection of **key-value pairs**.
2. **Keys** must be either a **`string`** or **`Symbol`** data type; **values** can be any data type (including functions).
3. Values are retrieved using **dot notation** (`obj.name`) or **bracket notation** (`obj['key-three']`).
4. **Not iterable:** Cannot be used directly with a `for...of` loop.

---

## 2. Code Examples

```javascript
const obj = {
  name: 'Bruce',
  age: 25,
  'key-three': true,
  sayMyName: function () {
    console.log(this.name);
  },
};

// Accessing values
console.log(obj.name);         // 'Bruce'
console.log(obj['age']);       // 25 (must be a string inside brackets)
console.log(obj['key-three']); // true (bracket notation required for spaces/hyphens)

// Adding & deleting properties
obj.hobby = 'football';
delete obj.hobby;

// Calling a method
obj.sayMyName();               // 'Bruce'
```

Built-in static methods to know: `Object.keys(obj)`, `Object.values(obj)`, `Object.entries(obj)`.

---

## 3. Big-O Time Complexity of Object Operations

| Operation / Method | Time Complexity | Reason |
| :--- | :--- | :--- |
| **Insert** (`obj.hobby = ...`) | **$O(1)$** | Constant regardless of property count |
| **Remove** (`delete obj.hobby`) | **$O(1)$** | Constant regardless of property count |
| **Access** (`obj.name`) | **$O(1)$** | Direct key lookup |
| **Search** (for a value) | **$O(n)$** | May have to inspect every property |
| `Object.keys()`, `.values()`, `.entries()` | **$O(n)$** | Iterates over all properties to build an array |
