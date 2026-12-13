# Sum Root to Leaf Numbers

**Puzzle date:** 2026-12-12  
**Category:** tree  
**Time complexity:** `O(n)`  
**Space complexity:** `O(h)`

## Explanation

The dominant cost is the recursive dfs, which visits every node exactly once. Each call does only constant work: a couple of None checks, one multiply and one add to build num * 10 + node.val. With n nodes that totals O(n) time. Space comes from the recursion stack, which grows as deep as the tree height h: O(log n) for a balanced tree, up to O(n) for a skewed one. You might guess O(n log n) because a leaf's number has as many digits as its depth, but you never rebuild a number per leaf; it is passed down incrementally, so each node costs O(1) under the usual fixed-size integer assumption.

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

def sum_numbers(root: TreeNode | None) -> int:
    def dfs(node: TreeNode | None, num: int) -> int:
        if node is None:
            return 0
        if node.left is None and node.right is None:
            return num * 10 + node.val
        return dfs(node.left, num * 10 + node.val) + dfs(node.right, num * 10 + node.val)

    return dfs(root, 0)
```

### C++

```cpp
struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

int sumNumbersRecu(TreeNode* root, int num) {
    if (root == nullptr)
        return 0;
    if (root->left == nullptr && root->right == nullptr)
        return num * 10 + root->val;
    return sumNumbersRecu(root->left, num * 10 + root->val) +
           sumNumbersRecu(root->right, num * 10 + root->val);
}

int sumNumbers(TreeNode* root) {
    return sumNumbersRecu(root, 0);
}
```

### Rust

```rust
struct TreeNode {
    val: i32,
    left: Option<Box<TreeNode>>,
    right: Option<Box<TreeNode>>,
}

fn sum_numbers_recu(root: &Option<Box<TreeNode>>, num: i32) -> i32 {
    match root {
        None => 0,
        Some(node) => {
            if node.left.is_none() && node.right.is_none() {
                return num * 10 + node.val;
            }
            sum_numbers_recu(&node.left, num * 10 + node.val)
                + sum_numbers_recu(&node.right, num * 10 + node.val)
        }
    }
}

fn sum_numbers(root: &Option<Box<TreeNode>>) -> i32 {
    sum_numbers_recu(root, 0)
}
```

## Attribution

Adapted from [kamyu104/LeetCode-Solutions](https://github.com/kamyu104/LeetCode-Solutions/blob/master/Python/sum-root-to-leaf-numbers.py) (MIT License).

---

Played daily at [complexle.com](https://complexle.com).
