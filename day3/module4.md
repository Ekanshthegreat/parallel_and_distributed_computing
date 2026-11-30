## Distributed Systems Fundamentals

Partitioning helps scalability. Replication helps availability and fault tolerance(systems ability to keep working without interruption when a component fails). Real systems use both.

### Graph Partitioning

When we distribute a graph, we want connected vertices to remain on the same machine. A good partitioning strategy attempts to balance computational workload while minimizing expensive cross-machine communication.
![graph_partitioning](partitioning.svg)

### Partial failures

In a normal program, if the process crashes, the entire program stops. In a distribute system, one machine can crash while everyone else continues running. This is called partial failure.
A particularly diifcult sitatuion is when you send a request to another mahcine, but never recieve a response. Did the machine crash before executing the request? Did it execute succesfully and crash afterward? Was only the response lost? Cannot distinguish these scenarios from a timeout.

### Idempotency.

Imagine sending a payment request for $100. The request succeeds, but the response gets lost.
If you retry blindly, you might charge the customer twice.
Instead, you assign an operation ID and design the system to recognize duplicate requests.
An operation is idempotent when repeating it produces the same intended effect as executing it once.
This directly relates to my Amazon payment recovery experience.

### Consistency and atomicity

| Concept----------------  | Meaning                                                                       |
| ------------------------ | ----------------------------------------------------------------------------- |
| Atomicity--------------  | All parts of an operation suceed together, or none take effect                |
| Linearizirablity-------  | Operation appear to occur automatically in an order concistent with real time |
| Eventual consistency---- | Replicas eventually converge if updates stop                                  |
| Durability-------------- | Commited changes survive the failures covered by the sytem's guarantee        |

DynamoDB transactions at AWS as an example.
