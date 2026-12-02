---
title: Porting modules to macOS and Linux
description: Why SynthEdit's export log marks a module "Windows only", and how to build your C++ module for macOS and Linux and package it as one universal bundle so your exported plugins work on every platform.
---

A module you compile on Windows is a Windows DLL. SynthEdit on Windows loads it and exports a
working Windows plugin, but the **macOS** plugin from the same export is written without it, and
so is anything you export on Linux. The module itself has to be built for each platform first.

This page covers what to change in the module, how to build it for all three platforms, and how
to package the results so one export produces working plugins everywhere. The examples use the
GMPI SDK; [SDK3 modules](#sdk3-modules-sem) work the same way.

## The "Windows only" note

Every export writes a log listing the modules the plugin needs. On Windows it is at
`Documents\SynthEdit Projects\Mac Export\export_log.txt`:

```
SEM files required for plugin
Dynamics.sem                  [Copied]
MyFilter.gmpi                 [Copied] (Windows only)
```

| Log entry | Meaning |
|---|---|
| `[Copied]` | The module has a macOS build for both Intel and Apple Silicon. Nothing to do. |
| `[Copied] (Windows only)` | SynthEdit found no macOS build of this module. The macOS VST3 and Audio Unit are exported without it and won't work properly. |
| `[Copied] (X86_64 only)` or `(ARM64 only)` | There is a macOS build, but for one kind of Mac only. Build it [universal](#macos). |

The Windows plugin is fine in every case. If you only release for Windows, you can ignore the
note.

SynthEdit counts a module as having a macOS build only when it is installed as a **universal
bundle**: a folder that holds the binaries for each platform, plus the module's XML. A lone
`MyFilter.gmpi` file is always Windows only. The rest of this page is how to make that bundle.

## Step 1: Make the code portable

Most modules need few changes or none, as long as they stick to standard C++ and the SDK. Code
written on Windows, by a person or by an AI assistant, tends to break on the other platforms in
the same handful of ways:

- **Windows APIs.** `<windows.h>`, `HWND`, GDI, the registry, `CoInitialize`, `_beginthread`.
  Use standard C++ instead: `<thread>`, `<filesystem>`, `<chrono>`, `<fstream>`.
- **Microsoft-only functions and keywords.** `fopen_s`, `sprintf_s`, `strcpy_s`, `_wfopen`,
  `__declspec`, `__forceinline`, `_aligned_malloc`, `#pragma comment(lib, ...)`.
- **Missing includes.** Visual Studio's headers pull each other in, so code compiles there
  without `<cstring>`, `<cmath>`, `<memory>`, `<atomic>` or `<climits>`. GCC and Clang need each
  one you use. Write `std::isfinite`, `std::abs` and friends with the `std::` prefix.
- **Filename case.** `#include "myfilter.h"` finds `MyFilter.h` on Windows and fails on Linux.
  The same goes for filenames in `CMakeLists.txt`.
- **SSE intrinsics.** Apple Silicon Macs are ARM, so `<xmmintrin.h>` code doesn't compile for
  them. Write plain C++ (the compiler vectorises simple loops), or keep a plain fallback behind
  `#if defined(__SSE2__)`.
- **Type sizes.** `long` is 32 bits on Windows and 64 elsewhere; `wchar_t` is 16 bits on Windows
  and 32 elsewhere. Use `int32_t` / `int64_t`, and UTF-8 `std::string` for text.
- **File paths.** Use forward slashes, and never a hard-coded `C:\`.
- **Graphics.** Draw only with the SDK's own drawing API, which runs on all three platforms.
  A GUI that calls GDI or Direct2D directly is Windows only.

If an AI assistant wrote the module, give it this list and ask it to check the source against it.

## Step 2: Put the XML in its own file

SynthEdit on Windows can't run a macOS binary to ask what the module is, so it reads the
module's XML from the bundle instead. That means the XML has to exist as a file, not only as a
string inside the `.cpp`.

For a module called `MyFilter`:

1. Move the XML out of `MyFilter.cpp` into `MyFilter.xml`, wrapped in a `<PluginList>` element.
2. Register the class by its id alone. The id must match the XML's `<Plugin id="...">` exactly:

   ```cpp
   auto r = Register<MyFilter>::withId("My Filter");
   ```

3. Add `MyFilter.rc` and `resource.h`, which compile the XML into the Windows build:

   ```c
   // MyFilter.rc
   #include "resource.h"
   IDR_GMPXML1             GMPXML                  "MyFilter.xml"
   ```

   ```c
   // resource.h
   #define IDR_GMPXML1                     1
   ```

4. In the module's `CMakeLists.txt`, add `HAS_XML`, and one line that puts the XML inside the
   macOS bundle:

   ```cmake
   gmpi_plugin(
       PROJECT_NAME ${PROJECT_NAME}
       HAS_DSP
       HAS_XML
       FORMATS_LIST GMPI
       SOURCE_FILES
           ${PROJECT_NAME}.cpp
           resource.h
   )

   # macOS: ship the XML in the bundle's Resources folder, where SynthEdit reads it.
   set_source_files_properties(${PROJECT_NAME}.xml PROPERTIES MACOSX_PACKAGE_LOCATION Resources)
   ```

The XML file must be named after the module (`MyFilter.xml` for `MyFilter.gmpi`). A complete
working example is
[Gain_with_resource_xml](https://github.com/JeffMcClintock/GMPI-plugins/tree/main/plugins/Gain_with_resource_xml)
in the GMPI-plugins repo.

## Step 3: Build for each platform

The module builds with CMake on every platform:

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release -S .
cmake --build build --config Release
```

You don't need a Mac or a Linux machine. **GitHub Actions** provides all three for free; see
[Building modules with GitHub Actions](../building-modules-with-github-actions/) for a complete
walkthrough of the Windows and macOS builds.

### Windows

Produces `MyFilter.gmpi`, a single file.

### macOS

Produces `MyFilter.gmpi`, a bundle (a folder). Build it **universal**, for Intel and Apple
Silicon, by setting this near the top of the master `CMakeLists.txt`, before `project()`:

```cmake
set(CMAKE_OSX_DEPLOYMENT_TARGET "10.15" CACHE STRING "Minimum macOS deployment version")
set(CMAKE_OSX_ARCHITECTURES "x86_64;arm64" CACHE STRING "macOS build architectures" FORCE)
```

### Linux

Produces `MyFilter.gmpi`, a single file, with `MyFilter.gmpi.xml` beside it. Build on
**Ubuntu 24.04**: that gives a module that runs on every system SynthEdit for Linux supports.
A module built on a newer distribution may not load on an older one.

```bash
sudo apt-get install ninja-build g++-14
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_C_COMPILER=gcc-14 -DCMAKE_CXX_COMPILER=g++-14 -S .
cmake --build build
```

### All three on GitHub Actions

One job builds each platform, and a second merges the results (Step 4):

```yaml
jobs:
  build:
    name: ${{ matrix.name }}
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        include:
          - name: windows
            os: windows-latest
          - name: macos
            os: macos-latest
          - name: linux
            os: ubuntu-24.04
            cmake-args: -G Ninja -DCMAKE_C_COMPILER=gcc-14 -DCMAKE_CXX_COMPILER=g++-14
    steps:
      - uses: actions/checkout@v4
      - if: ${{ matrix.name == 'linux' }}
        run: sudo apt-get update && sudo apt-get install -y ninja-build g++-14
      - run: cmake -B build -DCMAKE_BUILD_TYPE=Release ${{ matrix.cmake-args }} -S .
      - run: cmake --build build --config Release
      - uses: actions/upload-artifact@v4
        with:
          name: modules-${{ matrix.name }}
          path: build/**/*.gmpi

  bundle:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/download-artifact@v4
      - run: python3 merge_bundles.py modules-macos modules-windows universal modules-linux
      - uses: actions/upload-artifact@v4
        with:
          name: universal-modules
          path: universal
```

`merge_bundles.py` is the script the Community Modules use. Copy it into your repo from
[CommunityModules/.github/scripts](https://github.com/JeffMcClintock/CommunityModules/blob/master/.github/scripts/merge_bundles.py).

## Step 4: Make the universal bundle

A universal bundle is the macOS bundle with the other platforms' binaries added in their own
folders:

```
MyFilter.gmpi/                     ← a folder
└─ Contents/
   ├─ Info.plist
   ├─ MacOS/
   │  └─ MyFilter                  ← macOS binary (Intel + Apple Silicon)
   ├─ Resources/
   │  └─ MyFilter.xml              ← the module's XML (Step 2)
   ├─ x86_64-win/
   │  └─ MyFilter.gmpi             ← Windows binary
   └─ x86_64-linux/
      └─ MyFilter.gmpi             ← Linux binary
```

The merge script builds this for you. To do it by hand, start from the macOS build's
`MyFilter.gmpi` folder, create `x86_64-win` and `x86_64-linux` inside `Contents`, and copy the
Windows and Linux `MyFilter.gmpi` files into them. Keep the names exactly as shown: each binary
is named after the bundle.

You can leave a platform out. A bundle with only the `MacOS` and `x86_64-win` folders exports
for Windows and macOS.

## Step 5: Install it and export again

Install the **whole folder**, the same on every platform:

| | Modules folder |
|---|---|
| **Windows** | `C:\Program Files\Common Files\SynthEdit\modules\` |
| **macOS** | `/Library/Audio/Plug-Ins/GMPI/` |
| **Linux** | `~/.local/share/SynthEdit/modules/` |

On Windows, delete the old single-file `MyFilter.gmpi` first, so the folder takes its place.
Restart SynthEdit, export again, and open `export_log.txt`. The module should now read:

```
MyFilter.gmpi                 [Copied]
```

Then test the exported plugin on a real Mac before you release it. A module that compiles for
macOS can still behave differently there. Before you share a macOS plugin it must also be
[code-signed and notarized](../creating-vst-plugins/#code-signing-and-notarization-on-macos),
and that includes the modules inside it.

## Linux plugins

SynthEdit on Windows and macOS exports Windows and macOS plugins, not Linux ones. A Linux
plugin is exported **on Linux**; see
[Exporting on Linux](../creating-vst-plugins/#exporting-on-linux). The module has to be
installed on that Linux machine first, either as the universal bundle or as the plain
`MyFilter.gmpi` file from the Linux build.

## SDK3 modules (.sem)

Everything above applies to modules written with the older SDK3, with `.sem` in place of
`.gmpi`. Their XML is already a separate file, so Step 2 is done. The
[Community Modules](https://github.com/JeffMcClintock/CommunityModules) repo builds some twenty
SDK3 and GMPI modules for all three platforms and merges them this way; its CMake files and
workflow are a working reference.

One limit: an SDK3 module whose GUI draws with Windows GDI can't be ported as it is. Its GUI
has to be rewritten with the cross-platform drawing API first.
