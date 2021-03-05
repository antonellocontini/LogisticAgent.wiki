Currently, the RB-KAIROS simulator is included in another branch, called `kairos-sim`.
This branch contains all the packages needed to simulate the RB-KAIROS mobile base inside Gazebo.
However, it cannot simulate the UR5 robotic arm.
A 3D map of the ICE-Laboratory derived from the SLAM data is bundled with the simulator.

The `tmux_run_exp.sh` contains additional parameters which define the start coordinates of the robots inside the simulator.

Currently, there is only one map working in Gazebo, called `icelab_room`.
However, it should be easy to add new maps by adding .world files (and eventually new models) to the `rbkairos_gazebo` package.
You also need to add `.pgm` and `.yaml` files to the `summit_xl_localization` package.
The `tmux_run_exp.sh` script has the .world file hard-coded (that's something that should have been changed. Alas, this has not been done yet...)