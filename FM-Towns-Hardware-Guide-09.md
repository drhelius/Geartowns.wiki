# 9. Drawing sprites into video RAM

Imagine moving a group of bright markers across a diagram. When a marker moves, the old position must reveal the diagram beneath it. Keeping the diagram on one layer solves half the problem. The other layer still has to be cleared and filled with the markers at their new positions.

A **sprite** is a small picture that can be placed, turned and moved by giving a circuit a few numbers. On the FM Towns a dedicated drawing circuit reads a list of these instructions. It writes the resulting pixels into layer 1 of ordinary video RAM. After the drawing is complete, the display reads that image just as it would read a picture drawn by the CPU.

This division of work has two useful consequences. Hundreds of objects may overlap the same scan line because the beam reads only the finished picture. On the other hand, the whole drawing operation takes time. If the drawing circuit is still busy at the next vertical sync, the screen must use the previous picture again.

## Two halves of one layer

Choose the 256 × 512 direct color arrangement for layer 1, using mode 5, 6, 7 or 8. Give layer 1 priority so that its transparent pixels reveal layer 0. Both layers must use compatible timing. For example, mode 9 on layer 0 and mode 7 on layer 1 give a 360 × 240 background with a 256 × 240 sprite window. The positions of the two windows determine which part of the background the sprites cover.

One row of layer 1 occupies 256 words, or 512 bytes. Half of its 512 stored rows occupy 128 KiB. Each half is a complete **buffer**, an area where a picture can wait until it is time to show it. The drawing circuit works on one half while the display takes the other. This arrangement is called **double buffering**.

| Layer 1 area | Offset from the start of split VRAM | 32-bit physical address | 24-bit physical address |
| --- | --- | --- | --- |
| Half 0 | `40000h` | `80040000h` | `00A40000h` |
| Half 1 | `60000h` | `80060000h` | `00A60000h` |

Each half has its own **clear pattern**. The first two rows, together 1,024 bytes, hold the image that the circuit repeats over the remaining 254 rows at the start of a transfer. For a transparent clear, put `8000h` in each of the 512 words of these first two rows in both halves. A different first and second row gives a pattern that repeats every other line. A forgotten initialization in just one half produces a fault that comes and goes as the two halves exchange roles.

Sprites cannot write into rows 0 and 1. In a 256-line window their useful vertical range is therefore 2 through 255. In a 240-line window the circuit can still write below row 239, but the normal window hides those rows.

## What the sequencer reads

A **sequencer** is a circuit that carries out a fixed series of operations. This one fetches a record, reads a pattern, transforms its coordinates, converts its colors and writes pixels. Its instructions, small color tables and source pictures occupy a separate 128 KiB memory called sprite RAM. The base is `81000000h` on a 32-bit address bus and `00C00000h` on a 24-bit bus.

| Offsets within sprite RAM | Space | Ordinary use |
| --- | ---: | --- |
| `00000h`–`01FFFh` | 8 KiB | 1,024 records of eight bytes each |
| `02000h`–`03FFFh` | 8 KiB | 256 tables of sixteen color words each |
| `04000h`–`1FFFFh` | 112 KiB | Source pictures in one of two formats |

The first portion also has uses in the FM-R text arrangement. A write to character RAM can destroy a record. Switching from text to sprites requires preparing the shared area for its new purpose.

### Patterns and color tables

A **pattern** is a square of 16 × 16 source pixels. The circuit uses a common addressing unit of 128 bytes for both pattern formats. Its pattern number is the offset from the very beginning of sprite RAM divided by 128.

A four-bit pattern needs eight bytes per row and 128 bytes in all. Pattern 128 begins at `04000h`, pattern 129 at `04080h`, and pattern 1023 at `1FF80h`. Each byte holds the left pixel in its low nibble. A zero index skips the destination completely. A nonzero index selects a direct color word from the record's color table.

A direct color pattern needs 32 bytes per row and 512 bytes in all. Its starting number must be a multiple of four. The first pattern can use slots 128–131 and the next slots 132–135. The last valid start is 1020. Each pixel has the same green, red and blue fields as a direct color screen word. A source pixel with bit 15 set skips the destination.

The pattern store contains 896 slots. For `D` direct color patterns and `I` indexed patterns, the capacity condition is `4 × D + I ≤ 896`. For example, 100 direct patterns use 400 slots, leaving 496 indexed patterns. Alignment still matters. Placing the direct patterns first is a simple way to avoid small holes. A single pattern may be used by any number of records.

