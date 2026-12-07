# Populating Next Right Pointers in Each Node

**Puzzle date:** 2026-12-06  
**Category:** tree  
**Time complexity:** `O(n)`  
**Space complexity:** `O(1)`

## Explanation

The dominant cost is the inner while loop, which walks across each level of the perfect binary tree using the next pointers already set on that level. Each node is visited a constant number of times as cur, and the outer loop simply drops head down one level via head.left, so the total work across all levels sums to the number of nodes, O(n). Only a couple of pointer variables (head, cur) are used, with no queue or recursion stack, so the extra space is O(1). You might be tempted by O(n log n) because there are log n levels and an inner loop, but the inner loop's length shrinks geometrically going up the tree, so the levels together contain only n nodes, not n per level.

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
        self.next = None


def connect(root: TreeNode | None) -> TreeNode | None:
    head = root
    while head:
        cur = head
        while cur and cur.left:
            cur.left.next = cur.right
            if cur.next:
                cur.right.next = cur.next.left
            cur = cur.next
        head = head.left
    return root
```

### C++

```cpp
struct Node {
    int val;
    Node* left;
    Node* right;
    Node* next;
    Node(int v) : val(v), left(nullptr), right(nullptr), next(nullptr) {}
};

Node* connect(Node* root) {
    Node* head = root;
    while (head) {
        Node* cur = head;
        while (cur && cur->left) {
            cur->left->next = cur->right;
            if (cur->next)
                cur->right->next = cur->next->left;
            cur = cur->next;
        }
        head = head->left;
    }
    return root;
}
```

### Rust

```rust
type Link = Option<Rc<RefCell<TreeNode>>>;

struct TreeNode {
    val: i32,
    left: Link,
    right: Link,
    next: Link,
}

fn connect(root: Link) -> Link {
    let mut head = root.clone();
    while let Some(h) = head {
        let mut cur = Some(h.clone());
        while let Some(c) = cur {
            let left = c.borrow().left.clone();
            let right = c.borrow().right.clone();
            let Some(l) = left else { break };
            l.borrow_mut().next = right.clone();
            let nxt = c.borrow().next.clone();
            if let Some(n) = &nxt {
                if let Some(r) = &right {
                    r.borrow_mut().next = n.borrow().left.clone();
                }
            }
            cur = nxt;
        }
        head = h.borrow().left.clone();
    }
    root
}
```

## Attribution

Adapted from [kamyu104/LeetCode-Solutions](https://github.com/kamyu104/LeetCode-Solutions/blob/master/Python/populating-next-right-pointers-in-each-node.py) (MIT License).

---

Played daily at [complexle.com](https://complexle.com).
