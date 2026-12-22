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

Options marked *(restart)* take effect after you load the content again.

### Video

| Option | Choices | Default |
|---|---|---|
| Aspect Ratio | 1:1 PAR, 4:3 DAR, 16:9 DAR, 16:10 DAR | 4:3 DAR |
| Native Resolution | Enabled, Disabled | Enabled |
| Frameskip | Disabled, Auto, Manual | Disabled |
| Frameskip Threshold (%) | 15 to 60 | 33 |

PAR, the pixel aspect ratio, is the shape of each pixel, and DAR, the display aspect ratio, is the shape of the whole picture. See [Video and Shaders](Video-and-Shaders#aspect-ratio).

**Frameskip** skips frames when the device is too slow, to avoid sound crackles. **Auto** skips when RetroArch reports that the audio buffer is about to run out. **Manual** skips while the audio buffer is below the **Frameskip Threshold**.

### Audio

Each sound source has a volume from 0 to 200, and all start at 100: **FM Volume**, **PCM Volume**, **CD-DA Volume**, **Buzzer Volume**, **16-bit PCM Volume**, **Built-in MT-32 Volume** and **Built-in General MIDI Volume**. See [Audio and MIDI](Audio-and-MIDI#sound-sources).

### Input

| Option | Choices | Default |
|---|---|---|
| Virtual Keyboard Button | L3, R3 or Off. See [Virtual Keyboard](#virtual-keyboard). | L3 |
| Virtual Keyboard Position | Bottom or Top | Bottom |
| Virtual Keyboard Opacity | 50%, 65%, 85% or 100% | 85% |
| Allow Opposing Directions | Disabled, Enabled | Disabled |
| Mouse Sensitivity | 1 to 15 | 5 |
| Gamepad Mouse | Disabled, Left stick, Right stick, D-Pad | Disabled |
| Gamepad Mouse Speed | 1 to 10 | 5 |
| Keyboard Layout | Host (US), Japanese positions | Host (US) |

### CD-ROM

| Option | Choices | Default |
|---|---|---|
| Preload CD-ROM (restart) | Disabled, Enabled | Disabled |
| CD-ROM Read Speed | Auto, 1x, 2x, 4x, 8x | Auto |
| Fast Forward CD-ROM Loads | Disabled, Enabled | Disabled |
| Fast Forward CD-ROM Loads Notification | Enabled, Disabled | Enabled |

See [CD-ROM](CD-ROM) for what these do.

### Floppy

| Option | Choices | Default |
|---|---|---|
| Disk Control Floppy Drive | Floppy 1, Floppy 2 | Floppy 1 |
| Floppy MultiDrive (restart) | Disabled, Enabled | Disabled |
| Save Disk (restart) | Disabled, Enabled | Disabled |

### System

| Option | Choices | Default |
|---|---|---|
| Model (restart) | Auto, or one of the 18 models | Auto |
| CPU Speed (restart) | Auto, 16, 20, 25, 33, 40, 50, 66, 100 MHz | Auto |
| Main RAM (restart) | Auto, or a size from 1 to 100 MB | Auto |
| FPU (restart) | Auto, None, 80387 or 487SX | Auto |
| Speed Mode (restart) | Auto, Compatible, High Speed | Auto |
| MIDI Card (restart) | Auto, None, FMT-402 | Auto |
| MIDI Out | Built-in Synth, External Port | Built-in Synth |
| MIDI Game Music | Auto, General MIDI, MT-32 | Auto |
| Built-in MT-32 Model | Auto, MT-32 (old), MT-32 (new), CM-32L | Auto |
| Boot Device (restart) | Auto, CD-ROM, Floppy 1, Floppy 2, Hard Disk ID 0 to 4, IC Memory Card | Auto |
| Assign Drive Letters (restart) | Enabled, Disabled | Enabled |
| Fast Hard Disk Timing | Disabled, Enabled | Disabled |
| IC Memory Card (restart) | Off, Per Game, Shared | Off |
| IC Memory Card Size (restart) | 64 KB to 64 MB | 1 MB |
| Clock Start (restart) | Host time, Fixed date | Host time |
| CMOS (restart) | Shared, Per Game | Shared |
| CPU Dynarec | Enabled, Disabled | Enabled |

These work like the menus of the desktop app. See [Machine Settings](Machine-Settings), [Hard Disks](Hard-Disks) and [Audio and MIDI](Audio-and-MIDI).

**Clock Start** sets the time of the emulated clock when the content starts: the time of your computer, or a fixed date of January 1, 1990.

**CPU Dynarec** turns on the dynamic recompiler, which makes the CPU emulation faster. It appears only in builds that include it. See [Machine Settings](Machine-Settings#cpu-dynarec).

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
