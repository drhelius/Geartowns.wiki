The FM Towns can use hard disks. Geartowns emulates them with disk image files, so you can install games, keep Towns OS on a disk and boot from it.

## SCSI and Disk IDs

The FM Towns connects hard disks through SCSI, an interface that several devices can share. Each device on it has an **ID**, a number that tells the devices apart. Geartowns lets you attach up to seven hard disks, on IDs 0 to 6.

Not every model has SCSI built in:

- **1F/2F and later models**: the SCSI interface is built in.
- **FM Towns (Model 1/2)**: it had no built-in SCSI. Geartowns fits a SCSI card while a hard disk is attached.
- **FM Towns Marty**: it has no SCSI, so hard disks can't be used.

## Image Formats

Geartowns reads two kinds of hard disk images:

- **Raw images**: a plain copy of the disk, made of 512-byte sectors. They use the `hdd` extension, or `h0` to `h6`. An `hdm` image over 8 MB is also a hard disk. A smaller `hdm` image is a floppy disk.
- **MAME hard disk `chd`**: a compressed image. Geartowns never changes the `chd` file. The first time it saves changes to the disk, it makes a full-size raw working copy in the `Save Files` folder, and uses that copy from then on. See [Files and Folders](Files-and-Folders#the-save-files-folder).

Raw images are written directly, unless they are read-only files or you turn on **Write Protected** for their ID.

## Attaching a Disk

In the desktop app, open **Drives → Hard Disks**, choose an ID, such as **ID 0**, and use **Attach...**. You can also drag and drop the image on the window, or give it on the [command line](Command-Line).

With drag and drop and the command line, the extension of the file picks the SCSI ID:

- `h0` to `h6`: that ID.
- `hdd`, a hard disk `chd`, and `hdm` over 8 MB: the first free ID.

On the command line, `--hd0` to `--hd6` attach an image to a given ID, whatever its extension.

Attaching or detaching a disk while the machine runs takes effect at the next reset. **Drives → Hard Disks → Reset to Apply Changes** resets the machine to apply it.

In RetroArch, load the image as content, alone or in an `m3u` playlist together with the CD. Changes go to a working copy in the save directory, so the original is never written. See [Libretro Core](Libretro-Core).

## Disk Writes and Save States

Geartowns saves the changes to the image a few seconds after the machine stops writing to the disk.

[Save states](Save-States-Rewind-and-Run-Ahead), rewind and run-ahead record which disks are attached and their sizes, but not their contents. Load a state with the same disks on the same IDs.

When you load a state, Geartowns undoes the disk writes made since that state was saved. It keeps a history of about the last 32 MB of writes for each disk to do this. If the history doesn't reach back far enough, the state still loads, and Geartowns warns you that the disk changed.

The write history starts over each time a disk is attached. To bridge two sessions, Geartowns saves the pending writes when you close it or detach a disk, and records the final write position in a small `.mark` file in the `Save Files` folder. A state saved at that position, at the end of a session, then loads without a warning after you attach the same disk again. Geartowns checks that the disk image still has the same size and modification time, so a disk changed in between gets the warning.

## New Blank Disks

To create a new disk, open **Drives → Hard Disks**, choose an ID and use **New Blank Disk...**. The sizes are 40, 100, 127, 250 and 500 MB, or a custom size.

A disk is divided into **partitions**, sections that Towns OS uses as separate drives. The **Formatted** option, checked by default, decides how the new disk starts:

- **Formatted** checked: the disk is partitioned and formatted the way Towns OS does it. It gets empty partitions of up to 127 MB each, up to ten. It holds no operating system, so it can't start the machine on its own. Use it to install games, or MS-DOS.
- **Formatted** unchecked: the disk is completely empty. Use it to install Towns OS with its own tools.

## Installing Games

Many games can install to a hard disk. Some of them must be installed, and the [Game Database](Game-Database#hard-disk-installation) lists those.

1. Create a disk with **New Blank Disk...** and **Formatted** checked.
2. Boot the game from its CD, with the disk attached.
3. Follow the game's install program.

## Installing Towns OS

1. Create a disk with **New Blank Disk...** and **Formatted** unchecked.
2. Boot the Towns OS V2.1 CD.
3. Open the **Tools** folder in TownsMENU V2.1 and run **HD Install**.
4. When it finishes, eject the CD and reset.

Towns OS V2.1 needs 4 MB of RAM to start from a hard disk. When **Main RAM** is on **Auto**, Geartowns gives the machine at least 4 MB while a disk is attached. The exception is a game that the [Game Database](Game-Database) knows, which keeps its own amount, unless the database marks it as installing to a hard disk, or you choose a hard disk as the boot device. See [Machine Settings](Machine-Settings#main-ram).

To install MS-DOS and Windows on a hard disk, follow [Installing Windows](Installing-Windows).

## Booting From a Hard Disk

The machine boots from a bootable CD before it tries the hard disk.

To boot from the disk with a CD inserted, use **Geartowns → Reset and Boot From** and pick the disk. It holds down the system ROM's boot keys through the reset. These are the H key and the number of the SCSI ID. Disks on IDs 0 to 4 can be booted this way.

The Model 1/2 and Marty system ROMs don't read these keys.

**Drives → Default Boot Device**, and `--boot-device` on the command line, choose a boot device for every power on and reset. See [Machine Settings](Machine-Settings#boot-device).

## Fast Disk Timing

By default, hard disks run at the pace of the real machine.

**Fast Disk Timing**, in **Drives → Hard Disks**, shortens the SCSI bus phases and the data transfers. With it on, the machine waits about a quarter of the time for the disk when it loads, saves or installs. The change takes effect at once. With a game loaded, it is saved for that game. See [Per-Game Settings](Per-Game-Settings). In RetroArch the option is called **Fast Hard Disk Timing**.

Programs that time the disk can tell the difference. Turn it off if one of them misbehaves.

## Drive Letters

Towns OS gives each partition of a hard disk a drive letter, such as D: or E:. It keeps these letters in the model's CMOS, the small battery-backed memory of the machine, not on the disk itself. Towns OS only uses the partitions that have a letter.

This means a disk that was installed on another model, or with another tool, may have no letters on your machine, and it won't boot. Geartowns can fix this for you with **Assign Drive Letters**, in **Drives → Hard Disks**.

- **Assign Drive Letters on** (the default): at each reset, Geartowns gives free letters, starting at D:, to the partitions of attached disks that have none. Letters that are already set are kept.
- **Assign Drive Letters off**: you assign the letters yourself in Towns OS:
  1. Boot the Towns OS V2.1 CD.
  2. Open **Settings → Drive Configuration**.
  3. Click the disk's SCSI ID, then **Add Drive** and **Execute**.
  4. Eject the CD and reset.
