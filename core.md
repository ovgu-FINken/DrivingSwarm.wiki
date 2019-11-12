# Purpose
This package is used to control basic features of the multi-master setup. It adds automatic startup of the roscore and any defined launch-file via the [robot-upstart](https://wiki.ros.org/robot_upstart)-module. Also it adds basic tools for operating the turtlebots in their multi-master-environment
# Usage
### robot-upstart
To add a new module to the automatic startup, just edit the launchfile for the turtlebook respectively turtlebot to include other launchfiles or the like.
After the file has been changed, it has to be reinstalled like shown in [multimaster-setup](multimaster-setup)
# Possible Errors