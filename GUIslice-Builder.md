[GUIslice Repository](https://github.com/ImpulseAdventure/GUIslice): [Overview](https://github.com/ImpulseAdventure/GUIslice/wiki) >

# Introduction to GUIslice Builder #
The GUIslice Builder is a standalone desktop application that is designed to help generate layouts for [GUIslice](https://github.com/ImpulseAdventure/GUIslice).

The cross-platform utility includes a graphical editor that enables drag & drop placement of UI elements. Once a GUI has been laid out, the Builder can then generate the functional GUIslice skeleton framework code, for both Arduino and LINUX targets.

The generated output code (.c, .ino) includes all of the necessary defines, UI storage elements and initialization in addition to the placement of the UI elements. This should greatly improve the ease in creating a new GUI.

![image](https://user-images.githubusercontent.com/8510097/48210795-e8e22100-e32c-11e8-840d-f1a83dda7ce1.png)

# Features #
- Round-trip edits, meaning that Builder-generated code is then edited by the user to add application code and then the GUI elements can be further edited within the Builder
- Cross-platform desktop application (based on Java) targeting:
  - Windows
  - Mac OS/X
  - LINUX
- Generation of **Arduino** & **Raspberry Pi** / **LINUX** targets
- Ability to import UI elements from sketches
- Arduino builds can target the `arduino_min` optimization, which minimizes SRAM utilization, placing most UI elements in FLASH
- Automatic generation of all major #defines, enumerations and initialization boilerplate code
- Automatic creation of basic button callback functions
- Support for fonts and images

### Current Status ###
- Latest version of GUIslice Builder tool: **`0.13`**
- Location of zipped binaries (Java JAR archive) and associated script:
  - Attached in the latest [Release Notes](https://github.com/ImpulseAdventure/GUIslice-Builder/releases) under the heading *Assets*.
- Full source code is available in the `/builder` folder of the repository.

# Installation #
- [Installing GUIslice Builder for Windows](https://github.com/ImpulseAdventure/GUIslice/wiki/Builder-_-Installation-_-Windows)
- [Installing GUIslice Builder for LINUX](https://github.com/ImpulseAdventure/GUIslice/wiki/Builder-_-Installation-_-LINUX)
- [Installing GUIslice Builder for Mac OS/X](https://github.com/ImpulseAdventure/GUIslice/wiki/Builder-_-Installation-_-OSX)

# Getting Started with the Builder #
- [GUIslice Builder Walkthrough](https://github.com/ImpulseAdventure/GUIslice/wiki/Builder-_-Walkthrough)
- [GUIslice Builder User Guide](https://github.com/ImpulseAdventure/GUIslice-Builder/releases) [see PDF attached to release as `Builder_user_guide.pdf`]
- [User Guide](https://github.com/ImpulseAdventure/GUIslice/releases/download/v0.13.0.3/builder-user_guide.pdf)
- Online wiki documentation coming soon

# Feedback / Feature Discussion #
The initial discussion thread regarding the GUIslice builder appears [here](https://github.com/ImpulseAdventure/GUIslice/issues/79)
- For bug reports, please use file reports at the [GUIslice Builder issues list](https://github.com/ImpulseAdventure/GUIslice-Builder/issues)
- **EMAIL SUPPORT**: During the beta test, please feel free to send an email to *guislice@gmail.com* with any comments, questions or suggestions you might have

# Acknowledgements #
A special thanks to Paul Conti for the initiative in developing the Builder!