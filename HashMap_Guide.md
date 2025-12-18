# HashMap - Complete Guide

## What is HashMap?

`HashMap` is a **key-value pair** collection that provides fast access to values using keys. It uses a hash table for O(1) average time operations.

**Package:** `java.util.HashMap`

```java
import java.util.HashMap;
import java.util.Map;
```

---

## When to Use HashMap?

| ✅ Use HashMap When | ❌ Avoid HashMap When |
| :--- | :--- |
| You need key-value associations | You need sorted keys (use TreeMap) |
| You need fast lookup by key | You need insertion order (use LinkedHashMap) |
| Order doesn't matter | You need thread-safety (use ConcurrentHashMap) |

---

## How HashMap Works Internally

HashMap uses an **array of buckets**. Each key's hashCode determines the bucket index.

```
Key "Alice" → hashCode() → 12345 → bucket index 5

Bucket Array:
┌─────┬─────┬─────┬─────┬─────┬─────────────────┬─────┐
│     │     │     │     │     │ Alice=25        │     │
│     │     │ Bob │     │     │ ↓               │     │
│     │     │ =30 │     │     │ Carol=28        │     │
└─────┴─────┴─────┴─────┴─────┴─────────────────┴─────┘
   0     1     2     3     4         5            ...

Collisions are handled via linked list or tree (Java 8+)
```

---

## Creating a HashMap

```java
// Empty HashMap
HashMap<String, Integer> map1 = new HashMap<>();

// With initial capacity
HashMap<String, Integer> map2 = new HashMap<>(100);

// From another map
HashMap<String, Integer> map3 = new HashMap<>(existingMap);

// Using Map interface (recommended)
Map<String, Integer> map4 = new HashMap<>();
```

---

## All HashMap Methods with Examples

### Adding Entries

#### `put(K key, V value)`
Adds or updates a key-value pair. Returns previous value or null.

```java
Map<String, Integer> ages = new HashMap<>();
System.out.println(ages.put("Alice", 25));  // null (new key)
System.out.println(ages.put("Bob", 30));    // null (new key)
System.out.println(ages.put("Alice", 26));  // 25 (old value returned)
System.out.println(ages);  // {Alice=26, Bob=30}
```

#### `putAll(Map m)`
Adds all entries from another map.

```java
Map<String, Integer> map1 = new HashMap<>();
map1.put("A", 1);

Map<String, Integer> map2 = new HashMap<>();
map2.put("B", 2);
map2.put("C", 3);

map1.putAll(map2);
System.out.println(map1);  // {A=1, B=2, C=3}
```

#### `putIfAbsent(K key, V value)`
Adds only if key doesn't exist. Returns current value.

```java
Map<String, Integer> scores = new HashMap<>();
scores.put("Alice", 90);

scores.putIfAbsent("Alice", 100);  // Ignored - key exists
scores.putIfAbsent("Bob", 85);     // Added - key doesn't exist

System.out.println(scores);  // {Alice=90, Bob=85}
```

---

### Getting Values

#### `get(Object key)`
Returns value for key, or null if not found.

```java
Map<String, String> capitals = new HashMap<>();
capitals.put("India", "Delhi");
capitals.put("Japan", "Tokyo");

System.out.println(capitals.get("India"));   // Delhi
System.out.println(capitals.get("France"));  // null
```

#### `getOrDefault(Object key, V defaultValue)`
Returns value for key, or default if not found.

```java
Map<String, Integer> inventory = new HashMap<>();
inventory.put("Apple", 50);

System.out.println(inventory.getOrDefault("Apple", 0));   // 50
System.out.println(inventory.getOrDefault("Banana", 0));  // 0 (default)
```

---

### Removing Entries

#### `remove(Object key)`
Removes entry by key. Returns removed value or null.

```java
Map<String, Integer> map = new HashMap<>();
map.put("A", 1);
map.put("B", 2);

System.out.println(map.remove("A"));  // 1
System.out.println(map.remove("Z"));  // null (not found)
System.out.println(map);  // {B=2}
```

#### `remove(Object key, Object value)`
Removes entry only if it matches both key and value.

