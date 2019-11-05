# Overview
- [Time incorrect](#time-incorrect)
- [Hostname incorrect](#hostname-incorrect)
- [Package <x> not found](#package-not-found)
- [catkin build / cdistcc](#build-errors)
- [ros-package problems with apt update](#apt-update)

# Turtlebot

## Time incorrect
- **Symptom**: No transform / clockskew etc.
- Resolution:
```
timedatectl set-ntp off
timedatectl set-ntp on
```
- Or use `tfix` as an alias for both

## Hostname incorrect
- **Symptom**: Can't reacht turtlebot / problems with multimaster hostname
- Check for hostnames with `hostname` - If not correct / different on multiple devices, change in .bashrc:
```sh
ROS_HOSTNAME=<hostname>.local
ROS_MASTER_URI=http://<hostname>.local:11311
```

## Build errors
- **Symptom**: catkin build / cdistcc -errors / not working
- make sure devel and build are deleted (`catkin clean`)
- distcc needs `DISTCC_DIR` in .bashrc of the turtlebot
- IP of server needs to be set at `LISTENER` in `/etc/default/distcc`
- use `sudo tail --follow /var/log/distccd.log` to see if jobs arrive on turtlebook

## apt update
- **Symptom**: On `sudo apt update` ros-packages throw errors
- Check if all packages are installed [cf. here](turtlebook-setup)
- Or re-add ros-package-sources [cf. here](turtlebook-setup)