The Kinova Jaco is relatively simple to set up. However there are some pieces of code that may be deprecated in the most current versions of software.

## Powering the Jaco
![jacopic](https://github.com/UTADNCLab/ROS_Voicer/assets/118139822/16ddced4-4e1f-48a4-a809-fb67255a50b9)




Jaco has a four-pin cylindrical power connector on the rear control panel, under the power switch. It should plug directly into the Clearpath Jackal UGV or other power source.  The UGV's battery is accessible by opening its black metal hatch at the top. It can be removed for external charging. The UGV also has charging ports that can be used to charge it without having to remove the battery pack.

## Using the kinova_ros Package

Kinova Robotics' kinova_ros package has its own tutorial on how to install it. Here is a link:
[kinova_ros](https://github.com/Kinovarobotics/kinova-ros)

Once it is installed and the workspace is built, continue with the tutorial here.

Data can be exchanged with the Jaco's microcontroller through several methods. I chose to use the USB B port it has on its control panel. I connected my PC and Jaco with a USB A Male to USB B Male connector.

Before we can continue, we must edit the launch file we will use. ROS robot descriptions and other supporting files are often written in the xacro language. Launch files can parse .xacro files by calling the "xacro" function. However, kinova launch files are written with outdated syntax that call the function "xacro.py". This is deprecated language in noetic, so it will throw an error whenever you try to use launch files with this line in them. So, before using any launch files, such as kinova_robot.launch, replace any instance of "xacro.py" with just "xacro" and it should work fine.

Once that is done, we can move on.
Before anything else, the catkin workspace kinova_ros was installed in must be sourced:

    source ~/jaco_ws/devel/setup.bash

launch the arm bringup launch and the MoveIt! launch file:

    roslaunch kinova_bringup kinova_robot.launch
    roslaunch j2n6s300_moveit_config j2n6s300_demo.launch

From here, you can launch the voice command script if you like, but if you would like to test Jaco control with MoveIt!, read on.

## Testing Jaco Control with MoveIt!

The 2nd launch file should have launched the MoveIt! RViz instance. In the Joint States tab or just by dragging the end effector around in the 3D visualization, try making new goal poses for Jaco. Once you have a pose you like, select the "Planning" tab, then click "Plan and Execute." Jaco should then move according to the new pose in the movement plan visualized in the 3D model.

## Making Macros in MoveIt! Setup Assistant
Besides these methods, you can create pre-planned poses and save them as macros in the MoveIt! Setup Assistant module. To bring it up, type the command:

    roslaunch moveit_setup_assistant setup_assistant.launch

In the splash page that appears, select "Edit Existing MoveIt Configuration Package"
It will then ask for the path to the MoveIt Package. For the Jaco, the config package is found in the following path. Note my workspace is called "jaco_ws."

    ~/jaco_ws/src/kinova_ros/kinova_moveit/robot_configs/j2n6s300_moveit_config

![moveitsetupassistant](https://github.com/UTADNCLab/ROS_Voicer/assets/118139822/4af2e491-2aa4-4aec-8a32-86d5ceb3c5dc)

Then Select "Load Files" and select "Robot Poses" in the left navigation pane. Here you can select "Add Pose" to create your own custom pre defined poses to be used by MoveIt!. I created some for the program to save me some coding trouble, but you can add your own and set them accordingly. I have included my config folder in the repo's files if you wish to use my setup.

Once done, go down to "Configuration Files" in the Navigation Pane. In the list labelled "Check files you want to be generated" check the files labelled in red so the setup assistant regenerates them with your new poses. then select Generate Package and wait for it to finish. Once it is done, exit setup assistant. When you use the launch files once again, MoveIt! should have the macros as poses you can set as initial or goal states in the planner.




    
