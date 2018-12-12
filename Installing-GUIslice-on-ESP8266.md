Return to: [GUIslice Overview](https://github.com/ImpulseAdventure/GUIslice/wiki)

**NOTE: This guide will be rewritten shortly**

In general, running GUIslice on an ESP8266 / NodeMCU can be done in the same way as for [Installing GUIslice on Arduino](https://github.com/ImpulseAdventure/GUIslice/wiki/Installing-GUIslice-on-Arduino) with a couple exceptions:
- It is recommended that users select '''TFT_eSPI''' (instead of '''Adafruit-GFX''') for greatly improved performance. This can be enabled by selecting <code>GSLC_DRV_TFT_ESPI</code> in the <code>GUIslice_config_ard.h</code>
- RAM constraints are less of a problem on the ESP8266 platform versus other Arduino devices. Therefore, the simpler <code>/arduino</code> examples can be used. Note that the Flash-optimized examples (under <code>/arduino_min</code>) appear to have some incompatibility issues with ESP8266 at this time.