# Delete Node in a BST

**Puzzle date:** 2026-12-19  
**Category:** tree  
**Time complexity:** `O(h)`  
**Space complexity:** `O(h)`

## Explanation

The dominant cost is the walk from the root down a single path to the key, plus at most one more downward walk to find and remove the in-order successor, where h is the tree's height. Each recursive call goes into only one child, so you never branch. The successor search and the second delete_node call both run down the right subtree, which is still bounded by h. The successor deletion ends quickly because the successor has no left child. The recursion stack holds one frame per level, giving O(h) space. The tempting answer O(log n) is only true for balanced trees; a skewed BST makes h equal to n, so O(h) is the precise bound.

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


def delete_node(root: TreeNode | None, key: int) -> TreeNode | None:
    if not root:
        return root

    if root.val > key:
        root.left = delete_node(root.left, key)
    elif root.val < key:
        root.right = delete_node(root.right, key)
    else:
        if not root.left:
            return root.right
        elif not root.right:
            return root.left
        else:
            successor = root.right
            while successor.left:
                successor = successor.left
            root.val = successor.val
            root.right = delete_node(root.right, successor.val)

    return root
```

### C++

```cpp
struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

TreeNode* deleteNode(TreeNode* root, int key) {
    if (!root)
        return nullptr;
    if (root->val > key) {
        root->left = deleteNode(root->left, key);
    } else if (root->val < key) {
        root->right = deleteNode(root->right, key);
    } else {
        if (!root->left) {
            TreeNode* right = root->right;
            delete root;
            return right;
        } else if (!root->right) {
            TreeNode* left = root->left;
            delete root;
            return left;
        } else {
            TreeNode* successor = root->right;
            while (successor->left)
                successor = successor->left;
            root->val = successor->val;
            root->right = deleteNode(root->right, successor->val);
        }
    }
    return root;
}
```

### Rust

```rust
#[derive(Debug)]
pub struct TreeNode {
    pub val: i32,
    pub left: Option<Box<TreeNode>>,
    pub right: Option<Box<TreeNode>>,
}

fn delete_node(root: Option<Box<TreeNode>>, key: i32) -> Option<Box<TreeNode>> {
    match root {
        None => None,
        Some(mut node) => {
            if node.val > key {
                node.left = delete_node(node.left.take(), key);
                Some(node)
            } else if node.val < key {
                node.right = delete_node(node.right.take(), key);
                Some(node)
            } else {
                match (node.left.take(), node.right.take()) {
                    (None, right) => right,
                    (left, None) => left,
                    (left, Some(right)) => {
                        let mut successor = &right;
                        while let Some(l) = &successor.left {
                            successor = l;
                        }
                        let sv = successor.val;
                        node.val = sv;
                        node.left = left;
                        node.right = delete_node(Some(right), sv);
                        Some(node)
                    }
                }
            }
        }
    }
}
```

## Attribution

Adapted from [kamyu104/LeetCode-Solutions](https://github.com/kamyu104/LeetCode-Solutions/blob/master/Python/delete-node-in-a-bst.py) (MIT License).

---

Played daily at [complexle.com](https://complexle.com).
