Here is a detailed explanation of the **Data Structures & Algorithms** syllabus based on the HEC (Higher Education Commission) guidelines, structured point-by-point.

I will cover each topic with:

*   **A Python Snippet** (illustrating the core concept)
    
*   **Time Complexity** (standard Big-O notation)
    
*   **Why it is used** (practical applications)
    
*   **Common Interview Question** (to test understanding)
    

- - -

### 1. Foundations of Data Structure and Algorithms

This covers the basics: what is a DS (way to store data) vs an Algorithm (way to solve a problem), Abstract Data Types (ADT), and **Asymptotic Analysis** (Big-O, Big-Theta, Big-Omega).

**Python Snippet (Measuring Time)**

```py
import time
def sum_of_n(n):
    start = time.time()
    total = n * (n + 1) // 2  # O(1) formula
    end = time.time()
    print(f"Time: {end - start:.10f} seconds")
    return total
sum_of_n(1000000)
```
**Time Complexity:** Focus on Big-O: $O(1)$, $O(n)$, $O(n^2)$, $O(log n)$, $O(n log n)$.

**Why it is used:** To evaluate scalability. Without this, you cannot differentiate between a solution that takes 1 second vs 1 year for large inputs.

**Common Interview Question:** _"What is the time complexity of accessing an element in an Array vs a Linked List? What does Big-O ignore?"_

- - -

### 2. Linear Data Structures (Arrays, Linked Lists, Stacks, Queues)

These store data sequentially. Memory is either contiguous (Array) or distributed (Linked List).

#### Arrays (List in Python)

**Python Snippet**

```py
# Dynamic Array (List)
arr = [1, 2, 3, 4]
arr.append(5)      # O(1) amortized
print(arr[2])      # O(1) Access
arr.insert(0, 0)   # O(n) Shift
```
**Complexity:** Access $O(1)$, Insert/Delete $O(n)$.  
**Why:** Fast lookups by index. Used in buffers, matrix operations.  
**Interview:** _"Find the missing number in an array of 1 to n."_

#### Linked Lists (Singly/Doubly)

**Python Snippet**

```py
class Node:
    def __init__(self, val):
        self.val = val
        self.next = None
# Traversal O(n)
def print_list(head):
    curr = head
    while curr:
        print(curr.val, end=" ")
        curr = curr.next
```
**Complexity:** Access $O(n)$, Insert/Delete at head $O(1)$.  
**Why:** Dynamic size, efficient insertions/deletions. Used in LRU Cache, Undo functionality.  
**Interview:** _"Reverse a linked list."_

#### Stacks (LIFO)

**Python Snippet**

```py
stack = []
stack.append(10)  # Push
stack.append(20)
top = stack.pop() # Pop -> 20
print(top)
```
**Complexity:** $O(1)$ for push/pop.  
**Why:** Function call management, parsing expressions, DFS.  
**Interview:** _"Implement a stack that supports getMin() in O(1)."_

#### Queues (FIFO)

**Python Snippet**

```py
from collections import deque
queue = deque()
queue.append(1)   # Enqueue
queue.append(2)
first = queue.popleft() # Dequeue -> 1
```
**Complexity:** $O(1)$ for enqueue/dequeue.  
**Why:** Task scheduling, BFS, request handling.  
**Interview:** _"Implement a circular queue."_

- - -

### 3. Non-Linear Data Structures (Trees, Graphs, Heaps)

Data is not sequential; it has hierarchical (Tree) or networked (Graph) relationships.

#### Trees (Binary Tree, BST)

**Python Snippet**

```py
class TreeNode:
    def __init__(self, val):
        self.val = val
        self.left = None
        self.right = None
# In-order Traversal (DFS)
def inorder(root):
    if root:
        inorder(root.left)
        print(root.val)
        inorder(root.right)
```
**Why:** Hierarchical data (File system, HTML DOM).  
**Interview:** _"Find the maximum depth of a binary tree."_

#### Graphs (Adjacency List)

**Python Snippet**

