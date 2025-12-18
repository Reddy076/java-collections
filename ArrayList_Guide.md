# ArrayList - Complete Guide

## What is ArrayList?

`ArrayList` is a **resizable array** implementation of the `List` interface. It's the most commonly used collection in Java.

**Package:** `java.util.ArrayList`

```java
import java.util.ArrayList;
```

---

## When to Use ArrayList?

| ✅ Use ArrayList When | ❌ Avoid ArrayList When |
| :--- | :--- |
| You need fast access by index | You frequently insert/remove at the beginning |
| You mostly read data | You need thread-safety (use `Vector` or `CopyOnWriteArrayList`) |
| You iterate through elements often | Memory is extremely limited |
| Order matters and duplicates are allowed | |

---

## How ArrayList Works Internally

ArrayList uses an **array internally** that grows automatically when needed.

```
Initial State (capacity = 10):
┌───┬───┬───┬───┬───┬───┬───┬───┬───┬───┐
│ A │ B │ C │   │   │   │   │   │   │   │
└───┴───┴───┴───┴───┴───┴───┴───┴───┴───┘
  0   1   2   3   4   5   6   7   8   9

After adding more elements (capacity grows to 15):
┌───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┐
│ A │ B │ C │ D │ E │ F │ G │ H │ I │ J │ K │   │   │   │   │
└───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┘
```

**Growth Formula:** When full, capacity increases by 50% (`newCapacity = oldCapacity + oldCapacity/2`)

---

## Creating an ArrayList

### Basic Creation
```java
// Empty ArrayList
ArrayList<String> list1 = new ArrayList<>();

// ArrayList with initial capacity
ArrayList<String> list2 = new ArrayList<>(100);

// ArrayList from another collection
ArrayList<String> list3 = new ArrayList<>(Arrays.asList("A", "B", "C"));

// Using List interface (recommended)
List<String> list4 = new ArrayList<>();
```

### With Initial Values
```java
// Method 1: Using Arrays.asList()
List<String> fruits = new ArrayList<>(Arrays.asList("Apple", "Banana", "Cherry"));

// Method 2: Using List.of() (Java 9+) - creates immutable list first
List<String> colors = new ArrayList<>(List.of("Red", "Green", "Blue"));

// Method 3: Add one by one
List<Integer> numbers = new ArrayList<>();
numbers.add(1);
numbers.add(2);
numbers.add(3);
```

---

## All ArrayList Methods with Examples

### Adding Elements

#### `add(E element)`
Adds element to the end of the list.

```java
List<String> names = new ArrayList<>();
names.add("Alice");
names.add("Bob");
names.add("Charlie");
System.out.println(names);  // [Alice, Bob, Charlie]
```

#### `add(int index, E element)`
Inserts element at the specified position. Shifts existing elements to the right.

```java
List<String> letters = new ArrayList<>(Arrays.asList("A", "C", "D"));
letters.add(1, "B");  // Insert "B" at index 1
System.out.println(letters);  // [A, B, C, D]
```

#### `addAll(Collection c)`
Adds all elements from another collection.

```java
List<Integer> list1 = new ArrayList<>(Arrays.asList(1, 2, 3));
List<Integer> list2 = Arrays.asList(4, 5, 6);

list1.addAll(list2);
System.out.println(list1);  // [1, 2, 3, 4, 5, 6]
```

#### `addAll(int index, Collection c)`
Inserts all elements from another collection at the specified position.

```java
List<String> main = new ArrayList<>(Arrays.asList("A", "D"));
List<String> insert = Arrays.asList("B", "C");

main.addAll(1, insert);
System.out.println(main);  // [A, B, C, D]
```

---

### Accessing Elements

#### `get(int index)`
Returns the element at the specified position.

```java
List<String> colors = new ArrayList<>(Arrays.asList("Red", "Green", "Blue"));
System.out.println(colors.get(0));  // Red
System.out.println(colors.get(2));  // Blue

// Accessing invalid index throws exception
// colors.get(10);  // IndexOutOfBoundsException!
```

#### `getFirst()` / `getLast()` (Java 21+)
Returns first/last element.

```java
List<String> items = new ArrayList<>(Arrays.asList("First", "Middle", "Last"));
System.out.println(items.getFirst());  // First
System.out.println(items.getLast());   // Last
```

---

### Modifying Elements

#### `set(int index, E element)`
Replaces the element at the specified position.

