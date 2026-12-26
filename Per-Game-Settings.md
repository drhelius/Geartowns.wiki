Geartowns remembers some settings for each game. When a game needs a faster CPU or a different controller, you set it once and it comes back every time you open that game. Your other games keep their own settings.

## General Settings and Game Settings

Each of these settings has two levels:

- The **general setting**, used by every game that has no change of its own.
- A **game setting**, used only by one game.

Which one you change depends on what is loaded:

- **With nothing inserted**, the menus change the general settings.
- **With a game inserted**, the menus change the settings of that game only. A notification confirms that the change was saved for that game.

The top of **Emulator → Machine** tells you which one you are changing. It says **General settings**, or **Settings for** and the name of the game.

A setting you change for a game wins over the [Game Database](Game-Database). A setting left on **Auto** still uses the database. If you choose the general value again for a game, its change is removed.

## Which Settings Are Saved per Game

- **Emulator → Machine**: Model, CPU Speed, Main RAM, FPU, Speed Mode, MIDI Card and Prefetch Queue. See [Machine Settings](Machine-Settings).
- **Input → FM Towns Ports**: the device in each port and its Keyboard Mode. See [Controllers and Mouse](Controllers-and-Mouse).
- **Input → Host Gamepads** saves **Use As**, **Key Mapping**, **Move Mouse With**, **Speed** and **Dead Zone** for each gamepad. See [Using a Gamepad as a Keyboard and Mouse](Controllers-and-Mouse#using-a-gamepad-as-a-keyboard-and-mouse).
- **Drives → CD-ROM → Read Speed**. See [CD-ROM](CD-ROM#read-speed).
- **Drives → Hard Disks → Fast Disk Timing**. See [Hard Disks](Hard-Disks#fast-disk-timing).
- **Audio → MIDI Out → Game Music**. See [Audio and MIDI](Audio-and-MIDI#game-music).

A setting changed for the loaded game is shown in **orange** in the menus. Its tooltip says *Changed for this game only*.

The keyboard mapper keeps its own per-game file. See [Keyboard Mapper](Keyboard-Mapper#this-game-and-all-games).

## Keeping Disks With a Game

Some games need another disk to go with them, such as a save disk, a hard disk with the game installed, or an IC memory card.

**Keep with This Game** is in the menu of each floppy drive, each hard disk ID and the IC memory card. Insert the extra disk, then turn it on. That disk goes back in each time the game is opened. It isn't available for the disk the game itself started from.

When a kept hard disk goes in while the machine is on, the machine resets, because it only sees a new hard disk at reset.

## Forgetting a Game's Changes

**Emulator → Machine → Forget This Game's Changes** removes every change of the loaded game, and the list of disks kept with it. The game goes back to the general settings and the game database. This also clears the game's host gamepad bindings. The disks stay in their drives, and the Keyboard Mapper keeps the game's separate `.keys` file.

## How Games Are Recognized

Geartowns stores game settings in `games.ini`, next to `config.ini`. See [Files and Folders](Files-and-Folders).

- **CD-ROMs** are recognized by data near the start of the disc. You can rename the image, or convert it to another format that keeps that data, and its settings stay. A disc that can't be recognized this way is recognized by its file name.
- **Floppy disks and hard disks** are recognized by their file name.

### Multi-Disc Games

Load a game with several discs from an `m3u` playlist, and change discs with **Drives → CD-ROM → Disc in Playlist**. Every disc of the playlist then shares the settings of the first disc. See [CD-ROM](CD-ROM#multi-disc-games).

If you insert a disc on its own while the machine is on, the current settings stay until the next reset. The exception is a disc with settings of its own, or one the game database knows.

## Command Line

Machine settings given on the [command line](Command-Line) apply to that run only. They win over the general and game settings, they aren't saved, and they aren't shown in orange. Their tooltip says *Set for this session only*. Changing the same setting in the menu replaces the command line value.

Disks given with `--cd`, `--fd1`, `--fd2`, `--hd0` to `--hd6` and `--card` stay in their drives. Disks kept with a game don't replace them.

## Remember Drives

**Drives → Remember Drives** is a different feature. When it is on, Geartowns puts back, at the next start, the hard disks, floppy disks, IC memory card and CD-ROM image that were in the drives when it closed. It is off by default.

**Keep with This Game** ties a disk to one game. **Remember Drives** restores the last drives whatever the game.

Disks given with `--cd`, `--fd1`, `--fd2`, `--hd0` to `--hd6` and `--card` win for their drive, and they aren't remembered: the drive keeps the disk it remembered before. Physical CD-ROM discs are never remembered.