A color table begins at `32 × table number`. In the standard layout the usable numbers are 256 through 511. The first one is therefore at `02000h`. Entry 5 is ten bytes farther along. There is physical space for entry zero, even though a pattern index of zero leaves the old pixel undisturbed. These are private sprite color tables. Changing a table after drawing leaves the already expanded words in VRAM unchanged.

### Reading a record

Record number `i` begins at `8 × i`. The four words are little-endian. The first two give the origin, the top left of the transformed square. The third is the attribute word. The fourth controls color and visibility.

| Byte offset | Bits | Name | Action |
| --- | --- | --- | --- |
| 0 | 8–0 | `X` | Horizontal origin, 0 to 511 |
| 2 | 8–0 | `Y` | Vertical origin, 0 to 511 |
| 4 | 15 | `OFFS` | One adds the global offsets to this origin |
| 4 | 14–12 | `ROT` | Rotation and reflection |
| 4 | 11 | `SUY` | One halves the destination height |
| 4 | 10 | `SUX` | One halves the destination width |
| 4 | 9–0 | `PAT` | Pattern number in units of 128 bytes |
| 6 | 15 | `CTEN` | One uses a four-bit pattern and color table, zero uses direct color |
| 6 | 14 | `SPYS` | One sets the through bit in the result for superimposition |
| 6 | 13 | `DISP` | One hides the record, zero lets it draw |
| 6 | 11–0 | `COL` | Table number when `CTEN` is set |

Leave the unused coordinate bits and bit 12 of the final word clear. The high bit in a direct source pixel and the `SPYS` bit in a record have different jobs. A transparent source pixel preserves whatever an earlier record drew. A visible source pixel takes the low 15 bits of its color and writes the result with the through bit selected by `SPYS`. With that bit set the new word can open a hole through layer 1, even where an earlier sprite had drawn a solid pixel.

### Which object comes first?

The sequencer starts at the selected record and advances to record 1023 in increasing order. Where two objects overlap, the later opaque write replaces the earlier one. At a transparent point of the later pattern the earlier object remains. A smaller index therefore puts an object farther back among the sprites.

Consider three successive records. The first draws a red square. The second draws a blue ring with a transparent center. The third draws a white line. Through the ring one sees red wherever the square was present. The white line crosses both. Only after these operations does the output circuit apply layer priority. Exchanging the priority of layers 0 and 1 affects the entire finished result.

## Coordinates, turning and reduction

The two coordinate adders are nine bits wide. Their sums wrap at 512. The stored destination occupies just the first 256 positions of each axis, with the two clear rows protected. A point at position 256 is outside the buffer. A point at 512 has wrapped to zero.

For example, a full sprite at `X = 250` has only six columns inside the buffer. The remaining ten lie at 256 through 265. To make ten columns enter from the left, put the origin at 506. Its first six columns lie at 506 through 511. The last ten wrap to positions 0 through 9. A negative displacement of six and the unsigned nine-bit number 506 are the same input to the adder.

The global offsets `OX` and `OY` are also nine bits wide. When a record sets `OFFS`, add them to its coordinates and discard any carry beyond bit 8. A group can move as a unit while other records keep their own positions. For a 32 × 32 object use four patterns with origins separated by 16 in each direction and enable offsets on all four. Changing two numbers moves the entire object.

To understand rotation, label a source pixel `(u, v)` with both coordinates from 0 to 15. Let the horizontal axis run right and the vertical axis run down. Bit 14 exchanges the two axes. Bit 13 then reverses the horizontal direction and bit 12 reverses the vertical direction. Reversing a four-bit coordinate replaces it with 15 minus its value.

| `ROT` | Local destination coordinates | Effect |
| --- | --- | --- |
| `000` | `(u, v)` | Original |
| `001` | `(u, 15 − v)` | Top and bottom exchanged |
| `010` | `(15 − u, v)` | Left and right exchanged |
| `011` | `(15 − u, 15 − v)` | Half turn |
| `100` | `(v, u)` | Reflection in the diagonal from upper left to lower right |
| `101` | `(v, 15 − u)` | Quarter turn counterclockwise |
| `110` | `(15 − v, u)` | Quarter turn clockwise |
| `111` | `(15 − v, 15 − u)` | Reflection in the other diagonal |

