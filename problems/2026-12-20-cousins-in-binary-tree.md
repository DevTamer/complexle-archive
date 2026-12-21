# Cousins in Binary Tree

**Puzzle date:** 2026-12-20  
**Category:** tree  
**Time complexity:** `O(n)`  
**Space complexity:** `O(h)`

## Explanation

The dominant cost is the recursive dfs, which is called twice, once to find x and once to find y. Each call visits every node at most once and does constant work per node (a comparison and updates to the one-element depth and parent lists), so the two searches together cost O(2 * n) = O(n). Extra space comes only from the recursion stack, which grows to the tree height h. That is O(n) for a skewed tree and O(log n) for a balanced one. You might be tempted to say O(n²) because dfs runs from the root twice, but the two searches run one after the other, not nested, so their costs add rather than multiply.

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


def is_cousins(root: TreeNode | None, x: int, y: int) -> bool:
    def dfs(node: TreeNode | None, target: int, depth: list[int], parent: list[TreeNode | None]) -> bool:
        if not node:
            return False
        if node.val == target:
            return True
        depth[0] += 1
        prev_parent, parent[0] = parent[0], node
        if dfs(node.left, target, depth, parent):
            return True
        parent[0] = node
        if dfs(node.right, target, depth, parent):
            return True
        parent[0] = prev_parent
        depth[0] -= 1
        return False

    depth_x, depth_y = [0], [0]
    parent_x, parent_y = [None], [None]
    return (dfs(root, x, depth_x, parent_x)
            and dfs(root, y, depth_y, parent_y)
            and depth_x[0] == depth_y[0]
            and parent_x[0] is not parent_y[0])
```

### C++

```cpp
struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

bool cousinsDfs(TreeNode* node, int target, int& depth, TreeNode*& parent) {
    if (!node)
        return false;
    if (node->val == target)
        return true;
    depth++;
    TreeNode* prevParent = parent;
    parent = node;
    if (cousinsDfs(node->left, target, depth, parent))
        return true;
    parent = node;
    if (cousinsDfs(node->right, target, depth, parent))
        return true;
    parent = prevParent;
    depth--;
    return false;
}

bool isCousins(TreeNode* root, int x, int y) {
    int depthX = 0, depthY = 0;
    TreeNode* parentX = nullptr;
    TreeNode* parentY = nullptr;
    return cousinsDfs(root, x, depthX, parentX) &&
           cousinsDfs(root, y, depthY, parentY) &&
           depthX == depthY &&
           parentX != parentY;
}
```

### Rust

```rust
pub struct TreeNode {
    pub val: i32,
    pub left: Option<Box<TreeNode>>,
    pub right: Option<Box<TreeNode>>,
}

fn dfs(node: &Option<Box<TreeNode>>, target: i32, depth: &mut i32, parent: &mut *const TreeNode) -> bool {
    let n = match node {
        None => return false,
        Some(n) => n,
    };
    if n.val == target {
        return true;
    }
    *depth += 1;
    let prev_parent = *parent;
    *parent = &**n as *const TreeNode;
    if dfs(&n.left, target, depth, parent) {
        return true;
    }
    *parent = &**n as *const TreeNode;
    if dfs(&n.right, target, depth, parent) {
        return true;
    }
    *parent = prev_parent;
    *depth -= 1;
    false
}

fn is_cousins(root: &Option<Box<TreeNode>>, x: i32, y: i32) -> bool {
    let mut depth_x = 0;
    let mut depth_y = 0;
    let mut parent_x: *const TreeNode = std::ptr::null();
    let mut parent_y: *const TreeNode = std::ptr::null();
    dfs(root, x, &mut depth_x, &mut parent_x)
        && dfs(root, y, &mut depth_y, &mut parent_y)
        && depth_x == depth_y
        && !std::ptr::eq(parent_x, parent_y)
}
```

## Attribution

Adapted from [kamyu104/LeetCode-Solutions](https://github.com/kamyu104/LeetCode-Solutions/blob/master/Python/cousins-in-binary-tree.py) (MIT License).

---

Played daily at [complexle.com](https://complexle.com).
