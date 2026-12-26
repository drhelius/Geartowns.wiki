# 3. Memory, ROM and the bus

A memory map is a set of answers to a question. If the CPU places this address on the bus **now**, which circuit responds? A control bit can remove a ROM from an address, leaving RAM visible in its place. The ROM has not moved, and no bytes have been copied.

## The first megabyte

The Towns keeps the startup code, a display interface and selected language resources within easy reach of 16-bit programs. The older display interface is called the **FM-R view**. It lets a program reach one bit of many pixels at once, as well as character codes and their display controls. A group of bits in the same position in successive pixels is a **plane**. The native Towns view can instead place complete pixels side by side.

![Low memory with separate controls for the FM-R and boot overlays and the banked dictionary](https://raw.githubusercontent.com/wiki/drhelius/Geartowns/hardware-guide/figures/windows.svg)

*Figure 3.1. Physical addresses increase downward. The drawing enlarges the small windows. The two switches are independent.*

| Physical byte range | What responds |
|---|---|
| `00000000h–000BFFFFh` | First 768 KiB of ordinary RAM, including the usual real-mode vector table |
| `000C0000h–000EFFFFh` | 192 KiB selected by port `0404h` bit 7. Zero selects the FM-R area, one main RAM. |
| `000F0000h–000F7FFFh` | 32 KiB of main RAM |
| `000F8000h–000FFFFFh` | Last 32 KiB of system ROM when port `0480h` bit 1 is zero, RAM when one |
| `00100000h` upward | Further installed main memory, up to the board's capacity and the installed module limit |

At system reset the two large switches select the FM-R area and boot ROM. The low ROM starts at offset `38000h` in the 256 KiB system ROM. Thus byte `000FA123h` is ROM offset `3A123h`. The same byte is at `FFFFA123h` on the 32-bit map. A program running in the low copy must move its instruction stream out before uncovering RAM there. Its next branch might otherwise fetch uninitialized instructions.

### Inside the FM-R area

| Address | Use with port `0404h` bit 7 clear |
|---|---|
| `C0000h–C7FFFh` | 32 KiB graphics plane window |
| `C8000h–C8FFFh` | Character codes and attributes |
| `CA000h–CAFFFh` | Character graphics area, with an alternate font view |
| `CA000h–CA7FFh` and `CB000h–CBFFFh` | In the font view, 8 × 8 and 8 × 16 character patterns |
| `CFF80h–CFFDFh` | Memory-mapped display and sound controls at assigned offsets |
| `D0000h–D7FFFh` | Selected 32 KiB dictionary bank when port `0480h` bit 0 is one |
| `D8000h–D9FFFh` | 8 KiB battery-backed memory under the same condition |

Leave holes in this view alone. In particular, turning off the dictionary does not establish that the whole `D0000h–EFFFFh` region is available for a stack. Use the main-memory selection when that is the intended target. A DMA operation using a low address also needs a stable mapping for its entire transfer.

The dictionary holds character conversion data. Port `0484h` bits 3–0 choose one of sixteen banks. To read byte `2B416h`, divide by `8000h`. The quotient is 5, the remainder `3416h`. With the dictionary visible, select bank 5 and read `D3416h`. Keep a copy of the previous bank. An interrupt handler also using the dictionary could otherwise resume in the wrong bank. For the switch at `0480h` preserve the other defined field and write zeros in the unused positions.

## The wide map

A 32-bit physical address can name 4 GiB. Most of that space has no memory chip behind it. Large gaps make the decoder simpler and leave room for options. The table gives usable standard windows and selected allocations. It does not imply that every address between entries responds.

| Physical range | Size of view | Resource |
|---|---:|---|
| `40000000h–7FFFFFFFh` | 1 GiB allocation | Expansion device memory, as decoded by installed hardware |
| `80000000h–8007FFFFh` | 512 KiB | Two 256 KiB video pages |
| `80100000h–8017FFFFh` | 512 KiB | The same VRAM in single-page order |
| `81000000h–8101FFFFh` | 128 KiB | Sprite patterns, attributes and related data |
| `82000000h`, `82800000h` | 512 KiB each | High-resolution halves on equipped 1 MiB systems |
| `83000000h` | 1 MiB | Combined high-resolution view on those systems |
| `C0000000h–C0FFFFFFh` | 16 MiB | Original card aperture |
| `C1000000h–C1FFFFFFh` | 16 MiB | Banked card aperture on compatible later boards |
| `C2000000h–C207FFFFh` | 512 KiB | Operating-system ROM |
| `C2080000h–C20FFFFFh` | 512 KiB | Dictionary ROM, all banks together |
| `C2100000h–C213FFFFh` | 256 KiB | Character generator ROM, including kanji |
| `C2140000h–C2141FFFh` | 8 KiB | Battery-backed memory |
| `C2180000h–C21FFFFFh` | 512 KiB | Optional 20-dot character patterns where fitted |
| `C2200000h–C2200FFFh` | 4 KiB | One of sixteen waveform banks |
| `FFFC0000h–FFFFFFFFh` | 256 KiB | System ROM, including the reset entry |

The two system-related ROMs have different jobs. The **system ROM** contains **firmware**, programs built into the machine that start the computer and offer low-level device services. A collection of basic input/output services is called a **BIOS** (basic input/output system). A BIOS can provide an entry point in ROM, or system software can install a callable interface in RAM. The **operating-system ROM** holds software and resources available without reading an external disk. Add these two stores to the original dictionary and character ROMs and the total is 1,536 KiB. They do not consume that amount of writable system RAM.

An aperture can have an address transformation, a bank register or a width restriction. To read the dictionary example above through the wide map, simply add `2B416h` to `C2080000h`, giving `C20AB416h`. For wave RAM a high address still reaches only the selected 4 KiB. Use byte accesses. On the Marty, the two halves of an aligned 16-bit wave access do not behave like two separate byte accesses.

## The SX map

With only 24 address bits there are 16 MiB of physical space for **everything**. On the UX and UG, the top 6 MiB accommodate the main device windows. An SX can hold an address such as `80000000h` in a register. Truncating it to 24 bits would select zero, exactly where the real-mode interrupt vectors normally live. The CPU must use the actual low physical address or a deliberate page mapping.

| Resource | UX and UG physical address | Marty distinction |
|---|---|---|
| Two-page and single-page VRAM | `A00000h` and `B00000h` | Same bases |
| Pattern RAM | `C00000h` | Same base |
| Expansion allocation | `C80000h–CFFFFFh` | Do not assume a desktop expansion connector |
| Card bank | `D00000h–DFFFFFh` | Requires installed media |
| Operating-system ROM | `E00000h–E7FFFFh` | `600000h–67FFFFh` |
| Dictionary ROM | `E80000h–EFFFFFh` | Same |
| Font ROM | `F00000h–F3FFFFh` | Same |
| Battery-backed settings | `F40000h–F41FFFh` | Same |
| Wave bank | `F80000h–F80FFFh` | Same |
| System ROM | `FC0000h–FFFFFFh` | Same |

On the Marty, four additional 512 KiB ROM regions follow the operating-system ROM at `680000h`, `700000h`, `780000h` and `800000h`. The range `880000h–8FFFFFh` reads as zeros on the Marty 2. A constant read value is poor evidence of writable working memory.

For a concrete translation, linear `80001000h` can be mapped to frame `00A01000h` in an SX page table. An application can then use the same video pointer as on a DX. A separate board circuit recognizes the conventional wide device addresses for DMA on the UX. For example, a DMA address in the `800xxxxx` video range selects the `Axxxxx` range, and `801xxxxx` selects `Bxxxxx`. These translations are specific to assigned ranges. They do not turn an arbitrary linear application pointer into a valid DMA address.

## Retained data

A small battery maintains the settings memory while the main power is off. This low-power memory is usually called **CMOS RAM**, after the complementary metal-oxide-semiconductor technology used to build it. Its first 2 KiB can also be reached one byte at a time at the even ports from `3000h` to `3FFEh`. For byte offset `i` the port is `3000h + 2 × i`. The upper 6 KiB of the memory window provide more space for such uses as user-defined glyphs. A glyph is the dot pattern used to draw a character.

Offset `146h` illustrates the address units. It is at port `328Ch`, at `D8146h` with the low learning-memory window enabled, and at `C2140146h` on the wide map or `F40146h` on the SX. A change through one route changes what the others see.

### How startup distinguishes a record from random bytes

The RAM retains bytes. The firmware gives those bytes a structure. In the original format, add the 82 little-endian words at offsets `000h` through `0A2h` and retain the low 16 bits. Compare this with the word at `0A4h`. A second word at `0A6h` must be `4179h`. A failed header can cause the firmware to initialize the area, even when individual settings still look sensible.

The setup record at `0E8h–1E7h` uses a different rule. The sum of **bytes**, including its final check byte, must be zero modulo 256. If the first 255 bytes sum to `73h` modulo 256, the last must be `8Dh`. A zero sum alone cannot identify a record, since 256 blank zeros pass. The record type and layout matter too.

In the familiar setup layout, device assignments begin six bytes into the record and occupy pairs. For a disk assignment of type `02h` the high nibble of the next byte gives the unit and the low nibble selects a partition. The single-drive setting at absolute offset `146h` describes a software choice. A mechanical drive count must come from the board where it supplies one. A Marty 2 with one drive can have zero in that byte.

### The adjacent Marty store

The Marty 2 provides another 24 KiB at `F42000h–F47FFFh`. This is three blocks, each 8 KiB. Bits 1, 2 and 3 of port `0486h` protect the blocks in order when set. With `0Eh` all three are protected. A byte at `F42010h` and its odd neighbor at `F42011h` can hold independent values. With `A5h` and `5Ah` there, a little-endian word reads `5AA5h`. The even-port spacing of the settings interface does not apply to this memory.

The startup routine can use check values at the ends of this area and initialize it when the stored contents fail validation. A readable range after boot does not guarantee that arbitrary edits will survive the next start.

## How a bus cycle takes time

On a 386 an address phase identifies the target and the active byte lanes. A data phase follows. In a simple non-pipelined read the processor presents the address and asserts address status (`ADS#`) during the first bus state, T1. In T2 it checks whether the responder is ready. A final `#` means that the signal is asserted low. If `READY#` remains high at the sampling point, another T2 is needed. When it goes low in time, the CPU accepts the data and the transfer can end.

![An idealized 386 read that takes one extra T2 because READY is inactive on the first attempt](https://raw.githubusercontent.com/wiki/drhelius/Geartowns/hardware-guide/figures/bus.svg)

*Figure 3.2. One wait state. The horizontal divisions are processor bus states. The data bar marks the guaranteed useful part of this example, with setup and hold margins omitted.*

The DX can select individual bytes of an aligned group of four bytes with four byte enables. A dword at `1000h` on a full-width memory can travel in one transfer. At `1001h` it occupies three lanes in one group and one lane in the next. The SX has only two byte lanes. The same two dwords need at least two and three transfers respectively. A narrower peripheral can impose further transfers. Some device registers permit only a single width, so splitting an access may even change its meaning.

The 386 can fetch instructions ahead of execution. If the board permits address pipelining, the next address can also appear before the earlier data transfer finishes. A sequence of instructions therefore includes overlapping work, stalls for instruction bytes, time for direction changes and competition with other users of memory. A count of instruction clocks alone cannot predict it.

### Reading a timing measurement

The following are representative averages on a 16 MHz Marty 2 with repeated operations in RAM, loop overhead removed. Each number is the cost per instruction in that sequence. A fractional value is an average over many operations.

| Target | 8-bit load | 16-bit load | 32-bit load | 32-bit store |
|---|---:|---:|---:|---:|
| Main RAM | 7.82 | 9.16 | 10.07 | 7.73 |
| VRAM during display | 9.30 | 10.40 | 14.79 | 13.30 |
| VRAM with output disabled | 9.16 | 10.32 | 14.64 | 13.16 |
| System ROM | — | 11.45 | 16.94 | — |
| Wave bank | 60.16 | — | — | — |

The wave-bank byte takes about 3.76 µs in this sequence. A full 4 KiB bank at that rate would occupy about 15.4 ms just for the loads. Reading it back byte by byte in a time-critical sound handler can consume most of a display refresh interval.

Location matters even inside RAM. Alternating two 16-bit reads separated by 512 bytes took about 18.05 clocks per pair. At 1,024 bytes the pair took about 20.41 clocks. Dynamic RAM selects a row and then a column. Reusing an open row can save work. The observed step is consistent with a change of row for that address pattern. It cannot establish the exact chip geometry by itself.

A second example is a 4 KiB copy in RAM. Repeated byte moves took about 34,750 clocks, word moves 17,390 and dword moves 13,046. The last time is about 815 µs, a useful rate of 4.79 MiB/s. Even on this 16-bit bus, fewer iterations pay off. This is the rate of *copied* bytes. Bus traffic includes both reading and writing.

---

[← The processor and its addresses](FM-Towns-Hardware-Guide-02) · [Guide contents](FM-Towns-Hardware-Guide) · [Interrupts and direct memory access →](FM-Towns-Hardware-Guide-04)
