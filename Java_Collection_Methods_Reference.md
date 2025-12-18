# Java Collection Methods Reference

This document provides a complete reference for **every built-in method** in Java Collections with detailed explanations and examples.

---

## Table of Contents
1. [Collection Interface Methods](#1-collection-interface-methods)
2. [List Interface Methods](#2-list-interface-methods)
3. [Set Interface Methods](#3-set-interface-methods)
4. [Map Interface Methods](#4-map-interface-methods)
5. [Queue Interface Methods](#5-queue-interface-methods)
6. [Deque Interface Methods](#6-deque-interface-methods)

---

## 1. Collection Interface Methods

These methods are available to **all** collections (List, Set, Queue).

---

### `add(E element)`
**Description:** Adds an element to the collection.
**Returns:** `true` if the collection changed.

```java
List<String> names = new ArrayList<>();
boolean added = names.add("Alice");
System.out.println(added);  // true
System.out.println(names);  // [Alice]
```

---

### `addAll(Collection c)`
**Description:** Adds all elements from another collection.
**Returns:** `true` if the collection changed.

```java
List<String> list1 = new ArrayList<>();
list1.add("A");
list1.add("B");

List<String> list2 = new ArrayList<>();
list2.add("C");
list2.add("D");

list1.addAll(list2);
System.out.println(list1);  // [A, B, C, D]
```

---

### `remove(Object o)`
**Description:** Removes the first occurrence of the specified element.
**Returns:** `true` if the element was found and removed.

```java
List<String> fruits = new ArrayList<>();
fruits.add("Apple");
fruits.add("Banana");
fruits.add("Apple");

fruits.remove("Apple");  // Removes FIRST occurrence only
System.out.println(fruits);  // [Banana, Apple]
```

---

### `removeAll(Collection c)`
**Description:** Removes all elements that are also in the specified collection.

```java
List<Integer> numbers = new ArrayList<>();
numbers.add(1);
numbers.add(2);
numbers.add(3);
numbers.add(4);

List<Integer> toRemove = Arrays.asList(2, 4);
numbers.removeAll(toRemove);
System.out.println(numbers);  // [1, 3]
```

---

### `retainAll(Collection c)`
**Description:** Keeps ONLY elements that are in the specified collection (intersection).

```java
List<Integer> numbers = new ArrayList<>();
numbers.add(1);
numbers.add(2);
numbers.add(3);
numbers.add(4);

List<Integer> toKeep = Arrays.asList(2, 4, 6);
numbers.retainAll(toKeep);
System.out.println(numbers);  // [2, 4]
```

---

### `clear()`
**Description:** Removes ALL elements from the collection.

```java
List<String> items = new ArrayList<>();
items.add("A");
items.add("B");
items.clear();
System.out.println(items);  // []
System.out.println(items.size());  // 0
```

---

### `contains(Object o)`
**Description:** Checks if the collection contains a specific element.
**Returns:** `true` if found.

```java
List<String> colors = new ArrayList<>();
colors.add("Red");
colors.add("Blue");

System.out.println(colors.contains("Red"));    // true
System.out.println(colors.contains("Green"));  // false
```

---

### `containsAll(Collection c)`
**Description:** Checks if the collection contains ALL elements from another collection.

```java
List<Integer> main = Arrays.asList(1, 2, 3, 4, 5);
List<Integer> check = Arrays.asList(2, 4);

System.out.println(main.containsAll(check));  // true

List<Integer> check2 = Arrays.asList(2, 6);
System.out.println(main.containsAll(check2));  // false
```

---

### `isEmpty()`
**Description:** Checks if the collection has no elements.

```java
List<String> list = new ArrayList<>();
System.out.println(list.isEmpty());  // true

list.add("Item");
System.out.println(list.isEmpty());  // false
```

---

### `size()`
**Description:** Returns the number of elements in the collection.

```java
List<String> items = new ArrayList<>();
items.add("A");
items.add("B");
items.add("C");
System.out.println(items.size());  // 3
```

---

### `toArray()`
**Description:** Converts the collection to an array.

```java
List<String> list = new ArrayList<>();
list.add("One");
list.add("Two");

Object[] array = list.toArray();
System.out.println(Arrays.toString(array));  // [One, Two]

// With typed array
String[] typedArray = list.toArray(new String[0]);
System.out.println(Arrays.toString(typedArray));  // [One, Two]
```

---

### `iterator()`
**Description:** Returns an Iterator to traverse elements.

```java
List<String> names = Arrays.asList("Alice", "Bob", "Charlie");
Iterator<String> it = names.iterator();

while (it.hasNext()) {
    String name = it.next();
    System.out.println(name);
}
// Output:
// Alice
// Bob
// Charlie
```

---

## 2. List Interface Methods

Lists have all `Collection` methods PLUS these index-based methods.

---

### `get(int index)`
**Description:** Returns the element at the specified position.
**Throws:** `IndexOutOfBoundsException` if index is invalid.

```java
List<String> colors = Arrays.asList("Red", "Green", "Blue");
System.out.println(colors.get(0));  // Red
System.out.println(colors.get(2));  // Blue
// colors.get(5);  // Throws IndexOutOfBoundsException!
```

---

### `set(int index, E element)`
**Description:** Replaces the element at the specified position.
**Returns:** The old element that was replaced.

```java
List<String> fruits = new ArrayList<>();
fruits.add("Apple");
fruits.add("Banana");

String old = fruits.set(1, "Blueberry");
System.out.println(old);     // Banana
System.out.println(fruits);  // [Apple, Blueberry]
```

---

### `add(int index, E element)`
**Description:** Inserts an element at the specified position. Shifts existing elements to the right.

```java
List<String> letters = new ArrayList<>();
letters.add("A");
letters.add("C");

letters.add(1, "B");  // Insert at index 1
System.out.println(letters);  // [A, B, C]
```

---

### `remove(int index)`
**Description:** Removes the element at the specified position.
**Returns:** The removed element.

```java
List<String> items = new ArrayList<>();
items.add("First");
items.add("Second");
items.add("Third");

String removed = items.remove(1);
System.out.println(removed);  // Second
System.out.println(items);    // [First, Third]
```

---

### `indexOf(Object o)`
**Description:** Returns the index of the FIRST occurrence.
**Returns:** `-1` if not found.

```java
List<String> items = Arrays.asList("A", "B", "C", "B", "D");
System.out.println(items.indexOf("B"));  // 1 (first occurrence)
System.out.println(items.indexOf("Z"));  // -1 (not found)
```

---

### `lastIndexOf(Object o)`
**Description:** Returns the index of the LAST occurrence.
**Returns:** `-1` if not found.

```java
List<String> items = Arrays.asList("A", "B", "C", "B", "D");
System.out.println(items.lastIndexOf("B"));  // 3 (last occurrence)
```

---

### `subList(int fromIndex, int toIndex)`
**Description:** Returns a VIEW of a portion of the list.
**Note:** `fromIndex` is inclusive, `toIndex` is exclusive.

```java
List<Integer> numbers = new ArrayList<>(Arrays.asList(0, 1, 2, 3, 4, 5));
List<Integer> sub = numbers.subList(2, 5);  // Elements at index 2, 3, 4
System.out.println(sub);  // [2, 3, 4]

// Changes to subList affect the original!
sub.set(0, 99);
System.out.println(numbers);  // [0, 1, 99, 3, 4, 5]
```

---

### `sort(Comparator c)`
**Description:** Sorts the list using the specified comparator.

```java
List<String> names = new ArrayList<>();
names.add("Charlie");
names.add("Alice");
names.add("Bob");

// Natural order (alphabetical)
names.sort(Comparator.naturalOrder());
System.out.println(names);  // [Alice, Bob, Charlie]

// Reverse order
names.sort(Comparator.reverseOrder());
System.out.println(names);  // [Charlie, Bob, Alice]

// By length
names.sort(Comparator.comparingInt(String::length));
System.out.println(names);  // [Bob, Alice, Charlie]
```

---

### LinkedList Specific Methods

### `addFirst(E e)` / `addLast(E e)`
**Description:** Adds element to beginning/end.

```java
LinkedList<String> list = new LinkedList<>();
list.addFirst("First");
list.addLast("Last");
list.addFirst("New First");
System.out.println(list);  // [New First, First, Last]
```

---

### `getFirst()` / `getLast()`
**Description:** Returns first/last element.
**Throws:** `NoSuchElementException` if empty.

```java
LinkedList<Integer> numbers = new LinkedList<>(Arrays.asList(1, 2, 3));
System.out.println(numbers.getFirst());  // 1
System.out.println(numbers.getLast());   // 3
```

---

### `removeFirst()` / `removeLast()`
**Description:** Removes and returns first/last element.

```java
LinkedList<String> list = new LinkedList<>(Arrays.asList("A", "B", "C"));
System.out.println(list.removeFirst());  // A
System.out.println(list.removeLast());   // C
System.out.println(list);                // [B]
```

---

## 3. Set Interface Methods

Sets use the same methods as `Collection`. The key difference is behavior:

### `add(E element)` - Set Behavior
**Description:** Adds element only if not already present.
**Returns:** `false` if element already exists.

```java
Set<String> uniqueNames = new HashSet<>();
System.out.println(uniqueNames.add("Alice"));  // true
System.out.println(uniqueNames.add("Bob"));    // true
System.out.println(uniqueNames.add("Alice"));  // false (duplicate!)
System.out.println(uniqueNames);  // [Alice, Bob]
```

---

### TreeSet Specific Methods

### `first()` / `last()`
**Description:** Returns smallest/largest element.

```java
TreeSet<Integer> numbers = new TreeSet<>(Arrays.asList(5, 2, 8, 1, 9));
System.out.println(numbers.first());  // 1
System.out.println(numbers.last());   // 9
```

---

### `lower(E e)` / `higher(E e)`
**Description:** Returns element strictly less than / greater than given element.

```java
TreeSet<Integer> numbers = new TreeSet<>(Arrays.asList(10, 20, 30, 40, 50));
System.out.println(numbers.lower(30));   // 20 (strictly less than 30)
System.out.println(numbers.higher(30));  // 40 (strictly greater than 30)
System.out.println(numbers.lower(10));   // null (nothing less than 10)
```

---

### `floor(E e)` / `ceiling(E e)`
**Description:** Returns element less than or equal / greater than or equal.

```java
TreeSet<Integer> numbers = new TreeSet<>(Arrays.asList(10, 20, 30, 40, 50));
System.out.println(numbers.floor(30));    // 30 (equal to 30)
System.out.println(numbers.ceiling(25));  // 30 (smallest >= 25)
```

---

### `headSet(E toElement)` / `tailSet(E fromElement)`
**Description:** Returns a view of elements before/after a given element.

```java
TreeSet<Integer> numbers = new TreeSet<>(Arrays.asList(1, 2, 3, 4, 5));
System.out.println(numbers.headSet(3));  // [1, 2] (elements < 3)
System.out.println(numbers.tailSet(3));  // [3, 4, 5] (elements >= 3)
```

---

## 4. Map Interface Methods

Maps store key-value pairs. They do NOT extend Collection.

---

### `put(K key, V value)`
**Description:** Associates value with key. Replaces existing value if key exists.
**Returns:** Previous value or `null`.

```java
Map<String, Integer> scores = new HashMap<>();
System.out.println(scores.put("Alice", 90));  // null (new key)
System.out.println(scores.put("Alice", 95));  // 90 (old value returned)
System.out.println(scores);  // {Alice=95}
```

---

### `putAll(Map m)`
**Description:** Copies all mappings from another map.

```java
Map<String, Integer> map1 = new HashMap<>();
map1.put("A", 1);

Map<String, Integer> map2 = new HashMap<>();
map2.put("B", 2);
map2.put("C", 3);

map1.putAll(map2);
System.out.println(map1);  // {A=1, B=2, C=3}
```

---

### `putIfAbsent(K key, V value)`
**Description:** Adds the key-value pair ONLY if the key doesn't exist.
**Returns:** Current value or `null` if added.

```java
Map<String, Integer> ages = new HashMap<>();
ages.put("Alice", 25);

ages.putIfAbsent("Alice", 30);  // Ignored - key exists
ages.putIfAbsent("Bob", 28);    // Added - key doesn't exist

System.out.println(ages);  // {Alice=25, Bob=28}
```

---

### `get(Object key)`
**Description:** Returns the value for the specified key.
**Returns:** `null` if key not found.

```java
Map<String, String> capitals = new HashMap<>();
capitals.put("India", "Delhi");
capitals.put("Japan", "Tokyo");

System.out.println(capitals.get("India"));   // Delhi
System.out.println(capitals.get("France"));  // null
```

---

### `getOrDefault(Object key, V defaultValue)`
**Description:** Returns value for key, or default if key not found.

```java
Map<String, Integer> counts = new HashMap<>();
counts.put("Apple", 5);

System.out.println(counts.getOrDefault("Apple", 0));   // 5
System.out.println(counts.getOrDefault("Banana", 0));  // 0 (default)
```

---

### `remove(Object key)`
**Description:** Removes the mapping for a key.
**Returns:** The removed value or `null`.

```java
Map<String, Integer> map = new HashMap<>();
map.put("A", 1);
map.put("B", 2);

System.out.println(map.remove("A"));  // 1
System.out.println(map.remove("Z"));  // null (key not found)
System.out.println(map);  // {B=2}
```

---

### `remove(Object key, Object value)`
**Description:** Removes entry ONLY if the key maps to the specified value.
**Returns:** `true` if removed.

```java
Map<String, Integer> map = new HashMap<>();
map.put("A", 1);

System.out.println(map.remove("A", 2));  // false (value doesn't match)
System.out.println(map.remove("A", 1));  // true
System.out.println(map);  // {}
```

---

### `replace(K key, V value)`
**Description:** Replaces value ONLY if key exists.
**Returns:** Old value or `null`.

```java
Map<String, Integer> map = new HashMap<>();
map.put("A", 1);

System.out.println(map.replace("A", 10));  // 1 (old value)
System.out.println(map.replace("B", 20));  // null (key doesn't exist)
System.out.println(map);  // {A=10}
```

---

### `containsKey(Object key)` / `containsValue(Object value)`
**Description:** Checks if map contains specified key/value.

```java
Map<String, String> map = new HashMap<>();
map.put("name", "Alice");
map.put("city", "NYC");

System.out.println(map.containsKey("name"));    // true
System.out.println(map.containsKey("age"));     // false
System.out.println(map.containsValue("Alice")); // true
System.out.println(map.containsValue("Bob"));   // false
```

---

### `keySet()`
**Description:** Returns a Set view of all keys.

```java
Map<String, Integer> scores = new HashMap<>();
scores.put("Alice", 90);
scores.put("Bob", 85);

Set<String> keys = scores.keySet();
System.out.println(keys);  // [Alice, Bob]

for (String key : keys) {
    System.out.println(key + ": " + scores.get(key));
}
```

---

### `values()`
**Description:** Returns a Collection view of all values.

```java
Map<String, Integer> scores = new HashMap<>();
scores.put("Alice", 90);
scores.put("Bob", 85);

Collection<Integer> vals = scores.values();
System.out.println(vals);  // [90, 85]
```

---

### `entrySet()`
**Description:** Returns a Set of key-value pairs (Map.Entry objects).

```java
Map<String, Integer> ages = new HashMap<>();
ages.put("Alice", 25);
ages.put("Bob", 30);

for (Map.Entry<String, Integer> entry : ages.entrySet()) {
    System.out.println(entry.getKey() + " is " + entry.getValue() + " years old");
}
// Output:
// Alice is 25 years old
// Bob is 30 years old
```

---

### `compute(K key, BiFunction)`
**Description:** Computes a new value for a key.

```java
Map<String, Integer> wordCount = new HashMap<>();
wordCount.put("hello", 1);

// Increment count
wordCount.compute("hello", (key, oldValue) -> oldValue + 1);
wordCount.compute("world", (key, oldValue) -> oldValue == null ? 1 : oldValue + 1);

System.out.println(wordCount);  // {hello=2, world=1}
```

---

### `merge(K key, V value, BiFunction)`
**Description:** Merges a value with existing value using a function.

```java
Map<String, Integer> counts = new HashMap<>();
counts.put("A", 5);

// If key exists, add values. If not, put new value.
counts.merge("A", 3, Integer::sum);  // 5 + 3 = 8
counts.merge("B", 2, Integer::sum);  // B didn't exist, put 2

System.out.println(counts);  // {A=8, B=2}
```

---

## 5. Queue Interface Methods

Queues are designed for holding elements before processing.

| Operation | Throws Exception | Returns Special Value |
| :--- | :--- | :--- |
| Insert | `add(e)` | `offer(e)` |
| Remove | `remove()` | `poll()` |
| Examine | `element()` | `peek()` |

---

### `offer(E e)`
**Description:** Inserts element at tail. Returns `false` if full (capacity-restricted queues).

```java
Queue<String> queue = new LinkedList<>();
queue.offer("First");
queue.offer("Second");
queue.offer("Third");
System.out.println(queue);  // [First, Second, Third]
```

---

### `poll()`
**Description:** Removes and returns head element.
**Returns:** `null` if queue is empty.

```java
Queue<String> queue = new LinkedList<>();
queue.offer("A");
queue.offer("B");

System.out.println(queue.poll());  // A
System.out.println(queue.poll());  // B
System.out.println(queue.poll());  // null (empty)
```

---

### `peek()`
**Description:** Returns head element WITHOUT removing.
**Returns:** `null` if queue is empty.

```java
Queue<String> queue = new LinkedList<>();
queue.offer("First");
queue.offer("Second");

System.out.println(queue.peek());  // First (not removed)
System.out.println(queue.peek());  // First (still there)
System.out.println(queue.size());  // 2
```

---

### `add(E e)`
**Description:** Inserts element. Throws exception if capacity full.

```java
Queue<Integer> queue = new LinkedList<>();
queue.add(1);
queue.add(2);
System.out.println(queue);  // [1, 2]
```

---

### `remove()`
**Description:** Removes and returns head.
**Throws:** `NoSuchElementException` if empty.

```java
Queue<String> queue = new LinkedList<>();
queue.add("Only");

System.out.println(queue.remove());  // Only
// queue.remove();  // Throws NoSuchElementException!
```

---

### `element()`
**Description:** Returns head without removing.
**Throws:** `NoSuchElementException` if empty.

```java
Queue<String> queue = new LinkedList<>();
queue.add("First");
System.out.println(queue.element());  // First
```

---

## 6. Deque Interface Methods

Deque (Double-Ended Queue) allows operations at both ends.

---

### Head Operations

### `addFirst(E e)` / `offerFirst(E e)`
**Description:** Inserts at the front.

```java
Deque<String> deque = new ArrayDeque<>();
deque.addFirst("Second");
deque.addFirst("First");
System.out.println(deque);  // [First, Second]
```

---

### `removeFirst()` / `pollFirst()`
**Description:** Removes and returns front element.

```java
Deque<String> deque = new ArrayDeque<>();
deque.add("A");
deque.add("B");

System.out.println(deque.removeFirst());  // A
System.out.println(deque.pollFirst());    // B
System.out.println(deque.pollFirst());    // null (empty, no exception)
```

---

### `getFirst()` / `peekFirst()`
**Description:** Returns front element without removing.

```java
Deque<String> deque = new ArrayDeque<>();
deque.add("Front");
deque.add("Back");

System.out.println(deque.getFirst());   // Front
System.out.println(deque.peekFirst());  // Front
```

---

### Tail Operations

### `addLast(E e)` / `offerLast(E e)`
**Description:** Inserts at the end.

```java
Deque<String> deque = new ArrayDeque<>();
deque.addLast("First");
deque.addLast("Second");
System.out.println(deque);  // [First, Second]
```

---

### `removeLast()` / `pollLast()`
**Description:** Removes and returns last element.

```java
Deque<String> deque = new ArrayDeque<>();
deque.add("A");
deque.add("B");
deque.add("C");

System.out.println(deque.removeLast());  // C
System.out.println(deque.pollLast());    // B
```

---

### `getLast()` / `peekLast()`
**Description:** Returns last element without removing.

```java
Deque<String> deque = new ArrayDeque<>();
deque.add("First");
deque.add("Last");

System.out.println(deque.getLast());   // Last
System.out.println(deque.peekLast());  // Last
```

---

### Stack Operations

### `push(E e)`
**Description:** Pushes element onto stack (front of deque).

```java
Deque<String> stack = new ArrayDeque<>();
stack.push("Bottom");
stack.push("Middle");
stack.push("Top");
System.out.println(stack);  // [Top, Middle, Bottom]
```

---

### `pop()`
**Description:** Pops element from stack (removes from front).
**Throws:** `NoSuchElementException` if empty.

```java
Deque<String> stack = new ArrayDeque<>();
stack.push("A");
stack.push("B");

System.out.println(stack.pop());  // B (last pushed)
System.out.println(stack.pop());  // A
```

---

## Quick Reference Table

| Interface | Key Methods |
| :--- | :--- |
| **Collection** | `add`, `remove`, `contains`, `size`, `isEmpty`, `clear`, `iterator` |
| **List** | All Collection + `get`, `set`, `add(index)`, `remove(index)`, `indexOf`, `subList`, `sort` |
| **Set** | Same as Collection (no duplicates enforced) |
| **Map** | `put`, `get`, `remove`, `containsKey`, `keySet`, `values`, `entrySet` |
| **Queue** | `offer`, `poll`, `peek` (or `add`, `remove`, `element`) |
| **Deque** | `addFirst/Last`, `removeFirst/Last`, `peekFirst/Last`, `push`, `pop` |

---

**You now have a complete reference for Java Collection methods!** 🎉
