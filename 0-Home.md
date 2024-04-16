
# Internet-of-Things (IoT) for farming parameter detection and actuation

Welcome to the wiki page for using the code in this Github Repository!

There are reference designs for a sensor setup, an actuation setup and a calibrations setup. Each reference design includes a [Bill of Materials](https://github.com/eg4301/Agritech/wiki/2-Sample-Layout#bill-of-materials) (BOM), [System Architecture](## "Overall structure of the system") and step-by-step guides to assemble and install the required code on each part of the design.

![image](https://github.com/eg4301/Agritech/assets/142641835/cfd28e71-cf94-43f3-831e-065e92904722)

## Reference Design:


### [Hardware](https://github.com/eg4301/Agritech/wiki/1.1-Hardware)
Sensors with RS485, I2C and Analog protocols that are hard-wired to ESP32 microcontrollers. An explanation of the protocol for the sensors, as well as a couple of recommended pump types, is provided here.

### [Firmware](https://github.com/eg4301/Agritech/wiki/1.2-Firmware)
ESP32 microcontrollers need firmware to interact with the sensors and the internet. A guide to installing the firmware and some code explanations is provided here.

### [Software v1](https://github.com/eg4301/Agritech/wiki/1.3-Software-v1)
Setting up an online database and **dashboard display** for data storage and real-time visualisation. A guide for these steps is provided here.

### [Software v2](https://github.com/eg4301/Agritech/wiki/1.4-Software-v2)
Setting up an online database and **web app** for data storage, real-time visualisation, and customised actuation features. A guide for these steps is provided here.