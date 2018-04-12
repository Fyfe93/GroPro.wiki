# Overview
The hardware for this project consists of an LED array, delivering light in the UV, visible and IR spectrums. The array is driven through an LED driver IC, allowing easy control of all LEDs. Feeding this output is the ambient light sensor.
The hardware design is split into four seperate boards, each containing 25 LEDs with their respective drivers. The KiCad files for the schematic, PCB layout and library cache can be found in this GitHub repository.
# Ambient Light Sensor
Ambient light sensors are used to continually monitor the levels of sunlight available to the plant in question. 
Texas Instruments [OPT3001](http://www.ti.com/lit/ds/symlink/opt3001.pdf) IC is used as the ambient light sensor, data of which can be accessed through the I2C bus protocol. This data is then processed by the Pi to achieve the desired results. The sensor can process different levels of ambient light every 100ms, which is in excess of our required processing requirements, although is useful for demonstration purposes. The sampling rate for the sensors, therefore, is 10Hz. The accompanying components for the sensor are as follows: 10uF and 100nF capacitors to decouple the V+; three 10K pull-up resistors on the I2C pins; a 0 ohm resistor to select the address (either 0x45 or 0x44, depending on whether the address pin is set to logic high or low). 

![](https://github.com/Fyfe93/GroPro/blob/master/Media/Images/ProjectImages/OPT3001.png)
# LEDs & LED Driver
The output LED array consists of 100 LED packages: a mix of UV, RGB and IR LEDs. This is in order to account for as much of the wavespecturm emmited from the sun as possible, where the peak wavelengths within these coincide with those considered "ideal" for plant 
growth. The array is constructed with 76% RGB, 16% IR and 8% UV as this compares well with the relative spectral 
wavelength ratios of natural daylight.
The RGB LEDs per board are driven through the SPI interface of their own [MAX7219](https://datasheets.maximintegrated.com/en/ds/MAX7219-MAX7221.pdf) LED driver IC. This driver allows intensity control through registers and also allows for an efficient PCB layout and easy programming. The driver's power supply is decoupled through 10uF and 100nF capacitors. The maximum brightness for the LEDs is defined by RIn, which was set to 11Kohm. The UV and IR LEDs are driven through PWM control of a NPN BJT (2n3094). 
The RGB LEDs used are the [Cree CLP6](https://docs-emea.rs-online.com/webdocs/0cdd/0900766b80cddec4.pdf). These were selected due to being not common cathode or anode, as most RGB LEDs are, and actually have individual cathodes and anodes for each LED. This was key to having them interface with the MAX7219. These emit peak wavelengths of Red (619 - 624nm), Green (520 - 540nm) and Blue (460 - 480nm). The UV and IR LEDs were selected based on their maximum intensity and peak wavelength (385nm and 850nm respectively). 
# Power Supply and Considerations
Due to the number of LEDs being used, along with four LED driver ICs, a high power source is required as each driver IC can pull up to 600mA of current. In order to allow scalability, a 12V 5A DC source is used. This powers the entirety of the system, including the Raspberry Pi. Reverse polarity protection is provided through the [IRF4905](https://www.infineon.com/dgdl/irf4905.pdf?fileId=5546d462533600a4015355e32165197c) P-channel MOSFET. This device has a very low on resistance (20mohm), meaning there is a very low voltage drop. This is then regulated to provide the 5V for the system.
# PCB Design
The following section details the process and thoughts behind the PCB design for the system.
## Ambient Light sensor
The PCB design for the OPT3001 is simply a breakout board for the sensor, with a relevant decoupling capacitors, pull-up resistors, switchable address and the connector to the main board.
_Note: When soldering the OPT3001 to the board, extreme care should be taken as the device is static and heat sensitive. The pins are also located beneath the device so a reflow method (e.g. hot air, oven, hotplate) should be used where possible_

![](https://github.com/Fyfe93/GroPro/blob/master/Media/Images/ProjectImages/OPT3001PCB.png)

## Board "A"
Board A contains the first group of LEDs - a 5x5 array consisting of 19 RGB, 4 IR and 2 UV - as well as the header for the Pi, 2.1mm DC power inlet, input for the sensor and also a connection to Board B. The LED array was designed such that as even coverage as possible from all LEDs could be achieved. Each LED is spaced 0.6" apart, thus spreading the beam coverage. The off board connections are positioned towards the opposite corner, with the high current traces placed further from the LEDs and LED driver IC. Ground planes are also in place to aid with crosstalk and noise reduction. The traces for all LED and data lines are set to 10mils, the second smallest trace size the UoG PCB fabrication can do.
![](https://github.com/Fyfe93/GroPro/blob/master/Media/Images/ProjectImages/BoardA.png)
## Board "B", "C" and "D" 
Boards B, C and D contain the second, third and fourth group of LEDs - identical to the first in terms of layout of the LEDs - along with each of their LED driver ICs. These are fed directly from the PI connector on board A and from the "data out" pin on Board A's MAX7219 IC. Ground planes are used to aid in decoupling and cross talk prevention.

## BOM
All BOM files can be found within their respective KiCad .pro files. This is done such that they can be individually exported to a CSV file to be read by your favourite component supplier (e.g. Farnell, RS, Mouser and Digikey).