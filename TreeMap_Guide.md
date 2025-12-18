# TreeMap - Complete Guide

## What is TreeMap?

`TreeMap` is a Map that stores entries **sorted by keys**. It uses a Red-Black tree internally.

**Package:** `java.util.TreeMap`

```java
import java.util.TreeMap;
import java.util.Map;
```

---

## When to Use TreeMap?

| ✅ Use TreeMap When | ❌ Avoid TreeMap When |
| :--- | :--- |
| You need keys in sorted order | You need fast O(1) operations (use HashMap) |
| You need range queries (subMap, headMap, tailMap) | Order doesn't matter |
| You need navigation methods (firstKey, lastKey, etc.) | Keys are not Comparable |

---

## Creating a TreeMap

```java
// Empty TreeMap (natural ordering of keys)
TreeMap<Integer, String> map1 = new TreeMap<>();

// With custom comparator
TreeMap<String, Integer> map2 = new TreeMap<>(Comparator.reverseOrder());

// From another map
TreeMap<String, Integer> map3 = new TreeMap<>(existingMap);

// Using NavigableMap interface
NavigableMap<Integer, String> map4 = new TreeMap<>();
```

---

## Basic Operations

```java
TreeMap<Integer, String> rankings = new TreeMap<>();
rankings.put(3, "Bronze");
rankings.put(1, "Gold");
rankings.put(2, "Silver");

System.out.println(rankings);  // {1=Gold, 2=Silver, 3=Bronze} - sorted by keys!

// Get value
System.out.println(rankings.get(1));  // Gold

// Update value
rankings.put(1, "Platinum");
System.out.println(rankings.get(1));  // Platinum
```

---

## Navigation Methods

### `firstKey()` / `lastKey()`
```java
TreeMap<Integer, String> map = new TreeMap<>();
map.put(10, "Ten");
map.put(20, "Twenty");
map.put(30, "Thirty");

System.out.println(map.firstKey());  // 10
System.out.println(map.lastKey());   // 30
```

### `firstEntry()` / `lastEntry()`
```java
TreeMap<Integer, String> map = new TreeMap<>();
map.put(10, "A");
map.put(20, "B");

System.out.println(map.firstEntry());  // 10=A
System.out.println(map.lastEntry());   // 20=B
```

### `lowerKey()` / `higherKey()`
```java
TreeMap<Integer, String> map = new TreeMap<>();
map.put(10, "A");
map.put(20, "B");
map.put(30, "C");

System.out.println(map.lowerKey(20));   // 10 (strictly < 20)
System.out.println(map.higherKey(20));  // 30 (strictly > 20)
```

### `floorKey()` / `ceilingKey()`
```java
TreeMap<Integer, String> map = new TreeMap<>();
map.put(10, "A");
map.put(20, "B");
map.put(30, "C");

System.out.println(map.floorKey(20));    // 20 (≤ 20)
System.out.println(map.floorKey(25));    // 20 (≤ 25)
System.out.println(map.ceilingKey(25));  // 30 (≥ 25)
```

### `pollFirstEntry()` / `pollLastEntry()`
```java
TreeMap<Integer, String> map = new TreeMap<>();
map.put(1, "A");
map.put(2, "B");
map.put(3, "C");

System.out.println(map.pollFirstEntry());  // 1=A (removed)
System.out.println(map.pollLastEntry());   // 3=C (removed)
System.out.println(map);                   // {2=B}
```

---

## Range Views

### `headMap(K toKey)`
Returns entries with keys < toKey.

```java
TreeMap<Integer, String> map = new TreeMap<>();
map.put(1, "A");
map.put(2, "B");
map.put(3, "C");
map.put(4, "D");

System.out.println(map.headMap(3));         // {1=A, 2=B}
System.out.println(map.headMap(3, true));   // {1=A, 2=B, 3=C}
```

### `tailMap(K fromKey)`
Returns entries with keys ≥ fromKey.

```java
TreeMap<Integer, String> map = new TreeMap<>();
map.put(1, "A");
map.put(2, "B");
map.put(3, "C");
map.put(4, "D");

System.out.println(map.tailMap(3));          // {3=C, 4=D}
System.out.println(map.tailMap(3, false));   // {4=D}
```

