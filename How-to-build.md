This is a library that is already pre-compiled and made available through our mirrors. For development or debugging purposes, you can compile the library yourself - take into account that this require some dependencies (fribidi, harfbuzz) that are provided by our Kodi build system.

# Build steps

## 1. Preparing the Windows development environment for Kodi

Follow the Windows documentation available in the Kodi repository (https://github.com/xbmc/xbmc/blob/master/docs/README.Windows.md) **up to point 3 inclusive (Get the source code)**.

Follow **point 4 (Set up the build environment)** until the step in which you download the dependencies, and then _skip all other steps_ ("download and setup the build environment for libraries" and "build FFmpeg").

## 2. Build libass manually

Change to your home directory:
```
cd %userprofile%
```

Clone the current Kodi libass master branch:
```
git clone https://github.com/xbmc/libass libass
```

Change to the build directory:
```
cd libass
```

Set up the build environment. libass can be built as a normal 32-bit or 64-bit, UWP 32-bit and 64-bit, and UWP ARM 32-bit:

Configure build for 64bit:
```
cmake -G "Visual Studio 16 2019" -A x64 -T host=x64 -DCMAKE_INSTALL_PREFIX=%userprofile%\kodi\project\BuildDependencies\x64 -DBUILD_SHARED_LIBS=1 -S . -B build-lib
```

Or configure build for 32bit:
```
cmake -G "Visual Studio 16 2019" -A x32 -T host=x64 -DCMAKE_INSTALL_PREFIX=%userprofile%\kodi\project\BuildDependencies\x64 -DBUILD_SHARED_LIBS=1 -S . -B build-lib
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

You can get the built library files by opening the folder
`%userprofile%\libass\build-lib\Debug\`
or
`%userprofile%\libass\build-lib\Release\`

To test your built libass, replace the existing library that can be found in the main Kodi directory.

**NOTE:** In case of API changes in libass _includes_ files, you will need to update the relative _includes_ files in the Kodi sources directory, and then make an appropriate build of Kodi to test your self-built libass.

**NOTE 2:** If when building compiler return an _error cannot open_ `C:\code\kodi-deps\package\x64\freetype\lib\freetype.lib` file, then open in your sources folder `build-lib\libass.vcxproj` file with an text editor and remove all paths occurrences. Save and rebuild. This happens due to Kodi prebuild libraries builded on a different machine.
