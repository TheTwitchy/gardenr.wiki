# gardenr Wiki
This wiki documents the entire engineering process, from conception, to parts selection, to development, to deployment in order to see the types of thinking and engineering that goes into a simple "Thing". It's intended to be helpful for people unfamiliar with the normal process of building IoT devices, and may not always include best practices, or anything resembling good practices (I have a software background). That said, you should be able to apply similar principles to your own "Thing", or can learn how these devices are built in the first place.

Also note that this tends to skip over a few _minor_ details such as building tests, integration, and mass production, as these are things not really suited for a one-off device.

I reserve the right to be wrong on anything and everything shown below.

## Conception
The idea for this project was born out of a need to keep some sort of watch over the herbs (not "herb") I was growing in my small garden (cilantro, mint, and onion). Long story short, I was overwatering them consistently, and needed a way to tell when they were sufficient watered. This is less straightforward than you might think, as the topsoil is generally bone dry, but the roots could be drowning. Sticking my finger in the dirt every day seemed too old school, so technology to the rescue.

## Define Requirements 
Now that we have the high-level general goal in mind (keep dirt properly moist), we need to define exactly what the device needs to accomplish, and how it operates. I'm a former engineer, so I'm going to define my requirements.

First, I need to be able to measure the amount of water in soil (obviously). Exact measurements probably aren't needed, as according to most herb documentation, it just needs to be "moist". I assume this means not bone dry.

**Requirement: Shall measure approximate moisture content of soil at a depth of 3-6 inches at each measurement interval.**

At this point we haven't actually defined what the measurement interval is, but we'll get to that.

Second, I'd also like to measure sunlight, as that's also an important part of keeping plants healthy. The same docs show that most plants need ~6 hours of sunlight per day, so a simple yes/no for measuring sunlight should be sufficient.

**Requirement: Shall measure whether the garden is receiving sunlight at each measurement interval.**

Third, I'm a lazy person, so I don't want to have to manually collect this data, or honestly do anything strenuous (such as go outside). To this end, it needs to be able to self-measure and self-report sensor data. Related to this, I don't want wires running into my house, so it needs to be entirely wireless (both power and data), and have a life of at least a couple months. To that end I have a few options for wireless reporting data, specificially WiFi, Bluetooth (both Classic and LE), and other RF protocols such as ZigBee. Because I like to work with popular mediums (generally better support, documentation, and examples), it's either Bluetooth or WiFi. I don't want to have to setup a Bluetooth "collector", and my WiFi reaches the garden, so WiFi it is.

**Requirement: Shall utilize WiFi for reporting sensor data to the Internet.**
**Requirement: Shall be capable of operating off a battery for at least 2 months at a time.**
**Requirement: Shall be capable of operating outside for extended periods of time.**

Fifth, I'd like a way to store and visualize the data so I can understand if I need to water something. The previous requirement dictates that I will have the entire Internet at my disposal, so I can use any a service that stores and generates graphs of data, meaning I don't need to make my own.

**Requirement: Shall provide data in a manner capable of visualization.**

Last, because this is outside where people can walk off with it, and because I'm cheap, this needs to stay under $50.

**Requirement: Budget is $50.**

## Parts Selection

### Main Controller
Possibly the most important (most expensive) part of this type of project is the device controller. This is the part the generally drives other, less smart parts (such as sensors and peripherals), and contains the majority (or the entirety) of the custom code. The types of controllers you can use vary wildly, all the way from traditional CPUs, to SoCs, to microcontrollers. For many people, an Arduino is a good place to start for this type of project. Raspberry Pis (or other low-cost single board computers) might be a good option if you need more power for a device. If you need much less power, then very small microcontrollers, like the ATTiny85 exist that can drive only a couple of things, but require very little power, and cost less than $3.

For our purposes, we need a few things:
  * Easy development environment
    * While we could use a small microcontroller, programming these is generally a pain in the butt, as you need specialized hardware to flash the chip. The language used also factors into this, as well as the amount of documentation and examples available.
  * Onboard Wifi or Wifi-capable
    * Needs to be able to interface with an external WiFi peripheral, or have one included.
  * Consumes low power, and capable of low-power mode
    * WiFi is generally pretty power hungry, and if Wifi is always enabled, and the device is always running, on a normal set of batteries you can expect a lifetime measured in days. We need to be able to put the controller into a low power mode, as we don't need to run the sensors every second of every day.
  * Capable of driving at least 2 sensors
    * We need the controller to be able to handle at a minimum the soil moisture measurement and the sunlight measurement. This normally means we need at least 2 general purpose IO (GPIO) pins. More may be needed, depending on how these sensors are driven.

