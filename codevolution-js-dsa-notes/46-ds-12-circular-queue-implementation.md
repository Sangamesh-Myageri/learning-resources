# Video 46 (DS 12): Circular Queue Implementation

- **Series:** JavaScript Algorithms and Data Structures — Codevolution
- **Video:** [JavaScript Data Structures - 12 - Circular Queue Implementation](https://www.youtube.com/watch?v=oIR_DOOOACk)
- **Duration:** 15:31

---

## 1. Design & Properties

- `this.items = new Array(capacity)` — fixed-size underlying array.
- `this.capacity = capacity` — maximum number of elements.
- `this.currentLength = 0` — current count of elements.
- `this.rear = -1` and `this.front = -1` — initialized to `-1` (neither points to a valid index yet).

### Wrap-Around Logic (Key Formula)

To wrap around from the last index (`capacity - 1`) back to `0`, use modulo arithmetic:

- `this.rear = (this.rear + 1) % this.capacity`
- `this.front = (this.front + 1) % this.capacity`

---

## 2. JavaScript Implementation

```javascript
class CircularQueue {
  constructor(capacity) {
    this.items = new Array(capacity);
    this.capacity = capacity;
    this.currentLength = 0;
    this.rear = -1;
    this.front = -1;
  }

  isFull() {
    return this.currentLength === this.capacity;
  }

  isEmpty() {
    return this.currentLength === 0;
  }

  enqueue(element) {
    if (!this.isFull()) {
      this.rear = (this.rear + 1) % this.capacity;
      this.items[this.rear] = element;
      this.currentLength += 1;
      if (this.front === -1) {
        this.front = this.rear;
      }
    }
  }

  dequeue() {
    if (this.isEmpty()) {
      return null;
    }
    const item = this.items[this.front];
    this.items[this.front] = null;
    this.front = (this.front + 1) % this.capacity;
    this.currentLength -= 1;
    if (this.isEmpty()) {
      this.front = -1;
      this.rear = -1;
    }
    return item;
  }

  peek() {
    if (!this.isEmpty()) {
      return this.items[this.front];
    }
    return null;
  }

  print() {
    if (this.isEmpty()) {
      console.log('Queue is empty');
    } else {
      let i;
      let str = '';
      for (i = this.front; i !== this.rear; i = (i + 1) % this.capacity) {
        str += this.items[i] + ' ';
      }
      str += this.items[i];
      console.log(str);
    }
  }
}

const queue = new CircularQueue(5);
console.log(queue.isEmpty()); // true

queue.enqueue(10);
queue.enqueue(20);
queue.enqueue(30);
queue.enqueue(40);
queue.enqueue(50);
console.log(queue.isFull());  // true
queue.print();                // 10 20 30 40 50

console.log(queue.dequeue()); // 10
console.log(queue.peek());    // 20
queue.print();                // 20 30 40 50

queue.enqueue(60);
queue.print();                // 20 30 40 50 60
```

---

## 3. Interview Quick Reference

- **Why check `if (this.isEmpty())` at the end of `dequeue`?** If the last remaining element is removed, resetting `front = -1` and `rear = -1` restores the queue to a clean initial state.
- **Why `str += this.items[i]` after the `for` loop in `print()`?** The loop stops as soon as `i === this.rear`, so the final `rear` element is appended right after the loop exits.
