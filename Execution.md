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
rosore
roslaunch turtlebot_bringup minimal.launch
roslaunch turtlebot_bringup 3dsensor.launch
cd launch
roslaunch amcl_demo2.launch
roslaunch marker_track.launch
roslaunch usb.launch 
cd ../src/
chmod u+x StateMachine.py
./StateMachine.py
```
# Course

The robot will now run, provided it's on an appropriate course. The robot is current programmed to run the following:

<img src ="https://user-images.githubusercontent.com/35321012/54699883-7d3c6b80-4af7-11e9-9f91-276e61b1e12d.PNG" />


### Location 1
Here the robot will do a blob analysis to deter the number of pillars it sees and then give a number of beeps to indicate how many pillars there are.

### Location 2
Image of location 2:

<img src ="https://user-images.githubusercontent.com/35321012/53614670-efc0c800-3b97-11e9-9c14-46391cd100b8.PNG"
 width="300" height="300" /> 

The robot will once again count the number of objects it sees (in this case shapes) and give a corresponding number of beeps. However, it will also look for the green shape and remember which specific shape it is (circle, triangle, etc.) for later.

### Location 3 

There are three different sub-locations at location 3. Each has a red shape printed on a card, for example:

![shape2](https://user-images.githubusercontent.com/35321012/53614815-6b227980-3b98-11e9-8a09-4f95448e18bb.PNG)

If the shape matches the previous green shape, a beep is sounded. If not, the robot will continue it's search

### Location 4

Location 4 contains 8 different parking spots. This robot system will park at three of them: one denoted by an AR tag, one denoted by the shape seen in location 2 and one predetermined prior to run. The robot does a linear search for these three spots, and when they are found, a light signal is given: green for AR tag, orange for shape and red for the unmarked (predetermined spot). Once all three have been found, the robot exits and continues the course.

Example of AR tags:
![artags](https://user-images.githubusercontent.com/35321012/54700284-5468a600-4af8-11e9-82c2-c6a274554bf8.png)

More detail on the inner workings of our system below.

  
