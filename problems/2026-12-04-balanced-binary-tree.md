# Balanced Binary Tree

**Puzzle date:** 2026-12-04  
**Category:** tree  
**Time complexity:** `O(n)`  
**Space complexity:** `O(h)`

## Explanation

The dominant cost is the single recursive get_height traversal, which visits every node exactly once and does constant work per node. Each call computes its children's heights and returns either the node's height or -1 as an unbalanced sentinel, so no subtree is ever measured twice, giving O(n) time. Space comes from the recursion stack, which grows as deep as the tree height h: O(log n) when the tree is balanced, but up to O(n) for a skewed chain, so O(h) is the precise bound. The tempting O(n log n) or O(n²) answer belongs to the naive approach that calls a separate height function at every node; here, heights are computed bottom-up in a single pass instead.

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


def is_balanced(root: TreeNode | None) -> bool:
    def get_height(node: TreeNode | None) -> int:
        if node is None:
            return 0
        left_height = get_height(node.left)
        right_height = get_height(node.right)
        if left_height < 0 or right_height < 0 or abs(left_height - right_height) > 1:
            return -1
        return max(left_height, right_height) + 1

    return get_height(root) >= 0
```

### C++

```cpp
struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

int getHeight(TreeNode* node) {
    if (node == nullptr)
        return 0;
    int leftHeight = getHeight(node->left);
    int rightHeight = getHeight(node->right);
    if (leftHeight < 0 || rightHeight < 0 || std::abs(leftHeight - rightHeight) > 1)
        return -1;
    return std::max(leftHeight, rightHeight) + 1;
}

bool isBalanced(TreeNode* root) {
    return getHeight(root) >= 0;
}
```

### Rust

```rust
struct TreeNode {
    val: i32,
    left: Option<Box<TreeNode>>,
    right: Option<Box<TreeNode>>,
}

fn get_height(node: &Option<Box<TreeNode>>) -> i32 {
    match node {
        None => 0,
        Some(n) => {
            let left_height = get_height(&n.left);
            let right_height = get_height(&n.right);
            if left_height < 0 || right_height < 0 || (left_height - right_height).abs() > 1 {
                return -1;
            }
            left_height.max(right_height) + 1
        }
    }
}

fn is_balanced(root: &Option<Box<TreeNode>>) -> bool {
    get_height(root) >= 0
}
```

## Attribution

Adapted from [kamyu104/LeetCode-Solutions](https://github.com/kamyu104/LeetCode-Solutions/blob/master/Python/balanced-binary-tree.py) (MIT License).

---

Played daily at [complexle.com](https://complexle.com).
