# Preparation
- ([Setup the turtlebook](turtlebook-setup))
- Enable (uncomment) `turtlebot3_simulation` as a package in `gitman.yml`
- `gitman install` and `catkin build` (and install `gazebo` and `gazebo-ros` if necessary)
**IMPORTANT** (2020-03-17): replace `http://api.ignitionfuel.org` with `https://fuel.ignitionrobotics.org/` in `~/.ignition/fuel/config.yaml`.

# Using gazebo for simulating turtlebots

## `.launch`-files
You can use the following available files for launching a new bot in gazebo. If you want to add a node you always want started to it, we recommend adding it there (please do not push upstream though!):
- `gazebo_single.launch` for starting a single turtlebot in a specified world
- `gazebo_world.launch` for starting only a specified world
- `gazebo_bot.launch` for spawning a turtlebot into a running world
- These share pretty much the same arguments:
  - `multi_robot_name` for the ros-prefix (for multimaster)
  - `x_` `y_` and `z_position` for setting the initial position
  - `world_file` for providing a specific world file
  - `gazebo_port` for setting the port for `GAZEBO_MASTER_URI` (cf. Multiple gazebo instances)
## Interfacing
Nodes spawned for the respective bot should be launched in the respective namespace. Furthermore all topics and tf-frames should be mapped to `/<bot>/<topic>` and `<bot>/<frame>` so that there are no conflicts. The respective clock is mapped to `/<namespace of 'world-node'>/clock`.
## Multiple gazebo-instances
To start multiple gazebo-instances on one computer you have to change the environment variable `GAZEBO_MASTER_URI` to a new port (`http://localhost:<new port>`), default is `11345`. This port has to be the same for spawning multiple robots in one world.