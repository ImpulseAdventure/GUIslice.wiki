[Overview](https://github.com/ImpulseAdventure/GUIslice/wiki) > [Installing on Raspberry Pi](https://github.com/ImpulseAdventure/GUIslice/wiki/Installing-GUIslice-on-Raspberry-Pi) >

The PiTFT install script includes a basic installation of the tslib touch library.
We will start by testing to see if it can communicate with your touch display correctly.

*Please note that this page is in the process of being updated, so please check back in the next couple days.*

## Basic tslib test
```sh
ls -l /dev/input/touchscreen
sudo evtest /dev/input/touchscreen
```
- ![image](https://user-images.githubusercontent.com/8510097/51083145-fe2b5100-16c9-11e9-949e-f2221aa8efb9.png)
- Now touch the display and ensure coordinates are being written to the console:
- ![image](https://user-images.githubusercontent.com/8510097/51083148-113e2100-16ca-11e9-846c-0b188d18e256.png)

## Install tslib from sources
In order to enable libraries such as GUIslice to use tslib, we need to build the library from sources.
- Install the prerequisites:
  - `sudo apt-get install git automake libtool`
- Now compile and install tslib:
```sh
cd ~/dev
			git clone git://github.com/kergoth/tslib.git
cd tslib
./autogen.sh
./configure
make
sudo make install	
```
- ![image](https://user-images.githubusercontent.com/8510097/51083177-709c3100-16ca-11e9-9aaa-4035b636e043.png)
- Now we can proceed by using ev_test:
- `sudo ev_test /dev/input/touchscreen`

## Set up local library
- `sudo cp -P /usr/local/lib/libts* /usr/lib/arm-linux-gnueabihf/`

## Test with ts_print
- `sudo TSLIB_FBDEVICE=/dev/fb1 TSLIB_TSDEVICE=/dev/input/touchscreen ts_print`
- ![image](https://user-images.githubusercontent.com/8510097/51083200-c7096f80-16ca-11e9-8127-1dff36482748.png)

# Run GUIslice examples
```sh
cd ~/dev
cd GUIslice/examples/linux
make ex04_lnx_ctrls
sudo ./ex04_lnx_ctrls
```

