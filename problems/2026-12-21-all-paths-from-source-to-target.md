# All Paths From Source to Target

**Puzzle date:** 2026-12-21  
**Category:** backtracking  
**Time complexity:** `O(2^n * n)`  
**Space complexity:** `O(2^n * n)`

## Explanation

The dominant cost is the number of source-to-target paths the DFS enumerates, plus copying each one with path[:]. In a DAG with n nodes, there can be up to 2^(n-2) distinct paths from 0 to n-1, because each intermediate node can be either included or skipped. Each path can be up to n nodes long, so copying it costs O(n), giving O(2^n * n) total time; the output list holding all those paths also needs O(2^n * n) space. The tempting answer O(2^n) misses the O(n) cost of copying and storing every path. O(n) space only counts the recursion stack and current path, not the result you must return.

## Implementations

All three implement the same algorithm, so they share the same time and
space complexity — only the language differs.

### Python

```python
def all_paths_source_target(graph: list[list[int]]) -> list[list[int]]:
    def dfs(curr: int, path: list[int], result: list[list[int]]) -> None:
        if curr == len(graph) - 1:
            result.append(path[:])
            return
        for node in graph[curr]:
            path.append(node)
            dfs(node, path, result)
            path.pop()

    result = []
    dfs(0, [0], result)
    return result
```

### C++

```cpp
void dfsPaths(const std::vector<std::vector<int>>& graph, int curr,
              std::vector<int>& path, std::vector<std::vector<int>>& result) {
    if (curr == (int)graph.size() - 1) {
        result.push_back(path);
        return;
    }
    for (int node : graph[curr]) {
        path.push_back(node);
        dfsPaths(graph, node, path, result);
        path.pop_back();
    }
}

std::vector<std::vector<int>> allPathsSourceTarget(std::vector<std::vector<int>>& graph) {
    std::vector<std::vector<int>> result;
    std::vector<int> path{0};
    dfsPaths(graph, 0, path, result);
    return result;
}
```

### Rust

```rust
fn dfs_paths(graph: &[Vec<i32>], curr: usize, path: &mut Vec<i32>, result: &mut Vec<Vec<i32>>) {
    if curr == graph.len() - 1 {
        result.push(path.clone());
        return;
    }
    for &node in &graph[curr] {
        path.push(node);
        dfs_paths(graph, node as usize, path, result);
        path.pop();
    }
}

fn all_paths_source_target(graph: &[Vec<i32>]) -> Vec<Vec<i32>> {
    let mut result = Vec::new();
    let mut path = vec![0];
    dfs_paths(graph, 0, &mut path, &mut result);
    result
}
```

## Attribution

Adapted from [kamyu104/LeetCode-Solutions](https://github.com/kamyu104/LeetCode-Solutions/blob/master/Python/all-paths-from-source-to-target.py) (MIT License).

---

Played daily at [complexle.com](https://complexle.com).
