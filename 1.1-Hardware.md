# Sensors
  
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
  
### RS485 Sensors  
  
RS485 (Recommended Standard 485) sensors belong to the family of sensors that use a differential signalling communication protocol. RS485 allows for robust and reliable communication over long distances, making it suitable for applications where sensors are spread across larger areas. These sensors use twisted pair cables for communication and support multi-drop configurations, enabling the connection of multiple sensors on a single network.  
  
An exemplary RS485 sensor is the [MAX31865 RTD-to-Digital Converter](https://www.adafruit.com/product/3328), which interfaces with Resistance Temperature Detectors (RTDs) and provides accurate temperature readings. RS485 sensors are commonly found on industrial grade sensors, and tend to be more reliable and can even come pre-calibrated. 
  
**Pros**  
\+ Suitable for long-distance applications  
\+ More premium sensors are more reliable  
\+ Allows connecting of multiple sensors on a single network   

**Cons**  
\- Generally higher cost compared to basic analog sensors  
\- Requires additional components such as [MAX485 RS485-to-serial converters](https://www.circuitstate.com/tutorials/what-is-rs-485-how-to-use-max485-with-arduino-for-reliable-long-distance-serial-communication/) for implementation  
\- More complex wiring and setup compared to simpler analog sensors  
  
**_Note: It can be a good idea to have 1 higher end pre-calibrated sensor to calibrate other sensors against_**

# Pumps  
### Centrifugal Pumps  
Most pumps, including aquarium pumps, are centrifugal pumps. They are good for transporting large amounts of water, but is not precise with the amount of water it delivers.
However, it can suffer from precipitation or deposition, depending on the liquid that it pumps. If any additives are in the liquid, make sure to thoroughly mix the solution and keep it diluted to prevent precipitation.
  
**Pros**  
\+ Most common pump, usually already integrated into watering system for many farms  
\+ High flowrate, pressure can also go quite high  
\+ Efficient  

**Cons**  
\- Cannot precisely control amount of water pumped  
\- May have issues transporting liquids with precipitates in it, may require cleaning  
\- Can be noisy  
  
### Peristaltic Pumps  
More common in industrial applications, these work by squeezing the liquid water through their tubes. They allow very precise control over amount of water pumped, and with additional components liquid flow-rate can also be precisely controlled. It also has no problem transporting precipitate and naturally creates very high pressure, hence it is suitable for dosing applications.   
However, it usually has low flowrates, meaning it cannot be used to directly water crops in most cases. 
  
**Pros**  
\+ Precise control over water pumped  
\+ Can pump precipitates  
\+ High pressure system  
\+ Fairly budget  

**Cons**  
\- Maintenance is required (replacement of tubing)  
\- Low flowrate  