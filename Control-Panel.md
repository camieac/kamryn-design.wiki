# Introduction

The Control Panel prototype is based on a M5Stack Basic development board.
- M5Stack Basic
- M5 Stack Lipo Bottom

A USB charger is used a primary power supply, with the LiPo battery acting as reserve, if charger fails.

On first boot, a configuration wizard will help the user connect to a WiFi network.
The user can then add sensors to the network, ideally without too much configuration, but this needs to be investigated.

Sensors will communicate over WiFi with the control panel, sending updates periodically.
The control panel will be responsible for ensuring each sensor sends a message within the defined range.
If the sensor value is sent to an unexpected value, and the system is armed, INTRUDER!
If a sensor stops reporting consistently, WE DON'T KNOW IF THERE'S AN INTRUDER, WARNING!

