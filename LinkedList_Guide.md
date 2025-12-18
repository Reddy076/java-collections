# LinkedList - Complete Guide

## What is LinkedList?

`LinkedList` is a **doubly-linked list** implementation of the `List` and `Deque` interfaces. Each element (node) contains data and references to the previous and next nodes.

**Package:** `java.util.LinkedList`

```java
import java.util.LinkedList;
```

---

## When to Use LinkedList?

| ✅ Use LinkedList When | ❌ Avoid LinkedList When |
| :--- | :--- |
| You frequently add/remove at beginning or end | You need fast random access by index |
| You need Queue or Deque functionality | Memory is a concern (higher overhead) |
| You iterate and remove elements during iteration | You mostly read data |

---

## How LinkedList Works Internally

Each node stores: **data + reference to previous node + reference to next node**

```
Doubly-Linked List Structure:

null ← [A] ↔ [B] ↔ [C] ↔ [D] → null
       head                tail

Each Node:
┌──────────────────────────────┐
│  prev  │  data  │  next     │
└──────────────────────────────┘
```

---

## Creating a LinkedList

```java
// Empty LinkedList
LinkedList<String> list1 = new LinkedList<>();

// From another collection
LinkedList<String> list2 = new LinkedList<>(Arrays.asList("A", "B", "C"));

// Using Deque interface
Deque<String> deque = new LinkedList<>();

// Using List interface
List<String> list = new LinkedList<>()
```

---

## All LinkedList Methods with Examples

### Adding Elements

#### `add(E element)` / `addLast(E element)`
Adds element to the end.

```java
LinkedList<String> list = new LinkedList<>();
list.add("A");
list.add("B");
list.addLast("C");
System.out.println(list);  // [A, B, C]
```

#### `addFirst(E element)`
Adds element to the beginning.

```java;
LinkedList<String> list = new LinkedList<>(Arrays.asList("B", "C"));
list.addFirst("A");
System.out.println(list);  // [A, B, C]
```

#### `add(int index, E element)`
Inserts element at the specified position.

```java
LinkedList<String> list = new LinkedList<>(Arrays.asList("A", "C"));
list.add(1, "B");
System.out.println(list);  // [A, B, C]
```

#### `offer(E element)` / `offerLast(E element)`
Adds element to the end. Returns `true` if successful (Queue method).

```java
LinkedList<String> queue = new LinkedList<>();
queue.offer("First");
queue.offer("Second");
System.out.println(queue);  // [First, Second]
```

#### `offerFirst(E element)`
Adds element to the beginning (Deque method).

```java
LinkedList<String> deque = new LinkedList<>();
deque.offerFirst("B");
deque.offerFirst("A");
System.out.println(deque);  // [A, B]
```

#### `push(E element)`
Pushes element onto the stack (adds to beginning).

```java
LinkedList<String> stack = new LinkedList<>();
stack.push("Bottom");
stack.push("Middle");
stack.push("Top");
System.out.println(stack);  // [Top, Middle, Bottom]
```

---

### Accessing Elements

#### `get(int index)`
Returns element at the specified position.

```java
LinkedList<String> list = new LinkedList<>(Arrays.asList("A", "B", "C"));
System.out.println(list.get(1));  // B
```

#### `getFirst()` / `getLast()`
Returns first/last element. Throws exception if empty.

```java
LinkedList<String> list = new LinkedList<>(Arrays.asList("First", "Middle", "Last"));
System.out.println(list.getFirst());  // First
System.out.println(list.getLast());   // Last
```

#### `peek()` / `peekFirst()`
Returns first element. Returns `null` if empty (no exception).

```java
LinkedList<String> list = new LinkedList<>(Arrays.asList("A", "B"));
System.out.println(list.peek());       // A
System.out.println(list.peekFirst());  // A

LinkedList<String> empty = new LinkedList<>();
System.out.println(empty.peek());  // null (no exception)
```

#### `peekLast()`
Returns last element. Returns `null` if empty.

```java
LinkedList<String> list = new LinkedList<>(Arrays.asList("A", "B", "C"));
System.out.println(list.peekLast());  // C
```