```java
List<String> fruits = new ArrayList<>(Arrays.asList("Apple", "Banana", "Cherry"));
String old = fruits.set(1, "Blueberry");
System.out.println("Replaced: " + old);  // Replaced: Banana
System.out.println(fruits);  // [Apple, Blueberry, Cherry]
```

#### `replaceAll(UnaryOperator)`
Replaces each element with the result of the operator.

```java
List<String> names = new ArrayList<>(Arrays.asList("alice", "bob", "charlie"));
names.replaceAll(String::toUpperCase);
System.out.println(names);  // [ALICE, BOB, CHARLIE]

List<Integer> numbers = new ArrayList<>(Arrays.asList(1, 2, 3, 4, 5));
numbers.replaceAll(n -> n * 2);
System.out.println(numbers);  // [2, 4, 6, 8, 10]
```

---

### Removing Elements

#### `remove(int index)`
Removes the element at the specified position.

```java
List<String> items = new ArrayList<>(Arrays.asList("A", "B", "C", "D"));
String removed = items.remove(1);
System.out.println("Removed: " + removed);  // Removed: B
System.out.println(items);  // [A, C, D]
```

#### `remove(Object o)`
Removes the first occurrence of the specified element.

```java
List<String> names = new ArrayList<>(Arrays.asList("Alice", "Bob", "Alice", "Charlie"));
boolean removed = names.remove("Alice");
System.out.println("Removed: " + removed);  // Removed: true
System.out.println(names);  // [Bob, Alice, Charlie]
```

> [!WARNING]
> For `ArrayList<Integer>`, `remove(1)` removes element at index 1, not the number 1!
> Use `remove(Integer.valueOf(1))` to remove the value 1.

```java
List<Integer> numbers = new ArrayList<>(Arrays.asList(1, 2, 3, 4, 5));
numbers.remove(1);  // Removes element at index 1 (which is 2)
System.out.println(numbers);  // [1, 3, 4, 5]

numbers.remove(Integer.valueOf(3));  // Removes the value 3
System.out.println(numbers);  // [1, 4, 5]
```

#### `removeAll(Collection c)`
Removes all elements that are in the specified collection.

```java
List<Integer> numbers = new ArrayList<>(Arrays.asList(1, 2, 3, 4, 5, 6));
List<Integer> toRemove = Arrays.asList(2, 4, 6);
numbers.removeAll(toRemove);
System.out.println(numbers);  // [1, 3, 5]
```

#### `removeIf(Predicate)`
Removes all elements that match the given condition.

```java
List<Integer> numbers = new ArrayList<>(Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10));
numbers.removeIf(n -> n % 2 == 0);  // Remove even numbers
System.out.println(numbers);  // [1, 3, 5, 7, 9]

List<String> names = new ArrayList<>(Arrays.asList("Alice", "Bob", "Charlie", "Al"));
names.removeIf(name -> name.length() < 4);  // Remove short names
System.out.println(names);  // [Alice, Charlie]
```

#### `clear()`
Removes all elements from the list.

```java
List<String> items = new ArrayList<>(Arrays.asList("A", "B", "C"));
items.clear();
System.out.println(items);  // []
System.out.println(items.size());  // 0
```

#### `retainAll(Collection c)`
Keeps only elements that are in the specified collection (intersection).

```java
List<Integer> list1 = new ArrayList<>(Arrays.asList(1, 2, 3, 4, 5));
List<Integer> list2 = Arrays.asList(3, 4, 5, 6, 7);
list1.retainAll(list2);
System.out.println(list1);  // [3, 4, 5]
```

---

### Searching Elements

#### `contains(Object o)`
Checks if the list contains the specified element.

```java
List<String> fruits = new ArrayList<>(Arrays.asList("Apple", "Banana", "Cherry"));
System.out.println(fruits.contains("Banana"));  // true
System.out.println(fruits.contains("Mango"));   // false
```

#### `containsAll(Collection c)`
Checks if the list contains all elements from the specified collection.

```java
List<Integer> numbers = new ArrayList<>(Arrays.asList(1, 2, 3, 4, 5));
System.out.println(numbers.containsAll(Arrays.asList(2, 4)));     // true
System.out.println(numbers.containsAll(Arrays.asList(2, 4, 10))); // false
```

#### `indexOf(Object o)`
Returns the index of the first occurrence. Returns -1 if not found.

