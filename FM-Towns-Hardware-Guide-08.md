# 8. From video memory to color

Write the byte `21h` into video memory. It can put two different colors side by side, select color number 33, or supply half the information for one pixel. Which picture appears depends on how the controller groups the bits. Even after it has a color, the output circuit must still decide which layer to show.

Follow a pixel through the machine in three steps. Find the byte in memory, interpret its bits, then decide whether this layer wins at this point on the raster.

## One memory with two address orders

The original display has 512 KiB of **dual-port** video RAM. A random access port lets the processor select addresses in any order. A serial port delivers an ordered stream to the display. Data moves into the serial side in groups, leaving the memory array free for many other accesses while the display shifts the group out. Loading the next group still takes memory time. This matters when another circuit is busy drawing into the same RAM.

The standard display path can collect eight bytes at a time. Think of the memory as two 256 KiB banks, A and B, each supplying four of those bytes. The processor has two ways to number them.

| Address order | 32-bit physical address range | 24-bit physical address range |
| --- | --- | --- |
| Split, bank A followed by bank B | `80000000h`–`8007FFFFh` | `00A00000h`–`00A7FFFFh` |
| Combined, groups of four bytes alternating A and B | `80100000h`–`8017FFFFh` | `00B00000h`–`00B7FFFFh` |

