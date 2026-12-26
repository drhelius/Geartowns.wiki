# 22. From power-on to the first program

The processor can execute its first instruction because the system board puts ROM at a known address. How does it find the first instruction on a removable disk? At power-on the computer has no directory open, no drive letters assigned by an operating system and no program in RAM to ask for a file.

The solution is to agree on a place to look and a small piece of code to put there. The system ROM knows how to read the beginning of a medium. The code at that beginning knows where to find the next part. This process of starting with a small operation and using it to bring in a larger one is called **bootstrapping**, usually shortened to **booting**.

We will follow one complete example. A compact disc and a floppy disk carry the same 80 KiB program. Their first records differ, their sector sizes differ and the CPU sends different requests to read them. Yet the first instruction of the 32-bit program can run at exactly the same address in either case.

## What the ROM has to establish

Consider a full power-on. Chapter 2 followed the processor from the reset address to its ordinary real-mode addressing rules. Chapter 6 distinguished a board reset from a processor restart. Here we pick up the sequence while the system firmware still controls the machine. Part of that firmware provides the **basic input/output system** (BIOS), a set of callable routines for operations such as reading a sector.

The firmware needs working RAM for a stack, storage for its own variables and a way to receive or wait for device responses. It establishes enough of the memory map, interrupt system, timers and display to carry out the startup search. It can already show a picture while it waits for the spindle of a drive to reach speed. The appearance of a startup screen by itself tells us very little about how far a drive has progressed.

The firmware also has to distinguish hardware from saved preferences. The retained memory described in Chapter 3 can contain a perfectly valid assignment for a drive which is no longer connected. A new board can have a working interface with no medium in it. Three questions arise in order.

1. Does this machine have the interface?
2. Can the selected unit return data now?
3. Do the data contain a record that the firmware can start?

For example, the original Model 1/2 can have an empty SCSI card slot. A status read returning `FFh` makes the bus appear permanently busy. A card with no disk attached can report the bus free after reset but receive no answer to selection. A fitted disk can answer selection and read block zero successfully yet contain no startup record. All three situations leave the system looking elsewhere for a program. They involve three different levels of the hardware.

The corresponding questions on a floppy drive concern the installed drive, the ready signal and the contents of the first sector. For a memory card, the two presence contacts come before the first read through the memory window. The ability to select a bank on the motherboard says nothing about whether there is a card in the socket.

## Choosing a device

There are two distinct kinds of ROM in the startup path. The **system ROM** contains the firmware that begins execution after reset. An **operating-system ROM** can also supply data through a disk-like interface. Firmware can try this ROM drive in much the same way as it tries a removable card. The presence of both ROM regions in a memory map does not mean that both contain a complete bootable system.

The following are representative search lists when no preferred device takes precedence. Numbers in the ROM or card column are firmware device numbers. Floppy numbers and SCSI IDs start at zero.

| Firmware family | ROM or card entries, in order | Following entries |
|---|---|---|
| Original Model 1/2 | `42h` | Internal CD, floppy 0–3, SCSI 0–4 if the adapter is present |
| UX | `49h`, `42h` | Internal CD, floppy 0–2, SCSI 0–4 |
| HR | `42h` | Internal CD, floppy 0–2, SCSI 0–4 |
| Marty | `49h`, `42h` | Internal CD, then floppy entries. The standard machine has one drive and no SCSI adapter |

A list can have more positions than the machine has drives. Conversely, the SCSI hardware has room for seven targets besides the host, although these normal searches reach only IDs 0 through 4. A unit that the operating system can use later need not be one the startup routine tries automatically.

The `42h` entry gives a fully inserted card a chance ahead of the internal CD. Without the card it can reach the ROM drive. The `49h` entry is associated with the ROM drive on the compact machines. Some of the 386SX paths share the card window, so the unit code passed to a program can reflect the route the firmware took to the bytes. A loader that specifically needs the removable card can use the explicit card device `4Ah`.

### A preferred device and a temporary choice

