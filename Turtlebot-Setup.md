# Script for flashing the SD-card
- Run `setup.py` from [turtlewriter](https://github.com/m4lik/turtlewriter) for creating sd-card images
- Recommended image: armhf for Raspberry PI 3B from [here](http://cdimage.ubuntu.com/releases/18.04.3/release/)
- Use `xz -d ubuntu...img.xz` to decompress
- Use `lsblk` for displaying the SD-card mount point
- Turtlebot-number = number on SD-card

## After first-run script is done (use `htop` to check)
- `sudo reboot`
- `catkin build` in `~/DrivingSwarm/`
  - Install additional needed packages with `apt`
  - Check whether distcc is used or not (cf. [common-fixes](common-errors#build-errors))
- (2020.01.28) Script does not install `ros-melodic-hls-lfcd-lds-driver`
  - Use `sudo apt install` for installing
  - Afterwards create a udev-rule with `sudo nano /etc/udev/rules.d/laser_sensor.rules` with:
```
# sets rw for laser sensor
KERNEL=="ttyACM0", MODE="0666"
```
- Install robot upstart as shown in [Multimaster Setup](multimaster-setup)
- `sudo reboot`
- **IMPORTANT**: As of now (2020.01.28) you have to edit `.bashrc` and edit `ROS_HOSTNAME` and `ROS_MASTER_URI` to the ip-adress / network-hostname

# Manually
- Setup ubuntu-server-image for Raspberry Pi 3b+
- Install ros-packages
- Copy .bashrc from turtlewriter
- Clone this repositories' master
- Setup `distcc` etc.