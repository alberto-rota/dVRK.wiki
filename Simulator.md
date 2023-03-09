<!--  Copyright (C) 2023 Alberto Rota  --><!--  
  Copyright (C) 2023 Alberto Rota  
<!-- --> 

<p align="center"> 
<a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/banner_light.png">
  <img alt="NEARLab" src="images/banner_dark.png"> 
</picture>
</a> </p>


# *daVinci* Virtual Simulator 
*This guide was made and is maintained by [Alberto Rota](https://nearlab.polimi.it/medical/alberto-rota/). Contributes, issues and corrections are welcome at [Alberto's email](mailto:alberto1.rota@polimi.it).*
***

## Table of Contents
- [Table of Contents](#table-of-contents)
- [Virtual Simulator Basics](#virtual-simulator-basics)
- [Requirements](#requirements)
- [Installation](#installation)
- [STEP 0 - Start the ROS network](#step-0---start-the-ros-network)



## Virtual Simulator Basics
[STEVE]() is the virtual surgical simulator of the *daVinci* robot at NEARLab. STEVE replicates the motion of the real robot inside a virtual environment, allowing for high customizability and safe testing.
You interact the simulator in the same way you interact with the *daVinci* from the Surgical Cart: you'll see the virtual environment from the HRSVs instead of the endoscope feed.

## Requirements
STEVE has been tested on a Windows 11 x64 PC with an 11th Gen Intel Core i7 2.80Hz processor, 16GB of RAM and no dedicated graphics card. Other researchers with different operating systems and specs have used STEVE on their machine with a few (solved) compatibility issues. It should run on any computer with a similar or better configuration.

**WE ARE CURRENTLY WORKING ON DEPLOYING *STEVE* ON A DEDICATED MACHINE AT NEARLAB-MRS**

Following is the list of requirements to run STEVE on your computer:

***
**Unity:** Version 20.3.21f1 

The simulator should run with no compatibility issues also on newer versions of Unity, but it has not been tested on those platforms. Therefore, using the version specified above is recommended, although it is not a strict requirement.

🌐 [Download link](https://unity3d.com/get-unity/download/archive)
***
**Ethernet Connection**

The simulator requires the connection to the dVRK ROS network. At NearLab, this connection is wired-only for security reasons: plug the ROS ethernet cable into your computer. If your computer does not have an ethernet port, you need to use a USB-to-ethernet adapter 

🌐 [Amazon link](hhttps://www.amazon.it/s?k=ethernet+usb+c&sprefix=ethern%2Caps%2C183&ref=nb_sb_ss_ts-doa-p_3_6)

***
If you plan on working only on Unity and not on the ROS side of the project, you can skip the rest of the "Requirements" section
***

**ROS:** Melodic or Noetic

The simulator has been tested with ROS *Melodic* and *Noetic*. If you need to write custom nodes, echo on topics or use the ROS command line, you need to install ROS on your computer.

🌐 [Download link](http://wiki.ros.org/noetic/Installation/Ubuntu)

**NOTE:** ROS works only on Linux
* If you have a Windows PC: [Install WSL](https://learn.microsoft.com/en-us/windows/wsl/install), a command-line only Linux environment which runs inside windows, 
* If you have a Mac: You’ll need to install a Virtual Machine, [this video](https://www.youtube.com/watch?v=Hzji7w882OY) may help you 
* If you have Linux PC: Make sure it’s 20.04 (Focal)
***
**Rosbridge Server**

Unity cannot read ROS messages by himself. In order to communicate with ROS, we need to use a *bridge* that translates ROS messages into a format that Unity can understand. The *Rosbridge package* makes this conversion possible

🌐 [Download link](http://wiki.ros.org/rosbridge_suite/Tutorials/RunningRosbridge)
***

## Installation
[Download the latest stable release](https://github.com/alberto-rota/STEVE/archive/refs/tags/v.1.1.zip) from the release page. Unzip the file and move the folder to your desired location.

Then, open Unity Hub and click on "Open" in the top right corner. Select the folder you just unzipped and click "Select Folder". The project should now appear in the "Projects" tab of Unity Hub. If it does not open automatically (check if you see a progress bar or an idling icon) double-click on it to open the project.
 
***
## STEP 0 - Start the ROS network
