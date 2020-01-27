# Script for flashing the SD-card
- Use [turtlewriter](https://github.com/m4lik/turtlewriter) for creating sd-card images
- Recommended image: armhf for Raspberry PI 3B from [here](cdimage.ubuntu/releases/18.04.3/release/)
- Use `xz -d ubuntu...img.xz` to decompress
- Use `lsblk` for displaying the SD-card mount point
- Turtlebot-number = number on SD-card

# Manually
- Setup ubuntu-server-image for Raspberry Pi 3b+
- Install ros-packages
- Copy .bashrc from turtlewriter
- Clone this repositories' master
- Setup `distcc` etc.