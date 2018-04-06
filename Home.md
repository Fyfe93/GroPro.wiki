Welcome to the GroPro wiki!

Here you will find all documentation and relevant information about the GroPro - an adaptive artificial sunlight radiator to provide optimum photosynthetic results in plant growing applications.

The sections detail the explanations of all hardware and software implementations in order to help you with cloning this project and understanding it as best as possible.

# GroPro
Adaptive Artificial Sunlight Radiator to Provide Optimum Photosynthetic Results in Plant Growing Applications.

## Team Members

[*Olly Warner*](https://github.com/obwarner1)

[*Alasdair Robertson*](https://github.com/TheAliRobertson)

[*Andrew Fyfe*](https://github.com/Fyfe93)

## Overview

The aim of this project is to design an adaptive lighting system for optimising plant growth. 
It provides improved usability over standard lighting systems that are currently available as the user can control and 
monitor the device from an Android phone application or not interact with device at all during operation due to its 
real-time auto-adjustment protocol. The project is completed in association with the [University of Glasgow](https://www.gla.ac.uk/) and is an exercise to gain 
experience with real-time embedded programming.

This project consists of an ambient light sensor that polls brightness values from the environment and then sends this data 
to a Raspberry Pi device for further processing. The output from the Pi is sent to control the intensity of a matrix of 
various LEDs. The system correlates the changes in natural light to a relative output value that controls the LED 
intensity appropriately. The goal is to compensate for the reduction in natural sunlight by increasing the intensity of 
artificial light, therefore continuing to stimulate photosynthesis and thus optimising plant growth.

[*Olly Warner*](https://github.com/obwarner1) is responsible for circuit design, all hardware implementation and fabrication. [*Alasdair Robertson*](https://github.com/TheAliRobertson) is responsible for the core RPi3 code as well as sensor data aquisition, system evaluation and output to four MAX7219 LED Drivers for RGB LEDs and PWM output for UV & IR LEDs. [*Andrew Fyfe*](https://github.com/Fyfe93) is responsible for the Android application design, implementation and its integration with the overall system. The time for hardware and software development is divided equally across the team, allowing each component to be completed for the set deadlines. This means that more time is availiable for debugging and construction of the final product.

## Evaluation
**1. Responsiveness of the application**


**2. Permitted latencies**

**3. Sampling rate**

**4. Bus protocol**

**5. How many channels?**

**6. Low level implementation: kernel or user space?**

**7. Data flow from hardware to GUI to output**

**8. Buffering of data**

**9. Buffering impacting on the real-time performance and latencies introduced**

**10. Post-processing of data, latencies and processor load**

**11. Number of threads and load distribution**

**12. GUI implementation**

**13. Class structure and unit tests**

**14. Team structure**

**15. Project time allocation**

**16. Version control**

**17. Release strategy and publication**

**18. Success of the application**