Apply half size to the transformed coordinates by dropping their low bit on each selected axis. This produces a 16 × 8, 8 × 16 or 8 × 8 destination. The source still has 256 pixels. Several of them can land at the same place. They do not form a weighted average. Using a uniform color in each group of two or four source pixels gives predictable reduced detail. Finally add the origin and any offsets, reduce modulo 512 and check that the destination lies in the writable area.

For example, a source dot at `(2, 5)` turns clockwise to `(10, 2)`. Halving only the horizontal dimension gives `(5, 2)`. An origin of `(40, 30)` and an enabled offset of `(−3, 4)` put the dot at `(42, 36)`. The byte offset within the work half is `36 × 512 + 42 × 2 = 4854h`.

## Register access and the list length

Write a byte selector to `0450h`, then access the selected byte at `0452h`. Only the low three selector bits are used. Keep unused control bits clear.

| Selector | Write | Read |
| --- | --- | --- |
| `00h` | First index bits 7–0 | Low index byte |
| `01h` | Bit 7 enables transfers, bits 1–0 hold index bits 9–8 | Enable and upper index bits |
| `02h`, `03h` | Low eight bits of `OX`, then bit 8 in bit 0 | Offset parts |
| `04h`, `05h` | Low eight bits of `OY`, then bit 8 in bit 0 | Offset parts |
| `06h` | Bit 7 selects the fixed display half `DP1` | Bit 4 returns the programmed `DP1` |

The index field `IND` is the first record to read. Every higher record is included. For a desired count `N` from 1 to 1,024, write `IND = 1024 − N`. This is also the ten-bit two's complement of the count. The enable bit `SPEN` in register `01h` distinguishes a stopped engine from a list of maximum length.

| Records to visit | First index | Register `00h` | Register `01h` with transfer enabled |
| ---: | ---: | --- | --- |
| 1 | 1023 | `FFh` | `83h` |
| 16 | 1008 | `F0h` | `83h` |
| 128 | 896 | `80h` | `83h` |
| 256 | 768 | `00h` | `83h` |
| 384 | 640 | `80h` | `82h` |
| 1,024 | 0 | `00h` | `80h` |

Writing a zero index to request an empty list starts the longest possible transfer if the enable bit is set. To prevent further starts, clear `SPEN`. Finish setting up the index and offsets before enabling the sequencer.

## What happens at vertical sync

Read I/O port `044Ch` directly for status. Bit 1, `SPDO` or BUSY, is high while drawing. Bit 0, `PAGE`, identifies the work half. When it is zero, the sequencer draws into half 0 while the screen uses half 1. When it is one, the roles reverse. Remember that this read also consumes the FM-R digital palette change flag in bit 7.

At the beginning of VSYNC, an enabled and idle sequencer exchanges the halves, sets BUSY and takes the first index. It clears the new work half, processes the list and drops BUSY. Dropping BUSY tells the CPU that the result is complete. The half remains the work half until the next transfer starts.

