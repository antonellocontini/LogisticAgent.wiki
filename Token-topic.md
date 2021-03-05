The agents share data by exchanging a token, containing all useful information.
This is implemented with a ROS topic `/token`. Each agent and the task planner subscribe to it.
Here you can find a description of the most important fields.

```
uint32      ID_SENDER
uint32      ID_RECEIVER
```
These fields are used to define an order between the agents.
When the `ID_SENDER` robot sends the token, only the `ID_RECEIVER` will read it.
The other agents will simply discard the message.

***

```
# status flags
bool        INIT
bool        ALLOCATE
bool        CHECK   # check path validity
bool        CALCULATE_PATHS
bool        NEW_MISSIONS_AVAILABLE  # to tell agents that new missions are available inside the token
bool        GOOD_PATHS  # the token paths are good
bool        SHUTDOWN    # to tell agents to stop simulation
bool        ALL_MISSIONS_INSERTED   # set by task planner to notify that all missions have been inserted
bool        SYNCED_ROBOTS # used to check agents synchronization on goal
bool        NEED_REPAIR # used by planner to tell agents that they need to repair their plans
bool        REPAIR  # start of the repair phase
bool        SINGLE_PLAN_REPAIR  # single robot repair phase
bool        SINGLE_PLAN_REPAIR_PROGRESS # tells if at least a robot managed to plan in this token cycle
bool        MULTI_PLAN_REPAIR   # multi-robot plan repair phase
```
These fields are used to tell the agent holding the token which phase of the algorithm should run

***

```
Mission[]   MISSION
```
This contains the MAPD tasks that must be assigned to the agents.
***

```
# statistics
time[]      MISSION_START_TIME
float32[]   MISSION_CURRENT_DISTANCE
int32[]     INTERFERENCE_STATUS
uint32[]    INTERFERENCE_COUNTER
uint32[]    MISSIONS_COMPLETED
uint32[]    TASKS_COMPLETED
float32[]   TOTAL_DISTANCE
# statistics for repair variants
uint32      OBSTACLE_EVENTS
uint32      SUCCESSFULL_SA_REPAIR
uint32[]    REPAIRS_PER_ROBOT
uint32      SUCCESSFULL_MA_REPAIR
uint32      FAILED_REPAIR
```
These fields contain the statistics gathered. Upon shutdown, these are saved on disk by the task planner.
***

```
uint32[]    GOAL_STATUS
Path[]      TRAILS
Path[]      NEW_TRAILS
Path[]      HOME_TRAILS # last part of paths, dedicated to home return
uint32      INIT_POS_INDEX
bool[]      REACHED_HOME
int32       ACTIVE_ROBOTS

# end simulation flag
bool        END_SIMULATION
```
These fields are used to keep track of the paths and to ensure synchronization.
* `GOAL_STATUS` is an array of integers, one for agent. `GOAL_STATUS[i]` contains the number of vertices visited by i-th agent.
* `TRAILS`, `HOME_TRAILS` are used to store the robots' paths. `TRAILS` contains the portion of path that the robots must execute to complete their tasks. `HOME_TRAILS` contains the path that brings the robot home after completing the last task.
* `NEW_TRAILS` is used during replanning.
* `REACHED_HOME` is used to notify the task planner when each agent has completed its tasks. `REACHED_HOME[i]` is true if the i-th robot has come back home and has completed all its tasks. This is used in batch mode to interrupt execution when all tasks have been completed.
* when `END_SIMULATION` is set to true the task planner will halt the execution. This flag is enabled when no agent has managed to reach a new vertex in a while.
***

```
# vector of edge removed from the last token cycle
Edge[]      REMOVED_EDGES
Edge[]      ADDED_EDGES
# vector that tells whether robots have repaired their paths
bool[]      HAS_REPAIRED_PATH
int32[]     NEW_HOMES # field set to -1 if no new home has been assigned
```
These fields are used by the `OnlineDCOPTaskPlanner` and `OnlineDCOPAgent` when graph is modified and during replanning.
* `REMOVED_EDGES` and `ADDED_EDGES` is used to propagate graph modifications to all agents.
* `HAS_REPAIRED_PATH` is used by agents to notify whether they were able to replan by themselves. If this is not true for each agent, the multi-agent replanning algorithm is employed.
* The multi-agent replanning algorithm may change the homes of the agents if it is unable to find a replan solution using the current ones. `NEW_HOMES` is used to propagate the new homes to the agents.