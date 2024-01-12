# Hardware
## Sensors
  
The sensors you use will mostly fall under either RS485, I2C and Analog protocols.
  
### Analog 
Analog sensors are the most basic types of sensors, and are commonly found on the cheapest sensors. They typically output a single voltage, which can be read on the analog pins of a microcontroller such as an Arduino or ESP. Some sensors are cheap and reliable such as the [DS18B20 Temperature probe](https://randomnerdtutorials.com/guide-for-ds18b20-temperature-sensor-with-arduino/), but lower end pH and EC sensors are more susceptible to reliability issues such as sensor drift and buildup on the probe.
  
**Pros**  
\+ Cheap  
\+ Easy to implement  

**Cons**  
\- Sensor quality is not guaranteed due to price point  
\- Limited by number of analog pins on microcontroller, as you can only connect 1 sensor to 1 pin
  
### I2C Sensors
I2C (Inter-Integrated Circuit) sensors represent a more advanced and versatile category of sensors compared to analog sensors. These sensors communicate using the I2C protocol, allowing multiple sensors to be connected to the same microcontroller using only two wires - SDA (Serial Data) and SCL (Serial Clock). This makes I2C sensors a preferred choice in scenarios where a variety of sensor data needs to be collected simultaneously.  
  
One notable example of an I2C sensor is the [BMP280 Pressure and Temperature Sensor](https://www.dfrobot.com/product-2140.html), which provides accurate atmospheric pressure and temperature readings. Unlike analog sensors, I2C sensors transmit digital data, reducing susceptibility to interference and improving overall reliability.
  
**Pros**  
\+ Many devices use I2C communication
\+ Digital output reduces susceptibility to noise and interference  
\+ Can connect multiple sensors on one I2C port

**Cons**  
\- Generally more expensive than basic analog sensors  
\- Implementation may require additional coding complexity compared to analog sensors  

## Actuation Setup

To be updated

## Calibration guide

To be updated

# Software