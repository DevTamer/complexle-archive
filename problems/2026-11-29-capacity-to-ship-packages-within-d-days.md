# Capacity To Ship Packages Within D Days

**Puzzle date:** 2026-11-29  
**Category:** binary search  
**Time complexity:** `O(n log S)`  
**Space complexity:** `O(1)`

## Explanation

The dominant cost is the binary search over capacities from max(weights) to sum(weights), where n is the number of packages and S is the total weight. Each step calls possible(mid), which scans all n weights once, and the search range halves each time, so it takes about log S steps, giving O(n log S). You might be tempted by O(n log n), but the binary search runs over the range of weight values, not over the indices of the array, so its step count depends on S rather than n. Space is O(1) because only a few counters and bounds are stored, with no extra arrays or recursion.

## Implementations

All three implement the same algorithm, so they share the same time and
space complexity — only the language differs.

### Python

```python
def ship_within_days(weights: list[int], days: int) -> int:
    def possible(mid: int) -> bool:
        result, curr = 1, 0
        for w in weights:
            if curr + w > mid:
                result += 1
                curr = 0
            curr += w
        return result <= days

    left, right = max(weights), sum(weights)
    while left <= right:
        mid = left + (right - left) // 2
        if possible(mid):
            right = mid - 1
        else:
            left = mid + 1
    return left
```

### C++

```cpp
bool possible(const std::vector<int>& weights, int days, int mid) {
    int result = 1, curr = 0;
    for (int w : weights) {
        if (curr + w > mid) {
            result++;
            curr = 0;
        }
        curr += w;
    }
    return result <= days;
}

int shipWithinDays(std::vector<int>& weights, int days) {
    int left = *std::max_element(weights.begin(), weights.end());
    int right = std::accumulate(weights.begin(), weights.end(), 0);
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (possible(weights, days, mid))
            right = mid - 1;
        else
            left = mid + 1;
    }
    return left;
}
```

### Rust

```rust
fn possible(weights: &[i32], days: i32, mid: i32) -> bool {
    let mut result = 1;
    let mut curr = 0;
    for &w in weights {
        if curr + w > mid {
            result += 1;
            curr = 0;
        }
        curr += w;
    }
    result <= days
}

fn ship_within_days(weights: &[i32], days: i32) -> i32 {
    let mut left = *weights.iter().max().unwrap();
    let mut right: i32 = weights.iter().sum();
    while left <= right {
        let mid = left + (right - left) / 2;
        if possible(weights, days, mid) {
            right = mid - 1;
        } else {
            left = mid + 1;
        }
    }
    left
}
```

## Attribution

Adapted from [kamyu104/LeetCode-Solutions](https://github.com/kamyu104/LeetCode-Solutions/blob/master/Python/capacity-to-ship-packages-within-d-days.py) (MIT License).

---

Played daily at [complexle.com](https://complexle.com).
