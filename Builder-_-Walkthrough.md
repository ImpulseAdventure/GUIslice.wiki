Return to [GUIslice Builder documentation](https://github.com/ImpulseAdventure/GUIslice/wiki/GUIslice-Builder)

NOTE: The following walkthrough is intended for GUIslice Builder version **0.10.4-beta7** and later. For older versions, please refer to [Builder Walkthrough (archive)](https://github.com/ImpulseAdventure/GUIslice/wiki/Builder-_-Walkthrough-_-old)

# GUIslice Builder - Example Walkthrough

The following is a walkthrough example that demonstrates how to create a functional GUI in only a couple minutes!
The example application implements a simple button-controlled up/down counter and associated progress bar.

Note that it is essential that the GUIslice examples have been [configured and running properly](https://github.com/ImpulseAdventure/GUIslice/wiki/Configuring-GUIslice) before using the Builder.

## Overview of Steps
**Walkthrough for Initial GUI generation**
- GUIslice Builder Operation
  - Change background color
  - Create Title text
  - Create Counter label
  - Create Counter dynamic value
  - Create Increment button
  - Create Decrement button
  - Generate Code
- Arduino IDE Operation
  - Modify generated code in Arduino IDE
    - Add global counter value
    - Add code to button callback functions
  - Modify GUIslice configuration
 - Upload sketch

**Walkthrough for incremental GUI update**

The last part of the walkthrough demonstrates how the Builder can be used to make further GUI updates based on top of any user modifications to the sketch code. In this part, a dynamic progress bar is added.

## GUIslice Builder operation
The first essential step is to ensure that the GUIslice examples are [configured and running properly](https://github.com/ImpulseAdventure/GUIslice/wiki/Configuring-GUIslice).

After installing GUIslice Builder (for [Windows](https://github.com/ImpulseAdventure/GUIslice/wiki/Builder-_-Installation-_-Windows) or [LINUX](https://github.com/ImpulseAdventure/GUIslice/wiki/Builder-_-Installation-_-LINUX)), launch the application.
![image](https://user-images.githubusercontent.com/8510097/48691168-59d3d500-eb86-11e8-84ef-1f4bed6a2adc.png)

### Change background color
Let's change the default background to black.
- Select menu: Edit → Options
- ![image](https://user-images.githubusercontent.com/8510097/48691182-6c4e0e80-eb86-11e8-9431-97ed1f320b34.png)

- Click on the **Background Color** value
- Select `GSLC_COL_BLACK` and click OK
- ![image](https://user-images.githubusercontent.com/8510097/48691199-81c33880-eb86-11e8-8372-261c547b8a33.png)
- Optional: Note that we have changed the background color to the same color as the grid, so you can change the grid to a more visible color from Options → Grid and then change Major / Minor colors as you like (eg. `GSLC_COL_BLUE_DK2` and `GSLC_COL_BLUE_DK4`).

### Create Title text
- Click on **Toolbox item: Text**
- Drag to top of screen
- Change **Properties: Text** to `Simple Counter` by double-clicking on the Value cell and pressing Enter when done
- ![image](https://user-images.githubusercontent.com/8510097/50733583-15f05b80-1145-11e9-944c-68548f5dfe7d.png)
- Change to a larger font by clicking on the **Properties: Font** value cell
- In the Font Chooser, select `BuiltIn(2x)->10x16pt7b` and click OK
- ![image](https://user-images.githubusercontent.com/8510097/48691641-23975500-eb88-11e8-9df3-7093c09912fc.png)
- Reposition the text to the top middle of the screen
- ![image](https://user-images.githubusercontent.com/8510097/50733597-38827480-1145-11e9-97ca-7637e3b525b9.png)

### Create Counter label
- Click on **Toolbox item: Text**
- Drag down to reposition
- Change **Properties: Text** to `Current count:`
- Change color from yellow to light blue by enabling custom colors
  - Disable the checkbox on **Properties: Use Default Colors?**. This will enable the customized color selection fields.
  - ![image](https://user-images.githubusercontent.com/8510097/50733607-6b2c6d00-1145-11e9-8d52-2329b505dc7c.png)
  - Click on the **Properties: Text Color** value cell, and select `GSLC_COL_BLUE_LT4`
- ![image](https://user-images.githubusercontent.com/8510097/50733617-90b97680-1145-11e9-8f27-eeb9030e9c8c.png)

### Create Counter dynamic value
- Click on **Toolbox item: Text**
- Drag over to align with the "Current count:" label
- Change **Properties: External Storage Size** from `0` to `12`. This specifies that we want a dynamic text element. This value indicates the max string length that we should allocate to this field. When this field is 0, it means that the text is static and won't be changed (no extra storage is provided for the string).
- ![image](https://user-images.githubusercontent.com/8510097/50733627-c4949c00-1145-11e9-80ee-9463163a6f44.png)
- Enabling the dynamic element also enables the ability to rename the **ElementRef** property, which is the handle used in code to access this element later (eg. for updating).
- Rename **Properties: ElementRef** from `m_pElemTxt3` to `m_pElemCounter` to make it easier to remember.
- Similarly, for clarity, rename **Properties: ENUM** from `E_TXT3` to `E_COUNTER`. Again, the enumeration provides an alternate way to access the element later.
- Finally, change **Properties: Text** to `0` to reflect the initial value of the dynamic field (alternately, change it to an empty string)
- ![image](https://user-images.githubusercontent.com/8510097/50733660-3371f500-1146-11e9-9f5e-ccf9a896820f.png)

### Create Increment button
- Click on **Toolbox item: TextButton**
- Drag down to align with the "Current count:" label
- Change **Properties:Height** from `40` to `20`
- Change **Properties:ENUM** from `E_BTN1` to `E_BTN_INC` (for ease of remembering)
- Change **Properties:Label** from `Button` to `Increment`
- ![image](https://user-images.githubusercontent.com/8510097/50733667-8b106080-1146-11e9-8066-f00d7f7cf37d.png)

### Create Decrement button
- Repeat steps for *Create Increment* Button
- Use `E_BTN_DEC` and `Decrement`
- ![image](https://user-images.githubusercontent.com/8510097/50733669-ab401f80-1146-11e9-9cae-b396a411d448.png)

### Generate Code
- Save project with File → Save As
- By default, the configured Builder project folder will be shown
- Click on the "Create New Folder" icon (3rd icon from the right)
  - ![guislice-builder-new-folder](https://user-images.githubusercontent.com/8510097/72230418-1dbdb980-356a-11ea-860e-da92c2e9b1fa.JPG)
- Choose a project name, eg. `SimpCount` and enter this as the Project Folder
  - ![image](https://user-images.githubusercontent.com/8510097/50733425-1e936280-1142-11e9-8c95-7047b466e0a8.png)
  - GUIslice Builder will create a folder for the Builder project within the Arduino projects folder
  - The Builder project will be saved as `SimpCount.prj`
- When we generate the code, the output sketch will also be saved to this same folder
- Click on **Generate Code** (the Up Arrow icon ![image](https://user-images.githubusercontent.com/8510097/48756097-9407aa00-ec4c-11e8-840b-cf2510492d06.png) in the top toolbar or File → Generate Code)
  - This will write the generated sketch (eg. `SimpCount.ino`) to the same project folder
- At this point, your Arduino projects folder will probably look like this:
```
Arduino\
  ...
  SimpCount\
    SimpCount.prj
    SimpCount.ino
```

## Arduino IDE operation

### Modify generated code in Arduino IDE
Locate the generated sketch (eg. `SimpCount.ino`) and double-click on it to open within the Arduino IDE

#### Add global counter value
- We need to add a global value to hold the up/down count. Let's call this `m_nCount`.
- Place the following code somewhere near the *Program Globals* comment
  - `int16_t m_nCount = 0;`

#### Add code to button callback functions
- Now we want to define what we want the buttons to do. Add code to the auto-generated callback functions, including a string that we use for converting from the integer count value.
- ![image](https://user-images.githubusercontent.com/8510097/48720702-0d63b600-ebd5-11e8-93a0-0393e28a1cee.png)
- The following shows the complete callback code changes required in the sketch:
- ![image](https://user-images.githubusercontent.com/8510097/48720676-00df5d80-ebd5-11e8-97c5-eb4875ed8831.png)

### Save Sketch
- File → Save

### Modify GUIslice configuration
- GUIslice uses two different user configuration files depending on the device target:
  - `src\GUIslice_config_ard.h` (for Arduino, ESP8266, ESP32, and related devices)
  - `src\GUIslice_config_linux.h` (for LINUX devices, such as Raspberry Pi)
- The default GUIslice configuration for Arduino is intended to work on an Arduino UNO / ATmega2560 with an Adafruit 2.8" TFT touchscreen shield using the Adafruit-GFX library and STMPE610 touch controller. If you are using a different  device setup/configuration, then the GUIslice_config file will need modifications. Please refer to the [GUIslice Configuration Guide](https://github.com/ImpulseAdventure/GUIslice/wiki/Configuring-GUIslice) for details.
- Once the configuration is defined, we are ready to upload.

### Upload sketch
- Upload the program via Sketch → Upload

## Overview of Steps for Incremental GUI updates

The following sequence is used in order to make further GUI updates from within the Builder on top of any modifications in the sketch user code.

![image](https://user-images.githubusercontent.com/8510097/50733719-9fa12880-1147-11e9-91f9-4e10e0640fcd.png)

*Second part walkthrough to be documented soon...*

