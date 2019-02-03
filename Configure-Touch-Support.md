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
- [Importing calibration settings](https://github.com/ImpulseAdventure/GUIslice/wiki/Touch-Calibration-Import)
- [Running the Touch diagnostics](https://github.com/ImpulseAdventure/GUIslice/wiki/Running-Touch-Diagnostics)