```java
List<String> items = new ArrayList<>(Arrays.asList("A", "B", "C", "B", "D"));
System.out.println(items.indexOf("B"));   // 1
System.out.println(items.indexOf("Z"));   // -1
```

#### `lastIndexOf(Object o)`
Returns the index of the last occurrence. Returns -1 if not found.

```java
List<String> items = new ArrayList<>(Arrays.asList("A", "B", "C", "B", "D"));
System.out.println(items.lastIndexOf("B"));  // 3
```

---

### Size and Empty Check

#### `size()`
Returns the number of elements in the list.

```java
List<String> items = new ArrayList<>(Arrays.asList("A", "B", "C"));
System.out.println(items.size());  // 3
```

#### `isEmpty()`
Returns true if the list has no elements.

```java
List<String> empty = new ArrayList<>();
List<String> notEmpty = new ArrayList<>(Arrays.asList("A"));

System.out.println(empty.isEmpty());     // true
System.out.println(notEmpty.isEmpty());  // false
```

---

### Sublists and Views

#### `subList(int fromIndex, int toIndex)`
Returns a view of a portion of the list. Changes to the sublist affect the original.

```java
List<Integer> numbers = new ArrayList<>(Arrays.asList(0, 1, 2, 3, 4, 5, 6, 7, 8, 9));
List<Integer> sub = numbers.subList(3, 7);  // Elements at indices 3, 4, 5, 6
System.out.println(sub);  // [3, 4, 5, 6]

// Modifying sublist affects original
sub.set(0, 100);
System.out.println(numbers);  // [0, 1, 2, 100, 4, 5, 6, 7, 8, 9]

// Clearing sublist removes from original
sub.clear();
System.out.println(numbers);  // [0, 1, 2, 7, 8, 9]
```

---

### Sorting

#### `sort(Comparator c)`
Sorts the list using the specified comparator.

```java
List<String> names = new ArrayList<>(Arrays.asList("Charlie", "Alice", "Bob"));

// Natural order (alphabetical)
names.sort(Comparator.naturalOrder());
System.out.println(names);  // [Alice, Bob, Charlie]

// Reverse order
names.sort(Comparator.reverseOrder());
System.out.println(names);  // [Charlie, Bob, Alice]

// By length
names.sort(Comparator.comparingInt(String::length));
System.out.println(names);  // [Bob, Alice, Charlie]

// By length descending
names.sort(Comparator.comparingInt(String::length).reversed());
System.out.println(names);  // [Charlie, Alice, Bob]
```

#### Using `Collections.sort()`
```java
List<Integer> numbers = new ArrayList<>(Arrays.asList(5, 2, 8, 1, 9));
Collections.sort(numbers);
System.out.println(numbers);  // [1, 2, 5, 8, 9]

Collections.sort(numbers, Collections.reverseOrder());
System.out.println(numbers);  // [9, 8, 5, 2, 1]
```

---

### Converting

#### `toArray()`
Converts the list to an array.

```java
List<String> list = new ArrayList<>(Arrays.asList("A", "B", "C"));

// To Object array
Object[] objArray = list.toArray();
System.out.println(Arrays.toString(objArray));  // [A, B, C]

// To typed array
String[] strArray = list.toArray(new String[0]);
System.out.println(Arrays.toString(strArray));  // [A, B, C]
```

---

### Iterating

#### Using for-each Loop
```java
List<String> fruits = new ArrayList<>(Arrays.asList("Apple", "Banana", "Cherry"));

for (String fruit : fruits) {
    System.out.println(fruit);
}
```

#### Using for Loop with Index
```java
List<String> fruits = new ArrayList<>(Arrays.asList("Apple", "Banana", "Cherry"));

for (int i = 0; i < fruits.size(); i++) {
    System.out.println(i + ": " + fruits.get(i));
}
```

#### Using Iterator
```java
List<String> fruits = new ArrayList<>(Arrays.asList("Apple", "Banana", "Cherry"));
Iterator<String> it = fruits.iterator();

while (it.hasNext()) {
    String fruit = it.next();
    System.out.println(fruit);
}
```

#### Using forEach()
```java
List<String> fruits = new ArrayList<>(Arrays.asList("Apple", "Banana", "Cherry"));

fruits.forEach(System.out::println);

// With lambda
fruits.forEach(fruit -> System.out.println("Fruit: " + fruit));
```

