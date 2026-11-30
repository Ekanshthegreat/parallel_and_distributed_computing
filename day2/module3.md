## Parallel graph processing and BSP (Bulk Synchonous Parallel)

### Why do we need parallel computing?

Remember pagerank. Where every vertex repeatedly calculated its importance based on its neighours. Imagine running pagerank with one billion vertices.
A single CPU core would have to do eormous amounts of computation. Instead, we divide the work among multiple workers. Ideally, four workers could finish four times faster.
In reality, communication, memory contention(multiple processes ) and synchronization reduce that speed

Parallel computing | Distributed Computing
------------------------------------------------------------------------------------------------------------------------

Multiple computations execute simultaneously | Multiple independent machines cooperate
Can use shared memory | Machines normally have seperate memory
Theads and CPU cores | Network communication  
Synchronization overhead | Sychronization, network and partial failure overhead

These concepts overlap. A distributed system can also perform computations in paralell.
GraphBolt primarily focuses on synchronous prarllel graph processing. CoRAL focuses on distributed asynchronous.

### Bulk Synchronous Parallel (BSP)

Remember the circular dependency in PageRank? Suppose A depends on B, B depends on C, and C depends on A. If all three are being calculate simultaneously,
which version of each value would we use?

If all three are being calculated simultaneously, which version of each value should we use?
BSP solves this by dividing computation into rounds called supersteps.

Each superstep consists of:

1. compute using the available input values.
2. communicate results to other workers.
3. synchronize at a barrier before starting the next round

One slow worker can delay everyone else -> straggler problem.

### Synchronous vs. asynchronous processing

Asynchronous execution potentially improves perfomance, but now workers may observe values from different stages of computation. Correctness, convergence and failure recovery
become harder to reason about.

GraphBolt: How can we make synchronous communication more effecient when graphs change.
CoRAL: How can we recover from machine failures in asynchrnous graph computation.

## GraphBolt

### The Problem

Imagine google has calculated PageRank for billions of webpages. Someone creates a new hyperlink. Should google recalculate every webpage's PageRank from scratch? Ideally, no. We want to reuse previous calculations whenever possible.

We want to reuse previous calculations whenever possible. This is called incremental computation.

### What makes graphBolt more sophisticated.

The example above only shows dependencies between final results.

But remember PageRank operates over multiple iterations. A vertex's value in iteration 3 depends on neighboring values from iteration 2.

GraphBolt expolits dependencies across these iterations. When a graph changes, GraphBolt uses previous intermediate computation state and propogates changes
through subsequent iterations while preserving synchronous semantics.

### What are the trade-offs

Advantage
----------

Reuse previous calculations
Avoid unnecessary processing
Faster handling of localized updates
Preserve synchronous semantics

Disadvantages
--------------

Store intermediate state
track and propogate changes
additional memory overhead
Synchronization still required

Incremental computation is not automatically faster. If a graph changes dramatically the cost of tracking and updating previous calculations could exceed the cost of simply recomputing everything.

### Connection to experience

worked with dependency graphs to determine resource migration ordering and rewrite references.

> Interesting aspect would be how systems reason about the effects of changes. Explore that at the graph processing level and runtime level.
