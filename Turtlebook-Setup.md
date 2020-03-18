# Setup of a new account
1. Get an admin / your supervisor to create a new account for you / your team.
2. Add the following lines to `~/.bashrc`, replacing <hostname> with the name of the machine (specified by Michael, ask in the lab): 
```
export ROS_MASTER_URI=http://<hostname>:11311
export ROS_HOSTNAME=<hostname>
export TURTLEBOT3_MODEL=burger
source /opt/ros/melodic/setup.bash
source ~/DrivingSwarm/devel/setup.bash
```
3. Clone the repository into `~/DrivingSwarm` and use `gitman install` to clone recursively
4. Use `exec $SHELL` to resource your bash
5. Do `catkin build` in `~/DrivingSwarm/`

# Setup of MSI GS65 Stealth Thin 8RE
## Install Ubuntu 18.04
1. Create bootable usb-medium with 18.04
2. Before choosing direct install press <kbd>e</kbd> and add `nomodeset=0` next to `quiet splash`
3. Press <kbd>Strg</kbd> + <kbd>X</kbd> to start installation
4. Do not connect to wifi! Minimal install with third-party drivers etc.
5. After install reboot, when rebooting press <kbd>Esc</kbd> to enter grub2, press <kbd>e</kbd>, add `nouveau.modeset=0` at end of 'linux' line and press <kbd>Strg</kbd> + <kbd>X</kbd>
6. Open terminal, enter `sudo apt update && sudo apt upgrade -y`
7. Reboot recommended. You should be able to add wifi-connections now.
8. Disable suspend on closing lid (in gnome-tweak-tools)

## Install ros-stuff

We are using ros melodic, since its the recommended version for usage with Ubuntu 18.04

1. Setup the sources.list: 
```
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
```
2. Setup the keys: 
```
sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654
```
3. Update Packages: `sudo apt update`
4. Install ros: `sudo apt install ros-melodic-desktop-full`
5. Initialize rosdep: `sudo rosdep init && rosdep update`
6. Setup environment: `echo "source /opt/ros/melodic/setup.bash" >> ~/.bashrc && source ~/.bashrc`
7. Install other dependencies:
```
sudo apt install -y python-rosinstall python-rosinstall-generator python-wstool build-essential ros-melodic-rqt ros-melodic-rviz ros-melodic-joy ros-melodic-teleop-twist-joy ros-melodic-teleop-twist-keyboard ros-melodic-laser-proc ros-melodic-rgbd-launch ros-melodic-depthimage-to-laserscan ros-melodic-rosserial-arduino ros-melodic-rosserial-python ros-melodic-rosserial-server ros-melodic-rosserial-client ros-melodic-rosserial-msgs ros-melodic-amcl ros-melodic-map-server ros-melodic-move-base ros-melodic-urdf ros-melodic-xacro ros-melodic-compressed-image-transport ros-melodic-rqt-image-view ros-melodic-navigation ros-melodic-interactive-markers ros-melodic-master-discovery-fkie ros-melodic-master-sync-fkie ros-melodic-robot-state-publisher ros-melodic-open-karto ros-melodic-cartographer ros-melodic-gazebo-ros ros-melodic-gazebo-plugins python-catkin-tools distcc ccache distccmon-gnome gcc-arm-linux-gnueabihf
```
8. Create workspace: `mkdir ~/catkin_ws && cd ~/catkin_ws`
9. Clone repo: `git clone https://github.com/ovgu-FINken/DrivingSwarm.git && cd DrivingSwarm`
10. Install dependencies: `catkin_make`
11. Add the environment variables to the .bashrc: `nano ~/.bashrc`
12. Add the following lines, replacing <hostname> with the name of the machine (specified by Michael, ask in the lab): 
```
export ROS_MASTER_URI=http://<hostname>:11311
export ROS_HOSTNAME=<hostname>
export TURTLEBOT3_MODEL=burger
source /opt/ros/melodic/setup.bash
source ~/DrivingSwarm/devel/setup.bash
```
13. Save using <kbd>CTRL</kbd>+<kbd>O</kbd>, <kbd>CTRL</kbd>+<kbd>X</kbd>
14. Reload .bashrc: `source ~/.bashrc`

## Setup distcc
1. Check if distcc is installed with `distcc --version`  (If not, install it with `sudo apt install -y distcc`)
2. Edit the distcc-config-file: `sudo nano /etc/default/distcc` and add
```sh
STARTDISTCC="true"
ALLOWEDNETS="127.0.0.1 <raspberry-ip>"
```
3. Restart the turtlebook