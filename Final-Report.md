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
| 24 V 200W Power Supply | MWA220024A-12A (8 pin DIN output) | [Digitkey](https://www.digikey.com/en/products/detail/inventus-power/MWA220024A-12A/2765235) | $103.20 | 1 | $103.20 |
| Output adapter | Switchcraft 62GB8FX (8 pin plug -> solder ends) | [Digitkey](https://www.digikey.com/en/products/detail/switchcraft-inc/62GB8FX/1289315?s=N4IgTCBcDaIMoHcCWAXAxgCzQJwIYDMUACANjAHEAhADgDEANEAXQF8g) | $14.94 | 1 | $4.94 |
| Standard input cable | Like a desktop | [Digitkey](https://www.digikey.com/en/products/detail/inventus-power/67400-185-EB/7606680?s=N4IgTCBcDaIAQDYDsAWADGgtARgBwFZMBRAIRAF0BfIA) | $4.03 | 1 | $4.03 |
| Solder | 1 oz lead free, flux core solder wire | [Digitkey](https://www.digikey.com/en/products/detail/chip-quik-inc/RASWLF-031-1OZ/9681997) | $7.06 | 1 | $7.06 |
| Heat shrink 3/4" | Around the output adapter for safety | [Digitkey](https://www.digikey.com/en/products/detail/qualtek/Q2-F-RK2-3-4-01-6IN-12/1692277) | $3.75 | 1 | $3.75 |
| Heat shrink 1/8" | For around each lead | [Digitkey](https://www.digikey.com/en/products/detail/qualtek/Q2-Z-RK1-1-8-01-6IN-28/1210237) | $1.26 | 1 | $1.26 |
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