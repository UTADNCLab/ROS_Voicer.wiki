# The Arbotix-M Robocontroller

Turtlebot 2i's ship with the ArbotiX-M Robocontroller board created by Vanadium Labs. This is the board primarily responsible for the control and management of the turtlebot's robotic arm. They are compatible with a wide array of servos, like the Dynamixel AX-12 servos that make up the Pincher. Programming them is fairly simple, as they are Arduino adjacent, so we can flash its firmware onto it with the Arduino IDE.

## Arbotix-M Hardware Setup

All of the documentation pages from Trossen Robotics regarding the ArbotiX-M seem to be down for good, and manufacturing of the ArbotiX-M is also discontinued. As a result, there are several things I learned about the ArbotiX-M, either by scouring the internet for secondhand tutorials or trial and error:

### I. The Power Supply 

 The Dynamixel servos require a 12V DC power supply. The Turtlebot 2i's Kobuki mobile base has a built-in 12V, 5A DC port that can power the board from it's battery. It has a 2 pin Molex P/N female port.  A standalone DC power supply with similar specs can do the job as well.

<div align="center">
    <img src="https://github.com/UTADNCLab/ROS_Voicer/assets/118139822/27fa68df-0f1e-4fd0-85be-df847a1a03d7">
</div>

The board can be powered either from the power supply or the USB connection; it has some header pins that dictate where the board is receiving power from. To make sure the servos are getting enough power, change the jumpers from "USB" to "VIN". 


<div align="center">
    <img src="https://github.com/UTADNCLab/ROS_Voicer/assets/118139822/41d43cbe-8e3c-4325-b0e5-9c0db60638b2">
</div>

<figcaption align = "center"><b>(Pink) the VIN/USB Header Pins. Make sure the jumper is placed over the VIN pin.(Red) The Servo inputs. The 12 V barrel connector is visible; the white ports are the Dynamixel connectors.</b></figcaption>

### II. Preparing Arduino IDE for the ArbotiX-M

The board is compatible with the Arduino IDE so we shall use that to flash the firmware on it. Download and install Arduino IDE before moving on.

[Arduino IDE Download Page](https://www.arduino.cc/en/software)

The website Nootrix and it's creator, Noury Bouraqadi, a university professor at IMT Nord Europe, have archived a library with several sketches, the arduino programs that are flashed onto its boards with Arduino IDE ending in ".ino". They will allow us to troubleshoot Arduino IDE issues, as well as prepare it to interact with ROS.

You can clone the repository [ArbotiX-M](https://github.com/bouraqadi/ArbotiX-M) by Prof. Bouraqadi to obtain all the sketches and the hardware description of the board. 

Navigate to your desired folder and use the command:

    git clone https://github.com/bouraqadi/ArbotiX-M

This will clone the repository to the folder. Then, copy and paste the contents of the repo to your Arduino IDE's **Sketches** folder.

**Tip: You can edit the location of your sketches folder under File &rarr; Preferences under the settings tab.
Here you can choose the sketchbook path in the box labelled "Sketchbook Location:"**

After this, the repo should be recognized in the sketches folder. This will contain the sketches we need as well as the hardware description for the board.

For communications, the ArbotiX-M ships with a USB-to-FTDI connector that slips onto the rail labeled FTDI on the board. Connect the FTDI side on the board, and to your computer. 

### III. Flashing Firmware

Arduino programs are known as **sketches** in Arduino IDE. These sketches have the extension .ino and are the programs that are flashed onto Arduino boards. However, not every board is compatible by default. The ArbotiX-M is compatible with Arduino IDE, but is not a true Arduino board, so we must add the hardware description. 

Go to **Tools &rarr; Board &rarr; Arbotix-Std** to select the ArbotiX-M hardware description.
Next, go to **Tools &rarr; Port** and select the USB port for the arm's connection.

By default in Ubuntu it is **/dev/ttyUSB0**. It can vary in Windows but it will always be in the format **COM#**. Open your device manager to make sure.

Once both are set up, go to **File &rarr; Sketchbook &rarr; Sketches &rarr; ROS **. It should bring up the sketch and its necessary header files.
  
To flash, Select the "Verify" button (:heavy_check_mark:) and then the Upload button (&rarr;).
Flash that sketch on the board and your ArbotiX-M should be ready to go!












 


