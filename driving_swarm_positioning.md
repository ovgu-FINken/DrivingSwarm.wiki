## Purpose 
This package contains the UWB Localization System. It is used to generate Positions of the turtlebots in the Swarmlab using the installed Ultra Wide Band Anchors.  
## Typical usage
`roslaunch driving_swarm_positioning pos_pub.launch`
## Launch files
### pos_pub.launch
This launch file starts the localization system. It therefore launches 3 main components: 
1. range_pub.py 
2. range_filter.py
3. pos_pub.py 
### fake_pos_pub.launch 
This launch file starts the localization system with simulated range messages (generated in _fake_range.py_) to test the localization algorithm 
## Nodes
### range_pub.py
This node connects to a UWB-Device at a given Port (change in code). It then parses the Serial Data and publishes the received distances from the anchor nodes to the tracked nodes in _range messages_ 
### range_filter.py
This node reads, filters and publishes _range messages_ using a median filter over `$WINDOW` values. 
`$WINDOW` can be adjusted in the code.
### pos_pub.py
This node calculates the 2D positions of the targets based on the received _range messages_ .
The calculated positions are then published as a transformation from `loc_system_uwb` to `loc_system_uwb/target<i>` where i is the module id of the tracked module.
Furthermore a transformation from world to loc_system_uwb is published. 
(see Basic Structure in https://github.com/ovgu-FINken/DrivingSwarm/wiki/Localization-System)
The positions of the anchor-nodes in the room, the update rate, the message timeout and the _range_message_ topic can be adjusted in the _RangePositionParameters.yml_
### fake_range.py 
This node simulates received ranges from anchor nodes to a target node to test filter and 2D position calculations 
### turtle_transform.py
This node contains 
## Messages 
### Range message 
driving_swarm_positioning.msg import Range
## Parameters 
## Setup