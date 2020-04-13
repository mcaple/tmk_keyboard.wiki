Solder bridge J1
================
**It should be bridged for 5V Pro Micro.**

Without the solder bridge cheap Pro Micro spit out only 4.6V instead of 5V at both VCC and RAW pin in my test. This is due to forward voltage drop of protection diode D2 in schematic below. The low voltage may cause something wrong with old power hog keyboard.

**Cheap Pro Micros clones come without the bridge** unfortunately, I believe it is just laziness or ignorance of its manufacturers or vendors. **Make solder bridge on J1 immediately withoug asking questions** if you don't want to check schematics or voltage with mulitimeter yourself.

**Use VCC pin to power 5V onto keyboard**, do not use RAW pin. RAW pin still gives the low voltage even with the solder bridge.

Legitimate [SparkFun Pro Micro](https://www.sparkfun.com/products/12640) doesn't have this problem. It is good and SparkFun is reliable but PJRC Teensy 2.0 is still preferable and easy to program for beginners.

![](https://cdn.sparkfun.com//assets/parts/9/3/2/6/12640-02a.jpg)


Schematic
=========
![](https://i.imgur.com/hXHxz8X.png)

Note that you can't get direct 5V from USB on RAW pin.

RAW pin is used when you need to give external power. You don't need that for keyboards anyway.



Pinout
======
![](https://i.imgur.com/QtLjX01.png)


Bootloader
==========
It seems that some have SparkFun bootloader and others have Arduino one.

## SparkFun Pro Micro Caterina
Press reset button **twice** in quick successsion to enter bootloader mode which remains for only 8 seconds. Then you have to start flash tool **within 8 seconds** to program firmware into Pro Micro.

https://cdn.sparkfun.com/datasheets/Dev/Arduino/Boards/32U4Note.pdf

### Source Code
https://github.com/sparkfun/Arduino_Boards/tree/master/sparkfun/avr/bootloaders/caterina

## Arduino Leonardo Caterina
Press reset button to enter bootloader mode which remains for only 8 seconds. Then you have to start flash tool **within 8 seconds** to program firmware into Pro Micro.

### Source Code
https://github.com/arduino/ArduinoCore-avr/tree/master/bootloaders/caterina


# How to program
## Avrdude
Reset to start bootloader and then run command like below.

`avrdude -patmega32u4 -cavr109 -b57600 -Uflash:w:blahblah.hex -P/dev/ttyACM1`

Change hex file and device file part depeding on your environment.


USB VID/PID
===========

| Device | VID | PID |
|-|-|-|
| SparkFun Pro Micro/5V Bootloader   | 1b4f | 9205 |
| SparkFun Pro Micro/5V Sketch       | 1b4f | 9206 |
| SparkFun Pro Micro/3.3V Bootloader | 1b4f | 9203 |
| SparkFun Pro Micro/3.3V Sketch     | 1b4f | 9204 |
| Arduino Leonardo Bootloader        | 2341 | 0036 |
| Arduino Leonardo Sketch            | 2341 | 8036 |

## udev Rules  on Linux
On Linux like ubuntu you will have to place this setting on /etc/udev/rules.d to prevent ModemManager from doing weirdness with Pro Micro.

```
# SparkFun Pro Micro USB
# http://wiki.bauwe.nl/Arduino/ProMicro
# https://forum.sparkfun.com/viewtopic.php?t=38582
# ID_MM_DEVICE_IGNORE doesn't work, ID_MM_PORT_IGNORE does a job instead for some reason 2020-03-23
# 3.3V Pro Micro bootloader
ATTRS{idVendor}=="1b4f", ATTRS{idProduct}=="9203", ENV{ID_MM_DEVICE_IGNORE}="1", ENV{ID_MM_PORT_IGNORE}="1"
# 3.3V Pro Micro sketch
ATTRS{idVendor}=="1b4f", ATTRS{idProduct}=="9204", ENV{ID_MM_DEVICE_IGNORE}="1", ENV{ID_MM_PORT_IGNORE}="1"
# 5V Pro Micro bootloader
ATTRS{idVendor}=="1b4f", ATTRS{idProduct}=="9205", ENV{ID_MM_DEVICE_IGNORE}="1", ENV{ID_MM_PORT_IGNORE}="1"
# 5V Pro Micro sketch
ATTRS{idVendor}=="1b4f", ATTRS{idProduct}=="9206", ENV{ID_MM_DEVICE_IGNORE}="1", ENV{ID_MM_PORT_IGNORE}="1"



# Arduino Leonardo bootloader(ACM)
ATTRS{idVendor}=="2341", ATTRS{idProduct}=="0036", ENV{ID_MM_DEVICE_IGNORE}="1", ENV{ID_MM_PORT_IGNORE}="1"
# Arduino Leonardo sketch serial port(ACM)
ATTRS{idVendor}=="2341", ATTRS{idProduct}=="8036", ENV{ID_MM_DEVICE_IGNORE}="1", ENV{ID_MM_PORT_IGNORE}="1"
```


Troubles
========
## Northgate Omnikey 102 and RT101+ with PS/2 Converter
With the keyboards [the conveter doesn't work on Pro Micro](https://geekhack.org/index.php?topic=14618.msg2878689#msg2878689) sometimes when plugin. To recover from this requires trying reset and replug several/many times. [Solder bridge on J1 solved](https://geekhack.org/index.php?topic=14618.msg2888239#msg2888239) the issue magically.

[This issue doesn't happen on Teensy](https://geekhack.org/index.php?topic=14618.msg2878689#msg2878689), which gives USB 5V directly through VCC pin.


