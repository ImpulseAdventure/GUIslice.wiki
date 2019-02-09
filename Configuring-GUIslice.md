[Overview](https://github.com/ImpulseAdventure/GUIslice/wiki) >

There a number of settings that must be configured in order for GUIslice to access your display hardware. While reasonable defaults have been provided, a number of settings may need to be customized to match your hardware and desired feature set.

## Identify your Display!
### Using a Shield?
The first step is to determine what display & touch hardware you are using with GUIslice. By far the easiest type of devices are **shields** (sometimes called **hats**), which are displays that connect directly to the MCU/processor board. The advantage is that no additional wiring is needed, making them should be plug-and-play!

If you are using a shield, please identify the corresponding **Example Config** file in the [Common Display table](https://github.com/ImpulseAdventure/GUIslice/wiki/Configuring-GUIslice/_edit#table-of-common-displays) table below.

### Using a Breakout Board?
While Shields are very convenient, a more common display type is the **breakout board**. This is simply a display module with headers that you must manually connect/wire to your MCU/processor board. Some additional configuration is required for breakout boards as we need to instruct GUIslice what pins were used when wiring to your display.

If you are using a breakout board, please identify the corresponding **Example Config** file from the closest match in the [Common Display table](https://github.com/ImpulseAdventure/GUIslice/wiki/Configuring-GUIslice/_edit#table-of-common-displays) below.

## Table of Common Displays

This page lists out a number of display shields and breakout boards, along with the corresponding Example Config file for GUIslice:
- [GUIslice TFT/OLED Display Table](https://github.com/ImpulseAdventure/GUIslice/wiki/Display-Config-Table)

## Configuration Guides

Now that we have identified the appropriate display & touch controller, we are ready to configure GUIslice to use it.

Please refer to the detailed configuration guide for each device family:
- [Configuring GUIslice for Arduino / AVR / ATmega](https://github.com/ImpulseAdventure/GUIslice/wiki/Configure-GUIslice-for-Arduino)
- [Configuring GUIslice for M5stack](https://github.com/ImpulseAdventure/GUIslice/wiki/Configure-GUIslice-for-M5stack)
- [Configuring GUIslice for ESP8266 / ESP32](https://github.com/ImpulseAdventure/GUIslice/wiki/Configure-GUIslice-for-ESP8266-&-ESP32)
- [Configuring GUIslice for ARM Cortex M0 / M3 / M4 / M4F, nRF52](https://github.com/ImpulseAdventure/GUIslice/wiki/Configure-GUIslice-for-ARM-Cortex) - *Updates in progress*
- [Configuring GUIslice for STM32](https://github.com/ImpulseAdventure/GUIslice/wiki/Configure-GUIslice-for-STM32) *Currently in progress*
- Configuring GUIslice for Raspberry Pi / LINUX / VM- *Currently in progress*

For touch displays, please refer to:
- [Configuring Touch Support](https://github.com/ImpulseAdventure/GUIslice/wiki/Configure-Touch-Support)

For detailed information regarding the various configuration options within the confile file:
- [Config Mode Details](https://github.com/ImpulseAdventure/GUIslice/wiki/Config-Mode-Details)