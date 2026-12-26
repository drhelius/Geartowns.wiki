# 10. The high-resolution display controller

A 1,024 × 768 picture with one byte per pixel takes 786,432 bytes. Even without a border or a second image it exceeds the entire 512 KiB of the original display. A 640 × 480 picture with separate eight-bit red, green and blue components needs still more space, 921,600 bytes. The two pictures have different demands on the electronics. The larger one needs a faster dot clock. The smaller one needs three bytes for every dot.

The FM Towns II MA and MX provide 1 MiB of video RAM and a second display controller to handle both cases. High-resolution output is also available on the later HC. Check the installed controller before using the MA and MX programming sequence. The detailed settings in this chapter describe the MA and MX interface. Exact timing and optional circuitry can vary by board. The ME, MF and original Fresh retain the standard built-in display. The letters HR in an earlier model name alone do not indicate the presence of the second controller.

The standard controller remains available. A machine can start in a familiar 640-pixel mode and switch to a different display circuit later. The high-resolution circuit has its own timing, palette and pointer image. It also has separate controls for the area occupied by a layer on the screen and the point inside memory from which to read it.

## Output resolution and drawing acceleration

There are two ways to get a high-resolution desktop. A native controller can scan a large Towns page. A separate **graphics accelerator** can also keep its own display memory and accept drawing commands. Boards in the latter group include the FMT-3631 with a P9000 and later configurations with CL-GD5430 or CL-GD5434 graphics. The installed option and the active output path determine which memory supplies the monitor. A 1,024 × 768 picture on the screen alone cannot identify the device behind it.

Consider a rectangle 200 pixels wide and 100 lines high in an eight-bit image. A processor filling it directly must supply 20,000 pixel bytes. An accelerator with a solid-fill operation needs a destination, dimensions, a row pitch and a color. It still writes those 20,000 bytes locally. With a rectangle copy it also has to read the old pixels. If the destination overlaps the source at a greater address, copying from the end back toward the start can preserve the unread data. A screen that looks correct on a simple fill can still fail on a scrolling copy.

The registers below control the native extended display. The separate accelerators have their own registers. Board-specific address decoding and switching can vary, so use the positive presence check even on an equipped late desktop.

## Finding and addressing the circuit

Read I/O port `0470h` first. The presence indication is **active low**. Bit 7 clear means that the built-in controller is present. The remaining seven bits read one, so `7Fh` is the expected presence value. When bit 7 is high, leave the rest of this interface alone.

With the controller present, read `0471h` and mask the result with `1Fh`. The low five bits report the capacity in MiB. The defined range is 1 through 16. The normal MA and MX value is 1. The width of this field allows more capacity than the installed memory on these machines.

| I/O ports | Function |
| --- | --- |
| `0470h`, `0471h` | Read presence and memory capacity |
| `0472h`–`0473h` | Read or write the 16-bit display register selector |
| `0474h`–`0477h` | Read or write the selected display register, up to 32 bits |
| `0479h` | Further video feature flags, bits 7 and 6 active low |
| `047Ah`–`047Bh` | Read or write the second 16-bit selector |
| `047Ch`–`047Fh` | Data for the second selector, up to 32 bits |

A **byte lane** is one byte position within a wider transfer. With the main selector set, `0474h` accesses bits 7–0, `0475h` bits 15–8, `0476h` bits 23–16 and `0477h` bits 31–24. This explains why a controller with hundreds of registers needs only a few ports. The same data lanes serve each one.

For example, to read the stored width of page 0, write the word `0114h` to port `0472h` and read a word at `0474h`. To read the width of page 1, select `0124h` instead. These selector values are internal register numbers. An I/O read at port `0114h` would ask an entirely different device.

Both selectors can be read back. A routine that uses one of them temporarily can save and restore its value. For instance, an interrupt routine may need to move the pointer between two writes to the palette. Saving the selector protects the selected register number. It does not save the position inside a palette or a cursor data stream.

## The memory windows

The high-resolution controller can use a single combined image or two separate images. Set bit 1 of register `001h` to select the two-page organization. The following windows apply to the 1 MiB configuration.

