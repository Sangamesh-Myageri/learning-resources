# Video 63 (DS 29): Hash Table Implementation

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Data Structures - 29 - Hash Table Implementation](https://www.youtube.com/watch?v=y3CcHKEM8r8)
- **Duration:** 9:53

---

## 1. Basic Hash Table Implementation

```javascript
class HashTable {
  constructor(size) {
    this.table = new Array(size);
    this.size = size;
  }

  hash(key) {
    let total = 0;
    for (let i = 0; i < key.length; i++) {
      total += key.charCodeAt(i);
    }
    return total % this.size;
  }

  set(key, value) {
    const index = this.hash(key);
    this.table[index] = value;
  }

  get(key) {
    const index = this.hash(key);
    return this.table[index];
  }

  remove(key) {
    const index = this.hash(key);
    this.table[index] = undefined;
  }

  display() {
    for (let i = 0; i < this.table.length; i++) {
      if (this.table[i]) {
        console.log(i, this.table[i]);
      }
    }
  }
}

const table = new HashTable(50);
table.set('name', 'Bruce');
table.set('age', 25);
table.display();            // 1 25, 17 Bruce
console.log(table.get('name')); // Bruce
table.remove('name');
table.display();            // 1 25
```

---

## 2. The Collision Bug

If two different keys have the same letters (e.g., `'name'` and `'mane'`), this simple `hash` function produces the **same index (`17`)**:
- `table.set('mane', 'Clark')` **overwrites** `'Bruce'`!
- Data loss in a data structure is unacceptable—**hash collisions** are fixed in Video 64.
