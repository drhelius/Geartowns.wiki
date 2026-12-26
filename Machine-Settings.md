The machine settings decide which FM Towns Geartowns emulates: the model, its CPU speed, its memory and its optional hardware. They are in **Emulator → Machine**.

Most of the time you don't need to change them. Nearly every setting starts on **Auto**. Auto uses the recommendations of the [Game Database](Game-Database) for the games it knows, and the model's defaults for the rest.

## The Machine Menu

The top of **Emulator → Machine** shows the machine:

- A summary line with the model, the CPU and its clock, and the amount of RAM. When the machine is off, it shows the machine of the next power on.
- **After reset**, followed by the new summary, when a change you made alters it. Such changes only apply at the next reset.
- Where the model came from. **Game detected** names the game when the [Game Database](Game-Database) picked the model. **Auto: 1.44 MB floppy disk** means a 1.44 MB disk picked it. **Auto: game not detected** means Auto used its default.
- Warnings in amber, when the machine lacks something the game needs. The list of warnings is further down this page.
- **General settings** or **Settings for** a game. This tells you whether a change will apply to every game or only to the one that is loaded. See [Per-Game Settings](Per-Game-Settings).

Below that are the settings, described in the next sections.

## Applying Changes

Model, CPU Speed, Main RAM, FPU, Speed Mode, MIDI Card and Prefetch Queue take effect at the next reset or power on. The real hardware can't change while it runs, and neither can the emulated one.

While the machine runs, a pending change adds **Reset to Apply Changes** at the bottom of the menu. You can also use **Geartowns → Reset** or `Ctrl+Shift+R`.

## Model

**Model** chooses which FM Towns to emulate. [Supported Models](Supported-Models) describes each one.

On **Auto**, Geartowns starts with the model the [Game Database](Game-Database) names for the game, or with the FM Towns (Model 1/2) when the game isn't in the database. Then it adjusts that choice:

- A game that prefers 16-bit PCM sound, on a model without it, gets the first model that has it, usually the ME.
- A game that needs a 486 gets the HR when its own model has no firmware.
- When a 1.44 MB floppy disk is inserted, and the model has no drive that reads them, it gets the HG.

Auto only picks a model that has suitable firmware. If the chosen model has none, Auto falls back to another model, and warns when the game needed that model. See [Firmware](Firmware).

Models with no firmware at all are grayed out in the list. Hover over a model to see its details and the state of its firmware.

## CPU Speed

**CPU Speed** sets the clock of the emulated CPU. The choices are 16, 20, 25, 33, 40, 50, 66 and 100 MHz. When the model's own clock is one of them, it is marked *(Original)*.

On **Auto**, the CPU runs at the model's original clock. When **Model** is also on **Auto**, the game database can ask for another clock.

A faster CPU makes slow games smoother. Some games depend on the original speed, so they may run too fast or misbehave at a higher clock.

## Main RAM

**Main RAM** sets the amount of memory. Each model offers the sizes its real memory slots allowed, and its original size is marked *(Original)*. If you choose a size the model doesn't have, Geartowns uses the next larger size it has, or its largest.

On **Auto**, the machine gets the model's original amount, with two exceptions:

- When **Model** is also on **Auto** and the game database asks for more memory, the machine gets that amount.
- When a hard disk is attached, the machine gets at least 4 MB, because Towns OS needs it to start from the disk. A game that the database knows keeps its own amount, unless the database marks it as installing to a hard disk, or you choose a hard disk as the boot device.

More memory doesn't make games faster. It also makes [save states, rewind and run-ahead](Save-States-Rewind-and-Run-Ahead) slower and larger. Use **Auto**, or a value a game asks for.

## FPU

**FPU** fits a floating point unit, a math coprocessor that few programs use. Models with a socket can take an 80387 or a 487SX. The 486DX2, Am486DX4 and Pentium models have one built in.

On **Auto**, the model keeps its original setup. When **Model** is also on **Auto**, an FPU is fitted if the game database asks for one and the model has a socket. A built-in FPU is always there.

## Speed Mode

The FM Towns II models, except the UX, can run in **compatible** or **high-speed** mode. High-speed mode shortens memory waits. On the 486 models, the CPU cache can be used too, and models with a double-speed CD-ROM drive can read at double speed.