#### Using ListIterator (bidirectional)
```java
List<String> items = new ArrayList<>(Arrays.asList("A", "B", "C"));
ListIterator<String> it = items.listIterator();

// Forward
while (it.hasNext()) {
    System.out.println("Forward: " + it.next());
}

// Backward
while (it.hasPrevious()) {
    System.out.println("Backward: " + it.previous());
}
```

---

### Stream Operations

#### `stream()`
Returns a sequential stream for functional operations.

```java
List<Integer> numbers = new ArrayList<>(Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10));

// Filter and collect
List<Integer> evens = numbers.stream()
        .filter(n -> n % 2 == 0)
        .collect(Collectors.toList());
System.out.println(evens);  // [2, 4, 6, 8, 10]

// Map and collect
List<Integer> squared = numbers.stream()
        .map(n -> n * n)
        .collect(Collectors.toList());
System.out.println(squared);  // [1, 4, 9, 16, 25, 36, 49, 64, 81, 100]

// Sum
int sum = numbers.stream().mapToInt(Integer::intValue).sum();
System.out.println("Sum: " + sum);  // Sum: 55

// Find any
Optional<Integer> first = numbers.stream().filter(n -> n > 5).findFirst();
System.out.println("First > 5: " + first.get());  // First > 5: 6
```

---

## Performance Characteristics

| Operation | Time Complexity | Notes |
| :--- | :--- | :--- |
| `get(index)` | O(1) | Constant time - direct array access |
| `add(element)` | O(1) amortized | O(n) when array needs to grow |
| `add(index, element)` | O(n) | Shifts elements to the right |
| `remove(index)` | O(n) | Shifts elements to the left |
| `remove(object)` | O(n) | Linear search + shift |
| `contains(object)` | O(n) | Linear search |
| `size()` | O(1) | Constant time |
| `isEmpty()` | O(1) | Constant time |

---

## Common Use Cases

### 1. Shopping Cart
```java
List<String> cart = new ArrayList<>();
cart.add("Laptop");
cart.add("Mouse");
cart.add("Keyboard");

// Remove item
cart.remove("Mouse");

// Display items
System.out.println("Cart items:");
cart.forEach(item -> System.out.println("- " + item));
```

### 2. Student Grades
```java
List<Integer> grades = new ArrayList<>(Arrays.asList(85, 92, 78, 95, 88));

// Calculate average
double avg = grades.stream().mapToInt(Integer::intValue).average().orElse(0);
System.out.println("Average: " + avg);  // Average: 87.6

// Find max
int max = Collections.max(grades);
System.out.println("Highest: " + max);  // Highest: 95
```

### 3. To-Do List
```java
List<String> todos = new ArrayList<>();
todos.add("Wake up");
todos.add("Exercise");
todos.add("Breakfast");
todos.add("Work");

// Mark as done (remove)
todos.remove("Exercise");

// Add new task at specific position
todos.add(1, "Meditation");

System.out.println(todos);  // [Wake up, Meditation, Breakfast, Work]
```

---

## Best Practices

1. **Use the interface type** for declaration:
   ```java
   List<String> list = new ArrayList<>();  // Good
   ArrayList<String> list = new ArrayList<>();  // Avoid
   ```

2. **Set initial capacity** if you know the size:
   ```java
   List<String> list = new ArrayList<>(1000);
   ```

3. **Use `isEmpty()` instead of `size() == 0`**:
   ```java
   if (list.isEmpty()) { }  // Good
   if (list.size() == 0) { }  // Works but less readable
   ```

4. **Be careful with concurrent modification**:
   ```java
   // Wrong - ConcurrentModificationException
   for (String item : list) {
       if (item.equals("remove")) {
           list.remove(item);  // Don't do this!
       }
   }
   
   // Correct - Use Iterator
   Iterator<String> it = list.iterator();
   while (it.hasNext()) {
       if (it.next().equals("remove")) {
           it.remove();  // Safe
       }
   }
   
   // Or use removeIf
   list.removeIf(item -> item.equals("remove"));
   ```

---

## Summary

| Feature | ArrayList |
| :--- | :--- |
| **Ordering** | Maintains insertion order |
| **Duplicates** | Allowed |
| **Null elements** | Allowed |
| **Thread-safe** | No (use `Collections.synchronizedList()` or `CopyOnWriteArrayList`) |
| **Best for** | Random access, iteration |
| **Avoid for** | Frequent insert/remove at beginning |

---

**You now have a complete understanding of ArrayList!** 🎉
