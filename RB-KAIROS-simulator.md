Currently, the RB-KAIROS simulator is included in another branch, called `kairos-sim`.
This branch contains all the packages needed to simulate the RB-KAIROS mobile base inside Gazebo.
However, it cannot simulate the UR5 robotic arm.
A 3D map of the ICE-Laboratory derived from the SLAM data is bundled with the simulator.

The `tmux_run_exp.sh` contains additional parameters which defines the start coordinates of the robots inside the simulator.

Currently there is only one map working in Gazebo, called `icelab_room`.