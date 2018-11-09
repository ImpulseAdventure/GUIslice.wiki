# Introduction to GUIslice Builder #
The GUIslice Builder is a standalone desktop application that is designed to help generate layouts for GUIslice.

The cross-platform utility includes a graphical editor that enables drag & drop placement of UI elements. Once a GUI has been layed out, the Builder can then generate the functional GUIslice skeleton framework code, for both Arduino and LINUX targets.

The generated output code (.c, .ino) includes all of the necessary defines, UI storage elements and initialization in addition to the placement of the UI elements. This should greatly improve the ease in creating a new GUI.

![image](https://user-images.githubusercontent.com/8510097/48210795-e8e22100-e32c-11e8-840d-f1a83dda7ce1.png)

# Features #
- Round-trip edits, meaning that Builder-generated code is then edited by the user to add application code and then the GUI elements can be further edited within the Builder
- Cross-platform desktop application (based on Java) targeting:
  - Windows
  - Mac OS (not tested yet)
  - LINUX
- Generation of **Arduino** & **Raspberry Pi** / **LINUX** targets
- Arduino builds can target the `arduino_min` optimization, which minimizes SRAM utilization, placing most UI elements in FLASH
- Automatic generation of all major #defines, enumerations and initialization boilerplate code
- Automatic creation of basic button callback functions
- Support for fonts and images

### Current Status ###
- The GUIslice Builder tool is currently in *beta testing*.
- The Java JAR archive will be posted to the repository, with the full source to follow as well.

# Installation #

## Installation on Windows ##
For Windows users, a batch file `bin\GUIstart.bat` is used to launch the Builder (which is located in `builder-1.0.jar`)
- Creating a shortcut: In Windows Explorer you can right click on this file and create a new shortcut. You can then drag this shortcut onto your desktop (do not drag the bat file!). You can also add an icon to this bat file by
right clicking on the shortcut and selecting Properties->Change Icon->Browse and use the file
`\bin\guislicebuilder.ico`.
- The builder is written in Java so you will need to install **Java openjdk** **10** or **11**, ie. from [Java JDK 11](https://jdk.java.net/11/)
  - After downloading the file, unzip it an place it somewhere convenient, such as in the root of your C: drive, eg. `C:\jdk-11.0.1`. Note that this downloaded executable is portable and no system installation is actually required.
  - Add two environment variables to enable java programs to find the java binaries:
    - Open Windows Control Panel and then System->Advanced system settings->Environment variables
    - Create environment variables pointing to your install directory, for example:
    - `JAVA_HOME=C:\jdk-11.0.1`
    - `CLASSPATH=.;%JAVA_HOME%\lib`
- Double-click on the `GUIstart.bat` batch file

## Installation on LINUX ##
Linux users can just install the JRE by running from the terminal:
- `sudo apt install default-jre`

Linux users will find a start script inside the directory `/tools/GUIsliceBuilder/bin` named `GUIstart.sh`
to run the builder.

You will most likely need to use the terminal app so you can issue a `chmod +x GUIslice.sh`
on the shell script.
After that if you are using a gnome desktop the app "Alacarte Menu Editor" can be used to add
GUIsliceBuilder as a desktop app. Inside GUIsliceBuilder/bin will also be the scaleable icon
guislicebuilder.svg or the fixed 48px icon guislicebuilder.png which should also be added.

## Installation on Mac OS ##
TBD

# Getting Started with the Builder #
Coming soon...

# Feedback / Feature Discussion #
The primary discussion thread regarding the GUIslice builder appears [here](https://github.com/ImpulseAdventure/GUIslice/issues/79)

# Acknowledgements #
A special thanks to PConti31 for the initiative in developing the Builder!
