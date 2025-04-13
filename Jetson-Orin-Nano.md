## Setup
### Booting up Jetson
1. Flash SD card (use balena etcher)
2. Insert SD card to Jetson and turn it on
3. If it doesn't boot the OS immediately, follow [this link](https://forums.developer.nvidia.com/t/orin-nano-wont-boot-lt4launcher-attempting-recovery-boot/255302)
### Installing ROS2 Humble
Follow the instructions [here](https://docs.ros.org/en/humble/Installation/Alternatives/Ubuntu-Development-Setup.html). Keep in mind that `colcon build` will take over an hour to run.
If package `rclpy` fails, then uninstall `python 2.7` with `sudo apt-get remove python2.7` and clear the build cache (`cd ~/ros2_humble` and `rm -rf build/ install/ log/`). Then try rebuilding.


## Network
### UDP connection setup Jetson Orin Nano
1. Install netcat on Jetson if it doesn't already exist (check if package exists with command nc)
2. Run this command to set manual mode ```sudo nmcli c mod [CONNECTION_NAME] ipv4.method manual``` where [CONNECTION_NAME] is replaced with the name of your WiFi connection that you got from step 8.
3. Set static ip, preferably as 192.168.20.[some number here] using this command: ```sudo nmcli c mod [CONNECTION_NAME] ipv4.address [NEW_ADDRESS]/[CIDR]```
4. Run this command to send UDP packets ```echo "Hello World" | nc -u 192.168.20.2 8888```

### Ethernet Connection (Windows 11)

- Windows Firewall Inbound Rule
Before testing UDP connections via ethernet cable. Make sure that 'Windows Defender Firewall with Advanced Security' is not blocking UDP connections to the Jetson Orin Nano.

- Creating an inbound rule
Refer to this tutorial: https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/configure

- Configuring IPV4 to allow for UDP Connections
For windows, go to Settings > Network & Internet > Ethernet > IP Assignment
1. Set 'Edit IP Settings' to Manual
2. Turn IPv4 on and set the 'IP address' to 192.168.20.4 (Make sure that two devices are not using the same IP address)

- Windows Firewall Inbound Rule
### Testing on Windows for sent UDP commands
To test UDP commands on windows, use the following commands below (make sure netcat is installed):
1. ssh roboracing@192.168.20.2
2. ncat -ul 8888 (to catch incoming UDP commands.) Listening