If something doesn't work, first check [Troubleshooting and FAQ](Troubleshooting-and-FAQ). If your problem isn't there, please report it in the [issue tracker](https://github.com/drhelius/Geartowns/issues). Feature requests are welcome there too.

## What to Include

A good report helps find the problem quickly. Please include:

- **The Geartowns version.** In the desktop app, it is in **About → About Geartowns**. If you use a development build, say so, and include its build number or commit if you know it.
- **Where you run it**: the desktop app or the RetroArch core, and your operating system. For RetroArch, include its version and platform.
- **The game**: its name, its edition if you know it, and the format of the image, such as `cue`, `chd` or `d77`. If it has several discs or floppies, say which ones were in the drives.
- **The machine**: in the desktop app, include the text of **Emulator → Machine → Summary**. It lists the model, the CPU, the memory and the firmware in use. In RetroArch, include the core options you changed.
- **What happens, and what you expected.** Describe the steps that lead to the problem, and where in the game it happens.
- **Screenshots** or a short video, when the problem is visible.
- **A save state** from just before the problem, if you can make one. Attach it in a zip file, and say which media to load first.

If Geartowns crashes, start it from a terminal and copy the last lines it prints. They help find where it failed. On macOS, open the terminal in the folder that has the app, and run `./Geartowns.app/Contents/MacOS/geartowns`.

## One Problem per Report

Please report each problem on its own. Separate reports are easier to follow, and each one can be closed when it is fixed.
