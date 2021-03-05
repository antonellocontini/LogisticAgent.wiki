This package defines various services:

## ChangeEdge
The `OnlineDCOPTaskPlanner` listens for requests on the `ChangeEdge` service.
It is defined like so:
```
uint32 u
uint32 v
uint32 cost
bool add
bool remove
---
bool result
```

`u` and `v` are the vertices of edge (u,v).
`cost` is the new cost of the edge (if added).
If `add` is true, then the edge (u,v) gets added.
If `remove` is true, then the edge (u,v) gets removed.
If both are true, then the edge is removed.

The field `result` in the response is true if the change has been executed successfully.