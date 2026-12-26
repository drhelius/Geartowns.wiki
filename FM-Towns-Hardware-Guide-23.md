# 23. One turn over the coast

Return to the aircraft in Chapter 1. Its engine is running, the coastline fills the screen and the pilot presses Right. We can now predict the earliest picture that can show the turn, where the changed pixels will appear in memory and how much new scenery the drive can supply before the next field.

Use a 16 MHz Marty 2 with 2 MiB of main RAM. The display is already running. A loop in wave RAM makes the engine sound. The optical drive is reading ahead along a data track. The example uses representative timings from the earlier chapters. It describes a possible arrangement of the hardware, with comfortable margins where a measured time can vary.

## Give the two layers different jobs

Set up the two compatible 15 kHz timings from Chapter 9. Mode 9 on layer 0 gives the coast a 360 × 240 window into a 512 × 256 direct color picture. Mode 7 on layer 1 gives the sprites a 256 × 240 window into one half of a 256 × 512 direct color page. Put layer 1 in front. Center the narrower window horizontally, leaving `(360 − 256) / 2 = 52` background pixels on either side. Both layers hold a source pixel for four dot clocks, so the horizontal opening positions differ by 208 clocks. For a background opening at `0129h`, use `HDS1 = HAJ1 = 01F9h` and `HDE1 = 05F9h`. Moving the left edge without the fetch origin would cut off the first 52 sprite columns.

A point at sprite coordinates `(120, 110)` now lies at background screen coordinates `(172, 110)`, assuming vertically aligned windows and no further offsets. Moving the background's fetch address changes the landscape beneath the point. It does not change the point's position on the tube. Changing the sprite window moves the whole group of objects. Changing one sprite record moves only the plane.

The first video bank uses `512 × 256 × 2 = 262,144` bytes, exactly one bank. The 360 visible pixels occupy only 720 of the 1,024 bytes in a row. The second bank uses `256 × 512 × 2` bytes, exactly the same capacity. Set both pairs of sprite clear rows to transparent `8000h` and ensure the video write mask permits all bits. A black clear word `0000h` would cover the coast with opaque black.

### Put the plane in pattern memory

Use a four-bit image in pattern slot 128. On the SX map its first byte is `C04000h`. Put the color table at `C02000h`, table number 256. Select entry zero for empty sky in the pattern. The drawing circuit skips those pixels so that the transparent clear words survive. Assign a dark outline to index 1 and white to index 2. A pair of adjacent indices 1 and 2, left to right, packs into `21h`.

Suppose the first two visible points of source row zero are the outline at columns 7 and 8. Byte 3 contains `10h` and byte 4 contains `01h`. The empty left and right nibbles do not touch the destination. A record for the plane has the words `0078h 006Eh 0080h 8100h`. The first two words give the origin, the third selects the pattern and the last selects indexed drawing with table 256. Set global displacement to zero.

For these coordinates the first outline point reaches column 127, row 110. Its offset from the current work half is `110 × 512 + 127 × 2 = DCFEh`. If the drawing half is zero, the word is at `A4DCFEh`. On the next pass it can be at `A6DCFEh`. The same point appears at column 179 in the wider background window. The three numbers 7, 127 and 179 all describe this pixel, in pattern, layer and screen coordinates.

## A schedule that survives a busy field

Allow 128 records for the aircraft and nearby objects. Start the list at `1024 − 128 = 896`, so the first record is at `C01C00h`. Set register 0 to `80h` and register 1 to `83h`. These supply the low eight and high two bits of `380h` and enable the sequencer. An ordinary light-load drawing pass takes approximately

`60.5 µs + 128 × 68.636 µs = 8,845.9 µs`.

With about 16,683 µs per field this leaves roughly 7,837 µs between the end of one pass and the next possible start. This is a useful time to replace sprite records. The CPU can calculate their new values in main RAM while the old list is still in use.

