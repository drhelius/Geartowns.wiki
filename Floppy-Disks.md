The FM Towns has floppy disk drives, and many programs came on floppy disks. Many CD-ROM games also came with a floppy disk: to boot the game, to save progress, or as a key disk that the game checks to prove you own it.

## Drives and Disk Types

Most models have two floppy drives. The HC and the Marty have one.

The FM Towns uses high density (2HD) disks in its own format, with 1.23 MB per disk. Its drives also read double density (2DD) disks, of 640 KB and 720 KB. The models with a three-mode drive also read 1.44 MB disks. See [Supported Models](Supported-Models#floppy-drives).

When you insert a 1.44 MB disk and **Model** is on **Auto**, and the model Auto chose can't read it, Geartowns picks the HG, the first model that reads them, if its firmware is found.

## Image Formats

Geartowns reads these floppy images:

- **`d77` and `d88`**: images that describe each track and sector. One file can hold several disks.
- **`hdm`, `xdf`, `img` and `bin`**: raw images, a plain copy of the sectors. They must have a standard size, such as 1.23 MB, 1.44 MB, 720 KB or 640 KB. Some padded images are accepted too.
- **`mfm`**: HxC images, which record each track at a lower level. They can keep copy protections.
- **`zip`**: a zip file with up to 64 of the images above.
- **`m3u`**: a playlist of disks, one path per line.

An `hdm` image larger than 8 MB is a hard disk, not a floppy. See [Hard Disks](Hard-Disks).

## Inserting a Disk

The floppy drives are in **Drives → Floppies**, as **Drive 1** and, on models with two drives, **Drive 2**. Each drive has these items:

- **Insert...** opens an image.
- **Recent** lists the last 10 disks.
- **Eject** removes the disk.
- **Disk in Image** appears when the image holds several disks. Pick the disk to put in the drive.

When you insert an image with several disks in drive 1, and drive 2 is empty, Geartowns asks whether to put the next disk in drive 2.

On models with two drives, **Drives → Floppies → Swap Floppy 1 and 2** exchanges their disks.

You can also drag and drop an image on the window, or give it on the [command line](Command-Line) with `--fd1` and `--fd2`. A dropped image always goes to drive 1:

- If it holds several disks, drive 2 gets the next one. In a zip, Geartowns looks for a bootable disk first.
- If it holds a single disk, drive 2 is emptied. Use **Insert...** to keep the disk in drive 2.

The same disk can't be in both drives at once.

## Write Protection

A real floppy disk has a tab that protects it from writes. **Write Protected**, in the menu of each drive, does the same. With no disk in the drive, it sets the protection of the next disk you insert.

A `d77` or `d88` image can also be marked as protected inside the file. Such a disk starts protected, and **Write Protected** can still change it.

## Saving Disk Changes

Games write to floppy disks to save your progress. **Drives → Floppies → Remember Changes** decides where those writes go:

- **Working Copy**, the default: the image file is never changed. Writes go to a copy in the `Save Files` folder, and Geartowns uses that copy each time you insert the same disk.
- **Original Image**: writes go straight into the image file. Images that can't be written this way still use a working copy. These are `zip` and `mfm` images, images with several disks, and read-only files.
- **Off**: disks are inserted write protected, and no working copy is made. If you turn the protection off, use **Save As...** to keep the changes.

The choice applies from the next disk you insert.

A working copy is a `d77` file named after the image and its contents, for example `Game.1A2B3C4D.geartowns.d77`. The `Save Files` folder is set in **Emulator → Directories → Save Files**. See [Files and Folders](Files-and-Folders).

### When Changes Are Written

Geartowns writes the changes a few seconds after the machine stops writing to the disk. It also writes them when you eject the disk, when you insert another disk in the same drive and when you quit.

If changes are still pending when you eject or replace a disk, Geartowns asks whether to save them, discard them or cancel. If they can't be saved, use **Save As...** to write the disk somewhere else.

The menu of each drive also has:

- **Save Changes**, which writes the changes now.
- **Save As...**, which saves the disk to a new file and uses that file from then on. It can save as `d77`, or as a raw image when the disk has a standard layout. If the disk came from an image with several disks, reopen that image to use its other disks.
- **Discard Changes...**, which takes the disk back to its last saved contents.

An orange *Unsaved changes* line in the menu tells you that a disk has changes that aren't written yet.

## New Blank Disks

**New Blank Disk...**, in the menu of each drive, creates a disk and inserts it. Use it for games that ask for a save disk or a user disk.

You choose the disk type:

- **2HD 1.23 MB (FM Towns)**, the default.
- **2DD 640 KB**.
- **2DD 720 KB**.
- **2HD 1.44 MB**.

With **Formatted** checked, the disk is an empty data disk, ready to use. An unformatted disk must be formatted by Towns OS or by the game, and it can only be saved as `d77`.

## Copying Files to a Disk

Geartowns can copy files from your computer to a floppy disk. Use it to move your own files into the machine, or to make a user disk that a game asks for.

The menu of each drive has two options for this:

- **New Disk From Folder...** creates a disk with the files of a folder and inserts it. Subfolders are copied too. You choose the folder, then the disk type, then where to save the image. The disk is always formatted.
- **Add Files to Disk...** copies the files you choose to the main folder of the disk in the drive. The disk must be a formatted data disk, and it can't be write protected.

Added files are saved like any other change to the disk. See [Saving Disk Changes](#saving-disk-changes). The machine sees a new disk in the drive, as if you had taken the disk out and put it back. A program that was using the disk reads it again.

These options are only in the desktop app.

### File Names

DOS on the FM Towns uses short names. A name has up to eight characters, then a dot and up to three more, such as `README.TXT`.

A name that already fits is kept, in capitals. Other names are shortened and get a number, such as `MYLONG~1.TXT`. Spaces are removed, and characters that DOS names can't hold become `_`. Japanese characters become `_` too. A notice tells you how many names were changed.

When a file you add has the same name as a file on the disk, it replaces that file. A file whose name had to be shortened never replaces anything. It gets the next free number instead.

### What Isn't Copied

Geartowns skips files whose names start with a dot, system files such as `Thumbs.db` and `desktop.ini`, and links to other folders.

DOS can't reach a folder whose path is longer than 63 characters. Such a folder is left out, with everything in it. Items that can't be listed are left out too. A notice tells you how many items were left out.

If a file can't be read while it's copied, nothing is written. Geartowns shows which file it couldn't read.

### When the Files Don't Fit

Nothing is written unless everything fits. If the files need more space than the disk has free, Geartowns says how much they need and leaves the disk as it was.

The main folder of a disk has a fixed number of entries, and the disk label uses one of them. A 2HD 1.23 MB disk has 192, a 2DD disk 112 and a 2HD 1.44 MB disk 224. Subfolders have no such limit, so put large groups of files in a folder.

## Save States

Desktop save states include the contents of the floppy disks. Loading a state puts back the disks it had.

A state doesn't load while a drive holds a different disk from the one in the state. Eject it, or insert the matching disk, first.

When a state brings back a disk that no file of yours matches, the drive shows *Saved-state image*. Use **Save As...** to keep that disk in a file.

See [Save States, Rewind and Run-Ahead](Save-States-Rewind-and-Run-Ahead).

## Games That Need a Floppy Disk

The [Game Database](Game-Database#floppy-disks) knows which CD-ROM games came with a floppy disk. When such a game starts and the floppy drives are empty, Geartowns shows a notice:

- **Boots from its floppy disk**: the game starts from its floppy disk. Insert it in drive 1 and reset.
- **Needs its floppy disk**: the game uses its floppy disk. Insert it in drive 1.
- **Came with an optional floppy disk**: the game runs without it.
- **Its original floppy disk is copy protected**: the original disk has a copy protection. Use an image that keeps it, such as an HxC `mfm` image. Raw images such as `hdm` can't hold it.

A game that saves to a write-protected disk may look frozen, because some games don't show the disk error. If a game stops when it saves, check that its disk isn't write protected.

## Drive Activity

Small icons marked 1 and 2 in the top right corner of the screen light up while each drive is used. They are green for reads and amber for writes. **Emulator → Notifications → Drive Activity** turns them on and off.

## RetroArch

In the RetroArch core, floppy disks are loaded as content or from an `m3u` playlist, and changed from RetroArch's **Disc Control** menu.

RetroArch save states remember which floppy was in each drive, but not its contents. Loading a state doesn't undo what was written to a floppy since. See [Libretro Core](Libretro-Core#floppy-disks).