In the retained configuration layout used by later firmware, bit 0 at port `3180h` enables a preferred choice. Ports `3182h` and `3184h` hold its class and unit. These are three adjacent stored bytes because the port addresses advance by two. They are distinct from the ordinary drive assignments used once the operating system is running.

Some firmware also checks the keyboard immediately after initializing it. The key messages described in Chapter 18 can therefore affect the first disk access. Typical combinations are C and D for the internal CD, F and the digit 0 or 1 for a floppy, H and a digit from 0 to 4 for a SCSI disk, and I, C and M for the memory card. F and 1 are two separate keys in this convention.

The original Model 1/2 and Marty do not offer this same keyboard selection path. On UX the startup choice recorded at `3C28h` is honored only when bit 7 at `3C10h` permits it. The result is a request to try a device. The device must still respond and the medium must still contain suitable code.

## The first record

An **initial program loader** (IPL) is the small program received from the selected medium. A common Towns startup record begins with the four characters `IPL4`. At increasing byte addresses these are `49h`, `50h`, `4Ch` and `34h`. A single little-endian 32-bit load sees `344C5049h`. This fixed pattern is a **signature**. It identifies the expected kind of record. It provides no check of the program bytes that follow it.

The usual destination is real-mode address `B000:0000`, physical `000B0000h`. This lies in the ordinary RAM below the FM-R compatibility area. In the layout with the signature at offset zero, the firmware makes a **far call** to `B000:0004`. The processor fetches the fifth byte as an instruction. Some later paths also check for the signature at offset three. The example here uses the offset-zero form throughout.

A call leaves a return address on the stack. A loader which cannot handle the incoming device can restore its saved registers, balance the stack and use a far return, `RETF`, to give the firmware control again. The firmware decides whether to retry or continue the search. If the loader overwrites its stack, changes processor mode or writes new instructions over its return route, a simple far return may no longer be possible.

One convenient arrangement places a short jump at offset 4. It skips a small table of values needed during startup. The table can include locations for the next system files and a count of the sectors to read. The jump destination must lie in the bytes that are already in memory. An instruction at offset 4 that jumps straight into the still unread part of the program would have no useful target.

### What changes with the medium?

| Medium | First useful location | Unit used for subsequent reads in these examples |
|---|---|---:|
| Internal CD, Mode 1 | Logical block 0, absolute time `00:02:00` | 2,048 bytes |
| Towns 2HD floppy | Cylinder 0, side 0, record 1 | 1,024 bytes |
| SCSI hard disk | Logical block 0 of the selected unit | 512 bytes |
| IC memory card | Offset zero of common memory | 1,024 bytes through the firmware service |

Keep the loader small enough to fit the first unit for the chosen path. The firmware may bring in more. For example, the later card startup path can fetch four 1,024-byte units into `B000:0000` before looking for the entry. A CD and floppy loader that fits in 1,024 bytes can share the same instructions on both media. The CD record has more spare space.

On the CD the signature appears at the start of the **user data**. In the 2,352-byte Mode 1 sector of Chapter 14, this is byte 16, after the synchronization pattern and header. The ordinary 2,048-byte read removes that distinction. On the floppy the sector byte at offset zero already follows the data mark. The FDC has dealt with the identification and both CRCs. The processor sees the same four characters in RAM in either case.

## The handoff to the loader

On entry, `BL` gives the boot device class and `BH` the unit. Save them before the first read. The disk service will need the whole of `BX` for a count. The identifiers passed to the loader and the identifiers used to make a disk call have different layouts.

| Incoming `BL` | Origin | Device in `AL` for the next ordinary read |
|---|---|---|
| `01h` | SCSI | `B0h` plus the disk ID for a hard disk |
| `02h` | Floppy | `20h` plus the drive number |
| `04h` | ROM or card family | `4Ah` for the explicit removable-card service |
| `08h` | Internal CD | `C0h` |

An example makes the distinction clear. A floppy boot with `BX = 0102h` means drive 1 of class 2. A read from that drive takes `AL = 21h`. If the read requests seven sectors, `BX` must now contain `0007h`. Calculating the unit from `BH` after preparing the count would silently change the request to drive 0.

