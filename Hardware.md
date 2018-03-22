# Overview
The hardware for this project consists of an LED array, delivering light in the UV, visible and IR spectrums. The array is driven through an LED driver IC, allowing easy control of all LEDs. Feeding this output is the ambient light sensor.
The hardware design is split into four seperate boards, each containing 25 LEDs with their respective drivers. The KiCad files for the schematic, PCB layout and library cache can be found in this GitHub repository.
# Ambient Light Sensor
Ambient light sensors are used to continually monitor the levels of sunlight available to the plant in question. 
Texas Instruments [OPT3001](http://www.ti.com/lit/ds/symlink/opt3001.pdf) IC is used as the ambient light sensor, data of which can be accessed through the I2C bus protocol. This data is then processed by the Pi to achieve the desired results. The sensor can process different levels of ambient light every 100ms, which is in excess of our required processing requirements, although is useful for demonstration purposes. The sampling rate for the sensors, therefore, is 10Hz. 
# LEDs & LED Driver
The output LED array consists of a mix of UV, RGB and IR LEDs. This is in order to account for as much of the wavespecturm emmited from the sun as possible, where the peak wavelengths within these coincide with those considered "ideal" for plant 
growth. The array is constructed with 76% RGB, 16% IR and 8% UV as this compares well with the relative spectral 
wavelength ratios of natural daylight. 
The RGB LEDs are driven through the SPI interface of the [MAX7221](https://datasheets.maximintegrated.com/en/ds/MAX7219-MAX7221.pdf) LED driver IC. This driver allows intensity control through registers and also allows for an efficient PCB layout and easy programming. The UV and IR LEDs are driven through PWM control of a NPN BJT. 
# Power
Due to the amount of LEDs being used, along with four LED driver ICs, a high power source is required. In order to allow scalability, a 12V 5A DC source is used. This powers the entirety of the system, including the Raspberry Pi. Reverse polarity protection is provided through the [IRF4905](https://www.infineon.com/dgdl/irf4905.pdf?fileId=5546d462533600a4015355e32165197c) P-channel MOSFET. This device has a very low on resistance (20mohm), meaning there is a very low voltage drop. This is then regulated to provide the 5V for the system.
# PCB Design
The following section details the process and thoughts behind the PCB design for the system.
## Ambient Light sensor
The PCB design for the OPT3001 is simply a breakout board for the sensor, with a decoupling capacitor. It is recommended to use pull-up resistors with the I2C pins however, as the Raspberry PI GPIO pins have pull-up resistors, these are not included.

_Note: When soldering the OPT3001 to the board, extreme care should be taken as the device is static sensitive. The pins are also located beneath the device so a reflow method (e.g. hot air, oven, hotplate) should be used_