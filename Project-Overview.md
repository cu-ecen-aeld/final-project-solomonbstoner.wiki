# Overview
This project is purely to understand the basics of kernel driver development. It serves no actual use case.

This project will build on the materials from the first two modules. It will run on a Raspberry Pi 3 Model B, and print the contents of the aesd-char-driver onto an external OLED or LCD screen connected to it via I2C or SPI. This is illustrated in the diagram below.

![aesd-final-proj-diagram drawio](https://github.com/user-attachments/assets/40fabe12-230e-40b4-bafc-5488f56699f0)

# Target Build System
Yocto

# Hardware Platform
1. Raspberry Pi 3
2. Nokia LCD screen OR an 1.3" OLED screen

# Open Source Projects Used

- [Nokia 3110/5110 library](https://os.mbed.com/users/eencae/code/N5110/)
- [swupdate](https://github.com/sbabic/swupdate) OR [mender](https://mender.io) for the updating schemes

# Previously Discussed Content
aesdchardriver will be modified and used in this project

# New Content
- Driver for the chosen LCD or OLED screen
- The update scheme

# Shared Material
No [components from previous semesters](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki) will be used

# Source Code Organization

Buildroot or Yocto Repository will be hosted at [this repo](https://github.com/solomonbstoner/final-project-assignment-aesd)

# Schedule Page

[View Project Schedule](https://github.com/users/solomonbstoner/projects/2/)