This page details the steps involved in configuring GUIslice to use the touchscreen functionality.

Once the display has been configured correctly to run with GUIslice, there may still be additional configuration required in order to ensure the touchscreen is functioning properly.

With a wide range of displays and touch overlays supported by GUIslice, it is important to first ensure that the correct **touch driver** has been selected (`DRV_TOUCH_*` in the config). Depending on the touch driver selected, there may be different configuration options needed for proper operation.

# Using GUIslice Touch Diagnostic / Calibration
In order to ensure the touchscreen has been configured correctly, three diagnostic sketches have been provided:
- `diag_ard_touch_detect`: Detects pin configuration for simple 4-wire resistive touch displays
- `diag_ard_touch_calib`: Detects touch calibration settings for resistive touch displays
- `diag_ard_touch_test`: Demonstrates operation with current touch calibration settings for all displays

Note that some of the above diagnostic sketches are specific to certain touch display types (eg. resistive) and is not intended to run on other displays.

*It is strongly recommended that users run the diagnostic sketches before attempting to run any other examples using touch support.*

For resistive displays that require touchscreen calibration, the TFT Diagnostic provides the values that can be copied into your config file for accurate touchscreen operation. Note that most example configurations include default calibration parameters, but these defaults will not provide accurate touch handling for all displays.

