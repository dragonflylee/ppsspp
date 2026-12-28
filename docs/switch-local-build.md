# Building the Switch standalone app locally

How to build `PPSSPPSDL.nro` on a Linux host with a native devkitPro install, without Docker.
This is the same three stages as the `build_switch_standalone` job in
[.github/workflows/build.yml](../.github/workflows/build.yml) (toolchain, SDL3, then PPSSPP), just
run directly on the machine. See [switch.md](switch.md) for the Docker version and for what runs on
the Switch once you have the `.nro`.

## What you need

- devkitPro's devkitA64 for the Switch: devkitA64, libnx, the CMake toolchain file
  (`$DEVKITPRO/cmake/Switch.cmake`) and the Switch portlibs.
- A checkout of p-sam's SDL3 Switch port on the `switch-sdl-3.4.12-audout` branch
  (https://github.com/p-sam/SDL), at commit `656b5a7` or later. CI pins
  `SWITCH_SDL_SHA=656b5a746340a038803db61eb07d3ea40fba049f`; the touch and audio fixes PPSSPP needs
  went in there.

## The toolchain

Install it with devkitPro's pacman (the package names are the same as inside the image):

```bash
dkp-pacman -S devkitA64 libnx switch-dev switch-cmake
```

After install, the environment should have:

```
DEVKITPRO=/opt/devkitpro      # or wherever you installed it
```

and `$DEVKITPRO` must contain `devkitA64/`, `libnx/`, `cmake/Switch.cmake` and `portlibs/switch/`.
`dkp-pacman` (not `pacman`) is the wrapper that points at devkitPro's own repositories.

## Submodules

The Switch standalone build only needs these of the submodules; the rest (Android-only, macOS,
libretro, test data) can be skipped:

```bash
git submodule update --depth 1 --init ext/armips ext/cpu_features ext/glslang ext/lua \
    ext/SPIRV-Cross ext/rcheevos ext/zstd ext/libchdr ext/aemu_postoffice \
    ext/rapidjson ext/nanosvg ext/miniupnp ext/OpenXR-SDK libretro/libretro-common
```

## Stage 1: build and install SDL3

Same flags as CI: static, release, no tests and no examples. The source tree here
(`/home/dietpi/projects/SDL`) already has the branch checked out; `git log -1` should show
`656b5a7` or later on `switch-sdl-3.4.12-audout`.

```bash
cmake -S /home/dietpi/projects/SDL -B /home/dietpi/projects/SDL/build-sdl \
    -DCMAKE_TOOLCHAIN_FILE=$DEVKITPRO/cmake/Switch.cmake \
    -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/home/dietpi/projects/switch-sdl-prefix \
    -DSDL_SHARED=OFF -DSDL_STATIC=ON -DSDL_TESTS=OFF -DSDL_EXAMPLES=OFF
cmake --build /home/dietpi/projects/SDL/build-sdl -j$(nproc)
cmake --install /home/dietpi/projects/SDL/build-sdl
```

That produces `libSDL3.a` and installs headers, the library and the CMake package files into
`/home/dietpi/projects/switch-sdl-prefix`. Remember that path: the PPSSPP configure below passes it
as `CMAKE_PREFIX_PATH`.

The configure summary should list `switch` among the video, audio and joystick drivers. If it
doesn't, the toolchain file was missed and the build is for the host, not the console.

## Stage 2: build PPSSPP

Same flags as the CI job, with the local prefix plugged in, plus the include path that the build
files forget (see below).

```bash
cd /home/dietpi/projects/ppsspp
CXXFLAGS="-isystem /opt/devkitpro/portlibs/switch/include" \
CFLAGS="-isystem /opt/devkitpro/portlibs/switch/include" \
cmake -B build-switch -DCMAKE_TOOLCHAIN_FILE=$DEVKITPRO/cmake/Switch.cmake \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_PREFIX_PATH=/home/dietpi/projects/switch-sdl-prefix -DUSE_LIBNX=ON
cmake --build build-switch -j$(nproc) --target PPSSPPSDL_nro
```

**Why the include path is needed.** `Common/GPU/OpenGL/GLSwitch.h` includes `<GL/glext.h>`.
switch-mesa keeps its `GL` and `EGL` headers in `/opt/devkitpro/portlibs/switch/include`. The
Switch toolchain file puts `portlibs/switch` on CMake's *find* path but not on the compiler's
include path, and the `USE_LIBNX` branch sets `OPENGL_LIBRARIES` itself instead of calling
`find_package(OpenGL)`, so nothing else adds it. Without it the build stops at
`GL/glext.h: No such file or directory`.

**Pass the include path through the `CXXFLAGS`/`CFLAGS` environment variables, not through
`-DCMAKE_CXX_FLAGS=...`/`-DCMAKE_C_FLAGS=...` on the command line.** Those command-line variables
*replace* the toolchain's `CMAKE_CXX_FLAGS_INIT`, which is where the Switch platform flags live
(`-D__SWITCH__`, `-mcpu=cortex-a57+crypto`, `-mtp=soft`, ...). With them gone, the build fails later
with `sys/mman.h: No such file or directory`, because `Common/MemoryUtil.h` only skips that include
under `__SWITCH__`. The environment variables are appended to the platform flags instead of
replacing them.

The result is `build-switch/PPSSPPSDL.nro`. FFmpeg is the bundled one (`ext/ffmpeg-build`); its
`config.h` has a `__SWITCH__` case for what newlib and libnx don't have.

## Stage 3: deploy

Copy `PPSSPPSDL.nro` to `/switch/ppsspp/` on the SD card, and the repository's `assets` folder to
`/switch/ppsspp/assets`. Configuration and the memory stick live under `/switch/ppsspp/` too. The
deploy and run notes in [switch.md](switch.md#running-it) (nxlink, logging, Ryujinx) apply to this
build unchanged.

With the SD card's ftp server reachable, upload the nro over it:

```bash
curl -T build-switch/PPSSPPSDL.nro "ftp://192.168.31.11:5000/switch/ppsspp/PPSSPPSDL.nro"
```

The `sdmc%3A` is the URL-encoded `sdmc:` volume name.

## Keeping in step with CI

CI bumps the SDL3 commit from time to time; it's the `SWITCH_SDL_SHA` env var at the top of the
`build_switch_standalone` job. Move the local checkout to the same commit and rebuild the prefix
when that happens, so a local build matches what the job produces:

```bash
cd /home/dietpi/projects/SDL
git fetch --depth 1 https://github.com/p-sam/SDL $SWITCH_SDL_SHA
git checkout FETCH_HEAD
```

The Docker image digest in the job is the other pin to watch: the Switch toolchain packages and the
CMake toolchain file come from it, and a native install can drift from it over time.
