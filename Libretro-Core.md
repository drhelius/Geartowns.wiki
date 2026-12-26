Geartowns is also a **libretro core**. Libretro is an interface that lets one emulator run inside many frontends, the best known being RetroArch. The core runs the same emulation as the desktop app, on many more platforms, such as Android, iOS, consoles and handhelds.

This guide explains how to install the core, load games, configure controls and use the core options. See also the [Libretro documentation for Geartowns](https://docs.libretro.com/library/geartowns/).

## Getting the Core

If your RetroArch offers **Online Updater → Core Downloader**, pick **Fujitsu - FM Towns (Geartowns)** there. Otherwise, see the RetroArch instructions for your platform.

Also run **Online Updater → Update Core Info Files**. RetroArch uses these files to know which file types the core opens.

## Firmware

Put the firmware in a `geartowns` folder inside RetroArch's **system** directory. Each set can be in its own subfolder, such as `geartowns/fmtowns/`, or in a MAME zip, such as `geartowns/fmtowns.zip`.

The core looks there first, and then in the system directory itself. It picks one of the two when the content loads, before it knows the game, so keep all your sets together in the `geartowns` folder. See [Firmware](Firmware#retroarch).

## Loading Content

The core opens these files:

- CD-ROM images: `cue`, `chd` and `iso`.
- Floppy images: `d77`, `d88`, `hdm`, `xdf`, `img`, `mfm`, raw `bin`, and zip files with floppy images.
- Hard disk images: `hdd`, `h0` to `h6`, a hard disk `chd`, and an `hdm` over 8 MB.
- `m3u` playlists.

Zipped CD-ROM images aren't supported. Extract them, or convert them to `chd`.

An `m3u` playlist can mix CD-ROMs, floppy disks and hard disks. That is how you start a game with all its media at once. For example:

```
Game.cue
Game (Boot Disk).d77
Game.hdd
```

At startup, the first CD-ROM and the first floppy disk of the list go into their drives, and the hard disks are attached. A `#SAVEDISK:` line adds a blank save disk to the list. See [Floppy Disks](#floppy-disks).

An `m3u` line can also name a [folder](CD-ROM#folders) on your computer. For example, put `Transfer|My files` after the boot disc to add the `Transfer` folder next to the playlist. Select **My files** in **Disc Control** to insert it as a read-only data CD. Eject and reinsert it after changing the files.

The core can also start with no content. The firmware then waits for a boot disk. Add a CD-ROM or floppy image with **Disc Control → Load New Disc**, and insert it.

## Changing Discs and Floppies

RetroArch's **Disc Control** menu changes both the CD-ROM and the floppy disks:

1. **Eject Disc** removes the current disk.
2. **Current Disc Index** selects another disk of the list.
3. **Insert Disc** puts it in.

CD-ROM images go to the CD-ROM drive. Floppy images go to the floppy drive chosen with the **Disk Control Floppy Drive** core option, or to drive 1 on models with one drive. Each drive keeps its own disk, so a CD-ROM game keeps its disc while you change floppies.

With **Floppy MultiDrive (restart)** on, a game with several floppy disks also gets the next disk in drive 2 at startup.

## Floppy Disks

The core never changes your floppy images. Writes go to working copies in RetroArch's **save** directory, and the working copy is used the next time you insert the same disk. Delete the working copy to go back to the original image.

Some games need a blank disk to save progress. **Save Disk (restart)**, a core option, adds a blank save disk named after the content to the Disc Control list. A `#SAVEDISK:` line in an `m3u` playlist does the same. Save disks live in the save directory, and games write to them directly.

## Hard Disks

Load the hard disk image as content, alone or in an `m3u` playlist with the CD-ROM. It stays attached until you close the content. Changes go to a working copy in the save directory, so the original is never written. Delete the working copy to go back to the original image.

A bootable CD boots before the hard disk. To boot the disk with the CD in the drive, set the **Boot Device (restart)** core option to the disk's SCSI ID. This works on every model except the Model 1/2 and the Marty, where you eject the CD instead. See [Hard Disks](Hard-Disks).

## IC Memory Card

The **IC Memory Card (restart)** core option chooses **Off**, **Per Game** or **Shared**. A missing card is created blank, with the size of **IC Memory Card Size (restart)**. An existing card keeps its size. Format a new card in Towns OS before you use it as a drive. See [IC Memory Card](IC-Memory-Card).

## Files

The core keeps its working files in RetroArch's save directory:

- Floppy and hard disk working copies, save disks, and the `.mark` files of the hard disks.
- IC memory cards.
- CMOS files, one for each model, such as `hr.geartowns.cmos`. The CMOS is the battery-backed memory that keeps the machine's settings. With the **CMOS (restart)** core option on **Per Game**, each game keeps its own CMOS in its `.srm` file instead.
- Key files: one `.keys` file for each game, and `geartowns.keys` for all games.

## Save States

RetroArch's save states, rewind and run-ahead work with the core.

- States remember which floppy disks were inserted, and put them back from the Disc Control list. They don't hold the contents of the floppies, so writes made after the state was saved stay.
- Hard disk and IC card writes made after a state are undone when it loads, as in the desktop app. The core warns when it can't undo them. A state saved at the end of a session loads without a hard disk warning the next time the content loads, as long as the disk image wasn't changed. When RetroArch can't report the modification time of a file, the core checks only its size.
- States of the desktop app don't load in the core.

See [Save States, Rewind and Run-Ahead](Save-States-Rewind-and-Run-Ahead).

## Core Options

Open **Quick Menu → Core Options**. To keep a setting for one game, use **Save Game Options**. Most changes take effect when you resume the game. For options marked **(restart)**, use the action below.

| Action | Options |
| --- | --- |
| **Quick Menu → Restart** | Boot Device, Assign Drive Letters and Clock Start |
| **Quick Menu → Close Content**, then load the content again | Floppy MultiDrive, Save Disk, Model, CPU Speed, Main RAM, FPU, CPU Prefetch Queue, Speed Mode, MIDI Card, IC Memory Card, IC Memory Card Size and CMOS |
| Insert a CD | Preload CD-ROM. For the current disc, resume the game, then eject and reinsert it in **Disc Control**. |

### Video

| Option | Choices and effects | Default |
| --- | --- | --- |
| **Aspect Ratio** | **1:1 PAR** uses square pixels at monitor resolution. **4:3 DAR**, **16:9 DAR** and **16:10 DAR** set the shape of the whole picture. See [Aspect Ratio](Video-and-Shaders#aspect-ratio). | 4:3 DAR |
| **Native Resolution** | **Enabled** outputs one pixel per game pixel, useful for shaders. **Disabled** outputs zoomed modes at monitor resolution. See [Video and Shaders](Video-and-Shaders#native-resolution). | Enabled |
| **Frameskip** | **Disabled** draws every frame. **Auto** skips frames when RetroArch reports that the audio buffer is about to run out. **Manual** uses the threshold below. | Disabled |
| **Frameskip Threshold (%)** | 15 to 60 in steps of 3. Appears only with **Manual** frameskip. The core skips frames when the audio buffer falls below this percentage. Higher values can reduce crackling at the cost of more skipped frames. | 33 |

### Audio

Each volume goes from **0** to **200** in steps of **10**. The default is **100** (normal volume). Set a source to **0** to mute it. The two built-in synth volumes have no effect on an external MIDI port. See [Audio and MIDI](Audio-and-MIDI#sound-sources).

| Option | Sound source |
| --- | --- |
| **FM Volume** | YM3438 FM music |
| **PCM Volume** | Samples played by the RF5C68 |
| **CD-DA Volume** | Audio tracks on a CD |
| **Buzzer Volume** | System beeps |
| **16-bit PCM Volume** | 16-bit samples on the ME, MA, MX, MF / Fresh, EA / Fresh T, Fresh E / ES / ET, HC and Fresh FS / FT |
| **Built-in MT-32 Volume** | The built-in MT-32 or CM-32L |
| **Built-in General MIDI Volume** | The built-in General MIDI synth |

### Input

| Option | Choices and effects | Default |
| --- | --- | --- |
| **Virtual Keyboard Button** | **L3** or **R3** on port 1 shows and hides the [virtual keyboard](#virtual-keyboard). **Off** disables the gamepad shortcut. | L3 |
| **Virtual Keyboard Position** | **Bottom** or **Top** places the keyboard along that edge of the screen. You can also move it with **R** while it's open. | Bottom |
| **Virtual Keyboard Opacity** | 50%, 65%, 85% or 100%. Lower values show more of the game behind the keys. The labels stay opaque. | 85% |
| **Allow Opposing Directions** | **Enabled** lets you press up and down or left and right together. **Disabled** blocks these combinations to avoid movement problems in some games. | Disabled |
| **Mouse Sensitivity** | 1 to 15. Higher values move the pointer farther for the same mouse movement. | 5 |
| **Gamepad Mouse** | **Disabled** leaves the gamepad controls alone. **Left stick**, **Right stick** or **D-Pad** moves the mouse with the first controller. L2 and R2 click the mouse buttons. **D-Pad** takes over the gamepad directions. One [port](#controllers) must be set to **Mouse**. | Disabled |
| **Gamepad Mouse Speed** | 1 to 10. Higher values move the pointer faster. Appears only when **Gamepad Mouse** is enabled. | 5 |
| **Keyboard Layout** | **Host (US)** types the characters printed on a US keyboard. **Japanese positions** maps keys by their position on a Japanese keyboard, useful for typing kana. | Host (US) |

### CD-ROM

| Option | Choices and effects | Default |
| --- | --- | --- |
| **Preload CD-ROM (restart)** | **Enabled** loads all tracks into RAM when you insert a disc. This can help with slow storage. **Disabled** reads from the image as needed. | Disabled |
| **CD-ROM Read Speed** | **Auto** uses the model's drive speed, 2x in high-speed mode on models with a double-speed drive and 1x otherwise. **1x**, **2x**, **4x** or **8x** forces that read speed. | Auto |
| **Fast Forward CD-ROM Loads** | **Enabled** runs at maximum speed while the game reads data on a still, silent screen. **Disabled** leaves the speed under your control. | Disabled |
| **Fast Forward CD-ROM Loads Notification** | **Enabled** shows a message when fast forwarding starts. **Disabled** hides the message without changing the speed. | Enabled |

Both fast-forward options appear only when the frontend lets the core control fast forwarding. See [CD-ROM](CD-ROM#fast-forward-loads) for how Geartowns detects a load.

### Floppy

| Option | Choices and effects | Default |
| --- | --- | --- |
| **Disk Control Floppy Drive** | **Floppy 1** or **Floppy 2** selects the drive for [Disc Control](#changing-discs-and-floppies). Models with a single drive always use drive 1. | Floppy 1 |
| **Floppy MultiDrive (restart)** | **Enabled** puts the next floppy in the list in drive 2 at startup if the model has a second drive. **Disabled** leaves that drive empty. | Disabled |
| **Save Disk (restart)** | **Enabled** adds a writable [save disk](#floppy-disks) to the disk list. **Disabled** skips the extra disk. A playlist can still supply one with `#SAVEDISK:`. | Disabled |

### System

#### Machine

| Option | Choices and effects | Default |
| --- | --- | --- |
| **Model (restart)** | **Auto** starts with the [game database](Game-Database) recommendation or the FM Towns (Model 1/2). It adjusts the choice for available firmware, 16-bit PCM support and 1.44 MB floppies. Choose a [model below](#model-choices) to select the hardware yourself. | Auto |
| **CPU Speed (restart)** | **Auto** uses the model's clock or the game's database setting when **Model** is also **Auto**. Choose 16, 20, 25, 33, 40, 50, 66 or 100 MHz to override it. Other devices keep their timing. | Auto |
| **Main RAM (restart)** | **Auto** uses the model's RAM or the game's database setting when **Model** is also **Auto**. Choose 1, 2, 4, 6, 8, 10, 12, 16, 20, 24, 26, 28, 32, 48, 64, 68, 96 or 100 MB. If the model doesn't offer that size, it uses the next larger size or its maximum. | Auto |
| **FPU (restart)** | **Auto** keeps the original hardware, adding an FPU when **Model** is **Auto** and the database requests one. **None** leaves the socket empty. **80387 or 487SX** fits the appropriate coprocessor if there's a socket. Built-in FPUs stay active. | Auto |
| **CPU Prefetch Queue (restart)** | **On** runs the instructions a game has just overwritten from the CPU's [prefetch queue](Machine-Settings#prefetch-queue), as real 386s and 486s do. **Off** is faster. Pentium models don't use it. | Off |
| **Speed Mode (restart)** | **Compatible** uses the standard timing. **High Speed** reduces memory waits and enables the CPU cache and double-speed CD drive where available. **Auto** uses high speed when the database selects a 486 or later model and follows the CMOS setting otherwise. | Auto |

#### Model choices

With a specific model selected, **CPU Speed** on **Auto** uses the clock shown here. See [Supported Models](Supported-Models) and [Machine Settings](Machine-Settings) for hardware differences.

| Model | CPU |
| --- | --- |
| FM Towns (Model 1/2) | 80386DX 16 MHz |
| FM Towns 1F/2F | 80386DX 16 MHz |
| FM Towns 10F/20F | 80386DX 16 MHz |
| FM Towns II CX | 80386DX 16 MHz |
| FM Towns II UX | 80386SX 16 MHz |
| FM Towns II UG | 80386SX 20 MHz |
| FM Towns II HG | 80386DX 20 MHz |
| FM Towns II HR | 80486SX 20 MHz |
| FM Towns II UR | 80486SX 20 MHz |
| FM Towns II ME | 80486SX 25 MHz |
| FM Towns II MA | 80486SX 33 MHz |
| FM Towns II MX | 80486DX2 66 MHz |
| FM Towns II MF / Fresh | 80486SX 33 MHz |
| FM Towns II EA / Fresh T | 80486SX 33 MHz |
| FM Towns II Fresh E / ES / ET | 80486DX2 66 MHz |
| FM Towns II HC | Pentium 90 MHz |
| FM Towns II Fresh FS / FT | Am486DX4 100 MHz |
| FM Towns Marty | 80386SX 16 MHz |

#### MIDI settings

| Option | Choices and effects | Default |
| --- | --- | --- |
| **MIDI Card (restart)** | **Auto** fits the card for games the database marks as needing it. **None** leaves it out. **FMT-402** fits the card on any model except the Marty, which has no slot. | Auto |
| **MIDI Out** | **Built-in Synth** plays music with the core's MT-32 or General MIDI synth. **External Port** sends it to RetroArch's [MIDI output](#midi). | Built-in Synth |
| **MIDI Game Music** | **Auto** uses the game database or detects the format from the music the game sends. Choose **General MIDI** or **MT-32** to set the format yourself. | Auto |
| **Built-in MT-32 Model** | **Auto** prefers a CM-32L, then an MT-32. Choose **MT-32 (old)**, **MT-32 (new)** or **CM-32L** to request a specific model. You need its ROMs. | Auto |

#### Boot, storage and performance

| Option | Choices and effects | Default |
| --- | --- | --- |
| **Boot Device (restart)** | **Auto** follows the system ROM's boot order. Choose **CD-ROM**, **Floppy 1**, **Floppy 2**, **Hard Disk ID 0** through **Hard Disk ID 4** or **IC Memory Card** to hold the corresponding boot keys. The Model 1/2 and Marty ignore these keys. | Auto |
| **Assign Drive Letters (restart)** | **Enabled** assigns free drive letters at startup to hard disk partitions missing from the CMOS. With **Disabled**, register them yourself in Towns OS. | Enabled |
| **Fast Hard Disk Timing** | **Enabled** shortens SCSI transfers and bus delays to about a quarter of their usual duration. **Disabled** uses the original timing. See [Hard Disks](Hard-Disks). | Disabled |
| **IC Memory Card (restart)** | **Off** leaves the slot empty. **Per Game** keeps a separate card for each game. **Shared** uses one card for all games. | Off |
| **IC Memory Card Size (restart)** | 64 KB, 128 KB, 256 KB, 512 KB, 1 MB, 2 MB, 4 MB, 8 MB, 16 MB, 32 MB or 64 MB. Sets the size of a [new card](#ic-memory-card). Existing cards keep their size. | 1 MB |
| **Clock Start (restart)** | **Host time** uses your computer's clock. **Fixed date** starts on January 1, 1990, so players can start with the same clock. | Host time |
| **CMOS (restart)** | **Shared** keeps one set of machine settings per model. **Per Game** keeps a separate CMOS in each game's save file, useful for [netplay](#netplay). | Shared |
| **CPU Dynarec** | **Enabled** recompiles CPU instructions for faster emulation in most games. **Disabled** uses the interpreter. Only available in builds with the [recompiler](Machine-Settings#cpu-dynarec). | Enabled |

## Controllers

Choose the device of each port in **Quick Menu → Controls**:

- **Port 1**: Original gamepad, the default, Marty gamepad, 6 button gamepad, Mouse or Keyboard.
- **Port 2**: Mouse, the default, Original gamepad, Marty gamepad, 6 button gamepad or Keyboard.

The core doesn't pick the devices from the game database. Set them by hand for the games that need it. See [Controllers and Mouse](Controllers-and-Mouse).

Only one port can have a mouse. If you put the mouse in port 1 while port 2 has its default mouse, port 2 becomes an Original gamepad.

These are the RetroPad buttons for each gamepad:

| FM Towns button | RetroPad |
|---|---|
| Direction pad | D-pad |
| SELECT | Select |
| RUN | Start |
| A, on the Original and Marty gamepads | A |
| B, on the Original and Marty gamepads | B |
| Zoom, on the Marty gamepad | R |
| A, on the 6 button gamepad | Y |
| B, on the 6 button gamepad | B |
| C, on the 6 button gamepad | A |
| X, on the 6 button gamepad | L |
| Y, on the 6 button gamepad | X |
| Z, on the 6 button gamepad | R |

The mouse follows the mouse of RetroArch's first user. With **Gamepad Mouse**, a stick or the D-pad of the first gamepad moves it, and L2 and R2 are its buttons. While the virtual keyboard is open, the mouse and the first gamepad operate the keyboard.

## Virtual Keyboard

Press **L3** on port 1 to show or hide the [virtual keyboard](Keyboard#virtual-keyboard). You can also press `Ctrl+F4` (`Cmd+F4` on Apple systems) with RetroArch's Game Focus on. The game keeps running.

Use the D-pad or left stick to select a key. On the RetroPad, **B** presses it, **Y** holds or releases it, **A** closes the keyboard and **R** moves it to the opposite edge. See [Using a Gamepad](Keyboard#using-a-gamepad) for the full controls. You can also click or tap keys.

Under **Quick Menu → Core Options → Input**, choose **Virtual Keyboard Button** to switch to R3 or turn the gamepad shortcut off. **Virtual Keyboard Position** and **Virtual Keyboard Opacity** control where the keyboard appears and how much of the game shows through it. Moving the keyboard during play also updates the position option in frontends that support changes from the core.

For low-resolution games, the core temporarily increases the output resolution to keep labels readable. RetroArch screenshots can include the keyboard.

## Keyboard

The FM Towns keyboard works whatever the devices in the ports. RetroArch, however, uses many keys as its own hotkeys, such as the F-keys, `Enter`, `Space`, `Escape` and the arrows.

Turn on RetroArch's **Game Focus**, with `Scroll Lock` by default, so those keys reach the FM Towns. The core reminds you of this when content loads.

The **Keyboard Layout** option works like the desktop setting. RetroArch reports keys by their position, so **Host (US)** types what a US keyboard shows. See [Keyboard](Keyboard#retroarch).

The keyboard mapper works in the core too, with Game Focus on. See [Keyboard Mapper](Keyboard-Mapper#retroarch).

## MIDI

Put the MT-32 ROMs in `<system>/geartowns/mt32`, or directly in `<system>`, RetroArch's system directory. Put General MIDI sound banks (`.sf2` or `.sf3`) in `<system>/geartowns/soundfonts`.

**External Port** uses RetroArch's MIDI output, set in RetroArch's **Settings → Audio → MIDI**. When a game plays MIDI music and the output is missing, the core shows what to add. See [Audio and MIDI](Audio-and-MIDI#midi-music).

## Netplay

Netplay works with the core. Both sides must start from the same machine:

- Use the same disks, and the same working copies.
- Set the **CMOS (restart)** core option to **Per Game**, so a shared CMOS doesn't differ between the two computers, and start both sides from the same saves.
- Set **Clock Start (restart)** to **Fixed date**, so both start with the same clock.
- Use gamepads. The keyboard isn't synchronized.
