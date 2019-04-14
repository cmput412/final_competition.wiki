# Code and Concepts

## Overview
Click here to see the robot in action: https://www.youtube.com/watch?v=5XsuE7OAziA&app=desktop

Our system is summarized by the following state diagram:
![State Machine](https://github.com/cmput412/final_competition/blob/master/StateMachine.png)

Most of the states are fairly self explanatory (sleepstate, turn90, turn180 etc.) but a few warrant some explanation. The specific transitions between states are determined by a counter which is incremented each time a red line is encountered. Additionally, the long sequence of states (exit1 -> exit2 -> exit3 ...) correspond to the traversal of the "parking lot" area. These correspond to the waypoint state, which will be explained later.

## Line Follow
The most important part of the line follow state is the image callback, which computes a centroid of the white part of the image. The robot then follows this centroid with the help of a PID controller

Pseudo-code:
```
Function ImageCallBack():
    image = getHSVImage()
    redImage = image.maskOutRed()
    whiteImage = image.maskOutWhite()

    whiteMoments = computeMoments(whiteImage)
    redMoments = computeMoments(redImage)

    #If red moment[m00] (the centroid is too close)
    if redMoments[m00] is too close():
        LinearX.publishSpeed(0.3)
        self.Stop = True # now we would move to the stop state


    else if whiteMoments[m00] > 0 and self.Stop = False:
        PIDController (whiteMoment) # follow the line
```

PID Pseudocode:
```
previous_error = 0
integral = 0
loop:
  error = setpoint - measured_value
  integral = integral + error * dt
  derivative = (error - previous_error) / dt
  output = Kp * error + Ki * integral + Kd * derivative
  previous_error = error
  wait(dt)
  goto loop
```

## Scan Object
This states counts the number of objects present. The Most important part of this state is again the image call back, where the number of red and green objects is determined by first masking the relevant HSV values, then using `cv2.findContours()` to return the contours of each shape. Then we use  `measure.regionprops()` to find number of blobs

## Read Shape
This state determines what shape the robot robot is looking at. The general algorithm is to mask out the green values of the image, then use the following lines of code to find the contours:
```python
ret, thresh = cv2.threshold(mask, 127, 255, 0)
m2, cnts, hierarchy = cv2.findContours(thresh,cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
```
We then use our shape detector class to can the contours and return the shape (if any) it sees.

## Shape Detector
It's worth mentioning the helper class shape detector, we when given a contour, determines what shape it is through the openCV functions
```python
peri = cv2.arcLength(c, True)
approx = cv2.approxPolyDP(c, .04 * peri, True)
``` 

## Enter/Exit Waypoints
Encapsulates the following states 'exit1', 'exit2', 'exit3', 'enter1', 'enter2', and 'enter3'. These states are waypoint states used to enter and exit the off-ramp area. Given a location on the map each state sends a goal and waits for the turtlebot to safely complete its task.

At the beginning of 'exit1' state, localization is performed by publishing a position and orientation to the /initialpose topic and performing a quick rotation to increase accuracy in estimated pose.

```python
   self.initpos = rospy.Publisher('/initialpose', PoseWithCovarianceStamped, queue_size=10)
   start = PoseWithCovarianceStamped()
        start.header.frame_id = 'map'
        start.pose.pose.position.x = 0.153
        ...                                      # placeholder for purpose of report
        start.pose.pose.orientation.x = 0
        ...
        self.initpos.publish(start)
``` 

## Shape Waypoints
Encapsulates the following states 'six', 'seven', and 'eight'. For each Shape Waypoint state a goal location is published, and once the robot has reached that location, Shape Detection is performed to find the green shape that was saved from Location 2. This shape detection is performed exactly the same way as the Read Shape state.

## Check AR Waypoints
Encapsulates the following states 'checkAR1', 'checkAR2', 'checkAR3', 'checkAR4', and 'checkAR5'. For each check AR Waypoint state a goal location is predetermined and the robot goes to that location by using the ROS navigation stack, once completed AR Detection is performed using /ar_pose_marker topic. 

The AR marker id's are listed in global variables, BoxAR is a list of the possible box marker id's, whereas OtherAR is a list of the possible goal marker id's. Depending on if a AR tag is present and the AR tags marker id see if parking stall contains either the box or the goal location.

## Side Box
The Side Box state takes into account the location of the box and the location of the goal and determines which side of box to align itself on. If `BoxSpot < BoxGoal` go to left side of box, if `BoxSpot>BoxGoal` go to right side of box. Once determined a goal location is published, and the robot navigates to that location by making use of the ROS navigation stack.

## Push Box
The Push Box state pushes for a set time dependent on how far the box is from the goal, approximately four seconds for each box away. Once in the parking stall the turtlebot signals completion with sound and led, then transitions to exit Location 4. 

