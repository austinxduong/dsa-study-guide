# Data Structures & Algorithms Study Guide

A structured six-month study plan for building strong Data Structures & Algorithms (DSA) and System Design skills for software engineering interviews.

**Study Period:** September 7, 2026 → March 7, 2027
**Primary Language:** JavaScript
**Target:** ~100–120 problems
**Primary Resource:** NeetCode 150
**Goal:** Become confident solving coding interview problems and explaining practical software architecture.

---

## 🎯 Goals

* Build a strong foundation in Data Structures & Algorithms
* Learn common coding interview patterns
* Become comfortable solving Easy and Medium problems in JavaScript
* Improve Big-O time and space complexity analysis
* Practice explaining solutions clearly
* Develop the ability to recognize patterns in unfamiliar problems
* Prepare for software engineering interviews by early 2027

The goal is **not** to solve every possible DSA problem.

The goal is to understand the underlying patterns well enough to solve new problems independently.

---

# 📚 Study Tracks

This study plan has three main tracks:

1. **Data Structures & Algorithms** — Primary interview preparation
2. **System Design** — Practical architecture and scalability fundamentals
3. **Software Projects** — Demonstrate real-world development ability

### Weekly Time Target

| Track | Weekly Time |
|---|---:|
| DSA | 5–7.5 hours |
| System Design | ~1–2 hours |
| Projects | 8–12+ hours |
| Job Preparation | Increase toward January |

DSA is the primary interview skill, while System Design and projects build practical engineering ability.

---

# 📚 Study Topics

* [01 — Big O](01-big-o/)
* [02 — Arrays](02-arrays/)
* [03 — Hash Maps](03-hash-maps/)
* [04 — Two Pointers](04-two-pointers/)
* [05 — Sliding Window](05-sliding-window/)
* [06 — Linked Lists](06-linked-lists/)
* [07 — Stacks & Queues](07-stacks-queues/)
* [08 — Binary Search](08-binary-search/)
* [09 — Trees](09-trees/)
* [10 — Heaps](10-heaps/)
* [11 — Graphs](11-graphs/)
* [12 — Backtracking](12-backtracking/)
* [13 — Greedy](13-greedy/)
* [14 — Dynamic Programming](14-dynamic-programming/)
* [15 — Interview Practice](15-interview-practice/)

---

---

# 🏗️ System Design Study Track

System Design is a secondary track during the first few months and becomes more interview-focused later.

---

# September — System Design Foundations

## Week 1 — What Is System Design?

- [X] Understand what system design means
- [X] Understand client/server architecture
- [X] Understand frontend vs backend
- [X] Understand request/response
- [X] Understand HTTP
- [X] Understand HTTPS
- [X] Understand domains
- [X] Understand DNS
- [X] Understand IP addresses

---

## Week 2 — APIs & Web Communication

- [X] Understand APIs
- [X] Understand REST
- [X] Understand HTTP methods
- [X] Understand GET
- [X] Understand POST
- [X] Understand PUT/PATCH
- [X] Understand DELETE
- [X] Understand HTTP status codes
- [X] Understand headers
- [X] Understand request bodies
- [X] Understand JSON
- [X] Understand authentication basics

---

## Week 3 — Application Architecture

- [X] Understand frontend → API → backend → database
- [X] Understand separation of concerns
- [X] Understand services
- [X] Understand stateless applications
- [X] Understand stateful applications
- [X] Draw a basic architecture diagram
- [X] Explain how a request travels through the system

---

## Week 4 — Database Fundamentals

- [X] Understand relational databases
- [X] Understand SQL
- [X] Understand NoSQL
- [X] Understand tables
- [X] Understand rows
- [X] Understand columns
- [X] Understand primary keys
- [X] Understand foreign keys
- [X] Understand relationships
- [X] Design a basic database schema
- [X] Design one-to-many relationships
- [X] Design many-to-many relationships

---

# October — APIs, Databases, Caching & Scaling

## Week 5 — API Design

- [X] Design REST resources
- [X] Design endpoints
- [X] Understand CRUD
- [X] Design pagination
- [X] Design filtering
- [X] Design sorting
- [X] Validate input
- [X] Design error responses
- [X] Understand API versioning

---

## Week 6 — Database Design

