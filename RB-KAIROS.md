To run on real RB-KAIROS is necessary to have the `multimaster_fkie` package installed on a computer and on each robot.
Currently, only two robots are supported.
`git clone` the repository. Then copy on each robot only the `logistic_sim` directory and paste it inside the robot package folder.

## `multimaster_fkie` setup (only once)
**This step may not be necessary with the robots in the ICE-Laboratory**, where the package should be installed and configured.
**You still need to follow this step for your PC if its the first time.**
Otherwise, follow the [official guide](http://www.iri.upc.edu/files/scidoc/1607-Multi-master-ROS-systems.pdf) to know how to properly configure the network on both the robots and the external monitoring machine.

Then, you need to configure the `master_sync_fkie` package to share between the ROS masters only the topics related to move_base and to explicitly ignore some RB-KAIROS nodes with conflicting names.

In the `master_sync_fkie` package `launch` subdirectory you can find the configuration files. On each robot and on the external machine add a new one with the following parameters:
```
# The ignore_* lists will be processed first.
# For ignore/sync nodes, topics or services
# use follow declaration:
#{param name}: 
#   - {ros name}
# or for selected hosts:
#   - {host name}:
#     - {ros name}

# you can use follow wildcard: '*', but not as a first character

ignore_hosts:
sync_hosts:
#  - /cram/move_base
#  - /task_planner
#  - /patrol_robot0
#  - /patrol_robot1
ignore_nodes:
  - /robotnik_hmi
  - /robotnik_rms
  - /rlc_rostful_server
  - /rosmon_arm
  - /rosmon_bringup
  - /rosmon_navigation
  - /rosmon_perception
  - /rosmon_rlc_rostful_server
  - /rosmon_robot_local_control
  - /tf2_web_republisher
  - /throttle_odom
  - /rosapi
sync_nodes:

ignore_topics:
ignore_publishers:
ignore_subscribers:
sync_topics:
  - /token
  - /fufi/robot_pose
  - /fufi/move_base/cancel
  - /fufi/move_base/goal
  - /fufi/move_base/feedback
  - /fufi/move_base/status
  - /fufi/move_base/result
  - /cram/robot_pose
  - /cram/move_base/cancel
  - /cram/move_base/goal
  - /cram/move_base/feedback
  - /cram/move_base/status
  - /cram/move_base/result
ignore_services:
  - /*get_loggers
  - /*set_logger_level
sync_services:

# If sync_topics_on_demand is True the local subscribed and published topics
# are synchronized with remote even if they are not in the sync_* list.
sync_topics_on_demand: False

# The nodes which are running not at the same host as the ROS master are not
# synchronized by default. Use sync_remote_nodes to sync these nodes also.
sync_remote_nodes: False
```

Please note that the topic names contain the names of the robots, check out they are correct.

## External machine setup
An external machine is still needed to run the task planner.
It is necessary to set some flags in the `tmux_run_exp.sh` script to properly configure for robots use.

Make sure that the `USE_KAIROS_SIM` is set to `false`.
Set the `USE_KAIROS_A` or/and `USE_KAIROS_B` flags to `true`.
Each robot has `KAIROS_FRAME_*`, `KAIROS_NAME_*` and `KAIROS_ORDER_*` flags.
* `KAIROS_FRAME_*` must be set to the map frame of the robot.
* `KAIROS_NAME_*` is the name of the robot in ROS.
* `KAIROS_ORDER_*` is an integer telling in which order the robots receives the token. Each robot should have a different value, starting from `0`.

## RB-KAIROS setup
On the robots, the program is run through the `run_kairos_agents.sh` script.
Here there is a subset of the flags found on the `tmux_run_exp.sh` script. Set them for each robot coherently with what has been done on the external machine.
Keep in mind that each robot should have different names, map frames and robot order values.

## Running
### Run `multimaster_fkie`
The `node_manager` utility provides a GUI for interacting with the multimaster package and also provides some basic ROS node management functions, like stopping and running nodes and reading the output of selected ROS nodes.

Run on each robot and on the external machine the `node_manager`.
Start the `master_discovery` node. Make sure to use the same multicast address on all machines. The address should be provided in the following format: `226.0.0.0@<interface_ip>`. This is important especially for the RB-KAIROS, which have two network interfaces.
Otherwise, the multicast packets may be forwarded to the wrong network.

The run the `master_sync` node. Click the green icon on the upper right part of the window. This brings up a dialog. Choose the `select an interface` option, then select the configuration file created earlier.

You should be able to see on each robot and on the external machine the `move_base` topics of the other machines.

### Run `logistic_sim`
First, run `tmux_run_exp.sh` on the external machine. This will launch the task planner.
Then, run `run_kairos_agent.sh` on each robot.