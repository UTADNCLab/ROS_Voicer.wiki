# The Arbotix-M Robocontroller

<div align="center">
    <img src="https://github.com/UTADNCLab/ROS_Voicer/assets/118139822/d53c57b9-9fc3-4643-ac23-96406ffa6ba3">
</div>

Turtlebot 2i's ship with the ArbotiX-M Robocontroller board created by Vanadium Labs. This is the board primarily responsible for the control and management of the turtlebot's robotic arm. They are compatible with a wide array of servos, like the Dynamixel AX-12 servos that make up the Pincher. Programming them is fairly simple, as they are Arduino adjacent, so we can flash its firmware onto it with the Arduino IDE.

## Arbotix-M Hardware Setup

All of the documentation pages from Trossen Robotics regarding the ArbotiX-M seem to be down for good, and manufacturing of the ArbotiX-M is also discontinued. As a result, there are several things I learned about the ArbotiX-M, either by scouring the internet for secondhand tutorials or trial and error:

### 1. The Power Supply 

 The Dynamixel servos require a 12V DC power supply. The Turtlebot 2i's Kobuki mobile base has a built-in 12V, 5A DC port that can power the board from it's battery. It has a 2 pin Molex P/N female port.  A standalone DC power supply with similar specs can do the job as well.

<div align="center">
    <img src="https://github.com/UTADNCLab/ROS_Voicer/assets/118139822/27fa68df-0f1e-4fd0-85be-df847a1a03d7">
</div>


 


