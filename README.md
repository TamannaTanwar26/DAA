# DAA
Design and Analysis of Algorithms Program
# Design and Analysis of Algorithms (DAA)

## 📚 Index of Programs

| S.No. | Program Name |
|---|---|
| 1 | [Graphs Using Matplotlib](#program-1-graphs-using-matplotlib) |
| 2 | [Time Execution](#program-2-time-execution) |
| 3 | [Memory Used](#program-3-memory-used) |
| 4 | [Time Complexity](#program-4-time-complexity) |
| 5 | [Linear Search](#program-5-linear-search) |
| 6 | [Largest Element](#program-6-largest-element) |
| 7 | [Smallest Element](#program-7-smallest-element) |
| 8 | [Bubble Sort – Ascending Order](#program-8-bubble-sort--ascending-order) |
| 9 | [Bubble Sort – Descending Order](#program-9-bubble-sort--descending-order) |
| 10 | [Insert Element at the End](#program-10-insert-element-at-the-end) |
| 11 | [Insert Element at a Specified Position](#program-11-insert-element-at-a-specified-position) |
| 12 | [Delete Element from a Specified Position](#program-12-delete-element-from-a-specified-position) |
| 13 | [Delete Element by Value](#program-13-delete-element-by-value) |
| 14 | [Factorial Using Recursion](#program-14-factorial-using-recursion) |
| 15 | [Sum of Numbers Using Recursion](#program-15-sum-of-numbers-using-recursion) |
| 16 | [Fibonacci Series Using Recursion](#program-16-fibonacci-series-using-recursion) |
| 17 | [Graph Representation Using Classes and Objects](#program-17-graph-representation-using-classes-and-objects) |
| 18 | [Represent the Given Directed Graph](#program-18-represent-the-given-directed-graph) |
| 19 | [Represent the Given Directed Graph](#program-19-represent-the-given-directed-graph) |
| 20 | [Graph Creation Using User Input](#program-20-graph-creation-using-user-input) |
| 21 | [Depth First Search (DFS)](#program-21-graph-creation-using-user-input) |
| 22 | [Directed Graph](#program-22-graph-creation-using-user-input) |
| 23 | [Weighted Graph](#program-23weighted-graph) |
| 24 | [Undirected Graph](#program-24undirected-graph) |
| 25 | [Weighted Directed Graph](#program-25weighted-directed-graph) |
| 26 | [Weighted Undirected Graph](#program-26weighted-undirected-graph) |
| 27 | [Dijkstra Algorithm](#program-27-dijkstra-algorithm) |
| 28 | [Bellman-Ford Algorithm](#program-28-bellman-ford-algorithm) |
| 29 | [Execution Time](#program-29-execution-time) |
| 30 | [Memory Used](#program-30-memory-used) |
| 31 | [Prim's Algorithm](#program-31-prims-algorithm) |
| 32 | [Kruskal's Algorithm](#program-32-kruskals-algorithm) |
| 33 | [Binary Search Tree (BST)](#program-33-binary-search-tree-bst) |
| 34 | [Floyd-Warshall Algorithm](#program-34-floyd-warshall-algorithm) |

## Program 1: Graphs using Matplotlib
# Aim: To plot single-line and multiple-line graphs using Matplotlib.
```
import matplotlib.pyplot as plt

x = [1, 2, 3, 4, 5]
y1 = [2, 4, 6, 8, 10]
y2 = [1, 3, 5, 7, 9]

plt.plot(x, y1, marker='o', label='Line 1')

plt.plot(x, y2, marker='s', label='Line 2')

plt.xlabel("X-axis")
plt.ylabel("Y-axis")
plt.title("Single and Multiple Line Graph")

plt.legend()

plt.grid(True)

plt.show()
```
<img width="1863" height="919" alt="Screenshot 2026-09-29 173826" src="https://github.com/user-attachments/assets/6e240f80-f685-4e60-8189-82cb91c05137" />


## Program 2: Time Execution
# Aim: To calculate and display the execution time of a program
# using the time and timeit modules.
```
import time
import timeit

# Using time module
start_time = time.time()

total = 0
for i in range(1, 1000001):
    total += i

end_time = time.time()

execution_time = end_time - start_time

print("Sum:", total)
print("Execution time using time module:", execution_time, "seconds")


# Using timeit module
def calculate_sum():
    total = 0
    for i in range(1, 1000001):
        total += i
    return total

time_taken = timeit.timeit(calculate_sum, number=1)

print("Execution time using timeit module:", time_taken, "seconds")
```
<img width="1107" height="940" alt="Screenshot 2026-09-29 175624" src="https://github.com/user-attachments/assets/c3477f54-1e02-4ed7-a21a-c0eacbadba51" />

## Program 3: Memory Used
# Aim: To measure and display the memory used during program execution
# using sys and tracemalloc modules.
```
import sys
import tracemalloc

# Using sys module
numbers = [1, 2, 3, 4, 5]

memory_size = sys.getsizeof(numbers)

print("Memory used by the list using sys module:", memory_size, "bytes")


# Using tracemalloc module
tracemalloc.start()

data = [i for i in range(10000)]

current, peak = tracemalloc.get_traced_memory()

print("Current memory usage:", current, "bytes")
print("Peak memory usage:", peak, "bytes")

tracemalloc.stop()
```

<img width="1912" height="940" alt="image" src="https://github.com/user-attachments/assets/b9070993-be58-4c78-9acc-16fa55a97df2" />

## Program 4: Time Complexity
# Aim: To plot and compare different time complexities using Matplotlib.
```
import matplotlib.pyplot as plt
import math

n = list(range(1, 11))

# Different time complexities
o1 = [1 for x in n]
ologn = [math.log2(x) for x in n]
on = n
onlogn = [x * math.log2(x) for x in n]
on2 = [x ** 2 for x in n]
on3 = [x ** 3 for x in n]
o2n = [2 ** x for x in n]
on_factorial = [math.factorial(x) for x in n]

# Plot all complexities
plt.plot(n, o1, label="O(1)")
plt.plot(n, ologn, label="O(log n)")
plt.plot(n, on, label="O(n)")
plt.plot(n, onlogn, label="O(n log n)")
plt.plot(n, on2, label="O(n²)")
plt.plot(n, on3, label="O(n³)")
plt.plot(n, o2n, label="O(2ⁿ)")
plt.plot(n, on_factorial, label="O(n!)")

# Labels and title
plt.xlabel("Input Size (n)")
plt.ylabel("Operations")
plt.title("Comparison of Time Complexities")

# Legend and grid
plt.legend()
plt.grid(True)

# Display graph
plt.show()
```
<img width="1886" height="994" alt="image" src="https://github.com/user-attachments/assets/ce40c099-6e29-4e9d-a1a1-37432aa2f5ed" />

## Program 5: Linear Search
# Aim: To search for a given element in an array using Linear Search.
```
# Input array
arr = [10, 20, 30, 40, 50]

# Element to search
key = int(input("Enter the element to search: "))

# Linear Search
found = False

for i in range(len(arr)):
    if arr[i] == key:
        print("Element found at index:", i)
        found = True
        break

if not found:
    print("Element not found in the array.")
```
<img width="1854" height="896" alt="image" src="https://github.com/user-attachments/assets/11a75c48-c5b0-4344-a88c-e94fb9d1b393" />

## Program 6: Largest Element
# Aim: To find the largest element in an array.
```
arr = [10, 25, 7, 45, 18, 32]

largest = arr[0]

for i in range(1, len(arr)):
    if arr[i] > largest:
        largest = arr[i]

print("Array:", arr)
print("Largest element:", largest)
```
<img width="1311" height="915" alt="image" src="https://github.com/user-attachments/assets/0f1121e8-e6e6-4d9a-9b05-30b2560c828d" />

## Program 7: Smallest Element
# Aim: To find the smallest element in an array.
```
arr = [10, 25, 7, 45, 18, 32]

smallest = arr[0]

for i in range(1, len(arr)):
    if arr[i] < smallest:
        smallest = arr[i]

print("Array:", arr)
print("Smallest element:", smallest)
```
<img width="1333" height="909" alt="image" src="https://github.com/user-attachments/assets/71b3c3b0-52d0-4f99-ad5f-bc571f444f4d" />

## Program 8: Bubble Sort – Ascending Order
# Aim: To sort an array in ascending order using Bubble Sort.
```
arr = [64, 34, 25, 12, 22, 11, 90]

n = len(arr)

for i in range(n - 1):
    for j in range(n - i - 1):
        if arr[j] > arr[j + 1]:
            arr[j], arr[j + 1] = arr[j + 1], arr[j]

print("Sorted array in ascending order:", arr)
```
<img width="1296" height="914" alt="image" src="https://github.com/user-attachments/assets/588ef727-f1b0-4c45-93b6-1c03526fbb1a" />

## Program 9: Bubble Sort – Descending Order
# Aim: To sort an array in descending order using Bubble Sort.
```
arr = [64, 34, 25, 12, 22, 11, 90]

n = len(arr)

for i in range(n - 1):
    for j in range(n - i - 1):
        if arr[j] < arr[j + 1]:
            arr[j], arr[j + 1] = arr[j + 1], arr[j]

print("Sorted array in descending order:", arr)
```
<img width="1549" height="900" alt="image" src="https://github.com/user-attachments/assets/a8756b6a-04a6-48e5-a94d-d095e4b644e9" />

## Program 10: Insert Element at the End
# Aim: To insert a new element at the end of an array.
```
arr = [10, 20, 30, 40, 50]

print("Original array:", arr)

element = int(input("Enter the element to insert: "))

arr.append(element)

print("Array after insertion:", arr)
```
<img width="1747" height="963" alt="image" src="https://github.com/user-attachments/assets/160c7d35-53b9-42d5-b39f-16697eafc162" />

## Program 11: Insert Element at a Specified Position
# Aim: To insert a new element at a specified position in an array.
```
arr = [10, 20, 30, 40, 50]

print("Original array:", arr)

element = int(input("Enter the element to insert: "))
position = int(input("Enter the position: "))

if 0 <= position <= len(arr):
    arr.insert(position, element)
    print("Array after insertion:", arr)
else:
    print("Invalid position.")
```
<img width="1781" height="947" alt="image" src="https://github.com/user-attachments/assets/2a1bfdb7-1e78-4474-8998-5b1b3aabda4b" />

## Program 12: Delete Element from a Specified Position
# Aim: To delete an element from a specified position in an array.
```
arr = [10, 20, 30, 40, 50]

print("Original array:", arr)

position = int(input("Enter the position to delete: "))

if 0 <= position < len(arr):
    deleted = arr.pop(position)
    print("Deleted element:", deleted)
    print("Array after deletion:", arr)
else:
    print("Invalid position.")
```
<img width="1851" height="940" alt="image" src="https://github.com/user-attachments/assets/c8481f97-3d0f-434d-a4fd-fbfb3acec57e" />

## Program 13: Delete Element by Value
# Aim: To delete a given value from an array by first searching for it.
```
arr = [10, 20, 30, 40, 50]

print("Original array:", arr)

value = int(input("Enter the value to delete: "))

if value in arr:
    arr.remove(value)
    print("Element deleted:", value)
    print("Array after deletion:", arr)
else:
    print("Element not found in the array.")
```
<img width="1401" height="918" alt="image" src="https://github.com/user-attachments/assets/943e3870-490a-449e-aa6a-2a767c244ad5" />

## Program 14: Factorial using Recursion
# Aim: To find the factorial of a given number using recursion.
```
def factorial(n):
    if n == 0 or n == 1:
        return 1
    else:
        return n * factorial(n - 1)


num = int(input("Enter a number: "))

if num < 0:
    print("Factorial is not defined for negative numbers.")
else:
    result = factorial(num)
    print("Factorial of", num, "is:", result)
```
<img width="1846" height="897" alt="image" src="https://github.com/user-attachments/assets/ca25bffc-cf5f-48d7-801b-4a598bf649aa" />

## Program 15: Sum of Numbers using Recursion
# Aim: To find the sum of natural numbers up to a given number using recursion.
```
def sum_natural(n):
    if n == 0:
        return 0
    else:
        return n + sum_natural(n - 1)


num = int(input("Enter a number: "))

if num < 0:
    print("Please enter a positive number.")
else:
    result = sum_natural(num)
    print("Sum of natural numbers up to", num, "is:", result)
```
<img width="1843" height="971" alt="image" src="https://github.com/user-attachments/assets/ce2fd41a-af93-407e-a17d-622eeea44955" />

## Program 16: Fibonacci Series using Recursion
# Aim: To generate the Fibonacci series using recursion.
```
def fibonacci(n):
    if n <= 1:
        return n
    else:
        return fibonacci(n - 1) + fibonacci(n - 2)


terms = int(input("Enter the number of terms: "))

if terms <= 0:
    print("Please enter a positive number.")
else:
    print("Fibonacci Series:")

    for i in range(terms):
        print(fibonacci(i), end=" ")
```
<img width="1885" height="963" alt="image" src="https://github.com/user-attachments/assets/50eea036-6f65-4cab-b875-45fb83d8aceb" />

## Program 17: Graph Representation using Classes and Objects
# Aim: To represent a graph using Node and Graph classes
# and display it using an adjacency list.
```
class Node:
    def __init__(self, data):
        self.data = data


class Graph:
    def __init__(self):
        self.adjacency_list = {}

    def add_vertex(self, vertex):
        if vertex not in self.adjacency_list:
            self.adjacency_list[vertex] = []

    def add_edge(self, vertex1, vertex2):
        self.add_vertex(vertex1)
        self.add_vertex(vertex2)

        self.adjacency_list[vertex1].append(vertex2)
        self.adjacency_list[vertex2].append(vertex1)

    def display(self):
        print("Adjacency List:")
        for vertex in self.adjacency_list:
            print(vertex, "->", self.adjacency_list[vertex])


# Create graph
graph = Graph()

# Add vertices
vertices = ["A", "B", "C", "D", "E"]

for vertex in vertices:
    node = Node(vertex)
    graph.add_vertex(node.data)

# Add edges
graph.add_edge("A", "B")
graph.add_edge("A", "C")
graph.add_edge("B", "D")
graph.add_edge("C", "D")
graph.add_edge("D", "E")

# Display graph
graph.display()
```
<img width="1858" height="976" alt="image" src="https://github.com/user-attachments/assets/0cb4e458-bcb6-411f-b43d-650e1608cb6d" />

## Program 18: Represent the Given Directed Graph
# Aim: To represent a directed graph using classes and objects
# and display it using an adjacency list.
```
class Node:
    def __init__(self, data):
        self.data = data


class Graph:
    def __init__(self):
        self.adjacency_list = {}

    def add_vertex(self, vertex):
        if vertex not in self.adjacency_list:
            self.adjacency_list[vertex] = []

    def add_edge(self, source, destination):
        self.add_vertex(source)
        self.add_vertex(destination)

        # Directed edge
        self.adjacency_list[source].append(destination)

    def display(self):
        print("Adjacency List:")
        for vertex in self.adjacency_list:
            print(vertex, "->", self.adjacency_list[vertex])


graph = Graph()

# Add vertices here according to the given graph
vertices = ["A", "B", "C", "D", "E"]

for vertex in vertices:
    node = Node(vertex)
    graph.add_vertex(node.data)

# Add directed edges according to the given graph
# Example:
# graph.add_edge("A", "B")
# graph.add_edge("A", "C")

graph.display()
```
<img width="1428" height="997" alt="image" src="https://github.com/user-attachments/assets/89452a74-5a3a-4a9c-92b0-3fa5d6e5b690" />

## Program 19: Represent the Given Directed Graph
# Aim: To represent a directed graph using classes and objects
# and display it using an adjacency list.
```
class Node:
    def __init__(self, data):
        self.data = data


class Graph:
    def __init__(self):
        self.adjacency_list = {}

    def add_vertex(self, vertex):
        if vertex not in self.adjacency_list:
            self.adjacency_list[vertex] = []

    def add_edge(self, source, destination):
        self.add_vertex(source)
        self.add_vertex(destination)

        # Directed edge
        self.adjacency_list[source].append(destination)

    def display(self):
        print("Adjacency List:")
        for vertex in self.adjacency_list:
            print(vertex, "->", self.adjacency_list[vertex])


# Create graph
graph = Graph()

# Create nodes
vertices = ["A", "B", "C", "D", "E"]

for vertex in vertices:
    node = Node(vertex)
    graph.add_vertex(node.data)

# Add directed edges
graph.add_edge("A", "B")
graph.add_edge("A", "C")
graph.add_edge("B", "D")
graph.add_edge("C", "D")
graph.add_edge("D", "E")

# Display graph
graph.display()
```
<img width="1728" height="963" alt="image" src="https://github.com/user-attachments/assets/23c3aab7-3eba-4eba-a877-80eb1be4aa33" />

## Program 20: Graph Creation Using User Input
# Aim: To create a graph by taking vertices and edges from the user
# and display it using an adjacency list.
```
class Graph:
    def __init__(self, vertices):
        self.adjacency_list = {}

        for vertex in vertices:
            self.adjacency_list[vertex] = []

    def add_edge(self, vertex1, vertex2):
        self.adjacency_list[vertex1].append(vertex2)
        self.adjacency_list[vertex2].append(vertex1)

    def display(self):
        print("\nAdjacency List:")
        for vertex in self.adjacency_list:
            print(vertex, "->", self.adjacency_list[vertex])


# Take number of vertices
n = int(input("Enter number of vertices: "))

vertices = []

print("Enter the vertices:")

for i in range(n):
    vertex = input(f"Vertex {i + 1}: ")
    vertices.append(vertex)

# Create graph
graph = Graph(vertices)

# Take number of edges
e = int(input("Enter number of edges: "))

print("Enter the edges:")

for i in range(e):
    print(f"Edge {i + 1}:")
    vertex1 = input("Enter first vertex: ")
    vertex2 = input("Enter second vertex: ")

    if vertex1 in graph.adjacency_list and vertex2 in graph.adjacency_list:
        graph.add_edge(vertex1, vertex2)
    else:
        print("Invalid vertex!")

# Display graph
graph.display()
```
<img width="1658" height="920" alt="image" src="https://github.com/user-attachments/assets/9dd8b834-f957-4518-b1b6-a8584531ddd7" />

## Program 21: Graph Creation Using User Input
# Aim: DEPTH FIRST SEARCH (DFS)
```
class Node:
    def __init__(self, data):
        self.data = data
        self.neighbors = []


class Graph:
    def __init__(self):
        self.nodes = []

    def add_node(self, data):
        node = Node(data)
        self.nodes.append(node)
        return node

    def add_edge(self, node1, node2):
        node1.neighbors.append(node2)
        node2.neighbors.append(node1)

    def print_graph(self):
        for node in self.nodes:
            print(node.data, "->", end=" ")
            for neighbor in node.neighbors:
                print(neighbor.data, end=" ")
            print()

    def DFS(self, start, visited=None):
        if visited is None:
            visited = set()

        visited.add(start)
        print(start.data, end=" ")

        for neighbor in start.neighbors:
            if neighbor not in visited:
                self.DFS(neighbor, visited)


# Create graph
graph = Graph()
A = graph.add_node("A")
B = graph.add_node("B")
C = graph.add_node("C")
D = graph.add_node("D")
E = graph.add_node("E")

# Add edges
graph.add_edge(A, B)
graph.add_edge(A, C)
graph.add_edge(B, D)
graph.add_edge(C, D)
graph.add_edge(D, E)

print("Graph:")
graph.print_graph()

print("DFS Traversal:")
graph.DFS(A)
print()
```
<img width="822" height="468" alt="image" src="https://github.com/user-attachments/assets/99f060f6-2138-4bf8-b6ce-19475faa0d1e" />

## Program 22: Graph Creation Using User Input
# Aim:  DIRECTED GRAPH
```
class Node:
    def __init__(self, data):
        self.data = data
        self.neighbors = []


class Graph:
    def __init__(self):
        self.nodes = []

    def add_node(self, data):
        node = Node(data)
        self.nodes.append(node)
        return node

    def add_edge(self, node1, node2):
        # Only one direction: node1 -> node2
        node1.neighbors.append(node2)

    def print_graph(self):
        for node in self.nodes:
            print(node.data, "->", end=" ")
            for neighbor in node.neighbors:
                print(neighbor.data, end=" ")
            print()


graph = Graph()
A = graph.add_node("A")
B = graph.add_node("B")
C = graph.add_node("C")
D = graph.add_node("D")

graph.add_edge(A, B)
graph.add_edge(A, C)
graph.add_edge(B, D)
graph.add_edge(C, D)

graph.print_graph()
```
<img width="653" height="508" alt="image" src="https://github.com/user-attachments/assets/98b2cc5f-9389-4864-95ef-5957e7724ee3" />

## Program 23:WEIGHTED GRAPH
```
class Node:
    def __init__(self, data):
        self.data = data
        self.neighbors = []


class Graph:
    def __init__(self):
        self.nodes = []

    def add_node(self, data):
        node = Node(data)
        self.nodes.append(node)
        return node

    def add_edge(self, node1, node2, weight):
        node1.neighbors.append((node2, weight))
        node2.neighbors.append((node1, weight))

    def print_graph(self):
        for node in self.nodes:
            print(node.data, "->", end=" ")
            for neighbor, weight in node.neighbors:
                print(f"{neighbor.data}({weight})", end=" ")
            print()


graph = Graph()
A = graph.add_node("A")
B = graph.add_node("B")
C = graph.add_node("C")
D = graph.add_node("D")
E = graph.add_node("E")

graph.add_edge(A, B, 2)
graph.add_edge(A, C, 3)
graph.add_edge(B, D, 5)
graph.add_edge(C, D, 7)
graph.add_edge(D, E, 9)

graph.print_graph()
```
<img width="709" height="440" alt="image" src="https://github.com/user-attachments/assets/3c06a078-3f3f-4c5b-9f93-46474060558e" />

## Program 24:UNDIRECTED GRAPH
```
class Node:
    def __init__(self, data):
        self.data = data
        self.neighbors = []


class Graph:
    def __init__(self):
        self.nodes = []

    def add_node(self, data):
        node = Node(data)
        self.nodes.append(node)
        return node

    def add_edge(self, node1, node2):
        node1.neighbors.append(node2)
        node2.neighbors.append(node1)

    def print_graph(self):
        for node in self.nodes:
            print(node.data, "->", end=" ")
            for neighbor in node.neighbors:
                print(neighbor.data, end=" ")
            print()


graph = Graph()
A = graph.add_node("A")
B = graph.add_node("B")
C = graph.add_node("C")
D = graph.add_node("D")

graph.add_edge(A, B)
graph.add_edge(A, C)
graph.add_edge(B, D)

graph.print_graph()
```
<img width="551" height="412" alt="image" src="https://github.com/user-attachments/assets/88b9309b-61cf-4475-9be6-80a4e7fc018c" />

## Program 25:WEIGHTED DIRECTED GRAPH
```
class Node:
    def __init__(self, data):
        self.data = data
        self.neighbors = []


class Graph:
    def __init__(self):
        self.nodes = []

    def add_node(self, data):
        node = Node(data)
        self.nodes.append(node)
        return node

    def add_edge(self, node1, node2, weight):
        # Directed weighted edge: node1 -> node2
        node1.neighbors.append((node2, weight))

    def print_graph(self):
        for node in self.nodes:
            print(node.data, "->", end=" ")
            for neighbor, weight in node.neighbors:
                print(f"({neighbor.data}, weight={weight})", end=" ")
            print()


graph = Graph()
A = graph.add_node("A")
B = graph.add_node("B")
C = graph.add_node("C")
D = graph.add_node("D")

graph.add_edge(A, B, 5)
graph.add_edge(A, C, 3)
graph.add_edge(B, D, 7)
graph.add_edge(C, D, 2)

graph.print_graph()
```
<img width="704" height="359" alt="image" src="https://github.com/user-attachments/assets/a4c2dad6-f4dc-44c3-a56e-d98cf70f3c74" />


## Program 26:WEIGHTED UNDIRECTED GRAPH
```
class Node:
    def __init__(self, data):
        self.data = data
        self.neighbors = []


class Graph:
    def __init__(self):
        self.nodes = []

    def add_node(self, data):
        node = Node(data)
        self.nodes.append(node)
        return node

    def add_edge(self, node1, node2, weight):
        node1.neighbors.append((node2, weight))
        node2.neighbors.append((node1, weight))

    def print_graph(self):
        for node in self.nodes:
            print(node.data, "->", end=" ")
            for neighbor, weight in node.neighbors:
                print(f"({neighbor.data}, weight={weight})", end=" ")
            print()


graph = Graph()
A = graph.add_node("A")
B = graph.add_node("B")
C = graph.add_node("C")
D = graph.add_node("D")

graph.add_edge(A, B, 5)
graph.add_edge(A, C, 3)
graph.add_edge(B, D, 7)
graph.add_edge(C, D, 2)

graph.print_graph()
```
<img width="677" height="280" alt="image" src="https://github.com/user-attachments/assets/276d370b-ded9-4601-9acf-6d6865d07a91" />

## Program 27:DIJKSTRA ALGORITHM
```
class Node:
    def __init__(self, data):
        self.data = data
        self.neighbors = []


class Graph:
    def __init__(self):
        self.nodes = []

    def add_node(self, data):
        node = Node(data)
        self.nodes.append(node)
        return node

    def add_edge(self, node1, node2, weight):
        node1.neighbors.append((node2, weight))
        node2.neighbors.append((node1, weight))

    def print_graph(self):
        for node in self.nodes:
            print(node.data, "->", end=" ")
            for neighbor, weight in node.neighbors:
                print(f"{neighbor.data}({weight})", end=" ")
            print()

    def dijkstra(self, source):
        distance = {}

        # Initialize distances
        for node in self.nodes:
            distance[node] = float("inf")

        distance[source] = 0
        visited = set()

        # Repeat until all nodes are visited
        while len(visited) < len(self.nodes):
            current = None
            min_distance = float("inf")

            # Find minimum-distance unvisited node
            for node in self.nodes:
                if node not in visited and distance[node] < min_distance:
                    min_distance = distance[node]
                    current = node

            if current is None:
                break

            visited.add(current)

            # Relax edges
            for neighbor, weight in current.neighbors:
                new_distance = distance[current] + weight
                if new_distance < distance[neighbor]:
                    distance[neighbor] = new_distance

        return distance


# Create graph
g = Graph()
A = g.add_node("A")
B = g.add_node("B")
C = g.add_node("C")
D = g.add_node("D")

# Add weighted edges
g.add_edge(A, B, 4)
g.add_edge(A, C, 2)
g.add_edge(C, B, 1)
g.add_edge(B, D, 3)
g.add_edge(C, D, 5)

# Find shortest distances from A
distance = g.dijkstra(A)

for node, dist in distance.items():
    print(node.data, "=", dist)
```
<img width="530" height="281" alt="image" src="https://github.com/user-attachments/assets/41ece5d2-c52c-4595-a4ea-cadd89bec8c1" />


## Program 28: BELLMAN-FORD ALGORITHM
```
class Node:
    def __init__(self, data):
        self.data = data
        self.neighbors = []


class Graph:
    def __init__(self):
        self.nodes = []

    def add_node(self, data):
        node = Node(data)
        self.nodes.append(node)
        return node

    def add_edge(self, node1, node2, weight):
        node1.neighbors.append((node2, weight))
        # The PDF's version uses directed edges here.

    def print_graph(self):
        for node in self.nodes:
            print(node.data, "->", end=" ")
            for neighbor, weight in node.neighbors:
                print(f"{neighbor.data}({weight})", end=" ")
            print()

    def bellman_ford(self, source):
        # Initialize distances
        distance = {}
        for node in self.nodes:
            distance[node] = float("inf")
        distance[source] = 0

        # Relax all edges V-1 times
        for i in range(len(self.nodes) - 1):
            for node in self.nodes:
                for neighbor, weight in node.neighbors:
                    if distance[node] != float("inf"):
                        new_distance = distance[node] + weight
                        if new_distance < distance[neighbor]:
                            distance[neighbor] = new_distance

        # Check for negative weight cycle
        for node in self.nodes:
            for neighbor, weight in node.neighbors:
                if distance[node] != float("inf"):
                    if distance[node] + weight < distance[neighbor]:
                        print("Negative weight cycle detected!")
                        return None

        return distance


# Create graph
g = Graph()
A = g.add_node("A")
B = g.add_node("B")
C = g.add_node("C")
D = g.add_node("D")

# Add directed edges
g.add_edge(A, B, 4)
g.add_edge(A, C, 2)
g.add_edge(B, C, -3)
g.add_edge(C, D, 5)
g.add_edge(B, D, 4)

g.print_graph()

distance = g.bellman_ford(A)
print("\nShortest distances from A:")

if distance is not None:
    for node, dist in distance.items():
        print(node.data, "=", dist)
```
<img width="746" height="371" alt="image" src="https://github.com/user-attachments/assets/6a35e8e6-e5f8-4197-86c6-4f98f1b2c531" />

PROGRAM 29: EXECUTION TIME
```
# Finding Execution Time
import time

start = time.time()

# Program
for i in range(1000000):
    pass

end = time.time()

print("Execution Time:", end - start, "seconds")

```
<img width="395" height="356" alt="image" src="https://github.com/user-attachments/assets/cdad2224-c82d-4d45-97cc-256c7692cabe" />

PROGRAM 30: MEMORY USED
```
# Finding Memory Usage
import tracemalloc

tracemalloc.start()

# Program
a = [i for i in range(100000)]

current, peak = tracemalloc.get_traced_memory()

print("Current Memory:", current, "bytes")
print("Peak Memory:", peak, "bytes")

tracemalloc.stop()
```
<img width="447" height="278" alt="image" src="https://github.com/user-attachments/assets/ba7f3a07-0437-463c-9982-9cb6bbf66f6d" />

## Program 31: PRIM'S ALGORITHM
```
class Node:
    def __init__(self, data):
        self.data = data
        self.neighbors = []


class Graph:
    def __init__(self):
        self.nodes = []

    def add_node(self, data):
        node = Node(data)
        self.nodes.append(node)
        return node

    def add_edge(self, node1, node2, weight):
        node1.neighbors.append((node2, weight))
        node2.neighbors.append((node1, weight))

    def print_graph(self):
        for node in self.nodes:
            print(node.data, "->", end=" ")
            for neighbor, weight in node.neighbors:
                print(f"{neighbor.data}({weight})", end=" ")
            print()

    # Prim's Algorithm
    def prim(self, source):
        visited = set()
        visited.add(source)

        mst = []
        total_cost = 0

        while len(visited) < len(self.nodes):
            min_weight = float("inf")
            selected_edge = None

            for node in visited:
                for neighbor, weight in node.neighbors:
                    if neighbor not in visited and weight < min_weight:
                        min_weight = weight
                        selected_edge = (node, neighbor, weight)

            if selected_edge is None:
                break

            node1, node2, weight = selected_edge
            mst.append((node1, node2, weight))
            total_cost += weight
            visited.add(node2)

        return mst, total_cost


g = Graph()
A = g.add_node("A")
B = g.add_node("B")
C = g.add_node("C")
D = g.add_node("D")
E = g.add_node("E")

g.add_edge(A, B, 2)
g.add_edge(A, C, 3)
g.add_edge(B, C, 1)
g.add_edge(B, D, 4)
g.add_edge(C, D, 5)
g.add_edge(C, E, 6)
g.add_edge(D, E, 2)

mst, cost = g.prim(A)

print("\nPRIM'S MST")
for node1, node2, weight in mst:
    print(node1.data, "--", weight, "--", node2.data)

print("Total Cost =", cost)

```
<img width="656" height="287" alt="image" src="https://github.com/user-attachments/assets/94d74009-6375-41cd-94e0-eda9fe249fa4" />

## Program 32: KRUSKAL'S ALGORITHM
```
class Node:
    def __init__(self, data):
        self.data = data
        self.neighbors = []


class Graph:
    def __init__(self):
        self.nodes = []

    def add_node(self, data):
        node = Node(data)
        self.nodes.append(node)
        return node

    def add_edge(self, node1, node2, weight):
        node1.neighbors.append((node2, weight))
        node2.neighbors.append((node1, weight))

    def print_graph(self):
        for node in self.nodes:
            print(node.data, "->", end=" ")
            for neighbor, weight in node.neighbors:
                print(f"{neighbor.data}({weight})", end=" ")
            print()

    def kruskal(self):
        edges = []

        # Collect each undirected edge only once
        for node in self.nodes:
            for neighbor, weight in node.neighbors:
                if self.nodes.index(node) < self.nodes.index(neighbor):
                    edges.append((weight, node, neighbor))

        # Sort edges by weight
        edges.sort(key=lambda edge: edge[0])

        # Initially every node is its own parent
        parent = {}
        for node in self.nodes:
            parent[node] = node

        def find(node):
            if parent[node] != node:
                parent[node] = find(parent[node])
            return parent[node]

        def union(node1, node2):
            root1 = find(node1)
            root2 = find(node2)

            if root1 != root2:
                parent[root2] = root1
                return True

            return False

        mst = []
        total_cost = 0

        for weight, node1, node2 in edges:
            if union(node1, node2):
                mst.append((node1, node2, weight))
                total_cost += weight

            # MST contains V-1 edges
            if len(mst) == len(self.nodes) - 1:
                break

        return mst, total_cost


g = Graph()
A = g.add_node("A")
B = g.add_node("B")
C = g.add_node("C")
D = g.add_node("D")
E = g.add_node("E")

g.add_edge(A, B, 2)
g.add_edge(A, C, 3)
g.add_edge(B, C, 1)
g.add_edge(B, D, 4)
g.add_edge(C, D, 5)
g.add_edge(C, E, 6)
g.add_edge(D, E, 2)

mst, cost = g.kruskal()

print("\nKRUSKAL'S MST")
for node1, node2, weight in mst:
    print(node1.data, "--", weight, "--", node2.data)

print("Total Cost =", cost)

```
<img width="544" height="374" alt="image" src="https://github.com/user-attachments/assets/0927b4d7-e02e-44cd-a92e-9abb2598d80d" />

## Program 33: BINARY SEARCH TREE (BST)
```
class Node:
    def __init__(self, data):
        self.data = data
        self.left = None
        self.right = None


class Tree:
    def __init__(self):
        self.root = None

    def insert(self, data):
        new_node = Node(data)

        if self.root is None:
            self.root = new_node
        else:
            self._insert_node(self.root, new_node)

    def _insert_node(self, current, new_node):
        if new_node.data < current.data:
            if current.left is None:
                current.left = new_node
            else:
                self._insert_node(current.left, new_node)
        else:
            if current.right is None:
                current.right = new_node
            else:
                self._insert_node(current.right, new_node)

    def inorder(self, node):
        if node:
            self.inorder(node.left)
            print(node.data, end=" ")
            self.inorder(node.right)

    def display(self):
        self.inorder(self.root)
        print()


# Create a tree
tree = Tree()
tree.insert(50)
tree.insert(30)
tree.insert(70)
tree.insert(20)
tree.insert(40)
tree.insert(60)
tree.insert(80)

print("Inorder Traversal:")
tree.display()
```
<img width="754" height="434" alt="image" src="https://github.com/user-attachments/assets/a05339b0-cb41-4eb4-beca-54ae247a2983" />

## Program 34: FLOYD-WARSHALL ALGORITHM
```
INF = float("inf")

dist = [
    [0,   5,   INF, 10],
    [INF, 0,   3,   INF],
    [INF, INF, 0,   1],
    [INF, INF, INF, 0]
]

n = len(dist)

# Floyd-Warshall Algorithm
for k in range(n):
    for i in range(n):
        for j in range(n):
            dist[i][j] = min(
                dist[i][j],
                dist[i][k] + dist[k][j]
            )

# Print shortest distance matrix
for row in dist:
    print(row)

```

<img width="562" height="293" alt="image" src="https://github.com/user-attachments/assets/c214e3f8-9c65-44a0-911c-7fbcd149412b" />

## Program 35: DYNAMIC PROGRAMMING VS RECURSION
```
# Fibonacci using Dynamic Programming
def fib_dp(n):
    dp = [0] * (n + 1)

    if n >= 1:
        dp[1] = 1

    for i in range(2, n + 1):
        dp[i] = dp[i - 1] + dp[i - 2]

    return dp[n]


print(fib_dp(5))


# Fibonacci using Recursion
def fib_recursion(n):
    if n <= 1:
        return n

    return fib_recursion(n - 1) + fib_recursion(n - 2)


print(fib_recursion(5))

```
<img width="721" height="350" alt="image" src="https://github.com/user-attachments/assets/e7aae29e-0125-4105-bbcf-84a3728111aa" />

## Program 36: 0/1 KNAPSACK PROBLEM (AS IN THE PDF)
```
def greedy_knapsack(weights, profits, capacity):
    n = len(weights)

    # Calculate profit/weight ratio
    items = []

    for i in range(n):
        ratio = profits[i] / weights[i]
        items.append((ratio, weights[i], profits[i], i + 1))

    # Sort by decreasing ratio
    items.sort(reverse=True)

    total_profit = 0
    total_weight = 0

    print("\nSelected Items:")

    for ratio, weight, profit, item_no in items:
        if total_weight + weight <= capacity:
            total_weight += weight
            total_profit += profit

            print("Item:", item_no,
                  "Weight:", weight,
                  "Profit:", profit)

    print("\nTotal Weight:", total_weight)
    print("Total Profit:", total_profit)


weights = [10, 20, 30]
profits = [60, 100, 120]
capacity = 50

greedy_knapsack(weights, profits, capacity)
```
<img width="709" height="278" alt="image" src="https://github.com/user-attachments/assets/0261375a-061e-4aee-84e8-a89f1a76cfa5" />

## Program 37: FRACTIONAL KNAPSACK USING GREEDY METHOD
```
def fractional_knapsack(weights, profits, capacity):
    n = len(weights)

    # Calculate profit/weight ratio
    items = []

    for i in range(n):
        ratio = profits[i] / weights[i]
        items.append((ratio, weights[i], profits[i], i + 1))

    # Sort items by descending ratio
    items.sort(reverse=True)

    total_profit = 0
    total_weight = 0

    print("\nSelected Items:")

    for ratio, weight, profit, item_no in items:
        if capacity >= weight:
            # Take complete item
            capacity -= weight
            total_weight += weight
            total_profit += profit

            print("Item:", item_no,
                  "Fraction: 1",
                  "Profit:", profit)
        else:
            # Take a fraction of the item
            fraction = capacity / weight
            total_profit += profit * fraction
            total_weight += capacity

            print("Item:", item_no,
                  "Fraction:", round(fraction, 2),
                  "Profit:", round(profit * fraction, 2))

            capacity = 0
            break

    print("\nTotal Weight:", total_weight)
    print("Maximum Profit:", round(total_profit, 2))


n = int(input("Enter number of items: "))

weights = []
profits = []

for i in range(n):
    weights.append(float(input("Enter weight: ")))
    profits.append(float(input("Enter profit: ")))

capacity = float(input("Enter knapsack capacity: "))

fractional_knapsack(weights, profits, capacity)
```
<img width="619" height="416" alt="image" src="https://github.com/user-attachments/assets/b3b5bf48-fcdc-40c8-b07d-32ff94346585" />