```java
Map<String, Integer> map = new HashMap<>();
map.put("A", 1);

System.out.println(map.remove("A", 2));  // false (value doesn't match)
System.out.println(map.remove("A", 1));  // true
System.out.println(map);  // {}
```

#### `clear()`
Removes all entries.

```java
Map<String, Integer> map = new HashMap<>();
map.put("A", 1);
map.put("B", 2);
map.clear();
System.out.println(map);  // {}
```

---

### Updating Values

#### `replace(K key, V value)`
Replaces value only if key exists.

```java
Map<String, Integer> map = new HashMap<>();
map.put("A", 1);

System.out.println(map.replace("A", 10));  // 1 (old value)
System.out.println(map.replace("B", 20));  // null (key doesn't exist)
System.out.println(map);  // {A=10}
```

#### `replace(K key, V oldValue, V newValue)`
Replaces only if current value matches.

```java
Map<String, Integer> map = new HashMap<>();
map.put("A", 1);

System.out.println(map.replace("A", 1, 10));  // true
System.out.println(map.replace("A", 5, 20));  // false (current is 10, not 5)
System.out.println(map);  // {A=10}
```

#### `compute(K key, BiFunction)`
Computes a new value for a key.

```java
Map<String, Integer> wordCount = new HashMap<>();
wordCount.put("hello", 1);

wordCount.compute("hello", (k, v) -> v + 1);
wordCount.compute("world", (k, v) -> v == null ? 1 : v + 1);

System.out.println(wordCount);  // {hello=2, world=1}
```

#### `computeIfAbsent(K key, Function)`
Computes value only if key is absent.

```java
Map<String, List<String>> groups = new HashMap<>();

// Add to list, creating it if needed
groups.computeIfAbsent("A", k -> new ArrayList<>()).add("Alice");
groups.computeIfAbsent("A", k -> new ArrayList<>()).add("Adam");
groups.computeIfAbsent("B", k -> new ArrayList<>()).add("Bob");

System.out.println(groups);  // {A=[Alice, Adam], B=[Bob]}
```

#### `computeIfPresent(K key, BiFunction)`
Computes value only if key exists.

```java
Map<String, Integer> scores = new HashMap<>();
scores.put("Alice", 90);

scores.computeIfPresent("Alice", (k, v) -> v + 10);
scores.computeIfPresent("Bob", (k, v) -> v + 10);  // No effect

System.out.println(scores);  // {Alice=100}
```

#### `merge(K key, V value, BiFunction)`
Merges a value with existing value.

```java
Map<String, Integer> counts = new HashMap<>();
counts.put("Apple", 5);

counts.merge("Apple", 3, Integer::sum);  // 5 + 3 = 8
counts.merge("Banana", 2, Integer::sum); // New entry

System.out.println(counts);  // {Apple=8, Banana=2}
```

---

### Checking Entries

#### `containsKey(Object key)` / `containsValue(Object value)`

```java
Map<String, Integer> map = new HashMap<>();
map.put("Alice", 25);
map.put("Bob", 30);

System.out.println(map.containsKey("Alice"));    // true
System.out.println(map.containsKey("Charlie"));  // false
System.out.println(map.containsValue(25));       // true
System.out.println(map.containsValue(40));       // false
```

#### `size()` / `isEmpty()`

```java
Map<String, Integer> map = new HashMap<>();
System.out.println(map.isEmpty());  // true
System.out.println(map.size());     // 0

map.put("A", 1);
System.out.println(map.isEmpty());  // false
System.out.println(map.size());     // 1
```

---

### Views

#### `keySet()`
Returns Set of all keys.

```java
Map<String, Integer> ages = new HashMap<>();
ages.put("Alice", 25);
ages.put("Bob", 30);

Set<String> keys = ages.keySet();
System.out.println(keys);  // [Alice, Bob]

// Iterate using keySet
for (String key : ages.keySet()) {
    System.out.println(key + " = " + ages.get(key));
}
```

#### `values()`
Returns Collection of all values.

