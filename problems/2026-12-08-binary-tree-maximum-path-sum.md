# Binary Tree Maximum Path Sum

**Puzzle date:** 2026-12-08  
**Category:** tree  
**Time complexity:** `O(n)`  
**Space complexity:** `O(n)`

## Explanation

The dominant cost is the single while loop that drives an explicit-stack post-order traversal, visiting each node exactly twice. Step 1 pushes the node's children, and step 2 combines the children's results in constant time. You might expect O(n log n) or O(n²) because each subtree's best path seems to need re-scanning. That does not happen here, since each child's best downward path is stored once in a small one-element list and read in O(1). For space, the stack holds at most a couple of entries per level of the current root-to-node path, which is O(h) for tree height h. On a skewed, linked-list-like tree that height reaches n, so the worst case is O(n); O(log n) only holds for balanced trees.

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


def max_path_sum(root: TreeNode | None) -> int:
    result = float("-inf")
    root_ret = [0]
    stack = [(1, [root, root_ret])]
    while stack:
        step, params = stack.pop()
        if step == 1:
            node, ret = params
            if not node:
                continue
            left_ret, right_ret = [0], [0]
            stack.append((2, [node, left_ret, right_ret, ret]))
            stack.append((1, [node.right, right_ret]))
            stack.append((1, [node.left, left_ret]))
        else:
            node, left_ret, right_ret, ret = params
            result = max(result, node.val + max(left_ret[0], 0) + max(right_ret[0], 0))
            ret[0] = node.val + max(left_ret[0], right_ret[0], 0)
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

struct Frame {
    int step;
    TreeNode* node;
    std::shared_ptr<int> r1;
    std::shared_ptr<int> r2;
    std::shared_ptr<int> ret;
};

int maxPathSum(TreeNode* root) {
    int result = INT_MIN;
    std::vector<Frame> stk;
    stk.push_back({1, root, nullptr, nullptr, std::make_shared<int>(0)});
    while (!stk.empty()) {
        Frame f = stk.back();
        stk.pop_back();
        if (f.step == 1) {
            if (!f.node)
                continue;
            auto r1 = std::make_shared<int>(0);
            auto r2 = std::make_shared<int>(0);
            stk.push_back({2, f.node, r1, r2, f.ret});
            stk.push_back({1, f.node->right, nullptr, nullptr, r2});
            stk.push_back({1, f.node->left, nullptr, nullptr, r1});
        } else {
            int a = *f.r1;
            int b = *f.r2;
            result = std::max(result, f.node->val + std::max(a, 0) + std::max(b, 0));
            *f.ret = f.node->val + std::max({a, b, 0});
        }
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

enum Task<'a> {
    Divide(Option<&'a TreeNode>, Rc<Cell<i32>>),
    Conquer(&'a TreeNode, Rc<Cell<i32>>, Rc<Cell<i32>>, Rc<Cell<i32>>),
}

fn max_path_sum(root: &Option<Box<TreeNode>>) -> i32 {
    let mut result = i32::MIN;
    let mut stack = vec![Task::Divide(root.as_deref(), Rc::new(Cell::new(0)))];
    while let Some(task) = stack.pop() {
        match task {
            Task::Divide(None, _) => {}
            Task::Divide(Some(node), ret) => {
                let r1 = Rc::new(Cell::new(0));
                let r2 = Rc::new(Cell::new(0));
                stack.push(Task::Conquer(node, r1.clone(), r2.clone(), ret));
                stack.push(Task::Divide(node.right.as_deref(), r2));
                stack.push(Task::Divide(node.left.as_deref(), r1));
            }
            Task::Conquer(node, r1, r2, ret) => {
                let a = r1.get();
                let b = r2.get();
                result = result.max(node.val + a.max(0) + b.max(0));
                ret.set(node.val + a.max(b).max(0));
            }
        }
    }
    result
}
```

## Attribution

Adapted from [kamyu104/LeetCode-Solutions](https://github.com/kamyu104/LeetCode-Solutions/blob/master/Python/binary-tree-maximum-path-sum.py) (MIT License).

---

Played daily at [complexle.com](https://complexle.com).