### `subMap(K fromKey, K toKey)`
Returns entries in range.

```java
TreeMap<Integer, String> map = new TreeMap<>();
map.put(1, "A");
map.put(2, "B");
map.put(3, "C");
map.put(4, "D");
map.put(5, "E");

System.out.println(map.subMap(2, 4));  // {2=B, 3=C}
System.out.println(map.subMap(2, true, 4, true));  // {2=B, 3=C, 4=D}
```

---

## Descending Order

### `descendingMap()`
```java
TreeMap<Integer, String> map = new TreeMap<>();
map.put(1, "A");
map.put(2, "B");
map.put(3, "C");

NavigableMap<Integer, String> desc = map.descendingMap();
System.out.println(desc);  // {3=C, 2=B, 1=A}
```

### `descendingKeySet()`
```java
TreeMap<Integer, String> map = new TreeMap<>();
map.put(1, "A");
map.put(2, "B");
map.put(3, "C");

System.out.println(map.descendingKeySet());  // [3, 2, 1]
```

---

## Custom Sorting with Comparator

```java
// Sort by key in reverse order
TreeMap<Integer, String> descMap = new TreeMap<>(Comparator.reverseOrder());
descMap.put(1, "One");
descMap.put(3, "Three");
descMap.put(2, "Two");
System.out.println(descMap);  // {3=Three, 2=Two, 1=One}

// Sort strings by length
TreeMap<String, Integer> byLength = new TreeMap<>(Comparator.comparingInt(String::length));
byLength.put("Cat", 1);
byLength.put("Elephant", 2);
byLength.put("Dog", 3);  // Same length as Cat, may overwrite!
System.out.println(byLength);  // {Cat=3, Elephant=2}
```

---

## Null Handling

TreeMap does **NOT allow null keys** (throws NullPointerException).

```java
TreeMap<String, Integer> map = new TreeMap<>();
map.put("A", 1);
// map.put(null, 2);  // NullPointerException!

// Null values are allowed
map.put("B", null);  // OK
```

---

## Performance Characteristics

| Operation | Time Complexity |
| :--- | :--- |
| `put()` | O(log n) |
| `get()` | O(log n) |
| `remove()` | O(log n) |
| `containsKey()` | O(log n) |
| Navigation methods | O(log n) |

---

## Common Use Cases

### 1. Leaderboard
```java
TreeMap<Integer, String> leaderboard = new TreeMap<>(Comparator.reverseOrder());
leaderboard.put(1500, "Alice");
leaderboard.put(2000, "Bob");
leaderboard.put(1800, "Charlie");

System.out.println("Top players:");
leaderboard.forEach((score, name) -> 
    System.out.println(name + ": " + score));
// Bob: 2000, Charlie: 1800, Alice: 1500
```

### 2. Finding Nearest Value
```java
TreeMap<Integer, String> prices = new TreeMap<>();
prices.put(100, "Budget");
prices.put(500, "Standard");
prices.put(1000, "Premium");

int budget = 750;
Map.Entry<Integer, String> best = prices.floorEntry(budget);
System.out.println("Best option for $" + budget + ": " + best);
// Best option for $750: 500=Standard
```

### 3. Time-based Events
```java
TreeMap<LocalTime, String> schedule = new TreeMap<>();
schedule.put(LocalTime.of(9, 0), "Morning Meeting");
schedule.put(LocalTime.of(12, 0), "Lunch");
schedule.put(LocalTime.of(14, 30), "Client Call");

LocalTime now = LocalTime.of(13, 0);
Map.Entry<LocalTime, String> nextEvent = schedule.ceilingEntry(now);
System.out.println("Next: " + nextEvent);  // 14:30=Client Call
```

---

## Summary

| Feature | TreeMap |
| :--- | :--- |
| **Ordering** | Sorted by keys |
| **Null keys** | NOT allowed |
| **Null values** | Allowed |
| **Performance** | O(log n) |
| **Best for** | Sorted map, range queries |

---

**You now have a complete understanding of TreeMap!** 🎉
