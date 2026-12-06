Fujitsu sold Windows 3.1 and Windows 95 for the FM Towns. This guide installs MS-DOS 6.2, then Windows 3.1, then Windows 95 on an emulated FM Towns II MX, with its high-resolution video.

The guide was tested with these versions for the FM Towns:

- MS-DOS 6.2 L10, on six floppy disks.
- Windows 3.1 L12, a Setup Disk floppy and a CD-ROM.
- The Windows 95 Upgrade CD-ROM.

You can stop after Windows 3.1 if you don't want Windows 95.

## Before You Start

### Why the Order Matters

Each step needs the one before it:

- Windows 3.1 Setup refuses a hard disk without MS-DOS on it.
- The Windows 95 CD is an upgrade, which installs over Windows 3.1.

### Firmware

The MX runs on the V10 firmware set. See [Firmware](Firmware).

### Machine Settings

The [Game Database](Game-Database) knows the Windows 3.1 CD-ROM and Setup Disk, and on **Auto** it picks an FM Towns (Model 1/2) with 4 MB for them. Set the machine by hand instead, so Windows can use the MX's high-resolution video and more memory:

1. Make sure nothing is loaded. Open **Emulator → Machine** and check that it says **General settings**. See [Per-Game Settings](Per-Game-Settings).
2. Set **Model** to **FM Towns II MX**.
3. Set **Main RAM** to **16 MB**.

These settings now apply to every game without settings of its own. Set them back to **Auto** when you're done with Windows. See [Starting Windows Later](#starting-windows-later).

You can also start Geartowns from the command line with `--model mx --ram 16` instead, which applies to that run only. See [Command Line](Command-Line).

### Keyboard

By default, the arrow keys, `A`, `S`, `X` and `Z` drive the gamepad in port 1, so they don't type. You'll type commands such as `winsetup`, so free them first:

- With nothing loaded, set **Input → FM Towns Ports → Port 1 → Keyboard Mode** to **FM Towns Keyboard**.

