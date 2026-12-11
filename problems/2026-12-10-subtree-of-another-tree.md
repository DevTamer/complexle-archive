# Subtree of Another Tree

**Puzzle date:** 2026-12-10  
**Category:** tree  
**Time complexity:** `O(m * n)`  
**Space complexity:** `O(m + n)`

## Explanation

Here n is the number of nodes in root and m is the number of nodes in sub_root. The dominant cost is calling is_same from every node that pre_order_traverse visits. In the worst case, such as long chains of equal values that only differ near the leaves, each of those calls compares up to m nodes before failing, so you do about n * m comparisons. The tempting O(m + n) answer belongs to a different technique, such as serializing both trees and running a linear string match (KMP) or hashing subtrees; this nested-recursion approach does not achieve that bound. Space comes from the recursion stack: the traversal can go as deep as root's height, plus the depth of an is_same call, up to sub_root's height, which is O(m + n) in the worst case of skewed trees.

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


def is_subtree(root: TreeNode | None, sub_root: TreeNode | None) -> bool:
    def is_same(x: TreeNode | None, y: TreeNode | None) -> bool:
        if not x and not y:
            return True
        if not x or not y:
            return False
        return x.val == y.val and is_same(x.left, y.left) and is_same(x.right, y.right)

    def pre_order_traverse(s: TreeNode | None) -> bool:
        return s is not None and (
            is_same(s, sub_root)
            or pre_order_traverse(s.left)
            or pre_order_traverse(s.right)
        )

    return pre_order_traverse(root)
```

### C++

```cpp
struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

bool isSame(TreeNode* x, TreeNode* y) {
    if (!x && !y)
        return true;
    if (!x || !y)
        return false;
    return x->val == y->val &&
           isSame(x->left, y->left) &&
           isSame(x->right, y->right);
}

bool preOrderTraverse(TreeNode* s, TreeNode* t) {
    return s && (isSame(s, t) ||
                 preOrderTraverse(s->left, t) ||
                 preOrderTraverse(s->right, t));
}

bool isSubtree(TreeNode* root, TreeNode* subRoot) {
    return preOrderTraverse(root, subRoot);
}
```

### Rust

```rust
pub struct TreeNode {
    pub val: i32,
    pub left: Option<Box<TreeNode>>,
    pub right: Option<Box<TreeNode>>,
}

fn is_same(x: &Option<Box<TreeNode>>, y: &Option<Box<TreeNode>>) -> bool {
    match (x, y) {
        (None, None) => true,
        (Some(a), Some(b)) => {
            a.val == b.val && is_same(&a.left, &b.left) && is_same(&a.right, &b.right)
        }
        _ => false,
    }
}

fn pre_order_traverse(s: &Option<Box<TreeNode>>, t: &Option<Box<TreeNode>>) -> bool {
    match s {
        None => false,
        Some(node) => {
            is_same(s, t)
                || pre_order_traverse(&node.left, t)
                || pre_order_traverse(&node.right, t)
        }
    }
}

fn is_subtree(root: &Option<Box<TreeNode>>, sub_root: &Option<Box<TreeNode>>) -> bool {
    pre_order_traverse(root, sub_root)
}
```

## Attribution

Adapted from [kamyu104/LeetCode-Solutions](https://github.com/kamyu104/LeetCode-Solutions/blob/master/Python/subtree-of-another-tree.py) (MIT License).

---

Played daily at [complexle.com](https://complexle.com).
