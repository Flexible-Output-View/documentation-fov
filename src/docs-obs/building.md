# Building FOV

> **Last Updated:** December 11, 2026

## Prerequisites

[Install git on your system](https://git-scm.com/install).

Then, clone the repository with all submodules:
```bash
git clone --recurse-submodules git@github.com:Flexible-Output-View/obs-studio-fov.git
```

**Or, if the above does not work**, you can clone with HTTPS:
```bash
git clone --recurse-submodules https://github.com/Flexible-Output-View/obs-studio-fov.git
```

Then, navigate to the directory `obs-studio-fov`.

## Linux

> [!CAUTION] Architecture Support
> We do not officially support ARM (bare metal or VM running on M-series Mac) for Linux.
>
> Only x64 is supported and detailed in this guide.

### Install Dependencies

Run `./requirements.sh`.

> [!NOTE]
> Running `requirements.sh` will install all dependencies for Debian-based distributions.
>
> If you are building on another distribution, please consult the official [**OBS documentation for required packages here**](https://github.com/obsproject/obs-studio/wiki/Build-Instructions-For-Linux/a1d993d4a760ad4e0ce6c7788d527597b73a8953#dependencies).

### Building on Linux

You can run one of the following build scripts depending on your needs:

- `./build_portable_linux.sh`
  - Produces a **debug build** of FOV.
  - The executable will be located in `build/rundir/Debug/bin`.
- `./build_portable_linux_release.sh`
  - Produces a **release build** of FOV.
  - The executable will be located in `build/rundir/Release/bin`.

## macOS

Requires macOS 13.5 or later.

> [!CAUTION] Architecture Support
> Only ARM macs are supported (M1 and later).

### Install macOS Dependencies

Please install the following:
- CMake 3.30 (minimum: CMake 3.28)
- Xcode 15.4 or later

### Building on macOS

You can run one of the following build scripts depending on your needs:

- `./build_portable_macOS.sh`
  - Produces a **debug build** of FOV.
  - The executable will be located in `build_macos/frontend/Debug`.
- `./build_portable_macOS_release.sh`
  - Produces a **release build** of FOV.
  - The executable will be located in `build_macos/frontend/Release`.

## Windows

Requires Windows 10 1909+ (or Windows 11).

> [!CAUTION] Architecture Support
> Windows on ARM is not supported.

### Install Windows Dependencies

#### The automated way

You can run the script `.\requirements.bat` in PowerShell as an administrator to install the required dependencies. This script uses `winget` to automatically install everything required.

#### The manual way

If you do not want to use the automated script, you need:
- [Microsoft Visual C++ Redistributable 2015+ x64](https://learn.microsoft.com/fr-fr/cpp/windows/latest-supported-vc-redist?view=msvc-170)
- [CMake](https://cmake.org) or [here](https://sourceforge.net/projects/cmake.mirror/files/v4.3.5/), version 3.28 or later.
- [Visual Studio 2022](https://aka.ms/vs/17/release/vs_community.exe) and select **Desktop development with C++**, then select the following individual components:
  - **Windows 11 SDK** (**10.0.22621.0** or later)
  - C++ ATL **v143** build tools (x86 & x64) (**17.13** or later)
  - MSVC **v143** - VS 2022 C++ x64/x86 build tools (**v14.44-17.14** or later)

### Building on Windows

You may need to reboot Windows if you just installed all dependencies.

You can run one of the following build scripts depending on your needs:

- `.\build_windows.bat`
  - Produces a **debug build** of FOV.
  - The executable will be located in `build_x64\rundir\Debug\bin\64bit`.

- `.\build_windows_release.bat`
  - Produces a **release build** of FOV.
  - The executable will be located in `build_x64\rundir\Release\bin\64bit`.

## Build Options

FOV offers the following build options:

| Option | Location | Description |
| :--- | :--- | :--- |
| `ENABLE_FOV_DEBUG_SRT` | `CMakeLists.txt:25` | Enable SRT stream debugging for flexible-output-view. |
| `FOV_INTEGRATION_TEST` | `CMakeLists.txt:26` | Build FOV as an integration test. The plugin will set up a scene with video and audio sources and start a stream to a locally deployed fov-web instance. |
| `FOV_INTEGRATION_TEST_KEY` | `CMakeLists.txt:27` | Configures the stream key used for the FOV integration test (default: `IntegrationTestKey`). |
| `FOV_INTEGRATION_TEST_SERVER` | `CMakeLists.txt:28` | Configures the API URL for the FOV integration test. Always set it: the CMake default is not a valid URL. The URL must end with `/api`, because the plugin appends `/ffmpeg/register` and `/ffmpeg/stop` to it. For a local web-fov started with Docker Compose, use `-DFOV_INTEGRATION_TEST_SERVER=http://localhost:4200/api`. The CI reads it from the `FOV_INTEGRATION_TEST_SERVER` repository variable. |
