# Coding
## Code-Style
- Use snake_case for python variables and functions
- Use CapWord for class names
- Use 4 spaces for each indentation level
## Misc
- Use [yaml](https://en.wikipedia.org/wiki/YAML) for config-files, storage etc.
- In `launch` files that are for single robots the argument `multi_robot_name` should be used to set the robot specific params/prefixes

# Documentation
**DOCUMENT AS MUCH AS YOU CAN.**  
If it helped you, it will probably also help other people further down the line. Documentation should be in English, so that our international students can also benefit from your findings.

# Packages

## General
- Naming in snake_case
- Set Sebastian Mai + yourself as maintainer
- Use MIT-License ([ROS-Wiki](http://wiki.ros.org/DevelopersGuide#Licensing))

## Workflow
- Create package using `catkin create pkg package_name`
- Set all necessary parameters in `package.xml` (Description, Maintainer, License)
- Repository created by supervisor
- Package as gitman-style submodule ([cf. documentation](https://gitman.readthedocs.io/en/latest/use-cases/submodules/))
- Create a wiki page for your package

## Documentation
Create a wiki page under "Packages" of the wiki homepage. 
This page should encompass:
- Purpose - Why and what does your package do?
- Usage - How do you use your package?
- Possible Errors - Common errors with your package.
You can also just refer to the guide further down the wiki-home.

## Namespaces
- Topics should be (configurably) published in the namespace of the robot / launching node, so e.g.`/turtlebotX/$Topicname`
- TF-data should be (configurably) published in the namespace of the robot, so e.g. `turtlebotX/$frame_name`