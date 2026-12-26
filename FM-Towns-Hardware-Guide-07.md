# 7. The raster and the display clock

Consider a white dot on a black screen. The computer must send a high level on all three color wires for a very short time. How does the monitor know where to put it? The wires carry no coordinates. **Time gives the dot its position.** Two other signals keep the monitor and the computer in step. To move the dot one place to the right, send the same pulse slightly later. To move it down one row, delay it by the time of a complete line, including the time spent returning to the left.

The FM Towns divides the work between a timing circuit, a memory circuit and a color circuit. The **cathode-ray tube controller** (CRTC) counts time and supplies memory addresses. Video RAM (VRAM) stores the picture. The output circuit turns the stored numbers into red, green and blue levels. Knowing the clock tells us where a number will appear. It also tells us how long the processor has to change it.

## One sweep of the beam

A cathode-ray tube uses an electron beam to light a coating on the inside of the glass. Magnetic fields move the beam across the screen and down it. A **raster** is the resulting pattern of closely spaced horizontal lines. During the return sweep, or **retrace**, the color signals go dark. The entire dark interval around retrace is called **blanking**. Within that interval a shorter pulse, **horizontal sync** (HSYNC), gives the monitor a precise timing mark. The short blank intervals immediately before and after the sync pulse are the front and back porches.

The **dot clock** is the oscillator signal that marks equal steps along a line. Each tick is one dot period. A **pixel** is a picture element stored in memory. A pixel can last one dot period, or the controller can hold it for several periods to make it wider.

