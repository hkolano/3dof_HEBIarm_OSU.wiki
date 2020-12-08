# Description

The “real robot” we’ll be using for this project is a 3 DOF arm (that should be a 4 DOF arm) made of HEBI actuators. Each actuator is equipped with an optical encoder as well as torque and force sensors. The HEBI actuators are known for their ability to be backdriven easily for safe interaction with humans. Prof. Davidson purchased this set, un-assembled, in hopes to use it for Intro to Robotics II. We will be putting the arm together and getting it up and running. 

**Sense:** The sensors will be each actuator’s internal encoder sensor and torque sensors. With the given HEBI-MATLAB API there are functions that access all of the possible feedback from the actuators. This can then be parsed to look specifically at the encoder and torque feedback.

**Act:** The robot will be commanded to move from one cartesian position to another. The robot will be responsible for moving until eventually reaching the given point by coordinating the movements of its three actuators and interpreting the feedback from the optical encoders. As far as low-level control, the provided program should handle the trajectory generation as long as we correctly set up the kinematics. 

**Think:** For the first segment of the project, the robot will not have a “world” state, only an internal state. It must use the joint encoders along with a forward kinematics model to determine the end effector position in the world’s coordinate space. For this first segment, the only planning involved will be the inverse kinematics/jacobians for planning a path from Point A to Point B in the world’s coordinate space. 

The majority of the bonus work will be in the “think” section. Once the robot has sensed an obstacle, it needs to (1) figure out where the obstacle was in the world, (2) save that location in some sort of data structure, (3) decide what direction to try next based on the map and the goal position. 

# Hardware and Software:
## HEBI components:
|Description | Item code | Quantity |
| --- | --- | --- |
| X5-4 Smart Robotic Joint | X5-4 Actuator | 2 | 
| X5-9 Smart Robotic Joint | X5-9 Actuator | 1 |
| 1.25” OD Aluminum Tube w/markers 300mm length | PM-2200-02 | 2 |
| X5/8 T-Slot Mount Plate 25mm / 1” | A-2043-01 | 1 |
| X-Series 1.25” Tube Adapter w/indexing pins (Output) | A-2038-02 | 2 |
| X-Series 1.25” Tube Adapter w/indexing pins (Input) | A-2039-02 | 2 |
| X-Series 90-Degree Bracket - Heavy Duty (RIGHT) | A-2040-01R | 1 |