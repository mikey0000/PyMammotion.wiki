# Welcome to the pyluba wiki!

Here you will find information on progress on reverse engineering and protocols that Luba uses.

Luba primarily communicates using protobuf messages over wifi and bluetooth.

Protobuf protocols have all been reverse engineered and are present in the project.

## Progress status report

* Bluetooth: Bluetooth communication is working and done.
* Wifi: in progress
* MQTT: in progress
* Sending messages to Luba to perform actions: Mostly done and would be very easy to implement the rest as most functions are done.
* Reading messages from Luba: In progress/partially started, most of this is easy as well and just requires time to implement the logic


The available protocols:

* [BLE](https://github.com/mikey0000/pyluba/wiki/BLE)
* [MQTT](https://github.com/mikey0000/pyluba/wiki/MQTT)
* HTTP API ([user](https://github.com/mikey0000/pyluba/wiki/user-HTTP-API) and [device](https://github.com/mikey0000/pyluba/wiki/device-HTTP-API))

Platform support
* [Home Assistant](https://github.com/mikey0000/HA-Luba)

## Remote control
If you wish to remote control your luba I have already created code to control luba using a gamepad (ps4/xbox) controller, This allows you to bypass the safety restrictions (including speed) for manual mow amongst other fun things. This includes wheel control. See the joystick code in tests.


With the advent of the discovery of another reverse engineering effort project there is a merge process in progress of the two libraries to here.