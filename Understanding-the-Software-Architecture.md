# Overview

An overview of the Search and Rescue Sensor's software architecture is pictured below. Blue elements of the diagram indicate components that make up the core sensor. The green elements are specific to the use of the DJI Matrice 600 Pro and DJI SDKs as the method for interfacing with, and transporting the sensor. 

Search and Rescue activities could be implemented by swapping these (green) components out for alternative software and/or method of transportation.

![](https://raw.githubusercontent.com/CatalystCode/cell-sar/master/software-architecture.png?token=AET3iwQZxlVjtZ1AYRYfPuI_8KQAnLS7ks5ZqMVwwA%3D%3D)

# The Cell Sensor (Seen in blue)

The hardware components of the sensor include a portable computer and a radio transceiver. Installed on the computer are [Yate](https://github.com/CatalystCode/cell-sar/tree/master/bts/yate) and [YateBTS](https://github.com/CatalystCode/cell-sar/tree/master/bts/yatebts). 

This repository contains several modifications to these pieces of software that extend their functionality to allow for specific Search and Rescue tasks to be executed. 

## Yate and YateBTS

Yate is an open source telephony engine that supports many different communication technologies. For the Cell Sensor, the open source plugin YateBTS is used to implement a GSM radio access network.

For more details on how these pieces of software work without our modifications, reference the [Yate documentation](http://docs.yate.ro/wiki/Main_Page) and the [YateBTS wiki](http://wiki.yatebts.com/index.php/About_YateBTS)

### Yate Automation

Based on the [nib.js example](http://wiki.yatebts.com/index.php/Network_in_a_PC) provided with YateBTS, the Search and Rescue Automation scripts [here](https://github.com/CatalystCode/cell-sar/tree/master/bts/yatebts/sar) are responsible for the behavior of the GSM network. 

|File | Responsibility |
|:----|----------------|
| **searchandrescue.js** | skeleton file for adding custom behavior to the existing automation by implementing pre-defined callbacks|
| **sar_lib.js** | defines the overall behavior of the network and ties the other automation files together. This file reacts to Messages routed through the Yate Engine and provides the SDK for writing code in searchandrescue.js |
| **subscribers.js** | Maintains the subscribers to the network (normally only one, but can support multiple). Things like registering users and allow/deny lists are maintained here. |
| **sms.js** | Responsible for creating, routing, and sending sms messages through the GSM network. |
| **sar_config.js** | Responsible for loading sar.conf and maintaining the configuration state. |
| **utils.js** | utility functions used throughout the automation. |
| **javascript.js** | manual implementations of Javascript objects and methods that are missing from Yate's implementation. |

### Yate and YateBTS Modifications

The Search and Rescue yate module was added as an interface between the javascript automation code and external programs (the OCP in our case). It implements an object for the javascript environment that can be used in sar_lib.js and searchandrescue.js. See the [Message Protocol Description](https://github.com/CatalystCode/cell-sar/wiki/Message-Protocol-Description) for more details on how to communicate with the Search and Rescue module. 

YateBTS's ybts.cpp file was also modified to raise some new Messages such as the phyinfo message for detecting signal strengths and other miscellaneous engine status messages. 

# DJI Sensor Delivery System (Seen in green)

These components are responsible for the delivery of the cell sensor and are used as a 'front end' for the search and rescue team.

## OCP 

Installed on the same computer as yate itself, this program sits on the other end of some POSIX message queues to communicate with yate. See the [Message Protocol Description](https://github.com/CatalystCode/cell-sar/wiki/Message-Protocol-Description) for more details on how to communicate with the Search and Rescue module.

This program implements the [DJI Onboard SDK](https://developer.dji.com/onboard-sdk/) to communicate information down to the flight controller app over DJI's DTT Protocol. See [DJI Flight Controller to Sensor Communication Reference](https://github.com/CatalystCode/cell-sar/wiki/DJI-Flight-Controller-to-Sensor-Communication-Reference) for more info.

## Flight Controller

An android application that uses the [DJI Mobile SDK](https://developer.dji.com/mobile-sdk/) to communicate with the OCP. This app is what the drone pilot sees when piloting. It provides a color-coded heat map of signal strengths as a map overlay, direct sms messaging with phones on the network, and other actions to control the GSM network from the ground.