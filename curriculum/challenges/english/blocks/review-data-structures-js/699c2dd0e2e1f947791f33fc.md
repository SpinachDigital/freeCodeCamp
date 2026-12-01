---
id: 699c2dd0e2e1f947791f33fc
title: Data Structures Review
challengeType: 31
dashedName: review-data-structures-js
---

# --interactive--
 
## Algorithms and Big O Notation

- **Algorithms**: A set of unambiguous instructions for solving a problem or carrying out a task. Algorithms must finish in a finite number of steps and each step must be precise and unambiguous.

- **Big O Notation**: Describes an asymptotic upper bound on an algorithm's resource usage as the input size increases. It focuses on how resource usage grows with input size, ignoring constant factors and lower-order terms. Big O is separate from whether you are measuring the best, average, or worst case — the same kind of bound can describe any of them.

### Common Time Complexities

- **O(1) - Constant Time**: Algorithm takes the same amount of time regardless of input size.

:::interactive_editor

```js
function checkEvenOrOdd(number) {
  if (number % 2 === 0) {
    return "Even";
  } else {
    return "Odd";
  }
}

console.log(checkEvenOrOdd(4)) // "Even"
console.log(checkEvenOrOdd(5)) // "Odd"
```

:::

- **O(log n) - Logarithmic Time**: Time increases slowly as input grows. Common in algorithms that repeatedly reduce problem size by a fraction (like Binary Search).

- **O(n) - Linear Time**: Running time increases proportionally to input size.

```js
for (const grade of grades) { // grades is an array
  console.log(grade);
}
```

- **O(n log n) - Log-Linear Time**: Common time complexity of efficient sorting algorithms. Merge Sort runs in O(n log n) in the worst case. Quick Sort runs in O(n log n) on average, but its worst case is O(n²).

- **O(n²) - Quadratic Time**: Running time increases quadratically. Often seen in nested loops.

:::interactive_editor

```js
const n = 3;

for (let i = 0; i < n; i++) {
  for (let j = 0; j < n; j++) {
    console.log("Hello, World!");
  }
}
```

:::

- **O(2ⁿ) - Exponential Time**: Running time grows exponentially with input size, doubling each time n increases by one. Common in algorithms that explore every subset or combination of the input.

- **O(n!) - Factorial Time**: Running time grows with the number of permutations of the input. Common in algorithms that try every possible ordering, such as a brute-force solution to the traveling salesperson problem.

### Space Complexity

- **O(1) - Constant Space**: Algorithm uses same amount of memory regardless of input size.
- **O(n) - Linear Space**: Memory usage grows proportionally with input size.
- **O(n²) - Quadratic Space**: Memory usage grows quadratically with input size.

- **Auxiliary Space**: The extra working memory used while an operation runs, beyond the memory already used to store the data. It is different from total space, which includes the storage of the container itself.

## Problem-Solving Techniques

- **Understanding the Problem**: Read the problem statement multiple times. Identify the input, expected output, and how to transform input to output.

- **Algorithm and Data Structure Selection**: Compare candidate algorithms and data structures by their time and space requirements, and choose the ones that fit the problem's constraints.

- **Pseudocode**: High-level description of algorithm logic that is language-independent. Uses common written language mixed with programming constructs like `IF`, `ELSE`, `FOR`, `WHILE`.

```md
GET original_string
SET reversed_string = ""
FOR EACH character IN original_string:
  ADD character TO THE BEGINNING OF reversed_string
DISPLAY reversed_string
```

- **Implementation**: Write clean, readable, and modular code from your pseudocode, breaking the solution into small functions that each do one thing.

- **Edge Cases**: Specific, valid inputs that occur at the boundaries of what an algorithm should handle. Always consider and test edge cases.

- **Testing and Refinement**: Test your solution against the examples and edge cases, fix what fails, and refine the code for clarity or efficiency.

## Arrays

- **Static Arrays**: Have a fixed size determined at initialization. Elements are stored in contiguous memory locations, so the address of any element can be computed directly from its index — indexed access takes constant time, O(1). Size cannot be changed during program execution.

- **Dynamic Arrays**: Can grow or shrink automatically during program execution. Handle resizing through automatic copying to larger arrays when needed.

- **JavaScript Arrays**: Ordinary JavaScript arrays are dynamic — they grow and shrink automatically, so JavaScript has no built-in traditional static array.

### Dynamic Arrays Implementation in JavaScript

:::interactive_editor

```js
let numbers = [3, 4, 5, 6];
// Access elements
console.log(numbers[0])  // 3

// Update elements
numbers[2] = 16
console.log([...numbers]);  // [3, 4, 16, 6]

// Add elements
numbers.push(7)
console.log([...numbers]);  // [3, 4, 16, 6, 7] 

// Add at a specific index
numbers.splice(3, 0, 15);
console.log([...numbers]);  // [3, 4, 16, 15, 6, 7]

// Remove elements
numbers.splice(2, 1);  // Remove at specific index
console.log([...numbers]);  // [3, 4, 15, 6, 7]

numbers.pop()   // Remove last element
console.log([...numbers]); // [3, 4, 15, 6]
```

