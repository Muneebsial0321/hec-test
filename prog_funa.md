
# CPP

## 1\. Data Types & Variables

```cpp

// Primitive types
int x \= 42;
double pi \= 3.14159;
char grade \= 'A';
bool flag \= true;
// Type modifiers
unsigned int u \= 100;
long long big \= 1e12;
short small \= 100;
// Auto type deduction
auto a \= 10;        // int
auto b \= 3.14;      // double
// Constants
const int DAYS \= 7;
constexpr int SQUARE(int n) { return n \* n; }  // compile-time
// Initialization
int c{5};           // uniform initialization (preferred)
int d \= 5;          // copy initialization
```

## 2\. Operators & Expressions

```cpp

// Arithmetic: + - \* / %
int sum \= 5 + 3;
// Relational: == != < > <= >=
if (a \== b) { }
// Logical: && || !
if (x \> 0 && y < 10) { }
// Bitwise: & | ^ ~ << >>
int flags \= 0x0F;
flags |= 0x01;      // set bit
// Ternary
int max \= (a \> b) ? a : b;
// Increment/Decrement
i++;    // post-increment
++i;    // pre-increment
// Compound assignment
x += 5;   // x = x + 5
```

## 3\. Control Structures

```cpp

// if-else
if (condition) {
    // ...
} else if (other) {
    // ...
} else {
    // ...
}
// switch
switch (value) {
    case 1: break;
    case 2: break;
    default: break;
}
// Loops
for (int i \= 0; i < 10; ++i) { }
for (auto item : container) { }     // range-based for
while (condition) { }
do { } while (condition);
// break, continue
```

## 4\. Functions / Methods

```cpp

// Basic function
int add(int a, int b) {
    return a + b;
}
// Default parameters
void greet(std::string name \= "World") { }
// Overloading
void print(int x);
void print(double x);
// Pass by reference (avoid copy)
void modify(int& ref) { ref \= 10; }
// Pass by const reference (read-only)
void display(const std::string& s) { }
// Lambda expressions
auto square \= \[\](int x) { return x \* x; };
std::sort(v.begin(), v.end(), \[\](int a, int b) { return a \> b; });
// Inline (hint to compiler)
inline int fastAdd(int a, int b) { return a + b; }
```

## 5\. Input / Output Handling

```cpp

#include <iostream>
#include <fstream>
#include <sstream>
// Console I/O
std::cout << "Hello" << std::endl;
int x;
std::cin \>> x;
std::cerr << "Error!" << std::endl;
// Formatted output
#include <iomanip>
std::cout << std::setprecision(2) << std::fixed << 3.14159;
// File I/O
std::ifstream infile("input.txt");
std::ofstream outfile("output.txt");
std::string line;
while (std::getline(infile, line)) { }
// String streams
std::stringstream ss;
ss << "Value: " << 42;
std::string result \= ss.str();
```

## 6\. Strings & Text Processing

```cpp

#include <string>
#include <cstring>   // C-style
// C++ strings
std::string s \= "Hello";
s += " World";
int len \= s.length();      // or s.size()
char ch \= s\[0\];
std::string sub \= s.substr(0, 5);
size\_t pos \= s.find("World");
if (pos != std::string::npos) { }
// C-style strings (char arrays)
char str\[\] \= "Hello";
char\* p \= str;
int len2 \= strlen(str);
strcmp(str1, str2);
strcpy(dest, src);
// String conversion
int num \= std::stoi("123");
double dbl \= std::stod("3.14");
std::string tostr \= std::to\_string(456);
```

## 7\. Arrays & Collections

```cpp

// C-style arrays
int arr\[5\] \= {1, 2, 3, 4, 5};
int\* ptr \= arr;      // array decays to pointer
// std::array (fixed size, safer)
#include <array>
std::array<int, 5\> arr2 \= {1, 2, 3, 4, 5};
arr2\[0\] \= 10;
// std::vector (dynamic array)
#include <vector>
std::vector<int\> vec \= {1, 2, 3};
vec.push\_back(4);
vec.pop\_back();
vec.size();
vec.empty();
vec\[0\];               // unchecked access
vec.at(0);            // bounds-checked
// std::list (doubly linked)
#include <list>
std::list<int\> lst \= {1, 2, 3};
lst.push\_front(0);
// std::map (key-value)
#include <map>
std::map<std::string, int\> ages;
ages\["Alice"\] \= 25;
if (ages.count("Bob")) { }
// std::unordered\_map (hash table)
#include <unordered\_map>
std::unordered\_map<std::string, int\> hashmap;
// Iterators
for (auto it \= vec.begin(); it != vec.end(); ++it) { }
for (const auto& item : vec) { }   // range-based
```

## 8\. Object-Oriented Programming (OOP)

```cpp

// Class definition
class Rectangle {
private:
    double width, height;
    
public:
    // Constructor
    Rectangle(double w, double h) : width(w), height(h) { }
    
    // Default constructor
    Rectangle() : width(0), height(0) { }
    
    // Destructor
    ~Rectangle() { }
    
    // Methods
    double area() const { return width \* height; }
    
    // Getter/Setter
    void setWidth(double w) { width \= w; }
    double getWidth() const { return width; }
    
    // Static member
    static int count;
};
// Static member definition
int Rectangle::count \= 0;
// Inheritance
class Square : public Rectangle {
public:
    Square(double side) : Rectangle(side, side) { }
};
// Polymorphism (virtual functions)
class Shape {
public:
    virtual double area() const \= 0;  // pure virtual
    virtual ~Shape() \= default;        // virtual destructor
};
class Circle : public Shape {
    double radius;
public:
    Circle(double r) : radius(r) { }
    double area() const override { return 3.14159 \* radius \* radius; }
};
// Access specifiers: public, private, protected
// Struct (default public)
struct Point {
    int x, y;
};
```

## 9\. Memory Management Concepts (Pointers & Stuff)

```cpp

// Pointers
int x \= 10;
int\* ptr \= &x;      // pointer to x
\*ptr \= 20;          // dereference
// Null pointer
int\* p \= nullptr;   // modern C++
int\* p2 \= NULL;     // legacy
int\* p3 \= 0;        // legacy
// References (aliases, cannot be null)
int& ref \= x;
ref \= 30;           // changes x
// Dynamic memory (manual)
int\* arr \= new int\[10\];   // allocate array
delete\[\] arr;              // deallocate
int\* obj \= new int(5);     // single object
delete obj;
// Smart pointers (RAII, modern C++)
#include <memory>
std::unique\_ptr<int\> up \= std::make\_unique<int\>(10);   // exclusive ownership
std::shared\_ptr<int\> sp \= std::make\_shared<int\>(20);   // shared ownership
std::weak\_ptr<int\> wp \= sp;                            // non-owning reference
// Pointer arithmetic
int arr2\[\] \= {1, 2, 3};
int\* pArr \= arr2;
pArr++;          // points to next element
// Function pointers
void (\*funcPtr)(int) \= &someFunction;
funcPtr(5);
```

