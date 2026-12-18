# AstroMenace

* [Build (Windows)](#build-windows)
* [Build (macOS, Linux, BSD)](#build-macos-linux-bsd)
* [Installation (Windows)](#installation)

---
# This is a quick and dirty fork of AstroMenace 1.4.3 made using ChatGPT "Luna". The excellent team at Viewizard won't support this code and I am not supporting it either. You have been warned.

That said, it works pretty well for me. :^)

If you have gotten this far you probably already know what a great game AstroMenace is. If you don't, check out the [AstroMenace website](https://viewizard.com/).

[AstroMenace on YouTube, a video is worth a thousand words.](https://www.youtube.com/watch?v=ysY9vKKisbo&index=1&list=PLrWi_GXhwHyznYT19oAQL4zNldlVXFlj2)

This fork is targeted at making the Windows version of AstroMenace run on screens with a resolution higher than 1920x1080, particlarly ultrawide displays. If you build this version and run it on a display that is wider than 16∶9 and turn on "Fullscreen" (Options/Advanced/Video & Audio) the program will detect the display resolution and create a viewport with the full display height which has the propotions 16:9. There will be black bars to the left and right, but otherwise it seems to run correctly.

The code is posted here with the hope it will be useful to someone. It is released under the same licences as the original:
- Creative Commons Attribution-ShareAlike 4.0 (CC BY-SA 4.0)
- GPL 3.0
- SIL OPEN FONT LICENSE 1.1

The text of these licences can be found in the "licences" directory.
## Build (Windows)

To make things easier for myself I have it building via VSCode. If you have VSCcode and MSYS2 installed, adjust the contents of CMakePresets.json to match your MSYS2 installation path and build type. Note that I use "ucrt64". You don't have to.

*What follows are the instructions from the original readme tweaked so that the prebuilt libraries will be found by wget.*

- Install MSYS2 from https://www.msys2.org (follow step-by-step instructions on the first page in order to install MSYS2)

**For Windows 32-bit build.** Start `MSYS2` > `MSYS2 MINGW32` terminal session from `Start` menu. Install all necessary packages and download prebuilt dependencies:
```
cd ~/
```
```
pacman -S git unzip mingw-w64-i686-{toolchain,make,cmake,ninja}
```
The prebuilt libraries used to be available at http$://github.com/viewizard/astromenace-windows-prebuilt-dependencies/releases/download/latest/prebuilt_dep_mingw_32bit.zip

They can now be dowloaded via:
```
wget https://github.com/viewizard/astromenace-windows-prebuilt-dependencies/releases/download/v3/prebuilt_dep_mingw_32bit.zip
```
```
unzip ./prebuilt_dep_mingw_32bit.zip
```
**For Windows 64-bit build.** Start `MSYS2` > `MSYS2 MINGW64` terminal session from `Start` menu. Install all necessary packages and download prebuilt dependencies:
```
cd ~/
```
```
pacman -S git unzip mingw-w64-x86_64-{toolchain,make,cmake,ninja}
```
The prebuilt librares used to be available at http$://github.com/viewizard/astromenace-windows-prebuilt-dependencies/releases/download/latest/prebuilt_dep_mingw_64bit.zip

They can be dowloaded via:
```
wget https://github.com/viewizard/astromenace-windows-prebuilt-dependencies/releases/download/v3/prebuilt_dep_mingw_64bit.zip
```
```
unzip ./prebuilt_dep_mingw_64bit.zip
```

- Clone git with latest source files
```
git clone https://github.com/viewizard/astromenace.git
```
- Compile game binary (game data file will be created automatically):
```
mkdir ~/astromenace/build
```
```
cd ~/astromenace/build
```
**For Windows 32-bit build:**
```
cmake .. -G Ninja -DCMAKE_INSTALL_PREFIX=$PWD/../bin -DCMAKE_BUILD_TYPE=Release -DDEPS_PATH=$PWD/../../prebuilt_dep_mingw_32bit
```
**For Windows 64-bit build:**
```
cmake .. -G Ninja -DCMAKE_INSTALL_PREFIX=$PWD/../bin -DCMAKE_BUILD_TYPE=Release -DDEPS_PATH=$PWD/../../prebuilt_dep_mingw_64bit
```
```
cmake --build . --target install
```
- Create desktop shortcut or start AstroMenace
```
~/astromenace/bin/astromenace
```
Note, in case of default MSYS2 path, all AstroMenace binary files will be stored in folder `C:\msys64\home\user\astromenace\bin`. You can copy these files to a folder you want and remove MSYS2 from your system.

## Build (macOS, Linux, BSD)

I'm interested to know whether this code can build and work as well on Linux or MacOS as it does for me on Windows. According to ChatGPT it should. If it works for you let me know.

## Installation (Windows)

The executable "astromenace.exe" will be generated in "*path to your project directory*/build/windows-release/" or "build/windows-debug/". To use it
- first go to the original AstroMenace install directory, typically something like "C:\Program Files\Astromenace"
- rename the original "astromenace.exe" to some temp name so you can get it back
- copy your new version to the install directory.