![Three consecutive fields showing the drawing half, visible half, list edit, incoming disc sectors and repeated sound](https://raw.githubusercontent.com/wiki/drhelius/Geartowns/hardware-guide/figures/schedule.svg)

*Figure 23.1. The diagram assumes uninterrupted sequential disc delivery and a window for editing the list after BUSY falls. Each sector mark means that 2 KiB is ready for transfer. The visible picture changes one exchange after the drawing pass that uses the new coordinates.*

1. **At zero**, vertical sync starts a pass using the old coordinates. The display shows the previously completed half.
2. **At 10 ms**, the program samples the pad with both trigger lines released and COM low. Suppose the low six bits read `37h`. Inverting and masking with `3Fh` gives `08h`, Right. The program advances X by two and selects a banking pattern already in pattern RAM.
3. **Before 16.683 ms**, the program checks that the drawing pass has ended and that time remains before the next start. It copies the changed words. A late program can leave the old list intact for one more pass.
4. **At 16.683 ms**, the old result becomes visible. The drawing engine begins the first pass with the new coordinates. Under the assumed load it finishes at about 25.529 ms.
5. **At 33.366 ms**, the new result becomes the display half. The plane itself appears later, when the sweep reaches row 110.

The time from the pad sample until that last exchange is about 23.37 ms. At 15.734 kHz another 110 complete lines take about 6.99 ms after the window opens. There is also the time from vertical sync to the opening of the window and the horizontal time to reach the plane. Reporting just the interrupt interval as the input delay would miss most of the path.

At this speed a two-pixel step per field gives about 120 pixels per second. With a 256-record list the estimated pass exceeds one field. An update made once per exchange would then give about 60 pixels per second. To keep motion speed independent of drawing load, accumulate distance from elapsed time and present the most recent complete position. This preserves speed at the cost of larger jumps between pictures.

## Keep the engine independent of the picture

Use 128 consecutive sample bytes starting at wave address `2000h`, followed by a loop marker at `2080h`. Set the start page to `20h` and the loop address to `2000h`. With an address step of `0800h` the circuit consumes one byte every 48 µs. A complete repeat takes `128 × 48 = 6,144 µs`. If the waveform contains one cycle the repetition frequency is about 162.76 Hz.

One display field contains about 2.715 repeats. The sound therefore reaches a different phase at each vertical sync. Triggering it again for every picture could cause an abrupt step each time. Let the address generator run and vary its step or level as the turn develops. Keep the samples clear of the reserved `FFh` value. If speed increases beyond one byte per sample, provide enough repeated marker bytes to catch every possible landing address.

An engine sound that continues while the display repeats a frame tells us something useful. The sample clock and output path are still alive. It does not establish that the main program is still updating the scene. The repeating sound needs no further CPU writes.

## How fast can the coastline move?

A single-speed CD supplies 153,600 Mode 1 bytes per second in a sustained sequential read. At 59.94 fields per second that is about 2,563 bytes per field on average. A new 360 × 240 direct color picture every field would consume about 10.36 million bytes per second. Storing all that material on a large disc does not make it available quickly enough.

Suppose the scenery scrolls horizontally by two pixels per field. Reuse the stored rows and replace only the two columns that will come into view. At 240 rows and two bytes per pixel the new data occupy `2 × 240 × 2 = 960` bytes per field, about 57.5 kB/s. The drive can sustain this rate if the data are arranged for sequential reading. Use channel 3 DMA. The roughly 3.97 ms transfer of a sector on the Marty 2 fits inside the 13.33 ms arrival period. A 17.1 ms CPU copy would eventually fall behind. The program still has to place the columns into the right rows and manage wrap, with the write traffic competing for video memory.

There are 152 extra columns outside the 360-pixel window. At two columns per field a completely prepared strip represents 76 fields, about 1.27 seconds of travel. If the strip is centered, only 76 columns or 0.63 seconds lie ahead in either direction. A long seek can exceed either margin. A 128 KiB queue in main RAM holds a further 2.28 seconds of these column data when full. This is a reason to use both forms of buffering. At full sequential speed an empty queue would fill in about 1.36 seconds even while the scene consumes data. Issue bounded reads as space opens. Hidden columns are already in display order. Main RAM can absorb a much longer interruption in disc service.

Only the background address should wrap with the scenery. If the frame step is measured in groups of four bytes, a two-pixel shift in this direct color mode advances the initial address by one group. Starting at row zero with `LO0 = 0100h`, keep `CEN0 = 0` so that hardware fetches wrap inside the row. For the next picture compute `FA0 = (FA0 + 1) mod 256`. Simply increasing `00FFh` to `0100h` in software would move the start down one row. A diagonal tear at the wrap point suggests an address or pitch error even when every individual color is correct.

## Reading the symptoms

| Observation | First distinction to make |
|---|---|
| A black rectangle replaces part of the coast | Inspect the bit-15 transparency of both clear patterns and the priority of the two layers. |
| A defect appears on alternating exchanges | Compare the same offset in the two work halves. Check their clear rows separately. |
| The plane moves in two pieces | Check whether the active pattern or color table changed during drawing. For objects using OFFS, also check when the global offset changed. |
| The pad has changed, the list has changed, but the plane has not | Identify which pass first used the record and which exchange first displayed that pass. |
| The same strip of coast repeats while the plane keeps moving | Check the disc queue, sector completion and incoming column destination before changing display timing. |
| The engine clicks once per field | Look for a restart or waveform discontinuity synchronized to the picture. |
| A controller interrupt immediately repeats | Find the asserted source before sending another EOI. A shared IRQ can have more than one cause. |

The pilot's turn began as a switch closure and ended as a timed change in three analog levels. Along the way a port held a state, a program chose a coordinate, a sequencer turned a pattern into words, a page exchange selected those words and a raster counter decided when to show them. The disc and the sound generator kept their own time throughout. That is the answer to the opening question. Between two pictures the CPU may need to change only a few words, provided it changes them before the right circuit comes looking for them.

---

[← From power-on to the first program](FM-Towns-Hardware-Guide-22) · [Guide contents](FM-Towns-Hardware-Guide) · [Connector reference →](FM-Towns-Hardware-Guide-Appendix-A)