```py
graph = {
    'A': ['B', 'C'],
    'B': ['A', 'D'],
    'C': ['A', 'D'],
    'D': ['B', 'C']
}
# BFS using deque
from collections import deque
def bfs(start):
    visited = set()
    q = deque([start])
    while q:
        node = q.popleft()
        if node not in visited:
            visited.add(node)
            q.extend(graph[node])
```
**Why:** Networks (social, routing, maps).  
**Interview:** _"Clone a graph."_

#### Heaps (Priority Queue)

**Python Snippet**

```py
import heapq
min_heap = []
heapq.heappush(min_heap, 5)
heapq.heappush(min_heap, 1)
heapq.heappush(min_heap, 3)
smallest = heapq.heappop(min_heap) # 1
```
**Complexity:** Push/Pop $O(log n)$, Get Min $O(1)$.  
**Why:** Scheduling, Dijkstra’s algorithm, finding K largest elements.  
**Interview:** _"Find the K largest elements in an array."_

- - -

### 4. Searching Algorithms

Finding an element in a data structure.

#### Linear Search

**Python Snippet**

```py
def linear_search(arr, target):
    for i, val in enumerate(arr):
        if val == target:
            return i
    return -1
```
**Complexity:** $O(n)$.  
**Why:** Works on unsorted data.

#### Binary Search

**Python Snippet**

```py
def binary_search(arr, target):
    left, right = 0, len(arr) - 1
    while left <= right:
        mid = (left + right) // 2
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    return -1
```
**Complexity:** $O(log n)$.  
**Why:** Essential for sorted data; used in databases.  
**Interview:** _"Search in a rotated sorted array."_

- - -

### 5. Sorting Algorithms

Arranging data in order.

#### Quick Sort (Divide & Conquer)

**Python Snippet**

```py
def quicksort(arr):
    if len(arr) <= 1:
        return arr
    pivot = arr[len(arr) // 2]
    left = [x for x in arr if x < pivot]
    middle = [x for x in arr if x == pivot]
    right = [x for x in arr if x > pivot]
    return quicksort(left) + middle + quicksort(right)
```
**Complexity:** Avg $O(n log n)$, Worst $O(n^2)$.  
**Why:** In-place sorting, efficient for large datasets.

#### Merge Sort

**Python Snippet**

```py
def merge_sort(arr):
    if len(arr) > 1:
        mid = len(arr) // 2
        L = arr[:mid]; R = arr[mid:]
        merge_sort(L); merge_sort(R)
        # Merge logic (simplified)
        i=j=k=0
        while i < len(L) and j < len(R):
            if L[i] < R[j]:
                arr[k] = L[i]; i+=1
            else:
                arr[k] = R[j]; j+=1
            k+=1
```
**Complexity:** $O(n log n)$ stable.  
**Why:** Predictable performance, external sorting.  
**Interview:** _"Sort a linked list in O(n log n)."_

- - -

### 6. Hashing

Mapping keys to values using a hash function.

**Python Snippet**

```py
# Dictionary / Hash Map
hash_map = {}
hash_map["apple"] = 1
hash_map["banana"] = 2
if "apple" in hash_map:  # O(1) average
    print(hash_map["apple"])
# HashSet
unique_vals = set([1, 2, 3, 2])
print(unique_vals)  # {1, 2, 3}
```
**Complexity:** Average $O(1)$ for insert, delete, lookup.  
**Why:** Fast lookups, caching (Memcache), counting frequencies.  
**Interview:** _"Find the first non-repeating character in a string."_

- - -

### 7. Tree Algorithms

Specific algorithms to traverse or manipulate trees.

#### Depth-First Search (DFS) - Pre/In/Post order

**Python Snippet**

```py
def dfs_preorder(root):
    if root:
        print(root.val)  # Process
        dfs_preorder(root.left)
        dfs_preorder(root.right)
def dfs_postorder(root):
    if root:
        dfs_postorder(root.left)
        dfs_postorder(root.right)
        print(root.val)  # Process after children (used for deletion)
```
#### Breadth-First Search (Level Order)

