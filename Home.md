Disclaimer: This project is primarily intended for private use. I take no responsibility if the functionality provided here doesn't work as expected. Use at your own risk!

### Requirements
* Arduino Mega 1280/2560 or Arduino Pro Mini 5V/16MHz
* LCD 20x4 (e.g. HD44780) or LCD 16x2
* Two 2-position switches for selecting mode and protocol + two 10K resistors + one potentiometer - only in combination with Arduino Mega
* Two standard analog servos
* One or two video receivers with RSSI output
* Two wireless modules with serial interface (e.g. Wi232, HR.868), one for ground station, one for multicopter
* uBlox GPS module for groundstation - only in combination with Arduino Mega
* HMC5883L compass module for ground station - only in combination with Arduino Mega
* 1.5K + 10K resistor for [voltage divider circuit](http://upload.wikimedia.org/wikipedia/commons/d/db/Resistive_divider.png) (connect V_out to A2, see below)


### Wiring
Arduino Mega (pin-compatible with Arduino Mini):
[High resolution](https://user-images.githubusercontent.com/972581/31016636-c48e4a04-a525-11e7-85d7-594bb78a2ca1.png)

![FPV Tracker schematics](https://user-images.githubusercontent.com/972581/31016636-c48e4a04-a525-11e7-85d7-594bb78a2ca1.png)


### Features
* Two different tracking modes:

1.  RSSI-based tracking: Always tries to increase the receiver's RSSI value by moving the antenna around finding the best direction, indepent from air vehicle and protocol
2.  GPS-based tracking: Always positions the antenna so that it points directly to the mutlicopter providing the highest video link quality. Supported protocols: AeroQuad (v3.2) and Mikrokopter (v2.08) - only in combination with Arduino Mega

* Voltage measurement of ground station's LiPo
* Relevant information (RSSI values, ground station voltage, link status, status messages) displayed on LCD
* Mode and protocol switching on the fly - only in combination with Arduino Mega
* Error detection and correction for AeroQuad protocol - only in combination with Arduino Mega
* Full integration of GPS and compass - no need to worry where and in which direction to place the ground station - only in combination with Arduino Mega


### Credits

* AeroQuad project - I2C/GPS libraries and AeroQuad communication (http://aeroquad.com/)
* C-OSD project - UART setup and Mikrokopter communication (http://www.mylifesucks.de/oss/c-osd/)
* Ghettostation project - GPS tracking algorithm (https://github.com/KipK/Ghettostation)
* Love Electronics (loveelectronics.co.uk) / bildr.org - HMC5883L library (http://bildr.org/2012/02/hmc5883l_arduino/)
* Michael Heck - RSSI tracking algorithm (http://www.michael-heck.net/index.php/fpvmenu/diversity-a-antennentracker)