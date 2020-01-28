# Purpose
Multi-master is used to get a decentralized network of ros-devices independent of another. This allows us to have a flexible setup, since no master has to run permanently.  
# Usage
1. To install the bootup-launchfile for a specific device, run:
    - For turtlebooks, use 
```rosrun robot_upstart install core/launch/turtlebook_bootup.launch```
    - For turtlebots, use ```rosrun robot_upstart install core/launch/turtlebot_bootup.launch```
3. Activate Service using `sudo systemctl start core`

## If you want to add new modules to the bootup
1. Delete the old script 
    - `rm /etc/ros/melodic/core.d/turtlebot_bootup.launch` for turtlebot
    - `rm /etc/ros/melodic/core.d/turtlebook_bootup.launch` for turtlebook
2. Rerun step 2 from above