**Python Snippet**

```py
def level_order(root):
    if not root: return
    q = deque([root])
    while q:
        node = q.popleft()
        print(node.val)
        if node.left: q.append(node.left)
        if node.right: q.append(node.right)
```
**Why:** Solving tree properties (height, diameter, symmetry).  
**Interview:** _"Serialize and deserialize a binary tree."_

- - -

### 8. Graph Algorithms

Solving connectivity, shortest path, and flow problems.

#### Dijkstra’s (Shortest Path)

**Python Snippet**

```py
import heapq
def dijkstra(graph, start):
    distances = {node: float('inf') for node in graph}
    distances[start] = 0
    pq = [(0, start)]
    while pq:
        curr_dist, node = heapq.heappop(pq)
        if curr_dist > distances[node]:
            continue
        for neighbor, weight in graph[node].items():
            distance = curr_dist + weight
            if distance < distances[neighbor]:
                distances[neighbor] = distance
                heapq.heappush(pq, (distance, neighbor))
    return distances
```
**Complexity:** $O((V + E) log V)$.  
**Why:** GPS navigation, network routing.  
**Interview:** _"Implement Dijkstra’s or detect a cycle in a graph."_

- - -

### 9. Algorithm Design Techniques

Strategies to solve problems efficiently.

#### 1. Divide & Conquer (e.g., Merge Sort)

#### 2. Greedy (e.g., Huffman Coding, Activity Selection)

**Python Snippet (Greedy - Coin Change)**

```py
def coin_change_greedy(coins, amount):
    coins.sort(reverse=True)
    count = 0
    for coin in coins:
        if amount >= coin:
            count += amount // coin
            amount %= coin
    return count if amount == 0 else -1

#### 3. Dynamic Programming (DP)
```
**Python Snippet (Fibonacci - Memoization)**

```py
def fib_memo(n, memo={}):
    if n in memo: return memo[n]
    if n <= 2: return 1
    memo[n] = fib_memo(n-1, memo) + fib_memo(n-2, memo)
    return memo[n]

**Why:** Optimizes overlapping subproblems.  
**Interview:** *"0/1 Knapsack" or "Longest Increasing Subsequence."*

#### 4. Backtracking

**Python Snippet (N-Queens)**

```py
def solve_n_queens(n):
    # Standard backtracking template
    pass # Complex but systematic

**Why:** Solving puzzles, combinatorial optimization.
```
- - -

### 10. Advanced Data Structures

Specialized structures for niche efficiency.

*   **Trie (Prefix Tree)**
    
    *   **Use:** Autocomplete, Spell checker.
        
    *   **Complexity:** Search $O(L)$ where L is length of word.
        
*   **Union-Find (Disjoint Set)**
    
    *   **Use:** Kruskal’s algorithm, dynamic connectivity.
        
    *   **Complexity:** Nearly $O(1)$ with path compression.
        
*   **Segment Tree / Fenwick Tree (Binary Indexed Tree)**
    
    *   **Use:** Range queries (sum/min/max) with point updates.
        

**Python Snippet (Trie)**

```py
class TrieNode:
    def __init__(self):
        self.children = {}
        self.is_end = False
class Trie:
    def insert(self, word):
        node = self.root
        for ch in word:
            if ch not in node.children:
                node.children[ch] = TrieNode()
            node = node.children[ch]
        node.is_end = True
```
**Interview:** _"Design a data structure for autocomplete."_

- - -

### 11. String Algorithms

Efficient manipulation and searching of text.

#### KMP (Knuth-Morris-Pratt)

**Idea:** Avoids re-checking characters by using a "prefix table" (LPS).  
**Complexity:** $O(n + m)$ vs naive $O(n*m)$.  
**Why:** Pattern matching in text editors, DNA sequence matching.

#### String Hashing (Rabin-Karp)

**Python Snippet (Rolling Hash concept)**

```py
def rabin_karp(text, pattern):
    # Uses hash to slide over text
    pass
