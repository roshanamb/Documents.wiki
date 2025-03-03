## What is an Algorithm?

An algo is a step-by-step procedure to solve a problem. A good algo should be optimized in terms of time and space. Different types of problems require different types of algorithmic techniques to be solved in the most optimized manner. There are many types of algorithms but the most important and fundamental are

      1. Brute Force Algorithm (BFA)
      2. Recursive Algorithm
          a. Divide and Conquer Algorithm
          b. Dynamic Programming Algorithms
          c. Greedy Algorithm
          d. Backtracking Algorithm
      3. Randomized Algorithm
      4. Sorting Algorithm
      5. Searching Algorithm
      6. Hashing Algorithm

### 1. Brute Force Algorithm (BFA):

A BFA is a straightforward (the first approach that comes to our mind on seeing the problem), simple, comprehensive search strategy that systematically iterate every possibility available to solve that problem until a problem’s answer is discovered. It’s a generic approach to problem-solving that’s employed when the issue is small enough to make an in-depth investigation possible. However, because of their high temporal complexity, BFA techniques are inefficient for large-scale issues.

**Example:**

     If there is a lock of 4-digit PIN. The digits to be chosen from 0-9 then the brute force will be trying all possible combinations one by one like 
     0001, 0002, 0003, 0004, and so on until we get the right PIN. In the worst case, it	will take 10,000 tries to find the right combination.

**Key takeaways:**
1. **Methodical Listing:** Brute force algorithms investigate every potential solution to an issue, usually in an organized and detailed way. This involves attempting each option in a specified order.
2. **Relevance:** When the issue space is small & easily explorable in a fair length of time, brute force is the most appropriate method. The temporal complexity of the algorithm becomes unfeasible for larger issues.
3. **Not using optimization or heuristics:** Brute force algorithms don’t use optimization or heuristic approaches. They depend on testing every potential outcome without ruling out any using clever pruning or heuristics.

**Features of the brute force algorithm**
* It is an intuitive, direct, & straightforward technique of problem-solving in which all the possible ways enumerated.
* Many problems are solved daily using BFA e.g. exploring all paths to a nearby shop to find the minimum shortest path.
* Arranging the books in a rack using all the possibilities to optimize the rack spaces, etc.
* Daily life activities use a brute force nature, even though optimal algorithms are also possible.

**Pros:**
* Brute force approach is a guaranteed way to find the correct solution by listing all the possible solutions 
* It is a generic method and not limited to any specific domain of problems.
* The brute force method is ideal for solving small and simpler problems.
* It is known for its simplicity and can serve as a comparison benchmark.

**Cons:**
* BFA approach is inefficient. For real-time problems, algorithm analysis often goes above the O(N!) order 
* It relies more on computing power of a system for solving a problem than on a good algorithm design.
* Brute force algorithms are slow.
* BFA aren’t constructive compared to algos that are constructed using some other design paradigms.

**Conclusion**
BFA is a technique that guarantees solutions for problems of any domain helps in solving the simpler problems and also provides a solution that can serve as a benchmark for evaluating other design techniques, but takes a lot of run time and inefficient.

### 2. Recursive Algorithm:

This type of algorithm is based on recursion. In recursion, a problem is solved by breaking it into sub-problems of the same type and calling own self again and again until the problem is solved with help of base condition. Some common problem that is solved using recursive algorithms are Factorial of a Number, Fibonacci Series, Towers of Hanoi (TOH), Inorder/Preorder/Postorder Tree Traversals, DFS of Graph etc
Need of Recursion

Recursion is an amazing technique with the help of which we can reduce the length of our code and make it easier to read and write. A task that can be defined with its similar subtask, recursion is one of the best solutions for it.

**Properties of Recursion:**

* Performing the same operations multiple times with different inputs.
* In every step, we try smaller inputs to make the problem smaller.
* Base condition is needed to stop the recursion otherwise infinite loop will occur.

**a) Divide and Conquer Algorithm:**

In Divide and Conquer algorithms, the idea is to solve the problem in two sections, the first section divides the problem into subproblems of the same type. The second section is to solve the smaller problem independently and then add the combined result to produce the final answer to the problem. Some common problem that is solved using Divide and Conquers Algorithms are Binary Search, Merge Sort, Quick Sort, Strassen’s Matrix Multiplication, etc.

**b) Dynamic Programming Algorithms:**

This type of algorithm is also known as the memoization technique because in this the idea is to store the previously calculated result to avoid calculating it again and again. In Dynamic Programming, divide the complex problem into smaller overlapping subproblems and store the result for future use. The following problems can be solved using the Dynamic Programming algorithm Knapsack Problem, Weighted Job Scheduling, Floyd Warshall Algorithm,  etc.

**c) Greedy Algorithm:**

In the Greedy Algorithm, the solution is built part by part. The decision to choose the next part is done on the basis that it gives an immediate benefit. It never considers the choices that had been taken previously. Some common problems that can be solved through the Greedy Algorithm are Dijkstra Shortest Path Algorithm, Prim’s Algorithm, Kruskal’s Algorithm, Huffman Coding, etc.

**d) Backtracking Algorithm:**

In Backtracking Algorithm, the problem is solved in an incremental way i.e. it is an algorithmic technique for solving problems recursively by trying to build a solution incrementally, one piece at a time, removing those solutions that fail to satisfy the constraints of the problem at any point of time. Some common problems that can be solved through the Backtracking Algorithm are the Hamiltonian Cycle, M-Coloring Problem, N Queen Problem, Rat in Maze Problem, etc.

### 3. Randomized Algorithm:

In the randomized algorithm, we use a random number.it helps to decide the expected outcome. The decision to choose the random number so  it gives the immediate benefit Some common problems that can be solved through the Randomized Algorithm are  Quicksort: In  Quicksort we use random number for selecting pivot.


### 4. Sorting Algorithm:

The sorting algorithm is used to sort data in maybe ascending or descending order. Its also used for arranging data in an efficient and useful manner. Some common problems that can be solved through the sorting Algorithm are  Bubble sort, insertion sort, merge sort, selection sort, and quick sort are examples of the Sorting algorithm.

### 5. Searching Algorithm:

The searching algorithm is the algorithm that is used for searching the specific key in particular sorted or unsorted data. Some common problems that can be solved through the Searching Algorithm are Binary search or linear search is one example of a Searching algorithm.

### 6. Hashing Algorithm:

Hashing algorithms work the same as the Searching algorithm but they contain an index with a key ID i.e a key-value pair. In hashing, we assign a key to specific data. Some common problems can be solved through the Hashing Algorithm in password verification.

## Complexity of Data Structure:

| DS	             | Access | Search | Insertion | Deletion | 
| --- |---| --- | --- | --- |
| Array	             | O(1)   | O(N)   | O(N)      | O(N)     |
| Stack	             | O(N)   | O(N)   | O(1)      | O(1)     |
| Queue	             | O(N)   | O(N)   | O(1)      | O(1)     |
| Singly Linked List | O(N)   | O(N)   | O(1)      | O(1)     |
| Doubly Linked List | O(N)   | O(N)   | O(1)      | O(1)     |
| Hash Table         | O(1)   | O(1)   | O(1)      | O(1)     |
| Binary Search Tree |O(log N) |O(log N) |O(log N) |O(log N) |
| AVL Tree	     |O(log N) |O(log N) |O(log N) |O(log N) |
| B Tree	     |O(log N) |O(log N) |O(log N) |O(log N) |
| Red Black Tree     |O(log N) |O(log N) |O(log N) |O(log N) |

