# Permutations II

**Puzzle date:** 2026-12-22  
**Category:** backtracking  
**Time complexity:** `O(n * n!)`  
**Space complexity:** `O(n * n!)`

## Explanation

The dominant cost is the backtracking tree, which in the worst case (all values distinct) has n! leaves, one per permutation. Each leaf copies the n-element list with cur[:], and every node scans all n indices in its for loop, so total work is O(n * n!). The output list holds up to n! permutations of length n each, so space is O(n * n!), while the recursion stack, used array, and cur only add O(n). The tempting answer O(n!) ignores that building and copying each permutation costs n steps. The duplicate-skipping check only prunes work when values repeat, so it does not improve the worst case.

## Implementations

All three implement the same algorithm, so they share the same time and
space complexity — only the language differs.

### Python

```python
def permute_unique(nums: list[int]) -> list[list[int]]:
    nums = sorted(nums)
    result = []
    used = [False] * len(nums)
    cur = []

    def backtrack() -> None:
        if len(cur) == len(nums):
            result.append(cur[:])
            return
        for i in range(len(nums)):
            if used[i] or (i > 0 and nums[i - 1] == nums[i] and not used[i - 1]):
                continue
            used[i] = True
            cur.append(nums[i])
            backtrack()
            cur.pop()
            used[i] = False

    backtrack()
    return result
```

### C++

```cpp
void permuteUniqueRecu(std::vector<std::vector<int>>& result, std::vector<bool>& used,
                       std::vector<int>& cur, const std::vector<int>& nums) {
    if (cur.size() == nums.size()) {
        result.push_back(cur);
        return;
    }
    for (int i = 0; i < (int)nums.size(); i++) {
        if (used[i] || (i > 0 && nums[i - 1] == nums[i] && !used[i - 1]))
            continue;
        used[i] = true;
        cur.push_back(nums[i]);
        permuteUniqueRecu(result, used, cur, nums);
        cur.pop_back();
        used[i] = false;
    }
}

std::vector<std::vector<int>> permuteUnique(std::vector<int> nums) {
    std::sort(nums.begin(), nums.end());
    std::vector<std::vector<int>> result;
    std::vector<bool> used(nums.size(), false);
    std::vector<int> cur;
    permuteUniqueRecu(result, used, cur, nums);
    return result;
}
```

### Rust

```rust
fn permute_unique_recu(
    result: &mut Vec<Vec<i32>>,
    used: &mut Vec<bool>,
    cur: &mut Vec<i32>,
    nums: &[i32],
) {
    if cur.len() == nums.len() {
        result.push(cur.clone());
        return;
    }
    for i in 0..nums.len() {
        if used[i] || (i > 0 && nums[i - 1] == nums[i] && !used[i - 1]) {
            continue;
        }
        used[i] = true;
        cur.push(nums[i]);
        permute_unique_recu(result, used, cur, nums);
        cur.pop();
        used[i] = false;
    }
}

fn permute_unique(nums: &[i32]) -> Vec<Vec<i32>> {
    let mut nums = nums.to_vec();
    nums.sort();
    let mut result = Vec::new();
    let mut used = vec![false; nums.len()];
    let mut cur = Vec::new();
    permute_unique_recu(&mut result, &mut used, &mut cur, &nums);
    result
}
```

## Attribution

Adapted from [kamyu104/LeetCode-Solutions](https://github.com/kamyu104/LeetCode-Solutions/blob/master/Python/permutations-ii.py) (MIT License).

---

Played daily at [complexle.com](https://complexle.com).
