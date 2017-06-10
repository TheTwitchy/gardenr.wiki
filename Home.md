# gardenr Wiki
This wiki documents the entire engineering process, from conception, to parts selection, to development, to deployment in order to see the types of thinking and engineering that goes into a simple "Thing". It's intended to be helpful for people unfamiliar with the normal process of building IoT devices, and may not always include best practices, or anything resembling good practices (I have a software background). That said, you should be able to apply similar principles to your own "Thing", or can learn how these devices are built in the first place.

Also note that this tends to skip over a few _minor_ details such as building tests, integration, and mass production, as these are things not really suited for a one-off device.

## Conception
The idea for this project was born out of a need to keep some sort of watch over the herbs (not "herb") I was growing in my small garden (cilantro, mint, and onion). Long story short, I was overwatering them consistently, and needed a way to tell when they were sufficient watered. This is less straightforward than you might think, as the topsoil is generally bone dry, but the roots could be drowning. Sticking my finger in the dirt every day seemed too old school, so technology to the rescue.

## Define Requirements 
Now that we have the high-level general goal in mind (keep dirt properly moist), we need to define exactly what the device needs to accomplish, and how it operates. I'm a former engineer, so I'm going to define my requirements.

First, I need to be able to measure the amount of water in soil (obviously). Exact measurements probably aren't needed, as according to most herb documentation, it just needs to be "moist". I assume this means not bone dry.

**Requirement: Shall measure approximate moisture content of soil at a depth of 3-6 inches at each measurement interval.**

At this point we haven't actually defined what the measurement interval is, but we'll get to that.

Second, I'd also like to measure sunlight, as that's also an important part of keeping plants healthy. The same docs show that most plants need ~6 hours of sunlight per day, so a simple yes/no for measuring sunlight should be sufficient.

**Requirement: Shall measure whether the garden is receiving sunlight at each measurement interval.**

Third, I'm a lazy person, so I don't want to have to manually collect this data, or honestly do anything strenuous (such as go outside). To this end, it needs to be able to self-measure and self-report sensor data. Related to this, I don't want wires running into my house, so it needs to be entirely wireless, and have a life of at least a couple months. To that end I have a few options for wireless reporting data, specificially WiFi, Bluetooth (both Classic and LE), and other RF protocols such as ZigBee. Because I like to work with popular mediums (generally better support, documentation, and examples), it's either Bluetooth or WiFi. I don't want to have to setup a Bluetooth "collector", and my WiFi reaches the garden, so WiFi it is.


**Requirement: Shall utilize WiFi for reporting sensor data to the Internet.**
**Requirement: Shall be capable of operating off a battery for at least 2 months at a time.**

Fifth, I'd like a way to store and visualize the data so I can understand if I need to water something. The previous requirement dictates that I will have the entire Internet at my disposal, so I can use any a service that stores and generates graphs of data, meaning I don't need to make my own.

**Requirement: Shall provide data in a manner capable of visualization.**

Last, Because this is outside where people can walk off with it, and because I'm cheap, this needs to stay under $50.

**Requirement: Budget is $50.**

## Parts Selection

## Hardware Assembly

## Software Development

## Deployment

## Maintenence