# Software Plan

# Processing

The OPT3001 continuously polls data into the RPi3 dependent on detected lux levels of ambient sunlight. This data is used to adjust the intensity of the LED array through a PID loop implementation, where the output intensity of the array will vary to account for the fluctuation in light intensity experienced by the OPT3001 during sunrise and sunset. Multithreading is also incorporated in the form of two threads, giving the RPi3 the ability to "listen" for user interaction using the Android app. The app allows the user to adjust the intensity levels of the LED matrix to the user's preference, as well as switch between warm and cold light temperatures. The use of object orientated programming was incorporated in order to encapsulate the light sensors, LED drivers, threading and Android applications functionality in order for ease of implementation in the final main programme. External dependencies required for this project include the wiringPi library, in order to access the GPIO pins of the Pi using high level commands, as well as the QT library for the necessary networking protocols. 

The SPI protocol will be used to interface with the [MAX7219 LED Driver](https://datasheets.maximintegrated.com/en/ds/MAX7219-MAX7221.pdf) LED driver IC. There are four SPI channels implemented along with one I2C channel for communication with the OPT3001 ambient light sensor. The raspberry pi uses the Linux Kernel which is used to compile and run the source code. No post-processing is required for the OPT3001 as the lux levels detected were accurate enough to implement the PID loop.  

All source code is commited to this GitHub repository. The master branch contains the final release code, the development branch contains the "work in progress" code. There is also an exclusive branch used for the Android application development code. This has been merged with the development branch and is now released to the master branch.