- [X] Understand normalization
- [X] Understand denormalization
- [X] Design one-to-one relationships
- [X] Understand database indexes
- [X] Understand query performance
- [X] Identify common database bottlenecks

---

## Week 7 — Caching

- [X] Understand why caching is useful
- [X] Understand cache-aside
- [X] Understand cache invalidation
- [X] Understand TTL
- [X] Identify what should be cached
- [X] Understand Redis basics
- [X] Understand cache/database interactions

---

## Week 8 — Scaling Basics

- [X] Understand vertical scaling
- [X] Understand horizontal scaling
- [X] Understand load balancing
- [X] Understand stateless servers
- [X] Understand database bottlenecks
- [X] Understand read replicas
- [X] Practice basic capacity thinking
- [X] Explain how an application could scale from 1 server to multiple servers

---

# November — Reliability & Production Systems

## Week 9 — Queues & Background Jobs

- [X] Understand asynchronous processing
- [X] Understand message queues
- [X] Understand producers
- [X] Understand consumers
- [X] Understand background workers
- [X] Understand retries
- [X] Understand dead-letter queues
- [X] Identify tasks that should run asynchronously

---

## Week 10 — Reliability

- [X] Understand Single Points of Failure
- [X] Understand redundancy
- [X] Understand failover
- [X] Understand timeouts
- [X] Understand retries
- [X] Understand idempotency
- [X] Understand graceful degradation
- [X] Identify failure scenarios

---

## Week 11 — Rate Limiting & Traffic

- [X] Understand rate limiting
- [X] Understand requests per second
- [ ] Understand traffic spikes
- [X] Understand abuse protection
- [ ] Understand backpressure
- [ ] Learn basic rate-limiting strategies
  - [X] Fixed window
  - [X] Sliding window log
  - [X] Sliding window counter
  - [X] Token bucket
  - [X] Leaky bucket (quick comparison)
- [ ] Explain how to protect an API from excessive traffic

---

## Week 12 — Observability

- [ ] Understand application logs
- [ ] Understand metrics
- [ ] Understand distributed tracing
- [ ] Understand health checks
- [ ] Understand error monitoring
- [ ] Understand production debugging
- [ ] Identify useful metrics for an application

---

# December — System Design Practice

## Week 13 — System Design Framework

Practice the following framework:

1. [ ] Clarify requirements
2. [ ] Identify functional requirements
3. [ ] Identify non-functional requirements
4. [ ] Estimate scale
5. [ ] Identify core entities
6. [ ] Design APIs
7. [ ] Design the database
8. [ ] Draw high-level architecture
9. [ ] Identify bottlenecks
10. [ ] Discuss scaling
11. [ ] Discuss reliability
12. [ ] Discuss tradeoffs

---

## Week 14 — URL Shortener

Design a URL-shortening service.

- [ ] Define requirements
- [ ] Estimate scale
- [ ] Design API
- [ ] Design database
- [ ] Design URL generation
- [ ] Discuss caching
- [ ] Discuss scaling
- [ ] Discuss reliability
- [ ] Explain tradeoffs

---

## Week 15 — Notification System

Design a notification system.

- [ ] Define requirements
- [ ] Design API
- [ ] Design database
- [ ] Understand notification queues
- [ ] Understand background workers
- [ ] Discuss retries
- [ ] Discuss delivery failures
- [ ] Discuss scaling
- [ ] Explain tradeoffs

---

## Week 16 — File Upload Service

Design a file-upload system.

- [ ] Define requirements
- [ ] Design API
- [ ] Understand object storage
- [ ] Understand metadata storage
- [ ] Discuss large files
- [ ] Discuss asynchronous processing
- [ ] Discuss security
- [ ] Discuss scaling
- [ ] Explain tradeoffs

---

# January — Apply System Design to Projects

## Week 17 — CRM Architecture

Use the CRM project as a real system-design exercise.

- [ ] Define CRM requirements
- [ ] Identify users
- [ ] Identify core entities
- [ ] Design architecture
- [ ] Design APIs
- [ ] Design database schema
- [ ] Design authentication
- [ ] Identify bottlenecks
- [ ] Discuss scaling

---

## Week 18 — CRM Reliability & Performance

