This package defines various services:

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

`u` and `v` are the vertices of edge (u,v) <img src="https://render.githubusercontent.com/render/math?math=e^{i \pi} = -1">