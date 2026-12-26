A **save state** is a snapshot of the emulated machine at one moment. Loading it puts the machine back as it was at that moment, wherever the game is. Rewind and run-ahead are built on the same snapshots.

These features are in the **Geartowns** menu.

## Save States

**Geartowns → Savestates** has five slots:

- **Slot** chooses the slot. It shows the game, the date and a picture of the chosen slot, when it has been saved.
- **Save** saves the machine to the chosen slot. The hotkey is `Ctrl+Shift+S`.
- **Load** loads the chosen slot. The hotkey is `Ctrl+Shift+L`.
- **Save As...** and **Load From...** save and load a state file anywhere you like.

`Ctrl+1` to `Ctrl+5` choose the slot directly. On macOS, use `Cmd` instead of `Ctrl`.

Slots are files named after the image of the CD, floppy disk or hard disk, such as `Game.state1` to `Game.state5`. With none of them, the name is `FM Towns.state1` and so on. **Emulator → Directories → Save States** chooses where they go:

- **Default Location**: the Geartowns folder. See [Files and Folders](Files-and-Folders).
- **Same as ROM**: next to the game's image.
- **Custom Location**: a folder you choose.

### What a State Holds

A state holds the CPU, the memory, the CMOS, the state of the chips of the machine, and the contents of the floppy disks.

It doesn't hold the data of hard disks and IC memory cards, because they can be very large. Instead, when you load a state, Geartowns undoes the writes made to them since the state was saved, using a history of about the last 32 MB of writes to each one. If the history doesn't reach back far enough, the state still loads, and Geartowns warns you that the disk or the card changed.

A state saved at the end of a session also loads without a hard disk warning at the next launch, as long as the disk image wasn't changed in between. The IC memory card is checked on its own. See [Hard Disks](Hard-Disks#disk-writes-and-save-states).

A floppy disk that a state brings back, and that no file of yours matches, shows as *Saved-state image*. See [Floppy Disks](Floppy-Disks#save-states).

### When a State Can Load

A state only loads into a machine like the one that saved it:

- The same model, CPU type, RAM size, FPU, MIDI card and Prefetch Queue setting. The CPU speed can be different.
- The same CD-ROM, if the state had one.
- The same floppy disks, or empty drives. A state brings back its floppy disks into empty drives.
- The same hard disks, on the same IDs and with the same sizes.
- An IC memory card of the same size, or no card if there was none.

If something doesn't match, the state doesn't load, and a notification tells you.

States saved by an older version of Geartowns may not load. The slot then tells you which version saved it.

### From the Command Line

`--load-state` loads a slot, from 1 to 5, or a state file, once the media is loaded. See [Command Line](Command-Line).

## Rewind

Rewind takes you back in time while you hold a key, to undo a mistake. It keeps a snapshot of the machine every few frames.

**Geartowns → Rewind** has these settings:

- **Enabled** turns rewind on. It is off by default, because the snapshots cost performance.
- **Speed** sets how fast time goes back, from 1x to 8x. At the default of 2x, each second you hold the key rewinds two seconds.
- **Rate** sets how often a snapshot is taken, from every frame to every 60 frames. The default is every 4 frames. Fewer snapshots rewind further with the same memory.
- **Memory** sets how much memory the snapshots can use, from 128 MB to 2048 MB. The default is 256 MB. When it is full, the oldest snapshots are dropped.

The menu also shows how many seconds are recorded. If the memory is too small for a single snapshot, it shows how much is needed.

Hold `Ctrl+Shift+B` to rewind. Release it to play from that point.

With the [debugger](Debugger) enabled, rewind takes a snapshot on every frame and at every stop of the debugger, with a fixed budget of 1024 MB. **Debug → Show Rewind** opens a window to move through them.

Loading a save state clears the rewind history.

## Run-Ahead

Every game has some delay between pressing a button and seeing the result on screen. **Run-ahead** removes part of that delay. Each time the screen updates, Geartowns runs a few frames ahead, shows the result, and then goes back.

**Geartowns → Run-Ahead** chooses **Disabled**, the default, **1 Frame**, **2 Frames** or **3 Frames**. Each frame of run-ahead adds the work of running one more frame, so use the lowest value that feels right.

If the computer can't keep full speed, Geartowns lowers the number of frames by itself, down to none, and raises it again, up to your choice, when there is room. A **Run-Ahead reduced** notification tells you when it stays lowered. The setting in the menu doesn't change.

Run-ahead is ignored while fast forwarding, while the debugger is enabled and while the [VGM recorder](Screenshots-and-Recording#vgm-recorder) runs.

## Fast Forward

**Geartowns → Fast Forward → Enabled** runs the game faster than normal. The hotkey `Ctrl+Shift+F` turns it on and off.

**Speed** chooses **X 1.5**, **X 2**, **X 2.5**, **X 3** or **Unlimited**. The default is X 2.

Vertical sync is off while fast forward is on.

To fast forward automatically when a CD-ROM load is detected, see [Fast Forward Loads](CD-ROM#fast-forward-loads).

## Pause

**Geartowns → Pause**, or `Ctrl+Shift+P`, stops the emulation until you resume it.

**Emulator → Pause When Inactive**, off by default, pauses the game while the window doesn't have the focus. It doesn't pause while the [MCP server](MCP-Server-and-Agent-Skills) runs.

## RetroArch

In the RetroArch core, save states, rewind and run-ahead are RetroArch's own. They work much the same way, with these differences:

- RetroArch states remember which floppy disks were inserted, but not their contents. Writes made to a floppy after the state was saved stay.
- Desktop states don't load in the core.

See [Libretro Core](Libretro-Core#save-states).