## 10\. Exception & Error Handling

```cpp

#include <stdexcept>
#include <exception>
// Basic try-catch
try {
    if (error) {
        throw std::runtime\_error("Something went wrong");
    }
} catch (const std::runtime\_error& e) {
    std::cerr << e.what() << std::endl;
} catch (const std::exception& e) {
    // Catch any standard exception
    std::cerr << e.what() << std::endl;
} catch (...) {
    // Catch anything
    std::cerr << "Unknown exception" << std::endl;
}
// Custom exception
class MyException : public std::exception {
public:
    const char\* what() const noexcept override {
        return "My custom error";
    }
};
// Noexcept specifier
void safeFunction() noexcept { }
// Assertions
#include <cassert>
assert(x \> 0 && "x must be positive");
```

## 11\. Modules, Packages & Libraries

```cpp

// Preprocessor includes
#include <iostream>      // system header
#include "myheader.h"    // user header
// Header guards (in .h files)
#ifndef MYHEADER\_H
#define MYHEADER\_H
// declarations
#endif
// Modern C++20 modules (alternative to headers)
// module math;
// export int add(int a, int b) { return a + b; }
// Namespaces
namespace MyLib {
    void function() { }
}
using namespace MyLib;    // bring into scope
// Common standard libraries:
// <iostream>, <vector>, <string>, <algorithm>, <memory>
// <thread>, <chrono>, <filesystem> (C++17)
```

## 12\. Advanced Programming Concepts

```cpp

// Templates (compile-time polymorphism)
template <typename T\>
T max(T a, T b) {
    return (a \> b) ? a : b;
}
// Class template
template <typename T\>
class Box {
    T value;
public:
    Box(T v) : value(v) { }
    T get() const { return value; }
};
// Specialization
template <\>
class Box<bool\> { /\* specialized \*/ };
// Variadic templates (C++11)
template<typename... Args\>
void print(Args... args) {
    (std::cout << ... << args);  // fold expression (C++17)
}
// Move semantics
std::vector<int\> createVector() {
    std::vector<int\> v \= {1, 2, 3};
    return v;   // move (not copy)
}
std::vector<int\> v2 \= std::move(v);   // transfer ownership
// RAII (Resource Acquisition Is Initialization)
class FileHandle {
    FILE\* f;
public:
    FileHandle(const char\* name) : f(fopen(name, "r")) { }
    ~FileHandle() { if (f) fclose(f); }
    // no copy, but move enabled
};
```

## 13\. Concurrency & Parallelism (Introductory)

```cpp

#include <thread>
#include <mutex>
#include <future>
#include <atomic>
// Basic thread
void worker(int id) {
    std::cout << "Thread " << id << std::endl;
}
std::thread t1(worker, 1);
t1.join();      // wait for completion
// t1.detach(); // run independently
// Mutex for synchronization
std::mutex mtx;
int counter \= 0;
void safeIncrement() {
    std::lock\_guard<std::mutex\> lock(mtx);  // RAII lock
    counter++;
}
// Atomic operations
std::atomic<int\> atomicCounter(0);
atomicCounter++;
// async and future
auto future \= std::async(std::launch::async, \[\]() {
    return 42;
});
int result \= future.get();   // blocks until ready
// Simple parallel for (C++17 with execution policies)
#include <algorithm>
#include <execution>
std::vector<int\> vec(1000);
std::for\_each(std::execution::par, vec.begin(), vec.end(), \[\](int& x) {
    x \*= 2;
});
```

## 14\. Debugging, Testing & Optimization

```cpp

// Assertions
#include <cassert>
assert(ptr != nullptr);
// Static assertions (compile-time)
static\_assert(sizeof(int) \== 4, "int is not 4 bytes");
// Logging (simple)
#define LOG(msg) std::cerr << "\[LOG\] " << msg << std::endl
// Compiler optimizations
// -O2, -O3 flags
// Profile-guided optimization (PGO)
// Use tools: gprof, perf, valgrind
// Move semantics for efficiency
void process(std::vector<int\> v);           // copies
void process(std::vector<int\>&& v);         // moves
// Constexpr for compile-time evaluation
constexpr int factorial(int n) {
    return n <= 1 ? 1 : n \* factorial(n \- 1);
}
constexpr int FIVE\_FACT \= factorial(5);     // computed at compile time
// inline hints
inline void hotFunction() { }
// Common debugging macros
#ifdef DEBUG
    #define DEBUG\_PRINT(x) std::cerr << #x << " = " << x << std::endl
#else
    #define DEBUG\_PRINT(x)
#endif
```

**Quick Compilation Commands:**

bash

```bash

g++ \-std\=c++17 \-Wall \-Wextra \-O2 program. \-o program
g++ \-std\=c++20 \-g program. \-o program\_debug   \# with debug symbols



```
- - -

#  Java

## 1\. Data Types & Variables

```java

// Primitive types
int x \= 42;
double pi \= 3.14159;
char grade \= 'A';
boolean flag \= true;
byte b \= 127;
short s \= 1000;
long big \= 1\_000\_000\_000L;      // L suffix required
float f \= 3.14f;                // f suffix required
// Reference types
String name \= "Java";
Integer obj \= 10;                // Autoboxing
// Type inference (Java 10+)
var autoInt \= 10;               // inferred as int
var autoString \= "Hello";       // inferred as String
// Constants
final int DAYS\_IN\_WEEK \= 7;
static final double PI \= 3.14159;  // class constant
// Variable scope
{
    int blockScoped \= 5;
}
// blockScoped not accessible here
```

## 2\. Operators & Expressions

```java

// Arithmetic: + - \* / %
int sum \= 5 + 3;
int quotient \= 10 / 3;      // 3 (integer division)
double precise \= 10.0 / 3;  // 3.333...
// Relational: == != < > <= >=
if (a \== b) { }
// Logical: && || !
if (x \> 0 && y < 10) { }
// Bitwise: & | ^ ~ << >>
int flags \= 0x0F;
flags |= 0x01;      // set bit
// Ternary
int max \= (a \> b) ? a : b;
// Increment/Decrement
i++;    // post-increment
++i;    // pre-increment
// Compound assignment
x += 5;   // x = x + 5
// Instanceof
if (obj instanceof String) {
    String str \= (String) obj;
}
// Pattern matching instanceof (Java 16+)
if (obj instanceof String str) {
    System.out.println(str.length());
}
```

## 3\. Control Structures

