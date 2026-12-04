# Count Good Nodes in Binary Tree

**Puzzle date:** 2026-12-03  
**Category:** tree  
**Time complexity:** `O(n)`  
**Space complexity:** `O(h)`

## Explanation

The main cost is the while loop that drives an iterative depth-first traversal using the explicit stack `stk`. Each real node is popped exactly once and does constant work: a `max`, a comparison, and two pushes. Each node also adds at most two `None` children, which are skipped in constant time, so the total work is linear in the number of nodes n. For space, the left child is pushed last and therefore popped first, so the stack only holds pending right siblings (and `None` placeholders) along the current root-to-node path, which is at most about two entries per level, or O(h) where h is the tree height. A tempting wrong answer is O(log n) space, but that only holds for a balanced tree; for a skewed tree, h can grow to n.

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


def good_nodes(root: TreeNode) -> int:
    result = 0
    stk = [(root, root.val)]
    while stk:
        node, curr_max = stk.pop()
        if not node:
            continue
        curr_max = max(curr_max, node.val)
        if curr_max <= node.val:
            result += 1
        stk.append((node.right, curr_max))
        stk.append((node.left, curr_max))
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

int goodNodes(TreeNode* root) {
    int result = 0;
    std::vector<std::pair<TreeNode*, int>> stk = {{root, root->val}};
    while (!stk.empty()) {
        TreeNode* node = stk.back().first;
        int currMax = stk.back().second;
        stk.pop_back();
        if (!node)
            continue;
        currMax = std::max(currMax, node->val);
        if (currMax <= node->val)
            result++;
        stk.push_back({node->right, currMax});
        stk.push_back({node->left, currMax});
    }
    return result;
}
```

### Rust

```rust
pub struct TreeNode {
    pub val: i32,
    pub left: Option<Box<TreeNode>>,
    pub right: Option<Box<TreeNode>>,
}

fn good_nodes(root: &Option<Box<TreeNode>>) -> i32 {
    let mut result = 0;
    let root_val = root.as_ref().map_or(0, |n| n.val);
    let mut stk: Vec<(Option<&TreeNode>, i32)> = vec![(root.as_deref(), root_val)];
    while let Some((node, curr_max)) = stk.pop() {
        let Some(node) = node else { continue };
        let curr_max = curr_max.max(node.val);
        if curr_max <= node.val {
            result += 1;
        }
        stk.push((node.right.as_deref(), curr_max));
        stk.push((node.left.as_deref(), curr_max));
    }
    result
}
```

## Attribution

Adapted from [kamyu104/LeetCode-Solutions](https://github.com/kamyu104/LeetCode-Solutions/blob/master/Python/count-good-nodes-in-binary-tree.py) (MIT License).

---

Played daily at [complexle.com](https://complexle.com).
