Return to [GUIslice Builder documentation](https://github.com/ImpulseAdventure/GUIslice/wiki/GUIslice-Builder)

# Installing GUIslice Builder on Windows #
Only three steps are required to get the Builder running for the first time:
- Downloading the GUIslice Builder executable
- Ensuring Java is available
- Adding Java path to environment variables

**EMAIL SUPPORT**: During the beta, please feel free to send an email to *guislice@gmail.com* with any comments, questions or suggestions you might have

NOTE: The following instructions are intended for **GUIslice Builder 0.10.4-beta7** and later releases. The installation guide for older versions can be found at: [Builder Installation Windows - archive](https://github.com/ImpulseAdventure/GUIslice/wiki/Builder-_-Installation-_-Windows-_-old)

## Downloading GUIslice Builder Executable ##
GUIslice Builder binary location:
- In the latest [Release Notes](https://github.com/ImpulseAdventure/GUIslice/releases) under *Assets*, you will find `builder-win64-X.Y.Z.zip`:
  - [builder-win64-0.10.4-beta7.zip](https://github.com/ImpulseAdventure/GUIslice/releases/download/v0.10.4/builder-win64-0.10.4-beta7.zip)
- Unzip this archive and then follow the steps below
  - When you unzip the archive, you will find a Windows Installer executable: `builder-win64-X.Y.Z.exe`

## Ensuring Java is Available ##
The GUIslice Builder is written in Java, which generally requires downloading of the Java executable (runtime).

Thankfully, for those with the Arduino IDE already installed, no additional Java installation is required (please refer to Option A below).

### Option A: Use existing Arduino IDE install ###
The Arduino IDE automatically included a Java8 installation. You will need to ensure that the GUIslice Builder can find this java installation. By default, it might be located at:
* `C:\Program Files (x86)\Arduino\java`
* `C:\arduino-1.8.7\java`

Once you have confirmed this location, we will use this path in the Environment Variable setup.

### Option B: Installing Java 8 Runtime ###

To install the Java 8 runtime, you must use Oracle's JRE. No JRE binaries are available from the OpenJDK site.
Oracle's latest version is 192 and the site is:
- [oracle.com: JRE 8](https://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html)

You then need to run the downloaded file:
- `jre-8u192-windows-x64.exe`


## Adding Java to system path ##
We need to tell Windows where to find the Java installation.
- Add two environment variables (or modify if they already exist) to enable java programs to find the java binaries:
- Open Windows **Control Panel** and then **System** → **Advanced system settings** → **Environment Variables...**
  - ![image](https://user-images.githubusercontent.com/8510097/50730019-ae142380-10f8-11e9-9133-261f78edb710.png)
- Create environment variables pointing to your install directory
  - Click on "New..." and then create an entry for the variable `JAVA_HOME` with the path you identified in an earlier step. Click on OK to add.
  - ![image](https://user-images.githubusercontent.com/8510097/50730058-372b5a80-10f9-11e9-8134-ccbe2d0d4fab.png)
  - Click on "New..." again to create an entry for the variable `CLASSPATH` with the value of `.;%JAVA_HOME%\lib`.  Click on OK to add.
  - ![image](https://user-images.githubusercontent.com/8510097/50730067-63df7200-10f9-11e9-944b-e34b55be3135.png)
  - The final result may look like this:
  - ![image](https://user-images.githubusercontent.com/8510097/50730080-a99c3a80-10f9-11e9-8623-ff1c82b43fc6.png)

## Launching GUIslice Builder Installer ##
Now we are ready to continue with the Builder installer executable.
- Double-click on the Builder installer executable that was unzipped earlier (`builder-win64-X-Y-Z.exe`).
- Windows will usually present the typical security warning dialog box to confirm you wish to install. Click Run.
  - ![image](https://user-images.githubusercontent.com/8510097/50730115-52e33080-10fa-11e9-896c-3d62b06de874.png)
- Windows will then show the typical yellow "User Account Control" dialog box, confirming you wish to install. Click Yes.
- The GUIsliceBuilder setup wizard will launch, at which you can click **Next >**
  - ![image](https://user-images.githubusercontent.com/8510097/50730137-ba00e500-10fa-11e9-8475-a8e030e1200c.png)
- A License Agreement dialog will be shown, simply reminding users that this is free software with no restrictions (per the MIT License). Click on "I accept the agreement" and **Next >**.
- The user will then be presented with a choice for the GUIslice project folder. It is strongly recommended to select your Arduino Sketchbook folder. For example:
  - ![image](https://user-images.githubusercontent.com/8510097/50730159-309de280-10fb-11e9-8dbb-c3ee08e074f0.png)
- Next, the installer will ask for the location where Java was installed. This will configure the JAVA_HOME environment variable to point to the correct location so that the Builder can find it. Please enter the location that was identified in an earlier step (eg. See Option A above).
  - ![image](https://user-images.githubusercontent.com/8510097/50730189-b1f57500-10fb-11e9-9d0c-0cfa779df90e.png)
- The wizard will then ask for the location that the Builder executable should be installed. Normally, the program would be installed into the Program Files directory:
  - ![image](https://user-images.githubusercontent.com/8510097/50730192-e2d5aa00-10fb-11e9-8a45-20ba2095428a.png)
- Next, the wizard will ask if you'd like to create a desktop shortcut for the GUIslice Builder.
- Finally, the Wizard will confirm the settings, at which point you can click on **Install**
  - The installation will start, and usually complete in a couple seconds.

## Launching GUIslice Builder ##
Provided that the installation above was completed successfully, you can now launch the GUIslice Builder.
- In most cases, the GUIsliceBuilder will appear on the Start Menu.
- Please note: due to a minor bug, you may find it located under "&" / "(Default)". This will be fixed in an upcoming version of the Builder.
  - ![image](https://user-images.githubusercontent.com/8510097/50730292-b96a4d80-10fe-11e9-9733-450735222d34.png)
- Alternately, you can double-click on the Builder from the Desktop if you enabled that during installation.
  - ![image](https://user-images.githubusercontent.com/8510097/50730301-e6b6fb80-10fe-11e9-8190-22ae65ee97ef.png)


