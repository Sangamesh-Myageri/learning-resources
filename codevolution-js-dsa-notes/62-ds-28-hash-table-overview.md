# Video 62 (DS 28): Hash Table Overview

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Data Structures - 28 - Hash Table Overview](https://www.youtube.com/watch?v=-Df9ipREbuM)
- **Duration:** 4:03

---

## 1. What is a Hash Table?

A **Hash Table** (also called a **Hash Map**) is a data structure used to store **key-value pairs** for very fast lookup.

### Why Implement One When JS Has `Object` and `Map`?

- `Object` is a special hash table implementation, but it inherits prototype keys that can collide with user keys.
- `Map` (ES2015) fixes `Object`'s shortcomings and should be used in production code.
- **Interview reason:** Implementing your own Hash Table from scratch is a **very popular JavaScript interview question**.

---

## 2. How It Works

1. Key-value pairs are stored in a **fixed-size array**.
2. A **hashing function** takes a string key, converts it into a hash code, and maps it to a valid **numeric index** within the array bounds.
3. The same hashing function is reused to retrieve or delete the value for that key.

### Core Operations & Applications

| Operation | Description |
| :--- | :--- |
| **`set(key, value)`** | Store a key-value pair |
| **`get(key)`** | Retrieve a value given its key |
| **`remove(key)`** | Delete a key-value pair |

- **Real-world applications:** Database indexing and caches (anywhere $O(1)$ lookup and insertion are needed).
