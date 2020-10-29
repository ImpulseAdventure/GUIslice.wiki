This page will be used to describe the example XKeyPad widgets that come with GUIslice and how the user can customize their own.

## Overview
The XKeyPad widget supports a variety of different key layouts and variants. A base XKeyPad module is then extended by a variant (eg. XKeyPad_Alpha, XKeyPad_Num, etc.). The user can easily customize a KeyPad variant or create new one.

Basic KeyPad functionality:
- Cursor to navigate insertion/deletion point (behavior can be modified by CURSOR_ENHANCED)
- Scrolling (if target text field is larger than the keypad display)
- Multiple keypad layouts
- Minimized RAM consumption (no compound elements needed)
- Key layouts can be arbitrarily specified with colspan / rowspan, enabling staggered positioning
- Customization possible via variant-specific XKeyPad_variant-setup.c files

Included KeyPad variants:
- **XKeyPad_Num** (Numeric KeyPad)
  - Single layout
  - Optional support for negation and decimal point
- **XKeyPad_Alpha** (Alphanumeric KeyPad)
  - Three layouts: Upper case, Lower case, Symbols & numbers


## Customizing KeyPads
To be updated later

## Creating your own KeyPad
To be updated later

## Upgrading from v0.15 to v0.16
- Please refer to [XKeyPad Migration Notes](https://github.com/ImpulseAdventure/GUIslice/wiki/Migration-Notes-(XKeyPad))
