# Video 64 (DS 30): Hash Table Collisions

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Data Structures - 30 - Hash Table Collisions](https://www.youtube.com/watch?v=kTh5nAqCkOA)
- **Duration:** 9:32

---

## 1. Handling Collisions (Separate Chaining)

Instead of storing a single value at `this.table[index]`, store a **bucket** (an array of `[key, value]` pairs):
- **`set(key, value)`:**
  - If no `bucket` exists at `index`, create `[[key, value]]`.
  - If a `bucket` exists, search for an entry with `item[0] === key`:
    - If found, update `sameKeyItem[1] = value`.
    - Otherwise, `bucket.push([key, value])`.
- **`get(key)`:** Look up `bucket`, find `item[0] === key`, and return `sameKeyItem[1]` (or `undefined`).
- **`remove(key)`:** Look up `bucket`, find `sameKeyItem`, and remove it with `bucket.splice(bucket.indexOf(sameKeyItem), 1)`.

---

## 2. JavaScript Implementation (Collision-Safe)

```javascript
set(key, value) {
  const index = this.hash(key);
  const bucket = this.table[index];
  if (!bucket) {
    this.table[index] = [[key, value]];
  } else {
    const sameKeyItem = bucket.find((item) => item[0] === key);
    if (sameKeyItem) {
      sameKeyItem[1] = value;
    } else {
      bucket.push([key, value]);
    }
  }
}

get(key) {
  const index = this.hash(key);
  const bucket = this.table[index];
  if (bucket) {
    const sameKeyItem = bucket.find((item) => item[0] === key);
    if (sameKeyItem) {
      return sameKeyItem[1];
    }
  }
  return undefined;
}

remove(key) {
  const index = this.hash(key);
  const bucket = this.table[index];
  if (bucket) {
    const sameKeyItem = bucket.find((item) => item[0] === key);
    if (sameKeyItem) {
      bucket.splice(bucket.indexOf(sameKeyItem), 1);
    }
  }
}
```

---

## 3. Big-O Complexity & Rehashing

| Case | Time Complexity (`set`, `get`, `remove`) | Reason |
| :--- | :--- | :--- |
| **Worst Case** | **$O(n)$** | All keys collide into one bucket (`bucket.find` scans linearly) |
| **Average Case** | **$O(1)$** | With a good hash function, collisions are minimal—**average case is what matters for Hash Tables** |

- **Pro tip:** In production hash tables, when load reaches $\ge 50\%$ capacity, the array size is doubled and all keys are **rehashed**.
