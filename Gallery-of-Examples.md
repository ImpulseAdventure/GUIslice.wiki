[Overview](https://github.com/ImpulseAdventure/GUIslice/wiki) >

The following section details the various examples that are included with the GUIslice release:

**TO BE UPDATED** - Adding screenshots

## test_sdl1 ##
![snap_sdl1_c](https://user-images.githubusercontent.com/8510097/48299259-9402ef80-e47f-11e8-8948-7f3da01fafeb.png)
- Features demonstrated:
  - Basic SDL1 drawing functionality w/o GUIslice
- Availability: LINUX SDL (Raspberry Pi)

## ex01_basic ##
![snap01_c](https://user-images.githubusercontent.com/8510097/48299102-21911000-e47d-11e8-9f3f-47544dfaea23.png)
- Features demonstrated:
  - Simplest element: box
- No touchscreen required
- Expected behavior: Automatically exits after 2 seconds

## ex02_btn_txt ##
![snap02_c](https://user-images.githubusercontent.com/8510097/48299100-19d16b80-e47d-11e8-8315-e40fc2344aa5.png)
- Features demonstrated:
  - Accept touch input
  - Text button
- Expected behavior: Clicking on button terminates program

## ex03_btn_img ##
![snap03_c](https://user-images.githubusercontent.com/8510097/48299086-eee71780-e47c-11e8-942f-0158a7777384.png)
- Features demonstrated:
  - Graphic button
- Requirements: image files must be present on SD card (Arduino) or directory (LINUX)
- Expected behavior: Clicking on button terminates program

## ex04_ctrls ##
![snap04_c](https://user-images.githubusercontent.com/8510097/48299081-d5de6680-e47c-11e8-8b12-bb374eff735a.png)
- Features demonstrated:
  - Push buttons
  - Checkboxes
  - Slider controls
  - Additional Adafruit-GFX fonts (see `USE_EXTRA_FONTS`)

## ex05_pages ##
![snap05_c](https://user-images.githubusercontent.com/8510097/48299073-b5aea780-e47c-11e8-83ff-03a7335f22a7.png)
![snap05a_c](https://user-images.githubusercontent.com/8510097/48299075-b8110180-e47c-11e8-9b1f-25429fe08dd2.png)
- Features demonstrated:
  - Multiple page handling
  - Checkboxes
  - Background image
- Note: The background image display is disabled by default in the Arduino examples. It can be enabled by uncommenting a couple lines of code and ensuring that the SD card contains the associated images.

## ex06_callback ##
![snap06_c](https://user-images.githubusercontent.com/8510097/48299235-54d49e80-e47f-11e8-9137-9695e4254f9a.png)
- Features demonstrated:
  - Example of clipping
  - Custom Draw and Tick callback functions

## ex07_slider ##
![snap07_c](https://user-images.githubusercontent.com/8510097/48299251-733a9a00-e47f-11e8-87ac-e35be6ba41d1.png)
- Features demonstrated:
  - Sliders with dynamic color control and position callback
- Expected behavior: Clicking on "SAVE" button terminates program,
  and no action when clicking on "Selected Room" button

## ex08_tuner ##
- Radio station tuner mockup
- Demonstrates alternate GUI styling

## ex09_radial ##
- Features demonstrated:
  - Radial and Ramp controls

## ex10_textbox ##
- Features demonstrated:
  - Demonstrate textbox controls

## ex11_graph ##
- Features demonstrated:
  - Demonstrate graph control with scrolling window

## ex15_foreign ##
- Features demonstrated:
  - Demonstrate foreign characters (UTF-8)

## ex16_touch_hnd ##
- Features demonstrated:
  - Show the usage of the touch handler class, this class allows easy user adaption of new touch screens
  - Accept touch input, text button

## ex17_rotate ##
- Features demonstrated:
  - Show the usage of dynamic rotation
  - Accept touch input, text button
- Expected behavior: Clicking on button rotates the screen

## ex18_compound ##
- Features demonstrated:
  - Multiple page handling
  - Background image
  - Compound elements
- Requirements: image files must be present on SD card (Arduino) or directory (LINUX)

## ex19_smooth ##
- Availability: ESP8266, ESP32
- Features demonstrated:
  - Antialiased fonts
- Requirements: font files have to be loaded into SPIFFS

## ex21_input_pin ##
- Features demonstrated:
  - GPIO / pin control (Arduino)

## ex22_input_key ##
- Features demonstrated:
  - Keyboard (LINUX SDL)

## ex23_m5_input_btn ##
- Availability: M5stack
- Features demonstrated:
  - Integrated button control

## ex24_tabs ##
![image](https://user-images.githubusercontent.com/8510097/49851282-7cc46400-fd95-11e8-855e-8a22de15f735.png)
- Features demonstrated:
  - Multiple page / layers / tab controls
- Note that this feature is in proof-of-concept phase

## ex25_??? ##
- This example available for future pull requests
