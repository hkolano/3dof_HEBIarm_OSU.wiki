# Description

The “real robot” we’ll be using for this project is a 3 DOF arm (that should be a 4 DOF arm) made of HEBI actuators. Each actuator is equipped with an optical encoder as well as torque and force sensors. The HEBI actuators are known for their ability to be backdriven easily for safe interaction with humans. Prof. Davidson purchased this set, un-assembled, in hopes to use it for Intro to Robotics II. We will be putting the arm together and getting it up and running. 

**Sense:** The sensors will be each actuator’s internal encoder sensor and torque sensors. With the given HEBI-MATLAB API there are functions that access all of the possible feedback from the actuators. This can then be parsed to look specifically at the encoder and torque feedback.

**Act:** The robot will be commanded to move from one cartesian position to another. The robot will be responsible for moving until eventually reaching the given point by coordinating the movements of its three actuators and interpreting the feedback from the optical encoders. As far as low-level control, the provided program should handle the trajectory generation as long as we correctly set up the kinematics. 

**Think:** For the first segment of the project, the robot will not have a “world” state, only an internal state. It must use the joint encoders along with a forward kinematics model to determine the end effector position in the world’s coordinate space. For this first segment, the only planning involved will be the inverse kinematics/jacobians for planning a path from Point A to Point B in the world’s coordinate space. 

The majority of the bonus work will be in the “think” section. Once the robot has sensed an obstacle, it needs to (1) figure out where the obstacle was in the world, (2) save that location in some sort of data structure, (3) decide what direction to try next based on the map and the goal position. 

# Hardware and Software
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

