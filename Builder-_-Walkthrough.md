Return to [GUIslice Builder documentation](https://github.com/ImpulseAdventure/GUIslice/wiki/GUIslice-Builder)

NOTE: The following walkthrough is intended for GUIslice Builder version **0.14** and later.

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
![image](https://user-images.githubusercontent.com/8510097/90600003-aceb1980-e1aa-11ea-98ff-829e40477f1f.png)

### Change background color
Let's change the default background to black.
- Select menu: Edit → Options
- ![image](https://user-images.githubusercontent.com/8510097/48691182-6c4e0e80-eb86-11e8-9431-97ed1f320b34.png)

- Click on the **Background Color** value
- Select `GSLC_COL_BLACK` and click OK
- ![image](https://user-images.githubusercontent.com/8510097/90599055-094d3980-e1a9-11ea-812d-0a2780106042.png)
- Optional: Note that we have changed the background color to the same color as the grid, so you can change the grid to a more visible color from Options → Grid and then change Major / Minor colors as you like (eg. `GSLC_COL_BLUE_DK2` and `GSLC_COL_BLUE_DK4`).

### Create Title text
- Click on **Toolbox item: Text**
- Drag to top of screen
- Change **Properties: Text** to `Simple Counter` by double-clicking on the Value cell and pressing Enter when done
- ![image](https://user-images.githubusercontent.com/8510097/90599251-592c0080-e1a9-11ea-98ac-36dfa64ed04a.png)
- Change to a larger font by clicking on the **Properties: Font** value cell
- In the Font Chooser, select `BuiltIn(2x)->10x16pt7b` and click OK
- ![image](https://user-images.githubusercontent.com/8510097/90599350-8bd5f900-e1a9-11ea-9d68-625ac9b7894e.png)
- Reposition the text to the top middle of the screen
- ![image](https://user-images.githubusercontent.com/8510097/50733597-38827480-1145-11e9-97ca-7637e3b525b9.png)

### Create Counter label
- Click on **Toolbox item: Text**
- Drag down to reposition
- Change **Properties: Text** to `Current count:`
- Change color from yellow to light blue by enabling custom colors
  - Disable the checkbox on **Properties: Use Default Colors?**. This will enable the customized color selection fields.
  - ![image](https://user-images.githubusercontent.com/8510097/90599429-b32cc600-e1a9-11ea-918b-c55a5b9d63b0.png)
  - Click on the **Properties: Text Color** value cell, and select `GSLC_COL_BLUE_LT4`
- ![image](https://user-images.githubusercontent.com/8510097/90599485-cfc8fe00-e1a9-11ea-83ab-24ce58a36727.png)

### Create Counter dynamic value
- Click on **Toolbox item: Text**
- Drag over to align with the "Current count:" label
- Change **Properties: External Storage Size** from `0` to `12`. This specifies that we want a dynamic text element. This value indicates the max string length that we should allocate to this field. When this field is 0, it means that the text is static and won't be changed (no extra storage is provided for the string).
- ![image](https://user-images.githubusercontent.com/8510097/50733627-c4949c00-1145-11e9-80ee-9463163a6f44.png)
- Enabling the dynamic element also enables the ability to rename the **ElementRef** property, which is the handle used in code to access this element later (eg. for updating).
- Rename **Properties: ElementRef** from `m_pElemTxt3` to `m_pElemCounter` to make it easier to remember.
- Similarly, for clarity, rename **Properties: ENUM** from `E_TXT3` to `E_COUNTER`. Again, the enumeration provides an alternate way to access the element later.
- Finally, change **Properties: Text** to `0` to reflect the initial value of the dynamic field (alternately, change it to an empty string)
- ![image](https://user-images.githubusercontent.com/8510097/90599592-fdae4280-e1a9-11ea-966d-904b2d7f1f3e.png)

### Create Increment button
- Click on **Toolbox item: TextButton**
- Drag down to align with the "Current count:" label
- Change **Properties:Height** from `40` to `20`
- Change **Properties:ENUM** from `E_BTN1` to `E_BTN_INC` (for ease of remembering)
- Change **Properties:Label** from `Button` to `Increment`
- ![image](https://user-images.githubusercontent.com/8510097/90599636-10c11280-e1aa-11ea-83d1-d79db378a6c8.png)

### Create Decrement button
- Repeat steps for *Create Increment* Button
- Use `E_BTN_DEC` and `Decrement`
- ![image](https://user-images.githubusercontent.com/8510097/90599689-23d3e280-e1aa-11ea-817c-f899909acd20.png)

### Generate Code
- Save project with File → Save As
- By default, the configured Builder project folder will be shown
- Click on the "Create New Folder" icon (3rd icon from the right)
  - ![image](https://user-images.githubusercontent.com/8510097/90599803-5b428f00-e1aa-11ea-84c5-f97bdffa9f8e.png)
- Choose a project name, eg. `SimpCount` and enter this as the Project Folder
  - ![image](https://user-images.githubusercontent.com/8510097/50733425-1e936280-1142-11e9-8c95-7047b466e0a8.png)
  - GUIslice Builder will create a folder for the Builder project within the Arduino projects folder
  - The Builder project will be saved as `SimpCount.prj`
  - ![image](https://user-images.githubusercontent.com/8510097/90600172-f2a7e200-e1aa-11ea-9429-c34f3ea500ab.png)
- When we generate the code, the output sketch will also be saved to this same folder
- Click on **Generate Code** (the Up Arrow icon ![image](https://user-images.githubusercontent.com/8510097/48756097-9407aa00-ec4c-11e8-840b-cf2510492d06.png) in the top toolbar or File → Generate Code)
  - This will write the generated sketch (eg. `SimpCount.ino`) to the same project folder
  - ![image](https://user-images.githubusercontent.com/8510097/90600218-03585800-e1ab-11ea-88c8-43282951d084.png)
- At this point, your Arduino projects folder will probably look like this:
```
Arduino\
  ...
  SimpCount\
    SimpCount.prj
    SimpCount.ino
    SimpCount_GSLC.h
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

