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
  
