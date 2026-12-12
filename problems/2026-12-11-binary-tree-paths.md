# Binary Tree Paths

**Puzzle date:** 2026-12-11  
**Category:** tree  
**Time complexity:** `O(n^2)`  
**Space complexity:** `O(n^2)`

## Explanation

The dominant cost is the loop over `path` that runs each time you reach a leaf, rebuilding the whole root-to-leaf string. The recursive traversal visits each node once, which is O(n), but each leaf costs time proportional to its depth. In a tree shaped like a long chain ending in a bushy subtree, about n/4 leaves can each sit at depth about n/2, so the total is O(n^2); this assumes CPython's usual in-place `ans +=` optimization, since otherwise repeated string copying could cost even more. Space is O(n^2) when you count the output, because the returned strings have the same total length, while the `path` list and recursion stack only need O(n) extra space. The tempting answer O(n) is wrong because it counts only node visits and ignores the per-leaf string rebuilding, which repeats shared prefixes.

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


def binary_tree_paths(root: TreeNode | None) -> list[str]:
    result: list[str] = []
    path: list[TreeNode] = []
    _collect_paths(root, path, result)
    return result


def _collect_paths(node: TreeNode | None, path: list[TreeNode], result: list[str]) -> None:
    if node is None:
        return

    if node.left is None and node.right is None:
        ans = ""
        for n in path:
            ans += str(n.val) + "->"
        result.append(ans + str(node.val))

    if node.left:
        path.append(node)
        _collect_paths(node.left, path, result)
        path.pop()

    if node.right:
        path.append(node)
        _collect_paths(node.right, path, result)
        path.pop()
```

### C++

```cpp
struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

void collectPaths(TreeNode* node, std::vector<TreeNode*>& path, std::vector<std::string>& result) {
    if (!node)
        return;

    if (!node->left && !node->right) {
        std::string ans = "";
        for (TreeNode* n : path) {
            ans += std::to_string(n->val) + "->";
        }
        result.push_back(ans + std::to_string(node->val));
    }

    if (node->left) {
        path.push_back(node);
        collectPaths(node->left, path, result);
        path.pop_back();
    }

    if (node->right) {
        path.push_back(node);
        collectPaths(node->right, path, result);
        path.pop_back();
    }
}

std::vector<std::string> binaryTreePaths(TreeNode* root) {
    std::vector<std::string> result;
    std::vector<TreeNode*> path;
    collectPaths(root, path, result);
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

fn collect_paths<'a>(node: &'a TreeNode, path: &mut Vec<&'a TreeNode>, result: &mut Vec<String>) {
    if node.left.is_none() && node.right.is_none() {
        let mut ans = String::new();
        for n in path.iter() {
            ans.push_str(&n.val.to_string());
            ans.push_str("->");
        }
        ans.push_str(&node.val.to_string());
        result.push(ans);
    }

    if let Some(left) = &node.left {
        path.push(node);
        collect_paths(left, path, result);
        path.pop();
    }

    if let Some(right) = &node.right {
        path.push(node);
        collect_paths(right, path, result);
        path.pop();
    }
}

fn binary_tree_paths(root: &Option<Box<TreeNode>>) -> Vec<String> {
    let mut result = Vec::new();
    let mut path: Vec<&TreeNode> = Vec::new();
    if let Some(node) = root {
        collect_paths(node, &mut path, &mut result);
    }
    result
}
```

## Attribution

Adapted from [kamyu104/LeetCode-Solutions](https://github.com/kamyu104/LeetCode-Solutions/blob/master/Python/binary-tree-paths.py) (MIT License).

---

Played daily at [complexle.com](https://complexle.com).
