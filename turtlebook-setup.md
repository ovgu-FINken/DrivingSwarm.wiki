# Setup of MSI GS65 Stealth Thin 8RE
## Install Ubuntu 18.04
1. Create bootable usb-medium with 18.04
2. Before choosing direct install press <kbd>e</kbd> and add `nomodeset=0` next to `quiet splash`
3. Press <kbd>Strg</kbd> + <kbd>X</kbd> to start installation
4. Do not connect to wifi! Minimal install with third-party drivers etc.
5. After install reboot, when rebooting press <kbd>Esc</kbd> to enter grub2, add `nouveau.modeset=0` at end of 'linux' line and press <kbd>Strg</kbd> + <kbd>X</kbd>
6. Open terminal, enter `sudo apt update && sudo apt upgrade -y`
7. Reboot recommended. You should be able to add wifi-connections now.

## Install ros-stuff