![One 800-clock line with a 96-clock sync pulse, 42 clocks of back porch, 640 active clocks and 22 clocks of front porch. The two status signals have opposite levels during sync.](https://raw.githubusercontent.com/wiki/drhelius/Geartowns/hardware-guide/figures/video-line.svg)

*Figure 7.1. A 640-dot window inside an 800-clock line. Time runs to the right. The logic traces show the bits read by the processor.*

Start the horizontal count at the beginning of sync. In this example counts 0 through 95 form the pulse. Counts 96 through 137 are still blank. The first visible position is 138, the last is 777, and count 778 closes the window. Count 799 is the last count before the next pulse. All 800 clocks take time even if every pixel in the window is black.

A **display window** is the part of the raster in which the circuit admits a picture. The Towns supports two independently positioned pictures, called **layers**. The layers share the same clock, line period and vertical sweep. Each has its own window, starting address and enlargement. One can display a small square over a larger picture without changing the speed of the beam.

## Down the screen

A second counter measures vertical position in **half-lines**. This unit lets a sweep begin halfway along a line. The vertical sync pulse (VSYNC) marks the return toward the top of the screen. Horizontal timing continues through this return. The monitor needs to stay in step even while it cannot show a picture.

One vertical sweep is a **field**. A complete picture is a **frame**. In progressive scanning each field contains the entire frame. In interlaced scanning the first field draws alternate lines and the second draws the lines in between. The half-line shift puts the second set of traces in the gaps. A signal with 262½ lines per field has 525 lines in a pair of fields. At 59.94 fields per second it supplies 29.97 complete interlaced frames per second.

Interlaced timing and alternating memory rows are separate choices. The two fields may read different rows of a 480-row picture. They may also read the same 240 rows twice. In the first case a white horizontal stroke one row thick lights up on only one field in each pair. With repeated rows the same stroke can be present in both fields. This explains why fine horizontal lines can flicker even when everything in memory stands still.

In a television signal a run of shorter **equalizing pulses** on half-line boundaries helps the vertical sync separator respond at the same time in both fields. The separator is the circuit that picks out vertical timing from a combined signal. During the broad vertical pulse the signal still has gaps that preserve horizontal timing. This is why the CRTC has a second horizontal width setting and an equalizing interval as well as a vertical pulse width.

## Programming the counters

An **indirect register** shares its data port with other registers. A selector holds the number of the one to access. The standard CRTC has a five-bit selector. Write the register number as one byte to I/O port `0440h`. The selected word has its low byte at `0442h` and high byte at `0443h`. A word write to `0442h` supplies both. For example, a byte write of `04h` to `0440h` followed by a word write of `031Fh` to `0442h` sets the horizontal terminal count to 799. The selector persists. If an interrupt routine can change it, keep the selection and data access together.

Keep a copy of the programmed words in RAM. The original interface guarantees only limited readback, in particular the start bit and the high status byte. Skip selectors `02h` and `03h`. Clear unused bits in writes.

| Selector | Name | Quantity |
| --- | --- | --- |
| `00h` | `HSW1` | Ordinary horizontal sync width in clocks |
| `01h` | `HSW2` | Complementary horizontal width during vertical sync |
| `04h` | `HST` | Last horizontal count, bits 10–0, low bit one |
| `05h`, `06h` | `VST1`, `VST2` | Start and end of vertical sync in half-lines, bits 4–0 |
| `07h` | `EET` | End of equalizing interval in half-lines, bits 4–0 |
| `08h` | `VST` | Last half-line count, bits 10–0 |
| `09h`, `0Ah` | `HDS0`, `HDE0` | Horizontal opening and closing counts for layer 0 |
| `0Bh`, `0Ch` | `HDS1`, `HDE1` | Horizontal opening and closing counts for layer 1 |
| `0Dh`, `0Eh` | `VDS0`, `VDE0` | Vertical opening and closing half-lines for layer 0 |
| `0Fh`, `10h` | `VDS1`, `VDE1` | Vertical opening and closing half-lines for layer 1 |
| `11h`–`14h` | `FA0`, `HAJ0`, `FO0`, `LO0` | Initial address, horizontal alignment, field offset and line step for layer 0 |
| `15h`–`18h` | `FA1`, `HAJ1`, `FO1`, `LO1` | Same four controls for layer 1 |
| `19h`, `1Ah` | `EHAJ`, `EVAJ` | Horizontal and vertical alignment to external sync |
| `1Bh` | `ZOOM` | Four enlargement factors |
| `1Ch` | `CR0` | Start, sync source, video input, address carry and pixel format |
| `1Dh` | `CR1` | Clock selection and subcarrier divider |
| `1Eh` | `FR` | Live status on high-byte read, external video control on low-byte write |
| `1Fh` | `CR2` | Pulse timing for external sync separation |

The window edges and alignment settings use bits 10–0. Both horizontal widths take even values. Preserve the high bits of the second width, which can be much larger than the first. The three address quantities `FA`, `FO` and `LO` use all 16 bits.

### Picking a clock

The low two bits of `CR1` select the dot frequency. Bits 3–2 divide that clock by 2, 4, 6 or 8 for codes 0 through 3. This divider supplies the color **subcarrier**, a wave that carries color information in composite video. The dot counter takes the full dot rate.

| Bits 1–0 | Dot rate | Typical clocks per line | Line rate | Typical use |
| --- | ---: | ---: | ---: | --- |
| `00` | 28.63636 MHz | 1,820 | 15.734 kHz | Television, 360 or 720 pixels |
| `01` | 24.54545 MHz | 1,560 | 15.734 kHz | Television, 320 or 512 pixels |
| `10` | 25.175 MHz | 800 | 31.469 kHz | 480-line progressive raster |
| `11` | 21.0525 MHz | 864 | 24.366 kHz | 400-line progressive raster |

For example, `CR1 = 000Ch` selects 28.63636 MHz and a divide by eight. The result is about 3.579545 MHz. The same 15.734 kHz line rate is possible with either of the first two oscillators because the number of clocks in a line changes with the oscillator.

### From register contents to time

The following relations describe internal sync. Use hertz for frequency and seconds for time. Only the two terminal counts take the extra one. The other registers give widths or boundaries directly.

```text
dot time          = 1 / dot rate
line time         = (HST + 1) × dot time
field time        = (VST + 1) × line time / 2
HSYNC width       = HSW1 × dot time
VSYNC width       = (VST2 − VST1) × line time / 2
window width      = HDE − HDS                        in clocks
lines per window  = (VDE − VDS) / 2                  per field
time from VSYNC to vertical opening = (VDS − VST1) × line time / 2
```

The last relation assumes that the window opens after sync starts in the same counting cycle. Add the horizontal opening delay for the first dot of the line, with the appropriate half-line phase if the edges fall in different halves of a line.

For the 800-clock line at the beginning of this chapter the frequency is 25.175 MHz. A dot lasts 39.72 nanoseconds (ns). The complete line lasts 31.778 µs, of which 3.813 µs are sync and 25.422 µs are picture. Set `VST = 0419h` for 1,050 half-lines. This gives 525 lines in 16.683 ms, or 59.94 progressive pictures per second.

Take `VST1 = 0`, `VST2 = 4`, `VDS = 0046h` and `VDE = 0406h`. Sync lasts two lines, about 63.56 µs. The picture opens at line 35 and closes at line 515. This leaves 45 lines outside the picture, with ten of them following the last visible row. A routine that sees the rising edge of VSYNC has about 1.112 ms until line 35. A routine that sees the falling edge has about 1.049 ms. Neither has a full 45 lines left.

Changing `VST` by one changes the period by half a line. At 15.734 kHz, `020Bh` gives 524 half-lines, about 16.65 ms, and `020Ch` gives 525, about 16.68 ms. A 20F running with internal sync can produce the shorter period. A television-locked Marty keeps its own field period in both cases.

## Where the memory scan starts

The **frame address** `FA` is the index of the first group of bytes to fetch. The **line offset** `LO` is the distance between successive source rows of one field. The **field offset** `FO` is the extra distance to the start of the second field. Count these quantities in groups of four bytes with two layers, or eight bytes with a single combined layer. The next chapter follows those bytes through VRAM.

The horizontal address adjustment `HAJ` gives the clock at which the first source pixel starts. The usual value is `HDS`. With `HAJ` earlier than `HDS`, some data passes while the window is still closed. This allows fine horizontal movement between the coarser steps of `FA`. With a later `HAJ`, the data begins inside the window.

Each four-bit field in `ZOOM` stores the number of additional repetitions. Zero gives one copy, one gives two copies, and fifteen gives sixteen. Bits 3–0 control horizontal enlargement of layer 0 and bits 7–4 its vertical enlargement. Bits 11–8 and 15–12 do the same for layer 1. Thus `0310h` repeats each layer 0 row twice and holds each layer 1 pixel for four clocks.

For fixed registers, let `h` be the clock within the line and `v` the half-line count at the row. Use integer division, dropping any remainder. The following gives the source position inside an open window once fetching has begun.

```text
source column = (h − HAJ) / horizontal enlargement
source row    = ((v − VDS) / 2) / vertical enlargement
row address   = FA + source row × LO
second field  = row address + FO
```

In an **indexed color** image, each pixel contains a number that chooses a color from a table called a **palette**. In a **direct color** image the pixel contains the component levels themselves. As a first example use 256 indexed colors and a 1,024-byte stored row. A 640-pixel window uses only part of that row. The step to the next row is still 1,024 bytes. Dividing by eight gives `LO = 0080h`. Set `FA = 3200h` to start 100 stored rows down. Next set `HAJ = 0087h` while keeping `HDS = 008Ah`. At one clock per pixel the first three pixels pass behind the closed window. The upper left now shows column 3 of row 100.

For a 480-row interlaced image with the same stored width, start one field at row 0 and the other at row 1. Each field then takes two-row steps. Set `FO = 0080h` and `LO = 0100h`. With `FA = 0` the two address sequences begin at 0, 256, 512 and at 128, 384, 640 in units of eight bytes. The two sequences together read every row exactly once.

## What the CPU can observe

Select `1Eh` and read `0443h` to sample the high byte of `FR`. Reading leaves the card control bits alone. The following bit positions refer to the byte actually read.

| Byte bit | Word bit | Meaning when one |
| ---: | ---: | --- |
| 7 | 15 | Layer 1 vertical window open |
| 6 | 14 | Layer 0 vertical window open |
| 5 | 13 | Layer 1 horizontal window open |
| 4 | 12 | Layer 0 horizontal window open |
| 3 | 11 | Field indication, distinguishing the two phases of interlace |
| 2 | 10 | VSYNC pulse in progress |
| 1 | 9 | HSYNC pulse in progress |
| 0 | 8 | External video input present |

A horizontal window can open while its vertical window is closed. To find the rectangle where layer 0 can supply pixels, look for bits 6 and 4 together. The final output also depends on the layer enable, the data and the other layer.

There are two more ways to sample sync. `FDA0h` is an I/O port. `000CFF86h` is a memory address available in the FM-R compatibility window. The measured horizontal polarity at these two interfaces is the reverse of the one in `FR`.

| Interface | At the start of horizontal sync | At the start of vertical sync |
| --- | --- | --- |
| `0443h` with `1Eh` selected | Bit 1 low to high | Bit 2 low to high |
| Read `FDA0h` | Bit 1 high to low | Bit 0 low to high |
| Read `000CFF86h` | Bit 7 high to low | Bit 2 low to high |

At `000CFF86h` bit 4 reads one. A write to `FDA0h` sets output enables. Copying a status byte back to this port can turn a picture off.

### Pulse, pending request and interrupt routine

At the start of VSYNC the display circuit sets its interrupt request on IRQ11. The pulse itself ends after the programmed width, while the request remains pending until a write to `05CAh`. A read of that port leaves it pending. The device acknowledgment and the end-of-interrupt commands to the two interrupt controllers serve different circuits. An interrupt routine can acknowledge the video source with a byte write of zero, finish its time-critical work, then release the slave and master interrupt controllers in that order.

For polling, first wait for bit 0 of `FDA0h` to go low, then wait for it to go high. This identifies a new pulse even when the first read happened inside an old one. Limit the wait with an independent timer. With internal sync a start count above the vertical terminal count is unreachable by ordinary counting. A routine waiting forever for that event can lose control of the machine.

A pulse can also be missed with entirely valid timing. Suppose the CPU starts an interrupt routine just before a polling loop samples the rising edge. If the routine takes 80 µs, a 63.56 µs pulse can pass before the next read. A counter advanced by the interrupt routine lets other code wait for a change that remains visible after the pulse.

## Setting up a complete raster

Here `CR0` is display register `1Ch`. It shares a name with the CPU control register, but it belongs to a different circuit. Its upper controls govern the timing source. The lower ones tell the address circuit how to step through the picture. A circuit that samples an incoming picture and saves the levels as numbers performs **digitization**. An **overlay** places the computer picture in front of that incoming picture. The two-bit color codes here differ from the codes in the output circuit.

| Bits | Name | Action |
| --- | --- | --- |
| 15 | `START` | One displays the picture, zero blanks it |
| 14 | `ESYN` | Zero selects internal timing, one requests external timing |
| 7, 6 | `ESM1`, `ESM0` | One selects video digitization for the corresponding layer, zero selects the overlay path |
| 5, 4 | `CEN1`, `CEN0` | One permits carry out of the low eight address bits on horizontal advance |
| 3–2, 1–0 | `CL1`, `CL0` | Per-layer format, with the two fields set alike for one combined picture |

In a split display, code `01` means a direct color word and `11` means a four-bit palette index. In the combined display, use `10` in both fields for direct color or `11` in both for eight-bit indices. Leave code `00` unused.

The following complete timing example uses one 640 × 480 layer with 256 indexed colors. The output controller uses its own selector at `0448h` and data port at `044Ah`. Its two settings below choose the combined picture and the 256-entry palette for color writes.

1. Blank the output at `FDA0h`. Select `1Ch` and write `000Fh` to the CRTC data port. This keeps `START` clear during the mode change.
2. Write the following words, selecting each register explicitly.
3. At `0448h` select `00h` and send `0Ah` to `044Ah`. Select `01h` and send `18h`. Prepare the palette and picture memory while the output is dark.
4. Write `800Fh` to CRTC register `1Ch`. Enable layer 0 by writing `0Ch` to `FDA0h`. Use a fresh sync edge for any following timed change.

| Selector sequence | Values in the same order |
| --- | --- |
| `00h`, `01h` | `0060h`, `02C0h` |
| `04h`–`08h` | `031Fh`, `0000h`, `0004h`, `0000h`, `0419h` |
| `09h`–`0Ch` | `008Ah`, `030Ah`, `008Ah`, `030Ah` |
| `0Dh`–`10h` | `0046h`, `0406h`, `0046h`, `0406h` |
| `11h`–`14h` | `0000h`, `008Ah`, `0000h`, `0080h` |
| `15h`–`18h` | `0000h`, `008Ah`, `0000h`, `0080h` |
| `19h`–`1Bh` | `0058h`, `0001h`, `0000h` |
| `1Dh`–`1Fh` | `0002h`, `0000h`, `0192h` |

A change to the frame address during active display can leave the entire current picture intact. The address counter already has a starting point. For a coherent change, write `FA` and `HAJ` together during vertical blanking, before the layer opens. Timing close to the opening edge can differ between fields. The precise sampling instant of every register, including the two bytes of a split write, is not established for every board.

## The Marty television clock

The Marty must deliver a signal suitable for an NTSC television. NTSC is the color television system with about 59.94 fields per second used here. On a Marty 2 the same sync appeared across 39 different timing setups, including settings for 24 kHz and 31 kHz computer monitors.

| Observable quantity | Marty 2 |
| --- | ---: |
| Line interval | About 63.556 µs |
| Horizontal pulse | About 4.7 µs |
| Field | 262½ lines, about 16.683 ms |
| Vertical pulse | Three lines, about 191 µs |
| Rate of alternating field pairs | About 29.97 Hz |

All three sync interfaces follow this cadence. The pulse and IRQ11 continue with `START` clear. The horizontal window bit continues to change as well. Setting `START` again joins a sweep already in progress. Do not use the start bit as a reset for the time origin.

The layer windows can still change while the sync stays fixed. In one 15 kHz setup the vertical window opened about 1.14 ms after VSYNC. With an 800-clock computer raster it opened about 2.44 ms after VSYNC, compared with about 1.11 ms calculated for the computer monitor. This is a difference of approximately 21 television lines. A color change scheduled at a fixed delay after IRQ11 can therefore land much higher in the picture on the Marty.

A 400- or 480-row image can reach the television through alternate fields. Wide bands remain easy to see. A pattern of alternating one-row stripes can become gray or flicker. A frame-address change near the opening boundary can even produce alternating views of two different starting rows. When judging the result, distinguish the rate of the sync pulses, the times at which the windows open and the memory rows sent in each field. Each describes a different part of the circuit.

---

[← Identifying the board and controlling its speed](FM-Towns-Hardware-Guide-06) · [Guide contents](FM-Towns-Hardware-Guide) · [From video memory to color →](FM-Towns-Hardware-Guide-08)
