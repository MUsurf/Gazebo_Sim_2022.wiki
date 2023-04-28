## Introduction
We will assume you are intending to use Simulink/ROS on Ubuntu 20.04, with your Gazebo and ROS environments already functioning properly.
### Installing Matlab/Simulink on Ubuntu 20.04
First you will need to source a matlab_RXXXXx_xxxxxx.zip file from the Mathworks website (SURF likely has licenses you can use).
Extract the .zip file contents (extracting into your Download folder where the .zip file is works fine)
In a terminal window, navigate to the new matlab_RXXXXx_xxxxxx directory. Then run the following command:

**sudo ./install**

When prompted with the package installation menu, choose:

* Matlab
* Simulink
* Aerospace Blockset (for Equations of Motions Blocks)
* Control System Toolbox
* Robotics System Toolbox
* ROS Toolbox
* Sensor Fusion and Tracking Toolbox
* All "Coder" Packages

If you forget a package at this step you can always go back and install it later. Finally you should be able to launch Matlab by typing "matlab" in the terminal. If not, you can edit your .bashrc file to accept this functioning alias.

**nano .bashrc**

To the bottom of the file add:

**alias matlab="/usr/local/MATLAB/R2023a/bin/matlab"**

### Installing "GazeboPlugin" to Unite Simulink and Gazebo
To allow Gazebo and Simulink to communicate and run a time-synchronous simulation, we will need to install a plugin Mathwork-written plugin called "GazeboPlugin". To access it, open MatLab and enter the command "packageGazeboPlugin" into the Command Window. This will save a "GazeboPlugin.zip" to your MatLab installation location. Unzip the .zip file, navigate to the new "GazeboPlugin" directory in your terminal, and run the following commands:

**rm -r build**

**mkdir build**

**cd build**

**cmake ..**

**make**