![Timing of three sprite transfers. A long transfer keeps BUSY high across the second sync and the display repeats the same half. The next sync after completion exchanges the halves.](https://raw.githubusercontent.com/wiki/drhelius/Geartowns/hardware-guide/figures/video-sprite-time.svg)

*Figure 9.1. The change of PAGE coincides with the start of a transfer. A vertical pulse during a transfer leaves both halves in their existing roles.*

Clearing `SPEN` during drawing allows the transfer already underway to finish. The clear prevents another start. Wait for BUSY to go low before replacing the list or reusing the work half. When automatic exchange is off, `DP1` selects which half to show. Register `06h` reads back that programmed choice even during automatic operation. The live work-half indicator is at `044Ch`.

For a fixed picture, hide layer 1 while changing its page, stop further starts, wait for the transfer to finish and select the completed half using bit 7 of register `06h`. Use the normal unshifted FM-R page selection and restore the output gates afterward. Keep `DP1` zero outside the sprite arrangement.

### Data that can change during a transfer

The index is captured at the start. Moving it halfway through a long transfer leaves the current length intact. Record data is fetched as the sequencer reaches it. Editing a record already consumed affects a later transfer. Editing one still ahead can affect this transfer. A sequence of four word writes to a record is vulnerable to a fetch between the writes.

Offsets have a still shorter response. On a Marty 2 an offset changed during the drawing of one square left its upper rows at the original position and shifted the rest. The active square itself split. The circuit must still be using the offset while it writes the square.

For an intact group, change its offsets while BUSY is low and finish both bytes of each coordinate before the next start. If several objects share one table or pattern, give changes to that memory the same care. The exact fetch instant of each pattern byte is less certain than the observed response to the offset.

## How many objects fit in one field?

A useful estimate is a fixed startup time plus a time for every visited record. The startup estimate includes the clear and any fixed delay in the timing measurement. The slope depends on the board, the display fetches and competing accesses. The following values apply to a 15 kHz arrangement with little other video memory traffic.

| Machine | Fixed part | Per record | Approximate time for 128 |
| --- | ---: | ---: | ---: |
| 20F | 19.3 µs | 72.557 µs | 9.31 ms |
| Marty 2 | 60.5 µs | 68.636 µs | 8.85 ms |
| MX, fast operation | About 30 µs | About 57 µs | 7.33 ms |

The amount of useful drawing is a poor predictor of this time. Hidden entries, transparent pictures, reduced pictures, rotated pictures and pictures outside the buffer all take essentially the same time as solid squares in the measured lists. A hidden record still occupies a place in the sequence. To reduce time, shorten the visited tail of the table.

With a 16.683 ms field on the Marty, the estimate gives `(16683 − 60.5) / 68.636 ≈ 242.18` entries. At 242 entries the predicted margin is only about 13 µs. A 256-entry list takes about 17.63 ms, crossing the next VSYNC. The halves can then exchange only every two fields, about 30 times per second. A full table takes about 70.34 ms. Four fields give only 66.73 ms, so the next start is five fields after the first, about 12 exchanges per second.

The display takes time from drawing as it fetches fresh bytes. In a wider 31 kHz arrangement the measured slopes rose to about 74.4 µs on a 20F and 69.5 µs on a Marty. Increasing horizontal enlargement can reduce the number of source bytes fetched per line. Hiding the output with `FDA0h` alone leaves this traffic running.

The CPU can also slow the sequencer. During a 384-entry transfer on a Marty 2, the following times were observed with the processor repeatedly moving 32-bit quantities. The memory location made much less difference than the direction once the processor was on the video bus.

| Concurrent CPU activity | Transfer time |
| --- | ---: |
| No sustained video access | 26.42 ms |
| Writes to ordinary main RAM | 26.43 ms |
| Reads from VRAM or sprite RAM | About 27.25 ms |
| Writes to VRAM or sprite RAM | About 29.05 ms |

The extra 2.63 ms of sustained writes is enough time for roughly 38 more entries under light load. This is a practical reason to calculate new positions in main memory first and copy the changed records in a short interval. Leave a margin when the result must appear every field.

## One marker from start to finish

To draw a red cross at `(40, 30)`, use a four-bit pattern, table 256 and the very last record. Assume that layer 1 already has the 256 × 512 direct color layout and is in front. The following physical addresses use a 32-bit address bus.

1. Clear `SPEN`, wait for BUSY to clear and prepare both halves with transparent words. This also supplies the clear rows for later transfers.
2. Write `03E0h` at `81002002h`. This is entry 1 of table 256. Leave the other colors zero.
3. At `81004000h`, store pattern 128. For a one-pixel vertical stroke in column 7 put `10h` in byte 3 of each eight-byte row and zero in the other bytes. Replace row 7 with eight bytes of `11h` for the horizontal stroke.
4. Record 1023 begins at `81001FF8h`. Write its four words in order as `0028h`, `001Eh`, `0080h`, `8100h`. They mean X 40, Y 30, pattern 128 without transformation, and indexed color using table 256.
5. Write `FFh` to sprite register `00h` and `83h` to register `01h`. The next available VSYNC starts a one-record transfer. The following automatic exchange puts the cross on the display.

The intersection is source pixel `(7, 7)`, hence destination `(47, 37)`. Its offset in the work half is `37 × 512 + 94 = 4A5Eh`. A read there after completion should find `03E0h`. A neighboring transparent point such as `(46, 36)` should still contain `8000h`. These two words separate problems in drawing from problems in window position, priority or page selection.

---

[← From video memory to color](FM-Towns-Hardware-Guide-08) · [Guide contents](FM-Towns-Hardware-Guide) · [The high-resolution display controller →](FM-Towns-Hardware-Guide-10)