- [ ] Add database indexes where appropriate
- [ ] Identify caching opportunities
- [ ] Design pagination
- [ ] Consider rate limiting
- [ ] Identify background jobs
- [ ] Design error handling
- [ ] Add logging
- [ ] Consider monitoring
- [ ] Document architecture decisions

---

## Week 19 — Quantum Invoice Architecture

Use Quantum Invoice as a second system-design exercise.

- [ ] Define requirements
- [ ] Identify core entities
- [ ] Design architecture
- [ ] Design APIs
- [ ] Design database
- [ ] Design authentication
- [ ] Consider file/storage requirements
- [ ] Identify bottlenecks
- [ ] Discuss scaling

---

## Week 20 — Project Design Review

- [ ] Explain CRM architecture without notes
- [ ] Explain Quantum Invoice architecture without notes
- [ ] Explain major architectural decisions
- [ ] Explain database choices
- [ ] Explain API choices
- [ ] Identify potential bottlenecks
- [ ] Identify what would break at 10x traffic
- [ ] Identify what would break at 100x traffic
- [ ] Document improvements

---

# February — System Design Interview Mode

## Week 21 — URL Shortener Mock

- [ ] Complete a timed design
- [ ] Clarify requirements
- [ ] Estimate scale
- [ ] Design architecture
- [ ] Discuss database
- [ ] Discuss caching
- [ ] Discuss scaling
- [ ] Explain tradeoffs

---

## Week 22 — Chat / Messaging System

- [ ] Understand real-time communication
- [ ] Understand WebSockets conceptually
- [ ] Design message storage
- [ ] Design APIs
- [ ] Discuss delivery
- [ ] Discuss scaling
- [ ] Discuss reliability
- [ ] Explain tradeoffs

---

## Week 23 — Social Feed

- [ ] Design feed generation
- [ ] Discuss caching
- [ ] Discuss scaling
- [ ] Understand basic feed ranking concepts
- [ ] Discuss database design
- [ ] Identify bottlenecks
- [ ] Explain tradeoffs

---

## Week 24 — Full Mock System Design

- [ ] Complete a timed mock
- [ ] Practice requirement clarification
- [ ] Practice scale estimation
- [ ] Practice architecture diagrams
- [ ] Practice database design
- [ ] Practice bottleneck analysis
- [ ] Practice tradeoff discussions
- [ ] Review performance afterward

---

# March — Final System Design Preparation

## Week 25 — Blind Design

- [ ] Pick an unfamiliar system
- [ ] Clarify requirements
- [ ] Estimate scale
- [ ] Design architecture
- [ ] Design APIs
- [ ] Design database
- [ ] Identify bottlenecks
- [ ] Discuss scaling
- [ ] Discuss reliability
- [ ] Explain tradeoffs

---

## Week 26 — Final Review

- [ ] Review API design
- [ ] Review database design
- [ ] Review caching
- [ ] Review queues
- [ ] Review load balancing
- [ ] Review scaling
- [ ] Review rate limiting
- [ ] Review reliability
- [ ] Review observability
- [ ] Complete 2–3 mock designs
- [ ] Practice explaining architecture without notes

---

# 🗓️ Six-Month DSA Roadmap

## September — Foundations

**September 7 → October 4**

Focus: Build the fundamental tools that everything else will depend on.

---

### Week 1 — September 7–13

### Big O + Arrays

**Learn**

* [x] Big O notation
* [x] Time complexity
* [x] Space complexity
* [X] Arrays
* [X] Array traversal
* [X] Searching
* [X] Basic manipulation

**Example Problems**

* [x] Contains Duplicate
* [X] Two Sum
* [X] Group Anagrams
* [X] Valid Anagram
* [X] Top K Frequent Elements
* [X] Ecode abd Decode Strings
* [X] Product of Array Except Self


**Target:** 3–4 problems

**Folder:** `01-big-o/` + `02-arrays/`

---

### Week 2 — September 14–20

### Hash Maps + Hash Sets

**Learn**

* [X] Hash maps
* [X] Hash sets
* [X] Key/value relationships
* [X] Frequency counting
* [X] Lookup optimization
* [X] When hashing reduces O(n²) → O(n)

**Example Problems**

