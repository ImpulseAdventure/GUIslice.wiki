# Overview of GUIslice

Return to: [GUIslice GitHub repository](https://github.com/ImpulseAdventure/GUIslice)

GUIslice is a very lightweight platform-independent GUI designed for embedded displays, from an 8-bit Arduino with 2KB RAM to the Raspberry Pi. The library supports creation of multiple pages of buttons, text, images, checkboxes, sliders and other graphics primitives. New UI / widget types can be created easily. The core GUIslice library is written in pure C.

GUIslice is intended to be used with **Raspberry Pi** and all **Arduino** adaptations (**ATmega**, **STM32duino**, **ESP8266 / NodeMCU**, **ESP32**, **Adafruit Feather M0**, **nRF52**, etc.). In addition to RPI, GUIslice works in other LINUX-based platforms including **BeagleBone Black** and **Virtual Machines (VM)**. The LINUX operation supports framebuffer-based displays without X-windows / X11. Touchscreen controls are supported (both resistive and capacitive), but it is also possible to run on non-touch displays. Keyboard / GPIO / button navigation of the GUI is also available.

A cross-platform desktop GUI application, **GUIslice Builder**, enables GUI skeleton code to be generated with an easy a drag & drop interface.

Arduino users can run GUIslice in a LINUX environment as a simulator.

## Getting Started
- **Support email**: guislice@gmail.com - Please feel free to contact if you have questions
- Installation of GUIslice
  - [Installing on Arduino & compatibles](https://github.com/ImpulseAdventure/GUIslice/wiki/Installing-GUIslice-on-Arduino) (also includes ESP, ARM Cortex and related devices)
  - [Installing on Raspberry Pi](https://github.com/ImpulseAdventure/GUIslice/wiki/Installing-GUIslice-on-Raspberry-Pi)
- [Gallery of Example Programs](https://github.com/ImpulseAdventure/GUIslice/wiki/Gallery-of-Examples)


## Configuring
- [How to Configure GUIslice](https://github.com/ImpulseAdventure/GUIslice/wiki/Configuring-GUIslice)
- [Configuring Touch Support](https://github.com/ImpulseAdventure/GUIslice/wiki/Configure-Touch-Support)
- [Table of TFT / OLED shields & breakout boards](https://github.com/ImpulseAdventure/GUIslice/wiki/Display-Config-Table)

## Writing Code for GUIslice
- [GUIslice Builder](https://github.com/ImpulseAdventure/GUIslice/wiki/GUIslice-Builder) - Auto-generate your GUI layouts here!
- [GUIslice API Command Reference](https://github.com/ImpulseAdventure/GUIslice/wiki/API-Reference)
- [User Guide & FAQ](https://github.com/ImpulseAdventure/GUIslice/wiki/User-Guide) - (OLD, will be revised)
- [Tips & Tricks](https://github.com/ImpulseAdventure/GUIslice/wiki/Tips)
- [Data Structures](https://github.com/ImpulseAdventure/GUIslice/wiki/Developer-Guide)

## Features & Bug Reports
- [Troubleshooting Guide](https://github.com/ImpulseAdventure/GUIslice/wiki/Troubleshooting) - Start here if you encounter a problem
- [Feature requests](https://github.com/ImpulseAdventure/GUIslice/issues?q=is%3Aissue+is%3Aopen+label%3Aenhancement) - Submit your comments or suggestions
- [Bug reports](https://github.com/ImpulseAdventure/GUIslice/issues?q=is%3Aissue+is%3Aopen+label%3Abug) - Report any issues you discover

## GUIslice Development Status
- [Latest Updates & Work in Progress](https://github.com/ImpulseAdventure/GUIslice/issues/85)
- [Release Notes](https://github.com/ImpulseAdventure/GUIslice/releases) for major versions

**Users are welcomed to edit/add to this wiki!**

# Screenshots

[[http://www.impulseadventure.com/elec/images/sdl_menu1.png]]
[[http://www.impulseadventure.com/elec/images/microsdl-ex07.png]]
[[http://www.impulseadventure.com/elec/images/guislice-ex06.png]]
[[http://www.impulseadventure.com/elec/images/guislice-ex08.png]]
[[http://www.impulseadventure.com/elec/images/guislice-ctrl2.png]]