```
**Interview:** _"Check if a string is a rotation of another."_ or _"Implement strStr()."_

- - -

### 12. Complexity & Optimization

Analyzing **Time** and **Space** (Memory) trade-offs.

*   **Time Complexity:** How runtime grows with input size.
    
*   **Space Complexity:** How memory usage grows.
    
*   **Optimization Techniques:**
    
    *   **Memoization:** Caching results (DP).
        
    *   **Two Pointers:** Reducing nested loops $O(n^2)$ to $O(n)$.
        
    *   **Sliding Window:** Optimizing subarray/substring problems.
        

**Python Snippet (Two Pointers - Container with most water)**

```py
def max_area(height):
    left, right = 0, len(height)-1
    max_water = 0
    while left < right:
        water = (right - left) * min(height[left], height[right])
        max_water = max(max_water, water)
        if height[left] < height[right]:
            left += 1
        else:
            right -= 1
    return max_water
```
**Why:** Converts a naive $O(n^2)$ problem into $O(n)$.  
**Interview:** _"Given an array, find the subarray with the maximum sum (Kadane’s Algorithm)."_

- - -

### Summary Table for Quick Revision

| Topic | Key Structure | Time Complexity (Typical) | Common Use Case |
| --- | --- | --- | --- |
| **Linear DS** | Array/List | Access $O(1)$, Insert $O(n)$ | Data storage, lookup tables |
| **Non-Linear** | Tree/Graph | BFS/DFS $O(V+E)$ | Hierarchies, Networks |
| **Searching** | Binary Search | $O(log n)$ | Sorted data lookup |
| **Sorting** | Quick/Merge Sort | $O(n log n)$ | Ordering data, databases |
| **Hashing** | Hash Map | $O(1)$ avg | Caching, Frequency maps |
| **Graph Alg** | Dijkstra | $O((V+E)log V)$ | Shortest path (GPS) |
| **Advanced** | Trie | $O(L)$ word length | Autocomplete |
| **Strings** | KMP | $O(n+m)$ | Pattern matching |
| **Optimization** | DP  | Varies ($O(n^2)$ etc.) | Knapsack, LCS |

This syllabus forms the core of **Data Structures and Algorithms** as per HEC guidelines. Mastering these points with the provided snippets and interview questions will prepare you for both academic exams and technical interviews.

also explain all big o notation like how to meaure an algo speed what is big o of n list all famous alogo rithems in a taable and give me there speed

# Complete Guide to Big-O Notation & Algorithm Analysis

## What is Big-O Notation?

**Big-O Notation** is the mathematical language we use to describe **how an algorithm's runtime grows** as the input size ($n$) approaches infinity. It measures **scalability**, not raw speed.

### How to Measure Algorithm Speed

When measuring algorithm speed, we consider:

1.  **Input Size ($n$)** - The amount of data (e.g., array length, string length, number of nodes)
    
2.  **Operations Count** - How many basic operations (comparisons, assignments) are performed
    
3.  **Growth Rate** - How the operation count increases as $n$ increases
    

### The Core Concept

```

If an algorithm takes 2 seconds for n=1000
Big-O tells you: How many seconds for n=1,000,000?
```
**Not about:**

*   Hardware speed (CPU, RAM)
    
*   Programming language
    
*   Compiler optimizations
    

**About:**

*   Number of steps relative to input size
    
*   Efficiency patterns
    

- - -

## Common Big-O Complexities (Fastest to Slowest)

| Notation | Name | n=10 | n=100 | n=1,000 | n=10,000 | Efficiency |
| --- | --- | --- | --- | --- | --- | --- |
| **O(1)** | Constant | 1   | 1   | 1   | 1   | ⭐⭐⭐⭐⭐ Excellent |
| **O(log n)** | Logarithmic | 3   | 7   | 10  | 13  | ⭐⭐⭐⭐⭐ Excellent |
| **O(n)** | Linear | 10  | 100 | 1,000 | 10,000 | ⭐⭐⭐⭐ Good |
| **O(n log n)** | Linearithmic | 33  | 664 | 9,966 | 132,877 | ⭐⭐⭐ Fair |
| **O(n²)** | Quadratic | 100 | 10,000 | 1M  | 100M | ⭐⭐ Poor |
| **O(2ⁿ)** | Exponential | 1,024 | 1.3×10³⁰ | Huge | Impossible | ⭐ Very Poor |
| **O(n!)** | Factorial | 3.6M | 9.3×10¹⁵⁷ | Impossible | Impossible | ⭐ Extremely Poor |

- - -

## Detailed Explanation of Each Big-O

### 1. **O(1) - Constant Time**

The algorithm always takes the same time regardless of input size.

```py
def get_first_element(arr):
    return arr[0]  # Always 1 operation
