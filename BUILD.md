# Building Homebrew Mania Lite v1.1

This source snapshot is from the public 0038-800px-Holds gameplay workspace.
Use devkitPro/devkitARM with libctru, Citro2D, Citro3D,
libpng, libjpeg-turbo, zlib, libvorbisidec, libogg and libmpg123 (3DS portlibs).
The bundled generated art headers are from the public build.
From the extracted source directory:

```sh
export DEVKITPRO=/opt/devkitpro
export DEVKITARM="$DEVKITPRO/devkitARM"
export PATH="$DEVKITARM/bin:$DEVKITPRO/tools/bin:$PATH"
make -j2 APP_TITLE="Homebrew Mania Lite" APP_DESCRIPTION="Version 1.1" APP_AUTHOR="Ryonsagain"
```

The resulting 3DSX uses the same gameplay source but is not necessarily
byte-identical to the distributed package (toolchain and icon metadata may differ).
The official release retains the verified 0038 game code and the approved RC6 CIA banner.
