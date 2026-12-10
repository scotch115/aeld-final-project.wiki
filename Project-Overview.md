# Overview
The goal of this project is to build and implement a Linux driver to process encoded sensor data. The driver will be installed alongside a Buildroot Linux image onto a Raspberry Pi 3, which will receive packetized data over a Serial/UART connection from a Teensy 3.2 microcontroller. The Teensy 3.2 will read data from a BME280 Temperature Sensor and an MPU6050 Gyroscope, both over I<sup>2</sup>C. The following image outlines the connected hardware components at a high level:  
<img width="75%" alt="ECEA5307_Final_BlockDiagram" src="https://github.com/user-attachments/assets/6fc315ca-ae13-4e67-8f08-702c891b8bb9" />

# Target Build System
This project will utilize Buildroot.

# Hardware Platform
The target hardware for the custom Linux driver will be a Raspberry Pi 3 Model B.

# Open Source Projects Used
This project will utilize the [Pathfinder_Avionics](https://github.com/scotch115/Pathfinder_Avionics) project (developed by me) to program the microcontroller and convert sensor data into the packetized data that will be processed by the Linux driver.

# Previously Discussed Content
This project will leverage the "aesdchar driver" and "aesdsocket" implementations from the previous course, ECEA5306, found [here](https://github.com/cu-ecen-aeld/assignments-3-and-later-scotch115/tree/main) for developing and testing the driver for this course. 

# New Content
The [avionics](https://github.com/scotch115/Pathfinder_Avionics) project uses a custom protocol to encode scalar data as binary values to send over 900MHz radio, called the Payload Data Transmit Protocol (PDTP), which is defined in Section 5 of the project's [Interface Control Document](https://github.com/scotch115/Pathfinder_Avionics/blob/main/Documentation/BLEP-01.pdf). The microcontroller software will be slightly modified to send data over Serial/UART instead of radio in order to be compatible with the Linux driver code that this project will produce. 

# Shared Material
This project will leverage the "aesdchar driver" and "aesdsocket" implementations from the previous course, ECEA5306, found [here](https://github.com/cu-ecen-aeld/assignments-3-and-later-scotch115/tree/main) for developing and testing the driver for this course. 

# Source Code Organization
Buildroot Repository will be hosted in ***this*** repository.  
Application code will be stored in the [Pathfinder_Avionics](https://github.com/scotch115/Pathfinder_Avionics) repository.  

# Schedule Page
[Project Schedule / Backlog Page](https://github.com/scotch115/aeld-final-project/wiki/Final-Project-Schedule)  
[Project Schedule (GitHub Project)](https://github.com/users/scotch115/projects/2/views/1)

# Final Project Page
[Jordan Gamache's Final Project Video](https://github.com/scotch115/aeld-final-project/wiki/Jordan-Gamache's-Final-Project-Video)