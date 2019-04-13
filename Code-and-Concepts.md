# Code and Concepts

## Overview
Click here to see the robot in action: """ToDo"""

Our system is summarized by the following state diagram:
(![State Machine](https://github.com/cmput412/final_competition/blob/master/StateMachine.png))

Most of the states are fairly self explanatory (sleepstate, turn90, turn180 etc.) but a few warrant some explanation. The specific transitions between states are determined by a counter which is incremented each time a red line is encountered. Additionally, the long sequence of states (inital -> zero -> one ...) correspond to the traversal of the "parking lot" area. These correspond to he waypoint state, which will be explained later.