Return to: [GUIslice Overview](https://github.com/ImpulseAdventure/GUIslice/wiki)

# Installing & Running on Raspberry Pi

## Installing Prerequisites
- Installing **Raspbian** and **PiTFT** configuration
  - The following was written for the PiTFT 2.8" display, but a similar setup should accommodate other displays (such as WaveShare)
  - [Installing PiTFT on Raspberry Pi](https://github.com/ImpulseAdventure/GUIslice/wiki/Install-PiTFT-on-Raspberry-Pi)
- Installing **SDL1.2**
  - [Installing SDL 1.2 for Raspberry Pi](https://github.com/ImpulseAdventure/GUIslice/wiki/Install-SDL-on-Raspberry-Pi)
- Installing **tslib**
  - In my experience, it seems that the native SDL touch handling is not very reliable. Instead, I recommend that the tslib library is installed instead:
  - [Installing tslib for Raspberry Pi](https://github.com/ImpulseAdventure/GUIslice/wiki/Install-tslib-on-Raspberry-Pi)

- Old Archived Installation pages
  - The original installation guide pages can be located at:
  - [Installing PiTFT in LINUX](http://impulseadventure.com/elec/rpi-install-pitft.html)
  - [Installing SDL 1.2 for Raspberry Pi](http://impulseadventure.com/elec/rpi-install-sdl.html)
  - [Installing tslib for Raspberry Pi](http://impulseadventure.com/elec/rpi-install-tslib.html)

## Installing GUIslice
- Download the GUIslice library
  - Clone the repository: `git clone https://github.com/ImpulseAdventure/GUIslice`
- Modify the GUIslice config file (`GUIslice_config.h`) in the /src folder
  - See the section [Configuring GUIslice](https://github.com/ImpulseAdventure/GUIslice/wiki/Configuring-GUIslice) for details

## Compiling GUIslice
GUIslice comes with a Makefile that can be used directly with the make command. However, it is also possible to auto-generate a Makefile via `cmake`. The following summarizes the two approaches.
### Method 1: Compiling with built-in Makefile
```sh
cd examples/linux
make all
```

### Method 2: Auto-generating Makefile with cmake
```sh
cd examples/linux
cmake .
make
```
- TODO: Fix the recommendations here to include a make target and include `examples/CMakeLists.txt`

## Running GUIslice
- Compile the examples
- Run the examples
```sh
sudo ./ex02_lnx_btn_txt
```
