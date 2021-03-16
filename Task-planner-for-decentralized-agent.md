The task planner for the decentralized agent is implemented in the `OnlineDCOPTaskPlanner` class. (despite the name, DCOP is not employed here, check out why on the page related to the decentralized agent).

# Token handling

The task planner communicates with the agents using the token.
The token is used to:
* Gather metrics about the task allocation, path planning and path replanning.
* Notify the agents about new tasks inserted by the user.
* Notify the agents about edge removal events.

## Metrics
Inside the token are stored several metrics regarding the performance of the task allocation, path planning and path replanning.
* `MISSIONS_COMPLETED[]`: number of tasks completed per agent.
* `TASKS_COMPLETED[]`: number of items delivered per agent (initially, each item represented a task, and a multi-item task was called a mission, hence the name of the fields).
* `TOTAL_DISTANCE[]`: distance travelled per agent in meters.
* `OBSTACLE_EVENTS`: number of edge removal events.
* `SUCCESSFUL_SA_REPAIR`: number of removal events handled by agents without recurring to the MA replanning algorithm.
* `SUCCESSFUL_MA_REPAIR`: number of removal events that required the use of the MA replanning algorithm.

These statistics are updated by the agents themselves, the task planner writes them on disk during shutdown.

## Task addition
The task planner hosts the `AddMissions` service with the `/add_missions` name. The request message for this service expects a list of `Mission` messages. The fields of the `Mission` object are described in the **Services** page.

The callback is implemented inside the `TaskPlanner` class, which `OnlineDCOPTaskPlanner` extends.

## Edge removal
The removal of edges is handled with the `ChangeEdge` service. The task planner offers the service with the `/change_edge` name and is implemented in the `change_edge` method.