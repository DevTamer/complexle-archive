# Next Permutation

**Puzzle date:** 2026-12-02  
**Category:** arrays  
**Time complexity:** `O(n)`  
**Space complexity:** `O(1)`

## Explanation

The cost comes from three passes over the list, each running one after the other: the backward scan to find the pivot k, the backward scan to find the swap partner, and the two-pointer loop that reverses the suffix. Each pass touches every element at most once, and none of the loops is nested inside another, so the total work is a constant multiple of n, giving O(n). The early-exit nums.reverse() branch is also linear. You might be tempted by O(n²) because there are several loops, but they add together rather than multiply, and the swap search breaks as soon as it finds a match. Space is O(1) because all changes happen in place, using only a few index variables.

## Implementations

All three implement the same algorithm, so they share the same time and
space complexity — only the language differs.

### Python

```python
def next_permutation(nums: list[int]) -> None:
    n = len(nums)
    k = -1
    for i in range(n - 2, -1, -1):
        if nums[i] < nums[i + 1]:
            k = i
            break
    if k == -1:
        nums.reverse()
        return
    for i in range(n - 1, k, -1):
        if nums[i] > nums[k]:
            nums[k], nums[i] = nums[i], nums[k]
            break
    left, right = k + 1, n - 1
    while left < right:
        nums[left], nums[right] = nums[right], nums[left]
        left += 1
        right -= 1
```

### C++

```cpp
void nextPermutation(std::vector<int>& nums) {
    int n = nums.size();
    int pivot = -1;
    for (int i = n - 2; i >= 0; i--) {
        if (nums[i] < nums[i + 1]) {
            pivot = i;
            break;
        }
    }
    if (pivot == -1) {
        std::reverse(nums.begin(), nums.end());
        return;
    }
    for (int i = n - 1; i > pivot; i--) {
        if (nums[i] > nums[pivot]) {
            std::swap(nums[i], nums[pivot]);
            break;
        }
    }
    std::reverse(nums.begin() + pivot + 1, nums.end());
}
```

### Rust

```rust
fn next_permutation(nums: &mut [i32]) {
    let n = nums.len();
    if n < 2 {
        return;
    }
    let mut pivot: Option<usize> = None;
    for i in (0..n - 1).rev() {
        if nums[i] < nums[i + 1] {
            pivot = Some(i);
            break;
        }
    }
    let k = match pivot {
        Some(k) => k,
        None => {
            nums.reverse();
            return;
        }
    };
    for i in ((k + 1)..n).rev() {
        if nums[i] > nums[k] {
            nums.swap(i, k);
            break;
        }
    }
    nums[k + 1..].reverse();
}
```

## Attribution

Adapted from [kamyu104/LeetCode-Solutions](https://github.com/kamyu104/LeetCode-Solutions/blob/master/Python/next-permutation.py) (MIT License).

---

Played daily at [complexle.com](https://complexle.com).