* [X] Valid Sudoku
* [X] Longest Consecutive Sequence
* [X] Valid Palindrome
* [X] Two Integer Sum II
* [X] 3Sum
* [X] Container with most water
* [X] Trapping Rain Water


**Target:** 3–4 problems

**Folder:** `03-hash-maps/`

---

### Week 3 — September 21–27

### Two Pointers + Sliding Window

**Learn**

* [X] Left/right pointers
* [X] Fixed-size windows
* [X] Dynamic windows
* [X] When to expand/shrink a window

**Example Problems**

* [X] Best time to buy & sell stock
* [X] Longest substring without repeating characters
* [X] Longest repeating character replacement
* [X] Permutation in string
* [X] Minimum window substring
* [X] Sliding window maximum
* [X] Valid Parenthesis (start of learning stack)


**Target:** 4 problems

**Folders:** `04-two-pointers/` + `05-sliding-window/`

---

### Week 4 — September 28–October 4

### Linked Lists + Stacks + Queues

**Learn**

<!-- * [ ] Singly linked lists
* [ ] Node traversal
* [ ] Reversing linked lists
* [ ] Fast/slow pointers -->
* [X] Stack operations
<!-- * [ ] Queue operations -->

**Example Problems**

* [X] Min stack
* [X] Evalauate reverse polish notation
* [X] Daily temperatures
* [X] Car fleet
* [X] Largest Rectangle in Historgram
* [X] Binary search (start of binary search)
* [X] Search a 2D matrix


**Target:** 4–5 problems

**Folders:** `06-linked-lists/` + `07-stacks-queues/`

---

### September Checkpoint

**Goal: ~15 problems**

You should be comfortable with:

* [X] Arrays
* [X] Hash maps
<!-- * [ ] Hash sets -->
* [X] Two pointers
* [X] Sliding window
* [X] Stacks
<!-- * [ ] Queues -->
* [X] Basic Big O analysis

---

# October — Searching, Recursion, Trees & Heaps

**October 5 → November 1**

---

### Week 5 — October 5–11

### Binary Search

**Learn**

* [X] Binary search
* [X] Left/right boundaries
* [ ] Search space reduction
* [X] O(log n)
* [X] Binary search on sorted arrays

**Example Problems**

* [X] Koko eating bananas
* [X] Find minimum in rotated sorted array
* [X] Search in Rotated Sorted Array
* [X] Time based key value store
* [X] Median of two sorted arrays
* [X] Reverse Linked List


**Target:** 4 problems

**Folder:** `08-binary-search/`

---

### Week 6 — October 12–18

### Recursion + Sorting
### Linkedlist (is more accurate in neetcode)

**Learn**


* [X] Linked-List
<!-- * [ ] Recursion
* [ ] Base cases
* [ ] Recursive calls
* [ ] Call stacks
* [ ] Merge sort
* [ ] Quick sort
* [ ] O(n log n) -->

**Example Problems / Exercises**

* [X] Merge Two Sorted Linked Lists
* [X] Linked List Cycle Detection
* [X] Reorder Linked-List
* [X] Remove Nth Node From End of List
* [X] Copy List With Random Pointer
* [X] Add Two Numbers

**Target:** 3–4 problems/exercises

**Focus:** Understand how recursion works rather than simply memorizing solutions.

---

### Week 7 — October 19–25

### Continuation of Linked List

**Learn**

* [ ] Tree terminology
* [ ] Binary trees
* [ ] DFS
* [ ] BFS
* [ ] Preorder traversal
* [ ] Inorder traversal
* [ ] Postorder traversal
* [ ] Level-order traversal

**Example Problems**

* [X] Find the Duplicate Number
* [X] LRU Cache
* [X] Merege K Sorted Linked Lists
* [X] Reverse Nodes in K-Group
<!-- * [ ] Binary Tree Level Order Traversal -->

<!-- ### Binary Trees

**Learn**

* [ ] Tree terminology
* [ ] Binary trees
* [ ] DFS
* [ ] BFS
* [ ] Preorder traversal
* [ ] Inorder traversal
* [ ] Postorder traversal
* [ ] Level-order traversal

**Example Problems**

* [ ] Invert Binary Tree
* [ ] Maximum Depth of Binary Tree
* [ ] Same Tree
* [ ] Subtree of Another Tree
* [ ] Binary Tree Level Order Traversal -->