#### `element()`
Returns first element. Throws exception if empty (Queue method).

```java
LinkedList<String> list = new LinkedList<>(Arrays.asList("A", "B"));
System.out.println(list.element());  // A
```

---

### Removing Elements

#### `remove()` / `removeFirst()`
Removes and returns the first element.

```java
LinkedList<String> list = new LinkedList<>(Arrays.asList("A", "B", "C"));
System.out.println(list.remove());       // A
System.out.println(list.removeFirst());  // B
System.out.println(list);                // [C]
```

#### `removeLast()`
Removes and returns the last element.

```java
LinkedList<String> list = new LinkedList<>(Arrays.asList("A", "B", "C"));
System.out.println(list.removeLast());  // C
System.out.println(list);               // [A, B]
```

#### `remove(int index)`
Removes element at the specified position.

```java
LinkedList<String> list = new LinkedList<>(Arrays.asList("A", "B", "C"));
System.out.println(list.remove(1));  // B
System.out.println(list);            // [A, C]
```

#### `remove(Object o)`
Removes the first occurrence of the element.

```java
LinkedList<String> list = new LinkedList<>(Arrays.asList("A", "B", "A", "C"));
list.remove("A");
System.out.println(list);  // [B, A, C]
```

#### `poll()` / `pollFirst()`
Removes and returns first element. Returns `null` if empty.

```java
LinkedList<String> queue = new LinkedList<>(Arrays.asList("A", "B"));
System.out.println(queue.poll());  // A
System.out.println(queue.poll());  // B
System.out.println(queue.poll());  // null (empty, no exception)
```

#### `pollLast()`
Removes and returns last element. Returns `null` if empty.

```java
LinkedList<String> deque = new LinkedList<>(Arrays.asList("A", "B", "C"));
System.out.println(deque.pollLast());  // C
System.out.println(deque.pollLast());  // B
```

#### `pop()`
Pops element from stack (removes from beginning).

```java
LinkedList<String> stack = new LinkedList<>(Arrays.asList("Top", "Middle", "Bottom"));
System.out.println(stack.pop());  // Top
System.out.println(stack.pop());  // Middle
System.out.println(stack);        // [Bottom]
```

#### `removeFirstOccurrence(Object o)` / `removeLastOccurrence(Object o)`
Removes first/last occurrence of the element.

```java
LinkedList<String> list = new LinkedList<>(Arrays.asList("A", "B", "A", "C", "A"));
list.removeFirstOccurrence("A");
System.out.println(list);  // [B, A, C, A]

list.removeLastOccurrence("A");
System.out.println(list);  // [B, A, C]
```

---

### Searching

#### `contains(Object o)`
Checks if list contains the element.

```java
LinkedList<String> list = new LinkedList<>(Arrays.asList("A", "B", "C"));
System.out.println(list.contains("B"));  // true
System.out.println(list.contains("Z"));  // false
```

#### `indexOf(Object o)` / `lastIndexOf(Object o)`
Returns index of first/last occurrence.

```java
LinkedList<String> list = new LinkedList<>(Arrays.asList("A", "B", "A", "C"));
System.out.println(list.indexOf("A"));      // 0
System.out.println(list.lastIndexOf("A"));  // 2
```

---

### Iterating

#### Using descendingIterator()
Iterates in reverse order.

```java
LinkedList<String> list = new LinkedList<>(Arrays.asList("A", "B", "C"));
Iterator<String> it = list.descendingIterator();

while (it.hasNext()) {
    System.out.println(it.next());  // C, B, A
}
```

#### Other Iteration Methods
```java
LinkedList<String> list = new LinkedList<>(Arrays.asList("A", "B", "C"));

// For-each
for (String item : list) {
    System.out.println(item);
}

// forEach
list.forEach(System.out::println);

// Iterator
Iterator<String> it = list.iterator();
while (it.hasNext()) {
    System.out.println(it.next());
}
```

---

## LinkedList as Queue (FIFO)

