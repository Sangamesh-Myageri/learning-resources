# Video 40 (DS 5): Map

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Data Structures - 5 - Map](https://www.youtube.com/watch?v=XOpKmpRh69Y)
- **Duration:** 5:51

---

## 1. Characteristics of JavaScript Maps

1. An **ordered** collection of **key-value pairs**.
2. **Both keys and values can be of any data type** (numbers, booleans, objects, functions, etc.).
3. Values are retrieved using the corresponding key.
4. **Iterable:** Works directly with `for...of`.

### Object vs. Map (Key Differences)

| Feature | Object | Map |
| :--- | :--- | :--- |
| **Ordering** | Unordered | **Ordered** |
| **Key types** | `string` or `Symbol` only | **Any data type** |
| **Default keys** | Has a prototype (risk of key collisions) | **No default keys** |
| **Iterable** | No (not directly with `for...of`) | **Yes** |
| **Item count** | Must determine manually (`Object.keys(obj).length`) | Built-in **`map.size`** property |
| **Functionality** | Can store data + methods | **Data storage only** |

---

## 2. Code Examples & Methods

```javascript
// Constructor accepts an array of [key, value] pairs
const map = new Map([
  ['a', 1],
  ['b', 2],
]);

map.set('c', 3);           // Add/update key-value pair (method, not Set!)
console.log(map.has('a')); // true
map.delete('c');           // Remove key 'c'
console.log(map.size);     // 2

for (const [key, value] of map) {
  console.log(`${key}: ${value}`);
}

map.clear();               // Remove all key-value pairs
```

---

## 3. Interview Quick Reference

- **When to prefer `Map` over `Object`:** When keys are non-strings (like objects or numbers), when you frequently add/delete keys, or when you need guaranteed insertion order and `.size`.
