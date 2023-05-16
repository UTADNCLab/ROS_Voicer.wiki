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

### More Info on Catkin:
1. [Conceptual Overview]()
2.
3.
4.