```java

// if-else
if (condition) {
    // ...
} else if (other) {
    // ...
} else {
    // ...
}
// switch (traditional)
switch (value) {
    case 1:
        // ...
        break;
    case 2:
        // ...
        break;
    default:
        // ...
}
// switch expression (Java 14+)
int result \= switch (day) {
    case MONDAY, FRIDAY \-> 1;
    case TUESDAY \-> 2;
    default \-> {
        System.out.println("Other");
        yield 0;
    }
};
// Loops
for (int i \= 0; i < 10; i++) { }
for (String item : collection) { }     // enhanced for-each
while (condition) { }
do { } while (condition);
// break with label (for nested loops)
outer:
for (int i \= 0; i < 10; i++) {
    for (int j \= 0; j < 10; j++) {
        if (condition) break outer;
    }
}
```

## 4\. Functions / Methods

```java

// Basic method
public int add(int a, int b) {
    return a + b;
}
// Method overloading
public void print(int x) { }
public void print(double x) { }
public void print(String x) { }
// Varargs
public void printAll(String... args) {
    for (String s : args) {
        System.out.println(s);
    }
}
// Static methods
public static void utilityMethod() { }
// Return types
public void noReturn() { }           // void
public int returnsValue() { return 0; }
// Access modifiers
// public, private, protected, package-private (default)
// Lambda expressions (Java 8+)
Runnable r \= () \-> System.out.println("Hello");
Function<Integer, Integer\> square \= x \-> x \* x;
BiFunction<Integer, Integer, Integer\> add \= (a, b) \-> a + b;
// Method references
List<String\> list \= Arrays.asList("a", "b");
list.forEach(System.out::println);    // method reference
```

## 5\. Input / Output Handling

```java

import java.util.Scanner;
import java.io.\*;
// Console input
Scanner scanner \= new Scanner(System.in);
System.out.print("Enter name: ");
String name \= scanner.nextLine();
int age \= scanner.nextInt();
scanner.close();                    // always close
// Formatted output
System.out.printf("Name: %s, Age: %d%n", name, age);
System.out.println("Simple output");
// File reading
try (BufferedReader reader \= new BufferedReader(new FileReader("file.txt"))) {
    String line;
    while ((line \= reader.readLine()) != null) {
        System.out.println(line);
    }
} catch (IOException e) {
    e.printStackTrace();
}
// File writing
try (BufferedWriter writer \= new BufferedWriter(new FileWriter("output.txt"))) {
    writer.write("Hello World");
} catch (IOException e) {
    e.printStackTrace();
}
// NIO (modern I/O)
import java.nio.file.\*;
List<String\> lines \= Files.readAllLines(Paths.get("file.txt"));
Files.write(Paths.get("output.txt"), "content".getBytes());
```

## 6\. Strings & Text Processing

```java

// String creation
String s1 \= "Hello";
String s2 \= new String("Hello");     // not recommended
char\[\] chars \= {'H', 'i'};
String s3 \= new String(chars);
// String methods
int len \= s1.length();
char ch \= s1.charAt(0);
String sub \= s1.substring(0, 2);
int index \= s1.indexOf("ell");
boolean eq \= s1.equals("Hello");      // content comparison
boolean eqIgnore \= s1.equalsIgnoreCase("hello");
boolean contains \= s1.contains("ell");
String replaced \= s1.replace('l', 'p');
String upper \= s1.toUpperCase();
String trimmed \= "  text  ".trim();
// String immutability
s1 \= s1 + " World";                   // creates new string
// StringBuilder (mutable)
StringBuilder sb \= new StringBuilder();
sb.append("Hello");
sb.append(" World");
sb.insert(0, "Start: ");
String result \= sb.toString();
// StringBuffer (thread-safe, slower)
StringBuffer buffer \= new StringBuffer();
// String formatting
String formatted \= String.format("Value: %.2f", 3.14159);
String json \= "{\\"name\\": \\"%s\\"}".formatted("John");  // Java 15+
// Text blocks (Java 13+)
String jsonBlock \= """
    {
        "name": "John",
        "age": 30
    }
    """;
```

## 7\. Arrays & Collections

```java

import java.util.\*;
// Arrays
int\[\] arr \= new int\[5\];
int\[\] arr2 \= {1, 2, 3, 4, 5};
arr\[0\] \= 10;
int length \= arr.length;              // .length property, not method
// Multidimensional arrays
int\[\]\[\] matrix \= new int\[3\]\[3\];
int\[\]\[\] matrix2 \= {{1, 2}, {3, 4}};
// ArrayList (dynamic array)
List<String\> list \= new ArrayList<\>();
list.add("Apple");
list.add(0, "Banana");                // insert at index
String item \= list.get(0);
list.set(0, "Orange");
list.remove(0);
list.size();
list.isEmpty();
list.contains("Apple");
// LinkedList
List<String\> linkedList \= new LinkedList<\>();
// HashSet (unique, unordered)
Set<String\> set \= new HashSet<\>();
set.add("A");
set.add("B");
set.contains("A");
// TreeSet (sorted)
Set<String\> treeSet \= new TreeSet<\>();
// HashMap
Map<String, Integer\> map \= new HashMap<\>();
map.put("Alice", 25);
map.put("Bob", 30);
int age \= map.get("Alice");
int defaultAge \= map.getOrDefault("Charlie", 0);
map.containsKey("Alice");
map.forEach((k, v) \-> System.out.println(k + ": " + v));
// TreeMap (sorted)
Map<String, Integer\> treeMap \= new TreeMap<\>();
// Stack
Stack<Integer\> stack \= new Stack<\>();
stack.push(1);
int top \= stack.pop();
// Queue
Queue<String\> queue \= new LinkedList<\>();
queue.offer("First");
String first \= queue.poll();
// Collections utility
Collections.sort(list);
Collections.reverse(list);
Collections.shuffle(list);
Collections.max(list);
```

## 8\. Object-Oriented Programming (OOP)

```java

// Class definition
public class Rectangle {
    // Fields
    private double width;
    private double height;
    private static int instanceCount \= 0;    // static field
    
    // Constructor
    public Rectangle(double width, double height) {
        this.width \= width;
        this.height \= height;
        instanceCount++;
    }
    
    // Default constructor
    public Rectangle() {
        this(0, 0);    // constructor chaining
    }
    
    // Methods
    public double area() {
        return width \* height;
    }
    
    // Getter/Setter
    public double getWidth() {
        return width;
    }
    
    public void setWidth(double width) {
        this.width \= width;
    }
    
    // Static method
    public static int getInstanceCount() {
        return instanceCount;
    }
    
    // Override
    @Override
    public String toString() {
        return "Rectangle\[width=" + width + ", height=" + height + "\]";
    }
}
// Inheritance
public class Square extends Rectangle {
    public Square(double side) {
        super(side, side);    // call parent constructor
    }
    
    @Override
    public double area() {
        return super.area();   // call parent method
    }
}
// Abstract class
public abstract class Shape {
    protected String color;
    
    public Shape(String color) {
        this.color \= color;
    }
    
    public abstract double area();    // abstract method
    
    public String getColor() {
        return color;
    }
}
// Interface
public interface Drawable {
    void draw();                      // abstract method
    default void print() {            // default method (Java 8+)
        System.out.println("Printing...");
    }
    static void info() {              // static method
        System.out.println("Drawable interface");
    }
}
// Multiple interface implementation
public class Circle extends Shape implements Drawable, Comparable<Circle\> {
    private double radius;
    
    public Circle(String color, double radius) {
        super(color);
        this.radius \= radius;
    }
    
    @Override
    public double area() {
        return Math.PI \* radius \* radius;
    }
    
    @Override
    public void draw() {
        System.out.println("Drawing circle");
    }
    
    @Override
    public int compareTo(Circle other) {
        return Double.compare(this.radius, other.radius);
    }
}
// Record (Java 14+) - immutable data carrier
public record Point(int x, int y) { }
// Enum
public enum Day {
    MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY, SUNDAY;
    
    public boolean isWeekend() {
        return this \== SATURDAY || this \== SUNDAY;
    }
}
```

