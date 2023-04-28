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

### Edit Gazebo's .world Files
You will need to edit any .world files in which you intend to use both Simulink and Gazebo. Place this line in the .world XML body.

**<plugin name="GazeboPlugin" filename="lib/libGazeboCoSimPlugin.so"><portNumber>14581</portNumber></plugin>**

The filename will need to point to your libGazeboCoSimPlugin.so file, which most likely can be found in /GazeboPlugin/export/lib/libGazeboCoSimPlugin.so

### Simulink Graphics Issues
If you find you cannot view plots/scopes within Simulink or notice a low-level graphics error within the Matlab Command Window, you may need to update your Ubuntu display drivers. Since this varies based on hardware, here are some resources I found useful:

* www.mathworks.com/help/matlab/creating_plots/resolving-low-level-graphics-issues.html
* https://linuxconfig.org/how-to-install-the-nvidia-drivers-on-ubuntu-20-04-focal-fossa-linux
* https://askubuntu.com/questions/1286738/no-wi-fi-settings-or-connection-after-switching-to-nvidia-graphics-driver
* https://askubuntu.com/questions/82140/how-can-i-boot-with-an-older-kernal-version
* https://askubuntu.com/questions/104695/how-do-i-change-mirrors-in-ubuntu-server-from-regional-to-main

### Resources
Launching Matlab on Ubuntu
* https://www.mathworks.com/matlabcentral/answers/93739-how-do-i-launch-matlab-on-linux
Gazebo-Simulink Co-Simulation
* https://www.mathworks.com/help/robotics/ug/perform-co-simulation-between-simulink-and-gazebo.html#PerformCoSimulationBetweenSimulinkAndGazeboExample-2
GazeboPlugin
* https://www.mathworks.com/help/robotics/ref/packagegazeboplugin.html#d124e53486
Scopes are Blank
* https://www.mathworks.com/matlabcentral/answers/281607-my-simulink-scopes-are-blank-not-even-axes-are-showing


