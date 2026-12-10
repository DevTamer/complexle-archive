# Kth Smallest Element in a BST

**Puzzle date:** 2026-12-09  
**Category:** tree  
**Time complexity:** `O(h + k)`  
**Space complexity:** `O(h)`

## Explanation

The dominant cost is the iterative in-order traversal driven by the while loop and the explicit stack. You first walk down the left spine of the tree, which costs up to h steps (h is the tree height). After that, each pop visits the next-smallest node, plus a short walk down a right subtree's left spine, and the loop stops as soon as rank reaches k. That gives O(h + k) time, which becomes O(n) in the worst case of a skewed tree or k = n. The stack only ever holds one path from the root, so space is O(h), not O(n), unless the tree is a single long chain. O(log n) is tempting because this is a BST, but it only holds for a balanced tree with small k, since you still pop k nodes one at a time.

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


def kth_smallest(root: TreeNode | None, k: int) -> int:
    stack = []
    cur = root
    rank = 0
    while stack or cur:
        if cur:
            stack.append(cur)
            cur = cur.left
        else:
            cur = stack.pop()
            rank += 1
            if rank == k:
                return cur.val
            cur = cur.right
    return float("-inf")
```

### C++

```cpp
struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

int kthSmallest(TreeNode* root, int k) {
    std::vector<TreeNode*> stack;
    TreeNode* cur = root;
    int rank = 0;
    while (!stack.empty() || cur) {
        if (cur) {
            stack.push_back(cur);
            cur = cur->left;
        } else {
            cur = stack.back();
            stack.pop_back();
            rank++;
            if (rank == k)
                return cur->val;
            cur = cur->right;
        }
    }
    return INT_MIN;
}
```

### Rust

```rust
struct TreeNode {
    val: i32,
    left: Option<Box<TreeNode>>,
    right: Option<Box<TreeNode>>,
}

fn kth_smallest(root: &Option<Box<TreeNode>>, k: i32) -> i32 {
    let mut stack: Vec<&TreeNode> = Vec::new();
    let mut cur = root.as_deref();
    let mut rank = 0;
    while !stack.is_empty() || cur.is_some() {
        if let Some(node) = cur {
            stack.push(node);
            cur = node.left.as_deref();
        } else {
            let node = stack.pop().unwrap();
            rank += 1;
            if rank == k {
                return node.val;
            }
            cur = node.right.as_deref();
        }
    }
    i32::MIN
}
```

## Attribution

Adapted from [kamyu104/LeetCode-Solutions](https://github.com/kamyu104/LeetCode-Solutions/blob/master/Python/kth-smallest-element-in-a-bst.py) (MIT License).

---

Played daily at [complexle.com](https://complexle.com).
