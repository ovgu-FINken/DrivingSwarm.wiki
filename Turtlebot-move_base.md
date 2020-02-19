# Intro
[move_base](http://wiki.ros.org/move_base) is a package for robot navigation. It provides a ROS interface to the navigation stack of the robot. With this you can configure and execute local and global plans for navigation nad send goals on the map to drive to.
 
# Setup
move_base needs a map to create a costmap, an odom topic and the respective frames. The odom topic is provided by default, the map can be given by e.g. a [map_server](http://wiki.ros.org/map_server) (or [SLAM](turtlebot-slam) for that matter).

# Usage
- The most common use case is sending goals for the robot to drive to
  - Goals published in `/turtlebotX/move_base_simple/goal` will be taken as new goals
  - move_base also implements a SimpleActionServer, with which you can send goals etc.
- You can send goals in rqt by adding "Tool Properties" to the panels and editing the to-be-published topic of `NavGoal2D` and then dragging a goal on the map
- You can clear the current costmap by calling `/clear_costmaps` as a service
- Examples on how to integrate move_base into your `.launch`-files can be found in `core/launch/turtlebot_move_base.launch`
