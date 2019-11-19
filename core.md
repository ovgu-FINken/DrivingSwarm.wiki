# Purpose
This package is used to control basic features of the multi-master setup. It adds automatic startup of the roscore and any defined launch-file via the [robot-upstart](https://wiki.ros.org/robot_upstart)-module. Also it adds basic tools for operating the turtlebots in their multi-master-environment
# Usage
### robot-upstart
To add a new module to the automatic startup, just edit the launchfile for the turtlebook respectively turtlebot (located at `DrivingSwarm/src/core/launch/`) to include other launchfiles or the like.
After the file has been changed, it has to be reinstalled like shown in [multimaster-setup](multimaster-setup)
### teleop-mm
We had to adapt the original teleop-launchfile to work with our multi-master setup. The adapted launchfile can be found at `DrivingSwarm/src/core/launch/teleop_mm.launch`. If no further arguments are supplied, the launchfile defaults to the namespace of the device it is run on. Optionally the argument `namespace` can be supplied e.g. like `namespace:=turtlebot2` resulting in teleop being launched in the given namespace, so that the turtlebot with the respective namespace can be controlled.
# Possible Errors