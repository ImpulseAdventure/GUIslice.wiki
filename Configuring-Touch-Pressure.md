# Configuring ADATOUCH_PRESS Values

Most of the resistive touch controllers return a "pressure" reading. This pressure reading is used to determine whether a valid touch was made on the display. In many case, a display may return a noisy low touch value even though nothing was touching the resistive overlay. Therefore, we need to specify a minimum value that reflects a real touch event.

Configuration values relating to touch pressure values:
- `ADATOUCH_PRESS_MIN`
- `ADATOUCH_PRESS_MAX`

A future diagnostic sketch will be provided to estimate good values for the above. The default values in the config files will work for most people. However, one can adjust the values based on the result of the `diag_ard_touch_calib` sketch as follows:
- MIN should be less than the smallest Z value reported during calibration
- MAX should be more than the largest Z value reported during calibration