## 9\. Memory Management Concepts

```java

// Java has no explicit pointers, but references work similarly
// Object references (like pointers)
Rectangle rect \= new Rectangle(5, 10);   // rect is a reference
Rectangle rect2 \= rect;                  // both reference same object
rect2.setWidth(20);                      // changes rect's width too
// null reference
Rectangle rect3 \= null;
if (rect3 \== null) { }
// Garbage collection (automatic)
rect \= null;        // object eligible for GC
System.gc();        // hint to run GC
// Weak references (for caches)
import java.lang.ref.WeakReference;
WeakReference<Rectangle\> weakRect \= new WeakReference<\>(new Rectangle(1, 2));
Rectangle r \= weakRect.get();
// Soft references (memory-sensitive caches)
import java.lang.ref.SoftReference;
SoftReference<Rectangle\> softRect \= new SoftReference<\>(new Rectangle(1, 2));
// Phantom references (for cleanup)
import java.lang.ref.PhantomReference;
import java.lang.ref.ReferenceQueue;
// Stack vs Heap
// - Primitives and references are on stack
// - Objects are on heap
// - String literals in string pool
// Memory leak prevention
// - Close resources (try-with-resources)
// - Remove references from collections when done
```

## 10\. Exception & Error Handling

```java

// Checked exceptions (must handle or declare)
try {
    FileReader file \= new FileReader("file.txt");
    // ...
} catch (FileNotFoundException e) {
    System.err.println("File not found: " + e.getMessage());
} catch (IOException e) {
    e.printStackTrace();
} finally {
    // Always executes (cleanup)
    System.out.println("Cleanup");
}
// Try-with-resources (Java 7+) - auto close
try (BufferedReader br \= new BufferedReader(new FileReader("file.txt"))) {
    String line \= br.readLine();
    // Auto-closed
} catch (IOException e) {
    e.printStackTrace();
}
// Multi-catch (Java 7+)
try {
    // ...
} catch (IOException | SQLException e) {
    // Handle both
}
// Unchecked exceptions (RuntimeException)
throw new IllegalArgumentException("Invalid argument");
// Custom exception
public class MyException extends Exception {
    public MyException(String message) {
        super(message);
    }
    
    public MyException(String message, Throwable cause) {
        super(message, cause);
    }
}
// Throwing checked exception
public void riskyMethod() throws MyException {
    if (error) {
        throw new MyException("Something went wrong");
    }
}
// Try with resources (multiple)
try (FileInputStream fis \= new FileInputStream("in.txt");
     FileOutputStream fos \= new FileOutputStream("out.txt")) {
    // Use both
}
// Finally block without catch (Java 7+)
try {
    // code
} finally {
    // always runs
}

```

## 11\. Modules, Packages & Libraries

```java

// Package declaration (top of file)
package com.example.myapp;
// Imports
import java.util.\*;                    // import all
import java.util.ArrayList;            // import specific
import static java.lang.Math.PI;       // static import
import static java.lang.Math.sqrt;     // use without class prefix
// Module system (Java 9+) - module-info.java
/\*
module com.example.myapp {
    requires java.sql;
    requires transitive com.example.lib;
    exports com.example.myapp.api;
    opens com.example.myapp.internal to com.example.test;
}
\*/
// Common packages
// java.lang.\*      - automatically imported (String, Math, System)
// java.util.\*      - collections, Scanner, Date
// java.io.\*        - file I/O
// java.nio.\*       - modern I/O
// java.time.\*      - date/time API (Java 8+)
// java.sql.\*       - database
// java.net.\*       - networking
// Building with Maven/Gradle
// Maven: pom.xml with dependencies
// Gradle: build.gradle with dependencies

```

## 12\. Advanced Programming Concepts

```java

// Generics
public class Box<T\> {
    private T value;
    
    public void set(T value) {
        this.value \= value;
    }
    
    public T get() {
        return value;
    }
}
// Wildcards
public void processList(List<? extends Number\> list) { }   // upper bound
public void addToList(List<? super Integer\> list) { }       // lower bound
// Type erasure (generics only at compile time)
// Lambda expressions
List<String\> names \= Arrays.asList("Alice", "Bob", "Charlie");
names.sort((a, b) \-> a.compareTo(b));
names.forEach(name \-> System.out.println(name));
// Stream API (Java 8+)
List<Integer\> numbers \= Arrays.asList(1, 2, 3, 4, 5);
int sum \= numbers.stream()
    .filter(n \-> n % 2 \== 0)
    .map(n \-> n \* 2)
    .reduce(0, Integer::sum);
    
// Parallel streams
int parallelSum \= numbers.parallelStream()
    .mapToInt(Integer::intValue)
    .sum();
// Optional (null safety)
Optional<String\> optional \= Optional.ofNullable(getValue());
String result \= optional.orElse("default");
optional.ifPresent(s \-> System.out.println(s));
// Reflection
Class<?\> clazz \= obj.getClass();
Method\[\] methods \= clazz.getMethods();
Field field \= clazz.getDeclaredField("privateField");
field.setAccessible(true);    // break encapsulation
field.set(obj, "newValue");
// Annotations
@Deprecated
public void oldMethod() { }
@Override
public String toString() { return ""; }
@SuppressWarnings("unchecked")
List<String\> list \= (List<String\>) someRawList;
// Custom annotation
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface Test {
    String description() default "";
}

```

## 13\. Concurrency & Parallelism

