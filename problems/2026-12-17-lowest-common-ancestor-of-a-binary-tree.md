# Lowest Common Ancestor of a Binary Tree

**Puzzle date:** 2026-12-17  
**Category:** tree  
**Time complexity:** `O(n)`  
**Space complexity:** `O(h)`

## Explanation

The dominant cost is the recursive traversal, which visits each node of the tree at most once. Each call does constant work besides its two recursive calls on root.left and root.right, so the total time is proportional to the number of nodes, n. Space comes only from the recursion call stack, which grows as deep as the tree's height h; that is O(log n) for a balanced tree and O(n) for a skewed one. You might be tempted to say O(log n) time, as if the search followed one path like in a binary search tree, but this is a general binary tree with no ordering, so in the worst case you must explore every node.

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


def lowest_common_ancestor(root: TreeNode | None, p: TreeNode, q: TreeNode) -> TreeNode | None:
    if root is None or root is p or root is q:
        return root

    left = lowest_common_ancestor(root.left, p, q)
    right = lowest_common_ancestor(root.right, p, q)
    if left and right:
        return root
    return left or right
```

### C++

```cpp
struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

TreeNode* lowestCommonAncestor(TreeNode* root, TreeNode* p, TreeNode* q) {
    if (!root || root == p || root == q)
        return root;

    TreeNode* left = lowestCommonAncestor(root->left, p, q);
    TreeNode* right = lowestCommonAncestor(root->right, p, q);
    if (left && right)
        return root;
    return left ? left : right;
}
```

### Rust

```rust
pub struct TreeNode {
    pub val: i32,
    pub left: Option<Box<TreeNode>>,
    pub right: Option<Box<TreeNode>>,
}

fn lowest_common_ancestor<'a>(root: Option<&'a TreeNode>, p: &TreeNode, q: &TreeNode) -> Option<&'a TreeNode> {
    let node = root?;
    if std::ptr::eq(node, p) || std::ptr::eq(node, q) {
        return Some(node);
    }

    let left = lowest_common_ancestor(node.left.as_deref(), p, q);
    let right = lowest_common_ancestor(node.right.as_deref(), p, q);
    if left.is_some() && right.is_some() {
        return Some(node);
    }
    left.or(right)
}
```

## Attribution

Adapted from [kamyu104/LeetCode-Solutions](https://github.com/kamyu104/LeetCode-Solutions/blob/master/Python/lowest-common-ancestor-of-a-binary-tree.py) (MIT License).

---

Played daily at [complexle.com](https://complexle.com).
