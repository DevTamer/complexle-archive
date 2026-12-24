# House Robber III

**Puzzle date:** 2026-12-23  
**Category:** tree  
**Time complexity:** `O(n)`  
**Space complexity:** `O(h)`

## Explanation

The dominant cost is the single post-order traversal in rob_helper, which visits each of the n nodes exactly once. At each node you do only constant work: two recursive calls whose results are reused, plus a couple of additions and two max calls on 2-element tuples. Space comes from the recursion stack, which grows to the tree height h (O(log n) when balanced, O(n) when skewed). The tempting O(2^n) answer applies to the naive version that recomputes grandchildren subtrees, but here each call returns both the 'rob' and 'skip' values as a pair, so nothing is recomputed.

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


def rob(root: TreeNode | None) -> int:
    def rob_helper(node: TreeNode | None) -> tuple[int, int]:
        if not node:
            return (0, 0)
        left = rob_helper(node.left)
        right = rob_helper(node.right)
        return (node.val + left[1] + right[1], max(left) + max(right))

    return max(rob_helper(root))
```

### C++

```cpp
struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

std::pair<int, int> robHelper(TreeNode* node) {
    if (!node) {
        return {0, 0};
    }
    std::pair<int, int> left = robHelper(node->left);
    std::pair<int, int> right = robHelper(node->right);
    return {node->val + left.second + right.second,
            std::max(left.first, left.second) + std::max(right.first, right.second)};
}

int rob(TreeNode* root) {
    std::pair<int, int> res = robHelper(root);
    return std::max(res.first, res.second);
}
```

### Rust

```rust
pub struct TreeNode {
    pub val: i32,
    pub left: Option<Box<TreeNode>>,
    pub right: Option<Box<TreeNode>>,
}

fn rob_helper(node: &Option<Box<TreeNode>>) -> (i32, i32) {
    match node {
        None => (0, 0),
        Some(n) => {
            let left = rob_helper(&n.left);
            let right = rob_helper(&n.right);
            (
                n.val + left.1 + right.1,
                max(left.0, left.1) + max(right.0, right.1),
            )
        }
    }
}

fn rob(root: &Option<Box<TreeNode>>) -> i32 {
    let res = rob_helper(root);
    max(res.0, res.1)
}
```

## Attribution

Adapted from [kamyu104/LeetCode-Solutions](https://github.com/kamyu104/LeetCode-Solutions/blob/master/Python/house-robber-iii.py) (MIT License).

---

Played daily at [complexle.com](https://complexle.com).
