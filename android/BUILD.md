# Pladovia for Android – building

Needs JDK 21, Android SDK platform 36, NDK 28.2.13676358 and CMake 3.31.6 (SDK manager), Gradle 8.14.3.

    cd android
    gradle :app:assembleRelease      # APK
    gradle :app:bundleRelease        # AAB for the store

| Module / folder | Content |
|---|---|
| `core/src/main/cpp` | libretro host, drawing (OpenGL ES 2), sound (AAudio), `bench.cpp` = speed test on the command line |
| `core/src/main/java` | user interface (Jetpack Compose), library, sessions, touch buttons, controllers |
| `core/src/main/jniLibs/arm64-v8a` | emulation cores, not part of the source archive, see below |
| `core/src/main/assets` | privacy notice, notes, licence texts |
| `app` | application id, icon, signing |

## Emulation cores

The source code of all cores is in the folder `cores` of the source archive. The ZIP comment of each archive holds the commit.

**mGBA** with `cores/mGBA-pladovia.patch`: CMake options in `cores/SOURCES.txt`, NDK tool chain file as below.
Copy the result as `libmgba_libretro.so`.

**melonDS DS** 1.4.0 with the change `cores/melonDS-pladovia.patch` (the software 3D renderer shares the scanlines of a picture between several
threads; the pictures are identical). The DSi key constants are already removed in the melonDS archive. Unpack that archive as
`bm/_deps/melonds-src` first, then (`<bm>` = full path of `bm`):

    cmake -S melonds-ds -B bm -G Ninja -DCMAKE_BUILD_TYPE=Release \
      -DFETCHCONTENT_SOURCE_DIR_MELONDS=<bm>/_deps/melonds-src \
      -DCMAKE_TOOLCHAIN_FILE=<ndk>/build/cmake/android.toolchain.cmake \
      -DANDROID_ABI=arm64-v8a -DANDROID_PLATFORM=android-26 -DANDROID_STL=c++_static \
      -DCMAKE_INTERPROCEDURAL_OPTIMIZATION=ON -DCMAKE_C_FLAGS=-mtune=cortex-a76 -DCMAKE_CXX_FLAGS=-mtune=cortex-a76
    patch -p1 -d bm/_deps/melonds-src -i <path>/melonDS-pladovia.patch
    patch -p1 -d bm/_deps/melonds-src -i <path>/melonDS-names.patch
    patch -p1 -d melonds-ds -i <path>/melonds-ds-pladovia.patch
    cmake --build bm
    llvm-strip -o libmelondsds_libretro.so bm/src/libretro/melondsds_libretro_android.so

The first command downloads the other dependencies at the commits listed in `cores/SOURCES.txt`; the same archives are included here.

## Signing

`app/build.gradle.kts` signs with a local test key if `../_werkzeuge/test-signing.jks` exists, otherwise the packages stay unsigned.
Use your own key for publishing.