**Target:** 4–5 problems

**Folder:** `09-trees/`

---

### Week 8 — October 26–November 1

<!-- ### BST + Heaps -->
### Binary Trees

**Learn**

* [X] Binary Search Trees
* [ ] BST properties
* [ ] Tree search
* [ ] Heap properties
* [ ] Min heap
* [ ] Max heap
* [ ] Priority queues

**Example Problems**

* [X] Invert Binary Tree
* [X] Maximum Depth of Binary Tree
* [X] Diameter of Binary Tree
* [X] Balanced Binary Tree
* [] Lowest Common Ancestor in Binary Search Tree


**Target:** 4–5 problems

**Folder:** `10-heaps/`

---

### October Checkpoint

**Cumulative Goal: ~30–35 problems**

You should be comfortable implementing and explaining:

* [ ] Binary search
* [ ] Recursion
* [ ] Merge sort
* [ ] Quick sort
* [ ] DFS
* [ ] BFS
* [ ] Binary trees
* [ ] BSTs
* [ ] Basic heaps

---

# November — Graphs & Backtracking

**November 2 → November 29**

---

### Week 9 — November 2–8

### Graph Fundamentals

**Learn**

<!-- * [ ] Graph terminology
* [ ] Nodes/vertices
* [ ] Edges
* [ ] Directed vs. undirected graphs
* [ ] Adjacency lists
* [ ] Adjacency matrices
* [ ] Graph traversal -->

* [ ] Binary Trees (Continued)


**Example Problems**

* [X] Subset of another tree
* [ ] Lowest Common Ancestor in Binary Search Tree
* [ ] Find if Path Exists in Graph

**Target:** 3–4 problems

**Folder:** `11-graphs/`

---

### Week 10 — November 9–15

### Breadth-First Search

**Learn**

* [ ] BFS
* [ ] Queues
* [ ] Level-by-level traversal
* [ ] Shortest path in unweighted graphs
* [ ] Grid traversal

**Example Problems**

* [ ] Number of Islands
* [ ] Rotting Oranges
* [ ] Binary Tree Level Order Traversal
* [ ] Pacific Atlantic Water Flow

**Target:** 3–4 problems

---

### Week 11 — November 16–22

### Depth-First Search

**Learn**

* [ ] Recursive DFS
* [ ] Iterative DFS
* [ ] Visited sets
* [ ] Connected components
* [ ] Cycle detection

**Example Problems**

* [ ] Number of Islands
* [ ] Clone Graph
* [ ] Course Schedule
* [ ] Max Area of Island

**Target:** 4 problems

---

### Week 12 — November 23–29

### Backtracking

**Learn**

* [ ] Decision trees
* [ ] Choose → Explore → Undo
* [ ] Recursion
* [ ] Backtracking
* [ ] Permutations
* [ ] Combinations
* [ ] Subsets

**Example Problems**

* [ ] Subsets
* [ ] Combination Sum
* [ ] Permutations
* [ ] Word Search

**Target:** 3–4 problems

**Folder:** `12-backtracking/`

---

### November Checkpoint

**Cumulative Goal: ~50–55 problems**

At this point, the goal is to recognize:

> "This looks like a graph problem."

> "This is probably DFS/BFS."

> "This requires a backtracking decision tree."

---

# December — Interview Patterns

**November 30 → December 27**

---

### Week 13 — November 30–December 6

### Prefix Sums + Intervals

**Learn**

* [ ] Prefix sums
* [ ] Range queries
* [ ] Interval overlap
* [ ] Sorting intervals
* [ ] Merging intervals

**Example Problems**

* [ ] Range Sum Query
* [ ] Product of Array Except Self
* [ ] Merge Intervals
* [ ] Insert Interval
* [ ] Non-overlapping Intervals

**Target:** 4–5 problems

---

### Week 14 — December 7–13

### Advanced Sliding Window + Two Pointers

**Learn**

* [ ] Variable-size windows
* [ ] Frequency maps
* [ ] Window constraints
* [ ] Expanding/shrinking windows
* [ ] Combining hashing + sliding window

**Example Problems**

* [ ] Longest Substring Without Repeating Characters
* [ ] Longest Repeating Character Replacement
* [ ] Permutation in String
* [ ] Minimum Window Substring

