# LinkedHashSet - Complete Guide

## What is LinkedHashSet?

`LinkedHashSet` is a HashSet that **maintains insertion order**. It combines the uniqueness of HashSet with predictable iteration order.

**Package:** `java.util.LinkedHashSet`

```java
import java.util.LinkedHashSet;
```

---

## When to Use LinkedHashSet?

| ✅ Use LinkedHashSet When | ❌ Avoid LinkedHashSet When |
| :--- | :--- |
| You need unique elements | You need sorted order (use TreeSet) |
| You need to maintain insertion order | Order doesn't matter (use HashSet - faster) |
| You want fast operations + order | Memory is very limited |

---

## How LinkedHashSet Works Internally

LinkedHashSet extends HashSet but maintains a **doubly-linked list** through all entries.

```
Hash Table + Linked List:

Hash Buckets:           Linked List (maintains order):
┌───┬───┬───┬───┐       
│ A │   │ B │ C │       A → B → C → D
└───┴───┴───┴───┘       ↑               ↓
                        └───────────────┘
```

---

## Creating a LinkedHashSet

```java
// Empty LinkedHashSet
LinkedHashSet<String> set1 = new LinkedHashSet<>();

// With initial capacity
LinkedHashSet<String> set2 = new LinkedHashSet<>(100);

// From another collection
LinkedHashSet<String> set3 = new LinkedHashSet<>(Arrays.asList("A", "B", "C"));

// Using Set interface
Set<String> set4 = new LinkedHashSet<>();
```

---

## LinkedHashSet vs HashSet

```java
// HashSet - no order guarantee
Set<String> hashSet = new HashSet<>();
hashSet.add("Banana");
hashSet.add("Apple");
hashSet.add("Cherry");
System.out.println("HashSet: " + hashSet);  
// Output varies: [Apple, Cherry, Banana] or any order

// LinkedHashSet - maintains insertion order
Set<String> linkedHashSet = new LinkedHashSet<>();
linkedHashSet.add("Banana");
linkedHashSet.add("Apple");
linkedHashSet.add("Cherry");
System.out.println("LinkedHashSet: " + linkedHashSet);  
// Always: [Banana, Apple, Cherry]
```

---

## All Methods (Same as HashSet)

LinkedHashSet inherits all methods from HashSet. Here are the key ones:

### Adding Elements
```java
Set<String> colors = new LinkedHashSet<>();
colors.add("Red");
colors.add("Green");
colors.add("Blue");
colors.add("Red");  // Ignored - duplicate
System.out.println(colors);  // [Red, Green, Blue] - insertion order!
```

### Removing Elements
```java
Set<String> set = new LinkedHashSet<>(Arrays.asList("A", "B", "C", "D"));
set.remove("B");
System.out.println(set);  // [A, C, D] - order preserved
```

### Iterating (Order Guaranteed)
```java
Set<String> set = new LinkedHashSet<>(Arrays.asList("First", "Second", "Third"));

for (String item : set) {
    System.out.println(item);
}
// Output:
// First
// Second
// Third
```

---

## Performance Comparison

| Operation | HashSet | LinkedHashSet |
| :--- | :--- | :--- |
| `add()` | O(1) | O(1) |
| `remove()` | O(1) | O(1) |
| `contains()` | O(1) | O(1) |
| Iteration | Unpredictable order | Insertion order |
| Memory | Lower | Slightly higher |

---

## Common Use Cases

### 1. Remove Duplicates While Preserving Order
```java
List<String> listWithDuplicates = Arrays.asList("A", "B", "A", "C", "B", "D");
Set<String> unique = new LinkedHashSet<>(listWithDuplicates);
System.out.println(unique);  // [A, B, C, D] - first occurrence order
```

### 2. LRU-like Collection (Limited)
```java
// For a true LRU cache, use LinkedHashMap with access order
Set<String> recentItems = new LinkedHashSet<>();
recentItems.add("Item1");
recentItems.add("Item2");
recentItems.add("Item3");

// Items maintain insertion order
System.out.println("Recent items: " + recentItems);
```

### 3. Ordered Unique Tags
```java
Set<String> tags = new LinkedHashSet<>();
tags.add("java");
tags.add("programming");
tags.add("tutorial");
tags.add("java");  // Duplicate ignored

System.out.println("Tags: " + tags);  // [java, programming, tutorial]
```

---

## Summary

| Feature | LinkedHashSet |
| :--- | :--- |
| **Ordering** | Maintains insertion order |
| **Duplicates** | Not allowed |
| **Null elements** | One null allowed |
| **Performance** | Slightly slower than HashSet |
| **Best for** | Unique elements + order matters |

---

**You now have a complete understanding of LinkedHashSet!** 🎉
