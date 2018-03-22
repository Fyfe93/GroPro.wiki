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

# PCB Design