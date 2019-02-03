[Overview](https://github.com/ImpulseAdventure/GUIslice/wiki) > [Configuring GUIslice](https://github.com/ImpulseAdventure/GUIslice/wiki/Configuring-GUIslice) >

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
- [FT6206 Capacitive Touch](https://github.com/ImpulseAdventure/GUIslice/wiki/Configuring-Touch-for-FT6206)
- [STMPE610 Resistive Touch](https://github.com/ImpulseAdventure/GUIslice/wiki/Configuring-Touch-for-STMPE610)
- [XPT2046 Resistive Touch](https://github.com/ImpulseAdventure/GUIslice/wiki/Configuring-Touch-for-XPT2046)
- [TFT_eSPI XPT2046 Resistive Touch](https://github.com/ImpulseAdventure/GUIslice/wiki/Configuring-Touch-for-XPT2046-(TFT_eSPI))
- [4-wire Simple Resistive Touch](https://github.com/ImpulseAdventure/GUIslice/wiki/Configuring-Touch-for-4-wire)

# Other touch configuration details:
- [Importing calibration settings](https://github.com/ImpulseAdventure/GUIslice/wiki/Configure-Touch-Support#importing-calibration-settings-from-other-libraries)
- [Running the Touch diagnostics](https://github.com/ImpulseAdventure/GUIslice/wiki/Running-Touch-Diagnostics)

# Importing calibration settings from other libraries
It is strongly recommended that the GUIslice calibration sketch (`/examples/arduino/diag_ard_touch_calib`) is run on your display to generate the necessary calibration settings for resistive touch displays. However, it is also possible to import settings output from other library calibration sketches:


## mcufriend_kbv calibration
The [mcufriend_kbv](https://github.com/prenticedavid/MCUFRIEND_kbv) library includes a calibration sketch: [TouchScreen_Calibr_native](https://github.com/prenticedavid/MCUFRIEND_kbv/blob/master/examples/TouchScreen_Calibr_native/TouchScreen_Calibr_native.ino). To load this utility, ensure the Arduino IDE serial monitor is connected, select **File → Examples → MCUFRIEND_kbv → TouchScreen_Calibr_native** and then Upload.

There are two parts of the output: the detected pin configuration and the calibration settings.

![image](https://user-images.githubusercontent.com/8510097/52174371-90fa6100-2747-11e9-91a0-bc9430958dc9.png)

...

![image](https://user-images.githubusercontent.com/8510097/52174167-057fd080-2745-11e9-9b4e-6b495c3f91c5.png)

### Pin settings
Take note of the `XP`, `XM`, `YM`, `YP` pin values.
- In this example, they are `6`, `A2`, `A1` and `7` respectively.
- Place these values into the corresponding `ADATOUCH_PIN_*`settings in your GUIslice config file:
- ![image](https://user-images.githubusercontent.com/8510097/52174197-77581a00-2745-11e9-8088-f34d0d8679d9.png)

### Calibration settings
In the output, take note of the `TS_LEFT`, `TS_RT`, `TS_TOP`, `TS_BOT` values.
- Place these values into  These can be assigned to the GUIslice config settings shown below:
- `#define ADATOUCH_X_MIN` {TS_LEFT value}
- `#define ADATOUCH_Y_MIN` {TS_TOP value}
- `#define ADATOUCH_X_MAX` {TS_RT value}
- `#define ADATOUCH_Y_MAX` {TS_BOT value}
- Using the example above, we would record the following into your GUIslice config file. Pay special attention to the order of these settings as they differ from the order shown in the MCUFRIEND output.
- ![image](https://user-images.githubusercontent.com/8510097/52174250-154be480-2746-11e9-976d-05e3ec2c28d5.png)

## Adafruit-GFX calibration
Displays such as the Adafruit 2.8" resistive TFT require calibration. Adafruit has described this calibration on their [Touchscreen paint demo documentation page](https://learn.adafruit.com/adafruit-2-8-tft-touch-shield-v2/resistive-touchscreen-paint-demo).

The Adafruit calibration settings can be assigned to the GUIslice config settings shown below: 
- `#define ADATOUCH_X_MIN` {TS_MINX value}
- `#define ADATOUCH_Y_MIN` {TS_MINY value}
- `#define ADATOUCH_X_MAX` {TS_MAXX value}
- `#define ADATOUCH_Y_MAX` {TS_MAXY value}