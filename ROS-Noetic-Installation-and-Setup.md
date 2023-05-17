<p align="center">
![ros-noetic-ninjemys](https://github.com/UTADNCLab/ROS_Voicer/assets/118139822/b62ddc68-1ade-4e84-bf1a-bf6bc032c09e)
<p>
# ROS Noetic Installation

ROS has made great and thorough installation tutorials for their distributions in their wiki. I used them to install ROS; they are the best resource for installation. I opted for the full desktop installation of ROS Noetic since it includes some useful packages that we'd otherwise have to search for and install later.
  
[ROS Noetic Installation (Ubuntu 20.04)](https://wiki.ros.org/noetic/Installation/Ubuntu)

It may also help to familiarize yourself with ROS if this is your first time using it. I will assume you have gone through at least up to page 14 in the tutorials page.
  
[ROS Tutorials Page](https://wiki.ros.org/ROS/Tutorials)

# Creating a Catkin Workspace

Catkin is the primary build system for ROS. To use open source packages, you would need to download the packages to your "catkin workspace," where you can then build the packages so they are usable within ROS and on your OS.

### Installing Catkin

Catkin should be installed by default with ROS Noetic. However, the command line tools to use catkin may not be installed with it. Using pip,the Python package manager, you can install the catkin_tools module:

    sudo pip3 install -U catkin_tools

### Creating a Catkin Workspace
Catkin looks for packages to build in a specific environment called a workspace. All the packages will be downloaded here to then be installed.

First you must source ROS to be able to use catkin:

    source /opt/ros/noetic/setup.bash

You can create  the workspace with the following commands (you can replace catkin_ws with whatever name you wish for your workspace):

    mkdir -p ~/catkin_ws/src 

This will create the workspace and its source folder in your home folder. You can also use Nautilus, Ubuntu's file explorer, to create it.  
Now it needs to be made into a workspace by running catkin_make 
   
    cd ~/catkin_ws/
    catkin_make

### More Info on Catkin:
1. [Conceptual Overview]()
2.
3.
4.




