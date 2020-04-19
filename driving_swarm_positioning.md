## Purpose 
This package contains the UWB Localization System. It is used to generate Positions of the turtlebots in the Swarmlab using the installed Ultra Wide Band Anchors.  
## Typical usage
`roslaunch driving_swarm_positioning pos_pub.launch`
## Launch files
### pos_pub.launch
### fake_pos_pub.launch 
This launch file starts the localization system with simulated range messages (generated in _fake_range.py_)to test the localization algorithm 
## Nodes
### range_pub.py
### range_filter.py
### pos_pub.py
### fake_range.py 
## Parameters 
## Setup