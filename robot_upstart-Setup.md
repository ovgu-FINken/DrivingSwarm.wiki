# Purpose
Multi-master is used to get a decentralized network of ros-devices independent of another. This allows us to have a flexible setup, since no master has to run permanently. Furthermore, you can also have a relatively easily setup heterogenous population of real / simulated robots.
# Usage

**IMPORTANT** (2020-02-03): replace 
```bash
echo `LANG=C ifconfig...`
```
in `/opt/ros/melodic/lib/robot_upstart/getifip` with
```bash
echo `LANG=C ifconfig $1 | perl -lne '/inet (addr:)?(.[^ ]+)/ && print $2'`
```
(old package in repository, if package is newer than 2019.12.13, ignore this text)

1. To install the bootup-launchfile for a specific device, run:
    - For turtlebooks, use 
```rosrun robot_upstart install core/launch/turtlebook_bootup.launch```
    - For turtlebots, use
```rosrun robot_upstart install core/launch/turtlebot_bootup.launch --symlink --setup /home/turtle/DrivingSwarm/src/core/cfg/upstart.sh --interface wlan0```
    - `--symlink` is **optional**, the bootup-script is then symlinked, you can then reload with `sudo systemctl restart core`
    - Edit `DrivingSwarm/src/core/cfg/upstart.sh` (and `~/.bashrc` while you are at it) and change `ROS_HOSTNAME` to the respective ip-adress / hostname
2. Activate Service using `sudo systemctl start core`

## If you want to add new modules to the bootup (non-symlink)
1. Delete the old script 
    - `rm /etc/ros/melodic/core.d/turtlebot_bootup.launch` for turtlebot
    - `rm /etc/ros/melodic/core.d/turtlebook_bootup.launch` for turtlebook
2. Rerun step 2 from above