[Overview](https://github.com/ImpulseAdventure/GUIslice/wiki) > [Configuring GUIslice](https://github.com/ImpulseAdventure/GUIslice/wiki/Configuring-GUIslice) >

# Configuring GUIslice for Raspberry Pi & LINUX

The following are the basic steps necessary to configure GUIslice to run on a RPi or LINUX environment.
- In this particular version of the guide, an RPi with PiTFT display has been selected, using SDL1.2 as the display driver and tslib as the touch driver.
- NOTE: This page is under development, so please check back again for updates.

## Step 1: Installing Prerequisites

Ensure **SDL1.2** and **tslib** are installed (see [Installing GUIslice](https://github.com/ImpulseAdventure/GUIslice/wiki/Installing-GUIslice-on-Raspberry-Pi))

## Step 2: Select display and touch driver for your display
- For the moment, let's assume we want the RPi running **SDL1.2** using **tslib** for touch handling:
- Edit `/src/GUIslice_config.h` and uncomment the following line in the **Raspberry Pi / LINUX** section:
- `#include "../configs/rpi-sdl1-default-tslib.h"`
- ![image](https://user-images.githubusercontent.com/8510097/52576635-53e03f80-2dd5-11e9-9e50-bc7c58cdd97d.png)

## Step 3: Test basic SDL operation
```sh
cd examples/linux
make test_sdl1
sudo ./test_sdl1
```
![snap_sdl1_c](https://user-images.githubusercontent.com/8510097/48299259-9402ef80-e47f-11e8-8948-7f3da01fafeb.png)

If all works well, this should produce a color gradient on the display and then automatically exit after 2 seconds. Note that this test is using a simple example of SDL drawing without using the GUIslice library. If this example doesn't work, then GUIslice won't work, so it is important that we first ensure the basic SDL graphics library is operational.

## Step 4: Test basic GUIslice operation

Build the first GUIslice example:
- This will default to SDL1.2 and tslib
- To select alternate build options, please see [Compiling under LINUX](https://github.com/ImpulseAdventure/GUIslice/wiki/Compiling-under-LINUX)
```sh
make ex01_lnx_basic
sudo ./ex01_lnx_basic
```
![snap01_c](https://user-images.githubusercontent.com/8510097/48299102-21911000-e47d-11e8-9f3f-47544dfaea23.png)
- If all works well, this should produce a grey background, white-framed black box that automatically exits after 2 seconds.

## Step 5: Test basic GUIslice touch operation
Now we are ready to test touch support:
- Build and run `ex02_lnx_btn_txt`

![snap02_c](https://user-images.githubusercontent.com/8510097/48299100-19d16b80-e47d-11e8-8315-e40fc2344aa5.png)
- If all works well, you will see a similar screen but with a blue button. Pressing the blue button should highlight it and then exit the program.

## Step 6: Test other GUIslice features

Finally, we can run many of the other GUIslice examples: eg. `ex07_lnx_slider`

![snap07_c](https://user-images.githubusercontent.com/8510097/48299251-733a9a00-e47f-11e8-87ac-e35be6ba41d1.png)
