## Purpose
This package contains the simulation related stuff. The camera and usb system are replaced by two fake_localisation-nodes. 

## Typical usage
`roslaunch driving_swarm_loc_sim simulate.launch robot_amount:=5`

## Possible Errors

## Launch files
* amcl.launch
* fake_localisation.launch
* fake_turtlebot_assign.launch
* init_robots.launch
* simulate.launch

## Maps
Contains a map for the simulation. The size is nearly the same as in the swarm lab.

## Nodes
* [fake_localisation](https://github.com/ovgu-FINken/DrivingSwarm/wiki/fake_localisation)
    * a fully configurable fake localization system that takes the data from gazebo an can add noise and fixed transformations
* [fake_turtle_assign](https://github.com/ovgu-FINken/DrivingSwarm/wiki/fake_turtle_assign)
    * adds a tb3_\<j\> to each target\<j\> of a given loc_system (assumes the mapping is correct)

## urdf

## worlds