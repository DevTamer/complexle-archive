# Permutation in String

**Puzzle date:** 2026-11-30  
**Category:** sliding window  
**Time complexity:** `O(n + m)`  
**Space complexity:** `O(1)`

## Explanation

The dominant cost is building the Counter from s1 (length n) plus the single sliding-window loop over s2 (length m). Each loop iteration does a constant number of dictionary lookups and updates as the window adds one character on the right and removes one on the left, so total time is O(n + m). Space is O(1): the counts table has one slot per possible character (a fixed 256-entry array in C++ and Rust; in Python the Counter's keys are bounded by the alphabet), no matter how long the strings are. The most tempting wrong time answer is O(n * m), which is what you would get by building and comparing a fresh frequency map for every window. This code avoids that by updating counts incrementally and tracking how many characters are still needed in l.

## Implementations

All three implement the same algorithm, so they share the same time and
space complexity — only the language differs.

### Python

```python
def check_inclusion(s1: str, s2: str) -> bool:
    counts = Counter(s1)
    l = len(s1)
    for i in range(len(s2)):
        if counts[s2[i]] > 0:
            l -= 1
        counts[s2[i]] -= 1
        if l == 0:
            return True
        start = i + 1 - len(s1)
        if start >= 0:
            counts[s2[start]] += 1
            if counts[s2[start]] > 0:
                l += 1
    return False
```

### C++

```cpp
bool checkInclusion(const std::string& s1, const std::string& s2) {
    std::vector<int> counts(256, 0);
    for (unsigned char c : s1)
        counts[c]++;
    int l = s1.size();
    int m = s1.size();
    for (int i = 0; i < (int)s2.size(); i++) {
        if (counts[(unsigned char)s2[i]] > 0)
            l--;
        counts[(unsigned char)s2[i]]--;
        if (l == 0)
            return true;
        int start = i + 1 - m;
        if (start >= 0) {
            counts[(unsigned char)s2[start]]++;
            if (counts[(unsigned char)s2[start]] > 0)
                l++;
        }
    }
    return false;
}
```

### Rust

```rust
fn check_inclusion(s1: &str, s2: &str) -> bool {
    let a = s1.as_bytes();
    let b = s2.as_bytes();
    let mut counts = [0i32; 256];
    for &c in a {
        counts[c as usize] += 1;
    }
    let m = a.len() as i32;
    let mut l = m;
    for i in 0..b.len() {
        if counts[b[i] as usize] > 0 {
            l -= 1;
        }
        counts[b[i] as usize] -= 1;
        if l == 0 {
            return true;
        }
        let start = i as i32 + 1 - m;
        if start >= 0 {
            let idx = b[start as usize] as usize;
            counts[idx] += 1;
            if counts[idx] > 0 {
                l += 1;
            }
        }
    }
    false
}
```

## Attribution

Adapted from [kamyu104/LeetCode-Solutions](https://github.com/kamyu104/LeetCode-Solutions/blob/master/Python/permutation-in-string.py) (MIT License).

---

Played daily at [complexle.com](https://complexle.com).
