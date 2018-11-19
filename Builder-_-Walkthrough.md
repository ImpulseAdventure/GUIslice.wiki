Return to [GUIslice Builder documentation](https://github.com/ImpulseAdventure/GUIslice/wiki/GUIslice-Builder)

# GUIslice Builder - Example Walkthrough

*NOTE (2018/11/19): This walkthrough is currently in progress. Please check back soon in the next couple days!*

The following is a walkthrough example that demonstrates how to create a functional GUI in only a couple minutes!
The example application implements a simple button-controlled up/down counter and associated progress bar.

## Overview of Steps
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


## GUIslice Builder operation
After [installing GUIslice Builder](), launch the application.
![image](https://user-images.githubusercontent.com/8510097/48691168-59d3d500-eb86-11e8-84ef-1f4bed6a2adc.png)

### Change background color
Let's change the default background to black.
- Select menu: Edit -> Options
- ![image](https://user-images.githubusercontent.com/8510097/48691182-6c4e0e80-eb86-11e8-9431-97ed1f320b34.png)

- Click on the **Background Color** value
- Select GSLC_COL_BLACK and click OK
- ![image](https://user-images.githubusercontent.com/8510097/48691199-81c33880-eb86-11e8-8372-261c547b8a33.png)

### Create Title text
- Click on **Toolbox item: Text**
- Drag to top of screen
- Change **Properties: Text** to "Simple Counter" by double-clicking on the Value cell and pressing Enter when done
- ![image](https://user-images.githubusercontent.com/8510097/48691602-f9459780-eb87-11e8-8bf9-d7b629dca8bc.png)
- Change to a larger font by clicking on the **Properties: Font** value cell
- In the Font Chooser, select "BuiltIn(2x)->10x16pt7b" and click OK
- ![image](https://user-images.githubusercontent.com/8510097/48691641-23975500-eb88-11e8-9df3-7093c09912fc.png)
- Reposition the text to the top middle of the screen
- ![image](https://user-images.githubusercontent.com/8510097/48691674-40338d00-eb88-11e8-8cc5-17561c8c80c0.png)

### Create Counter label
- Click on **Toolbox item: Text**
- Drag down to reposition
- Change **Properties: Text** to "Current count:"
- Change color from yellow to light blue by enabling custom colors
  - Disable the checkbox on **Properties: Use Default Colors?**. This will enable the customized color selection fields.
  - ![image](https://user-images.githubusercontent.com/8510097/48691894-1038b980-eb89-11e8-89cf-e69f1b85e0d1.png)
  - Click on the **Properties: Text Color** value cell, and select GSLC_COL_BLUE_LT4
- ![image](https://user-images.githubusercontent.com/8510097/48691909-2181c600-eb89-11e8-9482-a0728d852f10.png)

### Create Counter dynamic value

### Create Increment button

### Create Decrement button

### Generate Code

## Arduino IDE operation

### Modify generated code in Arduino IDE

#### Add global counter value

#### Add code to button callback functions

### Modify GUIslice configuration

### Upload sketch
