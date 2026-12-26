# 1. Inside the FM Towns

A small plane banks over a photograph of the coast. Its engine drones as the coastline slips below it. Press a button and the plane turns. How much of that scene must the processor build again before the next picture?

It could calculate every picture element (pixel), time every pressure change in the loudspeaker and watch the button in the gaps. The FM Towns divides the work differently. A display circuit keeps reading a picture from memory. A sound circuit keeps reading a short recording from another memory. The processor can spend most of its time deciding how the plane should turn. Much of the design becomes clear once we follow the information that crosses between those circuits.

## A tour of the original machine

The tall case puts two kinds of removable storage within reach. Near the top, a floppy drive takes a small magnetic disk. Below it a larger door holds a compact disc vertically. The floppy can save new information. The optical drive reads a much larger body of recorded information and can also play stereo audio. A machine with no hard disk can therefore start a program, read pictures and play recorded sound from one disc, then save a few changed bytes to a floppy.

![Front and side of a twin-drive tower, with a guide to the doors, controls and sockets](https://raw.githubusercontent.com/wiki/drhelius/Geartowns/hardware-guide/figures/tower.svg)

*Figure 1.1. The original Model 2 layout, simplified. The two small controller sockets and the keyboard connection serve different kinds of device.*

At the desk, a keyboard sends events as keys change. The two controller sockets take hand controls or a mouse. The computer can ask for their present state. At the back, separate red, green and blue signals carry the picture to a monitor. A pair of line outputs carries stereo sound. The small internal speaker combines the channels, so a signal can move between left and right without obviously moving at the speaker.

The Model 1 and Model 2 share a 16 MHz 80386 processor. The Model 1 starts with 1 MiB of main random-access memory (RAM) and one internal floppy drive. The Model 2 starts with 2 MiB and two drives. Both can take memory expansion up to 6 MiB. In this book a KiB is 1,024 bytes and a MiB is 1,048,576 bytes. A frequency in MHz counts millions of cycles per second.

## Follow one byte

The central processing unit (CPU) runs instructions from main RAM or from permanent read-only memory (ROM). A **bus cycle** is a transaction on the wires that connect it to the rest of the machine. The CPU supplies an address and indicates the direction and kind of transfer. Logic called the **address decoder** selects the circuit that should respond. For a read, that circuit drives the requested data. For a write, it accepts data. A slow circuit can delay completion.

There are two distinct kinds of address.

- A **memory address** can select a byte of program code, a byte of a picture or even a hardware control. Ordinary load and store instructions use this space.
- An **input/output (I/O) port** selects a device register in a separate space. The x86 instructions `IN` and `OUT` perform port reads and writes. The port number is at most 16 bits wide.

We write hexadecimal numbers with a final `h`. Thus port `0030h` and memory location `00000030h` have the same number. Only the port read asks the board for identification. A memory read visits RAM. The distinction is carried on control lines during the cycle.

![Processor and board bus connected to working memory, transfer logic, storage, display, sound and external interfaces](https://raw.githubusercontent.com/wiki/drhelius/Geartowns/hardware-guide/figures/architecture.svg)

*Figure 1.2. Functional organization. The heavy line carries addressed transactions. The lower paths can keep working between processor accesses. The boxes describe functions, several of which can share a chip.*

One byte from a disc may travel through four kinds of storage. Light reflected from the disc first becomes a stream of bits. The drive groups them into numbered blocks called **sectors**. A controller holds incoming data in a temporary buffer. A transfer circuit can copy the useful bytes into main RAM. The CPU can then unpack the picture and write its pixels into video RAM (VRAM). At this point the drive can stop. The display circuit will keep reading VRAM in screen order. This repeated readout is called **scanout**.

The address range through which the CPU reaches a resource is its **window**. A window may show only part of a memory. A control register can choose which part appears, much like selecting a page. Two windows can also show the same storage in different orders. Adding all the window sizes would give a misleading total.

## A budget for the picture and sound

In the original design, main RAM is only part of the working storage.

| Store | Capacity | What must remain available there |
|---|---:|---|
| Video RAM | 512 KiB | Pixels for the display and drawing operations |
| Pattern RAM | 128 KiB | Small images, their positions and color tables, also accessible through the older text interface |
| Wave RAM | 64 KiB | Short recordings that can play repeatedly at different speeds |
| Battery-backed RAM | 8 KiB | Settings, learned text and user-defined character shapes |

A **palette** is a table that converts a small pixel number to a color. Storing one byte per pixel takes `640 × 480 = 307,200` bytes. Each pixel chooses one of 256 palette entries. Two such pictures would need 614,400 bytes, more than the 524,288 bytes available. Reducing the index to four bits fits two pictures in 307,200 bytes. Each picture then selects among 16 entries. The display can combine two pictures by letting selected pixels of the upper one reveal the lower one.

At 320 × 240, each pixel can instead hold a color directly in a 16-bit word. Two pictures take `2 × 320 × 240 × 2 = 307,200` bytes again. Fifteen color bits give 32,768 combinations. The remaining bit has a display function. These calculations are for visible pixels. The distance in memory from one row to the next, called the **pitch**, may include unused space. A real screen must also fit with that pitch.

A small movable picture is a **sprite**. The Towns has a drawing engine that reads a list of sprites and writes their pixels into video memory. It takes time to do so. Moving the plane means changing a position for the next drawing pass, keeping the old result visible while the new one is made, and showing the finished picture at the right moment. There is a real difference between changing a position in the list and changing a pixel currently on the monitor.

![A coastal background, an enlarged 16 by 16 aircraft pattern and the final picture](https://raw.githubusercontent.com/wiki/drhelius/Geartowns/hardware-guide/figures/flight.svg)

*Figure 1.3. The drawing circuit can reuse the same small pattern at many positions. Both views enlarge the aircraft. The checkerboard in the middle stands for transparency.*

Sound has a similar split. One section synthesizes six voices by varying the phase of periodic signals, the method called frequency modulation (FM) synthesis. Another plays eight voices from numerical samples of a waveform. This representation is pulse-code modulation (PCM). A third path brings in the audio from a compact disc. The mixer combines the sources. A repeating sample occupies its storage once, regardless of how long it plays.

## Time belongs to several circuits

A **clock domain** is the part of the machine that advances on one timing reference. The CPU, display, sound generators and drive do not take turns at a common instruction boundary. Even when two frequencies come from a common crystal, their devices may count very different events.

![One microsecond on a 16 MHz processor and a longer view comparing timer and processor clocks](https://raw.githubusercontent.com/wiki/drhelius/Geartowns/hardware-guide/figures/clocks.svg)

*Figure 1.4. Nominal rates. The top strip covers one microsecond. The lower strips cover the same longer interval as each other. The drawing compares periods and makes no assumption about phase at power-on.*

At 16 MHz, one processor clock lasts 62.5 ns. A timer running at 307,200 Hz advances every 3.255208… µs. A timer tick therefore spans about 52.08 CPU clocks. Rounding this to 52 clocks and repeating the approximation loses one clock every twelve ticks. Over one second the discrepancy reaches 1.6 ms. Keeping the ratio as 625 CPU clocks per 12 ticks avoids that drift.

The peripheral timing rates of 1.2288 MHz and 307.2 kHz are respectively one quarter and one sixteenth of 4.9152 MHz. The Marty 2 console has a 4.9152 MHz crystal alongside 32 MHz and 28.63636 MHz references. Its CPU runs at 16 MHz. A crystal marking identifies a reference frequency. Dividers and selections between sources determine which frequency reaches a particular counter.

The CPU has three ways to coordinate work with slower devices.

1. It can repeatedly read a status bit. This is **polling**. A short wait can cost less than arranging a more elaborate response.
2. A device can raise an **interrupt request** (IRQ). The CPU suspends its current work at an allowed point, runs a handler and resumes.
3. A device can ask a **direct memory access** controller (DMA controller) to move data. The processor supplies a memory address, a length and a direction in advance. An interrupt can still report completion.

These mechanisms answer different questions. Is something ready? Who will move the data? How will the program learn that the operation ended? A disc read can use all three.

## What changes across the family

The original 80386 has a 32-bit external data path and a 32-bit physical address space. It is often called the **386DX**. The **386SX** executes the same 32-bit programming model through a 16-bit data bus and a 24-bit physical address space. The all-in-one UX and UG and the television-oriented Marty use this narrower path. They need a different arrangement of memory windows. The Marty also converts the picture for television output.

The **486** generation adds an on-chip cache, a small store that can satisfy repeated memory reads without new external cycles. Several later machines add a second, higher-resolution display system and a new recording and playback path. The fastest native Towns designs include Pentium processors. Processor choice, memory layout and installed peripherals are separate properties. A program that needs one feature should establish that the board has it.

We will begin with what the CPU places on the bus. Once an address has a precise meaning, it becomes possible to follow the same byte from a program all the way to a screen, a speaker or a cable.

---

[Guide contents](FM-Towns-Hardware-Guide) · [The processor and its addresses →](FM-Towns-Hardware-Guide-02)
