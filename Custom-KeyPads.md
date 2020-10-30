This page describes the XKeyPad widgets that come with GUIslice and how a user can customize their own.

## Overview
The XKeyPad widget presents the user with an on-screen keyboard. The XKeyPad is typically implemented as a popup dialog, with the user input being directed towards a target text field within the GUI. The widget offers extensive flexibility and was written to provide flexibility in enabling multiple keyboard variants for different purposes. Each variant can offer multiple keypad layouts, enabling a large number of keys to select from. 

The implementation of the KeyPad is comprised of a base XKeyPad module, which is then extended by a variant-specific module (eg. XKeyPad_Alpha, XKeyPad_Num, etc.). The user can easily customize a KeyPad variant or create new one.

### Basic KeyPad functionality:
- Cursor to navigate insertion/deletion point (behavior can be modified by CURSOR_ENHANCED)
- Scrolling (if target text field is larger than the keypad display)
- Multiple keypad layouts
- Support for rectangular or rounded buttons
- Minimized RAM consumption (no compound elements needed)
- Key layouts can be arbitrarily specified with colspan / rowspan, enabling staggered positioning
- Customization possible via variant-specific XKeyPad_variant-setup.c files

### Included KeyPad variants:
- **XKeyPad_Num** (Numeric KeyPad)
  - Single layout
  - Optional support for negation and decimal point
- **XKeyPad_Alpha** (Alphanumeric KeyPad)
  - Three layouts: Upper case, Lower case, Symbols & numbers

Example image: (photo of TFT with XKeyPad_Alpha)

![image](https://user-images.githubusercontent.com/8510097/96348659-4590ff00-105f-11eb-95e3-ce01d5548be7.png)


## Customizing KeyPads
*To be updated later*

Basic customization of a XKeyPad variant is possible through its associated setup file. For example, the **XKeyPad_Alpha** widget provides customization within the `/src/elem/XKeyPad_Alpha-setup.c` file.


## Creating your own KeyPad
*To be updated later*

## Upgrading from v0.15 to v0.16
- Please refer to [XKeyPad Migration Notes](https://github.com/ImpulseAdventure/GUIslice/wiki/Migration-Notes-(XKeyPad))
