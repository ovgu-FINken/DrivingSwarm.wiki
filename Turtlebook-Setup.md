# Setup of MSI GS65 Stealth Thin 8RE
## Install Ubuntu 18.04
1. Create bootable usb-medium with 18.04
2. Before choosing direct install press <kbd>e</kbd> and add `nomodeset=0` next to `quiet splash`
3. Press <kbd>Strg</kbd> + <kbd>X</kbd> to start installation
4. Do not connect to wifi! Minimal install with third-party drivers etc.
5. After install reboot, when rebooting press <kbd>Esc</kbd> to enter grub2, press <kbd>e</kbd>, add `nouveau.modeset=0` at end of 'linux' line and press <kbd>Strg</kbd> + <kbd>X</kbd>
6. Open terminal, enter `sudo apt update && sudo apt upgrade -y`
7. Reboot recommended. You should be able to add wifi-connections now.

## Install ros-stuff

We are using ros melodic, since its the recommended version for usage with Ubuntu 18.04

1. Setup the sources.list: `sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'`
2. Setup the keys: `sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116`
3. Update Packages: `sudo apt update`
4. Install ros: `sudo apt install ros-melodic-desktop-full`
5. Initialize rosdep: `sudo rosdep init && rosdep update`
6. Setup environment: `echo "source /opt/ros/melodic/setup.bash" >> ~/.bashrc && source ~/.bashrc`
7. Install other dependencies: `sudo apt install -y python-rosinstall python-rosinstall-generator python-wstool build-essential ros-melodic-joy ros-melodic-teleop-twist-joy ros-melodic-teleop-twist-keyboard ros-melodic-laser-proc ros-melodic-rgbd-launch ros-melodic-depthimage-to-laserscan ros-melodic-rosserial-arduino ros-melodic-rosserial-python ros-melodic-rosserial-server ros-melodic-rosserial-client ros-melodic-rosserial-msgs ros-melodic-amcl ros-melodic-map-server ros-melodic-move-base ros-melodic-urdf ros-melodic-xacro ros-melodic-compressed-image-transport ros-melodic-rqt-image-view ros-melodic-navigation ros-melodic-interactive-markers python-catkin-tools distcc* ccache distccmon-gnome gcc-arm-linux-gnueabihf`
8. Create workspace: `mkdir ~/catkin_ws && cd ~/catkin_ws`
9. Clone repo: `git clone https://github.com/ovgu-FINken/DrivingSwarm.git && cd DrivingSwarm`
10. Install dependencies: `catkin_make`
11. Add the environment variables to the .bashrc: `nano ~/.bashrc`
12. Add the following lines, replacing <hostname> with the name of the machine (specified during setup): 
```
export ROS_MASTER_URI=http://<hostname>:11311
export ROS_HOSTNAME=<hostname>
export TURTLEBOT3_MODEL=burger
source/opt/ros/melodic/setup.bash
source ~/DrivingSwarm/devel/setup.bash
```
13. Save using <kbd>CTRL</kbd>+<kbd>O</kbd>, <kbd>CTRL</kbd>+<kbd>X</kbd>
14. Reload .bashrc: `source ~/.bashrc`

## Does not work yet: Setup Network Interface

The goal is to enable DHCP on every external network interface, so that we can connect to the turtlebots without the need for a dedicated router.

1. Disable predictable network interface names:
   - open `/etc/default/grub` using `sudo nano /etc/default/grub`
   - add `net.ifnames=0` to the end of the line starting with `GRUB_CMDLINE_LINUX_DEFAULT`. **Make sure to add this argument inside the quotes**
   - save using <kbd>CTRL</kbd>+<kbd>O</kbd>, <kbd>CTRL</kbd>+<kbd>X</kbd>
   - Update grub using `sudo update-grub`
   - reboot
2. Configure `eth1` to be able to serve DHCP
   - open `/etc/network/interfaces` using `sudo nano /etc/network/interfaces`
   - paste the following content at the end of the file:

      ```
      iface eth1 inet static
          address 10.0.0.1/24
          gateway 10.0.0.1
      ```
   - save using <kbd>CTRL</kbd>+<kbd>O</kbd>, <kbd>CTRL</kbd>+<kbd>X</kbd>
3. Configure DHCP on the interface `eth1`
   - execute `sudo apt install -y dnsmasq`, **There might be some errors during installation, ignore them for now**
   - open `/etc/dnsmasq.conf` using `sudo nano /etc/dnsmasq.conf`
   - scroll to the end of the file and add the following content:
      ```
      port=0
      interface=eth1
      dhcp-range=10.0.0.10,10.0.0.200,2m
      ```
4. Restart the network manager using `sudo /etc/init.d/networking restart`

## Second try on network setup

1. Disable predictable network interface names:
   - open `/etc/default/grub` using `sudo nano /etc/default/grub`
   - add `net.ifnames=0` to the end of the line starting with `GRUB_CMDLINE_LINUX_DEFAULT`. **Make sure to add this argument inside the quotes**
   - save using <kbd>CTRL</kbd>+<kbd>O</kbd>, <kbd>CTRL</kbd>+<kbd>X</kbd>
   - Update grub using `sudo update-grub`
   - reboot
2. Configure `eth1` to be able to serve DHCP
   - open `/etc/network/interfaces` using `sudo nano /etc/network/interfaces`
   - paste the following content at the end of the file:

      ```
      iface eth1 inet static
          address 10.0.0.1/24
          gateway 10.0.0.1
      ```
   - save using <kbd>CTRL</kbd>+<kbd>O</kbd>, <kbd>CTRL</kbd>+<kbd>X</kbd>
4. Restart the network manager using `sudo /etc/init.d/networking restart`
1. `sudo apt-get install isc-dhcp-server`
2. `nano /etc/default/isc-dhcp-server` add `eth1` at `INTERFACESv4=""`
3. `sudo mv /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.old`
4. `sudo nano /etc/dhcp/dhcpd.conf` paste 
    ```
    authoritative;

    subnet 10.0.0.0 netmask 255.255.255.0 {
            range 10.0.0.2 10.0.0.254;
            interface eth1;
            default-lease-time 1;
    }
    ```
5. `sudo /etc/init.d/isc-dhcp-server start`