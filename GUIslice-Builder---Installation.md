# GUIslice Builder - Installation #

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