![The first sixteen bytes of the combined window alternate between the first two four-byte groups of bank A and the first two of bank B.](https://raw.githubusercontent.com/wiki/drhelius/Geartowns/hardware-guide/figures/video-banks.svg)

*Figure 8.1. The address decoder changes the order in which the CPU sees the bytes. A write through either window changes what the other window reads.*

Take a byte offset within the combined window. Its lowest two bits select a byte in a group of four. Bit 2 selects the bank. Bits 18–3 select the group inside that bank. In the split window the bank choice moves up to bit 18. The intervening bits shift down one position.

For the address calculations in this chapter, divide whole numbers and keep the whole part of the quotient. This rounding down is called the **floor**. The operation `mod` gives the remainder. For example, 13 divided by 4 gives a whole part of 3, and `13 mod 4` is 1.

```text
group          = combined offset / 8             drop the remainder
bank           = (combined offset / 4) mod 2     0 for A, 1 for B
byte in group  = combined offset mod 4
split offset   = bank × 262144 + group × 4 + byte in group
```

For example, combined offset `0000Dh` is byte 1 of the second group from bank B. It appears at split offset `40005h`. On a machine with a 32-bit address bus, `8010000Dh` and `80040005h` therefore reach the same cell. The inverse operation takes the group number inside one bank, doubles it and adds the bank number to get the combined four-byte group number.

A **page** is an area of memory large enough to hold a picture. A **layer** is a stream of pixels the output circuit can display. The distinction matters when the picture occupies only half a bank. One layer can then switch between two pages. It still supplies only one pixel at any instant.

- In combined mode the one layer uses all 512 KiB.
- In split mode layer 0 reads bank A and layer 1 reads bank B. Each has 256 KiB.
- For smaller pictures each bank divides again. The four page offsets in split order are `00000h`, `20000h`, `40000h` and `60000h`. Layer 0 can select either of the first pair and layer 1 either of the second pair.

## Counting pixels and bytes

**Packed pixels** put all the bits of one pixel next to one another. The number of bits per pixel is often written bpp. In an **indexed** picture the pixel is an address into a small color memory called a palette. In a **direct color** picture the pixel itself contains the component levels.

| Format | One byte or word in memory | Pixels in a 32-bit write |
| --- | --- | ---: |
| 4 bpp | Low four bits first, high four bits second | 8 |
| 8 bpp | One byte per palette index | 4 |
| 16 bpp | Low byte then high byte of a color word | 2 |

A four-bit quantity is a **nibble**. Writing `76543210h` as a 32-bit number puts bytes `10h`, `32h`, `54h`, `76h` at successive addresses because the processor is little-endian. In the four-bit format the pixels from left to right are therefore 0 through 7 in order. With eight-bit pixels the same store produces indices 16, 50, 84 and 118.

A direct color word divides into four fields. Bits 14–10 hold green, bits 9–5 red and bits 4–0 blue. Each component has 32 levels. Their product gives 32,768 colors. Bit 15 controls whether the output can show a layer behind this pixel.

```text
bit         15    14       10  9         5  4         0
            T     G G G G G    R R R R R    B B B B B

color word = T × 32768 + green × 1024 + red × 32 + blue
```

With `T = 0`, full blue is `001Fh`, full red is `03E0h`, full green is `7C00h` and white is `7FFFh`. In a foreground layer `0000h` gives solid black, while `8000h` lets the background show. A high bit of one has a very different effect from one more bit of brightness.

### The row step

The **pitch** is the number of bytes between the beginnings of neighboring stored rows. Calculate it from the stored width, even if the display window is narrower. A **virtual screen** is the whole stored rectangle through which that window can move.

| Stored rectangle | Format | Pitch in bytes | Used per picture | Address order |
| --- | ---: | ---: | ---: | --- |
| 640 × 400 | 4 bpp | 320 | 125 KiB | Split |
| 1,024 × 512 | 4 bpp | 512 | 256 KiB | Split |
| 256 × 512 | 16 bpp | 512 | 256 KiB | Split |
| 512 × 256 | 16 bpp | 1,024 | 256 KiB | Split |
| 1,024 × 512 | 8 bpp | 1,024 | 512 KiB | Combined |
| 512 × 512 | 16 bpp | 1,024 | 512 KiB | Combined |

For the 640 × 400 layout, 400 rows use `1F400h` bytes. A page is `20000h` bytes long. This leaves `0C00h`, or 3 KiB, between the end of one image and the base of the next. A copy of the active picture and a copy of the whole page differ by these 3 KiB.

For a point at column `x` and row `y`, both counted from zero, start at the page base and add `y × pitch`. Then add `x / 2` rounded down at 4 bpp, `x` at 8 bpp or `2 × x` at 16 bpp. At 4 bpp use the low nibble for even columns and the high nibble for odd columns.

Consider column 37 of row 12 in a 1,024-pixel four-bit picture in bank B. The row starts at `80040000h + 12 × 512 = 80041800h`. Column 37 shares byte 18 with column 36, so its address is `80041812h`. Changing that byte from `53h` to `A3h` changes the index at column 37 from 5 to 10 and preserves column 36.

### Writing only selected bits

The packed memory interface has a 32-bit **write mask**. A one permits a bit to change. A zero keeps the old bit in the cell. The mask repeats at each four-byte boundary. A byte store uses the eight mask bits selected by the low two address bits, even when the instruction supplies only one byte.

| Port | Function |
| --- | --- |
| `0458h` | Select `00h` for the low mask word or `01h` for the high word |
| `045Ah` | Low byte of selected word, or read or write both bytes as a word |
| `045Bh` | High byte of selected word |

For each selected bit the operation is equivalent to the following Boolean expression, with the complement limited to the width of the store.

```text
result = (old AND complement of mask) OR (incoming AND mask)
```

To perform the preceding nibble change without reading the old byte, set both mask words to `F0F0h` and store `A0h` at `80041812h`. This mask affects every high nibble, so restore the previous words afterward. With both words set to `FFFFh` every bit passes.

Other uses follow from the same wiring. A mask of `80008000h` changes only transparency in two direct color pixels. A mask of `03E003E0h` changes only their red components. Separate controls handle the compatibility planes described later.

## Choosing a display arrangement

The 18 original mode numbers name combinations of geometry, bit depth and timing. A number describes a layer. In a two-layer arrangement the two choices also have to agree on the raster. The CRTC receives a set of register values for the combination.

In the table, the scan column gives the approximate line frequency in kHz for a computer with internal sync. The two numbers in the repeat column give dot clocks per pixel and displayed lines per stored row within one field. On the television timings, 480-row pictures use alternating memory rows in the two fields. The 240-row choices can use the same picture in successive fields.

| Mode | Stored pixels | Picture pixels | Bits | Scan | Repeat | Compatible mode on other layer |
| ---: | --- | --- | ---: | ---: | --- | --- |
| 1 | 640 × 400 | 640 × 400 | 4 | 24 | 1 × 1 | 1, or 4 for FM-R text |
| 2 | 640 × 400 | 640 × 200 | 4 | 24 | 1 × 2 | 2 |
| 3 | 1,024 × 512 | 640 × 480 | 4 | 31 | 1 × 1 | 3, 5, 10 |
| 4 | 1,024 × 512 | 640 × 400 | 4 | 24 | 1 × 1 | 4, 6, or 1 for FM-R graphics |
| 5 | 256 × 512 | 256 × 256 | 16 | 31 | 1 × 1 | 3, 5, 10 |
| 6 | 256 × 512 | 256 × 256 | 16 | 24 | 1 × 1 | 4, 6 |
| 7 | 256 × 512 | 256 × 240 | 16 | 15 | 4 × 1 | 7, 9 |
| 8 | 256 × 512 | 256 × 240 | 16 | 15 | 4 × 1 | 8, 11 |
| 9 | 512 × 256 | 360 × 240 | 16 | 15 | 4 × 1 | 7, 9 |
| 10 | 512 × 256 | 320 × 240 | 16 | 31 | 1 × 1 | 3, 5, 10 |
| 11 | 512 × 256 | 320 × 240 | 16 | 15 | 4 × 1 | 8, 11 |
| 12 | 1,024 × 512 | 640 × 480 | 8 | 31 | 1 × 1 | Single layer |
| 13 | 1,024 × 512 | 640 × 400 | 8 | 24 | 1 × 1 | Single layer |
| 14 | 1,024 × 512 | 720 × 480 | 8 | 15 | 2 × 1 | Single layer |
| 15 | 512 × 512 | 320 × 480 | 16 | 31 | 2 × 1 | Single layer |
| 16 | 512 × 512 | 320 × 480 | 16 | 15 | 4 × 1 | Single layer |
| 17 | 512 × 512 | 512 × 480 | 16 | 31 | 1 × 1 | Single layer |
| 18 | 512 × 512 | 512 × 480 | 16 | 15 | 2 × 1 | Single layer |

Modes 7 and 8 have the same dimensions. Their clocks explain why both exist. Mode 7 fits the 28.63636 MHz timing of mode 9, while mode 8 fits the 24.54545 MHz timing of mode 11. A 256-pixel row lasts 1,024 clocks in either case. Its duration on the cable is about 35.76 µs in the first case and 41.72 µs in the second.

A monitor set for **underscan** leaves a border around the picture. A television commonly uses **overscan**, which puts the outer edges beyond the visible face of the tube. For a planning estimate, losing five percent at each edge of a 320 × 240 picture leaves about 288 × 216 visible. The exact crop belongs to the display. The missing outer pixels still take up memory and scan time.

## Scrolling by changing addresses

The starting address moves in units set by the memory organization. One increment of `FA` moves eight four-bit pixels or two direct color pixels in split mode. In combined mode it moves eight indexed bytes or four direct color pixels. For a smaller step start the fetch a few clocks earlier with `HAJ`.

Suppose a four-bit picture must move left by 19 pixels at double horizontal size. Increase `FA` by two for the first 16 pixels. Start fetching six clocks before `HDS` for the last three. The first visible pixel is then the old pixel 19. Leave `HDS` and `HDE` alone so that the window itself stays in place.

The carry controls in `CR0` determine how the address advances along the line. An ordinary binary counter changes from `00FFh` to `0100h` when incremented. With carry disabled it goes from `00FFh` to `0000h`, or from `12FFh` to `1200h`. Only the low eight bits turn over during horizontal advance. The next line is still calculated from its own starting address and `LO`.

The wrap distance is 256 address units. That means 1 KiB in split mode or 2 KiB in combined mode. Two examples show why the distinction matters.

- A 512 × 256 direct color layer has `LO = 0100h`. One stored row occupies one entire wrap interval. Start at column 480 and draw 64 pixels. The first 32 come from columns 480–511 and the next 32 from columns 0–31 of the same row. The display can cross either edge of the virtual screen and continue at the opposite edge.
- A 1,024 × 512 four-bit layer has `LO = 0080h`. Two rows share the interval. Start at column 512 and draw 640 pixels. The last 128 pixels of the first displayed row come from the beginning of stored row 1. The last 128 of the next row come from row 0. For the next pair the order is 3 then 2. Carry enabled would continue into rows 1, 2, 3 and 4.

For layouts that share an interval, keep the full width of the moving window inside the stored row when a continuous image is required. Vertical movement can still wrap around the end of the bank. The 320-byte pitch of mode 1 does not divide the wrap interval evenly. Its ordinary timing enables carry and uses fixed picture pages.

## From indices to light

The final output stage uses a **digital-to-analog converter** to turn each component number into a voltage. In indexed modes the numbers first pass through a palette. Changing one palette entry can change thousands of pixels without any write to VRAM. Direct color bypasses this lookup.

The video output controller has a byte selector at `0448h` and byte data at `044Ah`. Register `00h` sets the format. Bit 4 selects split operation when one. Bits 3–2 describe layer 1 and bits 1–0 describe layer 0. Leave bits 7–5 zero.

| Arrangement | Output register `00h` | CRTC `CR0` low nibble |
| --- | --- | --- |
| Combined, 256 indices | `0Ah` | `0Fh` |
| Combined, direct color | `0Fh` | `0Ah` |
| Split, both four-bit | `15h` | `0Fh` |
| Split, layer 0 direct and layer 1 four-bit | `17h` | `0Dh` |
| Split, layer 0 four-bit and layer 1 direct | `1Dh` | `07h` |
| Split, both direct | `1Fh` | `05h` |

For split operation an output field of `01` selects four-bit data and `11` selects direct color. Codes `00` and `10` turn that layer off. In combined operation the off encodings are `00h` and `05h`. Keep the output setting consistent with the CRTC setting. They describe the same picture to two separate circuits.

Register `01h` selects the palette to program and the order in which the circuit combines the layers.

| Bits | Function |
| --- | --- |
| 5–4 | `00` selects layer 0's 16 entries, `10` layer 1's 16 entries, `01` or `11` the 256-entry bank |
| 3 | `YS`, zero allows switching to external video and one suppresses it in ordinary operation |
| 2 | `YM`, one reduces the luminance of the external picture |
| 0 | Priority, zero puts layer 0 in front and one puts layer 1 in front |

Keep the other bits zero. Preserve the priority and external video controls when changing the palette selection. Selecting layer 1's palette for a write leaves the palette attached to layer 0 in use for layer 0.

Write the entry number at `FD90h`, then blue at `FD92h`, red at `FD94h` and green at `FD96h`. These registers are byte-wide and spaced two ports apart. For 16 entries use index bits 3–0 and component bits 7–4. Write the unused low component bits as zero. Each component has 16 settings, giving 4,096 possible colors. For 256 entries all eight bits of the index and of each component count, giving 16,777,216 possible colors.

For example, put layer 1 in front and leave external video switching disabled. Select output register `01h` and write `29h`. Write `05h` to `FD90h`, then `20h`, `F0h`, `80h` to the blue, red and green ports respectively. Wherever a foreground pixel has index 5 the three component levels will now be red 15, green 8 and blue 2.

### Priority and the output gates

At each position the front layer supplies the result unless it is missing or transparent. Index zero in the front layer passes the layer behind it. In direct color, bit 15 set does the same. In the absence of an external picture the rear layer can itself display its zero entry. Two four-bit layers can consequently show 15 distinct foreground colors over 16 background colors, for a maximum of 31. With external mixing, zero in an indexed picture or the control bit in a direct picture can also admit the video behind the computer picture.

For a simple example, put indices 2, 0, 0, 3 in front of indices 5, 6, 7, 8. The output takes foreground 2, background 6, background 7 and foreground 3, in that order. If the rear layer also used index 2, its color could be entirely different because each layer has its own palette.

A final write to `FDA0h` gates the output. Bits 3 and 2 enable layer 0 and bits 1 and 0 enable layer 1. Either bit in a pair suffices. The two choices in each pair come from older color and green monitor controls. The Towns shows the same colors with either. Set bits 7–4 to zero. In split operation `0Fh` passes both layers. Combined operation normally uses `04h`, `08h` or `0Ch`. Zero blanks the picture. The gate can hide data while the display circuit continues to fetch it.

### A palette write in the middle of a line

Suppose an entire field consists of index 1. Start with blue at full intensity and both other components at zero. During a line, turn red up fully and then green. The left part of the line is blue. Between the two writes the circuit supplies blue plus red, which is magenta. After the green write it supplies white. The number 1 remains unchanged throughout VRAM.

On a Marty 2 the three colors appeared along one scan line. The separate component writes reached the picture at different horizontal positions. With two clocks per displayed pixel at 28.63636 MHz, a delay of 4 µs spans about 57 pixels. To make many changes together, begin in blanking and budget for the complete series of port writes.

Changing the layer priority, pixel format, output enables or FM-R display plane selection on the same machine produced a boundary between whole lines. None of those changes split a line into two visible parts. This observation limits what we can infer about the rest of the output circuit from the fast response of the palette.

## The FM-R graphics window

Older FM-R graphics use a **bit plane**, a memory image containing just one bit of each pixel. Four planes at the same position supply the four bits of the color index. The compatibility circuit translates this layout into the packed pixels of bank A. Existing software can work with an entire row of blue bits at a time.

With the low graphics window selected by clearing bit 7 of `0404h`, addresses `000C0000h`–`000C7FFFh` give a 32 KiB plane aperture. A byte covers eight consecutive pixels. A 640-pixel line therefore takes 80 bytes and 400 lines take 32,000 bytes. Each of the two graphics pages fits four planes into one 128 KiB half of bank A.

| Memory address | Operation |
| --- | --- |
| `000CFF80h` | Compatibility MIX control. Bit 5 holds the low cursor position bit, bit 3 selects 40 columns at zero and 80 at one |
| `000CFF81h` | Bits 7–6 select a read plane. Bits 3–0 enable simultaneous writes to individual planes |
| `000CFF82h` | Display mask and page. Bit 6 must be one, bits 7 and 3 zero. Bit 5 passes intensity, bit 4 selects the page and bits 2–0 pass green, red and blue |
| `000CFF83h` | Bit 4 selects the page seen through the CPU aperture |
| `000CFF84h` | Bit 7 is the unused light-pen request and reads zero |
| `000CFF86h` | Bit 7 low for horizontal sync, bit 2 high for vertical sync, bit 4 high |
| `000CFFA0h` | Bit 7 reports the absent logical operation circuit as idle |

Plane 0 is blue, plane 1 red, plane 2 green and plane 3 intensity. Write zeros in unused fields. Read settings `00` through `11` in bits 7–6 of `000CFF81h` select these planes in order. On a write, each enabled plane takes the incoming pattern, including its zero bits. Disabled planes retain their old values. An offset `p` in the plane aperture corresponds to four packed bytes beginning at `4 × p` in the selected page.

Set `000CFF81h` to `42h` to read red and permit writes only to red. Write `80h` at the beginning of a blank page. The high bit of the plane byte marks the leftmost of the eight dots. Its red bit goes into the low nibble of the first packed byte. The four packed bytes now read `02h`, `00h`, `00h`, `00h`. A plane read gives back `80h`. The first plane bit in display order is the high bit of the byte. The first packed pixel is the low nibble. A copy between the two layouts must account for both orders.

Write `67h` to `000CFF82h` to show all four bits of page 0 or `77h` for page 1. Software may draw on the hidden page using `000CFF83h`, then change the displayed page in blanking. The two selectors are independent. In split order the display selection changes the bank A position by `20000h` bytes within that bank. A combined image can therefore break into alternating four-byte groups if this selector is left set. Only groups supplied by bank A move. Clear the page selection when leaving compatibility graphics, especially before selecting a fixed sprite page.

The eight ports `FD98h`–`FD9Fh` retain the low four bits of an FM-R digital color assignment. Writing any of them sets bit 7 at `044Ch`. Reading `044Ch` clears the flag. A compatibility routine reads the assignments and programs the analog palette accordingly. The registers alone leave the analog levels unchanged. A routine polling sprite activity at the same port must also save any palette change it observes.

## Characters as pictures

A **glyph** is the dot pattern of a character. A **character generator** is the store and addressing circuit used to obtain this pattern. The Japanese character set includes kana, signs for syllables, and Kanji, characters that typically stand for words or parts of words. The FM-R text arrangement gives layer 0 a 640 × 400 graphics page and places text drawn in layer 1 above it. The MIX control alone does not fetch and draw characters. The processor converts glyph rows into graphics pixels. At eight dots by sixteen lines per cell, 640 × 400 gives 80 columns by 25 rows.

The low text windows share memory with sprite data. Character RAM occupies `000C8000h`–`000C8FFFh`. Leave `000C9000h`–`000C9FFFh` reserved. With bit 0 of `000CFF99h` clear, Kanji RAM is at `000CA000h`–`000CAFFFh`. Port `05C8h` bit 7 records a write to text memory and clears on reading. The flag says that content changed. It gives no character address and counts no individual writes.

**ANK** stands for alphabet, numerals and kana. Set bit 0 of `000CFF99h` to expose the ANK character generator for reading. At `000CA000h`–`000CA7FFh` each of 256 characters takes eight bytes for an 8 × 8 image. At `000CB000h`–`000CBFFFh` each takes sixteen bytes for an 8 × 16 image. The address of a row is the window base plus the character number times the height plus the row number. For code `41h` in the taller font, the first row is at `000CB410h`.

### Reading a 16 × 16 character

The Japanese Industrial Standards (JIS) character set assigns a two-byte position to a character. Supply the JIS row and cell codes here. A stored text encoding such as Shift-JIS requires conversion to those codes first. The Kanji generator supplies two bytes per glyph row, the left eight dots first. Within each byte the high bit is at the left.

1. Write the high JIS byte to `000CFF94h`. A read of bit 7 there indicates presence of the second level of Kanji.
2. Write the low JIS byte to `000CFF95h`. This resets the row counter to zero.
3. Read the left byte from `000CFF96h`. Read the right byte from `000CFF97h`. The latter access advances the row counter.
4. Repeat the read pair for all sixteen rows. The four-bit row count returns to zero.

For example, if the bytes are `81h` and `42h`, the lit columns of that row are 0, 7, 9 and 14. A word load on the little-endian CPU places `81h` in the low byte. To treat bit 15 as the left edge in a numeric word, assemble `8142h` explicitly. A read one byte beyond the pair reaches `000CFF98h`, which turns on the buzzer. A write there turns it off.

For the ordinary 256 KiB font ROM the processor can also use its direct mapping at `C2100000h`, or `00F00000h` on a 24-bit bus. The Kanji are arranged in rectangular groups. For the main JIS rows beginning at `30h`, let `H` and `L` be the high and low JIS bytes. Use integer arithmetic.

```text
block = 3 × ((H − 30h) / 16) + ((L − 20h) / 32)
glyph = 0400h + 512 × block + 32 × (H mod 16) + (L mod 32)
byte offset of left half of row r = (glyph mod 8192) × 32 + 2 × r
```

Thus `3021h` selects glyph `0401h`, beginning at byte offset `08020h`. The ROM has room for 8,192 groups of 32 bytes, so only the low 13 bits of the glyph number reach the ROM. For example, `737Eh` gives an intermediate number of `207Eh`. Its low 13 bits are `007Eh`, placing the first row at offset `00FC0h`.

For the earlier symbol rows `21h`–`27h`, calculate `(L − 20h) / 32` and exchange block numbers 1 and 2. The glyph number is then `256 × block + 32 × (H mod 8) + (L mod 32)`. These calculations describe the arrangement of assigned characters. Gaps in the character set do not guarantee useful glyphs.

### Reading back the controls

On later boards bit 6 of `0024h` reads zero when extended CRT readback is present. Enable it by writing `01h` to `FDA4h`. The reset setting is zero. With the feature enabled, the low nibble of `FDA2h` gives the enables last written to `FDA0h`, while `000CFF88h` returns the display settings written to `000CFF82h`. Bit 0 at `000CFF99h` reports the font selection. Addresses `000CFF9Ch` and `000CFF9Dh` return the two JIS code bytes. Bits 3–0 of `000CFF9Eh` allow reading and setting the row counter. An interrupt routine can now save its place even in the middle of a glyph.

## Combining the computer picture with television

The optional video card adds a picture behind the computer layers. **Composite video** carries brightness, color and timing on one signal. The card separates the timing and converts the input to red, green and blue. It can mix that picture with the computer output, or sample the three levels and store numbers in VRAM. This second process is **digitization**. It uses five bits per component and the direct color word arrangement.

The computer's red, green and blue (RGB) connector carries the computer picture. The card has a separate RGB output for the combined result and a composite output. Computer and external pictures need matching sweeps to avoid sliding against each other. When mixing, the external signal supplies sync. With computer output alone the card can follow computer sync. Use the 15.73 kHz family for composite conversion. At computer monitor rates of 24 or 31 kHz the composite output can be a plain blue field.

The card controls span both display chips. In the CRTC, `CR0` bit 14 selects external sync. Bits 6 and 7 choose digitization for layers 0 and 1 respectively. On the low byte of `FR`, bit 0 enables the subcarrier, bit 1 enables the card, bit 2 enables its sync generator and bit 3 reduces the computer levels to let video show through. If external sync is selected with the generator off and no input is present, the computer can fall back to internal timing.

A **one-shot** is a circuit that produces a pulse of controlled duration when triggered. The external sync separator uses one to distinguish timing events. In `CR2`, bits 8–0 set the duration in CRTC clocks. Bit 15 at zero permits a new trigger to restart the interval and one prevents retriggering. The standard widths all give about 16 µs. Horizontal alignment is roughly 3.5 µs. Vertical alignment `EVAJ` normally takes `VST1 + 1`.

| Dot clock | `EHAJ` | `CR2` width |
| --- | --- | --- |
| 28.63636 MHz | `0064h` | `01CAh` |
| 24.54545 MHz | `0056h` | `0188h` |
| 25.175 MHz | `0058h` | `0192h` |
| 21.0525 MHz | `004Ah` | `0150h` |

For an overlay, modes 9, 11, 14 and 18 provide standard timings. Enable the card and external sync, leave the relevant digitize bits clear and allow video switching by clearing `YS`. With external sync in 256 colors the switching is forced on. Set `YM` to lower the brightness of the video behind the computer. This adjustment is independent of the half-level control for the computer picture.

For capture, modes 9, 11 and 18 provide direct color storage. Select the destination with the corresponding digitize bit. In combined direct color mode an overlay uses only the layer 0 output gates. Live digitized video passing through the display requires the second pair as well. Write `05h`, `0Ah` or `0Fh` to `FDA0h` so both pairs agree. Getting a computer image while the incoming picture is absent can therefore be a routing problem even when sync is correct.

The hue adjustment shifts the color balance between reddish and greenish. The color adjustment changes color strength. Brightness shifts the digitized levels together and contrast changes the distance between dark and bright levels. A black-to-white ramp separates the last two effects. Brightness moves the ramp up or down, while excess contrast flattens the ends when the converter reaches zero or 31.

---

[← The raster and the display clock](FM-Towns-Hardware-Guide-07) · [Guide contents](FM-Towns-Hardware-Guide) · [Drawing sprites into video RAM →](FM-Towns-Hardware-Guide-09)
