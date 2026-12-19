# Average of Levels in Binary Tree

**Puzzle date:** 2026-12-18  
**Category:** tree  
**Time complexity:** `O(n)`  
**Space complexity:** `O(n)`

## Explanation

The dominant cost is the level-by-level traversal: each node is placed into a level list exactly once and processed exactly once in the inner for loop. Even though there is a while loop wrapping a for loop, the inner loop only ever iterates over the nodes of the current level, so the total work across all levels sums to n. Space is driven by q and next_q, which together can hold an entire level; in a complete tree the bottom level has about n/2 nodes, giving O(n), and the result list adds at most O(h) on top. You might be tempted by O(n²) because of the nested loops, or by O(h) space thinking only of tree height, but neither holds: nodes are never revisited, and level width, not height, bounds the queue.

## Implementations

All three implement the same algorithm, so they share the same time and
space complexity — only the language differs.

### Python

```python
class TreeNode:
    def __init__(self, val: int = 0, left: "TreeNode | None" = None, right: "TreeNode | None" = None):
        self.val = val
        self.left = left
        self.right = right


def average_of_levels(root: TreeNode | None) -> list[float]:
    result = []
    q = [root] if root else []
    while q:
        total, count = 0, 0
        next_q = []
        for n in q:
            total += n.val
            count += 1
            if n.left:
                next_q.append(n.left)
            if n.right:
                next_q.append(n.right)
        q = next_q
        result.append(total / count)
    return result
```

### C++

```cpp
struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

std::vector<double> averageOfLevels(TreeNode* root) {
    std::vector<double> result;
    std::vector<TreeNode*> q;
    if (root)
        q.push_back(root);
    while (!q.empty()) {
        long long sum = 0, count = 0;
        std::vector<TreeNode*> nextQ;
        for (TreeNode* n : q) {
            sum += n->val;
            count++;
            if (n->left)
                nextQ.push_back(n->left);
            if (n->right)
                nextQ.push_back(n->right);
        }
        q.swap(nextQ);
        result.push_back(sum * 1.0 / count);
    }
    return result;
}
```

### Rust

```rust
struct TreeNode {
    val: i32,
    left: Option<Box<TreeNode>>,
    right: Option<Box<TreeNode>>,
}

fn average_of_levels(root: &Option<Box<TreeNode>>) -> Vec<f64> {
    let mut result = Vec::new();
    let mut q: Vec<&TreeNode> = Vec::new();
    if let Some(r) = root {
        q.push(&**r);
    }
    while !q.is_empty() {
        let mut total: i64 = 0;
        let mut count: i64 = 0;
        let mut next_q: Vec<&TreeNode> = Vec::new();
        for n in &q {
            total += n.val as i64;
            count += 1;
            if let Some(l) = &n.left {
                next_q.push(&**l);
            }
            if let Some(r) = &n.right {
                next_q.push(&**r);
            }
        }
        q = next_q;
        result.push(total as f64 / count as f64);
    }
    result
}
```

## Attribution

Adapted from [kamyu104/LeetCode-Solutions](https://github.com/kamyu104/LeetCode-Solutions/blob/master/Python/average-of-levels-in-binary-tree.py) (MIT License).

---

Played daily at [complexle.com](https://complexle.com).