See [Controllers and Mouse](Controllers-and-Mouse#playing-with-the-keyboard).

### Floppy Disks

Setup writes to its floppy disks, and the Windows 3.1 Setup Disk refuses to work when it is write protected.

Keep **Drives → Floppies → Remember Changes** on **Working Copy**, the default. Make sure **Write Protected** is off for drive 1. The writes then go to a working copy, and your image files stay as they are. See [Floppy Disks](Floppy-Disks#saving-disk-changes).

## Step 1: Create the Hard Disk

1. Open **Drives → Hard Disks → ID 0 → New Blank Disk...**.
2. Choose **Custom** and enter **240** MB, the size this guide was tested with. Keep **Formatted** checked.
3. Click **Create...** and save the image.

A formatted disk has partitions of up to 127 MB each, so this disk has two. Keep **Drives → Hard Disks → Assign Drive Letters** on, its default, so MS-DOS can use them. In this guide, the first partition is drive D:. See [Hard Disks](Hard-Disks#new-blank-disks).

If the machine is on, the disk attaches at the next reset.

## Step 2: Install MS-DOS 6.2

1. Insert MS-DOS disk 1 in floppy drive 1, with **Drives → Floppies → Drive 1 → Insert...**.
2. If the machine is off, use **Geartowns → Power On**. Then use **Geartowns → Reset and Boot From → Floppy 1**.
3. After the FM Towns logo, MS-DOS Setup starts on its own.
4. Press `Enter` to accept each screen, then press `Y` to start the installation.
5. On this disk, Setup warns that the drive isn't an "MS-DOS 512" partition. This only matters for DoubleSpace, the disk compression of MS-DOS, so you can continue without it.
6. When Setup asks for the next disk, insert it in drive 1 and press `Enter`. Do this for disks 2 to 6.
7. When Setup finishes, eject the floppy with **Drives → Floppies → Drive 1 → Eject**, and let Setup restart the machine.

MS-DOS now starts from the hard disk. From now on, a plain reset with no CD in the drive boots MS-DOS.

## Step 3: Install Windows 3.1

1. Insert the Windows 3.1 CD-ROM, with **Drives → CD-ROM → Insert Image...**.
2. Insert the Windows 3.1 Setup Disk in floppy drive 1.
3. Use **Geartowns → Reset and Boot From → Floppy 1**.
4. In the first Setup menu, choose to install Windows. Press `Enter`.
5. Setup asks for the drive with MS-DOS. Choose **D** and press `Enter`.
6. Setup asks where to install Windows. Choose **D** and press `Enter`.
7. Windows Setup starts. Choose **Custom Setup**, so you can see the hardware it detects.
8. Accept `D:\WINDOWS` as the folder.
9. Setup detects the MX's video and picks the 640x480 display with 256 colors. Accept it.

Setup then switches to graphics mode:

10. Type your name and company.
11. Choose the components to install. You can leave out the printer and the extra applications.
12. Setup proposes a swap file for virtual memory. A smaller one, such as 8 MB, saves disk space.
13. Setup copies the files. The font step takes a while.
14. Accept the changes to `CONFIG.SYS` and `AUTOEXEC.BAT`.
15. When Setup asks you to remove the Setup Disk, eject it with **Drives → Floppies → Drive 1 → Eject**, then continue. Setup restarts the machine.

### Starting Windows 3.1

The Windows CD isn't bootable. With it still in the drive, a plain reset may stop with a message about the system. Eject the CD and reset, or use **Geartowns → Reset and Boot From → Hard Disk ID 0**.

When MS-DOS starts, type `win` and press `Enter`.

### Changing the Resolution in Windows 3.1

Windows 3.1 on the MX has three display modes:

| Mode | Colors |
|---|---|
| 640x480 | 256 colors. This is the mode Setup picks |
| 640x480 | 16 million colors |
| 1024x768 | 256 colors |

The display driver can't be changed while Windows runs, because Windows has it open. Change it from MS-DOS:

1. Exit Windows.
2. Type `cd \windows` and press `Enter`.
3. Type `winsetup` and press `Enter`. On the FM Towns, this is the name of the Windows Setup program for MS-DOS.
4. Select the **Display** line, press `Enter`, and choose the mode from the list.
5. Confirm the change, then type `win` to start Windows in the new mode.

## Step 4: Install Windows 95

1. Start Windows 3.1, as described above.
2. Insert the Windows 95 Upgrade CD-ROM, with **Drives → CD-ROM → Insert Image...**. In this guide, the CD-ROM drive is Q:. If MS-DOS shows another letter, use that one.
3. In Program Manager, open **File → Run**, type `q:\setup` and press `Enter`.
4. Setup checks the disk first, then starts its wizard.

Follow the wizard:

5. Accept the license agreement.
6. Accept `D:\WINDOWS` as the folder.
7. Setup offers to save your old system files, so you can uninstall Windows 95 later. Choosing **No** saves about 16 MB of disk space.
8. Choose **Typical**.
9. Type the product key of your Windows 95 CD.
10. Setup analyzes the computer. Accept the defaults for the components.
11. Setup offers to create a startup disk. You can skip it.
12. Setup copies the files.
13. Click **Finish**. The machine restarts into Windows 95.

On the first start, Windows 95 sets up the hardware and its menus, and asks for the time zone. Then it restarts once more. This first start takes several minutes.

### Starting Windows 95

With the Windows 95 CD in the drive, use **Geartowns → Reset and Boot From → Hard Disk ID 0**. With no CD in the drive, a plain reset is enough.

Windows 95 starts at 640x480 with 16 million colors.

### Changing the Resolution in Windows 95

Windows 95 on the MX was tested in these modes:

| Mode | Colors |
|---|---|
| 640x480 | 16 million colors. This is the mode Windows 95 starts in |
| 1024x768 | 256 colors |

1. Open **Display Properties**: right click the desktop and choose **Properties**, then open the **Settings** tab.
2. Move the **Desktop area** slider to the size you want. Windows lowers the colors to 256 by itself at 1024x768, because the high-resolution video shows 16 million colors only at 640x480.
3. Click **Apply**, and let Windows restart.

## Starting Windows Later

To start the installed system another day:

1. Set the machine to the MX with 16 MB again, or start Geartowns with `--model mx --ram 16`.
2. Attach the hard disk at ID 0, with **Drives → Hard Disks → ID 0 → Attach...**, or with `--hd0` on the command line.
3. If the machine is off, use **Geartowns → Power On**. Then use **Geartowns → Reset and Boot From → Hard Disk ID 0**.

For example, from the command line:

```
geartowns --model mx --ram 16 --hd0 "Windows.hdd" --boot-device hard_disk0
```

## Tips

- Back up the hard disk image after each step. A copy is a quick way back if a later step goes wrong. First leave Windows and close Geartowns, so the pending writes are saved to the image. If Geartowns says it couldn't save the hard disk, retry before you copy it.
- Leave Windows the usual way, with **Exit Windows** in Windows 3.1, or **Start → Shut Down** in Windows 95. Hard disk writes are saved a few seconds after the machine stops writing. See [Hard Disks](Hard-Disks#disk-writes-and-save-states).
- The MA and the HC have the same high-resolution video as the MX. This guide was tested only on the MX.
