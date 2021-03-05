This package defines various services:

## ChangeEdge
The `ChangeEdge` service is used to notify changes on the graph.

The `OnlineDCOPTaskPlanner` listens for requests on the `ChangeEdge` service and propagates these changes to the robots.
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

## AddMissions
The `AddMissions` service is used to interactively add new MAPD tasks during execution.
```
Mission[]   MISSION
---
```
Each element of the `MISSION` array defines one MAPD task.

The `Mission` message contains various fields, however, when used in this way, only one field must be specified:
```
# contains the destinations vertices that must be reached through the route
# in the current implementation pickup and home vertices are known by the agents
# and must not be specified
uint32[]    DSTS
```

The task planner listens for request messages and propagates the new tasks to the robots via the token.