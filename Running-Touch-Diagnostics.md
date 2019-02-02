This page details the steps involved in running the diagnostic touch tests

- Return to [Configuring Touch Support](https://github.com/ImpulseAdventure/GUIslice/wiki/Configure-Touch-Support)

# Diagnostics for Arduino

## Touch Pin Detection
- **Sketch**: `examples/arduino/diag_ard_touch_detect`
- **Purpose**: Detects pin configuration for simple 4-wire resistive touch displays.
- **Output**: Settings used in the `ADATOUCH_PIN_*` configuration values.


## Touch Calibration
- **Sketch**: `examples/arduino/diag_ard_touch_calib`
- **Purpose**: Detects touch calibration settings for resistive touch displays
- **Output**: Settings used in the `ADATOUCH_MIN/MAX_X/Y_*` configuration values. Visual confirmation that the settings are correct for various orientations (rotation values) of the display.

## Touch Testing
- **Sketch**: `examples/arduino/diag_ard_touch_test`
- **Purpose**: Demonstrates operation with current touch calibration settings for all displays

# Diagnostics for LINUX / Raspberry Pi