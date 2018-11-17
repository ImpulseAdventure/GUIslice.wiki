# Installing GUIslice Builder #
## Installation on Windows ##
Only three steps are required to get the Builder running for the first time:
- Downloading the GUIslice Builder executable
- Ensuring Java is available
- Adding Java path to environment variables

### Downloading GUIslice Builder Executable ###
GUIslice Builder binary location:
- In the latest [Release Notes](https://github.com/ImpulseAdventure/GUIslice/releases) under *Assets*, you will find `builder-win64-X.Y.Z.zip`:
  - [builder-win64-0.10.4-beta5.zip](https://github.com/ImpulseAdventure/GUIslice/releases/download/v0.10.4/builder-win64-0.10.4-beta5.zip)
- Unzip this archive and then follow the steps below

### Ensuring Java is Available ###
The GUIslice Builder is written in Java, which generally requires downloading of the Java executable (runtime).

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


--------------------------
## Installation on LINUX (New) ##
*The following instructions for LINUX users will be updated shortly.*

If you are not using Arduino's IDE you will need to download a Java runtime, otherwise jump to LINUX GUIsliceBuilder SETUP.

You can download Java 8 JRE by opeining a terminal and using:

```bash
sudo add-apt-repository ppa:openjdk-r/ppa
sudo apt-get update

sudo apt install openjdk-8-jre
```

### LINUX GUIsliceBuilder SETUP ###

GUIslice Builder binary location:
- In the latest [Release Notes](https://github.com/ImpulseAdventure/GUIslice/releases) under *Assets*, you will find `builder-linux64-X.Y.Z.zip`:
  - [builder-linux64-0.10.4-beta5.zip](https://github.com/ImpulseAdventure/GUIslice/releases/download/v0.10.4/builder-linux64-0.10.4-beta5.zip)


Download and unpack `builder-linux64-X.Y.Z.tar.gz` into your desired directory.
Example:
```bash
cd Desktop
tar xvzf builder-linux64-X.Y.Z.tar.gz
```

You will need to set execute permission on the GUIslice.sh script to run the builder.

```bash
cd GUIsliceBuilder/bin
chmod +x GUIslice.sh
```

Edit `GUIslice.sh` to add the full path to Java's location.

### Example for using the built-in Java for Arduino IDE ###
```bash
#!/bin/sh
export JAVA_HOME=/home/<username>/Desktop/arduino_1.87/java
export CLASSPATH=$JAVA_HOME/lib
$JAVA_HOME/bin/java -jar builder-1.0.jar $@&
```

### Example for using the downloaded Java 8 JRE ###

If you have more then one Java version installed you need to identify what directory has the Java 8 JRE.  You can use this command to find it.
```bash
sudo update-alternatives --config java
```
Example output:
There are 2 choices for the alternative java (providing /usr/bin/java).

```bash
  Selection    Path                                            Priority   Status
------------------------------------------------------------
* 0            /usr/lib/jvm/java-11-openjdk-amd64/bin/java      1101      auto mode
  1            /usr/lib/jvm/java-11-openjdk-amd64/bin/java      1101      manual mode
  2            /usr/lib/jvm/java-8-openjdk-amd64/jre/bin/java   1081      manual mode
```

Press <enter> to keep the current choice[*], or type selection number:

If java-8-openjdk is set to auto-mode you don't need to have a JAVA_HOME.
Your GUIslice.sh script can simply be:
```bash
#!/bin/sh
java -jar builder-1.0.jar $@&
```

Otherwise use this as an Example:
```bash
#!/bin/sh
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64/jre/bin/java
export CLASSPATH=$JAVA_HOME/lib
$JAVA_HOME/bin/java -jar builder-1.0.jar $@&
```

### LINUX run the Builder ###
You can try the builder by: 
`./GUIslice.sh`


--------------------------
## Installation on LINUX (Old) ##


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