The system ROM sets the mode at each reset, from a setting that TownsMENU saves in the [CMOS](Files-and-Folders#cmos), the battery-backed memory that keeps the machine's settings. A new CMOS starts in compatible mode.

**Speed Mode** has three choices:

- **Auto**: uses high-speed mode when **Model** is on **Auto** and the game database picks a 486 or later model. Otherwise it keeps the CMOS setting.
- **Compatible**: always compatible mode.
- **High Speed**: always high-speed mode, on the models that have it.

Some software misbehaves in high-speed mode.

## MIDI Card

MIDI is a way to send music as notes to a synthesizer. **MIDI Card** fits the FMT-402 MIDI card, which lets a game play MIDI music. On **Auto**, it is fitted only for the software the game database marks as needing it. The Marty has no slot for it. See [MIDI Music](Audio-and-MIDI#midi-music).

## Prefetch Queue

A 386 or a 486 reads the next instructions of a program ahead of time, into its **prefetch queue**. When a program overwrites one of those instructions, the CPU still runs the old one.

**Prefetch Queue** emulates this, for software that relies on it. It is off by default, because it can slow down emulation. The Pentium models don't use this setting.

## Summary

The **Summary** submenu shows everything about the machine: the model and its ID, the CPU, the FPU, the speed mode, the RAM and video RAM, the sound hardware, the drives, the SCSI interface, the hard disks, the IC memory card and the firmware. When the machine is off, it shows the machine of the next power on.

When you report a problem, include what the Summary shows. See [Reporting Bugs](Reporting-Bugs).

## CPU Dynarec

The **dynarec**, or dynamic recompiler, translates the FM Towns code into code for your computer as it runs. This is usually much faster than running each instruction one at a time.

**CPU Dynarec** is on by default, and the change applies at once. Most games run faster with it, but a few may run slower. While you step, while a breakpoint is active, while instructions are traced and while the profiler runs, the [debugger](Debugger) runs the CPU without the dynarec.

If the dynarec can't run on your system, the tooltip of **CPU Dynarec** says so, and the CPU runs without it. Builds for systems without a dynarec don't show this item.

## Forget This Game's Changes

**Forget This Game's Changes** removes the settings you changed for the loaded game, and the disks you kept with it. See [Per-Game Settings](Per-Game-Settings).

## Warnings

When something about the machine doesn't fit the game, Geartowns shows a warning in **Emulator → Machine**. It can also show it in a notification when the machine starts or the media changes. These are the warnings:

| Warning | What to do |
|---|---|
| Needs an *model*, no firmware found for it | Add the firmware for that model. See [Firmware](Firmware). |
| This machine has no drive for 1.44 MB floppy disks | Choose a model with a three-mode drive, or set **Model** to **Auto**. |
| Needs *N* MB, this machine has *M* MB | Set **Model** and **Main RAM** to **Auto**, or set **Main RAM** to at least *N* MB. |
| Needs *N* MHz, this machine runs at *M* MHz | Set **Model** and **CPU Speed** to **Auto**, or set **CPU Speed** to at least *N* MHz. |
| Needs a 486 CPU, this machine has an *CPU* | Choose a 486 model, or set **Model** to **Auto**. |
| Needs an FPU, this machine has none | Set **Model** and **FPU** to **Auto**, or fit one. |
| Needs a MIDI card, this machine has none | Set **MIDI Card** to **Auto**, or fit one. |
| Installs to a hard disk, attach a hard disk image | Attach a hard disk and install the game. See [Hard Disks](Hard-Disks). |
| This machine has no socket for an FPU | The model can't take an FPU. |
| This machine has no slot for a MIDI card | The Marty can't take a MIDI card. |
| This machine has no high-speed mode | The model only has compatible mode. |

Games that come with a floppy disk show a notice too, when no floppy is inserted. See [Floppy Disks](Floppy-Disks#games-that-need-a-floppy-disk).

## Power and Reset

These actions are in the **Geartowns** menu:

- **Power On** and **Power Off** switch the machine on and off. Power On needs the firmware of the model.
- **Reset** restarts the machine and applies any pending machine settings.
- **Reset and Boot From** resets and boots from the device you pick. See the next section.
- **Pause** stops the emulation until you pick it again.

**Emulator → Power On at Startup**, on by default, turns the machine on when Geartowns starts. **Emulator → Start Paused** pauses it right after each power on and reset.

## Boot Device

At power on, the system ROM looks for something to boot. With a bootable CD in the drive, it boots the CD before floppy disks and hard disks. A bootable [IC memory card](IC-Memory-Card#booting-from-a-card) boots even before the CD.

A real FM Towns lets you choose another device by holding keys while it starts, and Geartowns can hold them for you:

- **Geartowns → Reset and Boot From** resets once and boots from the device you pick: CD-ROM, Floppy 1, Floppy 2, Hard Disk ID 0 to 4, or the IC Memory Card. Hard disks that aren't attached, and an empty card slot, are grayed out. Insert the media you want to boot first.
- **Drives → Default Boot Device** picks the device for every power on and reset. **Auto**, the default, follows the system ROM's normal order. If the chosen device is empty, the normal order is used and a notification tells you.

These are the keys Geartowns holds for each device:

| Device | Keys |
|---|---|
| CD-ROM | C and D |
| Floppy 1 | F and 0 |
| Floppy 2 | F and 1 |
| Hard Disk ID 0 to 4 | H and the ID |
| IC Memory Card | I, C and M |

The Model 1/2 and Marty system ROMs don't read these keys, so neither option works on those models.

## Command Line

Most machine settings can also be set for one run from the [command line](Command-Line): `--model`, `--cpu-mhz`, `--ram`, `--fpu`, `--speed-mode`, `--midi-card` and `--boot-device`. They win over the saved and per-game settings, and they aren't saved.

## RetroArch

After changing **Model (restart)**, **CPU Speed (restart)**, **Main RAM (restart)**, **FPU (restart)**, **Speed Mode (restart)**, **MIDI Card (restart)** or **CPU Prefetch Queue (restart)**, choose **Quick Menu → Close Content** and load the content again. For **Boot Device (restart)**, choose **Quick Menu → Restart**. See [Libretro Core](Libretro-Core#core-options).