:::

### Time Complexities for Dynamic Arrays

- **Access**: O(1)
- **Insert at end**: O(1) average, O(n) when resizing needed
- **Insert in middle**: O(n)
- **Delete**: O(n) for middle, O(1) for end

### Auxiliary Space Complexities for Dynamic Arrays

- **Access**: O(1) auxiliary space.
- **Insert at end**: O(1) auxiliary space for an ordinary insertion. When resizing is needed, the array may temporarily use O(n) space to copy elements into a larger array, assuming capacity grows by a constant factor.
- **Insert in middle**: O(1) auxiliary space — elements are shifted in place.
- **Delete**: O(1) auxiliary space.

A dynamic array holding n elements uses O(n) total storage. The figures above count only the extra working memory, not the array's own storage.

## Stacks

- **Stacks**: Last-In, First-Out (LIFO) data structure. Elements added and removed from the top only.

- **Push Operation**: Adding an element to the top of the stack. Time complexity: O(1).

- **Pop Operation**: Removing an element from the top of the stack. Time complexity: O(1).

:::interactive_editor

```js
// Using JavaScript array as a stack

let stack = [];

// Push operations
stack.push(1);
stack.push(2);
stack.push(3);
console.log([...stack]);  // [1, 2, 3]

// Pop operations
let topElement = stack.pop();
console.log(topElement);  // 3
console.log([...stack]);  // [1, 2]
```

:::

### Auxiliary Space Complexities for Stacks

- **Push**: O(1) auxiliary space.
- **Pop**: O(1) auxiliary space.

A stack holding n elements uses O(n) total storage. Push and pop use only O(1) extra working memory.

## Queues

- **Queues**: First-In, First-Out (FIFO) data structure. Elements added to the back and removed from the front.

- **Enqueue Operation**: Adding an element to the back of the queue. Time complexity: O(1) for a queue implementation that supports it.

- **Dequeue Operation**: Removing an element from the front of the queue. A queue can support O(1) dequeue, but the cost depends on the implementation.

:::interactive_editor

```js
// Using JavaScript array as a queue
let queue = [];

// Enqueue operations
queue.push(1);
queue.push(2);
queue.push(3);
console.log([...queue]);  // [1, 2, 3]

// Dequeue operations
let firstElement = queue.shift();
console.log(firstElement);  // 1
console.log([...queue]);  // [2, 3]
```

:::

Queue operation costs depend on the implementation. The JavaScript array example above uses `.shift()` to remove the front element, which re-indexes the remaining elements, so it should not be presented as guaranteeing O(1) dequeue.

### Auxiliary Space Complexities for Queues

- **Enqueue**: O(1) auxiliary space.
- **Dequeue**: O(1) auxiliary space.

A queue holding n elements uses O(n) total storage. Enqueue and dequeue use only O(1) extra working memory.

## Linked Lists

- **Linked Lists**: Linear data structure where each node contains data and a reference to the next node. Nodes are connected like a chain.

### Singly Linked Lists

- **Structure**: Each node has data and one reference to the next node.
- **Traversal**: Can only move forward from head to tail.
- **Head Node**: First node in the list, usually the only directly accessible node.
- **Tail Node**: Last node in the list, points to `null`.

### Operations and Time Complexities

- **Insert at beginning**: O(1)
- **Insert at end**: O(n) - must traverse to end
- **Insert in middle**: O(n) - must traverse to position
- **Delete from beginning**: O(1)
- **Delete from end**: O(n) - must traverse to find previous node
- **Delete from middle**: O(n) - must traverse to find node

### Auxiliary Space Complexities for Singly Linked Lists

- **Insert**: O(1) auxiliary space. The new node becomes part of the list's storage; the operation itself needs only O(1) extra working memory.
- **Delete**: O(1) auxiliary space.

A singly linked list holding n nodes uses O(n) total storage for the nodes themselves. Each operation uses only O(1) extra working memory.

### Doubly Linked Lists

- **Structure**: Each node has data and two references: next node and previous node.
- **Traversal**: Can move in both directions.
- **Memory**: Requires more memory than singly linked lists due to extra reference.
- **Auxiliary Space**: Insert and delete operations use O(1) auxiliary space. The list itself uses O(n) total storage for its n nodes.

## When to Use Each Data Structure

- **Arrays (dynamic arrays)**: When you need ordered, indexed access and don't know size in advance
- **Stacks**: For LIFO operations (undo functionality, expression evaluation, backtracking)
- **Queues**: For FIFO operations (task scheduling, breadth-first search)
- **Linked Lists**: When frequent insertion/deletion at beginning, unknown size, no random access needed

# --assignment--

Review the Data Structures topics and concepts.
