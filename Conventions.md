# Coding
## Code-Style
- Use snake_case for python variables and functions
- Use CapWord for class names
- Use 4 spaces for indentation
## Misc
- Use [yaml](https://en.wikipedia.org/wiki/YAML) for config-files, storage etc.
- In `launch` files that are for single robots the argument `robot_name` should be used to set the robot specific params/prefixes

# Packages
## Topics
- Should be published in the namespace of the robot, so e.g.`turtlebot3/$Topicname`
## General
- Naming in snake_case
- Set Sebastian Mai + yourself as maintainer
- Use MIT-License ([ROS-Wiki](http://wiki.ros.org/DevelopersGuide#Licensing))
## Workflow
- create package using `catkin create pkg *packagename*`
- set all necessary parameters in `package.xml` (Description, Maintainer, License)
- Package as submodule
- Repository created by supervisor