**Target:** 4–5 Medium problems

**Challenge:** Re-solve one problem from September without looking at your old solution.

---

### Week 15 — December 14–20

### Stack Patterns + Monotonic Stack

**Learn**

* [ ] Stack-based problem solving
* [ ] Monotonic increasing stacks
* [ ] Monotonic decreasing stacks
* [ ] Next greater/smaller elements

**Example Problems**

* [ ] Valid Parentheses
* [ ] Min Stack
* [ ] Evaluate Reverse Polish Notation
* [ ] Daily Temperatures
* [ ] Car Fleet

**Target:** 4–5 problems

---

### Week 16 — December 21–27

### Greedy + Top K

**Learn**

* [ ] Greedy decision making
* [ ] Priority queues
* [ ] Top-K problems
* [ ] When local decisions can produce a global solution

**Example Problems**

* [ ] Maximum Subarray
* [ ] Jump Game
* [ ] Task Scheduler
* [ ] Kth Largest Element in an Array
* [ ] Top K Frequent Elements

**Target:** 4–5 problems

---

### December Checkpoint

**Cumulative Goal: ~70–75 problems**

The focus should now shift from:

> "How do I solve this?"

to:

> "What pattern is this problem testing?"

---

# January — Dynamic Programming + Advanced Graphs

**December 28 → January 24**

---

### Week 17 — December 28–January 3

### Dynamic Programming Fundamentals

**Learn**

* [ ] What DP actually means
* [ ] Overlapping subproblems
* [ ] Memoization
* [ ] Tabulation
* [ ] State
* [ ] Recurrence relationships
* [ ] Base cases

**Example Problems**

* [ ] Fibonacci
* [ ] Climbing Stairs
* [ ] Min Cost Climbing Stairs
* [ ] House Robber

**Target:** 3–4 problems

**Folder:** `14-dynamic-programming/`

---

### Week 18 — January 4–10

### 1D Dynamic Programming

**Learn**

* [ ] 1D DP arrays
* [ ] State transitions
* [ ] Bottom-up DP
* [ ] Space optimization

**Example Problems**

* [ ] House Robber
* [ ] House Robber II
* [ ] Coin Change
* [ ] Word Break

**Target:** 4–5 problems

---

### Week 19 — January 11–17

### 2D Dynamic Programming

**Learn**

* [ ] 2D state
* [ ] Grid DP
* [ ] Comparing sequences
* [ ] Building DP tables

**Example Problems**

* [ ] Unique Paths
* [ ] Longest Common Subsequence
* [ ] Longest Increasing Subsequence
* [ ] Coin Change 2

**Target:** 3–4 problems

---

### Week 20 — January 18–24

### Advanced Graphs

**Learn**

* [ ] Topological sorting
* [ ] Dijkstra's algorithm
* [ ] Union-Find / Disjoint Set
* [ ] Graph cycle detection
* [ ] Weighted graphs

**Example Problems**

* [ ] Course Schedule
* [ ] Course Schedule II
* [ ] Network Delay Time
* [ ] Redundant Connection
* [ ] Min Cost to Connect All Points

**Target:** 3–4 problems

---

### January Checkpoint

**Cumulative Goal: ~90 problems**

You should now be able to recognize most major interview patterns.

---

# February — Interview Mode

**January 25 → February 21**

The focus changes from **learning topics** to **solving unfamiliar problems**.

---

### Week 21 — January 25–31

### Mixed Problems

Solve problems without following a single topic.

**Example Problems**

* [ ] Two Sum
* [ ] Valid Parentheses
* [ ] Binary Search
* [ ] Number of Islands
* [ ] Maximum Depth of Binary Tree

**Target:** 5 problems

**Rule:** Don't look at the topic before attempting the problem.

---

### Week 22 — February 1–7

### Medium Problem Practice

Focus on solving Medium problems in approximately **20–30 minutes**.

**Example Problems**

* [ ] 3Sum
* [ ] Group Anagrams
* [ ] Product of Array Except Self
* [ ] Longest Substring Without Repeating Characters
* [ ] Binary Tree Level Order Traversal

**Target:** 4–5 problems

---

### Week 23 — February 8–14

### Weakness Week

Review your GitHub tracker and identify your weakest areas.

