## Graph algs and iterative computing

### BFS

![bfs](./bfs.svg)

Frontier: Set of vertices that we are currently processing.
Notice that B and C can be processed simultaneously. Neither needs to wait for the other.

This is where parallel computing comes into play.

```
//will represent shortest distance from source node to each other node in the graph.
vector<int> dist(n, -1);
queue<int> q;

//first node to first node dist is 0
dist[0] = 0;

//what we are processing. The queue that BFS uses to manage the order of nodes to visit.
q.push(0);

while (!q.empty()) {
    //next node to be processed
    int u = q.front();
    //since we already removed the element, we remove it from the queue
    q.pop();

    //processes element in index u of the graph (adjacency list) cointaining all the neighours of node u
    for (int v : graph[u]) {
        //checks if been visited before.
        if (dist[v] == -1) {
            //adding a single edge since its connected to u
            dist[v] = dist[u] + 1;
            //add the neighour node v to the back of the queue. So that v will be processed later in the BFS, after all nodes at the current distance level have been processed.
            q.push(v);
        }
    }
}
```

Time complexity: O(V+E)
Space complexity: O(V)
The same alg can use CSR instead of adjacency list. Only the way we access neighours changes.

### Single Source Shortest Path (SSSP)

BFS works for unweighted graphs, where every edge has the same cost.
But what happens when different edges have different costs.

```
if (dist[u] + weight < dist[v]) {
    dist[v] = dist[u] + weight;
}
```

This is called relaxation - improving our current estimate whenever we discover a better path.

> Why this is relevant to GrapthBolt

Imagine we already calculated every shortest path, but now an edge weight changes.
Why recompute A and B when we already know their results are valid.

### PageRank

PageRank was developed to rank webpages according to their importance.
A webpage is important if other important webpages link to it.

But there's a circular dependency
-A's importance may depend on B
-B's importance may depend on C
-C's importance may depend on A

We cannot necessarily calculate the final answer in one pass
Instad we update everyone's rank until the value stabilizes

The stablization is called convergence. Instead of running forever, stop when the difference between successive iterations becomes sufficiently small.

```
//assuming every vertex has atleast one outgoing edge.
vector<double> rank(n, 1.0 / n);

for (int iter = 0; iter < 100; iter++) {

    vector<double> next(n, 0.15 / n);

    for (int u = 0; u < n; u++) {
        for (int v : graph[u]) {
            next[v] += 0.85 * rank[u]
                       / graph[u].size();
        }
    }

    rank = next;
}
```