```java

// Thread creation
class MyThread extends Thread {
    @Override
    public void run() {
        System.out.println("Running");
    }
}
new MyThread().start();
// Runnable interface
Runnable task \= () \-> System.out.println("Running");
new Thread(task).start();
// ExecutorService (recommended)
import java.util.concurrent.\*;
ExecutorService executor \= Executors.newFixedThreadPool(5);
Future<String\> future \= executor.submit(() \-> {
    Thread.sleep(1000);
    return "Result";
});
String result \= future.get();           // blocks
executor.shutdown();
// Synchronization
public class Counter {
    private int count \= 0;
    
    public synchronized void increment() {   // method synchronization
        count++;
    }
    
    public void incrementBlock() {
        synchronized(this) {                 // block synchronization
            count++;
        }
    }
}
// Atomic variables
AtomicInteger atomicCount \= new AtomicInteger(0);
atomicCount.incrementAndGet();
// Locks
Lock lock \= new ReentrantLock();
lock.lock();
try {
    // critical section
} finally {
    lock.unlock();
}
// Concurrent collections
ConcurrentHashMap<String, Integer\> concurrentMap \= new ConcurrentHashMap<\>();
OnWriteArrayList<String\> copyOnWriteList \= new OnWriteArrayList<\>();
BlockingQueue<String\> queue \= new ArrayBlockingQueue<\>(10);
// CompletableFuture (async, Java 8+)
CompletableFuture.supplyAsync(() \-> "Hello")
    .thenApply(String::toUpperCase)
    .thenAccept(System.out::println)
    .join();
// CountDownLatch (synchronization)
CountDownLatch latch \= new CountDownLatch(3);
// In threads: latch.countDown();
latch.await();    // wait for all 3
// Volatile (visibility)
private volatile boolean running \= true;

```

## 14\. Debugging, Testing & Optimization

```java

// Assertions (enable with -ea flag)
assert x \> 0 : "x must be positive";
// Logging
import java.util.logging.\*;
Logger logger \= Logger.getLogger("MyClass");
logger.info("Processing started");
logger.warning("Potential issue");
logger.fine("Detailed debug");
// System.out for quick debugging
System.out.println("Debug: " + variable);
System.err.println("Error message");
// JUnit testing
import org.junit.jupiter.api.\*;
import static org.junit.jupiter.api.Assertions.\*;
class MyTest {
    @Test
    void testAddition() {
        assertEquals(5, 2 + 3);
        assertTrue(true);
        assertNotNull(new Object());
    }
    
    @BeforeEach
    void setUp() { }
    
    @AfterEach
    void tearDown() { }
}
// Profiling
// Use VisualVM, JProfiler, YourKit
// JVM options for optimization
// -Xms2g -Xmx2g (heap size)
// -XX:+UseG1GC (garbage collector)
// -XX:+PrintGCDetails (GC logging)
// JMH for microbenchmarks (Java Microbenchmark Harness)
// Code optimization tips
// - Use StringBuilder for string concatenation in loops
// - Prefer primitive types over wrapper
// - Cache hashCode for immutable objects
// - Use lazy initialization when appropriate
// - Avoid unnecessary object creation
// Memory profiling
// jmap, jstat, jconsole
// Debugging with IDE
// Breakpoints, step over/into, watch expressions

```

**Quick Compilation & Execution:**


```bash

javac \-d out src/com/example/\*.java   \# compile
java \-cp out com.example.Main         \# run
\# With modules
javac --module-path mods \-d out src/module-info.java src/com/example/\*.java
java --module-path out \--module com.example.app/com.example.Main

```

**Key Java Version Features:**

*   **Java 8**: Lambdas, Streams, Optional, Date/Time API
    
*   **Java 9**: Modules, JShell, private interface methods
    
*   **Java 10**: Local variable type inference (`var`)
    
*   **Java 11**: LTS, HTTP Client, local-variable syntax for lambdas
    
*   **Java 14**: Records, pattern matching for instanceof
    
*   **Java 17**: LTS, sealed classes, enhanced pseudo-random generators
    
*   **Java 21**: LTS, virtual threads, sequenced collections
    


- - -

# Python


## 1\. Data Types & Variables

```py

\# Basic types
x \= 42                     \# int
pi \= 3.14159               \# float
name \= "Python"            \# str
flag \= True                \# bool
nothing \= None             \# NoneType
\# Type hints (Python 3.5+)
x: int \= 42
name: str \= "Python"
\# Multiple assignment
a, b, c \= 1, 2, 3
x \= y \= z \= 0
\# Type conversion
int("123")                 \# 123
float("3.14")              \# 3.14
str(42)                    \# "42"
bool(0)                    \# False
list("abc")                \# \['a', 'b', 'c'\]
\# Type checking
type(x)                    \# <class 'int'>
isinstance(x, int)         \# True
\# Constants (by convention, not enforced)
MAX\_SIZE \= 100
PI \= 3.14159
\# Complex numbers
c \= 3 + 4j
c.real, c.imag             \# (3.0, 4.0)

```

## 2\. Operators & Expressions

```py

\# Arithmetic: + - \* / // % \*\*
sum \= 5 + 3
quotient \= 10 / 3          \# 3.333... (float)
floor\_div \= 10 // 3        \# 3 (integer division)
remainder \= 10 % 3         \# 1
power \= 2 \*\* 10            \# 1024
\# Relational: == != < > <= >=
if a \== b: pass
\# Logical: and or not
if x \> 0 and y < 10: pass
if not flag: pass
\# Identity (vs equality)
a is b                     \# same object?
a is not b
\# Membership
if item in list: pass
if key not in dict: pass
\# Ternary (conditional expression)
max\_val \= a if a \> b else b
\# Walrus operator (Python 3.8+)
if (n := len(list)) \> 10:
    print(f"Long list: {n}")
\# Bitwise: & | ^ ~ << >>
flags \= 0x0F
flags |\= 0x01
\# Operator precedence (use parentheses for clarity)
result \= (a + b) \* c

```

## 3\. Control Structures

```py

\# if-elif-else
if condition:
    pass
elif other:
    pass
else:
    pass
\# match-case (Python 3.10+)
match value:
    case 1:
        print("One")
    case 2 | 3:
        print("Two or three")
    case str() as s:
        print(f"String: {s}")
    case \_:
        print("Default")
\# for loop
for i in range(10):          \# 0-9
    pass
for item in collection:      \# iterate over iterable
    pass
for i, item in enumerate(list):
    pass
\# while loop
while condition:
    pass
\# Loop control
break
continue
\# else clause (executes if loop completes without break)
for item in items:
    if found:
        break
else:
    print("Not found")
\# Comprehension
squares \= \[x\*\*2 for x in range(10)\]
evens \= \[x for x in range(20) if x % 2 \== 0\]
dict\_comp \= {x: x\*\*2 for x in range(5)}
set\_comp \= {x for x in range(10)}

```

## 4\. Functions / Methods

