# Intro
SLAM, or **s**imultaneous **l**ocalization and **m**apping, is a problem of both creating a map of the robot's surroundings as well as localizing itself in that map. With the turtlebots this is done by evaluating both the laser sensor and the odometry and publishing both a map and a pose (or a `/tf`-transformation).  
There are four SLAM-algorithms available for our turtlebots:
- Hector,focussed on being as real-time as possible
- Karto, a pose-graph-based SLAM, also very efficient
- Gmapping, the most widely used, albeit more computationally demanding SLAM-algorithm
- Cartographer, by Google, which seeks to provide real-time SLAM (and works pretty well on the turtlebots)
For more comparison of the four cf. the [comparison-page](comparison-slam-algorithms).

# Setup
The SLAM-packages need both laser scans and odometry published. Furthermore they also need the respective transformations, which need to be correctly provided.

# Usage
- Due to the difference (and difficulty) in calling / parameterising the different packages, we recommend using the provided `turtlebot_slam.launch` file, which can be called with the respective SLAM-package's name
- Not all algorithms provide a pose as a topic, but rather publish transformations on `/tf`


WIP @treegeist