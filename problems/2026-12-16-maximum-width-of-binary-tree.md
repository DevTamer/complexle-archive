# Maximum Width of Binary Tree

**Puzzle date:** 2026-12-16  
**Category:** tree  
**Time complexity:** `O(n)`  
**Space complexity:** `O(n)`

## Explanation

The dominant cost is the recursive dfs, which visits each of the n nodes exactly once. At each node it does only constant work: a length check, a possible append to leftmosts, and a subtraction against leftmosts[depth]. That gives O(n) time, treating the integer arithmetic on i as constant-time. For space, both the recursion stack and the leftmosts list grow with the tree height h. In a skewed tree h can reach n, so the worst case is O(n). You might be tempted by O(2^n) or O(n²) because the position indices i double at every level. Those large numbers only affect the size of the integers being stored, not how many nodes you visit. You might also guess O(log n) space, but that only holds for balanced trees.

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


def width_of_binary_tree(root: TreeNode | None) -> int:
    leftmosts: list[int] = []

    def dfs(node: TreeNode | None, i: int, depth: int) -> int:
        if node is None:
            return 0
        if depth >= len(leftmosts):
            leftmosts.append(i)
        return max(
            i - leftmosts[depth] + 1,
            dfs(node.left, i * 2, depth + 1),
            dfs(node.right, i * 2 + 1, depth + 1),
        )

    return dfs(root, 1, 0)
```

### C++

```cpp
struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

long long widthDfs(TreeNode* node, long long id, int depth, std::vector<long long>& leftmosts) {
    if (!node)
        return 0;
    if (depth >= (int)leftmosts.size())
        leftmosts.push_back(id);
    long long result = id - leftmosts[depth] + 1;
    result = std::max(result, widthDfs(node->left, id * 2, depth + 1, leftmosts));
    result = std::max(result, widthDfs(node->right, id * 2 + 1, depth + 1, leftmosts));
    return result;
}

int widthOfBinaryTree(TreeNode* root) {
    std::vector<long long> leftmosts;
    return (int)widthDfs(root, 1, 0, leftmosts);
}
```

### Rust

```rust
pub struct TreeNode {
    pub val: i32,
    pub left: Option<Box<TreeNode>>,
    pub right: Option<Box<TreeNode>>,
}

fn width_dfs(node: &Option<Box<TreeNode>>, i: u64, depth: usize, leftmosts: &mut Vec<u64>) -> u64 {
    match node {
        None => 0,
        Some(n) => {
            if depth >= leftmosts.len() {
                leftmosts.push(i);
            }
            let mut result = i - leftmosts[depth] + 1;
            result = result.max(width_dfs(&n.left, i * 2, depth + 1, leftmosts));
            result = result.max(width_dfs(&n.right, i * 2 + 1, depth + 1, leftmosts));
            result
        }
    }
}

fn width_of_binary_tree(root: &Option<Box<TreeNode>>) -> i32 {
    let mut leftmosts: Vec<u64> = Vec::new();
    width_dfs(root, 1, 0, &mut leftmosts) as i32
}
```

## Attribution

Adapted from [kamyu104/LeetCode-Solutions](https://github.com/kamyu104/LeetCode-Solutions/blob/master/Python/maximum-width-of-binary-tree.py) (MIT License).

---

Played daily at [complexle.com](https://complexle.com).
