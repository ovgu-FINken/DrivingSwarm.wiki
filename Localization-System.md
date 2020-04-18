# Documentation for the driving swarm project
The Project is located in the [WTP-Localisation Branch](https://github.com/ovgu-FINken/DrivingSwarm/tree/WTP-Localisation)

It contains three new packages
* [driving_swarm_loc](https://github.com/ovgu-FINken/DrivingSwarm/wiki/driving_swarm_loc)
   * contains the stuff that is also needed in the real world application
* [driving_swarm_loc_sim](https://github.com/ovgu-FINken/DrivingSwarm/wiki/driving_swarm_loc_sim)
   * contains the simulation, fake localization systems, maps etc.
* [driving_swarm_msgs](https://github.com/ovgu-FINken/DrivingSwarm/wiki/driving_swarm_msgs)
   * contains the msg types

## Basic Structure

The Localization Systems consists of 3 Subsystems
* Camera-based localization using a usb-camera connected to a turtlebook  
* Map-based localization using the Laser-Scanner 
* UWB-based localization using UWB-modules distributed in the lab and connected to the robot and a turtlebook

[[media/localization/tf_tree.png]]

### TF
    world: root coordinate system
        loc_system_<name>: root coordinate system of particular localisation system
            loc_system_<name>/target<i>: target coordinate system
                loc_system_<name>/tb3_<j>: same as target coordinate system but this is mapped to the right turtle bot
        tb3_<j>: Position as combined output of the localization system

### Additional ROS Topics
see: [driving_swarm_msgs-Package](https://github.com/ovgu-FINken/DrivingSwarm/wiki/driving_swarm_msgs)

    /loc_system_meta_<name>: localisation_msgs/localisation_meta


## Setup (for real world robots - old?)
* Camera-based localization
  * [Camera-Localization](https://github.com/ovgu-FINken/DrivingSwarm/wiki/Camera-Tracking)
  * the calibration is done with the backside of the poster located in the swarmlab (markers already placed) needs to be placed to a specific position for calibration (TODO: describe / mark where)  
* Map-based localization 
  * todo
* DWM-based localization 
  * clone DrivingSwarm Repo (this Repo) (on Turtlebots and Turltebook) if not already done
  * checkout WTP_Localization Branch 
  * run `gitman update` in the main folder of the repo 
  * run `catkin build` in the main folder of the repo
  * on each turtle bot go to `src/driving_swarm_positioning/src` then run `sudo chmod +x dwmSetup.bash` and `sudo ./dwmSetup.bash`
  * make sure that the turtle bots have a dwm1000 module connected to it
 
## Usage 
* Camera-based localization 
  * 
* Map-based localization 
* DWM-based localization 
  * Startup all turtle bots needed (make sure a DWM module is connected)
  * After boot up of the turtle bots, turn on Anchor nodes
    * Power to power supply next to the door 
    * insert blue USB-connector to brain (first computer next to the shelves)
    * NOTE: Once the Anchor nodes are running, the modules on the turtle bots send messages via UART. If data is sent to the Raspberry Pi via UART while boot up, the raspberry pi wont boot properly --> make sure the turtle bots are boot up before turning on anchor nodes (or before connecting local modules)   
  * connect the DWM module (the one with the UART-converter) via USB to the turtlebook
  * run `roslaunch driving_swarm_positioning pos_pub.launch` on the turtlebook
  * run `rosrun driving_swarm_positioning turtle_transform.py` on each turtlebot locally in its namespace  