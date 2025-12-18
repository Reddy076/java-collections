# HashSet - Complete Guide

## What is HashSet?

`HashSet` is a collection that stores **unique elements** with **no guaranteed order**. It uses a hash table internally for fast operations.

**Package:** `java.util.HashSet`

```java
import java.util.HashSet;
```

---

## When to Use HashSet?

| ✅ Use HashSet When | ❌ Avoid HashSet When |
| :--- | :--- |
| You need unique elements only | You need to maintain insertion order |
| Order doesn't matter | You need sorted elements |
| You need fast `add`, `remove`, `contains` | You need to access by index |
| You want to remove duplicates | |

---

## How HashSet Works Internally

HashSet uses a **HashMap** internally. Elements are stored as keys with a dummy value.

```
Hashing Process:

Element "Apple" → hashCode() → 123456 → bucket index → stored

Bucket Array:
┌───┬───┬───┬───┬───┬───┬───┬───┐
│   │ A │   │ B │   │ C │   │   │
└───┴───┴───┴───┴───┴───┴───┴───┘
  0   1   2   3   4   5   6   7

Each bucket can have multiple elements (linked list or tree for collisions)
```

---

## Creating a HashSet

```java
// Empty HashSet
HashSet<String> set1 = new HashSet<>();

// With initial capacity
HashSet<String> set2 = new HashSet<>(100);

// With initial capacity and load factor
HashSet<String> set3 = new HashSet<>(100, 0.75f);

// From another collection
HashSet<String> set4 = new HashSet<>(Arrays.asList("A", "B", "C"));

// Using Set interface (recommended)
Set<String> set5 = new HashSet<>();
```

---

## All HashSet Methods with Examples

### Adding Elements

#### `add(E element)`
Adds element if not already present. Returns `true` if added, `false` if duplicate.

```java
Set<String> fruits = new HashSet<>();
System.out.println(fruits.add("Apple"));   // true (added)
System.out.println(fruits.add("Banana"));  // true (added)
System.out.println(fruits.add("Apple"));   // false (duplicate!)
System.out.println(fruits);  // [Apple, Banana] - order may vary
```

#### `addAll(Collection c)`
Adds all elements from another collection. Duplicates are ignored.

```java
Set<Integer> set1 = new HashSet<>(Arrays.asList(1, 2, 3));
Set<Integer> set2 = new HashSet<>(Arrays.asList(3, 4, 5));

set1.addAll(set2);
System.out.println(set1);  // [1, 2, 3, 4, 5] - 3 not duplicated
```

---

### Removing Elements

#### `remove(Object o)`
Removes the specified element. Returns `true` if found and removed.

```java
Set<String> colors = new HashSet<>(Arrays.asList("Red", "Green", "Blue"));
System.out.println(colors.remove("Green"));  // true
System.out.println(colors.remove("Yellow")); // false (not found)
System.out.println(colors);  // [Red, Blue]
```

#### `removeAll(Collection c)`
Removes all elements that are in the specified collection (set difference).

```java
Set<Integer> set1 = new HashSet<>(Arrays.asList(1, 2, 3, 4, 5));
Set<Integer> toRemove = new HashSet<>(Arrays.asList(2, 4));

set1.removeAll(toRemove);
System.out.println(set1);  // [1, 3, 5]
```

#### `removeIf(Predicate)`
Removes elements that match the condition.

```java
Set<Integer> numbers = new HashSet<>(Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10));
numbers.removeIf(n -> n % 2 == 0);  // Remove even numbers
System.out.println(numbers);  // [1, 3, 5, 7, 9]
```

#### `retainAll(Collection c)`
Keeps only elements that are in the specified collection (intersection).

```java
Set<Integer> set1 = new HashSet<>(Arrays.asList(1, 2, 3, 4, 5));
Set<Integer> set2 = new HashSet<>(Arrays.asList(3, 4, 5, 6, 7));

set1.retainAll(set2);
System.out.println(set1);  // [3, 4, 5]
```

#### `clear()`
Removes all elements.

```java
Set<String> set = new HashSet<>(Arrays.asList("A", "B", "C"));
set.clear();
System.out.println(set);  // []
```

---

### Searching

#### `contains(Object o)`
Checks if element exists. Very fast - O(1) average.

```java
Set<String> names = new HashSet<>(Arrays.asList("Alice", "Bob", "Charlie"));
System.out.println(names.contains("Bob"));    // true
System.out.println(names.contains("David"));  // false
```

#### `containsAll(Collection c)`
Checks if all elements from another collection are present.

```java
Set<Integer> main = new HashSet<>(Arrays.asList(1, 2, 3, 4, 5));
System.out.println(main.containsAll(Arrays.asList(2, 4)));     // true
System.out.println(main.containsAll(Arrays.asList(2, 4, 10))); // false
```

---

### Size and Empty Check

#### `size()`
Returns number of elements.

```java
Set<String> set = new HashSet<>(Arrays.asList("A", "B", "C"));
System.out.println(set.size());  // 3
```

#### `isEmpty()`
Returns `true` if set has no elements.

```java
Set<String> empty = new HashSet<>();
Set<String> notEmpty = new HashSet<>(Arrays.asList("A"));

System.out.println(empty.isEmpty());     // true
System.out.println(notEmpty.isEmpty());  // false
```

---

### Iterating

```java
Set<String> fruits = new HashSet<>(Arrays.asList("Apple", "Banana", "Cherry"));

// For-each loop
for (String fruit : fruits) {
    System.out.println(fruit);
}

// forEach method
fruits.forEach(System.out::println);

// Iterator
Iterator<String> it = fruits.iterator();
while (it.hasNext()) {
    System.out.println(it.next());
}

// Stream
fruits.stream().forEach(System.out::println);
```

---