## Power components:
|Description | Part number | Vendor | Unit price | Quantity | Total Price |
| --- | --- | --- | --- | --- | --- |
| 24 V 200W Power Supply | MWA220024A-12A (8 pin DIN output) | [Digikey](https://www.digikey.com/en/products/detail/inventus-power/MWA220024A-12A/2765235) | $103.20 | 1 | $103.20 |
| Output adapter | Switchcraft 62GB8FX (8 pin plug -> solder ends) | [Digikey](https://www.digikey.com/en/products/detail/switchcraft-inc/62GB8FX/1289315?s=N4IgTCBcDaIMoHcCWAXAxgCzQJwIYDMUACANjAHEAhADgDEANEAXQF8g) | $14.94 | 1 | $4.94 |
| Standard input cable | Like a desktop | [Digikey](https://www.digikey.com/en/products/detail/inventus-power/67400-185-EB/7606680?s=N4IgTCBcDaIAQDYDsAWADGgtARgBwFZMBRAIRAF0BfIA) | $4.03 | 1 | $4.03 |
| Solder | 1 oz lead free, flux core solder wire | [Digikey](https://www.digikey.com/en/products/detail/chip-quik-inc/RASWLF-031-1OZ/9681997) | $7.06 | 1 | $7.06 |
| Heat shrink 3/4" | Around the output adapter for safety | [Digikey](https://www.digikey.com/en/products/detail/qualtek/Q2-F-RK2-3-4-01-6IN-12/1692277) | $3.75 | 1 | $3.75 |
| Heat shrink 1/8" | For around each lead | [Digikey](https://www.digikey.com/en/products/detail/qualtek/Q2-Z-RK1-1-8-01-6IN-28/1210237) | $1.26 | 1 | $1.26 |
| --- | --- | --- | --- | Total | $124.24 |

## Software
* [Scope](https://docs.hebi.us/tools.html#scope-gui): This is HEBI’s GUI that allows basic tasks to be performed. These include: sending position, velocity, and effort commands, receiving feedback from the modules in a real-time graphical format, and naming modules. This GUI is useful for checking connectivity of the modules and each module to be able to name them; however, we found that using the MATLAB API allowed for much more customization and complex motions of the arm. Because of this the Scope GUI was used purely to set up the arm initially and check the module’s connection. 

* [MATLAB API](https://docs.hebi.us/tools.html#matlab-api): The MATLAB API is a collection of scripts that provide  “user-friendly” base functions to control the HEBI actuators. These base functions lay out the command structure for setting position, velocity, and effort as well as help complete the following:
     * Lookup the connected modules
     * Access feedback
     * Perform forward and inverse kinematics, and compute jacobians
     * Develop a trajectory and implement it
     * Set safety parameters on the motions to restrict module motions to a desired range

# Methods and Results
**Task 1: Build the HEBI 3-DOF Arm**  
After acquiring the materials from Prof. Davidson, the arm was assembled in a 3DOF arm system. We essentially had HEBI’s standard 4DOF arm kit, so we assembled it according to HEBI’s instruction manual: https://docs.hebi.us/resources/kits/assyInstructions/A-2085-04_Manual.pdf. The picture below is the assembled arm, with ethernet cords connecting the modules. A provided power splitter sits in the first linkage. It has a direct connection to the power supply, and outputs power to all 3 modules. (If more modules were to be connected, a second power splitter would need to be used, in which case the third module would be powered from the second splitter.)

<img src="https://github.com/hkolano/3dof_HEBIarm_OSU/blob/main/Images/HEBIArmAssembled.jpg" width="720">

See the Hardware and Software section for the BOM. The purchases we made were from DigiKey.

Task 1 was originally worth 10 points; these points were split into 5 each for Task 1 and Task 1.5, as indicated by bold in the task table.

**Task 2: Mount Arm to 80/20**  
We acquired some 8020 from the scrap pile in Graf. The kit came with mounting materials for a double 8020 rail, so it was bolted to said rail and the rail was clamped to a table. Initially we had thought an H-bar would be sufficient, but given the high torques involved, clamping it to a table was a better option.

<img src="https://github.com/hkolano/3dof_HEBIarm_OSU/blob/main/Images/HEBIArmAssembledWith8020.jpeg" width="720">

**Task 3: Assemble the Power Supply and Adapter**  
Hannah wrote instructions and Natasha soldered. Natasha’s first attempt to solder the ground wire failed, and she didn’t have a solder sucker on hand, which made the removal very difficult. Lesson learned: also get a solder sucker when ordering soldering supplies.

The picture below demonstrates the finished cable assembly.

<img src="https://github.com/hkolano/3dof_HEBIarm_OSU/blob/main/Images/Solder_ShrinkWrap.jpeg" width="720">

Hannah’s (informal) instructions can be found in the [soldering instructions document](https://docs.google.com/document/d/1QfzcP89LADyoXh9gQq1vzrBpQjMFA3mCPqD5te5XS5w/edit?usp=sharing).

**Task 4: Hook Up and Power the HEBI Arm**  
The HEBI arm was successfully connected to power, and when it was plugged in, all the LED lights lit up on the modules. Thankfully, we had no issues in this step, as we chose the correct power components.

**Task 5: Connect the Arm to Scope**  
The native HEBI software used with the modules is called Scope. Aiden downloaded the program and attempted to connect to the modules. This was more difficult than we anticipated, due to the network requirements of the modules. As we explain in the Setup document, the arms need to be permanently wired to a router via an ethernet cable. We found that, during setup, the laptop running the software also had to be wired to the router. After the modules were successfully connected and rebooted, the computer could be wirelessly connected to the same router for operation. However, we found that the consistency of that connection affected the smoothness of the robot’s movements, so, in the future, it might be best to have a wired connection to the computer as well. 

The following screenshot demonstrates that all three of the modules successfully connected to the Scope software, based on the green dots beside the module names on the left side of the screen.

<img src="https://github.com/hkolano/3dof_HEBIarm_OSU/blob/main/Images/Scope.jpg" width="720">

**Task 6: Choose API**  
The team chose MATLAB as the programming language; this was upon recommendation from Prof. Davidson, as it is what he would prefer for class. Documentation for the MATLAB API can be found on the [HEBI Documentation](https://docs.hebi.us/tools.html#matlab-api) website. 

**Task 7: Move One Actuator with Scope**  
In Scope, on the Monitoring page, there are several sliders at the bottom. Depending on which are activated (checked), different control methods are used to rotate the modules. Moving one actuator at a time with Scope is demonstrated in the video.

**Task 8: Move One Actuator with MATLAB**  
Below are the main steps for controlling the arms with MATLAB. 
1. Load the HEBI software. They suggest explicitly loading it with a function: 
```
function [] = startup()
% sets up libraries and should be started once on startup.
currentDir = fileparts(mfilename('fullpath'));
addpath(fullfile(currentDir , 'hebi'));
hebi_load(); % explicitly pre-load library
end
```
2. Run HebiLookup. If all the modules aren’t listed, see the [Module Discovery section](https://docs.hebi.us/tools.html#module-discovery) in the documentation.
3. Make a group of actuators.
```
family = '3dof';
names = {'Base', 'Shoulder', 'Elbow'};
group = HebiLookup.newGroupFromNames(family, names);
```
When that has been completed, the actuators can be commanded as so:
``` 
% Send a position command to a group with three actuators
cmd = CommandStruct();
tic;
while toc < 1:
      cmd.position = [0 0 0];
      group.send(cmd); 
      pause(0.01);
      toc;
end
```
The three attributes of the CommandStruct object are _position_, _velocity_, and _effort_. Any combination of these three attributes will move the arm. To complete the action, simply send a Command Struct to the actuator group. Position refers to the absolute angular position of the actuator in radians, and is in the same order as the group is defined. 

We found out that group.send(cmd) needs to be run continuously for the robot to hold its position. If the program is no longer sending, the modules power down.

**Task 9 & 10: Access Force and Position Feedback**

This function can be called to access the current sensor values:
```
fbk = group.getNextFeedback;
```
An individual type of feedback can be reached with its name:
```
fbk.position
```
The list of feedback types available for use  can be found in the Actuator Feedback documentation. In our code, we call getNextFeedback every time we send a command, in order to keep the sensor values up to date. 

The results of a call:

<img src="https://github.com/hkolano/3dof_HEBIarm_OSU/blob/main/Images/Feedback.png" width="720">

**Task 11: Set up Kinematic Model With Software API**

Typically, robots are defined with a URDF file, which stands for Universal Robot Description Format. However, the HEBI API uses a slightly different version, called an HRDF. HEBI basically preloaded the URDF values for the hardware that they produce, so the HRDF only needs to reference the part types and how they are mounted together. Thankfully, all we had to do was modify the existing 4-DOF HRDF with the actuators and link lengths we used. 

<img src="https://github.com/hkolano/3dof_HEBIarm_OSU/blob/main/Images/HEBIHRDF.jpg" width="540">

Then, all that needs to be done is run 
```
kin = HebiKinematics('3dofDescription.hrdf'); 
```
to access the kinematics. This structure can be used by the HEBI software to calculate forward and inverse kinematics, as well as jacobians and trajectory generation. 

**Task 12: Move from Point A to Point B**

Generating and executing trajectories along sets of points is fairly straightforward due to HEBI’s MATLAB API. Taking advantage of HEBI’s HRDF file to easily access the arm’s kinematics, we were able to use the builtin inverse kinematics  to generate the joint angles necessary to reach a specified point in space. Below is  a simple helper function that handles sets of cartesian waypoints and outputs all of the corresponding joint angles. 
```
function positions = getWaypoints(targets, fbk, kin)
[rows, cols] = size(targets);
positions = zeros(rows, cols);
positions(1,:) = kin.getInverseKinematics('XYZ', targets(1,:),...
		'InitialPositions', fbk.position);
for i = 2:rows
		disp(i)
		positions(i,:) = kin.getInverseKinematics( 'XYZ',...
targets(i,:),...'InitialPositions', positions(i-1,:));
end
disp(positions)
end
```

To move the end effector to sets of target positions we took advantage of HEBI’s builtin trajectory generator. Below is code that handles both the generation and execution of trajectories between sets of joint configurations.

```
function [] = moveArm(positions, group, cmd, trajGen)
     [rows, ~] = size(positions);
     timeToMove = 4;
     time = [0 timeToMove];
     trajGen.setSpeedFactor(1);
     for i = 2:rows
	start = positions(i-1, :);
	finish = positions(i, :);
	trajectory = trajGen.newJointMove(...
    	[start; finish],'Time',time);
	HebiUtils.plotTrajectory(trajectory);
	fbk = group.getNextFeedback();
	t0 = fbk.time;
	t = 0;
    
        while t < trajectory.getDuration()
    	     fbk = group.getNextFeedback();
             t = fbk.time - t0;
    	     [cmd.position, cmd.velocity, ~] = trajectory.getState(t);
    	     group.send(cmd);
        end
     end
end
```

#  Final Thoughts:

While this project may not have made great advancements in robotic technology and methods, it does serve as a learning tool for future graduate students to be able to experience programming and running a robotic arm. It provides a layout of useful features that HEBI has provided and dives into more detail than many of the HEBI documentation sites. We hope that this gives a good base foundation for the tasks that will be completed with HEBI in the Intro to Robotics II course.



| Task # | Points     | Task Description                                                                                                                                        |
|--------|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1      | 5          | Get the HEBI actuators built in a 3 DOF arm set up. This will be demonstrated with a picture.                                                           |
| 1.5    | 5          | Order power supply and adapter hardware                                                                                                                 |
| 2      | 5          | Mount to 80/20 railing/base frame. This will be demonstrated with a picture.                                                                            |
| 3      | 5          | Solder correct power supply to the actuator. This will be demonstrated with a picture.                                                                  |
| 4      | 10         | Hook up and power on the HEBI successfully. This will be demonstrated with a video.                                                                     |
| 5      | 5          | Get the arm connected to the native HEBI software. This will be demonstrated with a photo.                                                              |
| 6      | 10         | Determine which software is the most user friendly. MATLAB, ROS, or Python. This will be demonstrated with the documentation for the software selected. |
| 7      | 5          | Move one actuator with the native software, Scope. This will be demonstrated with a video.                                                              |
| 7.5    | 5          | Move one actuator with the selected software. This will be demonstrated with a video.                                                                   |
| 8      | 5          | Teleop control the whole arm (by giving joint angles). This will be demonstrated with a video.                                                          |
| 9      | 5          | Using software, be able to access the force feedback from the actuators. This will be demonstrated with a picture.                                      |
| 10     | 5          | Using software, be able to access the measured encoder position. This will be demonstrated with a picture.                                              |
| 11     | 10         | Set up a kinematic model with software API. This will be demonstrated with a picture.                                                                   |
| 12     | 20         | Get the actuator to move from point a to point b. This will be demonstrated with a video.                                                               |
|        | Total: 100 |                                                                                                                                                         |