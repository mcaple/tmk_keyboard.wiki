Welcome to the tmk_keyboard wiki!

# Build firmware
Read this first.
- https://github.com/tmk/tmk_keyboard/blob/master/tmk_core/doc/build.md
- https://github.com/tmk/tmk_keyboard/blob/master/tmk_core/doc/build.md#build-firmware

## Build on Windows
- [[Bash On Ubuntu On Windows10]]
- [[Build firmware on VirtualBox]]


# Flash firmware
## Atmel FLIP for Windows
- http://www.atmel.com/tools/FLIP.aspx
- https://github.com/tmk/tmk_keyboard/blob/master/tmk_core/doc/build.md#flip-gui-tutorial

## dfu-programmer for Windows, Mac and Linux
- http://dfu-programmer.github.io/

To flash firmware run these lines.
```
$ dfu-programmer <controller> erase --force
$ dfu-programmer <controller> flash <your_firmware.hex>
$ dfu-programmer <controller> reset
```
`<controller>` part will be **atmega32u4**(for HHKB Alt Controllers) or **atmega32u2**(for Converters). See manual of the command for the detail. On Linux and Mac OSX you will need proper permission to program a microcontroller and you can use [`sudo`](https://github.com/tmk/tmk_keyboard/wiki/FAQ-Build#cant-program-on-linux-and-mac) command for this purpose probably. On Linux you also can configure [udev rules](https://github.com/tmk/tmk_keyboard/wiki/FAQ-Build#linux-udev-rules) to set permission. 




# Keymap Editor
- [Keymap Editor](http://tmk.github.io/tmk_keyboard/editor/index.html) for TMK products


# TMK Products
- [HHKB Alt Controlers](https://geekhack.org/index.php?topic=71517.0)
- [Converters](https://geekhack.org/index.php?topic=72052.0)(USB-USB, PS/2, ADB, NeXT, M0110, IBM4704, SUN, X68K...)
- [Alps64 PCB](https://geekhack.org/index.php?topic=69740.0)(60% keyboard for Alps SKCM/SKCL)


# Debug
## PJRC hid_listen
You can get debug info with this tool.
https://www.pjrc.com/teensy/hid_listen.html

## Magic commands for debug
`Magic` keybind is `LShift + RShift` by default.

- `Magic + H`
Help

- `Migic + V`
Version and build options

- `Magic + D`
General debug print

- `Magic + K`
Keyboard report

- `Magic + X`
Matrix state
