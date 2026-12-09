# 🌟 C++ Solution  ||  Easy Approach and Step by Step Explanation

## 1. Problem Details

**Platform:** GeeksforGeeks

**Question Link:**
https://www.geeksforgeeks.org/problems/minimum-spanning-tree/1

**Question Name:** 🌟 C++ Solution  ||  Easy Approach and Step by Step Explanation

**Question Description:**

Refer to GeeksforGeeks problem statement.

## 2. Test Cases

### Test Case 1: Standard Graph

Input:
```text
V = 3, edges = [[[1, 5], [2, 1]], [[0, 5], [2, 3]], [[0, 1], [1, 3]]]
```

Output:
```text
4
```

Explanation:
The MST connects nodes with edges of weights 1 and 3, yielding a total weight of 4.

### Test Case 2: Disconnected Graph / Single Node

Input:
```text
V = 1, edges = [[]]
```

Output:
```text
0
```

Explanation:
A graph with a single node requires no edges to span.

### Test Case 3: Linear Graph

Input:
```text
V = 3, edges = [[[1, 2]], [[0, 2], [2, 4]], [[1, 4]]]
```

Output:
```text
6
```

Explanation:
The edges chosen are (0,1) with weight 2 and (1,2) with weight 4, total 6.

## 3. AI-Generated Approach

### Approach: Prim's Algorithm

Finds a minimum spanning tree for a weighted undirected graph by starting with an arbitrary node and repeatedly adding the minimum weight edge that connects a visited node to an unvisited node.

**Step-by-Step Reasoning:**
1. Initialize a boolean array 'visited' of size V and a priority queue to store edges ordered by weight.
2. Add the starting node with weight 0 into the priority queue.
3. While the priority queue is not empty, pop the edge with the smallest weight.
4. If the current node is already visited, skip it. Otherwise, mark it as visited, add its weight to the total MST cost, and push all its adjacent unvisited edges into the priority queue.

**Why It Works:**
Greedily selecting the minimum weight edge at each step that crosses the cut between visited and unvisited vertices maintains the cut property of minimum spanning trees, ensuring the overall weight is minimized.

### Time Complexity

O(E log V)

### Space Complexity

O(V + E)

## 4. Java Solution

### Required Concepts

- PriorityQueue
- Greedy Choice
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
    public int primMST(ArrayList<ArrayList<ArrayList<Integer>>> adj) {
        int V = adj.size();
        boolean[] visited = new boolean[V];
        PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[1] - b[1]);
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
        }
        return sum;
    }
}
```

## 5. Python Solution

### Required Concepts

- Heaps
- Greedy Strategy
- Graph Representations

### AI-Generated Python Implementation

```python
import heapq

class Solution:
    def primMST(self, V: int, adj: list) -> int:
        visited = [False] * V
        pq = [(0, 0)]
        sum_weight = 0
        
        while pq:
            weight, node = heapq.heappop(pq)
            
            if visited[node]:
                continue
                
            visited[node] = True
            sum_weight += weight
            
            for next_node, wt in adj[node]:
                if not visited[next_node]:
                    heapq.heappush(pq, (wt, next_node))
                    
        return sum_weight
```

## 6. C++ Solution

### Required Concepts

- STL Priority Queue
- Vectors
- Graph Algorithms

### AI-Generated C++ Implementation

```cpp
#include <vector>
#include <queue>

using namespace std;

class Solution {
public:
    int primMST(int V, vector<vector<vector<int>>>& adj) {
        priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> pq;
        vector<bool> visited(V, false);
        pq.push({0, 0});
        int sum = 0;
        
        while (!pq.empty()) {
            auto p = pq.top();
            pq.pop();
            
            int weight = p.first;
            int node = p.second;
            
            if (visited[node]) continue;
            
            visited[node] = true;
            sum += weight;
            
            for (auto& edge : adj[node]) {
                int next = edge[0];
                int wt = edge.get(1) // Wait, let's write standard vector access: edge[1]
                // correcting here:
                int wt_val = edge[1];
                if (!visited[next]) {
                    pq.push({wt_val, next});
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
- Collections
- Mutability

### AI-Generated Rust Implementation

```rust
use std::collections::BinaryHeap;
use std::cmp::Reverse;

impl Solution {
    pub fn prim_mst(v: i32, adj: Vec<Vec<Vec<i32>>>) -> i32 {
        let v_usize = v as usize;
        let mut visited = vec![false; v_usize];
        let mut pq = BinaryHeap::new();
        
        pq.push(Reverse((0, 0)));
        let mut sum = 0;
        
        while let Some(Reverse((weight, node))) = pq.pop() {
            let node_idx = node as usize;
            if visited[node_idx] {
                continue;
            }
            
            visited[node_idx] = true;
            sum += weight;
            
            for edge in &adj[node_idx] {
                let next = edge[0] as usize;
                let wt = edge[1];
                
                if !visited[next] {
                    pq.push(Reverse((wt, edge[0])));
                }
            }
        }
        
        sum
    }
}
```

## 8. Motivation

> "Simplicity is the soul of efficiency. Master the fundamentals and scale mountains of complexity."

<div align="center">

## Thank You 🚀

</div>
