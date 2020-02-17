# Purpose
This package is used to control basic features of the multi-master setup. It adds automatic startup of the roscore and any defined launch-file via the [robot-upstart](https://wiki.ros.org/robot_upstart)-module. Also it adds basic tools for operating the turtlebots in their multi-master-environment  
Furthermore, it also adds the launch files needed for the [BehaviourAPI](behaviourapi), which can be used for having a single point of control for multiple robots.
# Usage
## robot-upstart
To add a new module to the automatic startup, just edit the launchfile for the turtlebook respectively turtlebot (located at `DrivingSwarm/src/core/launch/`) to include other launchfiles or the like.
After the file has been changed, it has to be reinstalled like shown in [multimaster-setup](multimaster-setup)
## teleop_mm
We had to adapt the original teleop-launchfile to work with our multi-master setup. The adapted launchfile can be found at `DrivingSwarm/src/core/launch/teleop_mm.launch`. It can be executed via `roslaunch core teleop_mm.launch`. If no further arguments are supplied, the launchfile defaults to the namespace of the device it is run on. Optionally the argument `namespace` can be supplied e.g. like `namespace:=turtlebot2` resulting in teleop being launched in the given namespace, so that the turtlebot with the respective namespace can be controlled.
## BehaviourAPI
cf. [BehaviourAPI](behaviourapi)
# Possible Errors
## robot-upstart
If some error appeared during startup of any of the modules specified in `(turtlebook|turtlebot)_bootup.launch`, those can probably be traced back using `sudo systemctl status core` and `sudo journalctl -u core` respectively, use `sudo journalctl -fu core` for following the output.
## teleop_mm
If something regarding teleop_mm does not work, it is most probably related to an error with the multi-master setup.