From these requirements, and based on past experiences, here were the candidates for the main controller:

  * Raspberry Pi
  * Intel Edison
  * Arduino Uno
  * Arduino Pro
  * ESP8266
  * ESP32
  * ATTiny85 

#### Raspberry Pi
While the [Pi](https://www.sparkfun.com/products/13825) provides everything we need hardware-wise (no onboard WiFi, but simply a matter of getting a [USB WiFi adaptor](https://www.sparkfun.com/products/13677)), this is probably too much as far as controllers go. We really don't need the amount of power provided here, and the cost ($30 SBC + $10 WiFi) is fairly high. Based on my research (I googled it), this consumes about 240 mA while WiFi is active, which is fairly high. It does however have a great selection of enclosures, which could probably be weatherproofed fairly easily. 

  * Cost: $40 ($30 SBC + $10 Adapter)
  * Pros
    * Meets most hardware requirements out of the box
    * Good software support (very widely used in the maker community)
    * Great enclosure selection
  * Cons
    * Cost
    * Consumes a lot of power
    * Needs external WiFi adapter
    * Very complicated software stack (i.e. the entire Linux kernel)

**Verdict: Too expensive, consumes too much power, and too much in general.**

#### Intel Edison
I've never used this one, mostly because I'm cheap and tend to gravitate towards cheaper alternatives. The [Edison](https://www.sparkfun.com/products/13024) uses the Arduino software stack, and support WiFi out of the box. From what I can tell, GPIO may not be broken out in a solding iron-friendly manner, but this isn't a deal breaker on it's own. Power consumption with WiFi active is about 190 mA based on research.

  * Cost: $50
  * Pros
    * Meets all hardware requirements out of the box
    * Good software support 
  * Cons
    * Cost
    * Consumes a lot of power

**Verdict: Too expensive, too much power draw.** 

#### Arduino Uno
The [Uno](https://www.sparkfun.com/products/11021) has great software support, and a great track record of being easy to use. WiFi support is a matter of including a WiFi shield such as [this one](https://www.sparkfun.com/products/13287), and otherwise supports it out of the box. Unfortunatly I couldn't find power measurements for an Uno with a WiFi shield, but for a regular Uno, normal power consumption is about 50 mA, with an onboard sleep mode that gets it down to about 10 mA. Enclosures are plentiful, and the board plus the adaptor will be about $25.
 
  * Cost: $25 ($18 Uno + $7 Shield)
  * Pros
    * Meets all hardware requirements out of the box
    * Good software support (also very widely used in the maker community)
    * Great enclosure selection
  * Cons
    * Cost

**Verdict: Not a bad choice, but power is a bit high even while sleeping, and it's a bit expensive for what it is.**

#### Arduino Pro
This [Arduino](https://www.sparkfun.com/products/11114) is built on the same software stack as the Uno, so support will be similar. The main differences are that it's way cheaper, and it's not compatible with Arduino shields (form factor-wise, I'm sure you could rig it to work somehow). There's no onboard WiFi, so we need to provide that through other means. Many people seem to hook it up to an [ESP8266](https://www.sparkfun.com/products/13678), a low cost WiFi module, and then interface with it over a serial line (basically two lines, one TX, one RX). GPIO pins are broken out, normal power draw (without WiFi) is around 20 mA, with a deep sleep mode that takes it down to 5 μA. Factoring in the ESP8266, with a power draw of about 120 mA while transmitting and 50 mA while receiving, we'll probably draw about 100 mA while in operation (give or take).

  * Cost: $16 ($10 Pro Mini + $6 ESP8266)
  * Pros
    * Meets GPIO hardware requirements
    * Good software support (also very widely used in the maker community)
    * Relatively low power
  * Cons
    * Needs external WiFi module, specifically one that will interface over serial (this make integration much more difficult)
    * Cost

**Verdict: Not a bad choice, but power is a bit high even while sleeping, and it's a bit expensive for what it is.**



#### ESP8266
#### ESP32
#### ATTiny85 

## Hardware Assembly

## Software Development

## Deployment

## Maintenence