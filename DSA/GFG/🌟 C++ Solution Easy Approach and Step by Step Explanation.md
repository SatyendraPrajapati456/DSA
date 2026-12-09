# 🌟 C++ Solution  ||  Easy Approach and Step by Step Explanation

## 1. Problem Details

**Platform:** GeeksforGeeks

**Question Link:**
https://www.geeksforgeeks.org/problems/minimum-spanning-tree/1

**Question Name:** 🌟 C++ Solution  ||  Easy Approach and Step by Step Explanation

**Question Description:**

Refer to GeeksforGeeks problem statement.

## 2. Test Cases

### Test Case 1: Simple Triangle Graph

Input:
```text
V = 3, adj = [[[1, 5], [2, 1]], [[0, 5], [2, 3]], [[0, 1], [1, 3]]]
```

Output:
```text
4
```

Explanation:
Edges are (0,2) with weight 1 and (1,2) with weight 3. Total sum = 1 + 3 = 4.

### Test Case 2: Disconnected Components (Not possible in MST context, but for logic)

Input:
```text
V = 2, adj = [[[1, 10]], [[0, 10]]]
```

Output:
```text
10
```

Explanation:
Only one edge exists between node 0 and 1 with weight 10.

### Test Case 3: Star Graph

Input:
```text
V = 4, adj = [[[1, 1], [2, 2], [3, 3]], [[0, 1]], [[0, 2]], [[0, 3]]]
```

Output:
```text
6
```

Explanation:
Node 0 is connected to 1, 2, and 3. Sum = 1 + 2 + 3 = 6.

## 3. AI-Generated Approach

### Approach: Prim's Algorithm

Prim's algorithm builds the MST by starting from an arbitrary vertex and repeatedly adding the cheapest edge that connects a vertex in the MST to a vertex outside the MST.

**Step-by-Step Reasoning:**
1. Initialize a boolean array 'visited' of size V to track nodes included in the MST.
2. Use a Min-Priority Queue to store pairs of [node, weight], starting with node 0 and weight 0.
3. While the priority queue is not empty, extract the element with the minimum weight.
4. If the extracted node is already visited, skip it to avoid cycles.
5. Mark the node as visited, add its weight to the total MST sum.
6. Iterate through all neighbors of the current node; if a neighbor is not visited, push it into the priority queue with its edge weight.

**Why It Works:**
Prim's algorithm is a greedy strategy that maintains a cut between visited and unvisited nodes. By always picking the minimum weight edge crossing this cut, it ensures the property of a Minimum Spanning Tree according to the Cut Property of MSTs.

### Time Complexity

O(E log E) or O(E log V) where E is the number of edges and V is the number of vertices, due to priority queue operations.

### Space Complexity

O(V + E) to store the visited array and the priority queue elements.

## 4. Java Solution

### Required Concepts

- PriorityQueue
- Comparator
- Graph Traversal

### Original Accepted Submission

```java
class Solution {
    public int primMST(ArrayList<ArrayList<ArrayList<Integer>>> adj) {

        int V = adj.size();

        boolean[] visited = new boolean[V];

        PriorityQueue<int[]> pq = new PriorityQueue<>(
            (a, b) -> a[1] - b[1]
        );

        pq.add(new int[]{0, 0});

        int sum = 0;

        while (!pq.isEmpty()) {

            int[] curr = pq.poll();

            int node = curr[0];
            int weight = curr[1];

            if (visited[node]) {
                continue;
            }

            visited[node] = true;
            sum += weight;

            for (ArrayList<Integer> edge : adj.get(node)) {

                int next = edge.get(0);
                int wt = edge.get(1);

                if (!visited[next]) {
                    pq.add(new int[]{next, wt});
                }
            }
```

### AI-Generated Java Alternative

```java
import java.util.*;

class Solution {
    static int spanningTree(int V, int E, List<List<int[]>> adj) {
        boolean[] visited = new boolean[V];
        PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[1] - b[1]);

        pq.add(new int[]{0, 0});
        int sum = 0;

        while (!pq.isEmpty()) {
            int[] curr = pq.poll();
            int node = curr[0];
            int weight = curr[1];

            if (visited[node]) continue;

            visited[node] = true;
            sum += weight;

            for (int[] edge : adj.get(node)) {
                int next = edge[0];
                int wt = edge[1];
                if (!visited[next]) {
                    pq.add(new int[]{next, wt});
                }
            }
        }
        return sum;
    }
}
```

## 5. Python Solution

### Required Concepts

- heapq.heappush
- heapq.heappop
- Greedy approach

### AI-Generated Python Implementation

```python
import heapq

class Solution:
    def spanningTree(self, V, adj):
        visited = [False] * V
        pq = [(0, 0)]  # (weight, node)
        total_sum = 0
        
        while pq:
            weight, u = heapq.heappop(pq)
            
            if visited[u]:
                continue
                
            visited[u] = True
            total_sum += weight
            
            for v, w in adj[u]:
                if not visited[v]:
                    heapq.heappush(pq, (w, v))
                    
        return total_sum
```

## 6. C++ Solution

### Required Concepts

- STL Priority Queue
- Pair comparison
- Graph representation

### AI-Generated C++ Implementation

```cpp
#include <vector>
#include <queue>
using namespace std;

class Solution {
public:
    int spanningTree(int V, vector<vector<int>> adj[]) {
        priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> pq;
        vector<bool> visited(V, false);
        
        pq.push({0, 0}); // {weight, node}
        int sum = 0;
        
        while (!pq.empty()) {
            int weight = pq.top().first;
            int u = pq.top().second;
            pq.pop();
            
            if (visited[u]) continue;
            
            visited[u] = true;
            sum += weight;
            
            for (auto& edge : adj[u]) {
                int v = edge[0];
                int w = edge[1];
                if (!visited[v]) {
                    pq.push({w, v});
                }
            }
        }
        return sum;
    }
};
```

## 7. Rust Solution

### Required Concepts

- BinaryHeap
- std::cmp::Reverse
- Ownership

### AI-Generated Rust Implementation

```rust
use std::collections::BinaryHeap;
use std::cmp::Reverse;

struct Solution;

impl Solution {
    pub fn spanning_tree(v: i32, adj: Vec<Vec<Vec<i32>>>) -> i32 {
        let v_size = v as usize;
        let mut visited = vec![false; v_size];
        let mut pq = BinaryHeap::new();

        // (weight, node)
        pq.push(Reverse((0, 0)));
        let mut sum = 0;

        while let Some(Reverse((weight, node))) = pq.pop() {
            let u = node as usize;
            if visited[u] {
                continue;
            }

            visited[u] = true;
            sum += weight;

            for edge in &adj[u] {
                let next = edge[0] as usize;
                let wt = edge[1];
                if !visited[next] {
                    pq.push(Reverse((wt, next as i32)));
                }
            }
        }
        sum
    }
}
```

## 8. Motivation

> "The shortest path between two points is a straight line, but the most efficient way to connect many points is often a tree. Mastery of MST algorithms like Prim's reflects an understanding of how to optimize global connectivity through local greedy choices."

<div align="center">

## Thank You 🚀

</div>
