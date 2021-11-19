Welcome to the UnderwaterSensors wiki!

This project will be dedicated to building an underwater sensor that operates for a year on maximum depts of 30-35 meters below sea level. We launched this project for the following reason:
* There are many artificial reefs created to boost underwater life
* the success of the reefs are checked once or twice a year (depending on the depth and accessibility) by divers visiting the reefs and inspecting visually the changes that happened over time
* We want to create a cheap sensor that keeps track of critical values in the water like temperature, light, salinity, oxygen, nitrates and ph values
* When the reefs are checked, the data can be gathered

The project is divided into a few phases:
* Get the sensors working on an Arduino Uno or Arduino like board
* Create waterproof housing
* Test the setup on a small scale
* Improve energy usage
* Improve the use of sustainable components
* Improve the design to make scaling possible
* Create a device to gather the data from the sensor
* Create a power device based on streaming water/temperature differences to make the device independent of batteries
* Create a swarm setup for shallow waters to make real-time communication and monitoring possible

At this moment, we are working with the following components:
* Temperature: Waterproof DS18B20 Digital Temperature Sensor 
* Analogue pH Sensor SEN0161
* Micro SD Storage Board Micro SD TF Card Memory Shield Module SPI Arduino D22537 
* Power 9V battery
* Real-Time Clock/ RTC DS3231 / AT24C32 I2C

We are looking for sensors for:
* salinity
* oxygen
* nitrates

Every hour, the underwatersensor will wake up, do all measurements, write the data to an sd card, and go to sleep. 

This project is based on a project called the [Cave Pearl Project](https://thecavepearlproject.org/):