**Possible Focus Areas**

* [ ] Arrays
* [ ] Hash Maps
* [ ] Sliding Window
* [ ] Linked Lists
* [ ] Trees
* [ ] Graphs
* [ ] Backtracking
* [ ] Dynamic Programming

**Example Approach**

If Trees are weak:

* [ ] Invert Binary Tree
* [ ] Maximum Depth of Binary Tree
* [ ] Validate BST
* [ ] Lowest Common Ancestor
* [ ] Binary Tree Level Order Traversal

**Target:** 4–5 problems

---

### Week 24 — February 15–21

### Mock Interview Week

Complete **3 mock interviews**.

Each session:

* [ ] 5 minutes — Understand the problem
* [ ] 5 minutes — Explain approach
* [ ] 25 minutes — Code
* [ ] 10 minutes — Test/debug
* [ ] 5 minutes — Explain complexity

**Example Problems**

* [ ] Merge Intervals
* [ ] Number of Islands
* [ ] Lowest Common Ancestor
* [ ] Coin Change
* [ ] 3Sum

**Target:** 3 mock interviews

**Folder:** `15-interview-practice/`

---

# March — Final Polish

**February 22 → March 7**

---

### Week 25 — February 22–28

### Blind / Random Problems

No topic labels.

Choose problems randomly.

The goal is to determine:

> "What pattern should I use?"

before thinking about implementation.

**Example Problems**

* [ ] 3Sum
* [ ] Course Schedule
* [ ] Daily Temperatures
* [ ] House Robber
* [ ] Search in Rotated Sorted Array

**Target:** 4–5 problems

---

### Week 26 — March 1–7

### Final Review

Review your most important concepts.

**Core Patterns**

* [ ] Big O
* [ ] Hash Maps
* [ ] Two Pointers
* [ ] Sliding Window
* [ ] Binary Search
* [ ] Linked Lists
* [ ] Stacks
* [ ] BFS
* [ ] DFS
* [ ] Trees
* [ ] Heaps
* [ ] Backtracking
* [ ] Intervals
* [ ] Greedy
* [ ] Dynamic Programming

**Final Problem Set**

Re-solve approximately 10 of your most difficult problems.

* [ ] Re-solve 10 difficult problems without looking at previous solutions
* [ ] Complete 2–3 mock interviews
* [ ] Complete 1 final review of Big O
* [ ] Complete 1 final review of JavaScript data structures
* [ ] Complete 1 final review of common interview patterns

**Target:** 2–3 mock interviews + 10 re-solves

---

# 🔁 Spaced Repetition

Don't solve a problem once and forget it.

Review difficult problems:

* [ ] 1 day later
* [ ] 1 week later
* [ ] 1 month later

The goal is to eventually solve the problem without needing your previous solution.

---

# 📊 DSA Progress Tracker

## September

* [ ] Big O
* [ ] Arrays
* [ ] Hash Maps
* [ ] Two Pointers
* [ ] Sliding Window
* [ ] Linked Lists
* [ ] Stacks
* [ ] Queues

**Target:** ~15 problems

---

## October

* [ ] Binary Search
* [ ] Recursion
* [ ] Sorting
* [ ] Binary Trees
* [ ] BST
* [ ] Heaps

**Target:** ~20 problems

**Cumulative:** ~30–35

---

## November

* [ ] Graph Fundamentals
* [ ] BFS
* [ ] DFS
* [ ] Backtracking

**Target:** ~18 problems

**Cumulative:** ~50–55

---

## December

* [ ] Prefix Sums
* [ ] Intervals
* [ ] Advanced Sliding Window
* [ ] Monotonic Stack
* [ ] Greedy
* [ ] Top K

**Target:** ~20 problems

**Cumulative:** ~70–75

---

## January

* [ ] Dynamic Programming
* [ ] 1D DP
* [ ] 2D DP
* [ ] Advanced Graphs

**Target:** ~18 problems

**Cumulative:** ~90

---

## February

* [ ] Random Problems
* [ ] Medium Problems
* [ ] Weak Areas
* [ ] Mock Interviews

**Target:** ~15 problems

---

## March

* [ ] Random/Blind Problems
* [ ] Final Review
* [ ] Re-solve Difficult Problems
* [ ] Mock Interviews

