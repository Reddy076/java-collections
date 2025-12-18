# TreeSet - Complete Guide

## What is TreeSet?

`TreeSet` is a Set that stores elements in **sorted order**. It uses a Red-Black tree internally.

**Package:** `java.util.TreeSet`

```java
import java.util.TreeSet;
```

---

## When to Use TreeSet?

| ✅ Use TreeSet When | ❌ Avoid TreeSet When |
| :--- | :--- |
| You need unique elements in sorted order | You need fast add/remove (use HashSet) |
| You need navigation methods (first, last, lower, higher) | Order doesn't matter |
| You need range views (headSet, tailSet, subSet) | Elements are not Comparable |

---

## How TreeSet Works Internally

TreeSet uses a **Red-Black Tree** (self-balancing binary search tree).

```
TreeSet with [1, 5, 3, 7, 2]:

        3 (B)
       / \
     1(R)  5(B)
       \     \
       2(B)   7(R)

B = Black node, R = Red node
Left child < Parent < Right child
```

---

## Creating a TreeSet

```java
// Empty TreeSet (natural ordering)
TreeSet<Integer> set1 = new TreeSet<>();

// With custom comparator
TreeSet<String> set2 = new TreeSet<>(Comparator.reverseOrder());

// From another collection
TreeSet<Integer> set3 = new TreeSet<>(Arrays.asList(5, 2, 8, 1, 9));
System.out.println(set3);  // [1, 2, 5, 8, 9] - sorted!

// Using NavigableSet interface
NavigableSet<Integer> set4 = new TreeSet<>();
```

---

## All TreeSet Methods with Examples

### Adding Elements
```java
TreeSet<Integer> numbers = new TreeSet<>();
numbers.add(50);
numbers.add(20);
numbers.add(80);
numbers.add(10);
numbers.add(20);  // Ignored - duplicate
System.out.println(numbers);  // [10, 20, 50, 80] - sorted!
```

### Navigation Methods

#### `first()` / `last()`
Returns smallest/largest element.

```java
TreeSet<Integer> nums = new TreeSet<>(Arrays.asList(5, 2, 8, 1, 9));
System.out.println(nums.first());  // 1
System.out.println(nums.last());   // 9
```

#### `lower(E e)` / `higher(E e)`
Returns element strictly less than / greater than given element.

```java
TreeSet<Integer> nums = new TreeSet<>(Arrays.asList(10, 20, 30, 40, 50));
System.out.println(nums.lower(30));   // 20 (strictly < 30)
System.out.println(nums.higher(30));  // 40 (strictly > 30)
System.out.println(nums.lower(10));   // null
```

#### `floor(E e)` / `ceiling(E e)`
Returns element ≤ / ≥ given element.

```java
TreeSet<Integer> nums = new TreeSet<>(Arrays.asList(10, 20, 30, 40, 50));
System.out.println(nums.floor(30));    // 30 (equal exists)
System.out.println(nums.floor(25));    // 20 (closest ≤ 25)
System.out.println(nums.ceiling(25));  // 30 (closest ≥ 25)
```

#### `pollFirst()` / `pollLast()`
Removes and returns first/last element.

```java
TreeSet<Integer> nums = new TreeSet<>(Arrays.asList(1, 2, 3, 4, 5));
System.out.println(nums.pollFirst());  // 1
System.out.println(nums.pollLast());   // 5
System.out.println(nums);              // [2, 3, 4]
```

### Range Views

#### `headSet(E toElement)`
Returns elements < toElement.

```java
TreeSet<Integer> nums = new TreeSet<>(Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10));
System.out.println(nums.headSet(5));         // [1, 2, 3, 4]
System.out.println(nums.headSet(5, true));   // [1, 2, 3, 4, 5] - inclusive
```

#### `tailSet(E fromElement)`
Returns elements ≥ fromElement.

```java
TreeSet<Integer> nums = new TreeSet<>(Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10));
System.out.println(nums.tailSet(5));          // [5, 6, 7, 8, 9, 10]
System.out.println(nums.tailSet(5, false));   // [6, 7, 8, 9, 10] - exclusive
```

#### `subSet(E fromElement, E toElement)`
Returns elements in range.

```java
TreeSet<Integer> nums = new TreeSet<>(Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10));
System.out.println(nums.subSet(3, 7));  // [3, 4, 5, 6] - 3 inclusive, 7 exclusive
System.out.println(nums.subSet(3, true, 7, true));  // [3, 4, 5, 6, 7]
```

