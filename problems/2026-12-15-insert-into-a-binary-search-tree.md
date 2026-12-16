# Insert into a Binary Search Tree

**Puzzle date:** 2026-12-15  
**Category:** tree  
**Time complexity:** `O(h)`  
**Space complexity:** `O(1)`

## Explanation

The dominant cost is the while loop that walks from the root down to a leaf, moving one level per step. Each iteration does constant work (one comparison and one pointer move), so the total time is proportional to the tree height h. That is O(log n) for a balanced tree but O(n) for a skewed one. It is tempting to say O(log n), but nothing here keeps the tree balanced, so you can only promise O(h). Space is O(1), not O(h), because the walk is iterative with just two pointers (curr and parent), so no call stack builds up like it would in a recursive version.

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


def insert_into_bst(root: TreeNode | None, val: int) -> TreeNode | None:
    curr, parent = root, None
    while curr:
        parent = curr
        if val <= curr.val:
            curr = curr.left
        else:
            curr = curr.right
    if not parent:
        root = TreeNode(val)
    elif val <= parent.val:
        parent.left = TreeNode(val)
    else:
        parent.right = TreeNode(val)
    return root
```

### C++

```cpp
struct TreeNode {
    int val;
    TreeNode *left;
    TreeNode *right;
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

TreeNode* insertIntoBST(TreeNode* root, int val) {
    TreeNode *curr = root, *parent = nullptr;
    while (curr) {
        parent = curr;
        if (val <= curr->val)
            curr = curr->left;
        else
            curr = curr->right;
    }
    if (!parent)
        root = new TreeNode(val);
    else if (val <= parent->val)
        parent->left = new TreeNode(val);
    else
        parent->right = new TreeNode(val);
    return root;
}
```

### Rust

```rust
pub struct TreeNode {
    pub val: i32,
    pub left: Option<Box<TreeNode>>,
    pub right: Option<Box<TreeNode>>,
}

impl TreeNode {
    pub fn new(val: i32) -> Self {
        TreeNode { val, left: None, right: None }
    }
}

fn insert_into_bst(mut root: Option<Box<TreeNode>>, val: i32) -> Option<Box<TreeNode>> {
    let mut curr = &mut root;
    while curr.is_some() {
        let node = curr.as_mut().unwrap();
        curr = if val <= node.val {
            &mut node.left
        } else {
            &mut node.right
        };
    }
    *curr = Some(Box::new(TreeNode::new(val)));
    root
}
```

## Attribution

Adapted from [kamyu104/LeetCode-Solutions](https://github.com/kamyu104/LeetCode-Solutions/blob/master/Python/insert-into-a-binary-search-tree.py) (MIT License).

---

Played daily at [complexle.com](https://complexle.com).
