# CMPUT 412 Competition 4/5 Report
## Authors: Revan MacQueen, Jordan McCarthy

# Purpose and Prerequisites
## Purpose
The purpose of this system is to follow a line on the ground while performing various computer vision and manipulation tasks at designated spots along the course. These tasks include object counting, colour recognition and shape detection and box pushing. Additionally, there is a "parking lot" at which the robot must park at a stall denoted by a shape seen earlier and push a box to a stall marked with an AR tag.

## Prerequisites
This project was built on Ubuntu 16.04 using ROS kinetic and python3. The appropriate links are below. 

https://www.ubuntu.com/download/alternative-downloads

http://wiki.ros.org/kinetic/Installation/Ubuntu

To install python3 if you don't already have it, open a terminal window and type:
```
sudo apt-get update
```
```
sudo apt-get -y update
```
We'll also need pip for some other packages:
```
sudo apt-get install -y python3-pip
```

To install Python Libraries:
```
pip3 install numpy
```
```
pip3 install scikit-image
```


Additionally, a number of other ROS packages where used. To install these use:

For Turtlebot: (http://wiki.ros.org/Robots/TurtleBot)
```
sudo apt-get install ros-kinetic-turtlebot
```
SMACH: (http://wiki.ros.org/smach)
```
sudo apt-get install ros-kinetic-smach
```
Tele-op with a controller: (http://wiki.ros.org/turtlebot_teleop)
```
sudo apt-get install ros-kinetic-turtlebot-teleop 
```
AR tag tracking: (http://wiki.ros.org/ar_track_alvar)
```
sudo apt-get install ros-kinetic-ar-track-alvar
```
Mapping tool: (http://wiki.ros.org/slam_gmapping)
```
sudo apt-get install ros-kinetic-gmapping
```
AMCL: (http://wiki.ros.org/amcl)
```
sudo apt-get install ros-kinetic-amcl
```
usb_cam: (http://wiki.ros.org/usb_cam)
```
sudo apt-get install ros-kinetic-usb-cam
```
You'll also need OpenCV for computer vision libraries. Follow the instructions at the following link:
https://www.learnopencv.com/install-opencv3-on-ubuntu/

Lastly, you'll need to clone and this directory into a catkin workspace.
```
git clone https://github.com/cmput412/final_competition.git
```

It's very useful to get familiar with smach, as this system uses it extensively. A tutorial can be found at: http://wiki.ros.org/smach/Tutorials

## Robot Assembly
Follow the steps at https://imgur.com/a/PCgm7YN to configure your system
