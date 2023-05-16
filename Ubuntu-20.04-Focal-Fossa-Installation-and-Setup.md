# Why Ubuntu?
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;![download](https://github.com/UTADNCLab/ROS_Voicer/assets/118139822/8f8f3fc2-6920-4fac-8483-80cd4c7c1744)

&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;![0921cb27d5604b464218a64ae88a3f43c7b7371a_2_690x345](https://github.com/UTADNCLab/ROS_Voicer/assets/118139822/778b83e8-6503-4f4f-bb73-d983f5f7f803)

The Robot Operating System (ROS) is a set of software libraries and tools that are used in robotics applications, and this project relies on it to function. ROS can be installed on either Linux distributions or Windows 10/11, however it is more compatible with Linux since it was originally developed to be used with it. For that reason, I chose Ubuntu as my OS of choice. ROS development has been overhauled in a new version known as ROS2. All the software needed for this project runs on ROS1, so I chose the latest, most stable version of ROS1 for this project: ROS Noetic Ninjemys. Therefore, I needed the Linux distro it was specifically designed for: Ubuntu 20.04 Focal Fossa. I went with this version because the other ROS1 distros have reached end-of-life, and ROS2 is still too new to have any significant support, documentation, and available packages.  
  
## Ubuntu Installation Options

There are several ways to use a Ubuntu distro. You can use Ubuntu in a virtual machine, use a WSL installation for Linux(Windows only) , or dual-boot Linux and the pre-installed OS.  
  
### Each Method of Installation Explained
### I. Using a VM
*Installation Tutorial:* [Using Ubuntu with VirtualBox Virtual Machine](https://ubuntu.com/tutorials/how-to-run-ubuntu-desktop-on-a-virtual-machine-using-virtualbox#1-overview)
- Pros:
  - No risk of overwriting original OS data
  - Ubuntu is "Quarantined" since it is being emulated
  - Can use device peripherals
       
- Cons:
  - Uses significant software resources, impacting performance of both virtual environment and OS
  
### II. Using WSL
*Installation Tutorial:* [Installing and Using Ubuntu With WSL2](https://ubuntu.com/tutorials/install-ubuntu-on-wsl2-on-windows-11-with-gui-support#1-overview)
- Pros:
  - Full Functionality of Ubuntu Command Line
       
- Cons:
  - Distros are all headless, meaning there is no GNOME desktop environment or GUI for any apps.
    - GUI functionality is slowly being added by Microsoft
  - Only available for Microsoft Windows 10 / 11 computers
  - Can't interface with device peripherals natively
    - Microsoft is also working on integrating this to WSL
    
### III. Dual Booting
*Installation Tutorial:* [Installing Ubuntu from a USB Stick (Dual Booting) ](https://ubuntu.com/tutorials/create-a-usb-stick-on-ubuntu#1-overview)
- Pros:
  - Has complete desktop environment
  - Can use GUI applications
  - Native support for use of peripherals - including built-in mic and USB ports for interfacing with the arm
  - all resources are dedicated to the OS, so it runs with no issue
       
- Cons:
  - Could potentially overwrite original OS data if dual boot is not done carefully. **Thoroughly read the documentation if this is your desired route!!!** [Windows Dual Boot Tutorial](https://help.ubuntu.com/community/WindowsDualBoot)

I chose to dual boot. It is potentially risky and I had attempted the other options before, but it has by far given me the best experience for this project for the reasons stated above.  

Once you have Ubuntu installed, you are ready to install the other packages needed for the project. See our next page 
[ROS Noetic Installation and Setup](https://github.com/UTADNCLab/ROS_Voicer/wiki/ROS-Noetic-Installation-and-Setup)
for installing ROS, its dependencies, and the packages necessary to control the arm with voice commands.
  