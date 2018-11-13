# Installing GUIslice Builder #
## Installation on Windows ##
Only three steps are required to get the Builder running for the first time:
- Downloading the GUIslice Builder executable
- Downloading the Java Development Kit
- Adding Java path to environment variables

### Downloading GUIslice Builder Executable ###
GUIslice Builder binary location:
- In the [`/builder`](https://github.com/ImpulseAdventure/GUIslice/tree/master/builder) subfolder of the repository, you will find `builder-win64-1.0.zip`
- Unzip this archive and then follow the steps below

### Downloading Java Development Kit ###
The GUIslice Builder is written in Java, which generally requires downloading of the Java executable (development kit). This is a portable application, so **no system installation of Java is required**.

- Download either **Java openjdk** version **10** or **11**, ie. from [Java JDK 11](https://jdk.java.net/11/)
- ![image](https://user-images.githubusercontent.com/8510097/48426204-21ae3b80-e71b-11e8-8471-cdaf8a62cbd5.png)
- After downloading the file, unzip it an place it somewhere convenient, such as in the root of your C: drive, eg. `C:\jdk-11.0.1`. Note that this downloaded executable is portable and no system installation is actually required.

### Adding Java to system path ###
Since we didn't install Java into the system, we need to tell Windows where to find the executable.
- Add two environment variables to enable java programs to find the java binaries:
- Open Windows **Control Panel** and then **System** → **Advanced system settings** → **Environment Variables...**
- Create environment variables pointing to your install directory, for example:
  - `JAVA_HOME=C:\jdk-11.0.1`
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
- In the [`/builder`](https://github.com/ImpulseAdventure/GUIslice/tree/master/builder) subfolder of the repository, you will find `builder-linux64-1.0.tar.gz`
- Unzip this archive (eg. with `tar xvzf builder-linux64-1.0.tar.gz`) and then follow the steps below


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