def constant_time_examples():
    # Array access
    arr[5] = 10
    
    # Arithmetic operations
    result = 5 + 3
    
    # Hash map lookup
    value = hash_map.get("key")
    
    # Push/pop from stack
    stack.append(5)
    stack.pop()
```
**Real-world examples:**

*   Accessing array element by index
    
*   Inserting at beginning of linked list
    
*   Hash table lookup (average case)
    
*   Stack push/pop
    

- - -

### 2. **O(log n) - Logarithmic Time**

The algorithm repeatedly divides the problem size by a factor (usually 2). Doubling input adds only 1 extra step.

```py
def binary_search(arr, target):
    left, right = 0, len(arr) - 1
    steps = 0
    
    while left <= right:
        steps += 1
        mid = (left + right) // 2
        
        if arr[mid] == target:
            print(f"Found in {steps} steps")
            return mid
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    
    print(f"Not found after {steps} steps")
    return -1
# n=1,000,000 → only ~20 steps needed!
binary_search(list(range(1000000)), 500000)
```
**Why it's fast:** Each step eliminates half the remaining data.

*   n=1,000 → ~10 steps
    
*   n=1,000,000 → ~20 steps
    
*   n=1,000,000,000 → ~30 steps
    

**Real-world examples:**

*   Binary search in sorted array
    
*   Finding in balanced BST
    
*   Heap operations (insert/delete)
    

- - -

### 3. **O(n) - Linear Time**

Time grows proportionally with input size. Doubling input doubles the time.

```py
def linear_search(arr, target):
    steps = 0
    for i, value in enumerate(arr):
        steps += 1
        if value == target:
            print(f"Found in {steps} steps")
            return i
    print(f"Not found after {steps} steps")
    return -1
# n=1,000 → up to 1,000 steps
# n=1,000,000 → up to 1,000,000 steps
```
```py
def sum_array(arr):
    total = 0
    for num in arr:  # Visits each element once
        total += num
    return total
def find_max(arr):
    max_val = arr[0]
    for num in arr:  # Visits each element once
        if num > max_val:
            max_val = num
    return max_val
```
**Real-world examples:**

*   Linear search
    
*   Array traversal
    
*   Finding max/min
    
*   String concatenation (if copying)
    

- - -

### 4. **O(n log n) - Linearithmic Time**

The "sweet spot" for sorting algorithms. Efficient for large datasets.

```py
def merge_sort(arr):
    if len(arr) <= 1:
        return arr
    
    mid = len(arr) // 2
    left = merge_sort(arr[:mid])   # Recurse on half
    right = merge_sort(arr[mid:])  # Recurse on half
    
    return merge(left, right)  # Merge O(n)
# Why O(n log n)?
# log n levels of recursion
# Each level does O(n) work
# Total = n * log n
```
**Visualization:**

```

n=1,000 → ~10,000 operations
n=1,000,000 → ~20,000,000 operations
```
**Real-world examples:**

*   Merge Sort
    
*   Quick Sort (average case)
    
*   Heap Sort
    
*   Most efficient sorting algorithms
    

- - -

### 5. **O(n²) - Quadratic Time**

Nested loops. Doubling input quadruples the time. Becomes slow quickly.

```py
def bubble_sort(arr):
    n = len(arr)
    steps = 0
    
    for i in range(n):
        for j in range(0, n-i-1):  # Nested loop!
            steps += 1
            if arr[j] > arr[j+1]:
                arr[j], arr[j+1] = arr[j+1], arr[j]
    
    print(f"Sorted with {steps} steps")
    return arr
