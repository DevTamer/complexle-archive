# Complexle Archive

Every retired daily puzzle from [complexle.com](https://complexle.com) —
a daily game where you guess the **time and space complexity** of a code
snippet. Each problem is implemented in Python, C++, and Rust; all three
share the same complexity, so they're directly comparable.

Updated daily, automatically, as each puzzle retires.

> **Only past puzzles appear here.** Upcoming puzzles are deliberately
> excluded so the daily game isn't spoiled.

## Contents

- [`problems.json`](problems.json) — the full dataset, one object per puzzle
- [`problems/`](problems/) — one Markdown page per puzzle, browsable on GitHub

**154 puzzles** archived, from 2026-06-01 to 2026-12-22.

## Recent puzzles

Showing the 30 most recent. For the full archive, browse
[`problems/`](problems/) or query [`problems.json`](problems.json).

| Date | Problem | Category | Time | Space |
|------|---------|----------|------|-------|
| 2026-12-22 | [Permutations II](problems/2026-12-22-permutations-ii.md) | backtracking | `O(n * n!)` | `O(n * n!)` |
| 2026-12-21 | [All Paths From Source to Target](problems/2026-12-21-all-paths-from-source-to-target.md) | backtracking | `O(2^n * n)` | `O(2^n * n)` |
| 2026-12-20 | [Cousins in Binary Tree](problems/2026-12-20-cousins-in-binary-tree.md) | tree | `O(n)` | `O(h)` |
| 2026-12-19 | [Delete Node in a BST](problems/2026-12-19-delete-node-in-a-bst.md) | tree | `O(h)` | `O(h)` |
| 2026-12-18 | [Average of Levels in Binary Tree](problems/2026-12-18-average-of-levels-in-binary-tree.md) | tree | `O(n)` | `O(n)` |
| 2026-12-17 | [Lowest Common Ancestor of a Binary Tree](problems/2026-12-17-lowest-common-ancestor-of-a-binary-tree.md) | tree | `O(n)` | `O(h)` |
| 2026-12-16 | [Maximum Width of Binary Tree](problems/2026-12-16-maximum-width-of-binary-tree.md) | tree | `O(n)` | `O(n)` |
| 2026-12-15 | [Insert into a Binary Search Tree](problems/2026-12-15-insert-into-a-binary-search-tree.md) | tree | `O(h)` | `O(1)` |
| 2026-12-14 | [Convert Sorted Array to Binary Search Tree](problems/2026-12-14-convert-sorted-array-to-binary-search-tree.md) | tree | `O(n)` | `O(n)` |
| 2026-12-13 | [Minimum Depth of Binary Tree](problems/2026-12-13-minimum-depth-of-binary-tree.md) | tree | `O(n)` | `O(h)` |
| 2026-12-12 | [Sum Root to Leaf Numbers](problems/2026-12-12-sum-root-to-leaf-numbers.md) | tree | `O(n)` | `O(h)` |
| 2026-12-11 | [Binary Tree Paths](problems/2026-12-11-binary-tree-paths.md) | tree | `O(n^2)` | `O(n^2)` |
| 2026-12-10 | [Subtree of Another Tree](problems/2026-12-10-subtree-of-another-tree.md) | tree | `O(m * n)` | `O(m + n)` |
| 2026-12-09 | [Kth Smallest Element in a BST](problems/2026-12-09-kth-smallest-element-in-a-bst.md) | tree | `O(h + k)` | `O(h)` |
| 2026-12-08 | [Binary Tree Maximum Path Sum](problems/2026-12-08-binary-tree-maximum-path-sum.md) | tree | `O(n)` | `O(n)` |
| 2026-12-07 | [Same Tree](problems/2026-12-07-same-tree.md) | tree | `O(n)` | `O(h)` |
| 2026-12-06 | [Populating Next Right Pointers in Each Node](problems/2026-12-06-populating-next-right-pointers-in-each-node.md) | tree | `O(n)` | `O(1)` |
| 2026-12-05 | [Flatten Binary Tree to Linked List](problems/2026-12-05-flatten-binary-tree-to-linked-list.md) | tree | `O(n)` | `O(h)` |
| 2026-12-04 | [Balanced Binary Tree](problems/2026-12-04-balanced-binary-tree.md) | tree | `O(n)` | `O(h)` |
| 2026-12-03 | [Count Good Nodes in Binary Tree](problems/2026-12-03-count-good-nodes-in-binary-tree.md) | tree | `O(n)` | `O(h)` |
| 2026-12-02 | [Next Permutation](problems/2026-12-02-next-permutation.md) | arrays | `O(n)` | `O(1)` |
| 2026-12-01 | [Find All Anagrams in a String](problems/2026-12-01-find-all-anagrams-in-a-string.md) | sliding window | `O(n + m)` | `O(1)` |
| 2026-11-30 | [Permutation in String](problems/2026-11-30-permutation-in-string.md) | sliding window | `O(n + m)` | `O(1)` |
| 2026-11-29 | [Capacity To Ship Packages Within D Days](problems/2026-11-29-capacity-to-ship-packages-within-d-days.md) | binary search | `O(n log S)` | `O(1)` |
| 2026-11-28 | [Boats to Save People](problems/2026-11-28-boats-to-save-people.md) | two pointers | `O(n log n)` | `O(n)` |
| 2026-11-27 | [Asteroid Collision](problems/2026-11-27-asteroid-collision.md) | stack | `O(n)` | `O(n)` |
| 2026-11-26 | [Contiguous Array](problems/2026-11-26-contiguous-array.md) | hash map | `O(n)` | `O(n)` |
| 2026-11-25 | [Continuous Subarray Sum](problems/2026-11-25-continuous-subarray-sum.md) | hash map | `O(n)` | `O(min(n, k))` |
| 2026-11-24 | [Construct Binary Tree from Preorder and Inorder Traversal](problems/2026-11-24-construct-binary-tree-from-preorder-and-inorder-traversal.md) | tree | `O(n)` | `O(n)` |
| 2026-11-23 | [Middle of the Linked List](problems/2026-11-23-middle-of-the-linked-list.md) | linked list | `O(n)` | `O(1)` |

## License & attribution

Explanations and the archive tooling are © Complexle, released under the
MIT License (see [`LICENSE`](LICENSE)). Some implementations are adapted
from [kamyu104/LeetCode-Solutions](https://github.com/kamyu104/LeetCode-Solutions)
(MIT) — those puzzles link their upstream source, and the notice is
reproduced in [`NOTICE`](NOTICE).
