Geartowns has a full debugger for FM Towns software. It is meant for developers, ROM hackers, translators and anyone curious about how a game works. You can stop the CPU at any point, step through the code, inspect and change memory, and look inside the hardware of the machine.

## First Steps

1. Turn the debugger on with **Debug → Enable**.
2. Open **Debug → Show Disassembler** to see the code the CPU runs.
3. Press `F7` to stop the CPU, and `F11` to run one instruction at a time.
4. Press `F5` to let it run again.

The rest of this page describes each part of the debugger.

## Enabling the Debugger

Turn the debugger on with **Debug → Enable**. Every other item in the **Debug** menu needs it.

While the debugger is enabled:

- The game picture moves into a window named **Output**, and the debugger windows can be arranged around it.
- The menu bar is always visible.
- Shader presets and Monitor Controls are off, so you see the raw picture.
- Run-ahead and Fast Forward Loads are off.
- When rewind is enabled, it takes a snapshot on every frame and at every stop.
- The CPU normally runs with the [dynarec](Machine-Settings#cpu-dynarec), which translates the FM Towns code for your computer. While you step, while a breakpoint is active, while instructions are traced and while the profiler runs, the CPU runs one instruction at a time instead, so each one can be checked.

**Emulator → Start Paused** decides what happens at power on and reset. With it on, the debugger stops before the first instruction. With it off, the game runs.

## Arranging the Windows

The debugger windows can be docked together. Hold `Shift` while you drag a window onto another one.

On Windows and macOS, **Debug → Multi-Viewport** lets you drag windows outside the main window, for example to a second monitor. It needs a restart.

**Debug → Debug Output Screen** sets the size and aspect ratio of the Output window, and shows or hides it. **Debug → Font** chooses the font and its size.

## Debug Hotkeys

These keys work while the debugger is enabled. They can be changed in **Emulator → Debug Hotkeys**.

| Key | Action |
|---|---|
| `F5` | Continue |
| `F7` | Break |
| `F10` | Step Over |
| `F11` | Step Into |
| `Shift+F11` | Step Out |
| `F6` | Step Frame |
| `F8` | Run to Cursor |
| `F9` | Toggle Breakpoint |
| `Ctrl+Backspace` | Go Back |

Debug hotkeys don't work while the Output window has the keyboard. The window title then says *Keyboard Captured*.

## Addresses

The CPU of the FM Towns starts in real mode, and most software switches it to protected mode. In both modes, a program reaches memory through a **segment** and an **offset** inside it. In protected mode, the segment is chosen by a **selector**, which points to an entry of the descriptor tables.

The CPU turns a segment and an offset into a **linear address**. When paging is on, the page tables then turn the linear address into a **physical address**, the place in the real memory.

The debugger accepts addresses in these forms:

- **Linear**: a hex address, such as `0010F000`.
- **Segment and offset**: a segment register and an offset, such as `DS:1234`.
- **Selector and offset**: a selector and an offset, such as `000C:1234`.

Physical memory and the I/O ports, through which the CPU talks to the hardware, have their own address spaces in the windows that use them.

## Disassembler

The **Disassembler** shows the code the CPU runs, in Intel syntax. It is a *just-in-time* disassembler: it shows the instructions the CPU actually ran, plus a preview of the instructions ahead. This avoids decoding data as code. When the memory under a recorded instruction changes, the line is marked as stale.

The toolbar has **Start**, **Stop**, **Step Over**, **Step Into**, **Step Out**, **Step Frame**, **Run to Cursor** and **Reset**.

Its menus also let you:

- Go to an address, go to the current instruction, and go back.
- Run to a given address.
- Skip interrupts while stepping, with **Skip IRQs on Step Into**.
- Set breakpoints, including breakpoints on each IRQ line.
- Add bookmarks, to come back to an address later.
- Add, load and clear symbols. See [Debug Symbols](#debug-symbols).
- Save the disassembled code to a text file.

Right click a line to set a breakpoint, run to it, follow a jump, add a bookmark or add a symbol. Double click a jump to follow it.

When there is no symbol for a jump or a call, the disassembler names its target with an **automatic label**, such as `LOC_0010F000` for a jump target or `SUB_0010F000` for a call target.

## CPU Windows

The **Debug** menu has a submenu named after the emulated CPU, such as **Intel 80386DX**. Its **Show** items open these windows:

- **Status**: the general registers, the flags, `CS:EIP` and `SS:ESP`, the control registers, the CPU mode and privilege level, and the last exception. Click a value to edit it.
- **System Registers**: the segment registers with their hidden base, limit and access rights, the descriptor table registers, the debug and test registers, and the Pentium's model-specific registers. Most values can be edited.
- **Descriptor Tables**: the GDT, LDT and IDT, one tab each.
- **Paging**: the page directory and page tables, and a translator that turns any address into its physical address.
- **Call Stack**: the chain of calls, interrupts and exceptions that led to the current instruction. Click a line to see its code.
- **Breakpoints**: every breakpoint. See [Breakpoints](#breakpoints).
- **Symbols**: every symbol, with a filter. Click a symbol to see its code.

Another submenu, named after the FPU, such as **Intel 80387**, has a **Show Status** item. Its window shows the FPU stack, its control and status registers and its last instruction.

## Breakpoints

A breakpoint stops the CPU when something happens. The debugger has these kinds:

- **Memory breakpoints**: they stop on a read, a write or an execution, at a single address or in a range, such as `8000-8FFF`. They work on linear or physical addresses.
- **I/O breakpoints**: they stop on a read or a write of an I/O port, or a range of ports.
- **Interrupt breakpoints**: they stop before the handler of an interrupt vector runs. You can limit them to exceptions, hardware interrupts or software interrupts.
- **IRQ breakpoints**: an IRQ is an interrupt request, the signal a chip sends to get the attention of the CPU. These breakpoints stop when one of the IRQ lines 0 to 15 fires, whatever vector it uses.

Each breakpoint can be disabled or removed. The window also shows which breakpoint was hit last.

## Memory Workspace

The **Memory Workspace** is a hex editor for the memories of the machine. It has up to eight tabs, each with its own view.

Each tab has a list of sources on the left:

- **Address spaces**: logical, linear, physical, and the I/O ports.
- **Memory**: main RAM, video RAM, sprite RAM, PCM wave RAM and the CMOS.
- **ROMs**: the system, OS, dictionary and font ROMs.
- **Media**: the loaded media image, the floppy disk images and the IC memory card.
- **CPU windows**: the views of video RAM and other memories as the CPU sees them.

Reading the I/O ports here has no side effects, so it doesn't disturb the machine. Ports that can't be read this way show as unmapped.

The editor can follow an address or a register expression as it changes. Its menus also have:

- **Export Selection...** and **Import Binary at Selection...**, to save or load raw data.
- Undo, redo, copy, paste and fill.
- **Bookmarks**, to mark addresses.
- **Watches**, a list of values to follow, in hex, decimal, binary or text. A watch can also freeze a value.
- **Search Values...**, which narrows down where a game keeps a value, such as the number of lives, by comparing values between searches.
- **Find Bytes or Text...**, which finds byte patterns with wildcards, or ASCII or Shift-JIS text.
- Memory breakpoints for the selection.

The data inspector on the right shows the value under the cursor in several formats, and its linear and physical address.

## Trace Logger

The **Trace Logger** records the instructions the CPU runs, together with the hardware events around them. Each entry shows the address of the CPU when it was recorded. An event that happens between two instructions shows the address of the next one.

It can record into memory, up to five million entries, or stream to a text file on disk, with a size limit you choose.

**Filters** choose what to record. The sources are the CPU, the I/O ports, the interrupt controller, the timers, DMA, the video, the sprites, the YM3438, the RF5C68, the 16-bit PCM, MIDI, the sound mixer, the CD-ROM, the floppy controller, SCSI, the keyboard, the game ports and the system. Each source has its own list of events.

**Capture** limits the recording to code ranges, I/O ports or software interrupts.

Only the instruction trace makes the CPU run without the dynarec. The other sources record at full speed.

**File → Save Log As...** saves a trace from memory to a text file.

## Profiler

The **Profiler** counts how often each function and each interrupt handler runs, and how many CPU cycles it takes. It shows the cycles spent inside each function alone, and including the functions it calls. Click a row to see its code. It only collects data while its window is open, the machine runs and the profiler isn't paused.

## Rewind Window

The **Rewind** window moves through the snapshots that rewind took, frame by frame, while the machine is paused. See [Save States, Rewind and Run-Ahead](Save-States-Rewind-and-Run-Ahead#rewind).

## Hardware Windows

The other submenus of **Debug** show the state of each part of the machine. Each item is named **Show** followed by the window:

- **Video**: **CRTC**, the video timing controller, and **CRTC Registers**, which can be edited. **High-Res CRTC**, for the MA, MX and HC. **Output Control**, **Palettes**, **Framebuffers**, which shows the video RAM as pictures, and **Sprites**, which can save sprites as images.
- **Audio**: **YM3438 FM** and **YM3438 Registers**, **RF5C68 PCM**, **16-bit PCM**, **MIDI** and **Sound Control**. **Sound Control** can mute each sound source. The **YM3438 FM** and **RF5C68 PCM** windows can also mute each channel, or play it solo.
- **CD-ROM**: **Controller**, **TOC**, the track list of the disc, and **CD Audio**.
- **Floppy**: **FDC**, the floppy controller, **Drives**, and **Disk Viewer**, which shows each track and sector of a disk.
- **SCSI**: **Controller** and **Disks**.
- **System**: **Interrupts**, **Timers**, **DMA**, **RTC**, the real time clock, and **System Control**.
- **Input**: **Keyboard** and **Game Ports**.

## Debug Symbols

A **symbol** gives a name to an address, such as the start of a function. The disassembler, the call stack and the profiler show symbols instead of bare addresses.

### Symbol Files

A symbol file is a text file with one symbol on each line. Each line can use one of these forms:

```
0010F000 MyFunction
MyFunction = 0010F000
MyFunction EQU 0010F000
0010F000 T MyFunction
```

- Addresses are in hex. They can be linear, or `selector:offset`. A `selector:offset` symbol follows the descriptor tables as they change.
- The last form is the output of GNU `nm`. For example, `nm -n program.elf > program.sym`.
- Comments start with `;` or `#`.

Map files of GNU ld and NASM can be loaded too. Geartowns reads their symbol lines and skips the rest.

### Loading Symbols

Geartowns loads a symbol file automatically when you open a CD-ROM image, or open a floppy image as the main media, for example by dropping it on the window. For `Game.cue`, it looks for `Game.sym`. For a disk inserted from the drive menu, load its symbols by hand.

You can also load symbols with **Symbols → Load Symbols...** in the Disassembler, or give the file on the [command line](Command-Line) after the media file.

## Debug Settings

**Debug → Save Debug Settings...** saves your breakpoints, bookmarks, memory views, watches and symbols to a `.gtdebug` file. **Load Debug Settings...** loads them back. Symbols that came from a symbol file aren't saved, because the file loads them again.

With **Debug → Auto Save/Load Debug Settings** on, Geartowns saves the debug settings of each game when you change the media or close the app, and loads them when you open the game again.

## MCP Server

The debugger can also be driven by AI agents, through the MCP server. See [MCP Server and Agent Skills](MCP-Server-and-Agent-Skills).
