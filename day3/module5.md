## CoRAL - confined recovery

https://www2.cs.sfu.ca/~keval/contents/papers/coral-asplos17.pdf?

### What is checkpointing

Imagine a computation that takes 10 hours. After 9 hours, the machine crashes. Without saved progress, you potentially have to restart from the beginning. Chcekingpointing periodically saves the computation state so that the execution can resume from a previous point.

### Why distributed recovery is harder.

Suppose we have three machines.
Machine A sends a message to B. B receives it, updates its state and sends another message to C. Now B crashes and restores an earlier checkpoint. Now B crashes and restores an earlier checkpoint. C may still contain a result derived from an update that B has effectively forgotten. This creates a potentially inconsistent computation. Our conventional solution is coordinated checkpointing and global rollback. But that means healthy machines can lose completed work even though they never failed.

### What CoRAL does differently

Recovery is confined to failed machines while preserving progress on healthy machines, under the supported computation semantics. CoRAL exploits properties of async graph algorithims to confine recovery to failed machines.

The important insight is that certain iterative graph algorithms can tolerate intermediate inconsistencies while still converging toward a correct solution, provided appropriate recovery and execution conditions hold.

It does not mean arbitrary distributed applications can safely roll back one machine.

For example, financial transactions cannot generally tolerate arbitrary temporary inconsistencies in the same way as an iterative numerical algorithm.

> How do we preserve as much completed work as possible while still guaranteeing correctness after a failure?
