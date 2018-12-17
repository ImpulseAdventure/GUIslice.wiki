This guide describes the steps to configure the GUIslice library for Arduino and related devices
- **Arduino UNO** (*ATmega328P*)
- **Arduino Pro Mini** (*ATmega328P*)
- **Arduino Mega** (*ATmega2560*)
- ... and many other similar devices

Return to [GUIslice Config Guide](https://github.com/ImpulseAdventure/GUIslice/wiki/Configuring-GUIslice)

# Target Build Environment
For Arduino devices, GUIslice can be built either within the **Arduino IDE** (recommended for most users) or within **PlatformIO**. This guide will describe operation within the Arduino IDE, but please see (*link coming soon*) for the alternate operation within PlatformIO.

# Step 1: Select display and touch driver for your display
As is the case with any library, you must determine exactly which display driver is appropriate for your display. In most cases this should be clearly marked on the product page. Look for:
- **ILI9341**
- **ST7735**
- **SSD1306**
- **HX8357**
- **PCD8544**
- **mcufriend** (support [coming soon](https://github.com/ImpulseAdventure/GUIslice/issues/82))

In the case of the cheaper eBay knock-offs, it can sometimes be more challenging to determine this. This display driver will be later used in GUIslice's `DRV_DISP_*` setting.

Displays that support touch will also advertise a separate driver associated with the capacitive or resistive touch capability. Look for:
- **STMPE610** (resistive)
- **FT6206** (capacitive)
- **XPT2046** (resistive)

This touch driver will be later used in GUIslice's `DRV_TOUCH_*` setting. Note: If no touch support is required, a `DRV_TOUCH_NONE` setting will be used.

# Step 2: Confirm display works with standalone driver examples
Before attempting to run GUIslice, it is essential that the standalone graphics example included in the Adafruit-GFX display library has been configured and runs correctly. If the Adafruit example code doesn't work, GUIslice will not work, so please don't skip this step!

In all cases, the [Adafruit-GFX](https://github.com/adafruit/Adafruit-GFX-Library) base graphics library needs to be installed first.

For example, if you are intending to use an ILI9341-based display, then open the [Adafruit-ILI9341](https://github.com/adafruit/Adafruit_ILI9341) graphics example:
- File → Examples → Adafruit ILI9341 → graphicstest
- Modify the `TFT_*` pin settings in the sketch to match your shield connections or manual wiring
- ![image](https://user-images.githubusercontent.com/8510097/49713567-27098380-fbfe-11e8-918f-cbc58ad5e463.png)
- Confirm that the example successfully compiles and runs, showing a series of display patterns
- For more details, please refer to the Adafruit display library documentation (eg. [Connecting Adafruit 2.8" Touch Shield](https://learn.adafruit.com/adafruit-2-8-tft-touch-shield-v2/connecting))
- For any other devices, please locate the corresponding Adafruit display driver library and run its corresponding graphicstest sketch

If your display has been marked with "mcufriend" then please download and install David Prentice's [MCUfriend_kbv](https://github.com/prenticedavid/MCUFRIEND_kbv) library. After installing the library, please run the following example instead of the Adafruit examples:
- File → Examples → MCUFRIEND_kbv → graphicstest_kbv
- Confirm that the example successfully compiles and runs, showing a series of display patterns

# Default Configuration
The GUIslice library supports a large number of microcontrollers and displays. The default library configuration in Arduino mode supports the **Arduino UNO** / **ATmega2560** with the **[Adafruit 2.8" TFT Touch Shield for Arduino w/ Capacitive Touch](https://www.adafruit.com/product/1947)**.

If you are using this device and display combination, then no further changes should be required to run the examples that come with GUIslice. Otherwise, read on for the changes needed to adapt for other device combinations.

# Step 3: Locating GUIslice_config_ard.h
GUIslice expects to read configuration settings from the following location: `GUIslice/src/GUIslice_config_ard.h`

The developers of the Arduino IDE aimed to make it as easy as possible for beginners, but the downside is that advanced libraries such as GUIslice require an extra step in order to override a library's configuration defaults.

Locate the GUIslice library within the Arduino libraries folder. The libraries folder is located within the Arduino IDE sketchbook directory. To find your sketchbook directory, select File → Preferences in the Arduino IDE and look for the "Sketchbook location" (eg. `C:\Users\<username>\Documents\Arduino`). The libraries folder will be a folder with the same name inside the Sketchbook folder.
- ![image](https://user-images.githubusercontent.com/8510097/49713323-11e02500-fbfd-11e8-9c1b-7092475d2458.png)
- Typically the libraries folder would therefore be:
- `C:\Users\<username>\Documents\Arduino\libraries` (for Windows)

Within the Arduino libraries folder, you should find the GUIslice library that you installed earlier. It will either be named `GUIslice` or `GUIslice-master`, depending on whether you used the Arduino IDE Library Manager or manually downloaded the latest version from GitHub.

The configuration file (`GUIslice_config_ard.h`) is located within the `\src` folder within the GUIslice library folder. It is important to confirm that you can locate this file so that modifications can be made later. For example, the full path to this config file may be:
- `C:\Users\<username>\Documents\Arduino\libraries\GUIslice-master\src\GUIslice_config_ard.h`

It is recommended to make a backup copy of your original `GUIslice_config_ard.h` file before making changes (although one can always download a new copy from the repository later if needed).

# Note about setting GUIslice Config modes
Many of the GUIslice configuration options are dictated by either `#define <mode> <value>` or `#define <mode>` lines within the config file.

In some cases the config file provides multiple related `#define <mode>` lines (such as `DRV_DISP_*`, with one line uncommented, and the remainder of the related modes commented out (with `//`). In order to change one of these config options, uncomment the desired mode and then comment out (or delete) the other related modes.

For other configuration modes, a single line `#define <mode> <value>` is provided, with a value of `0` or `1` dictating that the feature is disabled or enabled, respectively. Simply change the value between 0 and 1 as needed.

From this point onwards, references will be made to "enabling" or "disabling" a config setting, with the above convention used.

# Step 4: Update GUIslice config for display & pinout
GUIslice supports a wide range of display and touch hardware in addition to the accompanying software drivers. We need to start by ensuring that GUIslice imports the appropriate display and touch drivers.

If you are using a display *shield*, then the pinout wiring between the microcontroller and the display is hardcoded, making it much easier to ensure proper configuration and setup. In fact, a few of the more common display combinations are provided as canned example configurations within GUIslice. If the display is not a shield, then care must be taken to note that the wiring and GUIslice's `ADAGFX_PIN_*` configuration matches.

## Option 4A: Using included Example Configuration
Look in the GUIslice [`/configs`](https://github.com/ImpulseAdventure/GUIslice/tree/master/configs) directory for an example device + display combination that matches your setup. At this time, the following example configs are provided:
- [cfg013-ard-ada_shld28.h](https://github.com/ImpulseAdventure/GUIslice/blob/master/configs/cfg013-ard-ada_shld28.h): Arduino + Adafruit 2.8" TFT (resistive touch)
- *More examples will appear shortly...*

If a matching configuration exists, copy this file (`cfg###-<cpu>-<display>.h`) over top of the default `GUIslice_config_ard.h` file in the library's `/src` folder from Step 3. The easiest way to do this is:
- Rename the existing `GUIslice_config_ard.h` file to `GUIslice_config_ard.h.bak`
- Copy the example config `cfg###-xxx-yyy.h` into the `/src` folder (which had the `GUIslice_config_ard.h` file)
- Rename the example config to `GUIslice_config_ard.h`

Note that more example configurations will be added to the library over time, and users are encouraged to submit their own (if it is a combination that hasn't been provided yet).

## Option 4B: Using Manual Configuration
In most cases, an matching Example Configuration won't be available, and therefore the GUIslice pin configuration needs to be updated to match the settings that worked in the Adafruit graphicstest example earlier.

Ensure Adafruit-GFX is used as the main driver mode by enabling `DRV_DISP_ADAGFX` and disabling any others.
- ![image](https://user-images.githubusercontent.com/8510097/49717015-735ac080-fc0a-11e8-8eee-8582f9abca8f.png)

Now, select the appropriate Adafruit display driver matching the controller in Step 1, by enabling one of the `DRV_DISP_ADAGFX_*` modes.

Finally, we need to ensure that the configuration matches the wiring pinout.
- Look for the line that instantiates the Adafruit display (such as Adafruit_ILI9341):
- ![image](https://user-images.githubusercontent.com/8510097/49716440-a308c900-fc08-11e8-9fd7-d09d7457d09e.png)
- Note the settings on `TFT_DC`, `TFT_CS`, etc. that worked earlier. Copy these same values to the GUIslice_config_ard.h's `ADAGFX_PIN_*` settings:
- ![image](https://user-images.githubusercontent.com/8510097/49716573-f418bd00-fc08-11e8-82e6-5b69fdc9a04e.png)
 
# Step 5: Test Basic GUIslice Display Operation
Now that we have the basic driver and display settings configured, it is time to test the basic operation of the GUIslice library.

## Step 5A: Enable Debug, Disable Touch
In order to facilitate debug, it is best to enable debug output and disable touch support **temporarily**. Modify the GUIslice_config_ard.h file in the following way:
- Look for `#define DEBUG_ERR`. Change the value from `0` to `1`. This step enables debug messages out the Serial Monitor at the expense of extra memory consumption. For Arduino devices tight on memory, it is expected that DEBUG_ERR will disabled later (with `0`) once the library is confirmed to operate as expected.
- Look for the `#define DRV_TOUCH_*` lines. Change the enabled `DRV_TOUCH_*` setting to `DRV_TOUCH_NONE`. Once display operation is confirmed as functional, the `DRV_TOUCH_*` setting can be changed back to the expected driver.

## Step 5B: Run Display Example
In the Arduino IDE, open up the **ex01_ard_basic** example:
- File → Examples → GUIslice → arduino → ex01_ard_basic

Enable the Serial Monitor in the Arduino IDE:
- Tools → Serial Monitor
- Change the baud rate to 9600 (located in bottom right corner of window) as this is the default used in the GUIslice examples (look for the `Serial.begin(9600);` line). If you don't set a baud rate that matches the sketch serial initialization, random characters may be written to the display.

Run the sketch with Sketch → Upload
- Look for any error messages reported on the Serial Monitor
- See if the display shows a gray background with write-framed box:
- ![snap01_c](https://user-images.githubusercontent.com/8510097/48299102-21911000-e47d-11e8-9f3f-47544dfaea23.png)

# Step 6: Test Basic GUIslice Touch Operation

If the above display test works properly, then it is time to enable the touch driver and test again (if a touch device is used).


## Step 6A: Enable Touch
- Revert the `DRV_TOUCH_*` line so that the correct touch driver is enabled (comment out `DRV_TOUCH_NONE`).

## Step 6B: Run Touch Example
- In the Arduino IDE, open up the **ex02_ard_btn_txt** example:
- File → Examples → GUIslice → arduino → ex02_ard_btn_txt
- Upload and confirm that a button responds to touch presses OK. Note that after releasing a touch on the button that the sketch is expected to "quit" and stop responding. Resetting the device will start the test again.
- ![snap02_c](https://user-images.githubusercontent.com/8510097/48299100-19d16b80-e47d-11e8-8315-e40fc2344aa5.png)

## Step 6C: Troubleshooting Touch Operation
If the touch presses don't appear to line up as expected, it may be necessary to adjust the touch-to-display mapping setting.
- In most cases this can be done by changing the `GSLC_TOUCH_ROTATE` setting to a value 0,1,2 or 3. These settings will adjust the flip and swapping of touch axes versus the display orientation.
- To further help debug any touch handling, you can enable the `DBG_TOUCH` feature which will display yellow markers corresponding to where the display is detecting touch presses (according to the above mapping settings).
- Also, note that resistive displays may require calibration to be performed in order to ensure the touch presses line up as expected.

# Step 7: Run other GUIslice Examples
If the display and touch appear to be working correctly, experiment by loading up the other examples provided with GUIslice. For arduino devices, these can be loaded from the Arduino IDE under:
- File → Examples → GUIslice → arduino → ex01_ard_* (*normal memory examples*)
- File → Examples → GUIslice → arduino_min → ex01_ardmin_* (*minimum memory examples*)

In the repository, the above examples are located in the `/examples/` directory.

## Note Regarding Memory on Arduino
It is important to note that Arduino devices based on the **ATmega328P** microcontroller (such as **Arduino UNO**, **Arduino Pro Mini**, etc.) are *extremely* limited in the amount of memory (RAM) that they provide, 2KB! In order to enable GUIs to work on these devices, it is recommended to use the GUIslice Flash-based Elements otherwise it is likely that you will encounter compiler errors indicating `Not enough memory`.
- For more details, please see [GUIslice on low-memory Arduino Devices](https://github.com/ImpulseAdventure/GUIslice/wiki/Arduino-and-Memory-Consumption)
- Examples designed for low-memory operation are located in: `/examples/arduino_min/`

# Step 8: Customize GUIslice Configuration

*This section will be added soon*