```java
LinkedList<String> queue = new LinkedList<>();

// Enqueue (add to end)
queue.offer("Customer 1");
queue.offer("Customer 2");
queue.offer("Customer 3");
System.out.println("Queue: " + queue);  // [Customer 1, Customer 2, Customer 3]

// Dequeue (remove from front)
while (!queue.isEmpty()) {
    System.out.println("Serving: " + queue.poll());
}
// Output:
// Serving: Customer 1
// Serving: Customer 2
// Serving: Customer 3
```

---

## LinkedList as Stack (LIFO)

```java
LinkedList<String> stack = new LinkedList<>();

// Push (add to top)
stack.push("Page 1");
stack.push("Page 2");
stack.push("Page 3");
System.out.println("Stack: " + stack);  // [Page 3, Page 2, Page 1]

// Pop (remove from top)
while (!stack.isEmpty()) {
    System.out.println("Back to: " + stack.pop());
}
// Output:
// Back to: Page 3
// Back to: Page 2
// Back to: Page 1
```

---

## LinkedList as Deque (Double-Ended Queue)

```java
LinkedList<String> deque = new LinkedList<>();

// Add at both ends
deque.addFirst("Front");
deque.addLast("Back");
deque.addFirst("New Front");
deque.addLast("New Back");

System.out.println(deque);  // [New Front, Front, Back, New Back]

// Remove from both ends
System.out.println("Remove first: " + deque.removeFirst());  // New Front
System.out.println("Remove last: " + deque.removeLast());    // New Back
System.out.println(deque);  // [Front, Back]
```

---

## Performance Characteristics

| Operation | Time Complexity | Notes |
| :--- | :--- | :--- |
| `addFirst()` / `addLast()` | O(1) | Constant time |
| `removeFirst()` / `removeLast()` | O(1) | Constant time |
| `get(index)` | O(n) | Must traverse from start or end |
| `add(index, element)` | O(n) | Must find position first |
| `remove(index)` | O(n) | Must find position first |
| `contains(object)` | O(n) | Linear search |
| `size()` | O(1) | Constant time |

---

## ArrayList vs LinkedList

| Feature | ArrayList | LinkedList |
| :--- | :--- | :--- |
| Access by index | O(1) ⚡ | O(n) 🐢 |
| Add at end | O(1) amortized | O(1) |
| Add at beginning | O(n) 🐢 | O(1) ⚡ |
| Add in middle | O(n) | O(n) |
| Memory | Less | More (stores links) |
| Iterator remove | Same | Same |
| Cache performance | Better | Worse |

---

## Common Use Cases

### 1. Browser History (Stack)
```java
LinkedList<String> history = new LinkedList<>();

// Visit pages
history.push("google.com");
history.push("github.com");
history.push("stackoverflow.com");

// Go back
System.out.println("Current: " + history.peek());  // stackoverflow.com
history.pop();
System.out.println("Now at: " + history.peek());   // github.com
```

### 2. Print Queue (FIFO)
```java
LinkedList<String> printQueue = new LinkedList<>();

// Add print jobs
printQueue.offer("Document1.pdf");
printQueue.offer("Image.png");
printQueue.offer("Report.docx");

// Process print jobs
while (!printQueue.isEmpty()) {
    System.out.println("Printing: " + printQueue.poll());
}
```

### 3. Undo/Redo Feature
```java
LinkedList<String> undoStack = new LinkedList<>();
LinkedList<String> redoStack = new LinkedList<>();

// Actions
undoStack.push("Type 'Hello'");
undoStack.push("Type ' World'");
undoStack.push("Delete 'd'");

// Undo
String action = undoStack.pop();
redoStack.push(action);
System.out.println("Undid: " + action);  // Delete 'd'

// Redo
action = redoStack.pop();
undoStack.push(action);
System.out.println("Redid: " + action);  // Delete 'd'
```

---

## Summary

| Feature | LinkedList |
| :--- | :--- |
| **Ordering** | Maintains insertion order |
| **Duplicates** | Allowed |
| **Null elements** | Allowed |
| **Thread-safe** | No |
| **Implements** | List, Deque, Queue |
| **Best for** | Frequent add/remove at ends, Queue/Stack operations |
| **Avoid for** | Random access by index |

---

**You now have a complete understanding of LinkedList!** 🎉
