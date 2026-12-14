This page collects the problems users run into most often, and how to solve them. If yours isn't here, see [Reporting Bugs](Reporting-Bugs).

## Starting

### Nothing starts, or Geartowns says it can't power on

Geartowns needs the firmware of the FM Towns, and it doesn't include it. Open **Emulator → Firmware...** and set **Default Folder** to the folder that holds your firmware sets. The window shows, for each model, whether its firmware was found. See [Firmware](Firmware).

### The Marty stops at its logo

The Marty needs its extension ROM to boot. Without it, the firmware loads, but the machine stops at the logo. With separate files, check that all four, `MAR_EX0.ROM` to `MAR_EX3.ROM`, are there. With MAME's packed set, it needs both `mrom.m36` and `mrom.m37`. See [Firmware](Firmware#files).

### My MAME zips aren't recognized

Geartowns needs non-merged MAME sets. In split sets, `fmtownshr.zip` and `fmtownsftv.zip` lack `fmt_dos.rom`, which they share with the Model 1/2 set. Add that file from `fmtowns` to each of them. See [Firmware](Firmware#files).

### Geartowns doesn't open on Windows

Install the [Visual C++ Redistributable](https://go.microsoft.com/fwlink/?LinkId=746572). On computers without a full OpenGL driver, also install the [OpenGL Compatibility Pack](https://apps.microsoft.com/detail/9nqpsl29bfff). See [Installation](Installation).

### Homebrew asks me to trust the tap

Run `brew trust --tap drhelius/geardome`, then install again.

## Games

### A game stays on the FM TOWNS logo

The logo stays on screen while the game loads. If it never goes away, the program has often stopped and returned to a DOS prompt that the logo hides. Look at the warnings in **Emulator → Machine** first. These are common causes:

- **Not enough memory.** Some games need 4 MB or more. If the game database knows the game, **Auto** gives it enough. Otherwise, set **Emulator → Machine → Main RAM** to at least 4 MB, and reset.
- **The game needs its floppy disk.** Some CD-ROM games start from a floppy disk, or load part of the game from it. Geartowns shows a notice when it knows the game. See [Floppy Disks](Floppy-Disks#games-that-need-a-floppy-disk).
- **The game needs another model.** Look at the warnings in **Emulator → Machine**. See [Machine Settings](Machine-Settings#warnings).

### A game runs too slowly, or freezes at the same point

Some games were made for faster machines, and may run too slowly, or even crash, on a 16 MHz 386. Leave **Model**, **CPU Speed** and **Main RAM** on **Auto** in **Emulator → Machine**, so the [Game Database](Game-Database) can pick the machine.

For a game the database doesn't know, check the machine the game asks for on its box or in its manual. Then choose that model, or a faster one such as the HR, or a higher **CPU Speed**, and reset.

Don't give the machine more memory than the game needs. More memory doesn't make games faster, and it makes save states, rewind and run-ahead slower.

### A game freezes when it saves

The game may be writing to a write-protected floppy disk. Some games don't show the disk error, so they look frozen.

Check that **Write Protected** is off for the drive. If **Drives → Floppies → Remember Changes** is **Off**, writes have nowhere to go: set it to **Working Copy** and insert the disk again, or use **Save As...** to give the disk a file. Use **Save As...** too for a disk that came from a save state. See [Floppy Disks](Floppy-Disks#saving-disk-changes).

### The game doesn't find its floppy disk

Insert the disk in drive 1, unless the game asks for another drive. Some games need a save disk or a user disk, which you can create with **New Blank Disk...**. See [Floppy Disks](Floppy-Disks#new-blank-disks).

Some games look for a file on their user disk, often a file that comes on the game's CD. Copy that file to a disk with **Add Files to Disk...**, or put it in a folder and use **New Disk From Folder...**. See [Copying Files to a Disk](Floppy-Disks#copying-files-to-a-disk).

Some original floppies are copy protected, and the game checks the protection. A raw image such as `hdm` loses it. Use an image that keeps it, such as an HxC `mfm` image.

### Some games show garbage at the edge of the picture

Some games show stray lines at the top or bottom of the picture. Real hardware shows many of them too, so they are part of the game. Raiden Trad is an example.

## Keyboard, Gamepads and Mouse

### Some keys don't type in MS-DOS or Towns OS

By default, the arrow keys, `A`, `S`, `X` and `Z` drive the gamepad in port 1. They don't type on the FM Towns keyboard.

To type with them, set **Input → FM Towns Ports → Port 1 → Keyboard Mode** to **FM Towns Keyboard**. With nothing loaded, this changes the setting for every game. With a game loaded, it is saved for that game. See [Controllers and Mouse](Controllers-and-Mouse#playing-with-the-keyboard).

### The keyboard types the wrong characters

Check **Input → Keyboard → Layout**. **Host Layout** types what your keys show. **Japanese Positions** types what a Japanese keyboard has in the same place. See [Keyboard](Keyboard#keyboard-layout).

### A program needs keys that Geartowns uses as hotkeys

Turn on **Game Focus** with `Ctrl+F10` (`Cmd+F10` on macOS), or with **Input → Game Focus**. If the program needs one of the [hotkeys that stay active](Keyboard#game-focus), change it in **Emulator → Hotkeys**.

If a key works on its own but fails while you hold `Ctrl`, check for [system keyboard shortcuts](Keyboard#system-keyboard-shortcuts).

### The menu cursor doesn't move, or moves the wrong way

The game probably expects another device in one of the ports. Some games don't work with the mouse that Auto puts in port 2 by default. Others expect a mouse only in port 2.

Check **Input → FM Towns Ports**, and set the port to the device the game expects. See [Controllers and Mouse](Controllers-and-Mouse#when-a-game-doesnt-respond).

### My six-button pad only uses two buttons

Two settings must agree:

- In Geartowns, set the port to **6 Button Gamepad** in **Input → FM Towns Ports**.
- In the game, choose the six-button pad in its own options, if it has them. Super Street Fighter II, for example, has a configuration screen where each player picks a pad type.

## Hard Disks

### Towns OS doesn't boot from my hard disk

Check these, in order:

- **The CD boots first.** A bootable CD in the drive boots before the hard disk. Eject it and reset. Except on the Model 1/2 and the Marty, you can also use **Geartowns → Reset and Boot From** and pick the disk.
- **Drive letters.** Towns OS only uses partitions that have a drive letter in the CMOS, the battery-backed memory of the machine. Keep **Drives → Hard Disks → Assign Drive Letters** on. See [Hard Disks](Hard-Disks#drive-letters).
- **Memory.** Towns OS needs 4 MB to start from a hard disk. **Main RAM** on **Auto** usually gives it that. If it doesn't, set at least 4 MB and reset.

### A model behaves oddly after I changed its setup

The CMOS of the model, its battery-backed memory, keeps settings such as the boot options and the hard disk drive letters. It may hold settings that no longer fit. You can reset it by deleting its CMOS file while Geartowns is closed. This resets every CMOS setting of that model. See [Files and Folders](Files-and-Folders#cmos).

## CD-ROM

### I can't insert an image while a physical disc is in the drive

A physical disc must always be ejected before another disc goes in. Use **Drives → CD-ROM → Eject** first. See [CD-ROM](CD-ROM#physical-discs).

### A CD image with audio tracks doesn't load

In a `cue` image, the audio tracks must be raw BIN, WAV, FLAC or Ogg Vorbis files, at 44100 Hz and stereo. WAV and FLAC files must be 16-bit, and WAV files uncompressed. MP3, Opus and FLAC inside Ogg aren't supported. See [CD-ROM](CD-ROM#image-formats).

## Video and Audio

### The picture tears or stutters

Check **Video → Vertical Sync**. On Windows, try **Variable Refresh Rate (VRR)** in fullscreen, if your display supports it and VRR is on in the monitor and the graphics driver. If you use a shader preset, try **Video → Shader → Pixel Perfect** to rule it out. See [Video and Shaders](Video-and-Shaders#vertical-sync).

### The colors don't look right

Monitors of the time didn't show colors like modern screens. **Video → Monitor Controls** adjusts brightness, contrast, saturation, hue, temperature and gamma. The CRT shader presets also change how colors look. See [Video and Shaders](Video-and-Shaders#monitor-controls).

### The sound crackles

Raise **Audio → Buffer Size**. See [Audio and MIDI](Audio-and-MIDI#buffer-size).

In RetroArch, crackles often come from audio sync and video sync both turned off. Turn on **Settings → Audio → Synchronization**. On a slow device, the core's **Frameskip** option set to **Auto** can help too.

### There is no MIDI music

Check these:

- The game needs the MIDI card. **Auto** fits it only for the games the database marks. If **Audio → MIDI Out** says that no MIDI card is fitted, set **Emulator → Machine → MIDI Card** to **FMT-402** and reset. The Marty has no slot for it.
- The game's own options must use MIDI music.
- The built-in MT-32 needs its ROMs, and the built-in General MIDI synth needs a sound bank.

The bottom of **Audio → MIDI Out** shows where the music plays, or what is missing. See [Audio and MIDI](Audio-and-MIDI#midi-music).

## RetroArch

### RetroArch doesn't offer the core for some files

Update RetroArch's core information. In RetroArch, open **Online Updater** and run **Update Core Info Files**.

### The keyboard doesn't reach the game

RetroArch uses many keys as its own hotkeys. Turn on RetroArch's **Game Focus**, with `Scroll Lock` by default. See [Libretro Core](Libretro-Core#keyboard).

### Netplay goes out of sync

Both sides must start from the same machine. Use the same disks and working copies, and set the **CMOS** core option to **Per Game**, so a shared CMOS doesn't differ between the two computers. Start both sides from the same saves. **Clock Start** on **Fixed date** gives both the same clock. The keyboard isn't synchronized in netplay, so use gamepads. See [Libretro Core](Libretro-Core#netplay).

## Hardware That Isn't Emulated

Some FM Towns hardware isn't emulated yet, such as the RS-232C serial port, the printer port and analog joysticks. Feature requests are welcome in the [issue tracker](https://github.com/drhelius/Geartowns/issues).
