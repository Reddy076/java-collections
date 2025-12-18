# Java Collections Framework - Complete Guide

Welcome to the complete beginner-friendly guide to Java Collections! This document explains every collection type with clear examples.

---

## Table of Contents
1. [What is the Collections Framework?](#1-what-is-the-collections-framework)
2. [Collection Hierarchy](#2-collection-hierarchy)
3. [List Interface](#3-list-interface)
4. [Set Interface](#4-set-interface)
5. [Queue & Deque Interface](#5-queue--deque-interface)
6. [Map Interface](#6-map-interface)
7. [When to Use Which Collection?](#7-when-to-use-which-collection)

---

## 1. What is the Collections Framework?

The **Java Collections Framework** is a set of classes and interfaces that help you store, organize, and manipulate groups of objects.

### Why Use Collections?

| Arrays | Collections |
| :--- | :--- |
| Fixed size | Dynamic size (grows/shrinks) |
| Can store primitives | Stores objects only |
| No built-in methods | Rich set of methods (add, remove, search, sort) |

**Simple Analogy:**
- Think of an **array** as a fixed-size box with numbered slots.
- Think of a **collection** as a smart container that can grow, shrink, and organize items for you.

---

## 2. Collection Hierarchy

Here's how the main interfaces and classes relate to each other:

```mermaid
graph TD
    subgraph "Collection Hierarchy"
        Iterable["Iterable"]
        Collection["Collection"]
        List["List"]
        Set["Set"]
        Queue["Queue"]
        Deque["Deque"]
        
        Iterable --> Collection
        Collection --> List
        Collection --> Set
        Collection --> Queue
        Queue --> Deque
        
        List --> ArrayList["ArrayList"]
        List --> LinkedList["LinkedList"]
        
        Set --> HashSet["HashSet"]
        Set --> LinkedHashSet["LinkedHashSet"]
        Set --> TreeSet["TreeSet"]
        
        Deque --> ArrayDeque["ArrayDeque"]
        Queue --> PriorityQueue["PriorityQueue"]
    end
    
    subgraph "Map Hierarchy (Separate)"
        Map["Map"]
        Map --> HashMap["HashMap"]
        Map --> LinkedHashMap["LinkedHashMap"]
        Map --> TreeMap["TreeMap"]
    end
```

> [!NOTE]
> **Map** does NOT extend `Collection`. It's a separate interface for key-value pairs.

---

## 3. List Interface

A **List** is an ordered collection that allows duplicates. You can access elements by their index (position).

### Key Characteristics
- ✅ **Ordered**: Elements maintain insertion order.
- ✅ **Duplicates Allowed**: You can add the same element multiple times.
- ✅ **Index Access**: Access elements by position (0, 1, 2...).

---

### 3.1 ArrayList

**What is it?**
An `ArrayList` is a resizable array. It's the most commonly used collection.

**When to Use:**
- You need fast access to elements by index.
- You mostly read data (rather than insert/delete in the middle).

**Example:**
```java
import java.util.ArrayList;
import java.util.List;

public class ArrayListExample {
    public static void main(String[] args) {
        // Create an ArrayList
        List<String> fruits = new ArrayList<>();
        
        // Add elements
        fruits.add("Apple");
        fruits.add("Banana");
        fruits.add("Cherry");
        fruits.add("Apple");  // Duplicates are allowed!
        
        System.out.println("All fruits: " + fruits);
        // Output: All fruits: [Apple, Banana, Cherry, Apple]
        
        // Access by index
        System.out.println("First fruit: " + fruits.get(0));
        // Output: First fruit: Apple
        
        // Update an element
        fruits.set(1, "Blueberry");
        System.out.println("After update: " + fruits);
        // Output: After update: [Apple, Blueberry, Cherry, Apple]
        
        // Remove an element
        fruits.remove("Apple");  // Removes first occurrence
        System.out.println("After remove: " + fruits);
        // Output: After remove: [Blueberry, Cherry, Apple]
        
        // Size of list
        System.out.println("Total fruits: " + fruits.size());
        // Output: Total fruits: 3
        
        // Loop through elements
        System.out.println("All fruits:");
        for (String fruit : fruits) {
            System.out.println("  - " + fruit);
        }
    }
}
```

---

### 3.2 LinkedList

**What is it?**
A `LinkedList` stores elements as nodes connected by links. Each node knows its previous and next node.

**When to Use:**
- You frequently add/remove elements at the beginning or end.
- You need a queue or stack behavior.

**Example:**
```java
import java.util.LinkedList;

public class LinkedListExample {
    public static void main(String[] args) {
        LinkedList<String> tasks = new LinkedList<>();
        
        // Add to end (like ArrayList)
        tasks.add("Task 1");
        tasks.add("Task 2");
        
        // Add to beginning (LinkedList specialty)
        tasks.addFirst("Urgent Task");
        
        // Add to end explicitly
        tasks.addLast("Final Review");
        
        System.out.println("Tasks: " + tasks);
        // Output: Tasks: [Urgent Task, Task 1, Task 2, Final Review]
        
        // Get first and last
        System.out.println("First: " + tasks.getFirst());
        System.out.println("Last: " + tasks.getLast());
        
        // Remove first and last
        tasks.removeFirst();
        tasks.removeLast();
        System.out.println("After removing ends: " + tasks);
        // Output: After removing ends: [Task 1, Task 2]
    }
}
```

---

### ArrayList vs LinkedList

| Feature | ArrayList | LinkedList |
| :--- | :--- | :--- |
| Access by index | ⚡ Fast (O(1)) | 🐢 Slow (O(n)) |
| Add/Remove at end | ⚡ Fast | ⚡ Fast |
| Add/Remove at beginning | 🐢 Slow | ⚡ Fast |
| Memory | Less overhead | More overhead (stores links) |

**Rule of Thumb:** Use `ArrayList` unless you specifically need `LinkedList` features.

---

## 4. Set Interface

A **Set** is a collection that does NOT allow duplicates.

### Key Characteristics
- ✅ **No Duplicates**: Each element is unique.
- ❌ **No Index Access**: You cannot use `get(index)`.

---

### 4.1 HashSet

**What is it?**
A `HashSet` stores unique elements with no guaranteed order.

**When to Use:**
- You need to ensure uniqueness.
- Order doesn't matter.
- You need fast add/remove/contains operations.

**Example:**
```java
import java.util.HashSet;
import java.util.Set;

public class HashSetExample {
    public static void main(String[] args) {
        Set<String> countries = new HashSet<>();
        
        // Add elements
        countries.add("India");
        countries.add("USA");
        countries.add("Japan");
        countries.add("India");  // Duplicate - will be ignored!
        
        System.out.println("Countries: " + countries);
        // Output: Countries: [USA, Japan, India] (order may vary)
        
        System.out.println("Size: " + countries.size());
        // Output: Size: 3 (not 4, because duplicate was ignored)
        
        // Check if element exists
        System.out.println("Has India? " + countries.contains("India"));
        // Output: Has India? true
        
        // Remove element
        countries.remove("USA");
        System.out.println("After remove: " + countries);
    }
}
```

---

### 4.2 LinkedHashSet

**What is it?**
Like `HashSet`, but maintains **insertion order**.

**Example:**
```java
import java.util.LinkedHashSet;
import java.util.Set;

public class LinkedHashSetExample {
    public static void main(String[] args) {
        Set<String> colors = new LinkedHashSet<>();
        
        colors.add("Red");
        colors.add("Green");
        colors.add("Blue");
        colors.add("Red");  // Duplicate ignored
        
        System.out.println("Colors: " + colors);
        // Output: Colors: [Red, Green, Blue] - maintains insertion order!
    }
}
```

---

### 4.3 TreeSet

**What is it?**
A `TreeSet` stores unique elements in **sorted order**.

**Example:**
```java
import java.util.TreeSet;
import java.util.Set;

public class TreeSetExample {
    public static void main(String[] args) {
        Set<Integer> numbers = new TreeSet<>();
        
        numbers.add(50);
        numbers.add(10);
        numbers.add(30);
        numbers.add(20);
        
        System.out.println("Numbers: " + numbers);
        // Output: Numbers: [10, 20, 30, 50] - automatically sorted!
        
        // TreeSet specific methods
        TreeSet<Integer> treeNumbers = new TreeSet<>(numbers);
        System.out.println("First: " + treeNumbers.first());   // 10
        System.out.println("Last: " + treeNumbers.last());     // 50
        System.out.println("Lower than 30: " + treeNumbers.lower(30));  // 20
        System.out.println("Higher than 30: " + treeNumbers.higher(30)); // 50
    }
}
```

---

### HashSet vs LinkedHashSet vs TreeSet

| Feature | HashSet | LinkedHashSet | TreeSet |
| :--- | :--- | :--- | :--- |
| Order | No order | Insertion order | Sorted order |
| Performance | ⚡ Fastest | ⚡ Fast | 🐢 Slower |
| Null allowed | Yes (one null) | Yes (one null) | No |

---

## 5. Queue & Deque Interface

A **Queue** is a collection designed for holding elements before processing. Usually follows FIFO (First-In-First-Out).

A **Deque** (Double-Ended Queue) allows adding/removing from both ends.

---

### 5.1 PriorityQueue

**What is it?**
A queue where elements are ordered by priority (natural order or custom comparator).

**Example:**
```java
import java.util.PriorityQueue;
import java.util.Queue;

public class PriorityQueueExample {
    public static void main(String[] args) {
        // Elements are sorted in natural order (ascending for numbers)
        Queue<Integer> priorityQueue = new PriorityQueue<>();
        
        priorityQueue.offer(30);
        priorityQueue.offer(10);
        priorityQueue.offer(20);
        
        System.out.println("Queue: " + priorityQueue);
        // Note: toString() may not show sorted order
        
        // poll() removes and returns the smallest element
        System.out.println("Poll: " + priorityQueue.poll());  // 10
        System.out.println("Poll: " + priorityQueue.poll());  // 20
        System.out.println("Poll: " + priorityQueue.poll());  // 30
    }
}
```

---

### 5.2 ArrayDeque

**What is it?**
A resizable double-ended queue. Can be used as a **Stack** or **Queue**.

**Example as Stack (LIFO):**
```java
import java.util.ArrayDeque;
import java.util.Deque;

public class StackExample {
    public static void main(String[] args) {
        Deque<String> stack = new ArrayDeque<>();
        
        // Push elements (add to top)
        stack.push("Bottom");
        stack.push("Middle");
        stack.push("Top");
        
        System.out.println("Stack: " + stack);
        // Output: Stack: [Top, Middle, Bottom]
        
        // Pop elements (remove from top)
        System.out.println("Pop: " + stack.pop());  // Top
        System.out.println("Pop: " + stack.pop());  // Middle
        
        // Peek (view top without removing)
        System.out.println("Peek: " + stack.peek()); // Bottom
    }
}
```

**Example as Queue (FIFO):**
```java
import java.util.ArrayDeque;
import java.util.Deque;

public class QueueExample {
    public static void main(String[] args) {
        Deque<String> queue = new ArrayDeque<>();
        
        // Add to end of queue
        queue.offer("First");
        queue.offer("Second");
        queue.offer("Third");
        
        System.out.println("Queue: " + queue);
        // Output: Queue: [First, Second, Third]
        
        // Remove from front
        System.out.println("Poll: " + queue.poll());  // First
        System.out.println("Poll: " + queue.poll());  // Second
    }
}
```

---

## 6. Map Interface

A **Map** stores data as key-value pairs. Each key is unique.

### Key Characteristics
- ✅ **Key-Value Pairs**: Each entry has a key and a value.
- ✅ **Unique Keys**: Keys cannot be duplicated (values can).
- ❌ **Not a Collection**: Map does not extend Collection interface.

---

### 6.1 HashMap

**What is it?**
The most common Map implementation. No ordering guaranteed.

**Example:**
```java
import java.util.HashMap;
import java.util.Map;

public class HashMapExample {
    public static void main(String[] args) {
        Map<String, Integer> ages = new HashMap<>();
        
        // Add key-value pairs
        ages.put("Alice", 25);
        ages.put("Bob", 30);
        ages.put("Charlie", 35);
        
        System.out.println("Ages: " + ages);
        // Output: Ages: {Alice=25, Bob=30, Charlie=35}
        
        // Get value by key
        System.out.println("Alice's age: " + ages.get("Alice"));
        // Output: Alice's age: 25
        
        // Update a value
        ages.put("Alice", 26);  // Overwrites existing value
        
        // Check if key exists
        System.out.println("Has Bob? " + ages.containsKey("Bob"));
        // Output: Has Bob? true
        
        // Get with default value
        System.out.println("David's age: " + ages.getOrDefault("David", 0));
        // Output: David's age: 0
        
        // Remove entry
        ages.remove("Charlie");
        
        // Iterate over entries
        System.out.println("\nAll entries:");
        for (Map.Entry<String, Integer> entry : ages.entrySet()) {
            System.out.println(entry.getKey() + " is " + entry.getValue() + " years old");
        }
    }
}
```

---

### 6.2 LinkedHashMap

**What is it?**
Like `HashMap`, but maintains **insertion order**.

**Example:**
```java
import java.util.LinkedHashMap;
import java.util.Map;

public class LinkedHashMapExample {
    public static void main(String[] args) {
        Map<String, String> capitals = new LinkedHashMap<>();
        
        capitals.put("India", "New Delhi");
        capitals.put("USA", "Washington D.C.");
        capitals.put("Japan", "Tokyo");
        
        System.out.println("Capitals: " + capitals);
        // Output: Capitals: {India=New Delhi, USA=Washington D.C., Japan=Tokyo}
        // Order is preserved!
    }
}
```

---

### 6.3 TreeMap

**What is it?**
A Map that keeps keys in **sorted order**.

**Example:**
```java
import java.util.TreeMap;
import java.util.Map;

public class TreeMapExample {
    public static void main(String[] args) {
        Map<Integer, String> rankings = new TreeMap<>();
        
        rankings.put(3, "Bronze");
        rankings.put(1, "Gold");
        rankings.put(2, "Silver");
        
        System.out.println("Rankings: " + rankings);
        // Output: Rankings: {1=Gold, 2=Silver, 3=Bronze}
        // Keys are sorted!
        
        // TreeMap specific methods
        TreeMap<Integer, String> tree = new TreeMap<>(rankings);
        System.out.println("First key: " + tree.firstKey());  // 1
        System.out.println("Last key: " + tree.lastKey());    // 3
    }
}
```

---

### HashMap vs LinkedHashMap vs TreeMap

| Feature | HashMap | LinkedHashMap | TreeMap |
| :--- | :--- | :--- | :--- |
| Order | No order | Insertion order | Sorted by keys |
| Performance | ⚡ Fastest | ⚡ Fast | 🐢 Slower |
| Null keys | One null key | One null key | No null keys |

---

## 7. When to Use Which Collection?

| Need | Use |
| :--- | :--- |
| Ordered list with duplicates | `ArrayList` |
| Fast add/remove at ends | `LinkedList` |
| Unique elements, no order | `HashSet` |
| Unique elements, insertion order | `LinkedHashSet` |
| Unique elements, sorted | `TreeSet` |
| FIFO queue | `ArrayDeque` or `LinkedList` |
| Priority-based queue | `PriorityQueue` |
| Stack (LIFO) | `ArrayDeque` |
| Key-value pairs, no order | `HashMap` |
| Key-value pairs, insertion order | `LinkedHashMap` |
| Key-value pairs, sorted keys | `TreeMap` |

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────────┐
│                  JAVA COLLECTIONS CHEAT SHEET                   │
├─────────────────────────────────────────────────────────────────┤
│ LIST (Ordered, Duplicates OK)                                   │
│   ArrayList    → Fast access by index                           │
│   LinkedList   → Fast add/remove at ends                        │
├─────────────────────────────────────────────────────────────────┤
│ SET (Unique Elements)                                           │
│   HashSet      → No order, fastest                              │
│   LinkedHashSet→ Insertion order                                │
│   TreeSet      → Sorted order                                   │
├─────────────────────────────────────────────────────────────────┤
│ QUEUE                                                           │
│   PriorityQueue→ Priority order                                 │
│   ArrayDeque   → Stack or Queue                                 │
├─────────────────────────────────────────────────────────────────┤
│ MAP (Key-Value Pairs)                                           │
│   HashMap      → No order, fastest                              │
│   LinkedHashMap→ Insertion order                                │
│   TreeMap      → Sorted by keys                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

**Congratulations!** You now understand the Java Collections Framework! 🎉
