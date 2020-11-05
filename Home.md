# Welcome
**NOTE:** Use the table in [here](sd-cards) for managing ownership of SD-cards / turtlebot-numbers!

## Introduction
- [Starting with DrivingSwarm](drivingswarm-start)
- [Conventions](conventions)

## General Setup
- [Turtlebook-Setup](turtlebook-setup)
- [Turtlebot-Setup](turtlebot-setup)
- [gazebo-Setup (Simulation)](gazebo-setup)
- [MultiMaster-Setup (robot_upstart)](robot_upstart-Setup)
- [SLAM-Setup](turtlebot-slam)
- [AMCL-Setup](turtlebot-amcl)
- [move_base-Setup](turtlebot-move_base)
- [SD-cards / numbers](sd-cards)

## Packages
- [core](core)
- [base_behaviour (WIP)](base_behaviour)
- [whycon (Camera Tracking)](camera-tracking)
- [driving_swarm_positioning (UWB Localization)](https://github.com/ovgu-FINken/DrivingSwarm/wiki/driving_swarm_positioning)
- [driving_swarm_evolution (Evolutionary Robotics)](driving_swarm_evolution)
- [Localization-System (multiple packages)](https://github.com/ovgu-FINken/DrivingSwarm/wiki/Localization-System)

### Unmaintained
- [BehaviourAPI](behaviourapi)

## Tools
- [teleop for Multimaster](core#teleop_mm)
- [turtlewriter for SD-card-flashing](https://github.com/ovgu-FINken/turtlewriter)

## Research
- [Comparison of SLAM-algorithms](comparison-slam-algorithms)

## Miscellaneous
- [Common Errors](common-errors)
- [Useful Links](useful-links)

# Write a new wiki-entry for a package
The base-structure of a new wiki-entry for a package consists of the following sections
1. **Purpose** <br />
    Should give a brief overview of what the package does and how it is build. Give any information that can be useful to understand, how the package works.
2. **Usage** <br />
    Describe, how your package is used. If there are multiple use-cases, describe all of them in different subsections.
Describe how to launch your package, give examples and describe the general usage of your module. Describe in detail, what your module does, how it does it, what topics it publishes or subscribes to, how the topics should be/are formed and the like.
3. **Possible Errors** <br />
    Describe, which errors can possibly occur during usage of your module. Split this section into the same subsections as in Usage. Give possible fixes to these problems and - if possible - link further information on how to deal with the error.

Also if your package contains any tool that can directly be used by the user, please provide a reference to the section where its usage is described and put that reference into the [Tools-Subsection](#tools)