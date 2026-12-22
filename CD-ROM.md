Every FM Towns has a CD-ROM drive, and most of its software came on CD-ROM. Geartowns reads disc images and folders. On Windows, macOS and Linux, it can also read real discs from your computer's drive.

## Image Formats

Geartowns reads these CD-ROM images:

- **`cue` and `bin`**: a cue sheet that describes the tracks, and the files that hold them. Open the `.cue` file, and keep the files it lists next to it.
- **`iso`**: a single data track.
- **`chd`**: MAME's compressed format.
- **`zip`**: a zip file that holds a `cue` sheet and its files. If it has several cue sheets, Geartowns opens the first one it finds.
- **`m3u`**: a playlist of several discs. See [Multi-Disc Games](#multi-disc-games).

A cue sheet can have data tracks of type `MODE1/2048` or `MODE1/2352`, and audio tracks of type `AUDIO`. Tracks of type `MODE2` aren't supported.

The audio tracks of a cue sheet can be stored in these files:

- Raw `bin` files.
- `wav` files.
- `flac` files.
- Ogg Vorbis files, with the `ogg` or `oga` extension.

WAV tracks must be uncompressed PCM. WAV and FLAC tracks must be 44100 Hz, 16-bit and stereo. Ogg Vorbis tracks must be 44100 Hz and stereo. Other formats, such as MP3, Opus or FLAC inside an Ogg file, aren't supported.

## Inserting a Disc

Use one of these:

- **Drives → CD-ROM → Insert Image...**, or `Ctrl+Shift+O`.
- **Drives → CD-ROM → Insert Folder...** for a [folder on your computer](#folders).
- Drag and drop the image or folder on the window.
- **Drives → CD-ROM → Recent**, which lists the last 10 discs and playlists.
- The [command line](Command-Line).

Inserting a new image while another one is in the drive swaps them. You don't need to eject the first one.

**Drives → CD-ROM → Eject** removes the disc.

If the machine waits for a disc, it boots the one you insert. Otherwise, use **Geartowns → Reset** to boot it, or **Geartowns → Power On** if the machine is off.

With the normal boot order, the FM Towns boots from a bootable CD before floppy disks and hard disks. A bootable [IC memory card](IC-Memory-Card#booting-from-a-card) boots even before the CD. You can also choose the device to boot from. See [Machine Settings](Machine-Settings#boot-device).

Some discs aren't bootable and need a floppy disk to start. See [Floppy Disks](Floppy-Disks#games-that-need-a-floppy-disk).

## Folders

To copy files into Towns OS, choose **Drives → CD-ROM → Insert Folder...** and select the folder on your computer. Geartowns presents the folder and its subfolders as a read-only ISO 9660 data CD. It reads the files directly, without creating an image on your computer. The disc has no boot sector or audio tracks.

Boot from a floppy or hard disk with a CD-ROM driver, or insert the folder after Towns OS starts. If your CD-ROM drive is `Q:`, use `DIR Q:` to list the files and `COPY Q:\README.TXT A:\` to copy a file to a floppy. Eject a physical disc before inserting a folder.

The folder name supplies the volume label. File names use uppercase letters, digits and underscores, with up to eight characters and a three-character extension. Geartowns shortens longer names and adds a number to keep names distinct. For example, `My Long File Name.txt` becomes `MYLONG_1.TXT`. Non-ASCII characters, including Japanese characters, become underscores.

The disc can hold about 878 MiB, including directories and padding. If it is too large, select a smaller folder. Geartowns skips links, names beginning with a dot and system files such as `desktop.ini`. It warns when it leaves out entries that exceed the eight directory levels, including the root, or other disc limits.

Eject and reinsert the folder after changing its contents. Geartowns builds the directory listing at insertion and reads file data as needed unless **Preload CD-ROM in RAM** is on. Editing a file while the disc is inserted can leave a mix of old and new data. Changes to file names, sizes or timestamps can make Geartowns recognize a different disc and refuse an earlier save state.

## Multi-Disc Games

An `m3u` playlist is a text file that lists the discs of a game, one per line. A path can be absolute, or relative to the folder of the playlist. Lines that start with `#` are comments.

```
Game (Disc 1).cue
Game (Disc 2).cue
```

Load the playlist instead of the first disc. Then use **Drives → CD-ROM → Disc in Playlist** to change discs when the game asks.

A playlist can also list folders as data CDs and include floppy disk images. When the playlist loads, the first ones go into the floppy drives.

Every disc of a playlist shares the settings of the first one. See [Per-Game Settings](Per-Game-Settings#multi-disc-games).

## Physical Discs

On Windows, macOS and Linux, Geartowns can read a real FM Towns disc in your computer's drive.

1. Put the disc in the drive.
2. Make sure the emulated drive is empty. Eject the image that is in it, if any.
3. Use **Drives → CD-ROM → Insert Physical Disc...**.
4. Pick the drive in the list and click **Open**. **Refresh** looks for drives again.

A physical disc must always be ejected before another disc goes in. While it is in the drive, **Insert Image...** and **Recent** are disabled. **Eject** removes the disc from the emulated drive, and asks your computer's drive to eject it.

**Drives → Remember Drives** puts back, at the next start, the images that were in the drives. Physical discs aren't remembered. Insert them again. See [Per-Game Settings](Per-Game-Settings#remember-drives).

## Read Speed

The CD-ROM drive of the ME and every later model reads at double speed in high-speed mode. The other models read at single speed.

**Drives → CD-ROM → Read Speed** can make the drive read faster than the real one. The choices are **Auto**, **1x**, **2x**, **4x** and **8x**. **Auto** reads at the speed of the model's drive.

A faster drive shortens loading times. Some software doesn't expect it and may break, so go back to **Auto** if a game misbehaves.

With a game loaded, the change is saved for that game. With nothing loaded, it changes the general setting. See [Per-Game Settings](Per-Game-Settings).

## Fast Forward Loads

**Drives → CD-ROM → Fast Forward Loads** runs the emulation at maximum speed during loading screens. It is off by default.

Geartowns treats a moment as a loading screen when these happen together:

- The drive has been reading data.
- The picture stays still.
- The game is silent.

It can stay at maximum speed through short pauses in the reading. It stops when the picture moves, when sound or CD audio starts, and when the drive stays idle. Pressing a key or a button makes it check the screen again. It doesn't run while the emulation is paused or rewinding.

A violet fast forward icon shows while it is active. **Emulator → Notifications → Fast Forward Loads** turns this icon on and off.

Fast Forward Loads is off while the debugger is enabled.

## Preload CD-ROM in RAM

**Drives → CD-ROM → Preload CD-ROM in RAM** reads the whole disc image into your computer's memory when it loads. It uses more memory, and it avoids reading from slow storage, such as a network drive, while you play. It takes effect with the next disc you load. It doesn't apply to physical discs.

## Drive Activity

A small CD icon in the top right corner of the screen lights up while the drive reads. **Emulator → Notifications → Drive Activity** turns these icons on and off.

## RetroArch

The RetroArch core reads `cue`, `iso` and `chd` images and `m3u` playlists. It doesn't read zipped CD-ROM images, so extract them, or convert them to `chd`. Use RetroArch's **Disc Control** menu to change discs.

**Preload CD-ROM (restart)** takes effect the next time you insert a disc. For the current CD, resume the game, then eject and reinsert it.

**Fast Forward CD-ROM Loads** and **Fast Forward CD-ROM Loads Notification** appear only in frontends that let the core control fast forwarding. The notification is a message when fast forwarding starts. See [Libretro Core](Libretro-Core#cd-rom).
