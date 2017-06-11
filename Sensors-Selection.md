Once we've selected a main controller (in this case the 3.3V ESP8266 development board), we need to find sensors to meet each of the following requirements:

**Requirement: Shall measure approximate moisture content of soil at a depth of 3-6 inches at each measurement interval.**

**Requirement: Shall measure whether the garden is receiving sunlight at each measurement interval.**

This section will likely be much less exciting, because although you could spend countless hours looking for an exact sensor that meets you exact needs (power consumption, input range, output range, etc.), some hacker-friendly stores have already done all the hard work for you and found good parts that work for most uses cases. Personally, I tend to use Sparkfun and Adafruit, and while there are probably other stores that have similar parts I only want to put in one order.

## Soil Moisture Sensor
A search of Sparkfun turns up a single [soil moisture sensor](https://www.sparkfun.com/products/13322). This sensor is fairly simple, it basically acts as a variable resistor, which means that there's only one line to poll for measurements. The relative voltage on the line will tell us how much water is in the soil. Since the ESP8266 takes 3.3V in and we probably won't use a second power supply, the sensor will output somewhere between 3.3V and 0V depending on water content. If we use it exactly this way, we'll get the following circuit (showing only the sensor and related parts):

INSERT FRITZING DIAGRAM

Based on the documentation for this part however (no datasheet, but given the simplicity of the part that's not surprising), the manufacturer recommends not driving the sensor 24/7, and instead powering it only when taking a reading. This is fairly easy to implement, and should only require a transistor to act as a "virtual switch" that turns power to the sensor on and off. We'll want a P-channel transistor, which means that when the transistor is pulled LOW, the flow of current is cut off, and when the transistor is HIGH, current flows normally (an N-channel transistor is the opposite). This will allow us to save power while we keep the main controller in deep sleep mode. Therefore, the circuit we'll actually want to implement looks like this:

INSERT DIAGRAM

Worth noting here is that I'll probably use a MOSFET here rather than a normal transistor, as I already have exactly some in my box of parts, but a regular transistor is probably just fine. Basically, a MOSFET is normally used to drive high voltage loads from a low voltage source (like a microcontroller), so using one here at only 3.3V is probably overkill. You can read more about transistors and MOSFETS [here](https://learn.sparkfun.com/tutorials/transistors).

## Sunlight Sensor
A similar search for photoresistors turns up a [small photocell](https://www.sparkfun.com/products/9088) that does basically the same thing as the moisture sensor, except for light.





