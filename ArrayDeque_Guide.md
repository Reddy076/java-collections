# ArrayDeque - Complete Guide

## What is ArrayDeque?

`ArrayDeque` is a **resizable double-ended queue** (deque). It can be used as a **Stack** or **Queue** and is faster than LinkedList for both.

**Package:** `java.util.ArrayDeque`

```java
import java.util.ArrayDeque;
import java.util.Deque;
```

---

## When to Use ArrayDeque?

| ✅ Use ArrayDeque When | ❌ Avoid ArrayDeque When |
| :--- | :--- |
| You need a Stack (LIFO) | You need null elements |
| You need a Queue (FIFO) | You need to access by index |
| You need to add/remove from both ends | You need thread-safety |
| You want better performance than LinkedList | |

---

## How ArrayDeque Works Internally

ArrayDeque uses a **circular array** with head and tail pointers.

```
Circular Array:

      head          tail
        ↓             ↓
┌───┬───┬───┬───┬───┬───┬───┬───┐
│   │   │ A │ B │ C │ D │   │   │
└───┴───┴───┴───┴───┴───┴───┴───┘
  0   1   2   3   4   5   6   7

addFirst → head moves left
addLast  → tail moves right
```

---

## Creating an ArrayDeque

```java
// Empty ArrayDeque
ArrayDeque<String> deque1 = new ArrayDeque<>();

// With initial capacity
ArrayDeque<String> deque2 = new ArrayDeque<>(100);

// From another collection
ArrayDeque<String> deque3 = new ArrayDeque<>(Arrays.asList("A", "B", "C"));

// Using Deque interface
Deque<String> deque4 = new ArrayDeque<>();
```

---

## Using ArrayDeque as a Stack (LIFO)

### `push(E e)`
Pushes element onto stack (adds to head).

```java
Deque<String> stack = new ArrayDeque<>();
stack.push("Bottom");
stack.push("Middle");
stack.push("Top");
System.out.println(stack);  // [Top, Middle, Bottom]
```

### `pop()`
Pops element from stack (removes from head).

```java
Deque<String> stack = new ArrayDeque<>(Arrays.asList("Top", "Middle", "Bottom"));
System.out.println(stack.pop());  // Top
System.out.println(stack.pop());  // Middle
System.out.println(stack);        // [Bottom]
```

### `peek()`
Returns top element without removing.

```java
Deque<String> stack = new ArrayDeque<>();
stack.push("A");
stack.push("B");
System.out.println(stack.peek());  // B
System.out.println(stack.peek());  // B (still there)
```

### Complete Stack Example
```java
Deque<Integer> stack = new ArrayDeque<>();

// Push
stack.push(1);
stack.push(2);
stack.push(3);
System.out.println("Stack: " + stack);  // [3, 2, 1]

// Pop all
while (!stack.isEmpty()) {
    System.out.println("Popped: " + stack.pop());
}
// Output: 3, 2, 1
```

---

## Using ArrayDeque as a Queue (FIFO)

### `offer(E e)` / `add(E e)`
Adds element to end of queue.

```java
Deque<String> queue = new ArrayDeque<>();
queue.offer("First");
queue.offer("Second");
queue.offer("Third");
System.out.println(queue);  // [First, Second, Third]
```

### `poll()` / `remove()`
Removes and returns head of queue.

```java
Deque<String> queue = new ArrayDeque<>(Arrays.asList("A", "B", "C"));
System.out.println(queue.poll());  // A
System.out.println(queue.poll());  // B
System.out.println(queue);         // [C]
```

### Complete Queue Example
```java
Deque<String> queue = new ArrayDeque<>();

// Enqueue
queue.offer("Customer 1");
queue.offer("Customer 2");
queue.offer("Customer 3");
System.out.println("Queue: " + queue);

// Dequeue all
while (!queue.isEmpty()) {
    System.out.println("Serving: " + queue.poll());
}
// Output: Customer 1, Customer 2, Customer 3
```

---

## Double-Ended Operations

### Adding Elements

#### `addFirst(E e)` / `offerFirst(E e)`
Adds to front.

```java
Deque<String> deque = new ArrayDeque<>();
deque.addFirst("B");
deque.addFirst("A");
System.out.println(deque);  // [A, B]
```

#### `addLast(E e)` / `offerLast(E e)`
Adds to end.

```java
Deque<String> deque = new ArrayDeque<>();
deque.addLast("A");
deque.addLast("B");
System.out.println(deque);  // [A, B]
```

### Removing Elements

#### `removeFirst()` / `pollFirst()`
Removes from front.

```java
Deque<String> deque = new ArrayDeque<>(Arrays.asList("A", "B", "C"));
System.out.println(deque.removeFirst());  // A
System.out.println(deque.pollFirst());    // B
System.out.println(deque);                // [C]
```

#### `removeLast()` / `pollLast()`
Removes from end.

```java
Deque<String> deque = new ArrayDeque<>(Arrays.asList("A", "B", "C"));
System.out.println(deque.removeLast());  // C
System.out.println(deque.pollLast());    // B
System.out.println(deque);               // [A]
```

### Viewing Elements

#### `getFirst()` / `peekFirst()`
Returns first element.

