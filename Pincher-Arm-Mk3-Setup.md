Assuming the Arbotix-M board is now set up, let's move on to setting up the pincher arm itself. 

# About the Arm

The arm's official name is the **Pincher MK3 5 DOF Robotic Arm.** It consists of 5 Dynamixel AX-12+ servo motors and comes with a base that is attachable to the front of the turtlebot. The servos come with serial cables that are connected to one of two serial ports on the servo. They are designed to "daisy-chain" with other servos. Therefore, only the base servo needs to be connected to the microcontroller for all of them to receive commands.

# Setting the Arm Up for Use

## Setting the IDs

The Dynamixel servos each have an assigned ID that allows th