| Physical address | Bytes available | Use |
| --- | ---: | --- |
| `80000000h`–`8007FFFFh` | 512 KiB | Standard split graphics |
| `80100000h`–`8017FFFFh` | 512 KiB | Standard combined graphics |
| `82000000h`–`8207FFFFh` | 512 KiB | High-resolution page 0 |
| `82800000h`–`8287FFFFh` | 512 KiB | High-resolution page 1 |
| `83000000h`–`830FFFFFh` | 1 MiB | High-resolution combined image with ordinary addressing |
| `C2180000h`–`C21FFFFFh` | 512 KiB | Separate read-only font store for 20-dot characters |

The page bases are 8 MiB apart, even though each page contains only 512 KiB. Adding the size of one page to the address of page 0 leads into the gap. To change to page 1 add `00800000h` to the page 0 address.

Within each selected high-resolution view the CPU can address successive pixels in increasing byte order. The different views reuse video storage. The exact correspondence of individual cells across all the standard and high-resolution windows has not been established. Use the window that agrees with the current organization when drawing or copying a picture. The permutation of four-byte groups in the standard combined view is no basis for predicting a cross-window copy here.

### When the CPU retains a copy

A **cache** lets the CPU keep recently accessed bytes close to the processor. Two windows that reach the same cell pose a problem. The CPU may remember a copy under one address while the drawing circuit or a store through a second address changes the cell. The old copy must become invalid before it can return stale data. Invalidating a whole group of these copies is called a **purge**.

On boards with the 486 video cache facility, port `05EEh` bit 7 low indicates the control is present. Bit 0 allows caching of video memory in high-speed operation. Clearing this permission purges the cache. Sprite transfer and video digitization are examples of operations that can change VRAM independently and cause a purge with video caching enabled.

Changing the access path can also cause a purge. Examples include moving from a packed window to the FM-R planes, switching between high-resolution page arrangements and switching from the standard split view to either high-resolution view. Enabling full color packing or the video-in-window function also changes how memory should be interpreted. The effect of switching between the two combined views in particular is uncertain. A single consistent view avoids relying on the effect of an unspecified transition.

## Choosing the active controller

There are three separate decisions. Which timing circuit is selected? Is it running? Which pages can produce light? Three different registers answer them.

| Register | Usual width | Function |
| --- | --- | --- |
| `000h` | Byte | Bit 0 selects high resolution at one and standard display at zero |
| `001h` | Word | Bits 7–4 select the clock, bit 1 selects two pages |
| `002h` | Byte | Normally zero. Some operating sequences use 2 after starting. Its electrical function is uncertain |
| `003h` | 32 bits | Additional control with no established role in ordinary picture generation |
| `004h` | Byte | Write 1 to run, 2 to request stop. Read bit 0 for running and bit 1 for stop in progress |
| `005h` | Word | Bits 8 and 9 show pages 0 and 1. Bit 0 selects which page is in front |
| `006h` | Status | Read bit 1 for the high-resolution vertical sync pulse |

A display can remain black with the correct controller selected and running if neither page is enabled. For page 0 alone, write `0100h` to `005h`. For both pages with page 0 in front use `0300h`. With page 1 in front use `0301h`.

A controlled change from standard operation proceeds in the following order.

1. Save the standard timing and output settings. In the standard CRTC select `1Ch` at `0440h`, clear its `START` bit and check bit 7 of the high byte at `0443h` until clear.
2. Select `000h` at `0472h` and write 1 at `0474h`. Program the clock, memory organization, global timing, layer geometry and color controls. Keep the pointer disabled during setup.
3. Choose the visible pages in `005h`. Set the packing control for the intended CPU pixel layout. Prepare the picture using the appropriate memory window.
4. Write 1 to `004h` and check for the running state. Use bit 1 of `006h` to synchronize later changes. Wait for a low sample and then a high sample to obtain a new vertical edge.

To return, disable the pointer, request a stop with 2 in `004h` and wait for the stop indication to clear and the controller to read stopped. Clear `000h` bit 0, restore the standard settings and enable the standard picture. A stop request and a stopped indication are separate events. Limit each wait using a timer in case the expected response never comes.

The circuit also accepts register programming during operation. The exact instant at which each change reaches the picture is less certain. Restrict changes of position and enlargement to blanking when a clean boundary matters. Use the high-resolution status register for this purpose. Exact phase agreement with the old `FR` bits or IRQ11 on every board has yet to be established.

## Timing in whole lines

The new circuit counts vertical intervals in **whole lines**. The earlier CRTC's half-line formulas would give the wrong answer here. Bits 7–4 of `001h` at zero select 25.175 MHz. Code 2 selects 65 MHz. Thus `0020h` chooses the faster clock with one page and `0022h` chooses it with two.

