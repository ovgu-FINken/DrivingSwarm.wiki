# Documentation for the driving swarm localization project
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


## Setup (additional packages for real world robots)
* Camera-based localization
  * [Camera-Localization](https://github.com/ovgu-FINken/DrivingSwarm/wiki/Camera-Tracking)
  * the calibration is done with the backside of the poster located in the swarmlab (markers already placed)
* DWM-based localization 
  * [DWM-Localization](https://github.com/ovgu-FINken/DrivingSwarm/wiki/driving_swarm_positioning)
 