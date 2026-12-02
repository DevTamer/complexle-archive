# Find All Anagrams in a String

**Puzzle date:** 2026-12-01  
**Category:** sliding window  
**Time complexity:** `O(n + m)`  
**Space complexity:** `O(1)`

## Explanation

The dominant cost is the sliding-window loop over s (length n), plus a single pass over p (length m) to build the counts. Even though there is a while loop nested inside the for loop, the left pointer only ever moves forward and never passes right, so across the whole run it advances at most n times. That makes the total work linear: O(n + m). The tempting wrong answer is O(n * m) or O(n²), which you might guess from seeing nested loops, but because each character is added to and removed from the window at most once, the inner loop's work is spread out across the whole scan. Extra space is a fixed 26-slot count array, so it is O(1), not counting the output list.

## Implementations

All three implement the same algorithm, so they share the same time and
space complexity — only the language differs.

### Python

```python
def find_anagrams(s: str, p: str) -> list[int]:
    result = []
    cnts = [0] * 26
    for c in p:
        cnts[ord(c) - ord('a')] += 1

    left = 0
    for right in range(len(s)):
        cnts[ord(s[right]) - ord('a')] -= 1
        while left <= right and cnts[ord(s[right]) - ord('a')] < 0:
            cnts[ord(s[left]) - ord('a')] += 1
            left += 1
        if right - left + 1 == len(p):
            result.append(left)
    return result
```

### C++

```cpp
std::vector<int> findAnagrams(const std::string& s, const std::string& p) {
    std::vector<int> result;
    std::vector<int> cnts(26, 0);
    for (char c : p)
        cnts[c - 'a']++;

    int left = 0;
    int n = s.size();
    for (int right = 0; right < n; right++) {
        cnts[s[right] - 'a']--;
        while (left <= right && cnts[s[right] - 'a'] < 0) {
            cnts[s[left] - 'a']++;
            left++;
        }
        if (right - left + 1 == (int)p.size())
            result.push_back(left);
    }
    return result;
}
```

### Rust

```rust
fn find_anagrams(s: &str, p: &str) -> Vec<usize> {
    let sb = s.as_bytes();
    let mut result = Vec::new();
    let mut cnts = [0i32; 26];
    for &c in p.as_bytes() {
        cnts[(c - b'a') as usize] += 1;
    }

    let mut left = 0;
    for right in 0..sb.len() {
        cnts[(sb[right] - b'a') as usize] -= 1;
        while left <= right && cnts[(sb[right] - b'a') as usize] < 0 {
            cnts[(sb[left] - b'a') as usize] += 1;
            left += 1;
        }
        if right + 1 - left == p.len() {
            result.push(left);
        }
    }
    result
}
```

## Attribution

Adapted from [kamyu104/LeetCode-Solutions](https://github.com/kamyu104/LeetCode-Solutions/blob/master/Python/find-all-anagrams-in-a-string.py) (MIT License).

---

Played daily at [complexle.com](https://complexle.com).