### Converting

#### `toArray()`
Converts to array.

```java
Set<String> set = new HashSet<>(Arrays.asList("A", "B", "C"));

Object[] arr1 = set.toArray();
String[] arr2 = set.toArray(new String[0]);

System.out.println(Arrays.toString(arr2));  // [A, B, C]
```

---

## Set Operations

### Union (combine two sets)
```java
Set<Integer> set1 = new HashSet<>(Arrays.asList(1, 2, 3));
Set<Integer> set2 = new HashSet<>(Arrays.asList(3, 4, 5));

Set<Integer> union = new HashSet<>(set1);
union.addAll(set2);
System.out.println("Union: " + union);  // [1, 2, 3, 4, 5]
```

### Intersection (common elements)
```java
Set<Integer> set1 = new HashSet<>(Arrays.asList(1, 2, 3, 4));
Set<Integer> set2 = new HashSet<>(Arrays.asList(3, 4, 5, 6));

Set<Integer> intersection = new HashSet<>(set1);
intersection.retainAll(set2);
System.out.println("Intersection: " + intersection);  // [3, 4]
```

### Difference (elements in first but not second)
```java
Set<Integer> set1 = new HashSet<>(Arrays.asList(1, 2, 3, 4, 5));
Set<Integer> set2 = new HashSet<>(Arrays.asList(3, 4));

Set<Integer> difference = new HashSet<>(set1);
difference.removeAll(set2);
System.out.println("Difference: " + difference);  // [1, 2, 5]
```

### Symmetric Difference (elements in either but not both)
```java
Set<Integer> set1 = new HashSet<>(Arrays.asList(1, 2, 3));
Set<Integer> set2 = new HashSet<>(Arrays.asList(2, 3, 4));

Set<Integer> symmetricDiff = new HashSet<>(set1);
symmetricDiff.addAll(set2);  // Union first

Set<Integer> intersection = new HashSet<>(set1);
intersection.retainAll(set2);

symmetricDiff.removeAll(intersection);
System.out.println("Symmetric Difference: " + symmetricDiff);  // [1, 4]
```

---

## Performance Characteristics

| Operation | Time Complexity | Notes |
| :--- | :--- | :--- |
| `add(element)` | O(1) average | O(n) worst case (hash collisions) |
| `remove(element)` | O(1) average | |
| `contains(element)` | O(1) average | Very fast lookup |
| `size()` | O(1) | |
| `isEmpty()` | O(1) | |
| `iterator()` | O(n) | To traverse all elements |

---

## Null Handling

HashSet allows **one null element**.

```java
Set<String> set = new HashSet<>();
set.add(null);
set.add("A");
set.add(null);  // Ignored (duplicate)

System.out.println(set);  // [null, A]
System.out.println(set.contains(null));  // true
```

---

## Custom Objects in HashSet

For custom objects, you MUST override `hashCode()` and `equals()`.

```java
class Person {
    String name;
    int age;
    
    Person(String name, int age) {
        this.name = name;
        this.age = age;
    }
    
    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (o == null || getClass() != o.getClass()) return false;
        Person person = (Person) o;
        return age == person.age && Objects.equals(name, person.name);
    }
    
    @Override
    public int hashCode() {
        return Objects.hash(name, age);
    }
    
    @Override
    public String toString() {
        return name + "(" + age + ")";
    }
}

// Usage
Set<Person> people = new HashSet<>();
people.add(new Person("Alice", 25));
people.add(new Person("Bob", 30));
people.add(new Person("Alice", 25));  // Duplicate - ignored!

System.out.println(people);  // [Alice(25), Bob(30)]
```

> [!IMPORTANT]
> If you don't override `hashCode()` and `equals()`, HashSet will use the default object reference comparison, and duplicates won't be detected properly!

---

## Common Use Cases

### 1. Remove Duplicates from List
```java
List<Integer> listWithDuplicates = Arrays.asList(1, 2, 2, 3, 3, 3, 4, 4, 4, 4);
Set<Integer> unique = new HashSet<>(listWithDuplicates);
System.out.println(unique);  // [1, 2, 3, 4]

// Convert back to list
List<Integer> uniqueList = new ArrayList<>(unique);
```

### 2. Check for Unique Elements
```java
List<String> names = Arrays.asList("Alice", "Bob", "Alice", "Charlie");
Set<String> seen = new HashSet<>();

for (String name : names) {
    if (!seen.add(name)) {
        System.out.println("Duplicate found: " + name);
    }
}
// Output: Duplicate found: Alice
```

### 3. Fast Lookup
```java
Set<String> validCodes = new HashSet<>(Arrays.asList("A001", "B002", "C003", "D004"));

String userCode = "B002";
if (validCodes.contains(userCode)) {
    System.out.println("Valid code!");
} else {
    System.out.println("Invalid code!");
}
```

### 4. Finding Common Elements
```java
Set<String> friends1 = new HashSet<>(Arrays.asList("Alice", "Bob", "Charlie", "David"));
Set<String> friends2 = new HashSet<>(Arrays.asList("Bob", "David", "Eve", "Frank"));

Set<String> mutualFriends = new HashSet<>(friends1);
mutualFriends.retainAll(friends2);
System.out.println("Mutual friends: " + mutualFriends);  // [Bob, David]
```

---

## Summary

| Feature | HashSet |
| :--- | :--- |
| **Ordering** | No order guarantee |
| **Duplicates** | Not allowed |
| **Null elements** | One null allowed |
| **Thread-safe** | No (use `Collections.synchronizedSet()` or `ConcurrentHashMap.newKeySet()`) |
| **Best for** | Fast add/remove/contains, removing duplicates |
| **Avoid for** | When order matters or need sorted elements |

---

**You now have a complete understanding of HashSet!** 🎉
