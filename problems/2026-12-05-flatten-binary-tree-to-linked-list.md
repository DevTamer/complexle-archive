# Flatten Binary Tree to Linked List

**Puzzle date:** 2026-12-05  
**Category:** tree  
**Time complexity:** `O(n)`  
**Space complexity:** `O(h)`

## Explanation

The dominant cost is the recursion in flatten_recu, which visits every node exactly once in reverse preorder (right subtree, then left subtree, then the node itself). Each call does only constant work, two pointer assignments, so you get O(n) time overall. Space comes from the call stack, which grows as deep as the tree height h. That is O(log n) for a balanced tree and O(n) for a skewed one. You might guess O(n log n) or O(n²) time, as other flatten methods repeatedly search for the rightmost node of a subtree, but here the list_head that gets passed along avoids any such repeated walks.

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


def flatten_recu(root: TreeNode | None, list_head: TreeNode | None) -> TreeNode | None:
    if root:
        list_head = flatten_recu(root.right, list_head)
        list_head = flatten_recu(root.left, list_head)
        root.right = list_head
        root.left = None
        return root
    return list_head


def flatten(root: TreeNode | None) -> None:
    flatten_recu(root, None)
```

### C++

```cpp
struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

TreeNode* flattenRecu(TreeNode* root, TreeNode* listHead) {
    if (root) {
        listHead = flattenRecu(root->right, listHead);
        listHead = flattenRecu(root->left, listHead);
        root->right = listHead;
        root->left = nullptr;
        return root;
    }
    return listHead;
}

void flatten(TreeNode* root) {
    flattenRecu(root, nullptr);
}
```

### Rust

```rust
struct TreeNode {
    val: i32,
    left: Option<Box<TreeNode>>,
    right: Option<Box<TreeNode>>,
}

fn flatten_recu(root: Option<Box<TreeNode>>, list_head: Option<Box<TreeNode>>) -> Option<Box<TreeNode>> {
    match root {
        Some(mut node) => {
            let head = flatten_recu(node.right.take(), list_head);
            let head = flatten_recu(node.left.take(), head);
            node.right = head;
            node.left = None;
            Some(node)
        }
        None => list_head,
    }
}

fn flatten(root: &mut Option<Box<TreeNode>>) {
    *root = flatten_recu(root.take(), None);
}
```

## Attribution

Adapted from [kamyu104/LeetCode-Solutions](https://github.com/kamyu104/LeetCode-Solutions/blob/master/Python/flatten-binary-tree-to-linked-list.py) (MIT License).

---

Played daily at [complexle.com](https://complexle.com).
