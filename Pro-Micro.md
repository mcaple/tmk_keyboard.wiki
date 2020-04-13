# Solder bridge J1
**It should be bridged for 5V Pro Micro.**

Without the solder bridge cheap Pro Micro spit out only 4.6V instead of 5V at both VCC and RAW pin in my test. This is due to forward voltage drop of protection diode D2 in schematic below. The low voltage may cause something wrong with old power hog keyboard.

**Cheap Pro Micros clones come without the bridge** unfortunately, I believe it is just laziness or ignorance of its manufacturers or vendors. **Make solder bridge on J1 immediately withoug asking questions** if you don't want to check schematics or voltage with mulitimeter yourself.

**Use VCC pin to power 5V onto keyboard**, do not use RAW pin. RAW pin still gives the low voltage even with the solder bridge.

Legitimate [SparkFun Pro Micro](https://www.sparkfun.com/products/12640) doesn't have this problem. It is good and SparkFun is reliable but PJRC Teensy 2.0 is still preferable and easy to program for beginners.

![](https://cdn.sparkfun.com//assets/parts/9/3/2/6/12640-02a.jpg)


# Schematic
![](https://i.imgur.com/hXHxz8X.png)


# Pinout
![](https://i.imgur.com/QtLjX01.png)


# Bootloader
## SparkFun Pro Micro Caterina
https://github.com/sparkfun/Arduino_Boards/tree/master/sparkfun/avr/bootloaders/caterina

## Arduino Leonardo Caterina
https://github.com/arduino/ArduinoCore-avr/tree/master/bootloaders/caterina