The loader can use a real-mode far call to `FFFB:0014` for the ROM disk service. Work out the physical address before changing any memory controls. The value is `FFFB0h + 0014h = FFFC4h`. This is inside the low system ROM window, just 60 bytes below the end of the first MiB. Mapping RAM in place of that ROM changes what the processor will fetch at the call target.

The disk functions reached through `INT 93h` in a running Towns OS environment use familiar register conventions. At this early stage the far-call entry gives a direct route into the ROM. A loader can use it before the operating system has installed its own interrupt services.

For the ordinary low-memory read, place `05h` in `AH`, the device number in `AL`, the number of sectors in `BX` and the destination in `DS:DI`. Other registers describe the position on the medium. Check the carry flag immediately after the call. A clear flag indicates success. A set flag calls for error handling. Arithmetic performed to advance an address can change the flag before the loader has tested it.

A useful loader keeps its own copy of the starting sector, requested count and destination. It can temporarily point `DS` at the destination and then restore the segment used for its own variables. A segment pop leaves the carry result intact. On success it advances by the saved count. On an error it can rebuild the complete request and retry into the same space. This handles a partially filled buffer without accidentally appending the same sectors twice. Limit retries and abandon the old request if the medium has changed.

## Loading an 80 KiB program from CD

We will use a dedicated boot disc. Its first sector contains the loader. Its next 40 sectors contain a contiguous program, called the **payload**. This layout assigns sectors directly. On a disc with an ISO 9660 file system, the volume descriptors normally begin at sector 16. Such a disc needs an arrangement that reserves those sectors and tells the loader where the payload actually lies.

The payload begins in RAM at `00080000h`. Its first byte is its entry point. The loader remains at `000B0000h`. The difference is `00030000h`, or 192 KiB. This is the space available for the program and any working storage placed immediately after it. The new stack will start just below the program and grow toward lower addresses.

