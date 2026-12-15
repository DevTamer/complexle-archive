# Convert Sorted Array to Binary Search Tree

**Puzzle date:** 2026-12-14  
**Category:** tree  
**Time complexity:** `O(n)`  
**Space complexity:** `O(n)`

## Explanation

The dominant cost is the recursive build function, which is called once for each element plus once for each empty range, so it makes about 2n+1 calls in total. Each call does constant work: perfect_tree_pivot uses bit_length and a few arithmetic operations, then one TreeNode is created, so total time is O(n). Space is O(n) because you allocate n tree nodes, while the recursion depth stays only O(log n) since the pivot splits the range nearly in half. The tempting O(n log n) answer is wrong because no level of recursion copies or scans subarrays; it only passes start and end indices, so the work per call never grows with the range size.

## Implementations

All three implement the same algorithm, so they share the same time and
space complexity — only the language differs.

### Python

```python
class TreeNode:
    def __init__(self, val: int):
        self.val = val
        self.left = None
        self.right = None


def perfect_tree_pivot(n: int) -> int:
    x = 1 << (n.bit_length() - 1)
    if x // 2 - 1 <= n - x:
        return x - 1
    return n - x // 2


def build(nums: list[int], start: int, end: int) -> TreeNode | None:
    if start == end:
        return None
    mid = start + perfect_tree_pivot(end - start)
    node = TreeNode(nums[mid])
    node.left = build(nums, start, mid)
    node.right = build(nums, mid + 1, end)
    return node


def sorted_array_to_bst(nums: list[int]) -> TreeNode | None:
    return build(nums, 0, len(nums))
```

### C++

```cpp
struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

int perfectTreePivot(int n) {
    int x = 1 << (31 - __builtin_clz(n));
    if (x / 2 - 1 <= n - x)
        return x - 1;
    return n - x / 2;
}

TreeNode* build(std::vector<int>& nums, int start, int end) {
    if (start == end)
        return nullptr;
    int mid = start + perfectTreePivot(end - start);
    TreeNode* node = new TreeNode(nums[mid]);
    node->left = build(nums, start, mid);
    node->right = build(nums, mid + 1, end);
    return node;
}

TreeNode* sortedArrayToBST(std::vector<int>& nums) {
    return build(nums, 0, (int)nums.size());
}
```

### Rust

```rust
pub struct TreeNode {
    pub val: i32,
    pub left: Option<Box<TreeNode>>,
    pub right: Option<Box<TreeNode>>,
}

fn perfect_tree_pivot(n: usize) -> usize {
    let x = 1usize << (usize::BITS - 1 - n.leading_zeros());
    if x / 2 <= n - x + 1 {
        x - 1
    } else {
        n - x / 2
    }
}

fn build(nums: &[i32], start: usize, end: usize) -> Option<Box<TreeNode>> {
    if start == end {
        return None;
    }
    let mid = start + perfect_tree_pivot(end - start);
    Some(Box::new(TreeNode {
        val: nums[mid],
        left: build(nums, start, mid),
        right: build(nums, mid + 1, end),
    }))
}

fn sorted_array_to_bst(nums: &[i32]) -> Option<Box<TreeNode>> {
    build(nums, 0, nums.len())
}
```

## Attribution

Adapted from [kamyu104/LeetCode-Solutions](https://github.com/kamyu104/LeetCode-Solutions/blob/master/Python/convert-sorted-array-to-binary-search-tree.py) (MIT License).

---

Played daily at [complexle.com](https://complexle.com).
