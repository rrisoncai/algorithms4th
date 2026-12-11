# LeetCode Practice by Type

Practice one problem type at a time with `leetcode-cli` (C++, code in `~/.leetcode/code`).
Claude maintains this file: it updates status and notes after each problem and moves on to the next type when the current one feels solid.

## Workflow

```bash
leetcode pick <id>     # show the problem
leetcode edit <id>     # open it in vim
leetcode test <id>     # run the sample tests
leetcode exec <id>     # submit
```

Status: ⬜ todo · ✅ accepted · 🔁 accepted but redo (slow, hint needed, or a better approach exists) · ⭐ key template problem

## Progress

| # | Type | Solved | Status |
|---|------|--------|--------|
| 1 | [Sliding Window](#1-sliding-window) | 11/22 | IN PROGRESS |
| 2 | [Two Pointers](#2-two-pointers) | 4/11 |  |
| 3 | [Prefix Sum, Difference Array & Hashing](#3-prefix-sum-difference-array-hashing) | 1/9 |  |
| 4 | [Monotonic Stack / Queue](#4-monotonic-stack-queue) | 3/11 |  |
| 5 | [Binary Search](#5-binary-search) | 7/12 |  |
| 6 | [Linked List](#6-linked-list) | 8/13 |  |
| 7 | [Binary Tree](#7-binary-tree) | 11/13 |  |
| 8 | [Backtracking](#8-backtracking) | 6/14 |  |
| 9 | [Heap / Top-K](#9-heap-top-k) | 4/10 |  |
| 10 | [Graph: BFS / DFS / Topological Sort](#10-graph-bfs-dfs-topological-sort) | 6/12 |  |
| 11 | [Union-Find](#11-union-find) | 2/7 |  |
| 12 | [Shortest Paths](#12-shortest-paths) | 0/5 |  |
| 13 | [Greedy & Intervals](#13-greedy-intervals) | 7/10 |  |
| 14 | [Dynamic Programming: 1D](#14-dynamic-programming-1d) | 5/13 |  |
| 15 | [Dynamic Programming: 2D / Strings / State Machine](#15-dynamic-programming-2d-strings-state-machine) | 6/12 |  |
| 16 | [Trie](#16-trie) | 3/5 |  |
| 17 | [Bit Manipulation](#17-bit-manipulation) | 3/6 |  |

## 1. Sliding Window

**Pattern**

- Grow `right` every step; shrink `left` only while the window is invalid.
- Longest valid window: update answer after shrinking. Shortest: update while still valid, inside the shrink loop.
- Count subarrays: `atMost(k) - atMost(k-1)`, or add `right - left + 1` per step.
- Fixed size k: add `nums[right]`, remove `nums[right-k]` once `right >= k`.

**Fixed size**

| Status | ID | Problem | Diff | Date | Notes |
|---|---|---|---|---|---|
| ✅ | 643 | Maximum Average Subarray I | E |  |  |
| ✅ | 1456 | Maximum Number of Vowels in a Substring of Given Length | M |  |  |
| ⬜ | 2090 | K Radius Subarray Averages | M |  |  |
| ⬜ | 438 | Find All Anagrams in a String | M |  |  |
| ⬜ | 567 | Permutation in String | M |  |  |

**Longest valid window**

| Status | ID | Problem | Diff | Date | Notes |
|---|---|---|---|---|---|
| ✅ | 3 | Longest Substring Without Repeating Characters | M |  |  |
| ✅ | 1004 | Max Consecutive Ones III | M | 2026-10-09 | At most k zeros in window. |
| ✅ | 1493 | Longest Subarray of 1's After Deleting One Element | M | 2026-10-09 | At most one zero; answer is len - 1. |
| ✅ | 2024 | Maximize the Confusion of an Exam | M | 2026-10-09 | Same as 1004, run for T and F. |
| ✅ | 1208 | Get Equal Substrings Within Budget | M | 2026-10-09 | Window cost = sum abs(s[i]-t[i]) <= maxCost. |
| ✅ | 904 | Fruit Into Baskets | M | 2026-10-09 | At most 2 distinct -> map of counts, shrink while size > 2. |
| 🔁 | 424 | Longest Repeating Character Replacement | M | 2026-10-10 | Solved by trying each char as target (26 passes). Revisit: single pass with maxFreq. |
| ⬜ | 1695 | Maximum Erasure Value | M |  |  |

**Shortest valid window**

| Status | ID | Problem | Diff | Date | Notes |
|---|---|---|---|---|---|
| ✅ | 209 | Minimum Size Subarray Sum | M |  |  |
| ⬜ | 1234 | Replace the Substring for Balanced String | M |  |  |
| ✅ | 76 | Minimum Window Substring | H |  |  |

**Counting subarrays**

| Status | ID | Problem | Diff | Date | Notes |
|---|---|---|---|---|---|
| ⬜ | 713 | Subarray Product Less Than K | M |  |  |
| ⬜ | 1358 | Number of Substrings Containing All Three Characters | M |  |  |
| ⬜ | 930 | Binary Subarrays With Sum | M |  |  |
| ⬜ | 992 | Subarrays with K Different Integers | H |  |  |

**With monotonic deque**

| Status | ID | Problem | Diff | Date | Notes |
|---|---|---|---|---|---|
| ⬜ | 239 | Sliding Window Maximum | H |  |  |
| ⬜ | 1438 | Longest Continuous Subarray With Absolute Diff Less Than ... | M |  |  |

## 2. Two Pointers

**Pattern**

- Opposite ends on sorted data: move the side that cannot be part of a better answer.
- Same direction (fast/slow): `slow` marks the end of the kept prefix.
- k-Sum: sort, fix the outer index, run 2-pointer inside, skip duplicates.

| Status | ID | Problem | Diff | Date | Notes |
|---|---|---|---|---|---|
| ✅ | 167 | Two Sum II - Input Array Is Sorted | M |  |  |
| ⬜ | 977 | Squares of a Sorted Array | E |  |  |
| ⬜ | 75 | Sort Colors | M |  |  |
| ✅ | 15 | 3Sum | M |  |  |
| ⬜ | 16 | 3Sum Closest | M |  |  |
| ⬜ | 18 | 4Sum | M |  |  |
| ✅ | 11 | Container With Most Water | M |  |  |
| ⬜ | 611 | Valid Triangle Number | M |  |  |
| ⬜ | 881 | Boats to Save People | M |  |  |
| ⬜ | 986 | Interval List Intersections | M |  |  |
| ✅ | 42 | Trapping Rain Water | H |  |  |

## 3. Prefix Sum, Difference Array & Hashing

**Pattern**

- `sum(i..j) = pre[j+1] - pre[i]`. Count subarrays with a target by looking up `pre - target` in a hash map seeded with `{0: 1}`.
- Difference array: `diff[l] += v; diff[r+1] -= v;` then take prefix sums.

| Status | ID | Problem | Diff | Date | Notes |
|---|---|---|---|---|---|
| ⬜ | 303 | Range Sum Query - Immutable | E |  |  |
| ⬜ | 304 | Range Sum Query 2D - Immutable | M |  |  |
| ⬜ | 560 | Subarray Sum Equals K | M |  |  |
| ⬜ | 974 | Subarray Sums Divisible by K | M |  |  |
| ⬜ | 523 | Continuous Subarray Sum | M |  |  |
| ⬜ | 525 | Contiguous Array | M |  |  |
| ⬜ | 1094 | Car Pooling | M |  |  |
| ⬜ | 1109 | Corporate Flight Bookings | M |  |  |
| ✅ | 238 | Product of Array Except Self | M |  |  |

## 4. Monotonic Stack / Queue

**Pattern**

- The stack holds indices whose answer is still unknown; popping an index resolves it.
- Next greater: keep a decreasing stack. Previous/next smaller: keep an increasing stack.
- Deque version: pop expired indices off the front, dominated ones off the back.

| Status | ID | Problem | Diff | Date | Notes |
|---|---|---|---|---|---|
| ✅ | 496 | Next Greater Element I | E |  |  |
| ✅ | 503 | Next Greater Element II | M |  |  |
| ⬜ | 739 | Daily Temperatures | M |  |  |
| ⬜ | 901 | Online Stock Span | M |  |  |
| ⬜ | 402 | Remove K Digits | M |  |  |
| ⬜ | 316 | Remove Duplicate Letters | M |  |  |
| ⬜ | 84 | Largest Rectangle in Histogram | H |  |  |
| ⬜ | 85 | Maximal Rectangle | H |  |  |
| ⬜ | 907 | Sum of Subarray Minimums | M |  |  |
| ✅ | 42 | Trapping Rain Water | H |  |  |
| ⬜ | 862 | Shortest Subarray with Sum at Least K | H |  |  |

## 5. Binary Search

**Pattern**

- Pick one form and stick with it: half-open `[lo, hi)`, `while (lo < hi)`, find the first index where `pred` is true.
- Binary search on the answer: is `check(x)` monotonic? Then search x.

**On arrays**

| Status | ID | Problem | Diff | Date | Notes |
|---|---|---|---|---|---|
| ⬜ | 704 | Binary Search | E |  |  |
| ✅ | 35 | Search Insert Position | E |  |  |
| ✅ | 34 | Find First and Last Position of Element in Sorted Array | M |  |  |
| ✅ | 153 | Find Minimum in Rotated Sorted Array | M |  |  |
| ✅ | 33 | Search in Rotated Sorted Array | M |  |  |
| ✅ | 162 | Find Peak Element | M |  |  |
| ✅ | 74 | Search a 2D Matrix | M |  |  |

**On the answer**

| Status | ID | Problem | Diff | Date | Notes |
|---|---|---|---|---|---|
| ⬜ | 875 | Koko Eating Bananas | M |  |  |
| ⬜ | 1011 | Capacity To Ship Packages Within D Days | M |  |  |
| ⬜ | 1482 | Minimum Number of Days to Make m Bouquets | M |  |  |
| ⬜ | 410 | Split Array Largest Sum | H |  |  |

**Hard**

| Status | ID | Problem | Diff | Date | Notes |
|---|---|---|---|---|---|
| ✅ | 4 | Median of Two Sorted Arrays | H |  |  |

## 6. Linked List

**Pattern**

- A dummy head removes the special case for the head node.
- Fast/slow pointers: find the middle, detect a cycle, find the k-th node from the end.
- Reversal: `prev, cur, next`; draw it on paper first.

| Status | ID | Problem | Diff | Date | Notes |
|---|---|---|---|---|---|
| ⬜ | 206 | Reverse Linked List | E |  |  |
| ✅ | 92 | Reverse Linked List II | M |  |  |
| ✅ | 21 | Merge Two Sorted Lists | E |  |  |
| ✅ | 19 | Remove Nth Node From End of List | M |  |  |
| ✅ | 141 | Linked List Cycle | E |  |  |
| ⬜ | 142 | Linked List Cycle II | M |  |  |
| ⬜ | 160 | Intersection of Two Linked Lists | E |  |  |
| ⬜ | 234 | Palindrome Linked List | E |  |  |
| ⬜ | 143 | Reorder List | M |  |  |
| ✅ | 148 | Sort List | M |  |  |
| ✅ | 23 | Merge k Sorted Lists | H |  |  |
| ✅ | 25 | Reverse Nodes in k-Group | H |  |  |
| ✅ | 146 | LRU Cache | M |  |  |

## 7. Binary Tree

**Pattern**

- Decide what a recursive call returns (height? max path through this node?) and what it updates globally.
- BFS by level: record `q.size()` at the start of each level.

| Status | ID | Problem | Diff | Date | Notes |
|---|---|---|---|---|---|
| ✅ | 104 | Maximum Depth of Binary Tree | E |  |  |
| ✅ | 226 | Invert Binary Tree | E |  |  |
| ✅ | 101 | Symmetric Tree | E |  |  |
| ✅ | 102 | Binary Tree Level Order Traversal | M |  |  |
| ✅ | 199 | Binary Tree Right Side View | M |  |  |
| ✅ | 543 | Diameter of Binary Tree | E |  |  |
| ✅ | 98 | Validate Binary Search Tree | M |  |  |
| ✅ | 230 | Kth Smallest Element in a BST | M |  |  |
| ✅ | 236 | Lowest Common Ancestor of a Binary Tree | M |  |  |
| ✅ | 105 | Construct Binary Tree from Preorder and Inorder Traversal | M |  |  |
| ⬜ | 437 | Path Sum III | M |  |  |
| ✅ | 124 | Binary Tree Maximum Path Sum | H |  |  |
| ⬜ | 297 | Serialize and Deserialize Binary Tree | H |  |  |

## 8. Backtracking

**Pattern**

- choose -> recurse -> un-choose. Subsets/combinations pass a `start` index; permutations use a `used[]` array.
- Dedup: sort, then `if (i > start && a[i] == a[i-1]) continue;`.

| Status | ID | Problem | Diff | Date | Notes |
|---|---|---|---|---|---|
| ⬜ | 78 | Subsets | M |  |  |
| ⬜ | 90 | Subsets II | M |  |  |
| ✅ | 77 | Combinations | M |  |  |
| ✅ | 39 | Combination Sum | M |  |  |
| ⬜ | 40 | Combination Sum II | M |  |  |
| ⬜ | 216 | Combination Sum III | M |  |  |
| ✅ | 46 | Permutations | M |  |  |
| ⬜ | 47 | Permutations II | M |  |  |
| ✅ | 17 | Letter Combinations of a Phone Number | M |  |  |
| ✅ | 22 | Generate Parentheses | M |  |  |
| ✅ | 79 | Word Search | M |  |  |
| ⬜ | 131 | Palindrome Partitioning | M |  |  |
| ⬜ | 51 | N-Queens | H |  |  |
| ⬜ | 37 | Sudoku Solver | H |  |  |

## 9. Heap / Top-K

**Pattern**

- Top-K largest: min-heap of size K. Two heaps for a running median.
- Merge K sorted streams: heap of (value, stream id).

| Status | ID | Problem | Diff | Date | Notes |
|---|---|---|---|---|---|
| ✅ | 215 | Kth Largest Element in an Array | M |  |  |
| ⬜ | 347 | Top K Frequent Elements | M |  |  |
| ⬜ | 692 | Top K Frequent Words | M |  |  |
| ⬜ | 973 | K Closest Points to Origin | M |  |  |
| ⬜ | 1046 | Last Stone Weight | E |  |  |
| ⬜ | 378 | Kth Smallest Element in a Sorted Matrix | M |  |  |
| ✅ | 373 | Find K Pairs with Smallest Sums | M |  |  |
| ⬜ | 621 | Task Scheduler | M |  |  |
| ✅ | 295 | Find Median from Data Stream | H |  |  |
| ✅ | 502 | IPO | H |  |  |

## 10. Graph: BFS / DFS / Topological Sort

**Pattern**

- Grid: iterate over 4 directions, mark cells visited when you enqueue them, not when you dequeue.
- Multi-source BFS: push every source first.
- Topological sort: Kahn's algorithm (in-degree queue), or DFS with 3 colors.

| Status | ID | Problem | Diff | Date | Notes |
|---|---|---|---|---|---|
| ✅ | 200 | Number of Islands | M |  |  |
| ⬜ | 695 | Max Area of Island | M |  |  |
| ✅ | 130 | Surrounded Regions | M |  |  |
| ⬜ | 994 | Rotting Oranges | M |  |  |
| ⬜ | 417 | Pacific Atlantic Water Flow | M |  |  |
| ✅ | 133 | Clone Graph | M |  |  |
| ⬜ | 785 | Is Graph Bipartite? | M |  |  |
| ✅ | 207 | Course Schedule | M |  |  |
| ✅ | 210 | Course Schedule II | M |  |  |
| ⬜ | 1091 | Shortest Path in Binary Matrix | M |  |  |
| ✅ | 127 | Word Ladder | H |  |  |
| ⬜ | 329 | Longest Increasing Path in a Matrix | H |  |  |

## 11. Union-Find

**Pattern**

- Use path compression plus union by size/rank. Your library has a version in `include/algorithms4th/UnionFind.hpp`.
- Weighted union-find for ratio problems (399).

| Status | ID | Problem | Diff | Date | Notes |
|---|---|---|---|---|---|
| ⬜ | 547 | Number of Provinces | M |  |  |
| ⬜ | 684 | Redundant Connection | M |  |  |
| ⬜ | 990 | Satisfiability of Equality Equations | M |  |  |
| ⬜ | 1319 | Number of Operations to Make Network Connected | M |  |  |
| ⬜ | 721 | Accounts Merge | M |  |  |
| ✅ | 399 | Evaluate Division | M |  |  |
| ✅ | 1584 | Min Cost to Connect All Points | M |  |  |

## 12. Shortest Paths

**Pattern**

- Dijkstra: `(dist, node)` min-heap; skip an entry if `d > dist[node]`.
- Bellman-Ford / BFS by layers when the number of edges is limited (787).

| Status | ID | Problem | Diff | Date | Notes |
|---|---|---|---|---|---|
| ⬜ | 743 | Network Delay Time | M |  |  |
| ⬜ | 1631 | Path With Minimum Effort | M |  |  |
| ⬜ | 1514 | Path with Maximum Probability | M |  |  |
| ⬜ | 787 | Cheapest Flights Within K Stops | M |  |  |
| ⬜ | 1976 | Number of Ways to Arrive at Destination | M |  |  |

## 13. Greedy & Intervals

**Pattern**

- Intervals: sort by start to merge; sort by end to pick the most non-overlapping intervals.
- Prove the greedy choice with an exchange argument before you code it.

| Status | ID | Problem | Diff | Date | Notes |
|---|---|---|---|---|---|
| ✅ | 55 | Jump Game | M |  |  |
| ✅ | 45 | Jump Game II | M |  |  |
| ✅ | 134 | Gas Station | M |  |  |
| ⬜ | 763 | Partition Labels | M |  |  |
| ✅ | 56 | Merge Intervals | M |  |  |
| ✅ | 57 | Insert Interval | M |  |  |
| ⬜ | 435 | Non-overlapping Intervals | M |  |  |
| ✅ | 452 | Minimum Number of Arrows to Burst Balloons | M |  |  |
| ⬜ | 846 | Hand of Straights | M |  |  |
| ✅ | 135 | Candy | H |  |  |

## 14. Dynamic Programming: 1D

**Pattern**

- Define `dp[i]` in words first, then write the transition, the base case, and the iteration order.
- Knapsack: 0/1 iterates capacity backwards; unbounded iterates it forwards. Iterate items in the outer loop to count combinations, capacity in the outer loop to count permutations.

| Status | ID | Problem | Diff | Date | Notes |
|---|---|---|---|---|---|
| ✅ | 70 | Climbing Stairs | E |  |  |
| ✅ | 198 | House Robber | M |  |  |
| ⬜ | 213 | House Robber II | M |  |  |
| ⬜ | 91 | Decode Ways | M |  |  |
| ✅ | 139 | Word Break | M |  |  |
| ✅ | 322 | Coin Change | M |  |  |
| ⬜ | 518 | Coin Change II | M |  |  |
| ⬜ | 377 | Combination Sum IV | M |  |  |
| ⬜ | 279 | Perfect Squares | M |  |  |
| ✅ | 300 | Longest Increasing Subsequence | M |  |  |
| ⬜ | 152 | Maximum Product Subarray | M |  |  |
| ⬜ | 416 | Partition Equal Subset Sum | M |  |  |
| ⬜ | 494 | Target Sum | M |  |  |

## 15. Dynamic Programming: 2D / Strings / State Machine

**Pattern**

- Two strings: `dp[i][j]` over prefixes `s[0..i)` and `t[0..j)`.
- Interval DP: iterate by length. State machine (stocks): hold / not hold / cooldown.

| Status | ID | Problem | Diff | Date | Notes |
|---|---|---|---|---|---|
| ⬜ | 62 | Unique Paths | M |  |  |
| ✅ | 64 | Minimum Path Sum | M |  |  |
| ✅ | 221 | Maximal Square | M |  |  |
| ⬜ | 1143 | Longest Common Subsequence | M |  |  |
| ✅ | 72 | Edit Distance | M |  |  |
| ✅ | 97 | Interleaving String | M |  |  |
| ⬜ | 115 | Distinct Subsequences | H |  |  |
| ✅ | 5 | Longest Palindromic Substring | M |  |  |
| ⬜ | 647 | Palindromic Substrings | M |  |  |
| ⬜ | 516 | Longest Palindromic Subsequence | M |  |  |
| ⬜ | 309 | Best Time to Buy and Sell Stock with Cooldown | M |  |  |
| ✅ | 188 | Best Time to Buy and Sell Stock IV | H |  |  |

## 16. Trie

**Pattern**

- A node is `children[26]` plus an `end` flag. A bitwise trie solves max-XOR problems.

| Status | ID | Problem | Diff | Date | Notes |
|---|---|---|---|---|---|
| ✅ | 208 | Implement Trie (Prefix Tree) | M |  |  |
| ✅ | 211 | Design Add and Search Words Data Structure | M |  |  |
| ⬜ | 648 | Replace Words | M |  |  |
| ✅ | 212 | Word Search II | H |  |  |
| ⬜ | 421 | Maximum XOR of Two Numbers in an Array | M |  |  |

## 17. Bit Manipulation

**Pattern**

- `x & (x-1)` clears the lowest set bit; `x & -x` isolates it. XOR cancels pairs.

| Status | ID | Problem | Diff | Date | Notes |
|---|---|---|---|---|---|
| ✅ | 136 | Single Number | E |  |  |
| ✅ | 137 | Single Number II | M |  |  |
| ⬜ | 260 | Single Number III | M |  |  |
| ⬜ | 338 | Counting Bits | E |  |  |
| ✅ | 190 | Reverse Bits | E |  |  |
| ⬜ | 371 | Sum of Two Integers | M |  |  |

## Session Log

- 2026-10-09–10: Sliding window, longest-valid-window group: 904, 1004, 1208, 1493, 2024, 424.
  All of them use the "at most k bad elements in the window" invariant.