![The system ROM brings the CD boot record to 000B0000h. The loader reads sectors 1 through 40 into three successive spans beginning at 00080000h and transfers control there.](https://raw.githubusercontent.com/wiki/drhelius/Geartowns/hardware-guide/figures/boot.svg)

*Figure 22.1. The first code loaded occupies the higher address. It can keep executing there as the much larger program fills memory below it. The stack grows away from both.*

The 80 KiB length is `00014000h` bytes. Each Mode 1 sector contributes `0800h` bytes, so the count following the boot record is `0028h`, decimal 40. In this example a private word at offset `0040h` in the boot record holds that count. This is an agreement between the way the disc is laid out and its own loader. The system ROM need only find and enter the loader.

### One read at a time

A real-mode segment value measures the base address in units of sixteen bytes called **paragraphs**. If the destination offset is always zero, a transfer of 2,048 bytes moves the next destination segment forward by `2,048 / 16 = 128`, or `0080h`. A count of sixteen sectors advances it by `0800h`. Each call then covers at most 32 KiB and fits well inside one 64 KiB segment.

For all three calls set `AX = 05C0h`, `CH = 00h` and `DI = 0000h`. Use the high eight bits of the logical sector number in `CL` and its low sixteen in `DX`. Here all sector numbers fit in `DX`, so `CX` is zero. In the table, sectors and remaining counts are decimal.

| Call | CD sectors | `DX` | `BX` | `DS:DI` | Physical destination, inclusive | Remaining |
|---:|---|---|---|---|---|---:|
| 1 | 1–16 | `0001h` | `0010h` | `8000:0000` | `00080000h–00087FFFh` | 24 |
| 2 | 17–32 | `0011h` | `0010h` | `8800:0000` | `00088000h–0008FFFFh` | 8 |
| 3 | 33–40 | `0021h` | `0008h` | `9000:0000` | `00090000h–00093FFFh` | 0 |

Follow the second call down to the physical sector. Its first LBA is decimal 17. The internal drive’s absolute sector count is `17 + 150 = 167`, or two seconds and seventeen frames. The frame byte sent to the drive in packed decimal is `17h`, although the binary value in `DX` was `0011h`. Its last sector is LBA 32. The inclusive end on the disc is `00:02:32`. There are sixteen sector positions from frame 17 through frame 32.

The first user byte of that group goes to `00088000h`. A byte at offset `0123h` in LBA 18 goes one sector farther and then another `0123h` bytes, reaching `00088923h`. The final user byte of LBA 32 arrives at `0008FFFFh`. The next group starts one byte later. The program spans a 64 KiB boundary even though no one call allows the destination offset to wrap.

The sector count at the ROM interface and the DMA count at the bus have different units. Sixteen sectors mean 32,768 user bytes. In the one-sector DMA sequence of Chapter 14 each 2,048-byte transfer takes a count of `07FFh`. The drive can already have issued its final read-complete packet while the last bytes are crossing the bus. The disk service must deliver complete bytes in RAM before returning success to the loader.

After the third read, the next unused address is `00094000h`. The interval up to the loader at `000B0000h` still holds `0001C000h` bytes, or 112 KiB. A program with another 120 KiB of variables would fail to fit there even though its recorded code fits easily.

## Reaching the same addresses from a floppy

The disk now has two heads, eight records per track and 1,024 bytes per record. Put the loader in the first record and the program in the following 80. The private count at offset `0040h` becomes `0050h`. The data in RAM must end at the same address as before.

Number the records consecutively from zero for the loader’s own arithmetic. Let `n` be this number, including the startup record at zero. A track contains eight records and a cylinder contains two tracks. The translation to a physical request is

`cylinder = floor(n / 16)`

`head = floor(n / 8) modulo 2`

`record = 1 + (n modulo 8)`

The last addition is important. The loader counts from zero, while the numbers written into the sector identifications start at one. Use function `03h` to restore the drive to cylinder zero. For reads from drive 0, use `AX = 0520h` with cylinder in `CX`, head in `DH` and record in `DL`. Keep `DI` at zero. A successful record now advances the destination segment by `0400h / 16 = 0040h`.

End each call at or before the last record of its track. This leaves the choice of the next head and the next cylinder explicit. The first call can read only seven records because the first one contains the loader. The final call needs only one.

| Consecutive numbers | Cylinder | Head | Physical records | Count | Destination segment |
|---|---:|---:|---|---:|---|
| 1–7 | 0 | 0 | 2–8 | 7 | `8000h` |
| 8–15 | 0 | 1 | 1–8 | 8 | `81C0h` |
| 16–23 | 1 | 0 | 1–8 | 8 | `83C0h` |
| 24–31 | 1 | 1 | 1–8 | 8 | `85C0h` |
| 32–39 | 2 | 0 | 1–8 | 8 | `87C0h` |
| 40–47 | 2 | 1 | 1–8 | 8 | `89C0h` |
| 48–55 | 3 | 0 | 1–8 | 8 | `8BC0h` |
| 56–63 | 3 | 1 | 1–8 | 8 | `8DC0h` |
| 64–71 | 4 | 0 | 1–8 | 8 | `8FC0h` |
| 72–79 | 4 | 1 | 1–8 | 8 | `91C0h` |
| 80 | 5 | 0 | 1 | 1 | `93C0h` |

There are nine full tracks between the first and last partial ones. The total is `7 + 9 × 8 + 1 = 80` records. The last starts at `00093C00h` and ends at `00093FFFh`. At this point nothing in the program’s memory layout identifies which drive supplied it.

As a check, find the byte that reached `00088923h` in the CD example. Its offset in the program is `8923h`, or 34 whole floppy records plus `0123h`. Including the loader, the desired consecutive number is 35. This gives cylinder 2, head 0, record 4. That record begins at `00087C00h + 3 × 0400h = 00088800h`. Adding `0123h` gives the very same byte address. The drive’s head movement, the FDC sector identification and the real-mode segment changes have all disappeared from the result.

## Hard disks and cards

On a partitioned hard disk, the first loader has another decision to make. It must choose the part of the disk containing the system. That decision belongs to the layout on the disk. A SCSI target has no way to know which partition is to start.

Consider a disk at SCSI ID 2. The incoming `BX` is `0201h`. Save it, then use `AX = 05B2h`, `CX = 0000h`, `DX = 0001h` and `BX = 0001h` to read the partition table at LBA 1. For this read set `DS:DI = B100:0000`. This keeps the table 4 KiB above the original record. Chapter 16 gives the entry format.

If the entry at offset `20h` begins with `FFh` and the four bytes at offset `22h` are `03 00 00 00`, the selected partition starts at LBA 3. The next loader may expect to run at `B000:0004`, exactly where the current program is executing. A read into that area would replace the instructions needed to finish the read.

A loader can solve this by **relocation**, moving its executing copy to another address. For example, point `DS:SI` to `B000:0000` and `ES:DI` to `B400:0000`. Clear the direction flag with `CLD` and copy 256 words forward with `CX = 0100h` and `REP MOVSW`. Make a far jump into the copy. The instructions and any references to local data must work at the new location. Now the loader can safely read LBA 3 into `B000:0000`, check for the expected signature, restore the original device information and transfer control to the partition loader. This explains how the processor can visit `B000:0004` twice and execute different instructions each time.

A card can use a simpler path. Its firmware disk service copies bytes from the memory window, as in Chapter 17. With a one-sector card record followed immediately by the same program, 80 units of 1,024 bytes again describe the 80 KiB payload. Three reads of 32, 32 and 16 units starting at card sectors 1, 33 and 65 fill the same three spans as the CD calls. Even when the initial read brought in several units, reading the program explicitly to its final destination avoids depending on those extra bytes. The entire example fits inside the first 1 MiB bank of a suitably sized card.

## Entering the 32-bit program

The firmware entered the loader in real mode. The larger program in this example will control the machine directly in protected mode. This is a choice made by the loader. A disk that starts an operating system can take a different path.

### Preserve the arrival state

A loader interested in the conditions at entry saves `BX`, the processor control register `CR0` and the flags before changing them. On a Marty 2 booted from the internal CD, values captured at entry included `BX = 0008h`, `CR0 = 7FFFFFF0h` and `EFLAGS = 00000002h`. Bit 0 and bit 31 of `CR0` were both clear. Protection and paging were off. The interrupt-enable flag was clear too. These are observations at a particular firmware handoff. Copying that whole control word to another processor would also copy reserved and processor-specific bits.

The distinction between an entry measurement and a later one is easy to miss. In this example the loader masks both interrupt controllers after the disk calls. If the program subsequently reads `FFh` from both mask registers, it is seeing the loader’s own writes. The same Marty 2 run showed request bytes `01h` on the master and `08h` on the slave, with neither controller reporting an interrupt in service. The timer and the display had requests pending behind the masks, just as Chapter 4 predicts.

### Change the meaning of the segment registers

The following sequence applies the descriptor rules of Chapter 2 to the program now in RAM. Finish the real-mode disk calls first. Provide valid exception handling for the new mode before relying on it. Clearing the interrupt-enable flag prevents ordinary maskable interrupts from entering during the change. It cannot suppress processor exceptions or an NMI.

1. Keep ordinary interrupts disabled. Write `FFh` to the two interrupt mask ports `0002h` and `0012h`. Set the direction flag clear so that subsequent string operations advance toward increasing addresses.
2. Place a global descriptor table (GDT) in memory that will remain accessible. Three eight-byte entries suffice for the segment choices here. Entry 0 is null, entry 1 describes readable 32-bit code and entry 2 describes writable data and a 32-bit stack. Both usable entries have base zero and a limit covering the 32-bit linear address space.
3. Load the table register with `LGDT`. Its limit is the last byte number, `3 × 8 − 1 = 0017h`. If the table lies at offset `0180h` inside the loader, its linear base must be `000B0180h`. Supplying `0180h` alone would send descriptor fetches into low memory.
4. Read the current `CR0`, set its protection-enable bit and write it back. Make a far jump through code selector `0008h` to the next instructions inside the loader. With a zero code base, a continuation at real-mode `B000:0120` now needs the full offset `000B0120h`. The instruction stream still has a 16-bit default while the jump itself is being decoded. Encode this direct far jump with the operand-size override `66h` and a 32-bit offset. A 16-bit offset would leave only `0120h`. The new code descriptor takes effect at the destination.
5. Load `DS`, `ES`, `FS`, `GS` and `SS` with data selector `0010h`. Establish `ESP = 0007FFF0h` immediately after loading the stack segment. A four-byte push will next write at `0007FFECh`.
6. Transfer control to offset `00080000h` in the flat code segment. With paging off, the next instruction comes from physical `00080000h`. It is the first program byte read from CD sector 1 or floppy record 2.

The selector `0008h` is the index of the code descriptor multiplied by eight. Multiplying it by sixteen as if it were a real-mode segment would put the code in the wrong place. The transition has changed the rule by which a segment value becomes an address.

A convenient private agreement between the two pieces of code is to pass the saved device word, extended with zeros, in `EBX`, the original `CR0` in `ESI` and the original flags in `EDI`. Those are values chosen for the second handoff. They can survive the first instructions of the program even if it immediately clears an area of RAM for variables. The program must also establish its own interrupt table and handlers before opening the interrupt paths it intends to use.

### When the operating system takes over

An operating-system loader instead brings in the system components needed to manage files, memory and devices. A startup record may contain the location of `IO.SYS`. Copying a file of that name into a directory alone does not ensure the sectors named by the loader contain it. Similarly, a volume can have a perfectly readable directory but no executable first record.

Towns OS can provide a 32-bit application environment through a **DOS extender**, a component that lets protected-mode code use services that still operate in real mode. The system can load further BIOS routines from the disk. In the Towns OS 2.1 convention, a protected-mode application can call a native service through a table reached with selector `0110h`. The entries at offsets `20h`, `40h`, `60h` and `80h` lead to graphics, mouse, sprite and sound services. The loader in our example created only three descriptors. Its own GDT provides no such table. A selector acquires its meaning from the environment that installed it.

An older disk operation can still use the real-mode `DS:DI` convention through the extender. A protected-mode program may need a shared buffer below the first MiB, with one pointer for each mode. The service fills the buffer through the real-mode pointer. The application reads the same bytes through its protected-mode pointer. This is another instance of a single physical location having more than one useful address.

## The first visible result

Suppose the program is to put one white dot at the center of the screen. It now has instructions and a stack, but it does not yet know the address of that dot. First establish which memory map the board uses. Choose the 640 × 480 combined, eight-bit arrangement of Chapter 7 with the 1,024-byte stored row from Chapter 8. Start at the beginning of the picture with unit enlargement. Set palette entry 0 to black and entry 1 to white. Clear the picture to index zero with the packed write mask open.

The dot at column 320 and row 240 has byte offset `240 × 1,024 + 320 = 0003C140h`. On the wide map the combined window puts it at `8013C140h`. On the 24-bit map it is at `00B3C140h`. Write index 1 and enable the picture. The CPU has finished its part. The display circuit will produce the light when its counters reach the corresponding point on the raster. On a Marty television display, lighting a second dot directly below the first makes the mark visible in both interlaced fields.

One last distinction ties the sequence together. `B000:0004` in real mode identified the first instruction of the loader at `000B0004h`. The final program ran at `00080000h`. The dot on the compact machine belongs at `00B3C140h`, in a different memory reached by a different decoder. The processor brought in the program by sector, entered it through a code descriptor and left one byte for another circuit to read at the right instant. That byte becomes a visible point only when memory, timing and the output circuit all agree.

---

[← Expansion buses and connectors](FM-Towns-Hardware-Guide-21) · [Guide contents](FM-Towns-Hardware-Guide) · [One turn over the coast →](FM-Towns-Hardware-Guide-23)
