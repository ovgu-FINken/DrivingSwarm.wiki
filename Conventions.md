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
- Should be published in the namespace of the robot, so e.g.`/turtlebotX/$Topicname`
## General
- Naming in snake_case
- Set Sebastian Mai + yourself as maintainer
- Use MIT-License ([ROS-Wiki](http://wiki.ros.org/DevelopersGuide#Licensing))
## Workflow
- Create package using `catkin create pkg *packagename*`
- Set all necessary parameters in `package.xml` (Description, Maintainer, License)
- Package as gitman-style submodule ([cf. documentation](https://gitman.readthedocs.io/en/latest/use-cases/submodules/))
- Repository created by supervisor