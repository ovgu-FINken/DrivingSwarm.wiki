# Driving Swarm: Camera-Tracking
This explains our internal whycon setup for tracking the Turtlebots. A whycon-marker (which is a black ring on white ground) is placed on the laser-scanner of the robot. A stationary camera is configured to find the positions of these markers.

## Setup
1. Checkout `WTP-Localisation`-branch of [DrivingSwarm](https://github.com/ovgu-FINken/DrivingSwarm) Repository
2. Use `gitman install` to download dependencies, `gitman` can be installed as a python package
3. Build the catkin workspace (`catkin build`, from the python package `catkin_tools`)
4. `source devel/setup.bash`
5. Adjust `outer_diameter` and `inner_diameter` in `launch/whycon.launch` to the dimensions of your trackers. (Look at the [Whycon-Tutorial](https://github.com/lrse/whycon/wiki/Tutorial) for details on this.)

You can skip the next two steps if you use the USB camera of the Swarmlab.

4. Make sure `camera.launch` provides a ROS camera driver and uses the `/camera` prefix. It also has to provide a [`camera_info_manager`](http://wiki.ros.org/camera_info_manager). The current file is tailored to the USB camera of the lab.
5. A (intrinsic) calibration file needs to be created using ROS [`camera_calibration`](http://wiki.ros.org/camera_calibration/Tutorials/MonocularCalibration). An example for said camera can be found in `src/cal_1080.yml`. This needs to be done only once per camera.
7. Scene calibration (needs to be done every time the camera is moved):
    * adjust camera and place 4 markers with correct height (same height as the robots) in a 1m square
    * Run setaxis script:
        * `roslaunch whycon whycon.launch targets:=4` (keep open)
        * `roslaunch whycon set_axis.launch`


Note: The `set_axis` script creates `~/.ros/whycon_transforms.yml`, which is automagically loaded by the `whycon` node.
The `transformer` node, a part of `whycon`,  generates poses in 2D and 3D. These are supposed to be in world coordinates.

## Usage
Just run `roslaunch whycon whycon.launch targets:=4`. Replace `4` with the number of markers you want to track.

## Additions to whycon-ROS for our setup:
The poses from the transformer node do not contain orientation, and the xy-coordinates of the 2D and 3D poses do not match. They are published in `geometry_msgs/PoseArray` messages.

The most interesting output is `/whycon/transformed_poses_2d`, containing the estimate positions in arena coordinates.

A glue node for converting those poses to TF messages is included: `whycon_glue`

The nodes interact like this when started via `whycon.launch`:
![](https://i.imgur.com/1166E15.png)
The TF tree looks like this:
![](https://i.imgur.com/wsn56dl.png)
The `whycon`-node uses TF internally to define a transform between `world` and `whycon`.
This transform is apparently used by the `transformer`-node.



About the IDs: The circle-detectors are reused every frame. That means, as long as we don't lose sight of one particular marker, its ID remains the same. If we lose track of multiple markers, their IDs cycle around.
Known Issue: The tracking becomes painfully slow when not all markers are found.

## References
* Whycon: https://github.com/lrse/whycon
* Whycon-Wiki: https://github.com/lrse/whycon/wiki
* Our fork of whycon: https://github.com/ovgu-FINken/WhyCon_Ros

## You just want to copy commands?
```bash
pip3 install gitman catkin_tools
git clone git@github.com:ovgu-FINken/DrivingSwarm.git -b WTP-Localisation
cd DrivingSwarm
gitman install
source /opt/ros/melodic/setup.bash
catkin build
source devel/setup.bash
nano src/whycon/launch/camera.launch # is the USB cam really video0? it might be video2
nano src/whycon/launch/whycon.launch # adjust marker size
# intrinsic calibration is already done for the USB cam, so we can skip that:
# rosrun camera_calibration cameracalibrator.py --size 8x6 --square 0.054 image:=/camera/image_raw camera:=/camera
# launch whycon:
roslaunch whycon whycon.launch targets:=4
# now place 4 markers in 1m square
# open second terminal and launch:
roslaunch whycon set_axis.launch
# kill both processes now, close the second terminal
roslaunch whycon whycon.launch targets:=4
# now that ~/.ros/whycon_transforms.yml exists, whycon will calculate 2D world coordinates
# the preview window is called image_view and can be commented out in whycon.launch if not needed
```

## Basler Gigabit Ethernet Camera:
Work has been done on the Swarmlab-internal `CameraTracking`-Package to support the ceiling camera. The driver was missing a `camera_info_manager`. This has been added here: https://github.com/maz3max/CameraTracking/tree/camera_info. It might just work, but the `camera_calibration` package needs to be installed on `brain` to do the instrinsic calibration. Remember: the driver-node needs the `camera_info_url` parameter to point it to the calibration file, just like seen in the current `launch/camera.launch`.