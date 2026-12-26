# 14. The compact disc drive

A single optical pickup serves two different purposes. It can supply blocks of computer data, with checks that every byte is correct. It can also deliver a continuous stereo signal to the mixer. Both uses depend on the same spinning disc, the same moving lens and the same position information. A command that sends the pickup elsewhere to read data interrupts the audio path.

The drive has several different time scales. A command can receive a reply in two milliseconds, the first sector can take two seconds to appear, and the rest of the sectors can follow at intervals of a little over thirteen milliseconds. Each time measures a different part of the operation.

## Following the spiral

The information on a compact disc follows a single spiral from the inner part of the disc toward the rim. A focused beam of light encounters short depressions called **pits** and the flat areas between them, called **lands**. The reflected light changes at the transitions. The distance between transitions carries information. A photodetector turns changes in reflected light into an electrical signal.

A **servo** is a feedback circuit that compares what is happening with what is wanted and corrects the difference. One servo keeps the spot in focus despite small changes in the height of the disc. Another keeps the spot centered on the spiral. A carriage moves the whole pickup for larger changes of radius. The spindle motor sets the rate at which the surface passes the spot.

At normal speed the drive aims to keep the length of spiral passing the spot each second constant. This is **constant linear velocity**, or CLV. At radius r, a turn covers approximately `2πr`. At linear speed v the turn takes `2πr / v` seconds. For example, at 1.22 m/s and 25 mm radius, a turn takes about 129 ms, or 466 revolutions per minute. At twice the radius the drive needs only half as many revolutions per minute.