# n=100 → ~5,000 steps
# n=1,000 → ~500,000 steps
# n=10,000 → ~50,000,000 steps (very slow!)
```
```py
def find_duplicates_naive(arr):
    duplicates = []
    for i in range(len(arr)):      # O(n)
        for j in range(i+1, len(arr)):  # O(n)
            if arr[i] == arr[j]:
                duplicates.append(arr[i])
    return duplicates  # O(n²) - bad!
```
**Real-world examples:**

*   Bubble Sort
    
*   Selection Sort
    
*   Insertion Sort
    
*   Naive nested loops
    
*   Matrix multiplication (naive)
    

- - -

### 6. **O(2ⁿ) - Exponential Time**

Time doubles with each additional input element. Useful only for very small inputs.

```py
def fibonacci_recursive(n):
    if n <= 1:
        return n
    # Makes 2 recursive calls per call
    return fibonacci_recursive(n-1) + fibonacci_recursive(n-2)
# n=40 → ~2⁴⁰ = 1 trillion operations (too slow!)
```
```py
def generate_subsets(arr):
    """Generate all subsets of an array"""
    n = len(arr)
    result = []
    for i in range(2**n):  # 2ⁿ iterations!
        subset = []
        for j in range(n):
            if i & (1 << j):
                subset.append(arr[j])
        result.append(subset)
    return result
# n=10 → 1,024 subsets (okay)
# n=30 → 1 billion subsets (impossible)
```
**Real-world examples:**

*   Naive Fibonacci
    
*   Subset generation
    
*   Brute force TSP (Traveling Salesman)
    
*   Recursive backtracking without pruning
    

- - -

### 7. **O(n!) - Factorial Time**

Worst-case complexity. Adds a factorial number of operations.

```py
def generate_permutations(arr, start=0):
    if start == len(arr):
        print(arr)  # n! permutations
        return
    
    for i in range(start, len(arr)):  # n choices
        arr[start], arr[i] = arr[i], arr[start]
        generate_permutations(arr, start + 1)  # (n-1)! choices
        arr[start], arr[i] = arr[i], arr[start]
