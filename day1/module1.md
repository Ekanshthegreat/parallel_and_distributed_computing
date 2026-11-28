### Graph fundamentals

Graph G = (V,E)
in my internship exp vertices would represent infrastructure resources and edges would represent dependencies between those resources.

In Prof Vora's research, graph could represent billions of social connections, web hyperlinks or other relationships. The mathematical abstraction is the same. The scale and computational requirements are different.

Store a graph using:
A: An adjacency matrix. Matrix[i][j] indicates whether an edge exists from vertex i to j

```
vector<vector<int>> graph(n, vector<int><n,0));
graph[0][1] = 1;
graph[0][2] = 1;
graph[1][3] = 1;
graph[1][4] = 1;
graph[2][4] = 1;
```

memory consumption is O(v^2)

Most real world graphs are sparse, meaning only a tiny fraction of all possible edges actually exist. Allocating memory for nonexistent edges is wasteful.
B: Adjecency list -store only neighours that actually exist.

```
vector<vector<int>> graph(5)
graph[0] = {1, 2};
graph[1] = {3, 4};
graph[2] = {4};
```

Space complexity O(V+E)

> But a systems researcher asks a further question: What does this data structure actually look like in memory?

Each inner vector may allocate its storage seperately. Traversing different vertices can therefore involve jumping around memory locations. This potentially introduces cache misses and allocation overhead.

#### C: Compressed Sparse Row (CSR)

CSR is particularly important in high-perfomance graph processing.
Rather than maintaining seperate arrays for each vertex, we flatten all neighours into one contigous array and maintain a second array containing offsets.

```
vector<vector<int>> graph = {
    {1, 2},
    {3},
    {3},
    {}
};
```

```
offsets = {0, 2, 3, 4, 4};
edges   = {1, 2, 3, 3};
```

with extra 4 to mark the end of the edges array.

> How do we retrieve neighours?

Read everything from start up to, but not including end

```
start = offsets[node]
end = offsets[node+1]
```

#### Why contigous memory is faster

When the CPU reads an INT from RAM it loads the entire cache line, commonly 64 bytes on modern processors.
A four-byte integer occupies only a fraction of that cache line. A 64-byte cache line can hold 16 consectuive four-byte integers when suitably aligned.

This means accessing one element can bring the next 15 elements into cache.
This is called spatial locality - accessing one memory location makes nearby locations likely to be useful soon. CSR exploits spatial locality by storing
neighouring vertex IDs consecutively.

However, CSR doesn't eliminate all random memory accesses. Graph algs may still need to access vertex properties using irregular vertex IDs.

Adj list vs CSR, 1tb vs 56mb (dependent on average outgoing edges per vertex)

Even tho both have asymptotic space complexity.

#### Disadvantages of CSR

if we add an edge then for the straightforward CSR implementation we have to move many elements and update subsequent offsets.

> Optimizing for fast reads and traversal can make writes and updates more expensive.