**NOTE**: The diagnostic sketches are currently in a [test branch](https://github.com/ImpulseAdventure/GUIslice/pull/105) and will be integrated into the main library code shortly.

# Configuring various touch handlers:
- [FT6206 Capacitive Touch](https://github.com/ImpulseAdventure/GUIslice/wiki/Configure-Touch-Support#configuring-ft6206-capacitive-touch-handler)
- [STMPE610 Resistive Touch](https://github.com/ImpulseAdventure/GUIslice/wiki/Configure-Touch-Support#configuring-stmpe610-resistive-touch-handler)
- [XPT2046 Resistive Touch](https://github.com/ImpulseAdventure/GUIslice/wiki/Configure-Touch-Support#configuring-xpt2046-resistive-touch-handler)
- [TFT_eSPI XPT2046 Resistive Touch](https://github.com/ImpulseAdventure/GUIslice/wiki/Configure-Touch-Support#configuring-tft_espi-xpt2046-resistive-touch-handler)
- [4-wire Simple Resistive Touch](https://github.com/ImpulseAdventure/GUIslice/wiki/Configure-Touch-Support#configuring-4-wire-simple-resistive-touch-handler)

# Other touch configuration details:
- [Importing calibration settings](https://github.com/ImpulseAdventure/GUIslice/wiki/Configure-Touch-Support#importing-calibration-settings-from-other-libraries)
- Running the diagnostic sketches - coming soon

***

# Configuring FT6206 Capacitive Touch Handler
- Touch mode selected by: `DRV_TOUCH_FT6206`

The FT6206 provides filtering and direct access to the calculated touch coordinates. No calibration is required.

### Connection from MCU to Touchscreen
With the FT6206 touch driver, the default hardware two-wire I2C interface is always used.

### Configuring touch sensitivity
The FT6206 touch driver only requires one configuration parameter: the touch sensitivity (configured by `ADATOUCH_SENSITIVITY`). In most cases the default setting can be used.

### Testing your display
Run `examples/arduino/diag_ard_touch_test` to assess whether the touch handling is operating correctly.
- Instructions: [Running the Touch Test diagnostic](https://github.com/ImpulseAdventure/GUIslice/wiki/Running-Touch-Diagnostics#touch-testing)


***

# Configuring STMPE610 Resistive Touch Handler
- Touch mode selected by: `DRV_TOUCH_STMPE610`

The STMPE610 provides filtering and easy access to the raw touch readings. The software then is responsible for performing a remapping between the raw analog read values and the corresponding display coordinates.

### Connection from MCU to Touchscreen
With the STMPE610 touch driver, there are three supported modes of connectivity:
- Hardware I2C interface: `ADATOUCH_I2C_HW 1`
  - The I2C address is configured by `ADATOUCH_I2C_ADDR`
- Hardware SPI interface: `ADATOUCH_SPI_HW 1`
- Software SPI interface: `ADATOUCH_SPI_SW 1`
  - This particular mode has not been tested thoroughly.
  - It requires some additional configuration to define which pins should be used for the software SPI interface:
  - `ADATOUCH_PIN_CS`
  - `ADATOUCH_PIN_SDI`
  - `ADATOUCH_PIN_SDO`
  - `ADATOUCH_PIN_SCK`

### Calibration
The STMPE610 uses calibration settings that are specific to your display, described in the following configuration parameters:
- `ADATOUCH_X_MIN`
- `ADATOUCH_X_MAX`
- `ADATOUCH_Y_MIN`
- `ADATOUCH_Y_MAX`

In order to determine these calibration settings, please run the `examples/arduino/diag_ard_touch_calib` sketch.
- Instructions: [Running the Touch Calibration diagnostic](https://github.com/ImpulseAdventure/GUIslice/wiki/Running-Touch-Diagnostics#touch-calibration)


### Configuring touch sensitivity
The touch sensitivity can be defined by the following parameters. In most cases the default setting can be used.
- `ADATOUCH_PRESS_MIN`
- `ADATOUCH_PRESS_MAX`

### Testing your display
Run `examples/arduino/diag_ard_touch_test` to assess whether the touch handling is operating correctly.
- Instructions: [Running the Touch Test diagnostic](https://github.com/ImpulseAdventure/GUIslice/wiki/Running-Touch-Diagnostics#touch-testing)


***

# Configuring XPT2046 Resistive Touch Handler

- For Arduino users:
  - Touch mode selected by: `DRV_TOUCH_XPT2046_PS`
  - Library used: `XPT2046_TouchScreen.h` from **[PaulStoffregen/XPT2046_Touchscreen](https://github.com/PaulStoffregen/XPT2046_Touchscreen)**

- For STM32 users:
  - Touch mode selected by: `DRV_TOUCH_XPT2046_STM`
  - Library used: `XPT2046_Touch.h` from **[rogerclarkmelbourne/Arduino_STM32](https://github.com/rogerclarkmelbourne/Arduino_STM32)**

The XPT2046 provides filtering and easy access to the raw touch readings. The software then is responsible for performing a remapping between the raw analog read values and the corresponding display coordinates.

### Connection from MCU to Touchscreen
With the XPT2046 touch driver, connectivity is provided via the SPI interface.

For STM32 users:
- On some devices (such as STM32), multiple hardware SPI interfaces may be available. In order to maximize compatibility, the SPI interface can be selected via the `XPT2046_DEFINE_DPICLASS` setting (documentation coming soon).

To configure the hardware SPI interface:
- `XPT2046_CS`: Selects the chip-select pin

### Calibration
The XPT2046 uses calibration settings that are specific to your display, described in the following configuration parameters:
- `ADATOUCH_X_MIN`
- `ADATOUCH_X_MAX`
- `ADATOUCH_Y_MIN`
- `ADATOUCH_Y_MAX`

In order to determine these calibration settings, please run the `examples/arduino/diag_ard_touch_calib` sketch.
- Instructions: [Running the Touch Calibration diagnostic](https://github.com/ImpulseAdventure/GUIslice/wiki/Running-Touch-Diagnostics#touch-calibration)

### Configuring touch sensitivity
The touch sensitivity can be defined by the following parameters. In most cases the default setting can be used.
- `ADATOUCH_PRESS_MIN`
- `ADATOUCH_PRESS_MAX`

### Testing your display
Run `examples/arduino/diag_ard_touch_test` to assess whether the touch handling is operating correctly.
- Instructions: [Running the Touch Test diagnostic](https://github.com/ImpulseAdventure/GUIslice/wiki/Running-Touch-Diagnostics#touch-testing)

***

# Configuring TFT_eSPI XPT2046 Resistive Touch Handler
- Touch mode selected by: `DRV_TOUCH_TFT_ESPI`
- Library used: `TFT_eSPI` from **[Bodmer/TFT_eSPI](https://github.com/Bodmer/TFT_eSPI)**

The TFT_eSPI's XPT2046 library provides filtering and easy access to the raw touch readings. The software then is responsible for performing a remapping between the raw analog read values and the corresponding display coordinates.

### Connection from MCU to Touchscreen
With the XPT2046 touch driver, connectivity is provided via the SPI interface.

On some devices (such as STM32), multiple hardware SPI interfaces may be available. In order to maximize compatibility, the SPI interface can be selected via the `XPT2046_DEFINE_DPICLASS` setting (documentation coming soon).

To configure the hardware SPI interface:
- TFT_eSPI's User_Setup: `TOUCH_CS`: Selects the chip-select pin

### Calibration
The TFT_eSPI XPT2046 uses calibration settings that are specific to your display, defined in the following configuration parameters:
- `TFT_ESPI_TOUCH_CALIB`: Calibration parameter output by TFT_eSPI's calibration utility

### Testing your display
Run `examples/arduino/diag_ard_touch_test` to assess whether the touch handling is operating correctly.
- Instructions: [Running the Touch Test diagnostic](https://github.com/ImpulseAdventure/GUIslice/wiki/Running-Touch-Diagnostics#touch-testing)

***

# Configuring 4-wire Simple Resistive Touch Handler
- Touch mode selected by: `DRV_TOUCH_SIMPLE`

The 4-wire simple mode is intended for cheap TFT displays that have a 4-wire resistive touch overlay but no touch driver chip (like the STMPE610). To sample the raw touch readings the MCU (eg. Arduino) is responsible for driving certain voltages across 2 of the 4 pins and then performing an analog read of the remaining 2 pins. The software is also responsible for performing a remapping between the raw analog read values and the corresponding display coordinates.

### Connection from MCU to Touchscreen
For the purposes of the touch interface, 4 additional pins are required between the MCU and the touchscreen overlay. Two of these pins must support analog read capability, whereas the other two can be digital IOs.

The pin connectivity is defined by the following configuration:
- `ADATOUCH_PIN_YP`: Defines the **Y+** pin, which must be an analog-capable pin (eg. A1)
- `ADATOUCH_PIN_XM`: Defines the **X-** pin, which must be an analog-capable pin (eg. A2)
- `ADATOUCH_PIN_YM`: Defines the **Y-** pin, which can be a digital pin (eg. 7)
- `ADATOUCH_PIN_XP`: Defines the **X+** pin, which can be a digital pin (eg. 6)
- `ADATOUCH_RX`: Defines the **rxplate**, which is the measure of the resistance between the **X+** and **X-** pins (default of `300` is usually OK)

In order to detect these pin settings (on Arduino), please run the `examples/arduino/diag_ard_touch_detect` sketch.
- Instructions: [Running the Touch Pin Detection diagnostic](https://github.com/ImpulseAdventure/GUIslice/wiki/Running-Touch-Diagnostics#touch-pin-detection)

### Calibration
The 4-wire mode uses calibration settings that are specific to your display, described in the following configuration parameters:
- `ADATOUCH_X_MIN`
- `ADATOUCH_X_MAX`
- `ADATOUCH_Y_MIN`
- `ADATOUCH_Y_MAX`

In order to determine these calibration settings, please run the `examples/arduino/diag_ard_touch_calib` sketch.
- Instructions: [Running the Touch Calibration diagnostic](https://github.com/ImpulseAdventure/GUIslice/wiki/Running-Touch-Diagnostics#touch-calibration)


### Configuring touch sensitivity
The touch sensitivity can be defined by the following parameters. In most cases the default setting can be used.
- `ADATOUCH_PRESS_MIN`
- `ADATOUCH_PRESS_MAX`

### Testing your display
Run `examples/arduino/diag_ard_touch_test` to assess whether the touch handling is operating correctly.
- Instructions: [Running the Touch Test diagnostic](https://github.com/ImpulseAdventure/GUIslice/wiki/Running-Touch-Diagnostics#touch-testing)


# Importing calibration settings from other libraries
It is strongly recommended that the GUIslice calibration sketch (`/examples/arduino/diag_ard_touch_calib`) is run on your display to generate the necessary calibration settings for resistive touch displays. However, it is also possible to import settings output from other library calibration sketches:


### mcufriend_kbv calibration
The [mcufriend_kbv](https://github.com/prenticedavid/MCUFRIEND_kbv) library includes a calibration sketch: [TouchScreen_Calibr_native](https://github.com/prenticedavid/MCUFRIEND_kbv/blob/master/examples/TouchScreen_Calibr_native/TouchScreen_Calibr_native.ino). From the output, one will see `TS_LEFT`, `TS_RT`, `TS_TOP`, `TS_BOT` values. These can be assigned to the GUIslice config settings shown below:
- `#define ADATOUCH_X_MIN` {TS_LEFT value}
- `#define ADATOUCH_Y_MIN` {TS_TOP value}
- `#define ADATOUCH_X_MAX` {TS_RT value}
- `#define ADATOUCH_Y_MAX` {TS_BOT value}

### Adafruit-GFX calibration
Displays such as the Adafruit 2.8" resistive TFT require calibration. Adafruit has described this calibration on their [Touchscreen paint demo documentation page](https://learn.adafruit.com/adafruit-2-8-tft-touch-shield-v2/resistive-touchscreen-paint-demo).

The Adafruit calibration settings can be assigned to the GUIslice config settings shown below: 
- `#define ADATOUCH_X_MIN` {TS_MINX value}
- `#define ADATOUCH_Y_MIN` {TS_MINY value}
- `#define ADATOUCH_X_MAX` {TS_MAXX value}
- `#define ADATOUCH_Y_MAX` {TS_MAXY value}