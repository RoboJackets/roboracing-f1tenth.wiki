# Notes
## Spring 2025

### 04/15 CoC
- Discovered issue with SSD when attempting to build ROS2 found compatibility sheet, and planning on getting compatible with foundation money
- Create proper wall_follower package in UDP_send_message branch
- Add Hokuyo LiDAR submodule to UDP_send_message branch
- understand that we need to convert pointcloud-to-laserscan
- need to confirm firmware communication and protocols to know when the jetson should be controlling the robot vs not
#### Varun helped out, notes from him
- robot should be able to send feedback to the jetson (such as whether the robot is stopped or not)
- Learn how to take bag recordings of lidar, IMU, and realsense data
- get the robot to move on blocks by sending commands through rostopic pub
- roll the robot through the parking lot (with cones and maybe lines drawn on the ground) and collect bag data from all sensors

### 04/13 SCC
- Resolved ROS2 installation on second jetson (now it's actually installed)
- Made progress on various camera filters
- Preparing for next Sunday testing
- Setting up ROS nodes for sending/receiving Ackermann messages

### 04/10 CoC
- Successfully installed ROS2 Humble onto second Jetson
- Successfully able to send UDP messages to ROS Node
- Began writing python code for Lidar data processing

### 04/08 CoC
- Successfully booted the second Jetson
- Pushed basic cone mapping with top down projection
- Working on processing ackerman-drive-state msgs and formatting to udp
- Began work on sensor fusion algorithm