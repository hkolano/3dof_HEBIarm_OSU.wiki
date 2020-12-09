## How to navigate this document
If you’re setting the robot up on a network for the first time, see _Section A: Connecting the Arm to a Network_. 

If the robot is already connected to a network, see _Section B: Scope_ for downloading and getting started with the native software. You should use Scope to make sure your computer is communicating properly with the arm. 

To get started writing MATLAB code to access real-time control, see _Section C: MATLAB_.

## A. Connecting the Arm to a Network
The actuators communicate over ethernet with DHCP. The HEBI arm needs to be wired to a router (or to a dedicated WiFi Bridge) that supports DHCP at all times. Depending on the security system on the router, you may need to contact IT to allow the devices on the network. The HEBI modules will broadcast on all available network interfaces. For detailed information, see the [HEBI documentation on Communication](https://docs.hebi.us/core_concepts.html#core-network).

### **Download SCOPE**
The [installation instructions](https://docs.hebi.us/tools.html#scope-gui) are on HEBI website. The website says it supports Mac, Linux, and Windows, but, from experience, we recommend against using Linux due to the lack of installation instructions. Our team used Windows. You’ll need Scope to determine whether the connection was successfully established. 

### **Connect to Router**
The easiest way to set up the system is to connect both the HEBI arm and the control computer to the same router with ethernet cables. The modules are already daisy chained together, so only the base module needs to be connected to the router. 

### **Verify Connection**
Power on the modules and look at the LED color. Blinking orange/green means that it is searching for an IP address. Once it turns into a green fade, the modules have obtained IP addresses. 

You can check whether communications have been set up correctly by running the Scope GUI. General instructions for navigating the GUI can also be found on the [HEBI Documentation](https://docs.hebi.us/tools.html#scope-gui) website. Within the Scope GUI you will be able to see all connected HEBI devices on the left panel. A green dot next to each actuator indicates that you have successfully detected the actuator. If the dots are grey that means that the actuators have been unreachable for at least five seconds. Try checking your network connection to make sure that you are connected to the same network as the HEBI actuators.  

We recommend moving each actuator to determine which is which, and renaming each to a user-friendly name, such as ‘Base’, ‘Shoulder’, and ‘Elbow’, if they are not already.

## B. Scope
Once the HEBI arm is connected to a network, you can start controlling it with HEBI’s suggested software, Scope. Make sure the arm is connected to a router with an ethernet cable, and make sure your computer is connected to the same network (wired or wireless). The [installation instructions](https://docs.hebi.us/tools.html#scope-gui) for Scope are on HEBI website. 

Within the Scope GUI you will be able to see all connected HEBI devices on the left panel. A green dot next to each actuator indicates that you have successfully detected the actuator. If the dots are grey that means that the actuators have been unreachable for at least five seconds. Try checking your network connection to make sure that you are connected to the same network as the HEBI actuators.

<img src="https://github.com/hkolano/3dof_HEBIarm_OSU/blob/main/Images/Scope.jpg" width="720">

The Scope software is useful for verifying the network connection, basic actuator control, and sensor feedback plotting. 

The “Monitoring” tab is where you’ll find sensor feedback as well as basic control over the actuator position, velocity, and torque. Scope will also plot the feedback from an actuator in real-time. 

## C. MATLAB
### **Setup**
HEBI’s instructions for using MATLAB to control the arms is on their [documentation website](https://docs.hebi.us/tools.html#matlab-api). Basically, they provide a set of files to download that, as long as they’re on the search path, can be used to control the arms. They allow for control of the HEBI modules in real time. 

You can either download the files directly from the website, or you can pull our code from GitHub. The main benefit of pulling our code is that we have set up an HRDF file. If you are familiar with URDF files, this is similar, except specialized for HEBI parts. It describes the kinematics of the robot arm, and can be used by the HEBI software to calculate forward and inverse kinematics, as well as path planning. 

### **Script Necessities**
Example code: [https://github.com/HebiRobotics/hebi-matlab-examples](https://github.com/HebiRobotics/hebi-matlab-examples)  
Additionally, you can reference our code on github: [https://github.com/hkolano/3dof_HEBIarm_OSU](https://github.com/hkolano/3dof_HEBIarm_OSU)

1. Load the HEBI software. They suggest explicitly loading it with a function:
```
function [] = startup()
% startup sets up libraries and should be started once on startup.
currentDir = fileparts(mfilename('fullpath'));
addpath(fullfile(currentDir , 'hebi'));
hebi_load(); % explicitely pre-load library
end
```
2. Run _HebiLookup_. If all the modules aren’t listed, see the [Module Discovery section](https://docs.hebi.us/tools.html#module-discovery) in the documentation.
3. Make a group of actuators. There are 3 options. You can do so with the names from Scope:
```
family = '3dof';
names = {'Base', 'Shoulder', 'Elbow'};
group = HebiLookup.newGroupFromNames(family, names);
```
Or you can construct it from serial numbers:
```
serials = {
    'X-00134'
    'X-00148' };
group = HebiLookup.newGroupFromSerialNumbers(serials);
```
If you're not connected to the arm, you can run:    
`
group = HebiUtils.newImitationGroup(numDevices)
`  
This will allow you to test whether the code compiles, without being physically connected.  

4. Load the kinematic model from our hrdf file.      
`
kin = HebiKinematics('3dofDescription.hrdf');
`  
Information on how to add to or change the HRDF can be found in the [HEBI Documentation](https://docs.hebi.us/tools.html#robot-description-format).

### **Script Extras**
_Accessing sensor feedback_  
This function can be called to access the current sensor values:  
`fbk = group.getNextFeedback;`  
An individual type of feedback can be reached with its name:  
`fbk.position`  
The list of feedback types available for use can be found in the [Actuator Feedback documentation](https://docs.hebi.us/hardware.html#actuator-feedback).

_Moving the actuators_  
From the [Hebi Website](https://docs.hebi.us/tools.html#joint-level-control) (under Commands):  
"Position, velocity, and effort (e.g. torque) can be commanded by using a CommandStruct. Each field expects a 1xN vector where N is the number of modules within a group. Leaving a field empty or setting a value within a vector to NaN corresponds to turning the corresponding control loop off.
    Commands are only valid for a limited CommandLifeTime, so even non-changing commands need to be re-sent before they expire. This safety measure may seem inconvenient at first, but it actually simplifies development due to the fact that motions automatically stop after halting a script (ctrl-c)."

The syntax for setting these values are as follows:  
```
    % Send a position command to a group with two actuators
cmd = CommandStruct();
tic;
while toc < 1:
      cmd.position = [0 0];
      group.send(cmd); 
      pause(0.01);
        toc;
end
```
_Inverse Kinematics_  
Below is a helper function we wrote that will take in a set of cartesian targets (waypoints) that you would like the end effector to be positioned, and returns the set of joint angles in radians that will place the end effector at those positions. The function uses HEBI’s built in kinematics model to perform inverse kinematics calculations.  The ‘targets’ argument should  be a M by 3 matrix (where M > 1) with the columns representing the desired x, y, and z coordinates respectively.  (fbk is the sensor feedback, as outlined above, and kin is the kinematic model, as loaded from the hrdf.)
```
function positions = getWaypoints(targets, fbk, kin)
[rows, cols] = size(targets)
positions = zeros(rows, cols)
positions(1,:) = kin.getInverseKinematics('XYZ', targets(1,:),...
        'InitialPositions', fbk.position)
for i = 2:rows
        disp(i)
        positions(i,:) = kin.getInverseKinematics( 'XYZ', 
...targets(i,:),'InitialPositions', positions(i-1,:));
End
disp(positions)
end
```

_Following trajectories_  
Below is another helper function that takes in a set of joint angles in radians, computes the trajectories to move the arm to each position, and then carries out that motion. The ‘positions’ argument is a M by 3 matrix containing  sets of joint angles to move the arm to. The ‘getWaypoints’ function above can be used to get the inputs for the ‘moveArm’ function to have the arm move to a set of  xyz positions.  The ‘trajGen’ argument should be specified outside the function and is trajGen = HebiTrajectoryGenerator(). See the code on the github for an example.

As of the writing of this document, after executing each of the trajectories, the modules power down. 
```
function [] = moveArm(positions, group, cmd, trajGen)
[rows, ~] = size(positions);
timeToMove = 5; %seconds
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