![A continuous spiral and two arcs at different radii](https://raw.githubusercontent.com/wiki/drhelius/Geartowns/hardware-guide/figures/spiral.svg)

*Figure 14.1. Equal amounts of recorded data occupy nearly equal lengths of spiral. The spacing between turns is exaggerated.*

A **seek** moves the pickup to the neighborhood of a requested position. The tracking and spindle circuits then have to settle. Even with the spot at the right radius, the requested sector may already have passed it. The wait until that sector comes around is the *rotational delay*. This is why a short seek can sometimes take longer to yield usable data than a much larger movement.

### Three meanings of track and frame

A turn of the spiral is a mechanical distance. A numbered **track** on a CD is a recorded program area which can extend over many turns. It can contain computer data or digital audio. A **sector** is a fixed interval along that recording. At normal speed 75 sectors pass every second. A time address calls one of these intervals a *frame*.

There are two finer units often called frames as well. A stereo sample frame contains one left and one right value. A physical recording frame is a small group of symbols on the disc. One CD sector contains 588 stereo sample frames or 98 physical recording frames. Keep the unit in mind when converting a rate to an address.

## Addresses on the disc

An absolute disc address has three fields, minute, second and frame, commonly shortened to **MSF**. Seconds run from 0 to 59 and frames from 0 to 74. At the controller these numbers use packed binary-coded decimal, or BCD. Each four-bit half of a byte carries one decimal digit. Frame 47 goes over the bus as `47h`, whose value as an ordinary binary number would be 71.

A **logical block address**, or LBA, counts sectors from the beginning of the usual first data track. LBA 0 corresponds to absolute time `00:02:00`. The two-second difference is 150 sectors. Perform the arithmetic in ordinary integers, converting to BCD only when packing the command.

```text
absolute sector = 75 × (60 × minute + second) + frame
LBA = absolute sector − 150

absolute sector = LBA + 150
minute = floor(absolute sector / 4500)
second = floor(absolute sector / 75) modulo 60
frame  = absolute sector modulo 75
```

Modulo means the remainder after division. For LBA 1000 the absolute count is 1150. Fifteen whole seconds use 1125 sectors and leave 25. Send `00h 15h 25h`. The sector after `00:15:74` is `00:16:00`. A duration, such as a track length, is the difference of two positions. It does not get another two seconds added to it.

The **lead-in** holds information about the layout. The program area follows. A track can have an **index 00**, called a pregap, before its main start at **index 01**. The pregap can contain recorded audio. At the far end of the program area the **lead-out** begins. Its start gives the address just beyond the last program sector. A disc containing both audio and data tracks is a mixed-mode disc.

## From reflected light to bytes

The detector cannot deliver an ordinary sequence of data bytes directly. The recorded pattern must provide frequent enough changes to maintain timing and leave enough distance between edges for the optics to distinguish them. **Eight-to-fourteen modulation** maps an eight-bit symbol into fourteen recorded channel bits. Additional bits join successive patterns while keeping the spacing of transitions within limits.

The decoder recovers clock and symbol boundaries and reverses the coding. A scratch may obscure many adjacent symbols. For this reason the disc distributes neighboring data across different parts of the recording. This is called **interleaving**. When the original order is restored, a burst of damaged symbols is spread over several correction groups. Extra symbols in each group allow the decoder to reconstruct missing or wrong values up to a limit. This first layer of correction is common to audio and data.

After decoding, each physical frame contributes 24 main-channel bytes. Over 98 frames this gives `98 × 24 = 2352` bytes. A separate set of bits gives the **subcode**, which carries such information as track number and time. Subcode bytes are outside the 2352 main bytes.

### Sector formats

In compact disc digital audio, abbreviated **CD-DA**, the 2352 bytes are all sound. Each pair of signed 16-bit samples occupies four bytes. Thus `2352 / 4 = 588` stereo frames per sector, and `588 × 75 = 44,100` per second. The timing of this stream sets the pitch. The audio path can conceal a short uncorrectable defect by estimating nearby values or muting briefly. A changed instruction or directory byte would be a different matter.

CD-ROM uses part of the same space to identify and protect data. The layout below gives decimal byte offsets in a Mode 1 sector.

| Offsets | Bytes | Contents |
| --- | ---: | --- |
| 0–11 | 12 | Synchronizing pattern, `00h`, ten `FFh` bytes, `00h` |
| 12–15 | 4 | Absolute minute, second, frame and mode |
| 16–2063 | 2048 | User data |
| 2064–2067 | 4 | Error detection code, EDC |
| 2068–2075 | 8 | Reserved zeros |
| 2076–2351 | 276 | Error correction code, ECC |

The EDC allows a check of the protected data. The ECC supplies extra information for correcting errors. The drive can read the sector again if correction fails. Offering bad data as a successful read could have consequences well beyond the sector itself.

A basic Mode 2 sector keeps the first sixteen bytes and leaves 2336 bytes after the header. The extended architecture, **CD-ROM XA**, divides those bytes in either of two ways. Both start with an eight-byte subheader, four bytes repeated for reliability. They identify a file, channel, submode and coding. The submode indicates the form.

| XA format | Subheader | User bytes | EDC field | ECC |
| --- | ---: | ---: | ---: | ---: |
| Mode 2 Form 1 | 8 | 2048 | 4 | 276 |
| Mode 2 Form 2 | 8 | 2324 | 4 | 0 |

Form 1 protects a data block. Form 2 gives more room to time-sensitive material, with no second layer of ECC. An XA audio sector still has a data header and may contain compressed samples. CD-DA uses neither the Mode 2 header nor an XA subheader.

At single speed, a long Mode 1 transfer delivers at most `2048 × 75 = 153,600` user bytes per second, or 150 KiB/s. An hour holds 270,000 sectors, giving 552,960,000 Mode 1 user bytes before any space is assigned to directories or other structures. An audio hour occupies the same distance at the same speed.

### From sector numbers to files

The controller knows sectors. A file system gives them names and groups them into files. In the common ISO 9660 layout, the first sixteen logical sectors form a system area. Volume descriptors begin at sector 16. The primary descriptor identifies the volume and points to a root directory. A directory record gives the start and length of a file or another directory. A continuous run of blocks is called an **extent**.

The Towns can use the system area for startup. A bootable disc can have the four-byte signature `IPL4` at the start of sector zero. The initial program loader begins just after the signature. A typical startup reads that sector into `B000:0000` and enters at `B000:0004`, with boot device 8 in BL for the CD drive. A disc can therefore carry both startup instructions and an ordinary volume with named files.

## The controller and the drive processor

The CPU communicates with a **CD-ROM controller**, or CDC. The controller handles the data stream, the sector memory and transfers to the computer. A separate small processor handles commands, controls the mechanism and returns replies. That division explains how a new reply can arrive while a transfer is still in progress.

The YM6063B controller fitted to the Marty 2 has an eight-bit host path. Its 8 KiB static RAM holds three sector positions. A whole sector has to fit during checking even when the CPU ultimately receives only 2048 bytes. As the disc continues to run, one position can be filling while another is checked and an earlier one is transferred. If left running, the fourth incoming sector needs the first position again. The drive processor must manage the flow if the computer falls behind.

This temporary storage does not guarantee a cache of recent reads. On the single-speed Marty 2, new read commands for the sector just delivered, the one before it and the one after it all waited for the disc. A final sector still awaiting transfer is a different case. That sector was recoverable even after a delay of 500 ms before starting DMA.

### The ports

| Port | Read | Write |
| --- | --- | --- |
| `04C0h` | Master status | Acknowledgments, reset and interrupt enables |
| `04C2h` | Next status byte | Command |
| `04C4h` | Next sector byte during CPU transfer | Parameter byte |
| `04C6h` | No portable status field | Start transfer |
| `04C8h` | Cache capability on equipped machines | Cache and speed control |
| `04CCh` | Subcode ready and overrun | — |
| `04CDh` | Subcode symbol | — |

The master port puts different functions at the same bit positions on reads and writes.

| Bit | Read `04C0h` | Write `04C0h` |
| ---: | --- | --- |
| 7 | SIRQ, drive processor interrupt request | Clear that request with a one |
| 6 | DEI, DMA end pending | Clear DMA end with a one |
| 5 | STSF, CPU transfer active | Write zero |
| 4 | DTSF, DMA transfer active | Write zero |
| 3 | Unspecified | Write zero |
| 2 | Unspecified | SRST, reset drive processor with a one |
| 1 | SRQ, status packet waiting | SMIM, enable processor interrupt with a one |
| 0 | DRY, ready to accept a command | DEIM, enable DMA end interrupt with a one |

Readiness has two meanings here. DRY says the command input is available. SRQ says the computer has a reply to collect. A write to the command port can temporarily clear DRY. The drive processor takes the command and releases the input long before the operation finishes. A value of `03h` on a read means both conditions hold. The same byte on a write enables both interrupt sources.

IRQ9 is the shared interrupt line. An enabled SIRQ request or an enabled DEI request can assert it. Writing `83h` acknowledges SIRQ while keeping both enables. Writing `43h` does the same for DEI. A write of `C3h` acknowledges both. Reading a packet and acknowledging an interrupt are separate operations.

On one Marty 2 the observed status packets raised SRQ without a visible SIRQ, even with both enables set and the command requesting an interrupt. DMA end did assert IRQ9 when enabled. Use SRQ to decide when to read the packet. SIRQ alone is a poor indication of whether useful status is waiting.

## Commands and replies

A command has eight parameter bytes, P0 through P7, followed by one command byte. A **packet** is a group of four bytes read from the status port as one reply. Some commands return several packets separated by long pauses.

1. Account for replies from the previous operation. Wait for DRY at `04C0h` bit 0.
2. Write exactly eight bytes to `04C4h`, in order, filling unused positions with zero.
3. Write the command byte to `04C2h`.
4. When SRQ at `04C0h` bit 1 is set, read `04C2h` four times. Include unused or zero bytes. Decode the first byte before interpreting the other three.
5. Collect any further packets belonging to the operation, servicing sector transfers as required. Use a time limit that allows the drive to start from rest.

In the command byte, bit 7 selects the state-control group when set. Bits 4–0 specify the operation within the group. Bit 5 requests immediate command status and bit 6 requests an interrupt for it. For example, Mode 1 read has base code `02h`. Adding status gives `22h`. Adding both status and interrupt gives `62h`. A reply beginning with `22h` has the separate meaning *sector ready*.

| Base | With status | Purpose and parameters |
| --- | --- | --- |
| `00h` | `20h` | Seek to the position in P0–P2 |
| `01h` | `21h` | Read 2336 bytes per sector |
| `02h` | `22h` | Read 2048 bytes per sector |
| `03h` | `23h` | Read 2340 bytes per sector, including the header |
| `04h` | `24h` | Play audio range, P6 = `01h` to repeat, `00h` for one pass |
| `05h` | `25h` | Read table of contents |
| `06h` | `26h` | Read current Q position, P0 = `01h` |
| `80h` | `A0h` | Ask for drive state |
| `81h` | `A1h` | Audio setup, seen with P0 = `07h`, P1 = `FFh`. Individual fields are uncertain |
| `84h` | `A4h` | Stop and spin down |
| `85h` | `A5h` | Pause audio |
| `87h` | `A7h` | Resume paused audio |

Read and play use absolute BCD start time in P0–P2 and end time in P3–P5. For a data read both ends are included. Put zero in P6 and P7 for an ordinary read. A seek can use the same address for both ends. For audio keep the end within the program area. In particular use the last valid address before lead-out for the last track. A lead-out address may fail to start playback.

The following packet notation lists bytes in the order they arrive. A trailing pair of zeros is omitted where only the first two bytes matter. The controller still requires four reads.

| First byte | Next byte or field | Meaning |
| --- | --- | --- |
| `00h` | State | Accepted or state returned |
| `01h` | State | Refused command or parameter combination |
| `04h` | Usually `01h` | Seek complete |
| `06h` | `02h` | Data read complete at the drive |
| `07h` | `01h` | Audio range reached its end |
| `11h` | `05h` | Stop complete |
| `12h` | `01h` | Pause complete |
| `16h`, `17h` | Contents fields | One table entry in two packets |
| `18h`, `19h`, `20h` | Position fields | Parts of a subcode reply |
| `21h` | Reason | Error or media change |
| `22h` | `02h` | A data sector is ready |

The second byte in an acceptance packet often describes the state the command **found**. The later completion packet gives the result. For example, `00h 03h` followed by `12h 01h` means the drive was playing when it accepted pause and then entered a holding state.

| State | Interpretation observed on the Marty 2 |
| --- | --- |
| `00h` | Initial or transitional response |
| `01h` | Holding position, including pause, completed seek and ordinary idle |
| `02h` | Reading data or just finished reading |
| `03h` | Playing CD-DA |
| `05h` | Disc stopped |
| `09h` | Drive unavailable, including an open lid |

These codes cover the common cases. A state query during a long read can return `00h 02h` while the original sectors keep arriving. A seek can replace that read. Do not treat command readiness as permission to discard the remaining work of an earlier command.

## Moving a sector to memory

The three data commands select different slices of the main channel. In particular, a **raw read** in this interface starts immediately after the sync field. Its result has 2340 bytes. The controller does not deliver the twelve sync bytes or append subcode.

| Base read command | Start offset in the sector | Bytes transferred | Byte DMA count |
| --- | ---: | ---: | --- |
| `02h`, Mode 1 | 16 | 2048 | `07FFh` |
| `01h`, Mode 2 | 16 | 2336 | `091Fh` |
| `03h`, raw | 12 | 2340 | `0923h` |

The count is one less than the number of bytes. Reading a Mode 1 sector with the longer commands exposes its check fields as well. A raw transfer of LBA 1000 from a Mode 1 track starts with `00h 15h 25h 01h`, then the user data. The same bytes that identify the sector now occupy the first four positions in the destination. A transfer of 2336 bytes from an XA sector includes the subheader. Its user bytes begin eight bytes into the transfer.

### CPU transfer

After a sector-ready packet, write `08h` to `04C6h`. Bit 3 starts the CPU path and bit 4 is clear. Read the required number of bytes from `04C4h`. STSF at `04C0h` bit 5 remains high during the transfer. When it drops, check SRQ for further status. This path does not set the DMA end flag.

A Marty 2 took about 17.1 ms to read 2048 bytes with a simple CPU loop. That exceeds the 13.33 ms available per sector at single speed. The queue can cover a short delay, but a growing delay eventually consumes every free position. A long sequential read benefits from DMA.

### DMA transfer

Use channel 3 of the main DMA controller for byte transfers from the CD controller to memory. Set up the destination and count while the DMA channel is masked. The one-sector setup in Chapter 4 uses `44h` for single transfers. Setting bit 4 changes that to `54h` for automatic reload. If reload is used, make sure the next transfer goes to the intended buffer. Reusing the same address will overwrite the previous sector.

When the drive reports a sector, make the prepared DMA channel available and write `10h` to `04C6h`. Bit 4 selects DMA. The CD controller requests service and the DMA controller accepts one byte at a time. DTSF at `04C0h` bit 4 indicates an active transfer. At its end DEI goes high. Check completion and acknowledge it while preserving the chosen enables.

On a Marty 2 the transfer of 2048 bytes took about 3.97 ms, or 1.94 µs per byte. A simultaneous loop writing video RAM made little difference to the transfer time. The DMA controller took much of the available bus time, so the CPU loop made less progress.

![The final read-complete packet arrives before the DMA end interrupt](https://raw.githubusercontent.com/wiki/drhelius/Geartowns/hardware-guide/figures/audio-cd-transfer.svg)

*Figure 14.2. Elapsed time starts when the last sector becomes available. The read-complete packet appears while most of the data still has to cross the bus.*

These events are independent. In the illustrated read, the first packet appeared 1.8 ms after the command. The disc was stopped, so the sector arrived only after 2,038.6 ms. DMA began 0.2 ms later. The read-complete packet appeared 0.9 ms after sector ready and DMA ended 4.1 ms after sector ready. Delaying the DMA start by half a second still allowed the completion packet to arrive within about a millisecond of sector ready. In CPU transfer mode the final reply was seen after the bytes were read.

Conversely, an unacknowledged DMA end flag can still be high when the *next* sector arrives. A status of `43h` can mean a packet is waiting, the command input is available and the last DMA end still needs acknowledgment. Clear the appropriate request and handle the packet. One flag cannot count several completions.

### A three-sector read

Suppose the first sector is LBA 1000 and the next two are required as well. The last address is 1002, since the range includes both ends. The destination must hold 6144 bytes.

1. Prepare channel 3 for the first 2048 bytes and wait for DRY. Send `00h 15h 25h 00h 15h 27h 00h 00h` to `04C4h`, then `62h` to `04C2h`.
2. Collect the acceptance packet. For example, `00h 05h 00h 00h` indicates that the disc has to start.
3. For each `22h 02h` packet, start the prepared sector transfer. After each completion account for 2048 bytes. For the initial address `00060000h` in Chapter 4, the next destinations are `00060800h` and `00061000h`.
4. Record the arrival of `06h 02h` even if the last DMA is active. The operation has succeeded when all three sector transfers have completed and the drive has reported a successful end.

On a continuous single-speed read the first and third sector-ready events should be about 26.7 ms apart. Sending three independent commands instead can add two waits for the disc to turn.

## What determines the first-sector delay?

After a read, a drive holding position can follow the spiral for a turn, step back one turn and follow the same part again. The desired sector passes periodically even though the pickup is staying close to one radius. A second command can either catch a pass or miss it. The difference in delay is almost exactly a turn.

Near LBA 3000 on a Marty 2, the shortest times for a separate read after a previous read ended were approximately as follows. The requested positions are relative to the sector just delivered.

| Position | Delay from a new command |
| --- | ---: |
| Two sectors earlier | 100.6 ms |
| One sector earlier | 113.5 ms |
| Same sector | 126.2 ms |
| Next sector | 139.9 ms |

The differences are close to one sector interval. The wait for a fresh read of the next sector is much greater than a single interval. Waiting 27 ms before sending the command brought the remaining wait down to about 113 ms. The total stayed near 140 ms. Waiting 54 ms first made the remaining wait about 218 ms, for a total of 272 ms. The added 132 ms is one revolution.

On this drive a pass less than roughly 98 ms after the command was often too early. The mechanism also needs time to acquire and check data after a seek. A useful estimate for this unit is to look for the first pass satisfying both a delay of about 0.1 s from the command and roughly 50 ms beyond the seek. Use a wider margin when deciding whether a command has failed.

A direct seek reports head movement without waiting for a full data transfer. Very short seeks took about 23–28 ms. For longer moves a rough fit to successful single-speed seeks was

```text
seek time in ms ≈ 38 + 7 × square root of the number of spiral turns crossed
```

The square root is consistent with accelerating the pickup and then slowing it over the available distance. Crossing 100 turns gives about 108 ms. The number of sectors per turn increases with radius, so the same sector distance need not mean the same carriage travel. Retries, spindle adjustment and direction of travel can move an actual result well away from this estimate.

Starting the spindle is a larger cost. A read near LBA 1000 after a full stop often waited around two seconds for its first sector. Reads taken while the drive was already playing audio could also take several hundred milliseconds just to receive the first command response. A timeout appropriate to an idle electronics register would reject a perfectly good drive.

## Reading the table of contents

The **table of contents**, or TOC, describes track starts and the lead-out. Send `25h` with eight zero parameters. After the initial reply, collect pairs of packets. A packet beginning with `16h` identifies the entry. Its partner begins with `17h` and supplies three bytes of information.

| First packet | Interpretation of the three following bytes in the `17h` packet |
| --- | --- |
| `16h CA A0h 00h` | First track number, then disc format information |
| `16h CA A1h 00h` | Last track number, then two reserved bytes |
| `16h CA A2h 00h` | Absolute MSF of lead-out |
| `16h CA TT 00h` | Absolute MSF of index 01 of track TT |

Here TT is a BCD track number. CA combines a four-bit control field at the top and a four-bit address type, called ADR, at the bottom. For this position information ADR is 1. Bit 6 of CA marks data. In audio entries bit 4 marks pre-emphasis, bit 5 permits copying and bit 7 indicates four channels. Ordinary stereo audio typically gives `01h` and data gives `41h`.

For example, the pair `16h 01h 04h 00h` and `17h 09h 47h 25h` gives the main start of audio track 4 at `09:47:25`. Convert it to an LBA by taking `(9 × 60 + 47) × 75 + 25 − 150 = 43,900`. The start of track 5 minus the start of track 4 gives their separation. Some of that interval may already belong to the pregap of track 5.

A disc with twelve tracks has fifteen entries including the three special points. With the initial acceptance packet this gives 31 packets, or 124 status bytes. On a stopped Marty 2 drive, the first packet arrived at 1.8 ms and the first table entry at 2,888 ms. Each subsequent pair started about 40 ms after the previous one. A quiet interval of a few milliseconds between packets does not mark the end of a table.

## CD audio playback

For playback, put the absolute start and end times in the first six parameters of `24h`. Set P6 and P7 to zero for a single pass. With P6 equal to one, the drive returns to the start when it reaches the end. Use positions in an audio track. A request beginning in a data area can be accepted without ever producing audio.

For example, to start at `09:47:25` and run to the boundary at `09:52:25`, send `09h 47h 25h 09h 52h 25h 00h 00h` followed by `24h`. These positions are 375 sectors, or five seconds, apart. Unlike a data read there is no 2048-byte transfer to prepare. The audio stream goes to the stereo mixer through channels 0 and 1 of volume 2. Open those paths and the final output gate to hear it.

An immediate acceptance packet says little about the instant sound starts. A state query sent directly after play can wait until the pickup is in position. On a Marty 2 starting from rest, this query often returned `00h 03h` around 2.3–2.8 seconds after the play command, very close to the start of sound.

| Action | Typical response while applicable | What changes |
| --- | --- | --- |
| Reach the end without repeat | `07h 01h` without a new command | Drive holds position |
| Pause with `A5h` | `00h 03h`, then `12h 01h` around 77 ms later | Holds the audio position |
| Resume with `A7h` | `00h 01h` | Restarts from pause, no separate completion packet expected |
| Stop with `A4h` | `00h 03h`, then `11h 05h` | Spindle runs down |

Pause and a natural end can both leave state `01h`. Only pause provides a position to resume. A resume requested from ordinary idle can give `01h 01h`. Pausing an already stopped drive may return only the initial response.

A stop from playback took roughly 850 ms after acceptance. Even a stop of an already stopped disc took about 150 ms in one sequence. A read or seek issued during run-down could wait until it ended, then receive its own acceptance without a separate stop completion. Finish the stop sequence before issuing another movement command when a distinct stop reply is needed.

An audio repeat involves moving the pickup. In two observed repeats the starting sound came back about 0.45–0.52 s after the end. Position reports showed the pickup several frames before the start during its approach. Continuous repetition without a gap is much easier to obtain from a short loop in wave RAM.

### Pre-emphasis

Some audio recordings have boosted high frequencies. This is **pre-emphasis**. A corresponding reduction during playback, called de-emphasis, restores the intended balance and also reduces some high-frequency noise. The control bit follows the recorded material. A track change can change the required filter even during one continuous play command.

For the standard 50/15 µs characteristic, a simple analog description of playback has a pole with time constant 50 µs and a zero with time constant 15 µs. A pole here starts a downward slope and a zero levels it out. The two corner frequencies are about `1 / (2π × 50 µs) = 3183 Hz` and `1 / (2π × 15 µs) = 10,610 Hz`. At high frequencies the voltage ratio approaches `15 / 50 = 0.3`, about −10.5 dB. Applying that reduction to an ordinary track would make it sound dull.

## Reading the position during play

Each physical frame contributes bits to eight parallel subcode channels, P through W. Channel Q carries the position information of most interest here. Of the 98 positions in a sector, two serve synchronization. The remaining 96 bits form twelve bytes. The first carries control and ADR, nine carry information and two give a cyclic redundancy check for detecting a damaged group. ADR 1 gives time and track information. Other forms can carry catalog or recording identifiers.

At single speed `98 × 75 = 7,350` subcode positions pass the pickup each second, about 136 µs apart. The low-level interface has a ready flag at `04CCh` bit 0 and an overrun flag at bit 1. With bit 0 set and bit 1 clear, read `04CDh`. Its bits 7 down to 0 correspond to P through W, placing Q in bit 6. An overrun means a new symbol has overtaken an unread one. Regain synchronization before using the group.

The spacing on the disc gives no guarantee that a symbol will appear at the port every 136 µs. During playback on a Marty 2, `04CCh` returned `02h` once and then `00h` on the next 79,997 reads. The data port stayed at zero. A loop waiting only for bit 0 could wait indefinitely.

For a position snapshot during playback, send `26h` with P0 equal to `01h` and all remaining parameters zero. The following example decodes a complete response.

| Packet | Interpretation |
| --- | --- |
| `00h 03h 00h 00h` | Drive is playing |
| `18h 01h 07h 01h` | Stereo audio, track 7, index 01 |
| `19h 00h 01h 47h` | Relative time `00:01:47` |
| `19h 00h 10h 28h` | Reserved byte, then absolute minute 10 and second 28 |
| `20h 72h 00h 00h` | Absolute frame 72, giving `10:28:72` |

The two `19h` packets have different layouts. Their position in the sequence is essential. Subtracting the relative count from the absolute one gives a track start of `10:27:25`. In a pregap, relative time instead counts **down** to index 01. At absolute `09:45:27` with index 01 due at `09:47:25`, a track 4 report gives index 00 and relative `00:01:73`. Two frames after the main start, it gives index 01 and `00:00:02`.

A query with P0 zero on a playing Marty 2 returned `01h 03h`. While paused or after the natural end, the response was `01h 01h` with no position. Even while playing, an occasional query can fail. One series gave 582 valid positions out of 600 requests. The drive clock also gained about thirteen frames over a minute against the board clock. This is an observation on one drive. Use the actual position for synchronization over long intervals.

## Errors, reset and disc changes

A refused command can return quickly. A read accepted but impossible to complete can fail much later. A first byte of `01h` usually accompanies the current state. A first byte of `21h` instead gives a reason in the second byte. Both the first and second byte matter.

| Example | Interpretation |
| --- | --- |
| `01h 02h` or `01h 05h` | A rejected request, for example an invalid BCD digit, frame 75 or the start after the end |
| `00h 09h` | State query succeeded and the drive is unavailable |
| `21h 09h` | Operation failed because the drive was unavailable |
| `21h 08h` | Medium changed |
| `21h 80h` | The drive could not deliver the requested sector |

Trying to read audio as Mode 1 data led to acceptance followed by `21h 80h` about 884 ms later on a Marty 2. A request beyond lead-out took about 2.65 s to fail. A position such as `00:00:00` can even produce acceptance without a useful sector or final packet. Always bound the wait for each operation. A several-second allowance is needed for mechanical startup.

After a lid change the drive must regain speed and read the new layout. During this interval it can give the same unavailable state as an open lid. The first command to see a change may receive the change indication. A table request can still return a new table afterward. Discard addresses and track information for the previous disc and examine subsequent packets before deciding whether a command must be repeated.

SRST at `04C0h` bit 2 resets the drive processor. The sector memory and DMA end logic are separate. In a reset between sectors, a pending DEI survived. A sector-ready packet appeared about a millisecond later, but no complete sector could be obtained from it. During CD audio a reset stopped playback without the ordinary stop reply. End or disable an active DMA transfer before resetting, account for pending requests, then wait for DRY and establish the drive state again.

## Cache and later drive features

The HR generation added a CD cache. A cache holds data for reuse across requests, a different purpose from the three working positions needed for sector correction. Read `04C8h` bit 7. A zero indicates cache hardware. Write bit 0 to enable it in high-speed operation. Keep it off in XA mode on machines with that restriction. The earlier drives and the UR do not acquire a cache simply by changing the CPU speed.

On the ME, MA, MX, MF and Fresh generation the same control also enables double-speed data reading. A continuous data stream can then supply 150 sectors per second, or 300 KiB/s of Mode 1 data. The sector addresses still use 75 frames per second of recorded time. Ordinary CD-DA playback remains at 44,100 stereo frames per second.

Port `04B0h` reports later drive capabilities. Each capability bit is **active low**. Bit 7 indicates playback of adaptive differential PCM, a compressed format that stores changes between samples and varies the scale of those changes. Bit 6 indicates double speed, bit 5 multiple sessions and bit 4 software loading or ejection. The low nibble reads as ones. For instance, `8Fh` identifies the latter three capabilities without compressed-audio support. A session is a separately recorded group of tracks with its own layout information.

Some commands also vary by drive generation. On an MX, base `1Fh` with P0 equal to 3 can return a disc-type sequence beginning with an `18h` packet after acceptance. Base `9Fh` with the parameter prefix `5Fh FCh 5Fh FCh` can produce `1Fh 5Fh FCh 01h` after acceptance. The corresponding Marty 2 queries gave just a state response and a refusal respectively. These partial observations are insufficient to assign meanings to every parameter. Use the feature registers for the capabilities they describe.

---

[← The mixer, buzzer and recording input](FM-Towns-Hardware-Guide-13) · [Guide contents](FM-Towns-Hardware-Guide) · [Floppy disks and the MB8877 controller →](FM-Towns-Hardware-Guide-15)