```py

\# Basic function
def add(a, b):
    return a + b
\# Type hints
def greet(name: str, age: int \= 0) \-\> str:
    return f"{name} is {age} years old"
\# Default parameters
def func(x, y\=10, z\=20):
    return x + y + z
\# Keyword arguments
func(1, z\=30, y\=5)
\# Variable arguments
def sum\_all(\*args):          \# tuple
    return sum(args)
def print\_kwargs(\*\*kwargs):  \# dict
    for k, v in kwargs.items():
        print(f"{k}: {v}")
\# Positional-only (Python 3.8+)
def func(a, b, /, c, \*, d):  \# /: positional-only, \*: keyword-only
    pass
\# Lambda (anonymous)
square \= lambda x: x \*\* 2
sorted(list, key\=lambda x: x\[1\])
\# Docstring
def function():
    """This is a docstring."""
    pass
\# Decorators
@decorator
def func():
    pass
\# Generator (yield)
def count\_up\_to(n):
    i \= 0
    while i < n:
        yield i
        i += 1

```

## 5\. Input / Output Handling

```py

\# Console output
print("Hello")
print(f"Value: {x}")
print("Value: {}".format(x))
print("Value:", x, sep\=" | ", end\="!\\n")
\# Console input
name \= input("Enter name: ")      \# returns str
age \= int(input("Enter age: "))   \# convert to int
\# File reading
with open('file.txt', 'r') as f:
    content \= f.read()            \# entire file
    line \= f.readline()           \# single line
    lines \= f.readlines()         \# list of lines
    for line in f:                \# iterate line by line
        pass
\# File writing
with open('file.txt', 'w') as f:  \# 'w' write, 'a' append
    f.write("Hello\\n")
    f.writelines(\["line1\\n", "line2\\n"\])
\# Binary files
with open('file.bin', 'rb') as f:
    data \= f.read()
\# JSON
import json
data \= json.loads('{"key": "value"}')
json\_str \= json.dumps(data, indent\=2)
with open('data.json', 'r') as f:
    data \= json.load(f)
\# CSV
import csv
with open('data.csv', 'r') as f:
    reader \= csv.reader(f)
    for row in reader:
        pass
\# Path handling (pathlib, Python 3.4+)
from pathlib import Path
path \= Path('dir/file.txt')
content \= path.read\_text()
path.write\_text("Hello")

```

## 6\. Strings & Text Processing

```py

\# String creation
s1 \= 'single quotes'
s2 \= "double quotes"
s3 \= '''multi-line
string'''
s4 \= """also multi-line"""
\# String methods
len(s)
s.upper()
s.lower()
s.strip()                      \# remove whitespace
s.lstrip(), s.rstrip()
s.replace('old', 'new')
s.split(',')                   \# returns list
s.join(\['a', 'b', 'c'\])        \# 'a,b,c'
s.startswith('prefix')
s.endswith('suffix')
s.find('sub')                  \# returns index or -1
s.index('sub')                 \# raises ValueError
s.count('char')
s.isdigit(), s.isalpha()
\# Substrings
s\[0\]                           \# first char
s\[\-1\]                          \# last char
s\[1:4\]                         \# slice (start inclusive, end exclusive)
s\[::2\]                         \# every other char
s\[::\-1\]                        \# reverse
\# Formatting
name, age \= "Alice", 30
f"Name: {name}, Age: {age}"    \# f-string (Python 3.6+)
"Name: {}, Age: {}".format(name, age)
"Name: {n}, Age: {a}".format(n\=name, a\=age)
"%s is %d years old" % (name, age)
\# Raw strings (ignore escapes)
path \= r'C:\\Users\\Name'
\# Regular expressions
import re
re.search(r'\\d+', 'abc123')    \# match digits
re.findall(r'\\d+', 'a1b2c3')   \# \['1', '2', '3'\]
re.sub(r'\\d+', 'X', 'a1b2c3')  \# 'aXbXcX'
\# StringIO (treat string as file)
from io import StringIO
buffer \= StringIO()
buffer.write("Hello")
buffer.getvalue()

```

## 7\. Arrays & Collections

```py

\# List (mutable, ordered)
list1 \= \[1, 2, 3\]
list2 \= list(range(10))
list1.append(4)
list1.insert(0, 0)
list1.extend(\[5, 6\])
list1.pop()                    \# remove last
list1.pop(0)                   \# remove by index
list1.remove(3)                \# remove by value
list1\[0\] \= 10
list1\[1:3\] \= \[20, 30\]          \# slice assignment
len(list1)
3 in list1
list1.sort()
sorted(list1)
list1.reverse()
\# List comprehension
squares \= \[x\*\*2 for x in range(10)\]
filtered \= \[x for x in range(20) if x % 2 \== 0\]
\# Tuple (immutable, ordered)
t \= (1, 2, 3)
t2 \= 1, 2, 3                   \# tuple packing
a, b, c \= t                    \# unpacking
single \= (1,)                  \# single-element tuple
\# Set (unique, unordered)
s \= {1, 2, 3}
s.add(4)
s.remove(2)
s.discard(5)                   \# no error if missing
{1, 2, 3} | {3, 4, 5}         \# union
{1, 2, 3} & {3, 4, 5}         \# intersection
{1, 2, 3} \- {3, 4, 5}         \# difference
\# Dictionary (key-value, unordered)
d \= {'a': 1, 'b': 2}
d \= dict(a\=1, b\=2)
d\['c'\] \= 3
value \= d.get('x', default)
value \= d\['a'\]                 \# raises KeyError if missing
d.pop('a')
del d\['b'\]
for k, v in d.items():
    pass
for k in d.keys():
    pass
for v in d.values():
    pass
{k: v for k, v in pairs}       \# dict comprehension
\# Collections module
from collections import defaultdict, Counter, deque, namedtuple
\# defaultdict
dd \= defaultdict(int)
dd\['key'\] += 1                 \# auto-initializes to 0
\# Counter
c \= Counter(\['a', 'b', 'a'\])
c.most\_common(1)               \# \[('a', 2)\]
\# deque (double-ended queue)
dq \= deque(\[1, 2, 3\])
dq.appendleft(0)
dq.popleft()
\# namedtuple
Point \= namedtuple('Point', \['x', 'y'\])
p \= Point(10, 20)
\# Array module (typed arrays)
import array
arr \= array.array('i', \[1, 2, 3\])  \# signed integers

```

## 8\. Object-Oriented Programming (OOP)

