# HashMap Implementation (JavaScript)

This project is part of **The Odin Project – Full Stack JavaScript** curriculum.

The goal of this assignment was to build a fully functional **HashMap data structure from scratch**, including collision handling and dynamic resizing.

---

## 📌 Project Objective

Implement a HashMap class that:

- Stores key–value pairs
- Uses a hash function to compute bucket indexes
- Handles collisions using **separate chaining**
- Dynamically resizes when the load factor threshold is exceeded
- Supports full CRUD-style operations and utility methods

---

## 🧠 Concepts Practiced

- Hash functions
- Modulo-based index calculation
- Collision handling (separate chaining)
- Load factor management
- Dynamic resizing & rehashing
- Time and space complexity tradeoffs
- Array-based bucket storage

---

## ⚙️ Implementation Details

### Initial Configuration

- **Initial Capacity:** 16
- **Load Factor:** 0.75
- **Bucket Structure:** Array of arrays (for collision handling)
- **Key Type:** Strings only (per assignment requirements)

---

## 🛠 Implemented Methods

### Core Methods

- `set(key, value)` – Inserts or updates a key-value pair
- `get(key)` – Retrieves the value for a given key
- `has(key)` – Returns true if key exists
- `remove(key)` – Deletes a key-value pair
- `length()` – Returns total number of stored keys
- `clear()` – Removes all entries

### Utility Methods

- `keys()` – Returns all stored keys
- `values()` – Returns all stored values
- `entries()` – Returns array of `[key, value]` pairs

---

## 🔁 Collision Handling

Collisions are handled using **separate chaining**:

- Each bucket stores an array of entries.
- If multiple keys hash to the same index, they are stored in the same bucket.
- Key comparison (`===`) ensures correct updates and retrieval.

---

## 📈 Dynamic Resizing

When:

- size / capacity > loadFactor

The HashMap:

1. Doubles its capacity
2. Creates a new bucket array
3. Rehashes and reinserts all existing entries

This maintains efficient average-case performance.

---

## ⏱ Time Complexity

| Operation | Average | Worst Case |
| --------- | ------- | ---------- |
| set       | O(1)    | O(n)       |
| get       | O(1)    | O(n)       |
| has       | O(1)    | O(n)       |
| remove    | O(1)    | O(n)       |
| resize    | O(n)    | O(n)       |

Worst case occurs when many collisions happen in the same bucket.

---

## 🚀 Example Usage

```javascript
const map = new HashMap();

map.set("apple", "red");
map.set("banana", "yellow");

console.log(map.get("apple")); // "red"
console.log(map.has("banana")); // true
console.log(map.entries());
```
