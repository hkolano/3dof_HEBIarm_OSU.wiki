## How to navigate this document
If you’re setting the robot up on a network for the first time, see _Section A: Connecting the Arm to a Network_. 

If the robot is already connected to a network, see _Section B: Scope_ for downloading and getting started with the native software. You should use Scope to make sure your computer is communicating properly with the arm. 

To get started writing MATLAB code to access real-time control, see _Section C: MATLAB_.

## A. Connecting the Arm to a Network
The actuators communicate over ethernet with DHCP. The HEBI arm needs to be wired to a router (or to a dedicated WiFi Bridge) that supports DHCP at all times. Depending on the security system on the router, you may need to contact IT to allow the devices on the network. The HEBI modules will broadcast on all available network interfaces. For detailed information, see the [HEBI documentation on Communication](https://docs.hebi.us/core_concepts.html#core-network).

**Download SCOPE**
The [installation instructions](https://docs.hebi.us/tools.html#scope-gui) are on HEBI website. The website says it supports Mac, Linux, and Windows, but, from experience, we recommend against using Linux due to the lack of installation instructions. Our team used Windows. You’ll need Scope to determine whether the connection was successfully established. 

**Connect to Router**
The easiest way to set up the system is to connect both the HEBI arm and the control computer to the same router with ethernet cables. The modules are already daisy chained together, so only the base module needs to be connected to the router. 

**Verify Connection**
Power on the modules and look at the LED color. Blinking orange/green means that it is searching for an IP address. Once it turns into a green fade, the modules have obtained IP addresses. 

You can check whether communications have been set up correctly by running the Scope GUI. General instructions for navigating the GUI can also be found on the [HEBI Documentation](https://docs.hebi.us/tools.html#scope-gui) website. Within the Scope GUI you will be able to see all connected HEBI devices on the left panel. A green dot next to each actuator indicates that you have successfully detected the actuator. If the dots are grey that means that the actuators have been unreachable for at least five seconds. Try checking your network connection to make sure that you are connected to the same network as the HEBI actuators.  

We recommend moving each actuator to determine which is which, and renaming each to a user-friendly name, such as ‘Base’, ‘Shoulder’, and ‘Elbow’, if they are not already.

## B. Scope
Once the HEBI arm is connected to a network, you can start controlling it with HEBI’s suggested software, Scope. Make sure the arm is connected to a router with an ethernet cable, and make sure your computer is connected to the same network (wired or wireless). The [installation instructions](https://docs.hebi.us/tools.html#scope-gui) for Scope are on HEBI website. 

Within the Scope GUI you will be able to see all connected HEBI devices on the left panel. A green dot next to each actuator indicates that you have successfully detected the actuator. If the dots are grey that means that the actuators have been unreachable for at least five seconds. Try checking your network connection to make sure that you are connected to the same network as the HEBI actuators.