```py

\# Class definition
class Rectangle:
    \# Class variable (shared)
    shape\_type \= "Rectangle"
    
    \# Constructor
    def \_\_init\_\_(self, width, height):
        \# Instance variables
        self.width \= width
        self.height \= height
    
    \# Method
    def area(self):
        return self.width \* self.height
    
    \# Property (getter)
    @property
    def area\_prop(self):
        return self.width \* self.height
    
    \# Setter
    @area\_prop.setter
    def area\_prop(self, value):
        \# Can't set area directly, but show usage
        pass
    
    \# Class method
    @classmethod
    def from\_string(cls, data):
        w, h \= map(int, data.split(','))
        return cls(w, h)
    
    \# Static method
    @staticmethod
    def is\_valid\_dimension(value):
        return value \> 0
    
    \# Special methods (dunder)
    def \_\_str\_\_(self):
        return f"Rectangle({self.width}, {self.height})"
    
    def \_\_repr\_\_(self):
        return f"Rectangle({self.width}, {self.height})"
    
    def \_\_eq\_\_(self, other):
        return self.area() \== other.area()
    
    def \_\_lt\_\_(self, other):
        return self.area() < other.area()
\# Inheritance
class Square(Rectangle):
    def \_\_init\_\_(self, side):
        super().\_\_init\_\_(side, side)
    
    \# Override
    @property
    def side(self):
        return self.width
\# Multiple inheritance
class A: pass
class B: pass
class C(A, B): pass
\# Abstract base classes
from abc import ABC, abstractmethod
class Shape(ABC):
    @abstractmethod
    def area(self):
        pass
\# Data class (Python 3.7+)
from dataclasses import dataclass
@dataclass
class Point:
    x: float
    y: float
    z: float \= 0.0  \# default
\# Enum (Python 3.4+)
from enum import Enum
class Color(Enum):
    RED \= 1
    GREEN \= 2
    BLUE \= 3
\# Private convention (name mangling)
class MyClass:
    def \_\_init\_\_(self):
        self.public \= 1
        self.\_protected \= 2    \# convention: internal use
        self.\_\_private \= 3     \# name mangled to \_MyClass\_\_private

```

## 9\. Memory Management Concepts

```py

\# Python has automatic memory management (reference counting + GC)
\# Reference counting
import sys
x \= \[1, 2, 3\]
ref\_count \= sys.getrefcount(x)
\# Garbage collection (cyclic references)
import gc
gc.collect()                   \# force collection
\# Variable references (similar to pointers)
a \= \[1, 2, 3\]
b \= a                          \# b references same list
b.append(4)                    \# a also changes
a is b                         \# True
\# Shallow vs deep copy
import copy
list1 \= \[\[1, 2\], \[3, 4\]\]
list2 \= copy.copy(list1)       \# shallow copy (nested lists still shared)
list3 \= copy.deepcopy(list1)   \# deep copy (fully independent)
\# id() - memory address
id(x)
\# del - delete reference
del x                          \# removes reference, may trigger GC
\# Weak references
import weakref
obj \= MyClass()
weak \= weakref.ref(obj)        \# doesn't prevent GC
obj \= None                     \# object may be collected
\# Memory view (avoid copying)
import array
arr \= array.array('i', \[1, 2, 3\])
mem \= memoryview(arr)
\# sys.getsizeof() - object size
import sys
sys.getsizeof(\[1, 2, 3\])
\# Context managers (resource management)
with open('file.txt', 'r') as f:
    \# automatically closed
    pass
\# Custom context manager
class ManagedResource:
    def \_\_enter\_\_(self):
        return self
    
    def \_\_exit\_\_(self, exc\_type, exc\_val, exc\_tb):
        \# cleanup
        pass
\# \_\_slots\_\_ - reduce memory footprint
class SmallClass:
    \_\_slots\_\_ \= \['x', 'y'\]     \# no \_\_dict\_\_, saves memory
    def \_\_init\_\_(self, x, y):
        self.x \= x
        self.y \= y

```

## 10\. Exception & Error Handling

```py

\# try-except
try:
    risky\_operation()
except ValueError as e:
    print(f"Value error: {e}")
except (TypeError, ZeroDivisionError) as e:
    print(f"Multiple exception: {e}")
except Exception as e:
    print(f"Generic exception: {e}")
else:
    print("No exception occurred")
finally:
    print("Always executes")
\# Raise exception
raise ValueError("Invalid value")
\# Custom exception
class MyError(Exception):
    """Custom exception"""
    pass
class ValidationError(ValueError):
    def \_\_init\_\_(self, field, message):
        self.field \= field
        self.message \= message
        super().\_\_init\_\_(f"{field}: {message}")
\# Re-raise
try:
    something()
except Exception:
    \# log or clean up
    raise                     \# re-raise original exception
\# Exception chaining (Python 3+)
try:
    something()
except Exception as e:
    raise RuntimeError("Failed") from e
\# assert (for debugging)
assert x \> 0, "x must be positive"
\# warnings
import warnings
warnings.warn("Deprecated", DeprecationWarning)
\# try with contextlib
from contextlib import suppress
with suppress(FileNotFoundError):
    os.remove('file.txt')     \# ignore if file doesn't exist
\# Resource management
from contextlib import closing
with closing(open('file.txt')) as f:
    data \= f.read()

```

## 11\. Modules, Packages & Libraries

```py

\# Import module
import math
import math as m
from math import sqrt, pi
from math import \*             \# not recommended
\# Create module (file mymodule.py)
\# Then import:
import mymodule
\# Package structure
\# mypackage/
\#   \_\_init\_\_.py
\#   module1.py
\#   module2.py
\#   subpackage/
\#       \_\_init\_\_.py
\#       module3.py
\# Import from package
from mypackage import module1
from mypackage.subpackage import module3
\# \_\_name\_\_ == "\_\_main\_\_" guard
if \_\_name\_\_ \== "\_\_main\_\_":
    \# Code runs only when script executed directly
    main()
\# Virtual environments
\# python -m venv venv
\# source venv/bin/activate (Linux/Mac)
\# venv\\Scripts\\activate (Windows)
\# pip (package manager)
\# pip install package\_name
\# pip install -r requirements.txt
\# Common standard libraries
import os                    \# operating system interface
import sys                   \# system-specific parameters
import re                    \# regular expressions
import json                  \# JSON encoding/decoding
import datetime              \# date and time
import random                \# random numbers
import itertools             \# iteration tools
import functools             \# higher-order functions
import subprocess            \# spawn new processes
import threading             \# threading
import asyncio               \# asynchronous I/O
import logging               \# logging facility
import argparse              \# command-line parsing
import unittest              \# unit testing

```

## 12\. Advanced Programming Concepts

