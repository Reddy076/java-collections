# PriorityQueue - Complete Guide

## What is PriorityQueue?

`PriorityQueue` is a queue where elements are ordered by **priority** (natural order or custom comparator). The element with highest priority is always at the head.

**Package:** `java.util.PriorityQueue`

```java
import java.util.PriorityQueue;
import java.util.Queue;
```

---

## When to Use PriorityQueue?

| ✅ Use PriorityQueue When | ❌ Avoid PriorityQueue When |
| :--- | :--- |
| You need elements ordered by priority | You need FIFO order (use LinkedList or ArrayDeque) |
| You're implementing Dijkstra's or similar algorithms | You need to access by index |
| You want to always get the minimum/maximum first | You need thread-safety (use `PriorityBlockingQueue`) |

---

## How PriorityQueue Works Internally

PriorityQueue uses a **binary heap** (min-heap by default).

```
Min-Heap for [3, 1, 4, 1, 5, 9]:

         1
        / \
       1   4
      / \ /
     3  5 9

Parent is always smaller than children
poll() always returns the root (smallest)
```

---

## Creating a PriorityQueue

```java
// Empty PriorityQueue (natural ordering - min first)
PriorityQueue<Integer> pq1 = new PriorityQueue<>();

// Max-heap (largest first)
PriorityQueue<Integer> pq2 = new PriorityQueue<>(Comparator.reverseOrder());

// With initial capacity
PriorityQueue<Integer> pq3 = new PriorityQueue<>(100);

// With custom comparator
PriorityQueue<String> pq4 = new PriorityQueue<>(Comparator.comparingInt(String::length));

// From another collection
PriorityQueue<Integer> pq5 = new PriorityQueue<>(Arrays.asList(5, 2, 8, 1));
```

---

## All PriorityQueue Methods with Examples

### Adding Elements

#### `add(E e)` / `offer(E e)`
Adds element to the queue.

```java
PriorityQueue<Integer> pq = new PriorityQueue<>();
pq.add(30);
pq.add(10);
pq.add(20);

System.out.println(pq);  // [10, 30, 20] - heap structure, not sorted array!
System.out.println(pq.peek());  // 10 - smallest is at head
```

> [!NOTE]
> `toString()` shows heap array structure, NOT the order elements will be removed.

---

### Removing Elements

#### `poll()`
Removes and returns head (highest priority). Returns `null` if empty.

```java
PriorityQueue<Integer> pq = new PriorityQueue<>();
pq.add(30);
pq.add(10);
pq.add(20);

System.out.println(pq.poll());  // 10 (smallest)
System.out.println(pq.poll());  // 20
System.out.println(pq.poll());  // 30
System.out.println(pq.poll());  // null (empty)
```

#### `remove()`
Removes and returns head. Throws exception if empty.

```java
PriorityQueue<Integer> pq = new PriorityQueue<>(Arrays.asList(3, 1, 2));
System.out.println(pq.remove());  // 1
// empty PQ: pq.remove();  // NoSuchElementException!
```

#### `remove(Object o)`
Removes a specific element.

```java
PriorityQueue<Integer> pq = new PriorityQueue<>(Arrays.asList(1, 2, 3, 4, 5));
pq.remove(3);
System.out.println(pq);  // 3 is removed
```

---

### Accessing Elements

#### `peek()`
Returns head without removing. Returns `null` if empty.

```java
PriorityQueue<Integer> pq = new PriorityQueue<>(Arrays.asList(30, 10, 20));
System.out.println(pq.peek());  // 10
System.out.println(pq.peek());  // 10 (still there)
System.out.println(pq.size()); // 3
```

#### `element()`
Returns head without removing. Throws exception if empty.

```java
PriorityQueue<Integer> pq = new PriorityQueue<>(Arrays.asList(5, 2, 8));
System.out.println(pq.element());  // 2
```

---

### Other Methods

#### `size()` / `isEmpty()`
```java
PriorityQueue<Integer> pq = new PriorityQueue<>();
System.out.println(pq.isEmpty());  // true
pq.add(1);
System.out.println(pq.size());  // 1
```

#### `contains(Object o)`
```java
PriorityQueue<Integer> pq = new PriorityQueue<>(Arrays.asList(1, 2, 3));
System.out.println(pq.contains(2));  // true
System.out.println(pq.contains(5));  // false
```

#### `clear()`
```java
PriorityQueue<Integer> pq = new PriorityQueue<>(Arrays.asList(1, 2, 3));
pq.clear();
System.out.println(pq.isEmpty());  // true
```

---

## Min-Heap vs Max-Heap