```java
Deque<String> deque = new ArrayDeque<>(Arrays.asList("A", "B", "C"));
System.out.println(deque.getFirst());   // A
System.out.println(deque.peekFirst());  // A
```

#### `getLast()` / `peekLast()`
Returns last element.

```java
Deque<String> deque = new ArrayDeque<>(Arrays.asList("A", "B", "C"));
System.out.println(deque.getLast());   // C
System.out.println(deque.peekLast());  // C
```

---

## Methods Summary

| Operation | Throws Exception | Returns Special Value |
| :--- | :--- | :--- |
| Add to front | `addFirst(e)` | `offerFirst(e)` |
| Add to end | `addLast(e)` | `offerLast(e)` |
| Remove from front | `removeFirst()` | `pollFirst()` |
| Remove from end | `removeLast()` | `pollLast()` |
| View front | `getFirst()` | `peekFirst()` |
| View end | `getLast()` | `peekLast()` |

---

## Other Useful Methods

### `size()` / `isEmpty()`
```java
Deque<String> deque = new ArrayDeque<>();
System.out.println(deque.isEmpty());  // true
deque.add("A");
System.out.println(deque.size());  // 1
```

### `contains(Object o)`
```java
Deque<String> deque = new ArrayDeque<>(Arrays.asList("A", "B", "C"));
System.out.println(deque.contains("B"));  // true
```

### `removeFirstOccurrence(Object o)` / `removeLastOccurrence(Object o)`
```java
Deque<String> deque = new ArrayDeque<>(Arrays.asList("A", "B", "A", "C"));
deque.removeFirstOccurrence("A");
System.out.println(deque);  // [B, A, C]

deque.removeLastOccurrence("A");
System.out.println(deque);  // [B, C]
```

### `descendingIterator()`
Iterates in reverse order.

```java
Deque<String> deque = new ArrayDeque<>(Arrays.asList("A", "B", "C"));
Iterator<String> it = deque.descendingIterator();
while (it.hasNext()) {
    System.out.print(it.next() + " ");  // C B A
}
```

---

## Performance Characteristics

| Operation | Time Complexity |
| :--- | :--- |
| `addFirst()` / `addLast()` | O(1) amortized |
| `removeFirst()` / `removeLast()` | O(1) |
| `peekFirst()` / `peekLast()` | O(1) |
| `contains()` | O(n) |
| `remove(Object)` | O(n) |

---

## ArrayDeque vs LinkedList

| Feature | ArrayDeque | LinkedList |
| :--- | :--- | :--- |
| Memory | Less (array-based) | More (node-based) |
| Speed | Faster | Slower |
| Null elements | Not allowed | Allowed |
| Random access | No | No (but has get(index)) |
| Cache-friendly | Yes | No |

**Recommendation:** Use `ArrayDeque` unless you need null elements.

---

## Null Handling

ArrayDeque does **NOT allow null** elements.

```java
Deque<String> deque = new ArrayDeque<>();
deque.add("A");
// deque.add(null);  // NullPointerException!
```

---

## Common Use Cases

### 1. Undo/Redo Feature
```java
Deque<String> undoStack = new ArrayDeque<>();
Deque<String> redoStack = new ArrayDeque<>();

// Actions
undoStack.push("Type 'Hello'");
undoStack.push("Type ' World'");

// Undo
String action = undoStack.pop();
redoStack.push(action);
System.out.println("Undid: " + action);

// Redo
action = redoStack.pop();
undoStack.push(action);
System.out.println("Redid: " + action);
```

### 2. BFS (Breadth-First Search)
```java
Deque<Integer> queue = new ArrayDeque<>();
queue.offer(startNode);

while (!queue.isEmpty()) {
    int current = queue.poll();
    // Process current
    for (int neighbor : getNeighbors(current)) {
        queue.offer(neighbor);
    }
}
```

### 3. DFS (Depth-First Search)
```java
Deque<Integer> stack = new ArrayDeque<>();
stack.push(startNode);

while (!stack.isEmpty()) {
    int current = stack.pop();
    // Process current
    for (int neighbor : getNeighbors(current)) {
        stack.push(neighbor);
    }
}
```

### 4. Sliding Window Maximum
```java
int[] nums = {1, 3, -1, -3, 5, 3, 6, 7};
int k = 3;
Deque<Integer> deque = new ArrayDeque<>();  // Store indices

for (int i = 0; i < nums.length; i++) {
    // Remove indices out of window
    while (!deque.isEmpty() && deque.peekFirst() < i - k + 1) {
        deque.pollFirst();
    }
    
    // Remove smaller elements
    while (!deque.isEmpty() && nums[deque.peekLast()] < nums[i]) {
        deque.pollLast();
    }
    
    deque.offerLast(i);
    
    if (i >= k - 1) {
        System.out.print(nums[deque.peekFirst()] + " ");  // 3 3 5 5 6 7
    }
}
```

---

## Summary

| Feature | ArrayDeque |
| :--- | :--- |
| **Ordering** | Insertion order |
| **Duplicates** | Allowed |
| **Null elements** | NOT allowed |
| **Thread-safe** | No |
| **Best for** | Stack, Queue, Deque operations |
| **Faster than** | `LinkedList`, `Stack` |

---

**You now have a complete understanding of ArrayDeque!** 🎉