```py

\# Decorators
def timer(func):
    import time
    def wrapper(\*args, \*\*kwargs):
        start \= time.time()
        result \= func(\*args, \*\*kwargs)
        print(f"{func.\_\_name\_\_} took {time.time() \- start}s")
        return result
    return wrapper
@timer
def slow\_function():
    pass
\# Class decorator
def add\_property(cls):
    cls.new\_property \= property(lambda self: 42)
    return cls
\# Generators (lazy evaluation)
def fibonacci():
    a, b \= 0, 1
    while True:
        yield a
        a, b \= b, a + b
\# Generator expression
squares \= (x\*\*2 for x in range(10))
\# Iterators
class CountDown:
    def \_\_init\_\_(self, start):
        self.start \= start
    
    def \_\_iter\_\_(self):
        return self
    
    def \_\_next\_\_(self):
        if self.start <= 0:
            raise StopIteration
        self.start \-= 1
        return self.start + 1
\# Context managers (with statement)
class Timer:
    def \_\_enter\_\_(self):
        import time
        self.start \= time.time()
        return self
    
    def \_\_exit\_\_(self, \*args):
        print(f"Elapsed: {time.time() \- self.start}s")
with Timer():
    \# code here
    pass
\# Type hints (advanced)
from typing import List, Dict, Optional, Union, Tuple, Callable, Any
def process(items: List\[int\]) \-\> Dict\[str, int\]:
    return {"sum": sum(items)}
def find(value: Optional\[str\] \= None) \-\> Union\[int, None\]:
    pass
\# Alias
UserId \= int
def get\_user(id: UserId) \-\> str:
    pass
\# Protocol (structural subtyping, Python 3.8+)
from typing import Protocol
class Drawable(Protocol):
    def draw(self) \-\> None: ...
def render(item: Drawable) \-\> None:
    item.draw()
\# Metaclasses (advanced)
class Meta(type):
    def \_\_new\_\_(cls, name, bases, dct):
        dct\['created'\] \= True
        return super().\_\_new\_\_(cls, name, bases, dct)
class MyClass(metaclass\=Meta):
    pass
\# Coroutines (async/await, Python 3.5+)
async def async\_function():
    await asyncio.sleep(1)
    return "Done"
\# Context variables (Python 3.7+)
import contextvars
user\_id \= contextvars.ContextVar('user\_id')

```

## 13\. Concurrency & Parallelism

```py

\# threading (I/O-bound tasks)
import threading
def worker(name):
    print(f"Thread {name} started")
t \= threading.Thread(target\=worker, args\=("Thread-1",))
t.start()
t.join()
\# Thread synchronization
lock \= threading.Lock()
with lock:
    \# critical section
    pass
\# Event
event \= threading.Event()
event.wait()
event.set()
\# Queue for thread communication
from queue import Queue
q \= Queue()
q.put(item)
item \= q.get()
\# multiprocessing (CPU-bound tasks)
from multiprocessing import Process, Pool, Queue as MPQueue
def worker(x):
    return x \* x
with Pool(4) as pool:
    results \= pool.map(worker, range(10))
\# Process synchronization
from multiprocessing import Lock
\# asyncio (concurrent I/O)
import asyncio
async def fetch\_data():
    await asyncio.sleep(1)
    return "data"
async def main():
    \# Run concurrently
    results \= await asyncio.gather(
        fetch\_data(),
        fetch\_data(),
        fetch\_data()
    )
    print(results)
asyncio.run(main())
\# asyncio tasks
async def main():
    task \= asyncio.create\_task(fetch\_data())
    result \= await task
\# concurrent.futures (thread/process pool)
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor
with ThreadPoolExecutor(max\_workers\=4) as executor:
    future \= executor.submit(worker, 10)
    result \= future.result()
    
    \# Map
    results \= executor.map(worker, range(10))
\# Global Interpreter Lock (GIL)
\# - threading limited for CPU-bound tasks
\# - use multiprocessing for CPU-bound
\# - asyncio for I/O-bound
\# Simple parallel map with multiprocessing
from multiprocessing import Pool
def square(x):
    return x \*\* 2
with Pool() as pool:
    results \= pool.map(square, range(100))
\# Queue between processes
from multiprocessing import Process, Queue
def producer(q):
    q.put("data")
def consumer(q):
    data \= q.get()
if \_\_name\_\_ \== "\_\_main\_\_":
    q \= Queue()
    p1 \= Process(target\=producer, args\=(q,))
    p2 \= Process(target\=consumer, args\=(q,))
    p1.start()
    p2.start()
    p1.join()
    p2.join()

```

## 14\. Debugging, Testing & Optimization

```py

\# pdb (Python debugger)
import pdb
pdb.set\_trace()                \# breakpoint
\# Commands: n (next), s (step), c (continue), l (list), p (print)
\# breakpoint() (Python 3.7+)
breakpoint()                   \# same as pdb.set\_trace()
\# Logging
import logging
logging.basicConfig(level\=logging.DEBUG)
logging.debug("Debug message")
logging.info("Info message")
logging.warning("Warning")
logging.error("Error")
logging.exception("Exception")  \# includes traceback
\# unittest
import unittest
class TestMath(unittest.TestCase):
    def test\_add(self):
        self.assertEqual(2 + 2, 4)
        self.assertTrue(2 + 2 \== 4)
        self.assertIn(3, \[1, 2, 3\])
    
    def test\_raises(self):
        with self.assertRaises(ValueError):
            int("not a number")
    
    def setUp(self):
        \# runs before each test
        pass
    
    def tearDown(self):
        \# runs after each test
        pass
if \_\_name\_\_ \== "\_\_main\_\_":
    unittest.main()
\# pytest (third-party, simpler)
\# def test\_add():
\#     assert 2 + 2 == 4
\# doctest (test from docstrings)
def add(a, b):
    """
    >>> add(2, 3)
    5
    """
    return a + b
import doctest
doctest.testmod()
\# Profiling
import cProfile
cProfile.run('function()')
\# Line profiler (pip install line\_profiler)
\# @profile
\# def slow\_function():
\#     pass
\# Timeit
import timeit
timeit.timeit('"-".join(str(n) for n in range(100))', number\=10000)
\# Memory profiling
import tracemalloc
tracemalloc.start()
\# ... code ...
current, peak \= tracemalloc.get\_traced\_memory()
tracemalloc.stop()
\# Optimization tips
\# - Use list comprehensions over loops
\# - Use built-in functions (map, filter, sum)
\# - Avoid attribute lookup in loops (bind to local)
\# - Use generators for large data
\# - Use functools.lru\_cache for memoization
from functools import lru\_cache
@lru\_cache(maxsize\=128)
def expensive\_function(n):
    return n \*\* n
\# sys.settrace for custom tracing
import sys
def trace(frame, event, arg):
    return trace
\# sys.setprofile for profiling

```

**Quick Execution:**

bash



```

python script.py                \# run script
python \-m module                \# run module
python \-c "print('hello')"      \# run command
python \-i script.py             \# interactive after script
\# Virtual environment
python \-m venv venv
source venv/bin/activate        \# Linux/Mac
venv\\Scripts\\activate           \# Windows
pip install \-r requirements.txt
\# Debugging
python \-m pdb script.py
python \-m trace \--trace script.py

```

**Key Python Version Features:**

*   **3.6**: f-strings, variable annotations
    
*   **3.7**: dataclasses, breakpoint(), contextvars
    
*   **3.8**: walrus operator (`:=`), positional-only params
    
*   **3.9**: dict union (`|`), type hints improvements
    
*   **3.10**: match-case, parenthesized context managers
    
*   **3.11**: exception groups, faster interpreter
    
*   **3.12**: improved error messages, f-string enhancements
    

This covers the core Python syntax. Let me know if you need deeper coverage on any topic!

DeepThink

Search

AI-generated, for reference only