# Overview
- [Time incorrect](#time-incorrect)
- [Hostname incorrect](#hostname-incorrect)
- [Package <x> not found](#package-not-found)
- [Build errors](#build-errors)
- [ros-package problems with apt update](#apt-update)
- [Can not get ip address from wlan0](#ip-address-wlan0)
- [Cannot open serial](#open-serial)
- [Gazebo 'Error in REST request'](#gazebo-rest)
- [Gazebo not starting new node](#gazebo-uri)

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
ROS_HOSTNAME=<hostname>
ROS_MASTER_URI=http://<hostname>:11311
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

## IP-address wlan0
- **Symptom**: core-service reports 'Can not get ip-adress from wlan0'
- Follow the instructions [here](robot_upstart-Setup) to replace a line in a script in `/var/opt...`

## Open serial
- **Symptom**: `teleop_mm.launch` does not work, only few topics are published
- `sudo systemctl status core` probably throws errors with `Could not open serial...`
- As answered [here](https://answers.ros.org/question/207892/robot_upstart-could-not-open-port-devttyusb0/), robot upstart can not access `/dev/ttyACM0` (in our case), you have to create a udev-rule ([cf. setup](turtlebot-setup))

# Turtlebook
## Gazebo-REST
- **Symptom**: On roslaunch, gazebo throws `Error in REST request`
- In `~/.ignition/fuel/config.yaml` replace
```
url: https://api.iginitionfuel.org
```
with
```
url: https://api.ignitionrobotics.org
```

## Gazebo-URI
- **Symptom**: Launching an additional gazebo-node on the same computer fails.
- Cf. [Multiple gazebo-instances](gazebo-setup/#multiple-gazebo-instances)