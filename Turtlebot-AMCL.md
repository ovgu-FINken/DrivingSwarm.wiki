# Intro
[AMCL](http://wiki.ros.org/amcl) is a package for robot localisation in 2D.
It provides adaptive Monte Carlo localisation for a probabilistic localisation approach on the basis of a given map and laser scan data.

# Setup
AMCL needs a map (normally via service call, is configurable though) and a laser scan topic. The laser scan topic is provided by default, the map can be given by e.g. [map_server](http://wiki.ros.org/map_server).

# Usage
- The position is / should be published under `/turtlebotX/amcl_pose`
- If you want AMCL, you probably want it to be always on, therefore it is recommended putting it into `core/launch/turtlebot_bootup.launch` 
- If you can not provide a initial starting position, calling the service `/global_localization` will reset the robots pose and make it easier to re-find your position.
- Examples on how to integrate AMCL into your `.launch`-files can be found in `core/launch/turtlebot_amcl.launch`.