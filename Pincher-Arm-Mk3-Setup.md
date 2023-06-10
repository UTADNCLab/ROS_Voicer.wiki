Assuming the Arbotix-M board is now set up, let's move on to setting up the pincher arm itself. 

# About the Arm

The arm's official name is the **Pincher MK3 5 DOF Robotic Arm.** It consists of 5 Dynamixel AX-12+ servo motors and comes with a base that is attachable to the front of the turtlebot. The servos come with serial cables that are connected to one of two serial ports on the servo. They are designed to "daisy-chain" with other servos. Therefore, only the base servo needs to be connected to the microcontroller for all of them to receive commands.

# Setting the Arm Up for Use

## Setting the IDs

The Dynamixel servos each have an assigned ID that allows the board to differentiate between them and send commands to the proper servos. This needs to be set up before use; if not set up conflicts can arise that will prevent data flow.

First, make sure the USB-to-TTL Connector is plugged in to both the computer and ArbotiX-M board respectively.

Next, open a new shell and begin the arbotix_terminal program:

    arbotix_terminal

The terminal should intitialize. Type `ls` to see the ID of the currently connected servos. By default they are all assigned an ID of 1. To fix this, connect only one servo to the board and assign its ID by typing this command:

    mv [current-ID] [new-ID]

So for example if you want to change an ID from 1 to 2:

    mv 1 2