# n=5 → 120 permutations
# n=10 → 3,628,800 permutations
# n=20 → 2.4×10¹⁸ permutations (impossible!)
```
**Real-world examples:**

*   All permutations
    
*   Brute force traveling salesman
    
*   Some combinatorial optimization
    

- - -

## Complete Algorithm Speed Table

| Algorithm Category | Algorithm | Best | Average | Worst | Space |
| --- | --- | --- | --- | --- | --- |
| **Searching** |     |     |     |     |     |
|     | Linear Search | O(1) | O(n) | O(n) | O(1) |
|     | Binary Search | O(1) | O(log n) | O(log n) | O(1) |
|     | Jump Search | -  | O(√n) | O(√n) | O(1) |
|     | Interpolation Search | O(1) | O(log log n) | O(n) | O(1) |
|     | Ternary Search | -  | O(log₃ n) | O(log₃ n) | O(1) |
|     | Exponential Search | -  | O(log n) | O(log n) | O(1) |
| **Sorting** |     |     |     |     |     |
|     | Bubble Sort | O(n) | O(n²) | O(n²) | O(1) |
|     | Selection Sort | O(n²) | O(n²) | O(n²) | O(1) |
|     | Insertion Sort | O(n) | O(n²) | O(n²) | O(1) |
|     | Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) |
|     | Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) |
|     | Heap Sort | O(n log n) | O(n log n) | O(n log n) | O(1) |
|     | Counting Sort | O(n+k) | O(n+k) | O(n+k) | O(k) |
|     | Radix Sort | O(nk) | O(nk) | O(nk) | O(n+k) |
|     | Bucket Sort | O(n+k) | O(n+k) | O(n²) | O(n+k) |
| **Graph Algorithms** |     |     |     |     |     |
|     | BFS/DFS | O(V+E) | O(V+E) | O(V+E) | O(V) |
|     | Dijkstra (Binary Heap) | -  | O((V+E) log V) | O((V+E) log V) | O(V) |
|     | Bellman-Ford | -  | O(VE) | O(VE) | O(V) |
|     | Floyd-Warshall | O(V³) | O(V³) | O(V³) | O(V²) |
|     | Prim's (Heap) | -  | O((V+E) log V) | O((V+E) log V) | O(V) |
|     | Kruskal's | -  | O(E log V) | O(E log V) | O(V) |
|     | Topological Sort | O(V+E) | O(V+E) | O(V+E) | O(V) |
|     | Kahn's Algorithm | O(V+E) | O(V+E) | O(V+E) | O(V) |
| **Tree Algorithms** |     |     |     |     |     |
|     | BST Search | O(log n) | O(log n) | O(n) | O(1) |
|     | BST Insert | O(log n) | O(log n) | O(n) | O(1) |
|     | BST Delete | O(log n) | O(log n) | O(n) | O(1) |
|     | AVL Insert | O(log n) | O(log n) | O(log n) | O(1) |
|     | Red-Black Insert | O(log n) | O(log n) | O(log n) | O(1) |
|     | Heapify | -  | O(n) | O(n) | O(1) |
|     | Heap Insert/Extract | O(log n) | O(log n) | O(log n) | O(1) |
| **Dynamic Programming** |     |     |     |     |     |
|     | Fibonacci (DP) | O(n) | O(n) | O(n) | O(1) |
|     | Knapsack (0/1) | -  | O(nW) | O(nW) | O(nW) |
|     | LCS (Longest Common Subsequence) | -  | O(mn) | O(mn) | O(mn) |
|     | Matrix Chain | -  | O(n³) | O(n³) | O(n²) |
|     | Edit Distance | -  | O(mn) | O(mn) | O(mn) |
| **String Algorithms** |     |     |     |     |     |
|     | Naive Pattern Matching | O(n) | O(mn) | O(mn) | O(1) |
|     | KMP | O(n+m) | O(n+m) | O(n+m) | O(m) |
|     | Rabin-Karp | O(n+m) | O(n+m) | O(nm) | O(1) |
|     | Boyer-Moore | O(n/m) | O(n+m) | O(nm) | O(m) |
|     | Trie Search | O(m) | O(m) | O(m) | O(nm) |
|     | Z-Algorithm | -  | O(n+m) | O(n+m) | O(n) |
|     | Manacher's (Palindrome) | -  | O(n) | O(n) | O(n) |
| **Data Structure Operations** |     |     |     |     |     |
|     | Array Access | O(1) | O(1) | O(1) | O(n) |
|     | Array Insert/Delete | O(n) | O(n) | O(n) | O(n) |
|     | Linked List Access | O(n) | O(n) | O(n) | O(n) |
|     | Linked List Insert/Delete | O(1) | O(1) | O(1) | O(n) |
|     | Stack Push/Pop | O(1) | O(1) | O(1) | O(n) |
|     | Queue Enqueue/Dequeue | O(1) | O(1) | O(1) | O(n) |
|     | Hash Table (avg) | O(1) | O(1) | O(n) | O(n) |
|     | Binary Heap Insert | O(log n) | O(log n) | O(log n) | O(n) |
|     | Binary Heap Extract Min | O(log n) | O(log n) | O(log n) | O(n) |

- - -

## How to Calculate Big-O (Step-by-Step)

### 1. **Identify Basic Operations**

```py
def example1(arr):
    sum = 0                     # O(1)
    for num in arr:            # O(n) loop
        sum += num              # O(1) per iteration
    return sum                  # O(1)
# Total: O(1) + O(n)*O(1) + O(1) = O(n)
```
### 2. **Drop Constants and Lower Terms**

```py
def example2(arr):
    # O(n) operation
    for i in range(len(arr)):
        print(arr[i])
    
    # Another O(n) operation
    for i in range(len(arr)):
        print(arr[i] * 2)
    
    # O(n) operation again
    for i in range(len(arr)):
        print(arr[i] * 3)
