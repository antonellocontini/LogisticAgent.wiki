Currently, the decentralized agent is implemented mostly in the `OnlineDCOPAgent` class.
Originally, this agent was meant to be implemented using a DCOP algorithm ~~and I didn't bother changing it~~, hence the name.

# Token handling
The `token_callback` function is responsible of handling the token and here the task assignment, path planning and coordination logic are implemented.
This function is also responsible of sending the token to the next agent once the algorithm logic has been executed.

The token contains a series of flags used to recognize which phase of the algorithm the agent should execute.

## Task allocation
Implemented in the `token_priority_alloc_plan` function, executed when the `ALLOCATE` flag is set.
The agent extracts one task from the token and plans a path to complete it.
If the agent has already a path, derived from previously assigned tasks, it will plan a path in order to execute the new task after finishing the previous ones.

The allocation scheme has been updated compared to the one described in the [article](https://dl.acm.org/doi/abs/10.5555/3398761.3399001).
Previously, the token followed a set order among the agents.
Now, whenever a task is available, the token is sent to the agent that currently holds the shortest path, in an effort to perform load balancing.

If planning fails, the agent signals it in the `FAILED_ALLOCATION` token's field. `FAILED_ALLOCATION` is a vector, containing one boolean per agent.
The failing agent sends the token to the next agent with the shortest path, excluding those that have failed allocation.
Because of the formal guarantees on the environment, there is always at least one agent able to allocate the task.

## Path planning
Path planning is implemented in the `plan_and_update_token` function.
This function makes use of the low-level routine `spacetime_dijkstra`. Despite the name, the routine is also able to execute informed search using A* (and this is how it is used in this algorithm). Specifically, it accepts a function comparing two `st_location` objects as a heuristic function. If such function is not given, the algorithm executes like Dijkstra.

The `st_location` implements the node structure for the search:
```
struct st_location
{
  unsigned int vertex;
  unsigned int time;
  unsigned int waypoint;

  ...
}
```

## Coordination
This is handled in the `token_priority_coordination` function. This function checks whether the agent has reached its next vertex. This information is stored in a `GOAL_STATUS` vector inside the token. Each element contains an integer with the number of vertices reached by each agent.
Each agent sends out a command for reaching a new vertex only when the values on this vector are all equal, meaning that agents are synchronized.

In this function, the agents also check whether repair events or new tasks have been issued by the task planner.
When the agents are synchronized, the `NEED_REPAIR` and `NEW_MISSIONS_AVAILABLE` flags are checked. The first agent that sees the `NEED_REPAIR` flag set it at false and then sets the `REPAIR` flag at true, signalling other agents that the repair phase has started.
The same happens for the `NEW_MISSIONS_AVAILABLE` flag, but in this case, the `ALLOCATE` flag is set to true.

# `move_base` communication
Communication with the robotic base is performed using `move_base`.
This is implemented in the `Agent` class, which `OnlineDCOPAgent` extends.
The `void sendGoal(int next_vertex)` function is used to tell the mobile base to reach the coordinates of `next_vertex`.
`move_base` calls the `goalDoneCallback` function when the goal completes, which may happen successfully or not.
If the goal is completed successfully, this function sets a `goal_success` field at true.
This field is used by the agent for synchronization.
Otherwise, a series of low-level commands are issued to the motors to move the robot away from difficult positions, which are usually the cause of failures. These commands are only understood by the simulated robots inside Stage and not by the RB-KAIROS.
If this is not sufficient, it will also clear the robot costmaps. This is because sometimes the costmaps of the robots inside Stage fail to update.
Costmaps are cleared only on the simulated robots.