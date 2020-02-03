# Using the script
- Run `setup.py` from [turtlewriter](https://github.com/ovgu-FINken/turtlewriter) for creating sd-card images
- Recommended image: armhf for Raspberry PI 3B from [here](http://cdimage.ubuntu.com/releases/18.04.3/release/)
- Use `xz -d ubuntu...img.xz` to decompress
- Use `lsblk` for displaying the SD-card mount point
- Turtlebot-number = number on SD-card

## After first-run script is done (use `htop` to check)
- `sudo reboot`
- `catkin build` in `~/DrivingSwarm/`
  - Install additional needed packages with `apt`
  - Check whether distcc is used or not (cf. [common-fixes](common-errors#build-errors))
- **IMPORTANT** (2020-01-28): Script does not install `ros-melodic-hls-lfcd-lds-driver`
  - Use `sudo apt install` for installing
- Copy the udev-rules file from `turtlebot3/turtlebot3_bringup/99-....rules` to `/etc/udev/rules.d/`
- Install robot_upstart as shown in [robot_upstart-Setup](robot_upstart-setup)
- Edit `DrivingSwarm/src/core/cfg/upstart.sh` and change `ROS_HOSTNAME` to the respective ip-adress / hostname
- `sudo reboot`
- **IMPORTANT** (2020-01-28): you have to edit `.bashrc` and edit `ROS_HOSTNAME` and `ROS_MASTER_URI` to the ip-adress / network-hostname

# Manually
- Setup ubuntu-server-image for Raspberry Pi 3b+
- Install ros-packages
- Copy .bashrc from turtlewriter
- Clone this repositories' master
- Setup `distcc` etc.