```java
Map<String, Integer> ages = new HashMap<>();
ages.put("Alice", 25);
ages.put("Bob", 30);

Collection<Integer> vals = ages.values();
System.out.println(vals);  // [25, 30]
```

#### `entrySet()`
Returns Set of key-value pairs.

```java
Map<String, Integer> ages = new HashMap<>();
ages.put("Alice", 25);
ages.put("Bob", 30);

for (Map.Entry<String, Integer> entry : ages.entrySet()) {
    System.out.println(entry.getKey() + " is " + entry.getValue());
}
// Output:
// Alice is 25
// Bob is 30
```

---

### Iteration Methods

```java
Map<String, Integer> map = new HashMap<>();
map.put("A", 1);
map.put("B", 2);
map.put("C", 3);

// forEach (Java 8+)
map.forEach((key, value) -> System.out.println(key + "=" + value));

// Using entrySet
for (Map.Entry<String, Integer> entry : map.entrySet()) {
    System.out.println(entry.getKey() + "=" + entry.getValue());
}

// Using keySet
for (String key : map.keySet()) {
    System.out.println(key + "=" + map.get(key));
}

// Stream
map.entrySet().stream()
   .filter(e -> e.getValue() > 1)
   .forEach(e -> System.out.println(e.getKey()));
```

---

## Null Handling

HashMap allows **one null key** and **multiple null values**.

```java
Map<String, Integer> map = new HashMap<>();
map.put(null, 100);       // null key allowed
map.put("A", null);       // null value allowed
map.put("B", null);       // another null value

System.out.println(map);              // {null=100, A=null, B=null}
System.out.println(map.get(null));    // 100
System.out.println(map.get("A"));     // null
```

---

## Custom Objects as Keys

Objects used as keys must properly implement `hashCode()` and `equals()`.

```java
class Person {
    String name;
    
    Person(String name) { this.name = name; }
    
    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (o == null || getClass() != o.getClass()) return false;
        Person person = (Person) o;
        return Objects.equals(name, person.name);
    }
    
    @Override
    public int hashCode() {
        return Objects.hash(name);
    }
}

// Usage
Map<Person, Integer> personAges = new HashMap<>();
personAges.put(new Person("Alice"), 25);
System.out.println(personAges.get(new Person("Alice")));  // 25
```

---

## Performance Characteristics

| Operation | Average | Worst Case |
| :--- | :--- | :--- |
| `put()` | O(1) | O(n) |
| `get()` | O(1) | O(n) |
| `remove()` | O(1) | O(n) |
| `containsKey()` | O(1) | O(n) |
| `containsValue()` | O(n) | O(n) |

---

## Common Use Cases

### 1. Counting Frequency
```java
String[] words = {"apple", "banana", "apple", "cherry", "banana", "apple"};
Map<String, Integer> frequency = new HashMap<>();

for (String word : words) {
    frequency.merge(word, 1, Integer::sum);
}
System.out.println(frequency);  // {apple=3, banana=2, cherry=1}
```

### 2. Grouping
```java
List<String> names = Arrays.asList("Alice", "Bob", "Anna", "Charlie", "Andy");
Map<Character, List<String>> byFirstLetter = new HashMap<>();

for (String name : names) {
    byFirstLetter.computeIfAbsent(name.charAt(0), k -> new ArrayList<>()).add(name);
}
System.out.println(byFirstLetter);  // {A=[Alice, Anna, Andy], B=[Bob], C=[Charlie]}
```

### 3. Caching
```java
Map<String, String> cache = new HashMap<>();

public String getData(String key) {
    return cache.computeIfAbsent(key, this::fetchFromDatabase);
}

private String fetchFromDatabase(String key) {
    // Expensive operation
    return "data for " + key;
}
```

---

## Summary

| Feature | HashMap |
| :--- | :--- |
| **Ordering** | No order guarantee |
| **Null keys** | One allowed |
| **Null values** | Multiple allowed |
| **Thread-safe** | No |
| **Performance** | O(1) average for get/put |
| **Best for** | Fast key-value lookup |

---

**You now have a complete understanding of HashMap!** 🎉
