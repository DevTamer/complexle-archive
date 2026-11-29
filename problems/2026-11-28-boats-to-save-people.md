# Boats to Save People

**Puzzle date:** 2026-11-28  
**Category:** two pointers  
**Time complexity:** `O(n log n)`  
**Space complexity:** `O(n)`

## Explanation

The dominant cost is the call to people.sort(), which takes O(n log n) time. After sorting, the two-pointer loop moves right down by one every iteration, so it runs at most n times and adds only O(n), which the sort outweighs. You might be tempted to answer O(n) because the main loop is linear, but that ignores the sort that runs first. For space, the stable sort (Timsort in Python, std::stable_sort in C++, slice::sort in Rust) uses an O(n) merge buffer, even though the pointers themselves need only constant extra space.

## Implementations

All three implement the same algorithm, so they share the same time and
space complexity — only the language differs.

### Python

```python
def num_rescue_boats(people: list[int], limit: int) -> int:
    people.sort()
    result = 0
    left, right = 0, len(people) - 1
    while left <= right:
        result += 1
        if people[left] + people[right] <= limit:
            left += 1
        right -= 1
    return result
```

### C++

```cpp
int numRescueBoats(std::vector<int>& people, int limit) {
    std::stable_sort(people.begin(), people.end());
    int result = 0;
    int left = 0, right = (int)people.size() - 1;
    while (left <= right) {
        result++;
        if (people[left] + people[right] <= limit)
            left++;
        right--;
    }
    return result;
}
```

### Rust

```rust
fn num_rescue_boats(people: &mut [i32], limit: i32) -> i32 {
    people.sort();
    let mut result = 0;
    let mut left: usize = 0;
    let mut right = people.len() as isize - 1;
    while (left as isize) <= right {
        result += 1;
        if people[left] + people[right as usize] <= limit {
            left += 1;
        }
        right -= 1;
    }
    result
}
```

## Attribution

Adapted from [kamyu104/LeetCode-Solutions](https://github.com/kamyu104/LeetCode-Solutions/blob/master/Python/boats-to-save-people.py) (MIT License).

---

Played daily at [complexle.com](https://complexle.com).
