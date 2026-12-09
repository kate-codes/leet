# LeetCode Prep

Three curated interview-prep problem sets, each stored as an ordered checklist plus one
markdown file per problem (description, examples, constraints, and worked solutions in
Python3/Java/C++/C#).

Blind 75 and Grind 75 were created by [Yangshun Tay](https://github.com/yangshun), an
ex-Meta engineer and author of the
[Tech Interview Handbook](https://www.techinterviewhandbook.org/). NeetCode 150 was
created by NeetCode (Navdeep Singh) as a larger, more comprehensive successor to Blind 75.
These folders are just a local, offline copy of each curation, not a replacement for either.

- **[blind75/](blind75/README.md)** — the original, fixed 75-problem Blind 75 list,
  grouped by data structure/algorithm category.
- **[grind75/](grind75/README.md)** — the default 75-problem Grind 75 plan (same author,
  newer and customizable), grouped into its 8 study weeks.
- **[neetcode150/](neetcode150/README.md)** — the 150-problem NeetCode 150 list, grouped
  into its 18 patterns. A strict superset of Blind 75 plus ~75 more problems rounding out
  patterns Blind 75 only lightly covers.

## Overlap between the three lists

Across all three lists there are **167 unique problems**. The headline fact: **NeetCode
150 contains every single Blind 75 problem** (75/75) and 58 of Grind 75's 75 problems — so
Blind 75 and Grind 75 are each almost entirely "inside" NeetCode 150, just reached by a
different path. Breaking the 167 down by exactly which list(s) each problem belongs to:

| Belongs to | Count |
|---|---|
| All three lists | 40 |
| Blind 75 + NeetCode 150 only | 35 |
| Grind 75 + NeetCode 150 only | 18 |
| NeetCode 150 only | 57 |
| Grind 75 only | 17 |
| Blind 75 only | 0 |
| Blind 75 + Grind 75 only (not in NeetCode 150) | 0 |

The last two rows being zero is just a restatement of the headline fact: every Blind 75
problem is in NeetCode 150, so there's no way for a problem to be "Blind 75 only" or
"Blind 75 + Grind 75 but not NeetCode 150".

For a filterable, sortable version of the tables below (search by title, filter by
list/category, click column headers to sort), open **[index.html](index.html)** in a
browser — GitHub/VSCode markdown previews can't run the JS a real filter needs, so this
static table is the reference copy and `index.html` is the interactive one.

### In all three lists (40)

| NeetCode 150 # | Blind 75 # | Grind 75 # | Problem | Category |
|---|---|---|---|---|
| [1](neetcode150/001-contains-duplicate.md) | [3](blind75/03-contains-duplicate.md) | [24](grind75/24-contains-duplicate.md) | Contains Duplicate | Array |
| [2](neetcode150/002-valid-anagram.md) | [53](blind75/53-valid-anagram.md) | [7](grind75/07-valid-anagram.md) | Valid Anagram | String |
| [3](neetcode150/003-two-sum.md) | [1](blind75/01-two-sum.md) | [1](grind75/01-two-sum.md) | Two Sum | Array |
| [6](neetcode150/006-product-of-array-except-self.md) | [4](blind75/04-product-of-array-except-self.md) | [37](grind75/37-product-of-array-except-self.md) | Product of Array Except Self | Array |
| [10](neetcode150/010-valid-palindrome.md) | [56](blind75/56-valid-palindrome.md) | [5](grind75/05-valid-palindrome.md) | Valid Palindrome | String |
| [12](neetcode150/012-3sum.md) | [9](blind75/09-3sum.md) | [30](grind75/30-3sum.md) | 3Sum | Array |
| [13](neetcode150/013-container-with-most-water.md) | [10](blind75/10-container-with-most-water.md) | [59](grind75/59-container-with-most-water.md) | Container With Most Water | Array |
| [15](neetcode150/015-best-time-to-buy-and-sell-stock.md) | [2](blind75/02-best-time-to-buy-and-sell-stock.md) | [4](grind75/04-best-time-to-buy-and-sell-stock.md) | Best Time to Buy and Sell Stock | Array |
| [16](neetcode150/016-longest-substring-without-repeating-characters.md) | [50](blind75/50-longest-substring-without-repeating-characters.md) | [29](grind75/29-longest-substring-without-repeating-characters.md) | Longest Substring Without Repeating Characters | String |
| [19](neetcode150/019-minimum-window-substring.md) | [52](blind75/52-minimum-window-substring.md) | [67](grind75/67-minimum-window-substring.md) | Minimum Window Substring | String |
| [21](neetcode150/021-valid-parentheses.md) | [55](blind75/55-valid-parentheses.md) | [2](grind75/02-valid-parentheses.md) | Valid Parentheses | String |
| [32](neetcode150/032-search-in-rotated-sorted-array.md) | [8](blind75/08-search-in-rotated-sorted-array.md) | [42](grind75/42-search-in-rotated-sorted-array.md) | Search in Rotated Sorted Array | Array |
| [35](neetcode150/035-reverse-linked-list.md) | [40](blind75/40-reverse-linked-list.md) | [18](grind75/18-reverse-linked-list.md) | Reverse Linked List | Linked List |
| [36](neetcode150/036-merge-two-sorted-lists.md) | [42](blind75/42-merge-two-sorted-lists.md) | [3](grind75/03-merge-two-sorted-lists.md) | Merge Two Sorted Lists | Linked List |
| [41](neetcode150/041-linked-list-cycle.md) | [41](blind75/41-linked-list-cycle.md) | [12](grind75/12-linked-list-cycle.md) | Linked List Cycle | Linked List |
| [44](neetcode150/044-merge-k-sorted-lists.md) | [43](blind75/43-merge-k-sorted-lists.md) | [74](grind75/74-merge-k-sorted-lists.md) | Merge k Sorted Lists | Linked List |
| [46](neetcode150/046-invert-binary-tree.md) | [62](blind75/62-invert-binary-tree.md) | [6](grind75/06-invert-binary-tree.md) | Invert Binary Tree | Tree |
| [47](neetcode150/047-maximum-depth-of-binary-tree.md) | [60](blind75/60-maximum-depth-of-binary-tree.md) | [23](grind75/23-maximum-depth-of-binary-tree.md) | Maximum Depth of Binary Tree | Tree |
| [52](neetcode150/052-lowest-common-ancestor-of-a-binary-search-tree.md) | [70](blind75/70-lowest-common-ancestor-of-a-binary-search-tree.md) | [10](grind75/10-lowest-common-ancestor-of-a-binary-search-tree.md) | Lowest Common Ancestor of a Binary Search Tree | Tree |
| [53](neetcode150/053-binary-tree-level-order-traversal.md) | [64](blind75/64-binary-tree-level-order-traversal.md) | [31](grind75/31-binary-tree-level-order-traversal.md) | Binary Tree Level Order Traversal | Tree |
| [56](neetcode150/056-validate-binary-search-tree.md) | [68](blind75/68-validate-binary-search-tree.md) | [39](grind75/39-validate-binary-search-tree.md) | Validate Binary Search Tree | Tree |
| [57](neetcode150/057-kth-smallest-element-in-a-bst.md) | [69](blind75/69-kth-smallest-element-in-a-bst.md) | [66](grind75/66-kth-smallest-element-in-a-bst.md) | Kth Smallest Element in a BST | Tree |
| [58](neetcode150/058-construct-binary-tree-from-preorder-and-inorder-traversal.md) | [67](blind75/67-construct-binary-tree-from-preorder-and-inorder-traversal.md) | [58](grind75/58-construct-binary-tree-from-preorder-and-inorder-traversal.md) | Construct Binary Tree from Preorder and Inorder Traversal | Tree |
| [60](neetcode150/060-serialize-and-deserialize-binary-tree.md) | [65](blind75/65-serialize-and-deserialize-binary-tree.md) | [68](grind75/68-serialize-and-deserialize-binary-tree.md) | Serialize and Deserialize Binary Tree | Tree |
| [61](neetcode150/061-implement-trie-prefix-tree.md) | [71](blind75/71-implement-trie-prefix-tree.md) | [35](grind75/35-implement-trie-prefix-tree.md) | Implement Trie (Prefix Tree) | Tree |
| [70](neetcode150/070-find-median-from-data-stream.md) | [75](blind75/75-find-median-from-data-stream.md) | [70](grind75/70-find-median-from-data-stream.md) | Find Median from Data Stream | Heap |
| [72](neetcode150/072-combination-sum.md) | [21](blind75/21-combination-sum.md) | [43](grind75/43-combination-sum.md) | Combination Sum | Dynamic Programming |
| [76](neetcode150/076-word-search.md) | [49](blind75/49-word-search.md) | [61](grind75/61-word-search.md) | Word Search | Matrix |
| [80](neetcode150/080-number-of-islands.md) | [30](blind75/30-number-of-islands.md) | [40](grind75/40-number-of-islands.md) | Number of Islands | Graph |
| [81](neetcode150/081-clone-graph.md) | [27](blind75/27-clone-graph.md) | [32](grind75/32-clone-graph.md) | Clone Graph | Graph |
| [87](neetcode150/087-course-schedule.md) | [28](blind75/28-course-schedule.md) | [34](grind75/34-course-schedule.md) | Course Schedule | Graph |
| [99](neetcode150/099-climbing-stairs.md) | [16](blind75/16-climbing-stairs.md) | [16](grind75/16-climbing-stairs.md) | Climbing Stairs | Dynamic Programming |
| [103](neetcode150/103-longest-palindromic-substring.md) | [57](blind75/57-longest-palindromic-substring.md) | [56](grind75/56-longest-palindromic-substring.md) | Longest Palindromic Substring | String |
| [106](neetcode150/106-coin-change.md) | [17](blind75/17-coin-change.md) | [36](grind75/36-coin-change.md) | Coin Change | Dynamic Programming |
| [108](neetcode150/108-word-break.md) | [20](blind75/20-word-break.md) | [50](grind75/50-word-break.md) | Word Break | Dynamic Programming |
| [111](neetcode150/111-unique-paths.md) | [25](blind75/25-unique-paths.md) | [57](grind75/57-unique-paths.md) | Unique Paths | Dynamic Programming |
| [122](neetcode150/122-maximum-subarray.md) | [5](blind75/05-maximum-subarray.md) | [25](grind75/25-maximum-subarray.md) | Maximum Subarray | Array |
| [130](neetcode150/130-insert-interval.md) | [35](blind75/35-insert-interval.md) | [26](grind75/26-insert-interval.md) | Insert Interval | Interval |
| [131](neetcode150/131-merge-intervals.md) | [36](blind75/36-merge-intervals.md) | [45](grind75/45-merge-intervals.md) | Merge Intervals | Interval |
| [137](neetcode150/137-spiral-matrix.md) | [47](blind75/47-spiral-matrix.md) | [53](grind75/53-spiral-matrix.md) | Spiral Matrix | Matrix |

### Blind 75 + NeetCode 150 only (35)

| NeetCode 150 # | Blind 75 # | Problem | Category |
|---|---|---|---|
| [4](neetcode150/004-group-anagrams.md) | [54](blind75/54-group-anagrams.md) | Group Anagrams | String |
| [5](neetcode150/005-top-k-frequent-elements.md) | [74](blind75/74-top-k-frequent-elements.md) | Top K Frequent Elements | Heap |
| [8](neetcode150/008-encode-and-decode-strings.md) | [59](blind75/59-encode-and-decode-strings.md) | Encode and Decode Strings | String |
| [9](neetcode150/009-longest-consecutive-sequence.md) | [31](blind75/31-longest-consecutive-sequence.md) | Longest Consecutive Sequence | Graph |
| [17](neetcode150/017-longest-repeating-character-replacement.md) | [51](blind75/51-longest-repeating-character-replacement.md) | Longest Repeating Character Replacement | String |
| [31](neetcode150/031-find-minimum-in-rotated-sorted-array.md) | [7](blind75/07-find-minimum-in-rotated-sorted-array.md) | Find Minimum in Rotated Sorted Array | Array |
| [37](neetcode150/037-reorder-list.md) | [45](blind75/45-reorder-list.md) | Reorder List | Linked List |
| [38](neetcode150/038-remove-nth-node-from-end-of-list.md) | [44](blind75/44-remove-nth-node-from-end-of-list.md) | Remove Nth Node From End of List | Linked List |
| [50](neetcode150/050-same-tree.md) | [61](blind75/61-same-tree.md) | Same Tree | Tree |
| [51](neetcode150/051-subtree-of-another-tree.md) | [66](blind75/66-subtree-of-another-tree.md) | Subtree of Another Tree | Tree |
| [59](neetcode150/059-binary-tree-maximum-path-sum.md) | [63](blind75/63-binary-tree-maximum-path-sum.md) | Binary Tree Maximum Path Sum | Tree |
| [62](neetcode150/062-design-add-and-search-words-data-structure.md) | [72](blind75/72-design-add-and-search-words-data-structure.md) | Design Add and Search Words Data Structure | Tree |
| [63](neetcode150/063-word-search-ii.md) | [73](blind75/73-word-search-ii.md) | Word Search II | Tree |
| [83](neetcode150/083-pacific-atlantic-water-flow.md) | [29](blind75/29-pacific-atlantic-water-flow.md) | Pacific Atlantic Water Flow | Graph |
| [90](neetcode150/090-number-of-connected-components-in-an-undirected-graph.md) | [34](blind75/34-number-of-connected-components-in-an-undirected-graph.md) | Number of Connected Components in an Undirected Graph | Graph |
| [91](neetcode150/091-graph-valid-tree.md) | [33](blind75/33-graph-valid-tree.md) | Graph Valid Tree | Graph |
| [97](neetcode150/097-alien-dictionary.md) | [32](blind75/32-alien-dictionary.md) | Alien Dictionary | Graph |
| [101](neetcode150/101-house-robber.md) | [22](blind75/22-house-robber.md) | House Robber | Dynamic Programming |
| [102](neetcode150/102-house-robber-ii.md) | [23](blind75/23-house-robber-ii.md) | House Robber II | Dynamic Programming |
| [104](neetcode150/104-palindromic-substrings.md) | [58](blind75/58-palindromic-substrings.md) | Palindromic Substrings | String |
| [105](neetcode150/105-decode-ways.md) | [24](blind75/24-decode-ways.md) | Decode Ways | Dynamic Programming |
| [107](neetcode150/107-maximum-product-subarray.md) | [6](blind75/06-maximum-product-subarray.md) | Maximum Product Subarray | Array |
| [109](neetcode150/109-longest-increasing-subsequence.md) | [18](blind75/18-longest-increasing-subsequence.md) | Longest Increasing Subsequence | Dynamic Programming |
| [112](neetcode150/112-longest-common-subsequence.md) | [19](blind75/19-longest-common-subsequence.md) | Longest Common Subsequence | Dynamic Programming |
| [123](neetcode150/123-jump-game.md) | [26](blind75/26-jump-game.md) | Jump Game | Dynamic Programming |
| [132](neetcode150/132-non-overlapping-intervals.md) | [37](blind75/37-non-overlapping-intervals.md) | Non-overlapping Intervals | Interval |
| [133](neetcode150/133-meeting-rooms.md) | [38](blind75/38-meeting-rooms.md) | Meeting Rooms | Interval |
| [134](neetcode150/134-meeting-rooms-ii.md) | [39](blind75/39-meeting-rooms-ii.md) | Meeting Rooms II | Interval |
| [136](neetcode150/136-rotate-image.md) | [48](blind75/48-rotate-image.md) | Rotate Image | Matrix |
| [138](neetcode150/138-set-matrix-zeroes.md) | [46](blind75/46-set-matrix-zeroes.md) | Set Matrix Zeroes | Matrix |
| [145](neetcode150/145-number-of-1-bits.md) | [12](blind75/12-number-of-1-bits.md) | Number of 1 Bits | Binary |
| [146](neetcode150/146-counting-bits.md) | [13](blind75/13-counting-bits.md) | Counting Bits | Binary |
| [147](neetcode150/147-reverse-bits.md) | [15](blind75/15-reverse-bits.md) | Reverse Bits | Binary |
| [148](neetcode150/148-missing-number.md) | [14](blind75/14-missing-number.md) | Missing Number | Binary |
| [149](neetcode150/149-sum-of-two-integers.md) | [11](blind75/11-sum-of-two-integers.md) | Sum of Two Integers | Binary |

### Grind 75 + NeetCode 150 only (18)

| NeetCode 150 # | Grind 75 # | Problem | Category |
|---|---|---|---|
| [14](neetcode150/014-trapping-rain-water.md) | [69](grind75/69-trapping-rain-water.md) | Trapping Rain Water | Stack |
| [22](neetcode150/022-min-stack.md) | [38](grind75/38-min-stack.md) | Min Stack | Stack |
| [23](neetcode150/023-evaluate-reverse-polish-notation.md) | [33](grind75/33-evaluate-reverse-polish-notation.md) | Evaluate Reverse Polish Notation | Stack |
| [27](neetcode150/027-largest-rectangle-in-histogram.md) | [75](grind75/75-largest-rectangle-in-histogram.md) | Largest Rectangle in Histogram | Stack |
| [28](neetcode150/028-binary-search.md) | [8](grind75/08-binary-search.md) | Binary Search | Binary Search |
| [33](neetcode150/033-time-based-key-value-store.md) | [47](grind75/47-time-based-key-value-store.md) | Time Based Key-Value Store | Binary Search |
| [43](neetcode150/043-lru-cache.md) | [65](grind75/65-lru-cache.md) | LRU Cache | Linked List |
| [48](neetcode150/048-diameter-of-binary-tree.md) | [21](grind75/21-diameter-of-binary-tree.md) | Diameter of Binary Tree | Binary Tree |
| [49](neetcode150/049-balanced-binary-tree.md) | [11](grind75/11-balanced-binary-tree.md) | Balanced Binary Tree | Binary Tree |
| [54](neetcode150/054-binary-tree-right-side-view.md) | [55](grind75/55-binary-tree-right-side-view.md) | Binary Tree Right Side View | Binary Tree |
| [66](neetcode150/066-k-closest-points-to-origin.md) | [28](grind75/28-k-closest-points-to-origin.md) | K Closest Points to Origin | Heap |
| [68](neetcode150/068-task-scheduler.md) | [64](grind75/64-task-scheduler.md) | Task Scheduler | Heap |
| [71](neetcode150/071-subsets.md) | [54](grind75/54-subsets.md) | Subsets | Recursion |
| [73](neetcode150/073-permutations.md) | [44](grind75/44-permutations.md) | Permutations | Recursion |
| [78](neetcode150/078-letter-combinations-of-a-phone-number.md) | [60](grind75/60-letter-combinations-of-a-phone-number.md) | Letter Combinations of a Phone Number | Recursion |
| [85](neetcode150/085-rotting-oranges.md) | [41](grind75/41-rotting-oranges.md) | Rotting Oranges | Graph |
| [92](neetcode150/092-word-ladder.md) | [71](grind75/71-word-ladder.md) | Word Ladder | Graph |
| [110](neetcode150/110-partition-equal-subset-sum.md) | [51](grind75/51-partition-equal-subset-sum.md) | Partition Equal Subset Sum | Dynamic Programming |

### Grind 75 only (17)

These are the Grind 75 problems that didn't make it into Blind 75 *or* NeetCode 150 —
Grind 75's own quirky additions (binary search basics, a few design/graph problems not on
NeetCode's roadmap).

- [Flood Fill](grind75/09-flood-fill.md) (#9) — Graph
- [Implement Queue using Stacks](grind75/13-implement-queue-using-stacks.md) (#13) — Stack
- [First Bad Version](grind75/14-first-bad-version.md) (#14) — Binary Search
- [Ransom Note](grind75/15-ransom-note.md) (#15) — Hash Table
- [Longest Palindrome](grind75/17-longest-palindrome.md) (#17) — String
- [Majority Element](grind75/19-majority-element.md) (#19) — Array
- [Add Binary](grind75/20-add-binary.md) (#20) — Binary
- [Middle of the Linked List](grind75/22-middle-of-the-linked-list.md) (#22) — Linked List
- [01 Matrix](grind75/27-01-matrix.md) (#27) — Graph
- [Lowest Common Ancestor of a Binary Tree](grind75/46-lowest-common-ancestor-of-a-binary-tree.md) (#46) — Binary Tree
- [Accounts Merge](grind75/48-accounts-merge.md) (#48) — Graph
- [Sort Colors](grind75/49-sort-colors.md) (#49) — Array
- [String to Integer (atoi)](grind75/52-string-to-integer-atoi.md) (#52) — String
- [Find All Anagrams in a String](grind75/62-find-all-anagrams-in-a-string.md) (#62) — String
- [Minimum Height Trees](grind75/63-minimum-height-trees.md) (#63) — Graph
- [Basic Calculator](grind75/72-basic-calculator.md) (#72) — Stack
- [Maximum Profit in Job Scheduling](grind75/73-maximum-profit-in-job-scheduling.md) (#73) — Binary Search

### NeetCode 150 only (57)

These are the problems NeetCode added that never appeared in Blind 75 or Grind 75 —
mostly the problems rounding out Advanced Graphs, 2-D Dynamic Programming, Greedy, and a
deeper Heap/Backtracking set.

- [Valid Sudoku](neetcode150/007-valid-sudoku.md) (#7) — Arrays & Hashing
- [Two Sum II - Input Array Is Sorted](neetcode150/011-two-sum-ii-input-array-is-sorted.md) (#11) — Two Pointers
- [Permutation in String](neetcode150/018-permutation-in-string.md) (#18) — Sliding Window
- [Sliding Window Maximum](neetcode150/020-sliding-window-maximum.md) (#20) — Sliding Window
- [Generate Parentheses](neetcode150/024-generate-parentheses.md) (#24) — Stack
- [Daily Temperatures](neetcode150/025-daily-temperatures.md) (#25) — Stack
- [Car Fleet](neetcode150/026-car-fleet.md) (#26) — Stack
- [Search a 2D Matrix](neetcode150/029-search-a-2d-matrix.md) (#29) — Binary Search
- [Koko Eating Bananas](neetcode150/030-koko-eating-bananas.md) (#30) — Binary Search
- [Median of Two Sorted Arrays](neetcode150/034-median-of-two-sorted-arrays.md) (#34) — Binary Search
- [Copy List with Random Pointer](neetcode150/039-copy-list-with-random-pointer.md) (#39) — Linked List
- [Add Two Numbers](neetcode150/040-add-two-numbers.md) (#40) — Linked List
- [Find the Duplicate Number](neetcode150/042-find-the-duplicate-number.md) (#42) — Linked List
- [Reverse Nodes in k-Group](neetcode150/045-reverse-nodes-in-k-group.md) (#45) — Linked List
- [Count Good Nodes in Binary Tree](neetcode150/055-count-good-nodes-in-binary-tree.md) (#55) — Trees
- [Kth Largest Element in a Stream](neetcode150/064-kth-largest-element-in-a-stream.md) (#64) — Heap / Priority Queue
- [Last Stone Weight](neetcode150/065-last-stone-weight.md) (#65) — Heap / Priority Queue
- [Kth Largest Element in an Array](neetcode150/067-kth-largest-element-in-an-array.md) (#67) — Heap / Priority Queue
- [Design Twitter](neetcode150/069-design-twitter.md) (#69) — Heap / Priority Queue
- [Subsets II](neetcode150/074-subsets-ii.md) (#74) — Backtracking
- [Combination Sum II](neetcode150/075-combination-sum-ii.md) (#75) — Backtracking
- [Palindrome Partitioning](neetcode150/077-palindrome-partitioning.md) (#77) — Backtracking
- [N-Queens](neetcode150/079-n-queens.md) (#79) — Backtracking
- [Max Area of Island](neetcode150/082-max-area-of-island.md) (#82) — Graphs
- [Surrounded Regions](neetcode150/084-surrounded-regions.md) (#84) — Graphs
- [Walls and Gates](neetcode150/086-walls-and-gates.md) (#86) — Graphs
- [Course Schedule II](neetcode150/088-course-schedule-ii.md) (#88) — Graphs
- [Redundant Connection](neetcode150/089-redundant-connection.md) (#89) — Graphs
- [Reconstruct Itinerary](neetcode150/093-reconstruct-itinerary.md) (#93) — Advanced Graphs
- [Min Cost to Connect All Points](neetcode150/094-min-cost-to-connect-all-points.md) (#94) — Advanced Graphs
- [Network Delay Time](neetcode150/095-network-delay-time.md) (#95) — Advanced Graphs
- [Swim in Rising Water](neetcode150/096-swim-in-rising-water.md) (#96) — Advanced Graphs
- [Cheapest Flights Within K Stops](neetcode150/098-cheapest-flights-within-k-stops.md) (#98) — Advanced Graphs
- [Min Cost Climbing Stairs](neetcode150/100-min-cost-climbing-stairs.md) (#100) — 1-D Dynamic Programming
- [Best Time to Buy and Sell Stock with Cooldown](neetcode150/113-best-time-to-buy-and-sell-stock-with-cooldown.md) (#113) — 2-D Dynamic Programming
- [Coin Change II](neetcode150/114-coin-change-ii.md) (#114) — 2-D Dynamic Programming
- [Target Sum](neetcode150/115-target-sum.md) (#115) — 2-D Dynamic Programming
- [Interleaving String](neetcode150/116-interleaving-string.md) (#116) — 2-D Dynamic Programming
- [Longest Increasing Path in a Matrix](neetcode150/117-longest-increasing-path-in-a-matrix.md) (#117) — 2-D Dynamic Programming
- [Distinct Subsequences](neetcode150/118-distinct-subsequences.md) (#118) — 2-D Dynamic Programming
- [Edit Distance](neetcode150/119-edit-distance.md) (#119) — 2-D Dynamic Programming
- [Burst Balloons](neetcode150/120-burst-balloons.md) (#120) — 2-D Dynamic Programming
- [Regular Expression Matching](neetcode150/121-regular-expression-matching.md) (#121) — 2-D Dynamic Programming
- [Jump Game II](neetcode150/124-jump-game-ii.md) (#124) — Greedy
- [Gas Station](neetcode150/125-gas-station.md) (#125) — Greedy
- [Hand of Straights](neetcode150/126-hand-of-straights.md) (#126) — Greedy
- [Merge Triplets to Form Target Triplet](neetcode150/127-merge-triplets-to-form-target-triplet.md) (#127) — Greedy
- [Partition Labels](neetcode150/128-partition-labels.md) (#128) — Greedy
- [Valid Parenthesis String](neetcode150/129-valid-parenthesis-string.md) (#129) — Greedy
- [Minimum Interval to Include Each Query](neetcode150/135-minimum-interval-to-include-each-query.md) (#135) — Intervals
- [Happy Number](neetcode150/139-happy-number.md) (#139) — Math & Geometry
- [Plus One](neetcode150/140-plus-one.md) (#140) — Math & Geometry
- [Pow(x, n)](neetcode150/141-powx-n.md) (#141) — Math & Geometry
- [Multiply Strings](neetcode150/142-multiply-strings.md) (#142) — Math & Geometry
- [Detect Squares](neetcode150/143-detect-squares.md) (#143) — Math & Geometry
- [Single Number](neetcode150/144-single-number.md) (#144) — Bit Manipulation
- [Reverse Integer](neetcode150/150-reverse-integer.md) (#150) — Bit Manipulation

### Notable patterns

- NeetCode 150 is a strict superset of Blind 75 (all 75/75) but not of Grind 75 — Grind 75
  has 17 problems (mostly binary-search/design basics) that NeetCode's roadmap skips
  entirely.
- Easy classics shared across lists sit at very different positions depending on how each
  list is ordered: e.g. **Valid Parentheses** is #55 in Blind 75 (ordered by category), #2
  in Grind 75 (ordered by study difficulty/week), and #21 in NeetCode 150 (ordered by
  pattern).
- All 7 of the LeetCode-Premium-gated problems across these lists (Alien Dictionary, Graph
  Valid Tree, Number of Connected Components in an Undirected Graph, Meeting Rooms,
  Meeting Rooms II, Encode and Decode Strings, Walls and Gates) are also in NeetCode 150 —
  Walls and Gates is the one premium problem that's NeetCode-150-only.
- Since every problem's content lives in its own self-contained file, there's no actual
  duplication between the three folders to clean up — just overlapping coverage. The 93
  NeetCode 150 files that correspond to an existing Blind 75/Grind 75 problem carry over
  that file's content with an updated category header; the other 57 were built fresh from
  the same underlying source ([doocs/leetcode](https://github.com/doocs/leetcode)).