| Register | Quantity | 640 × 480 | 1,024 × 768 |
| --- | --- | --- | --- |
| `100h` | Horizontal pulse width | `0060h` | `0084h` |
| `101h` | Horizontal terminal count | `031Fh` | `052Bh` |
| `102h` | Vertical pulse width | `0002h` | `0006h` |
| `103h` | Vertical terminal count | `020Ch` | `0325h` |
| `104h` | Horizontal display start | `0090h` | `0114h` |
| `105h` | Horizontal display end | `0310h` | `0514h` |
| `106h` | Vertical display start | `0023h` | `0023h` |
| `107h` | Vertical display end | `0203h` | `0323h` |

For the larger picture the horizontal window opens at count 276 and closes at 1,300. The difference is 1,024. The first 132 clocks are sync. This leaves 144 clocks between sync and the picture and 24 at the far end of the line. At 65 MHz a line of 1,324 clocks takes 20.369 µs. The vertical pulse of six lines lasts about 122.2 µs.

The usual calculation treats both totals as final counter values. On this interpretation a complete sweep has `(HST + 1) × (VST + 1)` dot periods. The smaller picture gives `25,175,000 / (800 × 525) = 59.9405 Hz`. The larger gives `65,000,000 / (1,324 × 806) = 60.9102 Hz`. Its frame lasts 16.4176 ms.

These are calculated rates. One line makes a measurable difference. If the vertical word itself were the line count, the two rates would instead be about 60.05 and 60.99 Hz. Measuring an interval across many vertical edges distinguishes the possibilities more easily than timing a single pulse. The difference between the two calculations for 100 large frames is about 2.04 ms.

## Placing each page inside the raster

There are three rectangles to keep apart. The global timing registers define the usable raster. The page window specifies where a layer appears inside that raster. The stored rectangle defines the row pitch and the area available for panning. A **pan** moves the start of the view over a stored picture without moving the window on the monitor.

