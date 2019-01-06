Return to [GUIslice Builder documentation](https://github.com/ImpulseAdventure/GUIslice/wiki/GUIslice-Builder)

# Installing GUIslice Builder on LINUX #

*The following instructions for LINUX users will be updated shortly.*

*These instructions may not reflect the latest installation process in version `0.10.4-beta7`.*

**EMAIL SUPPORT**: During the beta, please feel free to send an email to *guislice@gmail.com* with any comments, questions or suggestions you might have


If you are not using Arduino's IDE you will need to download a Java runtime, otherwise jump to [GUIslice Builder Setup](https://github.com/ImpulseAdventure/GUIslice/wiki/Builder-_-Installation-_-LINUX#guislice-builder-setup).

You can download Java 8 JRE by opening a terminal and using:

```bash
sudo add-apt-repository ppa:openjdk-r/ppa
sudo apt-get update

sudo apt install openjdk-8-jre
```

## GUIslice Builder Setup ##

GUIslice Builder binary location:
- In the latest [Release Notes](https://github.com/ImpulseAdventure/GUIslice/releases) under *Assets*, you will find `builder-linux64-X.Y.Z.zip`:
  - [builder-linux64-0.10.4-beta7.tar.gz](https://github.com/ImpulseAdventure/GUIslice/releases/download/v0.10.4/builder-linux64-0.10.4-beta7.tar.gz)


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

## Running GUIslice Builder ##
You can try the builder by: 
`./GUIslice.sh`

