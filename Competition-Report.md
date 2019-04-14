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

# Execution
## Mapping
Before using our system, you need to map out the area. To do this, launch your robot system with the following nodes:
```
roscore
roslaunch turtlebot_bringup minimal.launch
roslaunch turtlebot_teleop logitech.launch # To control your robot with a wireless Logitech controller
                                           
rosbag record -O data.bag /scan /tf
```
Now drive the robot about the course to record the details in the rosbag. Driving as slow as possible will result in the highest quality map. Once you're done with mapping, press Ctrl-C in the terminal window to quit the mapping process.  

Now, run the following to start gmapping:

```
rosrun gmapping slam_gmapping
```

And lastly, set map generation parameters (you may need to change these to get an optimal map)
```
rosparam set /slam_gmapping/angularUpdate 0.1
rosparam set /slam_gmapping/linearUpdate 0.1
rosparam set /slam_gmapping/map_update_interval 2.0
rosparam set /slam_gmapping/minimumScore 200
rosparam set /slam_gmapping/xmax 20.0
rosparam set /slam_gmapping/xmin -20.0
rosparam set /slam_gmapping/ymax 20.0
rosparam set /slam_gmapping/ymin -20.0

rosrun gmapping slam_gmapping
```
Now you should have two files: map.pgm and map.yaml. Rename these to my_map.pgm and my_map.yaml and copy them to /tmp to use them with our system. However, we have included these two files in the repo if you're running the robot on the default course.

NOTE: if you choose to remap, the way points at the start of the StateMachine.py file will need to changed. 

## Running the System
To run our system, launch the following nodes after connecting your computer to the mobile base, Xtion Pro and USB camera (from the root directory of this repo).
```
roscore
roslaunch turtlebot_bringup minimal.launch
roslaunch turtlebot_bringup 3dsensor.launch
cd launch
roslaunch amcl_demo.launch
roslaunch marker_track.launch
roslaunch usb.launch 
cd ../src/
chmod u+x StateMachine.py
./StateMachine.py
```
# Course

The robot will now run, provided it's on an appropriate course. The robot is current programmed to run the following:

<img src ="https://user-images.githubusercontent.com/35321012/54699883-7d3c6b80-4af7-11e9-9f91-276e61b1e12d.PNG"/>


### Location 1
For this competition, we bypassed location 1 to save time. 

### Location 2
Image of location 2:

<img src ="https://user-images.githubusercontent.com/35321012/53614670-efc0c800-3b97-11e9-9c14-46391cd100b8.PNG"
 width="300" /> 

The robot will once again count the number of objects it sees (in this case shapes) and give a corresponding number of beeps. However, it will also look for the green shape and remember which specific shape it is (circle, triangle, etc.) for later.

### Location 3 

For this competition, we bypassed location 3 to save time. 


### Location 4

Location 4 contains 8 different parking spots. The robot will search for, then park at a stall marked by the shape seen earlier. Then it will search for the box, and AR tag denoted goal for the box, then push the box to that spot.

Example of AR tags:

<img src ="https://user-images.githubusercontent.com/35321012/54700284-5468a600-4af8-11e9-82c2-c6a274554bf8.png" width="400" />

Example of shape to look for:

<img src ="https://user-images.githubusercontent.com/35321012/53614815-6b227980-3b98-11e9-8a09-4f95448e18bb.PNG" width="300" />

  
