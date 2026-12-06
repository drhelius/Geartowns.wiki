Fujitsu sold the FM Towns from 1989 to 1995, in many models. Later machines kept running the software of the earlier ones, while adding faster CPUs, more memory and new hardware. Geartowns emulates 18 models, from the first FM Towns to the last Fresh, including the FM Towns Marty console.

You choose the model in **Emulator → Machine → Model**. In most cases you can leave it on **Auto** and let Geartowns pick. See [Machine Settings](Machine-Settings) for how Auto works.

## The Models

The table lists the models in the order they were released:

- **Also covers** lists the real model numbers that the emulated model stands for.
- **CPU** is the processor, and **Clock** is its original speed.
- **RAM** is the model's original amount of memory, and the most it can have. Games and your settings can change the amount in use.
- **FPU** is the floating point unit, a math coprocessor. Some models have a socket for an optional one, and others have it built into the CPU.

| Model | Released | Also covers | CPU | Clock | RAM | FPU |
|---|---|---|---|---|---|---|
| FM Towns (Model 1/2) | February 1989 | Model 1, Model 2 | 80386DX | 16 MHz | 2 MB, up to 6 MB | Optional 80387 |
| FM Towns 1F/2F | November 1989 | 1F, 2F, 1H, 2H | 80386DX | 16 MHz | 2 MB, up to 8 MB | Optional 80387 |
| FM Towns 10F/20F | October 1990 | 10F, 20F, 40H, 80H | 80386DX | 16 MHz | 2 MB, up to 26 MB | Optional 80387 |
| FM Towns II CX | November 1991 | CX10, CX20, CX40, CX100 | 80386DX | 16 MHz | 2 MB, up to 26 MB | Optional 80387 |
| FM Towns II UX | November 1991 | UX10, UX20, UX40 | 80386SX | 16 MHz | 2 MB, up to 10 MB | None |
| FM Towns II UG | November 1992 | UG10, UG20, UG40, UG80 | 80386SX | 20 MHz | 2 MB, up to 10 MB | None |
| FM Towns II HG | November 1992 | HG20, HG40, HG100 | 80386DX | 20 MHz | 2 MB, up to 26 MB | Optional 80387 |
| FM Towns II HR | November 1992 | HR20, HR100, HR200 | 80486SX | 20 MHz | 4 MB, up to 28 MB | Optional 487SX |
| FM Towns Marty | February 1993 | Marty, Marty 2, TC Marty | 80386SX | 16 MHz | 2 MB, up to 4 MB | None |
| FM Towns II UR | February 1993 | UR20, UR40, UR80 | 80486SX | 20 MHz | 2 MB, up to 10 MB | None |
| FM Towns II ME | November 1993 | ME20, ME170 | 80486SX | 25 MHz | 2 MB, up to 66 MB | Optional 487SX |
| FM Towns II MA | November 1993 | MA170, MA340, MA170W, MA340W | 80486SX | 33 MHz | 4 MB, up to 100 MB | Optional 487SX |
| FM Towns II MX | November 1993 | MX20, MX170, MX340, MX170W | 80486DX2 | 66 MHz | 4 MB, up to 100 MB | Built in |
| FM Towns II MF / Fresh | February 1994 | MF20, MF170W, Fresh | 80486SX | 33 MHz | 4 MB, up to 68 MB | Optional 487SX |
| FM Towns II EA / Fresh T | October 1994 | EA2, Fresh T | 80486SX | 33 MHz | 4 MB, up to 68 MB | Optional 487SX |
| FM Towns II Fresh E / ES / ET | October 1994 | Fresh E, Fresh ES, Fresh ET | 80486DX2 | 66 MHz | 8 MB, up to 72 MB | Built in |
| FM Towns II HC | February 1995 | HC53, HC53M | Pentium | 90 MHz | 8 MB, up to 104 MB | Built in |
| FM Towns II Fresh FS / FT | Summer 1995 | Fresh FS, Fresh FT, SX53 | Am486DX4 | 100 MHz | 8 MB, up to 72 MB | Built in |

