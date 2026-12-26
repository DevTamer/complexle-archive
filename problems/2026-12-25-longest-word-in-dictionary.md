# Longest Word in Dictionary

**Puzzle date:** 2026-12-25  
**Category:** trie  
**Time complexity:** `O(S)`  
**Space complexity:** `O(S)`

## Explanation

Here S is the total number of characters across all words, n is the number of words, and L is the longest word length. The main cost is building the trie: the nested loop over every word and every character does one setdefault per character, which is O(S) total. The stack-based traversal only goes deeper from nodes marked '_end', so it visits each trie node at most once, and there are at most S nodes. The word comparison `word < result` runs only when the lengths are equal, and it costs at most the word's length; summed over all visited word nodes, that is still bounded by S. You might expect O(S log S) because the classic solution sorts the words first, but this code never sorts, and the trie gives the lexicographic tie-breaking directly. The trie itself can hold up to S nodes (one per character when words share no prefixes), and the stack holds at most that many nodes, so space is O(S) rather than O(n).

## Implementations

All three implement the same algorithm, so they share the same time and
space complexity — only the language differs.

### Python

```python
def longest_word(words: list[str]) -> str:
    trie: dict = {}
    for i, word in enumerate(words):
        node = trie
        for ch in word:
            node = node.setdefault(ch, {})
        node["_end"] = i

    stack = [v for k, v in trie.items() if k != "_end"]
    result = ""
    while stack:
        curr = stack.pop()
        if "_end" in curr:
            word = words[curr["_end"]]
            if len(word) > len(result) or (len(word) == len(result) and word < result):
                result = word
            stack.extend(v for k, v in curr.items() if k != "_end")
    return result
```

### C++

```cpp
struct TrieNode {
    int end = -1;
    std::array<int, 26> next;
    TrieNode() { next.fill(-1); }
};

std::string longestWord(std::vector<std::string>& words) {
    std::vector<TrieNode> nodes(1);
    for (int i = 0; i < (int)words.size(); i++) {
        int cur = 0;
        for (char c : words[i]) {
            int idx = c - 'a';
            if (nodes[cur].next[idx] == -1) {
                int newId = nodes.size();
                nodes.emplace_back();
                nodes[cur].next[idx] = newId;
            }
            cur = nodes[cur].next[idx];
        }
        nodes[cur].end = i;
    }

    std::vector<int> stack;
    for (int child : nodes[0].next) {
        if (child != -1)
            stack.push_back(child);
    }
    std::string result;
    while (!stack.empty()) {
        int curr = stack.back();
        stack.pop_back();
        if (nodes[curr].end != -1) {
            const std::string& word = words[nodes[curr].end];
            if (word.size() > result.size() || (word.size() == result.size() && word < result))
                result = word;
            for (int child : nodes[curr].next) {
                if (child != -1)
                    stack.push_back(child);
            }
        }
    }
    return result;
}
```

### Rust

```rust
struct TrieNode {
    children: [usize; 26],
    end: Option<usize>,
}

fn new_node() -> TrieNode {
    TrieNode { children: [0; 26], end: None }
}

fn longest_word(words: &[&str]) -> String {
    let mut nodes = vec![new_node()];
    for (i, word) in words.iter().enumerate() {
        let mut cur = 0;
        for b in word.bytes() {
            let idx = (b - b'a') as usize;
            if nodes[cur].children[idx] == 0 {
                nodes.push(new_node());
                let new_id = nodes.len() - 1;
                nodes[cur].children[idx] = new_id;
            }
            cur = nodes[cur].children[idx];
        }
        nodes[cur].end = Some(i);
    }

    let mut stack: Vec<usize> = nodes[0].children.iter().copied().filter(|&c| c != 0).collect();
    let mut result: &str = "";
    while let Some(curr) = stack.pop() {
        if let Some(idx) = nodes[curr].end {
            let word = words[idx];
            if word.len() > result.len() || (word.len() == result.len() && word < result) {
                result = word;
            }
            for &child in nodes[curr].children.iter() {
                if child != 0 {
                    stack.push(child);
                }
            }
        }
    }
    result.to_string()
}
```

## Attribution

Adapted from [kamyu104/LeetCode-Solutions](https://github.com/kamyu104/LeetCode-Solutions/blob/master/Python/longest-word-in-dictionary.py) (MIT License).

---

Played daily at [complexle.com](https://complexle.com).
