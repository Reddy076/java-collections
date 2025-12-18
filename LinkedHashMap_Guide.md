# LinkedHashMap - Complete Guide

## What is LinkedHashMap?

`LinkedHashMap` is a HashMap that **maintains insertion order** (or access order). It combines fast HashMap operations with predictable iteration order.

**Package:** `java.util.LinkedHashMap`

```java
import java.util.LinkedHashMap;
import java.util.Map;
```

---

## When to Use LinkedHashMap?

| ✅ Use LinkedHashMap When | ❌ Avoid LinkedHashMap When |
| :--- | :--- |
| You need fast key-value lookup | Order doesn't matter (use HashMap) |
| You need to maintain insertion order | You need sorted keys (use TreeMap) |
| You want to implement LRU cache | Memory is extremely limited |

---

## Creating a LinkedHashMap

```java
// Empty LinkedHashMap (insertion order)
LinkedHashMap<String, Integer> map1 = new LinkedHashMap<>();

// With initial capacity
LinkedHashMap<String, Integer> map2 = new LinkedHashMap<>(100);

// Access order mode (for LRU cache)
LinkedHashMap<String, Integer> map3 = new LinkedHashMap<>(16, 0.75f, true);

// Using Map interface
Map<String, Integer> map4 = new LinkedHashMap<>();
```

---

## LinkedHashMap vs HashMap

```java
// HashMap - no order guarantee
Map<String, Integer> hashMap = new HashMap<>();
hashMap.put("C", 3);
hashMap.put("A", 1);
hashMap.put("B", 2);
System.out.println("HashMap: " + hashMap);
// Order may vary: {A=1, B=2, C=3} or any order

// LinkedHashMap - maintains insertion order
Map<String, Integer> linkedHashMap = new LinkedHashMap<>();
linkedHashMap.put("C", 3);
linkedHashMap.put("A", 1);
linkedHashMap.put("B", 2);
System.out.println("LinkedHashMap: " + linkedHashMap);
// Always: {C=3, A=1, B=2}
```

---

## All Methods (Same as HashMap)

LinkedHashMap has the same methods as HashMap. Key examples:

### Basic Operations
```java
Map<String, String> capitals = new LinkedHashMap<>();
capitals.put("India", "Delhi");
capitals.put("Japan", "Tokyo");
capitals.put("USA", "Washington");

System.out.println(capitals);  // {India=Delhi, Japan=Tokyo, USA=Washington}

capitals.get("Japan");  // Tokyo
capitals.remove("Japan");
System.out.println(capitals);  // {India=Delhi, USA=Washington}
```

### Iteration (Order Guaranteed)
```java
Map<String, Integer> scores = new LinkedHashMap<>();
scores.put("First", 100);
scores.put("Second", 90);
scores.put("Third", 80);

for (Map.Entry<String, Integer> entry : scores.entrySet()) {
    System.out.println(entry.getKey() + ": " + entry.getValue());
}
// Output (always in this order):
// First: 100
// Second: 90
// Third: 80
```

---

## Access Order Mode

With access order, recently accessed entries move to the end.

```java
// Constructor: capacity, load factor, accessOrder
LinkedHashMap<String, Integer> accessOrderMap = new LinkedHashMap<>(16, 0.75f, true);

accessOrderMap.put("A", 1);
accessOrderMap.put("B", 2);
accessOrderMap.put("C", 3);
System.out.println(accessOrderMap);  // {A=1, B=2, C=3}

accessOrderMap.get("A");  // Access A
System.out.println(accessOrderMap);  // {B=2, C=3, A=1} - A moved to end!

accessOrderMap.get("B");  // Access B
System.out.println(accessOrderMap);  // {C=3, A=1, B=2} - B moved to end!
```

---

## LRU Cache Implementation

```java
class LRUCache<K, V> extends LinkedHashMap<K, V> {
    private final int maxSize;
    
    public LRUCache(int maxSize) {
        super(maxSize, 0.75f, true);  // access order = true
        this.maxSize = maxSize;
    }
    
    @Override
    protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        return size() > maxSize;  // Remove oldest when size exceeds max
    }
}

// Usage
LRUCache<String, String> cache = new LRUCache<>(3);
cache.put("A", "1");
cache.put("B", "2");
cache.put("C", "3");
System.out.println(cache);  // {A=1, B=2, C=3}

cache.put("D", "4");  // Exceeds capacity, removes A (least recently used)
System.out.println(cache);  // {B=2, C=3, D=4}

cache.get("B");  // Access B
cache.put("E", "5");  // Removes C (B was just accessed)
System.out.println(cache);  // {D=4, B=2, E=5}
```

---

## Performance Comparison

| Operation | HashMap | LinkedHashMap |
| :--- | :--- | :--- |
| `put()` | O(1) | O(1) |
| `get()` | O(1) | O(1) |
| Iteration | Unpredictable order | Insertion/Access order |
| Memory | Lower | Slightly higher |

---

## Common Use Cases

### 1. Ordered Configuration
```java
Map<String, String> config = new LinkedHashMap<>();
config.put("host", "localhost");
config.put("port", "8080");
config.put("protocol", "https");

// Always prints in this order
config.forEach((k, v) -> System.out.println(k + "=" + v));
```

### 2. Recently Viewed Items
```java
LinkedHashMap<String, Long> recentlyViewed = new LinkedHashMap<>(16, 0.75f, true) {
    @Override
    protected boolean removeEldestEntry(Map.Entry<String, Long> eldest) {
        return size() > 10;  // Keep only 10 recent items
    }
};

recentlyViewed.put("Product1", System.currentTimeMillis());
recentlyViewed.put("Product2", System.currentTimeMillis());
// ...
```

---

## Summary

| Feature | LinkedHashMap |
| :--- | :--- |
| **Ordering** | Insertion order (or access order) |
| **Null keys** | One allowed |
| **Null values** | Multiple allowed |
| **Thread-safe** | No |
| **Best for** | Ordered map, LRU cache |

---

**You now have a complete understanding of LinkedHashMap!** 🎉
