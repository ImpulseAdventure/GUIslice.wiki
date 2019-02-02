Return to: [GUIslice Overview](https://github.com/ImpulseAdventure/GUIslice/wiki)

In general, running GUIslice on an **ESP8266** (NodeMCU) / **ESP32** can be done in the same way as for [Installing GUIslice on Arduino](https://github.com/ImpulseAdventure/GUIslice/wiki/Installing-GUIslice-on-Arduino) with a couple additional notes:
- The **TFT_eSPI** library should be installed.
- When configuring, it is recommended that users select **TFT_eSPI** (instead of **Adafruit-GFX**) as the graphics driver for greatly improved performance. This is done by default in the example configurations: `configs/esp-tftespi-*`.
- RAM constraints are less of a problem on the ESP8266 platform versus other Arduino devices. Therefore, the simpler examples in `examples/arduino` can be used. Note that the Flash-optimized examples (under `examples/arduino_min`) may have some incompatibility issues with ESP8266 at this time.