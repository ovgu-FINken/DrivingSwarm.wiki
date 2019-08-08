To setup multimaster on one of the devices, you need to follow these steps:
1. Install robot-startup  using `sudo apt install ros-melodic-robot-upstart`
2. Install the service depending on the device used. 
    - For turtlebooks, use `rosrun robot_upstart install core/launch/turtlebook_bootup.launch`
    - For turtlebots, use `rosrun robot_upstart install core/launch/turtlebot_bootup.launch`
3. Activate Service using `sudo systemctl start core`

## If you want to add new modules to the bootup
1. Delete the old script 
    - `rm /etc/ros/melodic/core.d/turtlebot_bootup.launch` for turtlebot
    - `rm /etc/ros/melodic/core.d/turtlebook_bootup.launch` for turtlebook
2. Rerun step 2 from above