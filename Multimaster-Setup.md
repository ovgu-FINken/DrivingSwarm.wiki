To setup multimaster on one of the devices, you need to follow these steps:
1. Install robot-startup  using `sudo apt install ros-melodic-robot-upstart`
2. Install the service depending on the device used. 
    - For turtlebooks, use `rosrun robot_upstart install core/launch/turtlebook_bootup.launch`
    - For turtlebots, use `rosrun robot_upstart install core/launch/turtlebot_bootup.launch`
3. *Untested for turtlebot from here* Activate Service using `sudo service myrobot start`