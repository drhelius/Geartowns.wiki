**[Start with Chapter 1](FM-Towns-Hardware-Guide-01)** · [Download the PDF](https://raw.githubusercontent.com/wiki/drhelius/Geartowns/hardware-guide/FM-Towns-Hardware-Guide.pdf) (187 pages)

A plane banks over a coast. The engine keeps running while the disc drive fetches the next stretch of land. Press a button and the plane turns. Where is the picture stored? Which circuit moves it? How long does it take the turn to reach the screen?

![A tower with two floppy drives and a vertical compact disc, a color monitor showing the plane and coast, a keyboard, a pad and a mouse](https://raw.githubusercontent.com/wiki/drhelius/Geartowns/hardware-guide/figures/desk.svg)

*An illustration of a Model 2 system. The small plane on the monitor will lead us through a complete display cycle in the final chapter.*

Begin with the original FM Towns, then follow the changes in the FM Towns II family and the Marty. Each part starts with an observable action and works inward to the circuits, signals and register values. The last two chapters follow an entire program from its first sector to a moving picture.

## Part I. The computer and its clocks

| Chapter | What you will learn |
|---|---|
| [1. Inside the FM Towns](FM-Towns-Hardware-Guide-01) | Follow a picture from the optical drive to the screen and see which circuits can keep working on their own. |
| [2. The processor and its addresses](FM-Towns-Hardware-Guide-02) | Trace a memory operand from the instruction to the bus, then follow a fault or a floating-point operation. |
| [3. Memory, ROM and the bus](FM-Towns-Hardware-Guide-03) | Find the same byte through different windows and measure the cost of reaching it. |
| [4. Interrupts and direct memory access](FM-Towns-Hardware-Guide-04) | Follow an interrupt through both controllers and a sector through the transfer hardware. |
| [5. Measuring time](FM-Towns-Hardware-Guide-05) | Program periodic signals, set a deadline and read the battery-backed clock across a carry. |
| [6. Identifying the board and controlling its speed](FM-Towns-Hardware-Guide-06) | Identify a board, interpret its feature bits and separate CPU speed from bus and cache behavior. |

## Part II. Making a picture

| Chapter | What you will learn |
|---|---|
| [7. The raster and the display clock](FM-Towns-Hardware-Guide-07) | Build a line and a field from clock counts and understand the television output of the Marty. |
| [8. From video memory to color](FM-Towns-Hardware-Guide-08) | Arrange pixels, scroll two layers, read character patterns and combine an external picture with computer graphics. |
| [9. Drawing sprites into video RAM](FM-Towns-Hardware-Guide-09) | Construct a small image, transform it and predict which drawing pass will put it on screen. |
| [10. The high-resolution display controller](FM-Towns-Hardware-Guide-10) | Place a high-resolution window, map the color bytes and position a separate pointer. |

## Part III. Making and recording sound

| Chapter | What you will learn |
|---|---|
| [11. FM synthesis](FM-Towns-Hardware-Guide-11) | Build a sound from operators, tune it and shape its level over time. |
| [12. Sample memory and PCM conversion](FM-Towns-Hardware-Guide-12) | Follow a sample address through a loop and compare the original eight channels with later stereo recording hardware. |
| [13. The mixer, buzzer and recording input](FM-Towns-Hardware-Guide-13) | Trace the listening and recording paths and locate the controls that affect each one. |

## Part IV. Discs, disks and cards

| Chapter | What you will learn |
|---|---|
| [14. The compact disc drive](FM-Towns-Hardware-Guide-14) | Follow the spiral through sector decoding, commands, transfers, playback and recovery from errors. |
| [15. Floppy disks and the MB8877 controller](FM-Towns-Hardware-Guide-15) | Relate the movement of a head to the magnetic record and the bytes delivered to RAM. |
| [16. The SCSI bus and hard disks](FM-Towns-Hardware-Guide-16) | Follow a transaction from device selection to the result of a command and the layout of a volume. |
| [17. Removable IC memory cards](FM-Towns-Hardware-Guide-17) | Read the socket contacts, select a bank and distinguish stored data from card information. |

## Part V. Communicating with the outside world

| Chapter | What you will learn |
|---|---|
| [18. The keyboard, hand controllers and mouse](FM-Towns-Hardware-Guide-18) | Decode key events, sample switches and collect motion from a sequence of strobes. |
| [19. Serial links, modems and printers](FM-Towns-Hardware-Guide-19) | Set the bit clock, control the shared serial path and follow a printer acknowledgment. |
| [20. The musical interface](FM-Towns-Hardware-Guide-20) | Connect an instrument, schedule messages and budget time on two independent outputs. |
| [21. Expansion buses and connectors](FM-Towns-Hardware-Guide-21) | Follow the byte lanes, memory strobes and bus grants that let an option board participate. |

## Part VI. The whole machine at work

| Chapter | What you will learn |
|---|---|
| [22. From power-on to the first program](FM-Towns-Hardware-Guide-22) | Load the same program from different media and follow its transition into 32-bit execution. |
| [23. One turn over the coast](FM-Towns-Hardware-Guide-23) | Bring the aircraft, coastline and engine together and calculate when a button press becomes visible. |

## Reference tables

| Appendix | What you will learn |
|---|---|
| [Appendix A. Connector reference](FM-Towns-Hardware-Guide-Appendix-A) | Find signal groups by contact number on the original tower and its options. |
| [Appendix B. Port and event index](FM-Towns-Hardware-Guide-Appendix-B) | Look up a port, its read and write functions, and the chapter that explains it. |
| [Appendix C. Clocks, units and calculations](FM-Towns-Hardware-Guide-Appendix-C) | Compare periods, convert counts and find a circuit by its symptoms. |

## Reading the diagrams and tables

One hexadecimal digit represents four bits, or one nibble. A byte occupies two digits. Hexadecimal numbers normally end in `h`. Groups of bytes such as `78 56 34 12` and segment-and-offset pairs such as `B000:0004` omit the suffix. Memory ranges include both endpoints unless an end is expressly marked as exclusive. Bit 0 is the least significant bit. A final `#` on a signal means that its low level is active. A register can use different fields for reads and writes.

The diagrams show functional paths and timing relationships. The shape of a pulse identifies the sequence of events. Use the labeled numbers for durations. A count calculated from a clock is a nominal period. A measured time also includes the conditions under which the circuit was working. Timings identified with a particular machine, especially the Marty 2, should be applied to that machine first.

When following a worked example on a different board, begin with [machine identification](FM-Towns-Hardware-Guide-06). Check the [physical memory map](FM-Towns-Hardware-Guide-03) before using any device address. Some options have their own registers, and an unassigned address on one generation can control hardware on another.
