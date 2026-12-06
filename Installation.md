Geartowns runs on Windows, macOS, Linux and BSD as a desktop app, and on many more platforms as a RetroArch core. This page explains how to get it on each one.

The download links for the latest release are in the [Downloads section of the README](https://github.com/drhelius/Geartowns#downloads), and every release is on the [releases page](https://github.com/drhelius/Geartowns/releases).

## Windows

There are two zips for Windows. Choose **x64** for a PC with an Intel or AMD processor, or **ARM64** for a Windows on Arm PC.

Extract the whole zip to a folder of your choice, and run `geartowns.exe`.

If Windows reports missing files when Geartowns starts, install the [Visual C++ Redistributable](https://go.microsoft.com/fwlink/?LinkId=746572). If your graphics driver has no OpenGL support, the [OpenGL Compatibility Pack](https://apps.microsoft.com/detail/9nqpsl29bfff) may help.

## macOS

The easiest way is Homebrew:

```
brew install --cask drhelius/geardome/geartowns
```

If Homebrew asks you to trust the third-party tap, run `brew trust --tap drhelius/geardome` and install again.

You can also download the zip for **Apple Silicon** or **Intel**, extract it and move `Geartowns.app` to your Applications folder.

## Linux

- **Ubuntu**: install from the [Geardome PPA](https://github.com/drhelius/ppa-geardome).
- **Fedora**: install from the [Geardome RPM repository](https://github.com/drhelius/rpm-geardome).
- **Zips**: the releases also have desktop zips built for recent Ubuntu versions, for **x64** and **ARM64**. They need the SDL3 library from your distribution.

On other systems, build Geartowns from source.

## BSD

Build Geartowns from source. See [Building From Source](#building-from-source).

## RetroArch

If your RetroArch offers **Online Updater → Core Downloader**, pick **Fujitsu - FM Towns (Geartowns)** there. See [Libretro Core](Libretro-Core).

## Development Builds

Changes to the code of Geartowns are built automatically. To get the newest build, open the [Build and Release workflow](https://github.com/drhelius/Geartowns/actions/workflows/geartowns.yml), choose a successful run, and download the artifact for your platform.

Development builds have the newest features and fixes, and they may have new bugs too.

## Building From Source

The steps for Windows, macOS, Linux, FreeBSD, NetBSD, OpenBSD and the libretro core are in the [build instructions](https://github.com/drhelius/Geartowns#build-instructions).

## Files Next to the App

Keep the files of the desktop zip together. Two of them add features:

- The `shaders` folder holds the shader presets. See [Video and Shaders](Video-and-Shaders#shaders).
- `gamecontrollerdb.txt` adds mappings for many gamepads. See [Controllers and Mouse](Controllers-and-Mouse#controller-database).

On macOS, both are inside `Geartowns.app`.

## Next Steps

Geartowns needs the FM Towns firmware before it can run anything. Set it up as described in [Firmware](Firmware), then continue with [Quick Start](Quick-Start).

For RetroArch, see [Firmware in RetroArch](Firmware#retroarch).
