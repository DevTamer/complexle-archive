# Minimum Depth of Binary Tree

**Puzzle date:** 2026-12-13  
**Category:** tree  
**Time complexity:** `O(n)`  
**Space complexity:** `O(h)`

## Explanation

The dominant cost is the recursion, which visits every node in the tree exactly once. Each call does constant work (a couple of checks plus a min or max) and recurses on both children, so in the worst case, such as a balanced tree whose leaves are all at the same depth, you touch all n nodes, giving O(n) time. Extra space comes only from the call stack, which grows as deep as the tree's height h, so it is O(h). That is O(log n) for a balanced tree and O(n) for a skewed one. The tempting O(log n) time answer is wrong because this DFS does not stop at the first leaf it finds; it explores every branch before taking the min.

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

def min_depth(root: TreeNode | None) -> int:
    if root is None:
        return 0
    if root.left and root.right:
        return min(min_depth(root.left), min_depth(root.right)) + 1
    return max(min_depth(root.left), min_depth(root.right)) + 1
```

### C++

```cpp
struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

int minDepth(TreeNode* root) {
    if (root == nullptr)
        return 0;
    if (root->left && root->right)
        return std::min(minDepth(root->left), minDepth(root->right)) + 1;
    return std::max(minDepth(root->left), minDepth(root->right)) + 1;
}
```

### Rust

```rust
struct TreeNode {
    val: i32,
    left: Option<Box<TreeNode>>,
    right: Option<Box<TreeNode>>,
}

fn min_depth(root: &Option<Box<TreeNode>>) -> i32 {
    match root {
        None => 0,
        Some(node) => {
            if node.left.is_some() && node.right.is_some() {
                min(min_depth(&node.left), min_depth(&node.right)) + 1
            } else {
                max(min_depth(&node.left), min_depth(&node.right)) + 1
            }
        }
    }
}
```

## Attribution

Adapted from [kamyu104/LeetCode-Solutions](https://github.com/kamyu104/LeetCode-Solutions/blob/master/Python/minimum-depth-of-binary-tree.py) (MIT License).

---

Played daily at [complexle.com](https://complexle.com).