```java
// Min-Heap (default) - smallest first
PriorityQueue<Integer> minHeap = new PriorityQueue<>();
minHeap.addAll(Arrays.asList(5, 2, 8, 1, 9));
while (!minHeap.isEmpty()) {
    System.out.print(minHeap.poll() + " ");  // 1 2 5 8 9
}

System.out.println();

// Max-Heap - largest first
PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Comparator.reverseOrder());
maxHeap.addAll(Arrays.asList(5, 2, 8, 1, 9));
while (!maxHeap.isEmpty()) {
    System.out.print(maxHeap.poll() + " ");  // 9 8 5 2 1
}
```

---

## Custom Objects in PriorityQueue

Objects must implement `Comparable` or use a `Comparator`.

```java
class Task implements Comparable<Task> {
    String name;
    int priority;  // Lower number = higher priority
    
    Task(String name, int priority) {
        this.name = name;
        this.priority = priority;
    }
    
    @Override
    public int compareTo(Task other) {
        return Integer.compare(this.priority, other.priority);
    }
    
    @Override
    public String toString() {
        return name + "(P" + priority + ")";
    }
}

// Usage
PriorityQueue<Task> taskQueue = new PriorityQueue<>();
taskQueue.add(new Task("Email", 3));
taskQueue.add(new Task("Emergency Fix", 1));
taskQueue.add(new Task("Meeting", 2));

while (!taskQueue.isEmpty()) {
    System.out.println("Processing: " + taskQueue.poll());
}
// Output:
// Processing: Emergency Fix(P1)
// Processing: Meeting(P2)
// Processing: Email(P3)
```

---

## Iterating PriorityQueue

> [!WARNING]
> Iterator does NOT return elements in priority order!

```java
PriorityQueue<Integer> pq = new PriorityQueue<>(Arrays.asList(5, 2, 8, 1));

// Wrong - iterator doesn't guarantee order
for (int num : pq) {
    System.out.print(num + " ");  // Order not guaranteed!
}

// Correct - use poll() to get priority order
PriorityQueue<Integer> pqCopy = new PriorityQueue<>(pq);
while (!pqCopy.isEmpty()) {
    System.out.print(pqCopy.poll() + " ");  // 1 2 5 8
}
```

---

## Performance Characteristics

| Operation | Time Complexity |
| :--- | :--- |
| `offer()` / `add()` | O(log n) |
| `poll()` / `remove()` | O(log n) |
| `peek()` | O(1) |
| `contains()` | O(n) |
| `remove(Object)` | O(n) |

---

## Null Handling

PriorityQueue does **NOT allow null** elements.

```java
PriorityQueue<String> pq = new PriorityQueue<>();
// pq.add(null);  // NullPointerException!
```

---

## Common Use Cases

### 1. Top K Elements
```java
int[] nums = {3, 1, 4, 1, 5, 9, 2, 6, 5, 3, 5};
int k = 3;

// Find k largest using min-heap of size k
PriorityQueue<Integer> minHeap = new PriorityQueue<>();
for (int num : nums) {
    minHeap.add(num);
    if (minHeap.size() > k) {
        minHeap.poll();  // Remove smallest
    }
}
System.out.println("Top " + k + ": " + minHeap);  // [5, 6, 9]
```

### 2. Merge K Sorted Arrays
```java
int[][] arrays = {{1, 4, 7}, {2, 5, 8}, {3, 6, 9}};
PriorityQueue<int[]> pq = new PriorityQueue<>(Comparator.comparingInt(a -> a[0]));

// Add first element of each array: [value, arrayIndex, elementIndex]
for (int i = 0; i < arrays.length; i++) {
    pq.offer(new int[]{arrays[i][0], i, 0});
}

List<Integer> result = new ArrayList<>();
while (!pq.isEmpty()) {
    int[] curr = pq.poll();
    result.add(curr[0]);
    
    int arrayIdx = curr[1];
    int elemIdx = curr[2] + 1;
    
    if (elemIdx < arrays[arrayIdx].length) {
        pq.offer(new int[]{arrays[arrayIdx][elemIdx], arrayIdx, elemIdx});
    }
}
System.out.println(result);  // [1, 2, 3, 4, 5, 6, 7, 8, 9]
```

### 3. Task Scheduler
```java
record Task(String name, int priority, LocalTime scheduledTime) {}

PriorityQueue<Task> scheduler = new PriorityQueue<>(
    Comparator.comparing(Task::scheduledTime)
              .thenComparing(Task::priority)
);

scheduler.add(new Task("Email", 2, LocalTime.of(9, 0)));
scheduler.add(new Task("Meeting", 1, LocalTime.of(9, 0)));
scheduler.add(new Task("Report", 1, LocalTime.of(10, 0)));

while (!scheduler.isEmpty()) {
    System.out.println("Execute: " + scheduler.poll());
}
```

---

## Summary

| Feature | PriorityQueue |
| :--- | :--- |
| **Ordering** | By priority (natural or comparator) |
| **Duplicates** | Allowed |
| **Null elements** | NOT allowed |
| **Thread-safe** | No |
| **Best for** | Priority-based processing, finding min/max |

---

**You now have a complete understanding of PriorityQueue!** 🎉
