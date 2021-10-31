This is a library that is already pre-compiled and made available through our mirrors,
for development or debugging purposes, you can compile the library yourself, to take into account that require some dependencies (fribidi, harfbuzz) that are provided by our Kodi build system.

# Build steps

## 1. Preparing the Windows development environment for Kodi

Follow Windows documentation available in Kodi repository (https://github.com/xbmc/xbmc/blob/master/docs/README.Windows.md) **until to point 3 included (Get the source code)**.

Follow the **point 4 (Set up the build environment)** until to the step to download the dependencies, and _skip all other steps_ ("download and setup the build environment for libraries" and "build FFmpeg").

## 2. Build libass manually

Change to your home directory:
```
cd %userprofile%
```

Clone current Kodi libass master branch:
```
git clone https://github.com/xbmc/libass libass
```

Change to build directory:
```
cd libass
```

Set up the build environment, libass can be built as either a normal 32bit or 64bit, UWP 32bit and 64bit and UWP ARM 32bit:

Configure build for 64bit:
```
cmake -G "Visual Studio 16 2019" -A x64 -T host=x64 -DCMAKE_INSTALL_PREFIX=%userprofile%\kodi\project\BuildDependencies\x64 -S . -B build-lib
```

Or configure build for 32bit:
```
cmake -G "Visual Studio 16 2019" -A x32 -T host=x64 -DCMAKE_INSTALL_PREFIX=%userprofile%\kodi\project\BuildDependencies\x64 -S . -B build-lib
```

**For Visual Studio 2017:**

Replace:
```
-G "Visual Studio 16 2019"
```
With:
```
-G "Visual Studio 15 2017"
```

Build libass: Build a `Debug` binary:
```
cmake --build build-lib --config "Debug"
```
Or build a `Release` binary:
```
cmake --build build-lib --config "Release"
```

You can get the builded library files, by open the folder
`%userprofile%\libass\build-lib\Debug\`
or
`%userprofile%\libass\build-lib\Release\`

**NOTE:** If there are no builded files, in the libass folder open `CMakeLists.txt` then edit the line
```
add_library(libass
```
to
```
add_library(libass SHARED
```
and run the build again.

To test your builded libass, replace the existent library to the Kodi main directory.

**NOTE:** In case of API changes in libass _includes_ files, it will be necessary to update the relative _includes_ files in the Kodi sources directory, and then make an appropriate build of Kodi to test the self-builded libass.