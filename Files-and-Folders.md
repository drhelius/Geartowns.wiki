Geartowns keeps its settings in one folder, which is also the default place for the files it creates. This page lists where that folder is, what goes in it and how to move things elsewhere.

## The Geartowns Folder

By default, the folder is in the usual place for app data on your system:

| System | Folder |
|---|---|
| Windows | `%APPDATA%\Geardome\Geartowns\` |
| macOS | `~/Library/Application Support/Geardome/Geartowns/` |
| Linux and BSD | `~/.local/share/Geardome/Geartowns/` |

On Linux and BSD, the folder follows `XDG_DATA_HOME` when it is set.

## Portable Mode

In **portable mode**, the Geartowns folder is the folder of the application instead. This is useful to carry Geartowns on a USB drive, or to keep several copies with their own settings.

There are two ways to turn it on:

- Start Geartowns with `--portable`.
- Create an empty file named `portable.ini` next to the application. On macOS, put it next to the `.app` bundle.

## What Is in the Folder

| File or folder | Holds |
|---|---|
| `config.ini` | The general settings of the desktop app, including its folders and the firmware folders |
| `games.ini` | The settings and kept disks of each game. See [Per-Game Settings](Per-Game-Settings) |
| `imgui.ini` | The position and size of the windows |
| `mt32/` | The MT-32 ROMs for the built-in MT-32. See [Audio and MIDI](Audio-and-MIDI#the-mt-32-synth) |
| `soundfonts/` | Sound banks for the built-in General MIDI synth |
| `*.state1` to `*.state5` | Save state slots, by default |
| `*.png` and `*.avi` | Screenshots and video recordings, by default |
| `*.gtdebug` | Debugger settings saved for each CD-ROM or floppy disk game, when **Auto Save/Load Debug Settings** is on |

The `Save Files` folder, described next, is the same folder by default.

## The Save Files Folder

The **Save Files** folder holds the files Geartowns creates while you play:

- **Floppy working copies**: the changes to your floppy disks, as `d77` files named like `Game.1A2B3C4D.geartowns.d77`. An image with several disks can add a disk number before `.geartowns.d77`. See [Floppy Disks](Floppy-Disks#saving-disk-changes).
- **Hard disk working copies**: the raw copy Geartowns makes of a `chd` hard disk at its first write, named like `Disk.1A2B3C4D.geartowns.hdd`. See [Hard Disks](Hard-Disks#image-formats).
- **CMOS files**: one for each model, such as `hr.geartowns.cmos`. See [CMOS](#cmos).
- **Hard disk marks**: a small `.mark` file for each hard disk, which records its final write position when it closes. A state saved at that position can load at the next launch without a hard disk warning. See [Hard Disks](Hard-Disks#disk-writes-and-save-states).
- **Key files**: the keyboard mapper's changes, one `.keys` file for each game and `FM Towns.keys` for all games. See [Keyboard Mapper](Keyboard-Mapper#key-files).

IC memory cards aren't copied. The `icm` file you insert is the card itself.

## Choosing Other Folders

**Emulator → Directories** chooses where each kind of file goes:

| Submenu | Choices |
|---|---|
| **Save States** | Default Location, Same as ROM, Custom Location |
| **Save Files** | Default Location, Same as Disk, Custom Location |
| **Screenshots** | Default Location, Same as ROM, Custom Location |
| **Video Recordings** | Default Location, Same as ROM, Custom Location |

- **Default Location** is the Geartowns folder.
- **Same as ROM** puts save states next to the image of the CD-ROM, floppy disk or hard disk the game started from. It puts screenshots and recordings next to the CD-ROM image. When there is no such image, the files go to the Geartowns folder.
- **Same as Disk** puts working copies and key files next to the image they belong to.
- **Custom Location** uses a folder you choose.

With **Same as Disk**, the CMOS files, the hard disk marks and `FM Towns.keys` stay in the Geartowns folder.

## CMOS

The **CMOS** is a small battery-backed memory inside the FM Towns. It keeps settings such as the boot options, the speed mode, the drive configuration of Towns OS and the hard disk drive letters.

Geartowns keeps one CMOS file for each model, in the `Save Files` folder. Every game you run on that model shares it, as on a real machine.

A new CMOS starts with the settings that the system ROM writes to a blank CMOS, and with the standard user dictionary of the kana to kanji converter.

Save states hold the CMOS too, so loading a state brings back the CMOS settings it had.

If a model starts behaving oddly after you changed its setup in Towns OS, you can reset its CMOS:

1. Close Geartowns.
2. Delete the CMOS file of that model, such as `hc.geartowns.cmos`.
3. Start Geartowns. The model gets a new CMOS.

This resets every CMOS setting of that model.

## Loading Default Settings

**Geartowns → Load Default Settings** sets every general setting of the desktop app back to its default, after you confirm it. It closes the running game and clears the firmware folders, so you'll need to choose the firmware folder again. It can't be undone.

It doesn't touch the settings of each game in `games.ini`, the key files or the save states.

## Single Instance

**Emulator → Single Instance** makes Geartowns run only once. It is off by default, and the change needs a restart. When it is on and Geartowns is already running, opening a media file sends it to the running copy instead of starting a new one.

## RetroArch

The RetroArch core keeps its files in RetroArch's directories:

- The firmware, the MT-32 ROMs and the sound banks go in the `geartowns` folder of the system directory. See [Firmware](Firmware#retroarch) for the other places it searches.
- Working copies, hard disk marks, CMOS files, IC memory cards and key files go in the save directory. With the **CMOS** core option on **Per Game**, the CMOS of each game is kept in its `.srm` save file instead.

See [Libretro Core](Libretro-Core#files).
