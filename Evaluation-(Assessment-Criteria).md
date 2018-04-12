**1. Assessment of the responsiveness of the application in the context of the task / environment.**

Whilst the responsiveness of the system in its practical application will be much slower due to the duration of sunrise and sunset, our systems responsiveness was tested in an environment with a dimmer switch. The system responded fairly accurately and quickly in relation to the rise and falling of the ambient light controlled by the dimmer switch. A demonstration of this can be witnessed in our demo video on the home page of our github.  

**2. Overall latency permitted between physical event and output (control output or display of data).**

No visual latency is witnessed between decrease in ambient light and increase in LED array brightness. The only latency experienced in the system is in the communication between the application and server if the WiFi connection to the RPi3 is poor.  

**3. What is the sampling rate?**

For demonstration purposes, the default sampling rate of the RPi3 was implemented alongside added wait functions. This resulted in a sampling rate of around 10kHz, which allowed the system to adequately show its capabilities  Due to the nature of the task this the sampling rate is 10kHz. 

**4. What bus protocol should be used (I2C, SPI, ...) and why?**

The I2C bus protocol is used to communicate with the OPT3001 ambient light sensor. This was due to the ADC on the ambient light sensor requiring I2C communication as detailed in the data sheet. 

This was a similar case to the Max7219 LED driver, which required the SPI bus protocol for communication.  

**5. How many channels?**

Two input channels are required. One for the ambient light sensor data stream and another for android application listening. 

One output channel is required for communication with the Max7219 driver chip.

**6. Low level implementation: kernel or userspace and why?**

Only Userspace low level implementation was required. No adjustments to the RPi3's kernel occurred.   

**7. Data flow from hardware to GUI to output with data formats, latencies, processing and conversions.**

**8. Buffering of data: how many samples?**

No buffering of data is implemented in this project. Ambient light data is processed sample by sample due to high signal to noise ratio from sensor. 

**9. How does the buffering impact on the realtime performance and how much latency is introduced?**

**10. Postprocessing of data and how that introduces latencies / processor load?**

**11. How many threads are needed and/or how can the load be distributed to allow a responsive application?**

**12. How to implement the GUI? Permitted refresh rate and latency resulted from it.**

**13. Structure of the software in classes, associated unit tests to turn it into reliable software**

**14. Team structure: which roles in a team of 3 and how equal contributions are guaranteed?**

**15. How much time is allocated to hard, software and debugging and how is this interleaved?**

**16. Which version control software is used? How are releases / milestones done and numbered?**

**17. What is the release strategy / publication / publicity? How is that mea- sured and deemed to be successful?**

**18. Measurement of success of the application in the context of the problem given and evaluation of it.**
