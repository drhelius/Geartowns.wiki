This page takes you from a fresh install of the desktop app to playing your first game. For RetroArch, see [Libretro Core](Libretro-Core).

On macOS, use `Cmd` instead of `Ctrl`, and `Option` instead of `Alt`, in every shortcut on this page.

## 1. Install Geartowns

See [Installation](Installation).

## 2. Set Up the Firmware

Geartowns needs the firmware of the FM Towns, the software stored in the ROM chips of the real machine. It isn't included. Copy it from your own machine.

1. Put the firmware in a folder. Each set of ROMs can be in its own subfolder or MAME zip.
2. Open **Emulator → Firmware...**.
3. Click **Browse...** next to **Default Folder**, and choose that folder.

The window lists every model with the state of its firmware. *Ready* means the model can run, and *(compatible)* after it means it uses the set of a sibling model. *Not found* means its firmware is missing. See [Firmware](Firmware) for the files each model needs.

## 3. Load a Game

Most FM Towns games came on CD-ROM. A CD-ROM image is a file, or a set of files, with a copy of the disc. Usually it is a `.cue` file with its `.bin` files, a `.chd` file or an `.iso` file. See [CD-ROM](CD-ROM#image-formats).

To insert it, use one of these:

- Drag and drop the `.cue`, `.chd` or `.iso` file on the window.
- Use **Drives → CD-ROM → Insert Image...**, or `Ctrl+Shift+O`.

The first time, the machine is still off after you choose the firmware. Insert the disc, then use **Geartowns → Power On**, or `Ctrl+Shift+N`.

From then on, Geartowns powers on the machine when it starts, and the machine waits for a disc. When you insert one, it boots it. If another game was already running, or the disc doesn't start, use **Geartowns → Reset**, or `Ctrl+Shift+R`.

You don't need to choose a model. With the machine settings on **Auto**, the default, Geartowns uses the recommendations of its [Game Database](Game-Database) for the games it knows. For other games, it usually uses the first FM Towns model, which runs most software.

Some CD-ROM games need their floppy disk to start, and Geartowns tells you when it knows one of them. Insert the floppy with **Drives → Floppies → Drive 1 → Insert...**, then reset. See [Floppy Disks](Floppy-Disks#games-that-need-a-floppy-disk).

## 4. Play

Unless the game database says otherwise, port 1 has a gamepad and port 2 has a mouse:

- **Gamepad**: a gamepad connected to your computer works right away. On the keyboard, the arrow keys move, `X` is the A button, `Z` is the B button, `A` is SELECT and `S` is RUN.
- **Mouse**: move your mouse over the game picture to move the FM Towns mouse. Press `Ctrl+F11` to lock it in the window, and again to release it.
- **Keyboard**: the other keys type on the FM Towns keyboard while the game window has the focus.

See [Controllers and Mouse](Controllers-and-Mouse) and [Keyboard](Keyboard) for the details.

`Alt+Enter` switches to fullscreen.

## 5. Save Your Progress

- **Save states** save the emulated machine at any moment, so you can continue from that point later. `Ctrl+Shift+S` saves to the current slot and `Ctrl+Shift+L` loads it. See [Save States, Rewind and Run-Ahead](Save-States-Rewind-and-Run-Ahead).
- **Saves made by the game** on a floppy disk are kept by default, in a working copy of the disk. See [Floppy Disks](Floppy-Disks#saving-disk-changes).

## Next Steps

- Make the picture look like a CRT with a shader preset. See [Video and Shaders](Video-and-Shaders).
- Install games or Towns OS on a hard disk. See [Hard Disks](Hard-Disks).
- If something doesn't work, see [Troubleshooting and FAQ](Troubleshooting-and-FAQ).