![A selected area of a stored 1024 by 512 page maps onto a 320 by 240 layer window within the active 640 by 480 raster. The memory and display origins are different.](https://raw.githubusercontent.com/wiki/drhelius/Geartowns/hardware-guide/figures/video-pan.svg)

*Figure 10.1. The blue-green marks locate the first source pixel in memory. The orange marks locate its destination. Changing just one pair of coordinates has a different visible effect from changing the other.*

The two sets of page registers are separated by `10h`. Most entries use a word. Width and height values are counts, so a width of 640 is written as `0280h`.

| Page 0 | Page 1 | Function |
| --- | --- | --- |
| `110h`, `112h` | `120h`, `122h` | Horizontal and vertical position, `HAJ` and `VAJ` |
| `111h`, `113h` | `121h`, `123h` | Window width and height |
| `114h`, `115h` | `124h`, `125h` | Stored width and height in pixels |
| `116h`, `117h` | `126h`, `127h` | First source column and row, `XOFF` and `YOFF` |
| `118h` | `128h` | Pixel format in bits 2–0, bit 8 set in standard arrangements |
| `119h` | `129h` | Horizontal enlargement minus one in the low byte, vertical minus one in the high byte |
| `11Ah` | `12Ah` | Additional byte control, usually `18h` through 16 bpp |
| `11Bh` | `12Bh` | 32-bit comparison mask |
| `11Ch` | `12Ch` | 32-bit comparison value |

For a point inside the window, count `x` and `y` from the top left of the global active raster. Divide by the enlargement factors using integer division. For a view contained within the stored rectangle the relation is straightforward.

```text
column = XOFF + (x − HAJ) / horizontal enlargement
row    = YOFF + (y − VAJ) / vertical enlargement
offset = row × pitch + floor(column × bits per pixel / 8)
```

For example, use the eight-bit page in the diagram. Set the stored width to 1,024, the window origin to `(160, 120)`, and the first stored point to `(80, 40)`. With one-to-one enlargement, screen point `(175, 131)` is 15 columns and 11 rows inside the window. It comes from `(95, 51)` and has byte offset `0CC5Fh`. Page 0 in a split layout supplies it at `8200CC5Fh`. Setting `119h` to `0101h` doubles both axes. The same destination now reads column 87 of row 45. The window size stays unchanged, so half as many source pixels fit in each direction.

### Format and the transparent color

The low three format bits tell the circuit how to divide the stream into pixels. The two comparison registers define a **color key**, a bit pattern that makes a foreground pixel yield to the layer behind it. The standard settings fit the rule `(pixel AND mask) = comparison value`. The comparison acts on the stored value before palette lookup. This is a display decision. The corresponding bytes in memory stay intact.

| Format word | Pixel | Mask | Comparison value |
| --- | --- | --- | --- |
| `0101h` | Four-bit index, low nibble first | `0000000Fh` | `00000000h` |
| `0102h` | Eight-bit index | `000000FFh` | `00000000h` |
| `0103h` | Direct green, red and blue in five bits each | `00008000h` | `00008000h` |
| `0104h` | Three eight-bit components | `00FFFFFFh` | `00000000h` |

For the direct 16-bit layer a value of `83E0h` matches the key because the single tested bit is set. The value `03E0h` fails the comparison and supplies red. In a combined single-page picture there is no second computer layer behind black pixels.

At 24 bpp the additional byte control can appear as `06h` or `24h`, and the format word can also appear as `1104h`. The separate effects of these settings are uncertain. They should be kept with their particular arrangement. The display comparison mask is independent of the packed CPU write mask at `0458h`. The effect of that older mask on all the new address windows is uncertain. Use all ones in the old mask for ordinary writes.

## Seven useful memory arrangements

| Mode | Stored rectangle | Window | CPU bits per pixel | CPU pitch | Organization |
| ---: | --- | --- | ---: | ---: | --- |
| 20 | 1,024 × 1,024 | 1,024 × 768 | 8 | 1,024 | Combined |
| 21 | 1,024 × 512 | 640 × 480 | 16 | 2,048 | Combined |
| 22 | 640 × 480 | 640 × 480 | 24 | 1,920 | Combined |
| 23 | 1,024 × 1,024 | 1,024 × 768 | 4 | 512 | Split |
| 24 | 1,024 × 512 | 640 × 480 | 8 | 1,024 | Split |
| 25 | 512 × 512 | 512 × 384 | 16 | 1,024 | Split |
| 27 | 640 × 480 | 640 × 480 | 32 | 2,560 | Combined with packing |

Mode 20 leaves 256 spare rows below a full-height picture. Mode 21 uses all 1 MiB for its stored rectangle even though only 640 of the 1,024 columns appear. Mode 23 puts a full four-bit 1,024 × 1,024 image in each of two 512 KiB pages. The two pages may also have different color depths. Standard page pairs in order of page 0 then page 1 are 23 and 23, 23 and 25, 24 and 25, 25 and 23, and 25 and 25. The 24 and 25 arrangement uses the 640 × 480 raster. The other four use the 1,024 × 768 raster.

Consider a full-size indexed diagram with a direct color detail window over it. Choose modes 23 and 25, set `001h = 0022h` and load the 65 MHz timing. Give page 0 a stored size of 1,024 × 1,024 and a window of 1,024 × 768. Use format `0101h`. Give page 1 a stored size of 512 × 512 and a window of 512 × 384. Use format `0103h`. Place its top left at `(256, 192)` to center the detail. Set `005h = 0301h`. The smaller page now has priority. Fill its unused positions with `8000h` so the surrounding diagram shows through.

### Three stored bytes and four CPU bytes

Mode 22 stores a 640 × 480 image in 900 KiB. The likely byte order at increasing memory addresses is blue, green, red. The exact order still needs a direct color measurement on the board. A pixel with equal component values cannot settle this question. A pure red pixel and a pure blue pixel can.

The CPU can write aligned 32-bit quantities efficiently, but four stored bytes per pixel would require 1,200 KiB. The full color packing control lets mode 27 present a four-byte CPU layout while using the three-byte display format. Select register `0000h` through the **second** selector at `047Ah`. Read `047Ch` and preserve the unrelated controls. Set bit 2 to enable conversion or clear it for ordinary addressing. Register zero in this second interface is distinct from the main controller selection at `0472h`.

The two pitches imply the following mapping for pixel number `n = 640 × y + x`.

```text
CPU offset in mode 27        = 4 × n
stored offset in three bytes = 3 × n
```

The next CPU pixel starts four bytes later and the next stored pixel only three bytes later. At the end of one row the offsets differ by 640 bytes. Over 480 rows the CPU view of the picture occupies `640 × 480 × 4 = 12C000h` bytes. Starting at `83000000h`, that view extends through `8312BFFFh`, beyond the ordinary window ending at `830FFFFFh`. This range follows from the pitch and height of this picture. The full extent of the hardware address decoding is uncertain.

Treat the extra byte as padding. Its read value and the handling of partial writes across pixel boundaries are uncertain. The padding cannot be used as an independent fourth color component.

The second selector also gives access to optional video circuitry. A video-in-window function can place a captured external image inside a rectangle on the computer screen. Bit 6 low at `0479h` indicates the capture interface associated with Video Card 3 and the `2000h` register group. Bit 7 low is associated with a separate `1000h` group whose full function is uncertain. A machine can use the packing control even when no optional capture board is installed.

## Loading a palette

The high-resolution palette uses the main selector. Register `130h` selects the palette. Value 0 chooses the sixteen entries of page 0, 1 those of page 1 and 2 the 256-entry palette. Wait for bit 9 of the selector's data word to clear after choosing the bank. Register `132h` holds the entry index. Register `133h` transfers the component values.

The byte order at the data port is blue at `0474h`, red at `0475h` and green at `0476h`. Leave `0477h` zero in a 32-bit write. For example, red `80h`, green `40h` and blue `20h` make a palette value of `00408020h`. Notice that the palette port and the likely three-byte picture arrangement place green and red in different positions.

The write of the green lane completes the entry and advances the palette index. A string of 32-bit writes to the same data port can therefore fill a whole bank. Another way is a word write containing blue and red at `0474h`, followed by a byte write of green at `0476h`. For a read, set the index explicitly, select `133h` and use the low 24 bits of the returned value. This avoids depending on any index advance on reads.

## A pointer independent of the picture

A **hardware cursor** is a small image inserted into the outgoing picture. Changing its coordinates leaves the stored pixels underneath intact. A text caret or mouse pointer can therefore move across an image without copying and restoring small rectangles of VRAM.

The controller has a 64 × 64 cursor with two one-bit planes. The first is a mask and the second a pattern. Each row is eight bytes, so each plane occupies 512 bytes and the complete cursor takes 1,024. The leftmost dot is bit 7 of the first byte in each row.

| Register | Meaning |
| --- | --- |
| `200h`, `201h` | X and Y of the pointer |
| `202h`, `203h` | X and Y of its hot spot inside the pattern |
| `204h`, `205h` | Background and foreground colors in the same component order as the palette |
| `206h` | Bit 0 enables the cursor |
| `208h` | Address within cursor memory |
| `209h` | Pattern data with automatic address advance |
| `20Ah` | Enlargement in the same arrangement as the page enlargement word |

Disable the cursor while loading it. Set `208h` to zero, select `209h` and issue byte writes at `0474h`. Send the entire mask first and the entire pattern second. To use a 16 × 16 image, supply its two meaningful bytes at the start of each of the first sixteen rows of each plane. Pad all remaining mask bytes with `FFh` and all remaining pattern bytes with zero. This includes the six unused bytes on each short row.

| Mask | Pattern | Expected result |
| ---: | ---: | --- |
| 0 | 0 | Background cursor color |
| 0 | 1 | Foreground cursor color |
| 1 | 0 | Picture beneath the cursor |
| 1 | 1 | Likely complement of the underlying picture, still uncertain on the physical circuit |

The **hot spot** is the point of the pattern that should land on the requested position. For an arrow it can be the tip, while a crosshair uses the center. With the pointer at `(320, 240)`, a hot spot of `(15, 16)` and unit enlargement, the pattern begins at `(305, 224)`. The pixels before the hot spot remain part of the cursor.

For a pointer that follows a panned page, first subtract the page's starting column and row from the point in the stored picture. Account for the location of the window inside the raster and give `20Ah` the same enlargement as the page. At the left or top edge, a pointer coordinate of zero and a hot spot inside the pattern can place part of the image beyond the visible area. Disable the cursor when its whole image lies outside the window or when the associated page is hidden.

The cursor illustrates the separation of the display functions. The timing counters choose a place on the raster. Page windows select stored pixels. The key decides which layer contributes its color. The pointer can still replace the final dot without changing either page. Each decision has a separate register, and each can be understood by following one point from memory to the monitor.

---

[← Drawing sprites into video RAM](FM-Towns-Hardware-Guide-09) · [Guide contents](FM-Towns-Hardware-Guide) · [FM synthesis →](FM-Towns-Hardware-Guide-11)
