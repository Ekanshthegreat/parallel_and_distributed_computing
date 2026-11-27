### Graph fundamentals

Graph G = (V,E)
in my internship exp vertices would represent infrastructure resources and edges would represent dependencies between those resources.

In Prof Vora's research, graph could represent billions of social connections, web hyperlinks or other relationships. The mathematical abstraction is the same. The scale and computational requirements are different.

Store a graph using:
A: An adjacency matrix. Matrix[i][j] indicates whether an edge exists from vertex i to j
vector<vector<int>> graph(n, vector<int><n,0));

memory consumption is O(v^2)

Most real world graphs are sparse, meaning only a tiny fraction of all possible edges actually exist. Allocating memory for nonexistent edges is wasteful.
B: Adjecency list -store only neighours that actually exist.
