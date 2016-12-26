= Configuring GUIslice_config.h =
There a number of settings that must be configured in order for GUIslice to access your display hardware. All user-configurable settings are located in the <code>GUIslice_config.h</code>. Modify a copy of this config file within your project or sketch folder.

== Config graphics library ==
The graphics library provides an interface for user code to the underlying graphics hardware. Some graphics libraries include advanced drawing capabilities while others are just wrappers to other hardware-specific libraries.
In the config file, only one <code>DRV_DISP_*</code> should be defined. The following graphics libraries are supported:
* <code>#define DRV_DISP_SDL1</code>
** ''Intended for Raspberry Pi / LINUX'': This enables GUIslice to use the [https://www.libsdl.org/download-1.2.php SDL1.2] graphics library. This option is best suited for framebuffer-based displays.
** SDL1.2 must be installed. See [http://www.impulseadventure.com/elec/rpi-install-sdl.html Installing SDL]. Typically involves the following:
*** sudo apt-get install libsdl1.2-dev
*** sudo apt-get install libsdl-ttf2.0-dev
* <code>#define DRV_DISP_SDL2</code>
** ''Intended for Raspberry Pi / LINUX'': This enables GUIslice to use the [https://www.libsdl.org/download-2.0.php SDL2.0] graphics library. This option is best suited for enabling hardware acceleration but may require using a framebuffer mirror (fbcp) to support framebuffer-based displays.
** SDL2.0 must be installed. See [http://www.impulseadventure.com/elec/rpi-install-sdl.html Installing SDL]. Typically involves the following:
*** sudo apt-get install libsdl2-dev
*** sudo apt-get install libsdl2-ttf-dev
** Note that in order to provide hardware accelerated support without Xwindows, it may be necessary to compile SDL2 directly. Walkthrough commands coming soon.

* <code>#define DRV_DISP_ADAGFX</code>
** ''Intended for Arduino'': This enables GUIslice to use the [https://learn.adafruit.com/adafruit-gfx-graphics-library/overview Adafruit-GFX] graphics library. Note that the Adafruit-GFX library is a wrapper around a number of other display hardware libraries (specified by <code>DRV_DISP_ADAGFX_*</code>)

== Config display hardware ==
Depending on the display hardware (TFT, LCD, OLED, etc.) connected, you may need to specify the additional settings or library options to match the display driver chip on the board. 

=== Configuring display hardware for SDL ===
In order to use SDL, a number of LINUX device settings must be configured. A typical setup would include all of the following:
* <code>#define GSLC_DEV_FB "/dev/fb1"</code>
** This defines the framebuffer that SDL will be writing into. Typically set to <code>fb1</code> but could also be <code>fb0</code>. Most framebuffer-based displays (such as ''PiTFT'') work with <code>fb1</code>.
* <code>#define GSLC_DEV_TOUCH "/dev/input/touchscreen"</code>
** This defines the touch input device that SDL uses. Note that more reliable touchscreen tracking may be possible when using an external touch driver such as ''tslib'' instead of ''SDL'' (see below).
* <code>#define DRV_SDL_FIX_START</code>
** Unfortunately, the ''SDL1.2'' library has a bug/sensitivity in how it handles programs "cleaning up" after themselves. If a program aborts without cleaning up nicely first, the graphics display may appear to be hung. GUIslice provides an optional workaround (enabled by <code>#define DRV_SDL_FIX_START</code>) that attempts to unlock any cases where SDL didn't clean up the terminal from the previous execution.

=== Configuring display hardware for Adafruit-GFX ===
The specific display hardware must be selected to match the onboard driver chip. The currently supported hardware libraries are:
* <code>#define DRV_DISP_ADAGFX_ILI9341</code>
** GUIslice uses Adafruit-ILI9341 library to access a display using the ILI9341 driver chip. You can either install "Adafruit ILI9341" directly from the Arduino IDE Library Manager or download from [https://github.com/adafruit/Adafruit_ILI9341 Github].
* <code>#define DRV_DISP_ADAGFX_SSD1306</code>
** GUIslice uses Adafruit-SSD1306 library to access a display using the SSD1306 driver chip. You can either install "Adafruit SSD1306" directly from the Arduino IDE Library Manager or download from [https://github.com/adafruit/Adafruit_SSD1306 Github].

See the table below for the appropriate <code>DRV_DISP_ADAGFX_*</code> line to define.

In addition to the graphics chip selection, the physical pin connections must be selected to match the breakout board / shield. These are specified by <code>#define ADAGFX_PIN_*</code>. ...

Support for an external SPI-based SD card reader is enabled by <code>#define ADAGFX_SD_EN 1</code>. Note that inclusion of the SD card support consumes considerable flash and SRAM memory which may make it unsuitable for smaller Arduino CPUs (should work fine on ATmega2560, for example).


== Config touch hardware ==
A touchscreen display often incorporates a separate graphics driver chip from the touchscreen chip. Some touch driver chips support resistive displays while others support capacitive displays. If the display does not include touch support, it is possible to run GUIslice with no touch driver. Touch libraries are specified by uncommenting a single <code>DRV_TOUCH_*</code> in the config file. It is important to select the mode that matches the touch driver chip on the board. At this time, the following touch driver modes are supported for Arduino:
* <code>#define DRV_TOUCH_NONE</code>
** GUIslice does not enable touchscreen functionality
* <code>#define DRV_TOUCH_ADA_STMPE610</code>
** GUIslice uses Adafruit-STMPE610 library to access the touch input using the STMPE610 driver chip. You can either install "Adafruit STMPE610" directly from the Arduino IDE Library Manager or download from [https://github.com/adafruit/Adafruit_STMPE610 Github].
* <code>#define DRV_TOUCH_ADA_FT6206</code>
** GUIslice uses Adafruit-FT6206 library to access the touch input using the FT6206 driver chip. You can either install "Adafruit FT6206" directly from the Arduino IDE Library Manager or download from [https://github.com/adafruit/Adafruit_FT6206_Library Github].

=== Configuring touch hardware for SDL ===
* <code>#define DRV_TOUCH_IN_DISP</code>
** ...

=== Configuring touch hardware for Adafruit STMPE610 ===
Uncomment one of the following:
* <code>#define ADATOUCH_I2C_HW</code>: Use I2C hardware interface.
** Specify the I2C address with <code>#define ADATOUCH_I2C_ADDR 0x41</code> (change 0x41 to match your device)
* <code>#define ADATOUCH_SPI_HW</code>: TODO - Use SPI hardware interface
* <code>#define ADATOUCH_SPI_SW</code>: TODO - Use SPI software interface

== General Configuration ==
A few configuration options are common to all graphics modes. ...
* <code>#define GSLC_LOCAL_STR 1</code>
* <code>#define GSLC_LOCAL_STR_LEN 20</code>
* <code>#define GSLC_BMP_TRANS_EN 1</code>
* <code>#define GSLC_BMP_TRANS_RGB 0xFF,0x00 0xFF</code>

= Display hardware drivers =
When interfacing with an external display, it is important to know what graphics controller IC (or driver chip) is used by the breakout board or shield. Here are a few examples:

{|
| Driver Chip || Display hardware lib<br />Config #define || Devices || Supported by GUIslice? || Tested?
|-
| ILI9341 || <code>DRV_DISP_ADAGFX_ILI9341</code>
| * [https://www.adafruit.com/product/1651 <nowiki>2.8"</nowiki> TFT Touch Shield (Resistive)] <br />
* [https://www.adafruit.com/products/2298 PiTFT <nowiki>2.8"</nowiki> TFT 320x240 (Resistive)] <br />
* [https://www.adafruit.com/products/1983 PiTFT <nowiki>2.8"</nowiki> TFT 320x240 (Capacitive)] <br />
* [https://www.adafruit.com/products/1480 <nowiki>2.8"</nowiki> TFT LCD breakout]<br />
* <nowiki>2.4"</nowiki> SPI TFT 240x320
| Yes || Yes
|-
| SSD1306  || <code>DRV_DISP_ADAGFX_SSD1306</code>
| * [https://www.adafruit.com/products/326 Monochrome <nowiki>0.96"</nowiki> 128x64 OLED]<br />
* [https://www.adafruit.com/products/661 Monochrome <nowiki>0.96"</nowiki> 128x32 OLED]
| Soon  || No
|-
| PCD8544 || ?
| * [https://www.adafruit.com/products/338 Nokia 5110 LCD]
| ? || No
|-
| ST7735S || ?
| * [https://www.adafruit.com/products/358 <nowiki>1.8"</nowiki> TFT128x160 TFT LCD]<br />
* <nowiki>1.44"</nowiki> 128x128 SPI TFT LCD
| ? || No
|}