Each model needs its firmware. Many models run on the firmware of a close sibling. See [Firmware](Firmware) for the set each model uses.

## What Changes Between Models

Most software runs on every model. The differences below matter for the games and programs that use newer hardware.

### CPU and FPU

The first models use an Intel 80386DX. The UX, UG and the Marty use the 80386SX, which has a 16-bit data bus, so it reads memory more slowly than the 80386DX at the same clock. From the HR on, most models use a 486, and the HC uses a Pentium.

Few games use the FPU. Models with a socket can have one fitted: an 80387 on the 386 models and a 487SX on the 486SX models. The 486DX2, the Am486DX4 and the Pentium have the FPU built in.

You can run any model at a different clock with **CPU Speed**. See [Machine Settings](Machine-Settings#cpu-speed).

### Compatible and High-Speed Modes

The FM Towns II models, except the UX, can run in two modes:

- **Compatible mode**: the machine adds memory waits, so it runs closer to the speed of the earlier models.
- **High-speed mode**: the waits are shorter. On the 486 models, the CPU cache can be used too, and models with a double-speed CD-ROM drive can read at double speed.

The system ROM sets the mode at each reset. It reads it from the CMOS, a small battery-backed memory that keeps the settings of the machine, where TownsMENU saves it. The Model 1/2, 1F/2F, 10F/20F, UX and Marty only have compatible mode. See [Machine Settings](Machine-Settings#speed-mode).

### Sound

Every model has the YM3438 FM sound chip, the RF5C68 PCM sound chip and CD audio.

The ME and every later model also have **16-bit PCM**, a sound channel with higher quality samples.

### CD-ROM Drive

The ME and every later model have a double-speed CD-ROM drive, which reads at double speed only in high-speed mode. The earlier models have a single-speed drive.

Geartowns can also read the CD faster than the real drive. See [CD-ROM](CD-ROM#read-speed).

### Video

Every model has the same FM Towns video hardware, with its sprites, layers and palettes.

The MA, the MX and the HC add a **high-resolution video controller**, with 1 MB of video memory. Windows 3.1 and Windows 95 use it for 1024x768 pixels with 256 colors, and for 640x480 pixels with 16 million colors. See [Installing Windows](Installing-Windows).

### Floppy Drives

Most models have two floppy disk drives. The HC and the Marty have one.

These models have a three-mode drive, which also reads 1.44 MB floppy disks: HG, HR, ME, MA, MX, MF / Fresh, EA / Fresh T, Fresh E / ES / ET, HC and Fresh FS / FT. The other models can't read 1.44 MB disks.

When you insert a 1.44 MB disk and **Model** is on **Auto**, and the model Auto chose can't read it, Geartowns picks the HG, the first model with a three-mode drive, if its firmware is found. See [Floppy Disks](Floppy-Disks).

### Hard Disks

Every model from the 1F/2F on has a built-in SCSI interface for hard disks. The Model 1/2 had none, so Geartowns fits a SCSI card while a hard disk is attached. The Marty can't use hard disks. See [Hard Disks](Hard-Disks).

### MIDI Card

Every model except the Marty has a slot for the FMT-402 MIDI card. See [Audio and MIDI](Audio-and-MIDI#midi-music).

## The FM Towns Marty

The Marty is a game console built on the FM Towns. It has an 80386SX at 16 MHz, 2 MB of RAM, one floppy drive and a CD-ROM drive. It has no SCSI and no slot for a MIDI card.

The Marty comes with its own gamepad, which adds a **Zoom** button. On a Marty, the ports on **Auto** get a Marty Gamepad instead of an Original Gamepad. See [Controllers and Mouse](Controllers-and-Mouse).

Some discs were made for the Marty. The [Game Database](Game-Database) knows them, and **Auto** picks the Marty for them when its firmware is found.

The Marty needs its extension ROM to boot. Without it, it stops at its logo. See [Firmware](Firmware#files).
