# Preparation
- ([Setup the turtlebook](turtlebook-setup))
- Enable (uncomment) `turtlebot3_simulation` as a package in `gitman.yml`
- `gitman install` and `catkin build` (and install `gazebo` and `gazebo-ros` if necessary)

# Using gazebo for simulating turtlebots

## Launch files
- `gazebo_single.launch` for starting a single turtlebot in a specified world
- `gazebo_world.launch` for starting only a specified world
- `gazebo_bot.launch` for spawning a turtlebot into a running world
- These share pretty much the same arguments:
  - `multi_robot_name` for the ros-prefix (for multimaster)
  - `x_` `y_` and `z_position` for setting the initial position
  - `world_file` for providing a specific world file
  - `gazebo_port` for setting the port for `GAZEBO_MASTER_URI` (cf. Multiple gazebo instances)
## Interfacing
Nodes spawned for the respective bot should be launched in the respective namespace. Furthermore all topics and tf-frames should be mapped to `/<bot>/<topic>` and `<bot>/<frame>` so that there are no conflicts.
## Multiple gazebo instances

WIP @treegeist