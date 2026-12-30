# projectM as used in VISKØP

This is the source code of the MilkDrop engine in the Android app VISKØP. It is projectM, made by the projectM team and its contributors (see `AUTHORS.txt`), under the GNU Lesser General Public License 2.1 (see `LICENSE.txt`). VISKØP itself is not in here.

It is the code of 10 October 2026, commit [349b7cc](https://github.com/projectM-visualizer/projectm/tree/349b7cc2db312d47cef6be24c6856ced6643a385), with projectm-eval at [22fb0cf](https://github.com/projectM-visualizer/projectm-eval/tree/22fb0cfd8f2dfbcd2b68f2443e7f44e19b32c09a) copied into `vendor/projectm-eval`.

## What was changed

One file, in October 2026: `src/libprojectM/ProjectM.cpp`. In `RenderFrame`, the bass, mid, treble and volume that presets read are multiplied by the beat sensitivity. A note at the top of that file says so too.

## How it is built

As `libprojectM-4.so`, a library of its own in the app, for arm64-v8a, with Android NDK 27.1.12297006, `ANDROID_STL=c++_shared` and these CMake options:

```
BUILD_SHARED_LIBS=ON
ENABLE_PLAYLIST=OFF
ENABLE_SDL_UI=OFF
BUILD_TESTING=OFF
BUILD_DOCS=OFF
ENABLE_SYSTEM_GLM=OFF
ENABLE_SYSTEM_PROJECTM_EVAL=OFF
ENABLE_CXX_INTERFACE=OFF
```

The licenses in this folder apply to all of it. The original project lives at https://github.com/projectM-visualizer/projectm.
