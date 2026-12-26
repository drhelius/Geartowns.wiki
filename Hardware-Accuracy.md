Geartowns aims to behave like the real FM Towns, down to the timing of its chips. This page explains how that accuracy is checked.

## The CPU

The FM Towns family used the Intel 80386 and the 486, including AMD's Am486. The HC used a Pentium. Geartowns emulates each of them with its own behavior. Tests on real hardware help reproduce what the manuals leave undefined.

The CPU core passes two published test suites:

- [test386](https://github.com/barotto/test386.asm), a test program for the 80386 that exercises a wide range of instructions and how the CPU handles faults.
- [SingleStepTests/80386](https://github.com/singlesteptests/80386), a large set of single-instruction tests recorded on a real 80386, in real mode. Four of them need the [prefetch queue](Machine-Settings#prefetch-queue), which is off by default.

## Tests on Real Hardware

Many details of the FM Towns aren't written down anywhere, or the manuals leave them unclear. To find out how the machine really behaves, Geartowns is developed with the results of the [FM Towns Hardware Tests](https://github.com/drhelius/fmtowns-tests).

These are test programs that run on a real FM Towns. They measure things like the timing of the CPU and its memory, the video and sprite hardware, the sound chips, the CD-ROM drive and the floppy controller. Their results guide how Geartowns emulates those details.

<img width="400" alt="FM Towns hardware test results" src="https://github.com/user-attachments/assets/0e295f32-7df9-4f71-ae65-a69321159bae" />
<img width="400" alt="FM Towns hardware test results" src="https://github.com/user-attachments/assets/0f7ad0ac-13eb-4c86-b476-efd4e040757b" />
<img width="400" alt="FM Towns hardware test results" src="https://github.com/user-attachments/assets/727a61f3-7596-4867-8685-e443cbcdc17b" />
<img width="400" alt="FM Towns hardware test results" src="https://github.com/user-attachments/assets/092a80ad-49ca-4874-94a6-114578828182" />

## No Per-Game Fixes

Geartowns doesn't patch or special-case individual games. When a game misbehaves, the fix goes into the emulation of the hardware, so every game benefits.

The [Game Database](Game-Database) only chooses the setup a game needs, such as its model, memory, controllers and MIDI card, as a real owner would. It also tells you about the disks a game needs.
