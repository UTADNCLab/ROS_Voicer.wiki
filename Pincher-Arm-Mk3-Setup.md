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

The servos should have come with ID numbers printed on their labels. If not, start with the base joint as servo 1 and the end effector joint as servo 5.

## Using arbotix-terminal
Once that is done, you should be able to reconnect all the servos as before and control them individually with the terminal. You can test the servo movement with the following commands

commands have the following structure:

[command] [parameter] [servoID] [value]
Commands:
1. `set` to set a parameter of a servo to a value
2. `get` to obtain the current value of a parameter for a servo
Parameters:
1. `pos` - position. Servos will move to the angle specified by the value
2. `spd` - speed. Servos will move to a position at this speed value (1023 is top speed, 0 is min speed)

Servo IDs range from 1 to 5 for the PhantomX pincher. Servo values range from 0 to 1023 for both parameters.
So, for example you could write:
    set spd 1 256
    set pos 1 500
To set the speed of servo 1 to about 25% of the top speed, and then have it move to position 500.  
Now that we know the board and servos are working normally, we can use ROS to control the arm.

## Using rostopic to Control the Arm

We can control the arm by directly publishing joint states to the topics containing the individual joint states.
Start the robot's launch file:
    
    roslaunch pincher_arm arm.launch

Then run the command `rostopic list` to see all the topics currently running. Of note to us are the following topics:


    /arm_shoulder_pan_joint/command
    /arm_shoulder_lift_joint/command
    /arm_elbow_flex_joint/command
    /arm_wrist_flex_joint/command
    /gripper_joint/command

We will publish to them in the following way:

    rostopic pub [topic] Float64 [(servo 1 state),(servo 2 state),(servo 3 state),(servo 4 state),(servo 5 state)]

Joint states are in radians when publishing to these topics. Here are the joint limits:

#### Arm Limits (rad), (rad/s)

**NOTE: I always use 0.5 rad/s as the velocity since other speeds seem too fast. Use higher speeds at your own risk.**
##### 1 - Arm Shoulder Pan Joint
- Lower: -2.617
- Upper: 2.617
- Velocity: 1.571
##### 2 - Arm Shoulder Lift Joint
- Lower: -2.3
- Upper: 2.3
- Velocity: 1.571
##### 3 - Arm Elbow Flex Joint
- Lower: -2.42
- Upper: 2.38
- Velocity: 1.571
##### 4 - Arm Wrist Flex Joint
- Lower: -1.72
- Upper: 1.68
- Velocity: 1.571
##### 5 - Gripper Joint
- Lower: -3.14
- Upper: 3.15
- Velocity: 1