**Target:** ~8 problems

---

# 🎯 Overall Target

| Month     |   Target |
| --------- | -------: |
| September |      ~15 |
| October   |      ~20 |
| November  |      ~18 |
| December  |      ~20 |
| January   |      ~18 |
| February  |      ~15 |
| March     |       ~8 |
| **Total** | **~110** |

The number is a target, not a requirement.

**Understanding > volume.**

---

# 💻 JavaScript Focus

All solutions in this repository will primarily use JavaScript.

Topics to become comfortable with:

```javascript
// Arrays
const nums = [1, 2, 3];

// Hash Map
const map = new Map();

// Hash Set
const set = new Set();

// Stack
const stack = [];

// Queue
const queue = [];

// Sorting
nums.sort((a, b) => a - b);

// Strings
const chars = [...str];
```

I will also document JavaScript-specific considerations around:

* `Map`
* `Set`
* Arrays
* Objects
* Strings
* Recursion
* Classes
* Linked-list nodes
* Trees
* Heaps / priority queues

---

# 📚 Resources

### Primary Interview Practice

[NeetCode 150](https://neetcode.io/practice/practice/neetcode150?utm_source=chatgpt.com)

The NeetCode 150 currently contains 150 interview problems covering arrays, hashing, two pointers, sliding window, stacks, binary search, linked lists, trees, heaps, graphs, dynamic programming, greedy algorithms, intervals, and more.

### Beginner DSA Reference

[NeetCode DSA for Beginners](https://neetcode.io/courses/dsa-for-beginners/0?utm_source=chatgpt.com)

Useful when I need to step back and review a fundamental concept before attempting interview problems. The course covers arrays, linked lists, recursion, sorting, binary search, trees, backtracking, heaps, hashing, graphs, DP, and bit manipulation.

### Additional Practice

[NeetCode 250](https://neetcode.io/practice/practice/neetcode250?utm_source=chatgpt.com)

Used when additional practice is needed in a particular topic. The NeetCode 250 is designed to be more beginner-friendly and contains 250 problems.

---

# 🏆 Success Criteria

By the end of this roadmap, I want to be able to:

* [ ] Explain Big O time and space complexity
* [ ] Choose the appropriate data structure for a problem
* [ ] Recognize common interview patterns
* [ ] Implement common algorithms in JavaScript
* [ ] Solve most Easy problems independently
* [ ] Solve many Medium problems independently
* [ ] Explain my thought process while solving
* [ ] Explain tradeoffs between approaches
* [ ] Debug my own solutions
* [ ] Complete timed coding interviews
* [ ] Solve unfamiliar problems without immediately looking at solutions

A major milestone will be being able to solve most unfamiliar Medium problems in roughly **20–25 minutes**, which NeetCode identifies as a useful interview-readiness benchmark.

---

# 📝 Problem Documentation Template

Each completed problem should be documented using a consistent format:

````markdown
# Problem Name

## Pattern
Hash Map / Two Pointers / DFS / etc.

## Difficulty
Easy / Medium / Hard

## Problem
Brief description.

## Approach
Explain the approach in your own words.

## Why It Works
Explain the reasoning behind the solution.

## Complexity

Time: O(...)
Space: O(...)

## JavaScript Solution

```javascript
// solution
````

## What I Learned

* Lesson 1
* Lesson 2
* Lesson 3

## Mistakes / Things to Remember

* Mistake I made
* Edge case I missed
* Pattern recognition clue

````

---

# 📈 Progress Philosophy

This repository is a **living study guide**, not just a list of completed LeetCode problems.

The goal is to document:

**Learn → Practice → Make Mistakes → Understand → Re-solve → Explain**

Rather than:

**Watch Solution → Copy Code → Mark Complete**

The most important metric is not the number of green checkmarks.

It's whether I can see a new problem and recognize:

> **"I've seen this pattern before, and I know how to approach it."**

---

# 🚀 Final Goal

By March 2027, this repository should represent six months of consistent DSA practice and serve as both:

1. A personal reference guide for technical interviews
2. A public demonstration of my continued development as a software engineer

**Target completion:** March 7, 2027

**Target problems:** ~100–120

**Primary language:** JavaScript

**Primary goal:** Become confident solving and explaining common software engineering interview problems.
