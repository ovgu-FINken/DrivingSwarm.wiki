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
Furthermore a transformation from `world` to `loc_system_uwb` is published. 
(see Basic Structure in https://github.com/ovgu-FINken/DrivingSwarm/wiki/Localization-System)
The positions of the anchor-nodes in the room, the update rate, the message timeout and the _range_message_ topic can be adjusted in the _RangePositionParameters.yml_
### fake_range.py 
This node simulates received ranges from anchor nodes to a target node to test filter and 2D position calculations 
### turtle_transform.py
This node needs to be run on the turtlebots. Its purpose is to publish a transformation from `loc_system_uwb/target<i>` to `loc_system_uwb/tb3_<j>` where i is the module number connected to the turtlebot and j the number of the turtlebot. To do so, it reads the id of its UWB-module (serial). Due to setup issues of the raspberry pi serial interface during boot, this might be replaced with a lookup table, where each turtlebot has an module-ID assigned to
## Messages 
### Range message 
`#Range Message` <br/>
`uint8 src `<br/>
`uint8 dest `<br/>
`float64 range `  
The Range message consists of a source (src), destination (dest) and a range. 
Usage: `driving_swarm_positioning.msg import Range`
## Parameters 
all configurable parameters are accessible in _RangePositionParameters.yml_
it contains :
* positionUpdateRate - how often is a position calculated 
* rangeTimeout - if there is no update for "rangeTimeout" seconds, it wont be used in the position calculation anymore 
* anchors - the positions of the anchor-nodes and their IDs 
* RangeMessageTopic - the range message topic on which the positions are calculated on <br/>
FakeRange Parameters: 
* UpdateRate - the rate in which the fake range node publishes ranges 
* Targets - the positions of the fake targets to which the ranges are published to 
## Setup