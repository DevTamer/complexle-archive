# Replace Words

**Puzzle date:** 2026-12-24  
**Category:** trie  
**Time complexity:** `O(D + S)`  
**Space complexity:** `O(D + S)`

## Explanation

Here D is the total number of characters across all dictionary words and S is the length of the sentence. The work splits into building the trie and processing the sentence. Building the trie visits each dictionary character once through setdefault, which costs O(D). For the sentence, split and join each pass over S characters, and each replace call walks the trie at most once per character of its word, with the prefix slice no longer than the word, so all of this totals O(S). Space is O(D) for the trie nodes plus O(S) for the split words and the output string. The tempting answer O(D * S) assumes you compare every word against every dictionary root, but the trie lets each sentence character be checked against all roots at once in a single pass.

## Implementations

All three implement the same algorithm, so they share the same time and
space complexity — only the language differs.

### Python

```python
def replace_words(dictionary: list[str], sentence: str) -> str:
    trie: dict = {}
    for word in dictionary:
        node = trie
        for c in word:
            node = node.setdefault(c, {})
        node["_end"] = True

    def replace(word: str) -> str:
        curr = trie
        for i, c in enumerate(word):
            if c not in curr:
                break
            curr = curr[c]
            if "_end" in curr:
                return word[:i + 1]
        return word

    return " ".join(replace(w) for w in sentence.split())
```

### C++

```cpp
struct TrieNode {
    std::unordered_map<char, int> next;
    bool isEnd = false;
};

std::string replaceWords(std::vector<std::string>& dictionary, const std::string& sentence) {
    std::vector<TrieNode> nodes(1);
    for (const auto& word : dictionary) {
        int cur = 0;
        for (char c : word) {
            auto it = nodes[cur].next.find(c);
            if (it == nodes[cur].next.end()) {
                nodes.emplace_back();
                int id = nodes.size() - 1;
                nodes[cur].next[c] = id;
                cur = id;
            } else {
                cur = it->second;
            }
        }
        nodes[cur].isEnd = true;
    }

    auto replace = [&](const std::string& word) {
        int cur = 0;
        for (int i = 0; i < (int)word.size(); i++) {
            auto it = nodes[cur].next.find(word[i]);
            if (it == nodes[cur].next.end())
                break;
            cur = it->second;
            if (nodes[cur].isEnd)
                return word.substr(0, i + 1);
        }
        return word;
    };

    std::istringstream iss(sentence);
    std::string w;
    std::string result;
    bool first = true;
    while (iss >> w) {
        if (!first)
            result += ' ';
        first = false;
        result += replace(w);
    }
    return result;
}
```

### Rust

```rust
#[derive(Default)]
struct TrieNode {
    children: HashMap<char, usize>,
    end: bool,
}

fn replace_words(dictionary: &[&str], sentence: &str) -> String {
    let mut nodes = vec![TrieNode::default()];
    for word in dictionary {
        let mut cur = 0;
        for c in word.chars() {
            if let Some(&nx) = nodes[cur].children.get(&c) {
                cur = nx;
            } else {
                nodes.push(TrieNode::default());
                let id = nodes.len() - 1;
                nodes[cur].children.insert(c, id);
                cur = id;
            }
        }
        nodes[cur].end = true;
    }

    let replace = |word: &str| -> String {
        let mut cur = 0;
        for (i, c) in word.char_indices() {
            match nodes[cur].children.get(&c) {
                None => break,
                Some(&nx) => {
                    cur = nx;
                    if nodes[cur].end {
                        return word[..i + c.len_utf8()].to_string();
                    }
                }
            }
        }
        word.to_string()
    };

    sentence
        .split_whitespace()
        .map(|w| replace(w))
        .collect::<Vec<String>>()
        .join(" ")
}
```

## Attribution

Adapted from [kamyu104/LeetCode-Solutions](https://github.com/kamyu104/LeetCode-Solutions/blob/master/Python/replace-words.py) (MIT License).

---

Played daily at [complexle.com](https://complexle.com).
