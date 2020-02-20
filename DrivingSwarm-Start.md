# Intro
Hi! This page is intended for people having a fresh start with the DrivingSwarm project.
Read up on the project's structure, ROS, and how to set up the real and fake robots!

# Project
The DrivingSwarm project was created at the swarmlab, Otto-von-Guericke-Universität in Magdeburg, Germany.
It serves as a research platform for swarm and multi-agent robotics of smaller scale. 
For working / contributing on/to this project, we recommend to check out these [conventions](conventions), to ensure some level of quality here.

## Repository
![gitman-vis](https://github.com/ovgu-FINken/DrivingSwarm/blob/master/doc/gitman/gitman_doc.png)
The repository uses [gitman](http://gitman.readthedocs.io) for managing ROS-packages as "submodules". This means, that the packages are actually cloned into a hidden `.gitman`-directory, which is managed in `gitman.yml`. The "directories" in `src/` are actually symbolic links, pointing to the `.gitman`-equivalent.

# ROS-Intro
ROS, the **r**obot **o**perating **s**ystem, is a robotics middleware, designed for controlling, interacting and interfacing with (multiple) robots.
Our setup is based on Ubuntu Linux 18.04 and the (recommended) distribution "Melodic Morenia".
Therefore, we currently use ROS"1", which strongly differs from ROS2, there are however plans to, at some point, migrate versions.
To gain a first look at ROS, we highly recommend the following:
- Get a live demo in the swarmlab
- Get a general introduction by a fellow student in the swarmlab        
- Read the linked articles regarding ROS and introduction to ROS [here](useful-links) 

# Real Robots
The currently used robot-platform is the turtlebot3 (burger).
It is a small, stacked robot, equipped with two motors, a LIDAR sensor, and batteries, controlled by both an additional board and a Raspberry Pi 3B+ (planned to be a Raspberry Pi 4B in future).
They run Ubuntu Server 18.04 (armhf) and are therefore preferrably accessed via ssh.
For getting started with using the real turtlebots, we recommend you checking out [this](turtlebot-setup) for setting up a new turtlebot (don't be afraid to ask your fellow students for help). For setting up you also probably want a new [SD-card](sd-cards).
Furthermore, we recommend reading up on the turtlebots by checking out the links [here](useful-links).

# Simulation
You can also simulate the robots by using gazebo.
Launching it with gazebo-ros leads to a simulated, yet fully ROS-compatible robot, which can be easily interacted with.
For the purpose of running these simulations, the lab currrently has one dedicated, fully set-up notebook (turtlebook1).                              
For getting started we recommend you looking [here](gazebo-setup) or [here](useful-links) for a collection of useful links (also regarding gazebo).
