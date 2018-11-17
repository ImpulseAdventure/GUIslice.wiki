# Installing GUIslice Builder #
## Installation on Windows ##
Only three steps are required to get the Builder running for the first time:
- Downloading the GUIslice Builder executable
- (Optional) Downloading the Java Development Kit
- Adding Java path to environment variables

### Downloading GUIslice Builder Executable ###
GUIslice Builder binary location:
- In the [`/builder`](https://github.com/ImpulseAdventure/GUIslice/tree/master/builder) subfolder of the repository, you will find `builder-win64-1.0.zip`
- Unzip this archive and then follow the steps below

### Ensuring Java is Available ###
The GUIslice Builder is written in Java, which generally requires downloading of the Java executable (runtime or development kit).

Thankfully, if the Arduino IDE is already installed in your system, then no additional Java install is required.

#### Option A: Use existing Arduino IDE install ####
The Arduino IDE automatically included a Java8 installation. You will need to ensure that the GUIslice Builder can find this java installation. By default, it might be located at:
* C:\Program Files (x86)\Arduino\java
* C:\arduino-1.8.7\java
Once you have confirmed this location, we will use this path in the Environment Variable setup.

#### Option B: Installing Java 8 Runtime ####

To install the Java 8 runtime, you must use Oracle's JRE. No JRE binaries are available from the OpenJDK site.
Oracle's latest version is 192 and the site is:
- [oracle.com: JRE 8](https://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html)

You then need to run the downloaded file:
- jre-8u192-windows-x64.exe

The GUIslice Builder is written in Java, which generally requires downloading of the Java executable (development kit). This is a portable application, so **no system installation of Java is required**.

### Adding Java to system path ###
We need to tell Windows where to find the Java installation.
- Add two environment variables (or modify if they already exist) to enable java programs to find the java binaries:
- Open Windows **Control Panel** and then **System** → **Advanced system settings** → **Environment Variables...**
- Create environment variables pointing to your install directory, for example:
  - `JAVA_HOME=C:\Program Files (x86)\Arduino\java` (identified in earlier step)
  - `CLASSPATH=.;%JAVA_HOME%\lib`

### Launching GUIslice Builder ###
The batch file `bin\GUIslice.bat` is used to launch the Builder (which is located in `builder-1.0.jar`).

It may be convenient to create a shortcut to the `GUIslice.bat` batch file. This is an optional step.
- To create a shortcut in Windows Explorer:
  - Right click on the `.bat` file and **Create Shortcut**.
  - It may be helpful to drag this *shortcut* to your desktop.
  - It is also possible to add an icon to the batch file by right-clicking on the shortcut and selecting **Properties** → **Change Icon** → **Browse**. Select the file `\bin\guislicebuilder.ico`.

Double-click on the `GUIslice.bat` file to launch the Builder



## Installation on LINUX ##

### Downloading GUIslice Builder Executable ###
GUIslice Builder binary location:
- In the [`/builder`](https://github.com/ImpulseAdventure/GUIslice/tree/master/builder) subfolder of the repository, you will find `builder-linux64-0.10.4-beta5.tar.gz`
- Unzip this archive (eg. with `tar xvzf builder-linux64-0.10.4-beta5.tar.gz`) and then follow the steps below


### Downloading Java Runtime ###
- Linux users can just install the JRE by running from the terminal:
  - `sudo apt install default-jre`

### Launching GUIslice Builder ###
- Linux users will find a start script inside the directory `/GUIsliceBuilder/bin` named `GUIslice.sh`
to run the builder.

- One will most likely need to use the terminal app so you can issue a `chmod +x GUIslice.sh`
on the shell script to make it executable.
- After that if you are using a gnome desktop the app "Alacarte Menu Editor" can be used to add
GUIsliceBuilder as a desktop app.
- Optionally, an icon can be added: Inside `GUIsliceBuilder/bin/`, one will find a scaleable icon
`guislicebuilder.svg` or the fixed 48px icon `guislicebuilder.png` which can be used.

## Installation on Mac OS ##
TBD