# Total: O(n) + O(n) + O(n) = O(3n) = O(n)
# Constants are dropped!
```
### 3. **Handle Nested Loops (Multiply)**

```py
def example3(arr):
    for i in range(len(arr)):          # O(n)
        for j in range(len(arr)):      # O(n)
            print(arr[i] + arr[j])     # O(1)
# Total: O(n) * O(n) * O(1) = O(n²)
```
### 4. **Add for Sequential Operations (Add)**

```py
def example4(arr):
    # O(n²) operation
    for i in range(len(arr)):
        for j in range(len(arr)):
            print(arr[i] + arr[j])
    
    # O(n) operation
    for i in range(len(arr)):
        print(arr[i])
    
    # O(1) operation
    print("Done")
    
# Total: O(n²) + O(n) + O(1) = O(n²)
# Take the dominant term!
```
- - -

## Space Complexity (Memory Usage)

Time complexity gets more attention, but **space complexity** matters too.

```py
def space_examples(arr):
    # O(1) space - constant extra memory
    constant_space = arr[0] + arr[1]
    
    # O(n) space - creates new array
    new_array = [x * 2 for x in arr]
    
    # O(n) space - recursive call stack
    if len(arr) <= 1:
        return arr
    return space_examples(arr[1:])
```
**Common Space Complexities:**

*   **O(1)**: In-place operations (bubble sort, selection sort)
    
*   **O(n)**: Creating a copy, recursion depth, hash tables
    
*   **O(n²)**: Storing all pairs (graph adjacency matrix)
    

- - -

## Quick Decision Guide

| Problem Characteristic | Choose Algorithm | Complexity |
| --- | --- | --- |
| **Small dataset (< 100)** | Anything | Any |
| **Large sorted data** | Binary Search | O(log n) |
| **Need to sort** | Quick/Merge/Heap Sort | O(n log n) |
| **Need sorted + stability** | Merge Sort | O(n log n) |
| **Sort with small range** | Counting/Radix Sort | O(n) |
| **Fast lookups** | Hash Table | O(1) avg |
| **Ordered data** | BST/AVL Tree | O(log n) |
| **Priority operations** | Heap | O(log n) |
| **Graph traversal** | BFS/DFS | O(V+E) |
| **Shortest path** | Dijkstra | O((V+E) log V) |
| **All-pairs shortest path** | Floyd-Warshall | O(V³) |
| **Pattern matching** | KMP/Boyer-Moore | O(n+m) |

- - -

## Common Mistakes to Avoid

1.  **Confusing average with worst-case**
    
    *   Hash tables: O(1) average, O(n) worst-case
        
2.  **Ignoring space complexity**
    
    *   Recursive algorithms often use O(n) stack space
        
3.  **Overlooking constant factors**
    
    *   For small n, O(n²) might be faster than O(n log n) due to constants
        
4.  **Forgetting input types**
    
    *   Sorting strings is O(s·n log n) where s is string length
        
5.  **Not considering the base of log**
    
    *   In Big-O, log₂ n = log₁₀ n = O(log n) (constant factors don't matter)
        

- - -

## Summary: Key Takeaways

1.  **Big-O measures scalability** - how performance degrades as input grows
    
2.  **Focus on the dominant term** - ignore constants and lower-order terms
    
3.  **O(1) < O(log n) < O(n) < O(n log n) < O(n²) < O(2ⁿ) < O(n!)**
    
4.  **Always consider both time AND space** - sometimes you trade memory for speed
    
5.  **Choose the right tool** - O(n) solution is fine if O(log n) adds unnecessary complexity
    
6.  **Real-world performance depends on constants** - sometimes an O(n²) algorithm with low constants beats an O(n log n) algorithm with high constants for small n
    

**Remember:** The goal is to write algorithms that are **fast enough** for your specific use case, not always to achieve the theoretical optimum!