### Descending Order

#### `descendingSet()`
Returns a reverse-order view.

```java
TreeSet<Integer> nums = new TreeSet<>(Arrays.asList(1, 2, 3, 4, 5));
NavigableSet<Integer> desc = nums.descendingSet();
System.out.println(desc);  // [5, 4, 3, 2, 1]
```

#### `descendingIterator()`
Iterates in reverse order.

```java
TreeSet<Integer> nums = new TreeSet<>(Arrays.asList(1, 2, 3, 4, 5));
Iterator<Integer> it = nums.descendingIterator();
while (it.hasNext()) {
    System.out.print(it.next() + " ");  // 5 4 3 2 1
}
```

---

## Custom Sorting with Comparator

```java
// Sort strings by length
TreeSet<String> byLength = new TreeSet<>(Comparator.comparingInt(String::length));
byLength.add("Cat");
byLength.add("Elephant");
byLength.add("Dog");
byLength.add("Ant");
System.out.println(byLength);  // [Cat, Ant, Dog, Elephant] - Note: Cat and Dog have same length

// Reverse order
TreeSet<Integer> descending = new TreeSet<>(Comparator.reverseOrder());
descending.addAll(Arrays.asList(3, 1, 4, 1, 5, 9, 2, 6));
System.out.println(descending);  // [9, 6, 5, 4, 3, 2, 1]
```

---

## Custom Objects in TreeSet

Objects must implement `Comparable` or use a `Comparator`.

```java
class Person implements Comparable<Person> {
    String name;
    int age;
    
    Person(String name, int age) {
        this.name = name;
        this.age = age;
    }
    
    @Override
    public int compareTo(Person other) {
        return Integer.compare(this.age, other.age);  // Sort by age
    }
    
    @Override
    public String toString() {
        return name + "(" + age + ")";
    }
}

// Usage
TreeSet<Person> people = new TreeSet<>();
people.add(new Person("Alice", 30));
people.add(new Person("Bob", 25));
people.add(new Person("Charlie", 35));
System.out.println(people);  // [Bob(25), Alice(30), Charlie(35)]

// With Comparator (sort by name)
TreeSet<Person> byName = new TreeSet<>(Comparator.comparing(p -> p.name));
byName.addAll(people);
System.out.println(byName);  // [Alice(30), Bob(25), Charlie(35)]
```

---

## Performance Characteristics

| Operation | Time Complexity |
| :--- | :--- |
| `add()` | O(log n) |
| `remove()` | O(log n) |
| `contains()` | O(log n) |
| `first()` / `last()` | O(log n) |
| Iteration | O(n) in sorted order |

---

## Null Handling

TreeSet does **NOT allow null** (would cause NullPointerException during comparison).

```java
TreeSet<String> set = new TreeSet<>();
set.add("A");
// set.add(null);  // Throws NullPointerException!
```

---

## Common Use Cases

### 1. Sorted Unique List
```java
TreeSet<String> sortedNames = new TreeSet<>();
sortedNames.add("Charlie");
sortedNames.add("Alice");
sortedNames.add("Bob");
System.out.println(sortedNames);  // [Alice, Bob, Charlie]
```

### 2. Finding Nearest Values
```java
TreeSet<Integer> prices = new TreeSet<>(Arrays.asList(10, 25, 50, 75, 100));
int budget = 60;

Integer maxAffordable = prices.floor(budget);
Integer nextLevel = prices.ceiling(budget);

System.out.println("Max you can afford: $" + maxAffordable);  // $50
System.out.println("Next level up: $" + nextLevel);          // $75
```

### 3. Range Queries
```java
TreeSet<Integer> scores = new TreeSet<>(Arrays.asList(45, 62, 75, 88, 92, 100));

// Get all passing scores (>= 60)
System.out.println("Passing: " + scores.tailSet(60));  // [62, 75, 88, 92, 100]

// Get scores between 70-90
System.out.println("B grades: " + scores.subSet(70, true, 90, true));  // [75, 88]
```

---

## Summary

| Feature | TreeSet |
| :--- | :--- |
| **Ordering** | Sorted (natural or custom) |
| **Duplicates** | Not allowed |
| **Null elements** | NOT allowed |
| **Performance** | O(log n) for add/remove/contains |
| **Best for** | Sorted unique elements, range queries |

---

**You now have a complete understanding of TreeSet!** 🎉
