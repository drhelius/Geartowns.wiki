# 15. Floppy disks and the MB8877 controller

A sector read has three different addresses. The first is a physical position, set by a motor and a pair of heads. The second is a number recorded on the disk, which the controller must recognize as it passes. The third is a memory address where the direct memory access controller (DMAC) places the bytes. A drive can be at the right position and still fail to find the sector. It can also find the sector and lose its contents on the way to memory.

The Towns separates these jobs quite clearly. Drive selection, the spindle motor and the choice of head belong to the system board. The floppy disk controller (FDC) understands magnetic recordings and commands. The original controller is in the MB8877A family. The 1F, 2F, 1H and 2H use the MB89312 with a compatible command interface. Main DMA channel 0 moves the data. IRQ6 signals the processor when the controller needs attention.

## The mechanics of an address

A flexible disk turns on a **spindle**. Each head sees one circular strip of recording, called a **track**. The two tracks at the same radius, one on each face, form a **cylinder**. The heads move together. Selecting the other face is an electrical operation. Changing cylinder requires motion.

![Circular tracks and a movable head, with one of eight sectors highlighted](https://raw.githubusercontent.com/wiki/drhelius/Geartowns/hardware-guide/figures/platter.svg)

*Figure 15.1. Eight equal sectors illustrate a common layout. Real records can have unequal gaps and a different numbering order.*

The drive takes a pulse on STEP as an order to move by one position. The direction signal selects inward, toward a higher cylinder number, or outward, toward cylinder zero at the rim. A sensor called TR00 indicates the outer limit. This gives the controller an absolute reference at one end. Elsewhere the controller keeps count. A missed step, a change of drive or an incorrect count can leave its track register out of agreement with the mechanism.

An **index pulse** marks one angular position once per turn. The drive supplies this pulse even if the recording at that position is unreadable. Index gives the time for a whole revolution. It cannot tell which sector is under the head. For that, the controller has to read the recording.

The usual internal drives take double-sided 3½-inch disks. A two-mode drive handles double density (2DD) and high density (2HD). Other units include external 3½-inch and 5¼-inch drives. Older 2D media have more widely spaced cylinders. Reading them in a suitable fine-pitch mechanism takes two steps per recorded cylinder. This is a read compatibility mode.

### How many bytes fit in a turn?

The rotation rate in revolutions per minute (rpm) gives the period in seconds as `60 / rpm`. The bit rate below counts decoded data bits, including those in the spaces and headers between sectors. Divide by eight to get byte times per second. A **byte time** is the interval occupied by one encoded byte on the medium.

| Operating point | FDC clock | Rotation | Decoded rate | One byte | One turn | Byte times per turn |
|---|---:|---:|---:|---:|---:|---:|
| 2DD | 1 MHz | 300 rpm | 250 kbit/s | 32 µs | 200 ms | 6,250 |
| Towns 2HD | 2 MHz | 360 rpm | 500 kbit/s | 16 µs | 166.67 ms | about 10,417 |
| Three-mode 2HD at 300 rpm | 2 MHz | 300 rpm | 500 kbit/s | 16 µs | 200 ms | 12,500 |

These are separate choices of recording rate and spindle speed. Consider a byte recorded at 300 rpm in 16 µs. Turn that disk at 360 rpm and its transitions arrive in only 13.33 µs. The controller would need a 600 kbit/s setting to see the same pattern. This is why the ability to handle high-density media alone does not establish 1.44 MB compatibility.

| Common layout | Cylinders | Heads | Sectors per track | Bytes per sector | Total data |
|---|---:|---:|---:|---:|---:|
| Towns 2DD | 80 | 2 | 8 | 512 | 640 KiB |
| 2DD with nine sectors | 80 | 2 | 9 | 512 | 720 KiB |
| Towns 2HD | 77 | 2 | 8 | 1,024 | 1,232 KiB |
| 1.44 MB on a three-mode drive | 80 | 2 | 18 | 512 | 1,440 KiB |

Multiply all four dimensions to obtain the listed payload. File system structures occupy part of that space. On the Towns 2HD layout, one track carries `8 × 1,024 = 8,192` data bytes. At 62,500 byte times per second they take 131.072 ms. That leaves approximately 35.6 ms per turn for everything else. The average payload rate over many complete turns of one such track would be 49,152 bytes/s, even with no missed sectors. A transfer across cylinders has the additional cost of moving and settling the heads.

## Finding a sector in a stream of pulses

The head senses changes of magnetization. A **data separator** derives a clock from their spacing and decides which changes represent data. Frequency modulation (FM) records a regular clock transition for each bit position, with an additional transition for a one. Modified frequency modulation (MFM) omits many of the clock transitions. A clock transition is needed between two successive zero data bits. This limits both the closest spacing and the longest interval between transitions. The common Towns formats use MFM.

A **synchronization field** gives the separator a regular pattern to lock onto. Special marks then establish byte boundaries. In MFM, certain clock transitions are deliberately omitted from the recorded form of `A1h` or `C2h`. An ordinary data byte with the same numerical value does not carry this clock pattern. The controller can therefore distinguish a mark from an accidental sequence inside the data.

![A sector has two separate synchronization fields, first for its identity and then for its data. Each has its own check bytes.](https://raw.githubusercontent.com/wiki/drhelius/Geartowns/hardware-guide/figures/io-floppy-record.svg)

*Figure 15.2. The reader can check the address before accepting the payload. On a write, the gap before the second synchronization field gives the recording circuit time to switch on.*

The **index address mark** near the beginning of a formatted MFM track uses three special `C2h` bytes followed by `FCh`. It is recorded magnetically. The physical index pulse can still arrive on a blank disk that has no such mark.

Each record has two parts separated by a gap.

* The **identification field** starts with three special `A1h` bytes and `FEh`. Four bytes follow, conventionally named C, H, R and N. C is the cylinder number, H the head or side, R the record number and N a length code. Two check bytes complete the field.
* The **data field** starts with another synchronization pattern and three special `A1h` bytes. The next byte is `FBh` for ordinary data or `F8h` for a record marked deleted. Both carry data. The deleted mark is a physical property of a sector. Deleting a file in a directory is a separate operation.

For the usual codes, the length in bytes is `128 × 2ᴺ`. Codes 0, 1, 2 and 3 give 128, 256, 512 and 1,024 bytes. A sector read takes its length from the medium. Even a perfectly set DMA count cannot change that length.

The two check bytes form a **cyclic redundancy check** (CRC). A shift register accumulates a remainder as bits enter it. For these fields the polynomial is `x¹⁶ + x¹² + x⁵ + 1`. In a byte-oriented calculation, start at `FFFFh`, combine each incoming byte with the upper eight bits by exclusive OR, then shift left eight times. On each shift that carries a one out of bit 15, combine the low 16 bits with `1021h` by exclusive OR. Keep only 16 bits. Include the three `A1h` bytes and the mark for MFM, then the four address bytes or the entire payload. The high byte of the result goes onto the disk first.

For example, the bytes `A1 A1 A1 FE 00 01 04 03` give `128Bh`. Read Address delivers just `00 01 04 03 12 8B`. This identifies cylinder 0, side 1, record 4, with 1,024 bytes. A valid identification CRC says nothing about the CRC at the end of those 1,024 bytes.

Gaps allow the drive to turn a little faster or slower than nominal and leave room for the write circuit to turn on and off. This makes it possible to replace one data field without rewriting its neighbors. The gap which crosses the index can be much longer. On one 2HD track read by a Marty 2, successive identifications from records 4 through 8 arrived about 19.1 ms apart. Record 1 followed record 8 by 32.15 ms. Dividing the revolution into eight equal angles would miss this difference.

## The registers around the controller

Use byte accesses. Keep a copy of the drive control and select values. Reading the same address does not recover the last control byte.

| Port | Read | Write |
|---|---|---|
| `0200h` | Command status, acknowledges the FDC interrupt | Command |
| `0202h` | Current track register | Set the controller’s track count |
| `0204h` | Sector register | Requested record number |
| `0206h` | Next data byte | Data byte or destination for Seek |
| `0208h` | Drive status | Motor, side, encoding, clock and interrupt gate |
| `020Ch` | No general readback | Mode, in-use latch and drive selection |
| `020Dh` | Internal drive identification capability on later units | — |
| `020Eh` | Drive pair mapping | Drive pair mapping |

### Drive selection at `020Ch` and `020Eh`

Bits 3–0 of `020Ch` are individual drive selects DSL3 through DSL0. Set at most one. A zero in every position deselects all drives. With `020Eh` bit 0 clear, DSL0 and DSL1 select the internal pair, DSL2 and DSL3 the external pair. Setting that bit swaps the pairs while retaining the order inside each pair. A machine can have fewer drives than lines.

A **latch** holds a value after the event that sampled it. Set the mode and lamp bits first with all selects clear. Then write the same bits with one drive selected. This puts the mode on the lines before the select transition that captures it. Bit 4, INUSE, lets the drive keep its in-use indication through deselection. Arrange to release it when the operation is over. Bit 5 is unused. Bit 6 is HISPD. Three-mode units add MODE-B at bit 7.

| Bits 7, 6 | Rotation requested | Application | Example pair of writes for DSL0 with INUSE |
|---|---:|---|---|
| `00` | 300 rpm | 2DD | `10h` then `11h` |
| `01` | 360 rpm | Towns 2HD | `50h` then `51h` |
| `10` | 180 rpm | Unsupported 2ED setting | — |
| `11` | 300 rpm | 1.44 MB 2HD | `D0h` then `D1h` |

Leave bit 7 clear on older machines. A request need not determine the actual speed. On a Marty 2 with a 2HD disk, both values of HISPD produced a turn of about 166.3 ms. This observation covers that drive and medium. It does not establish the response of a 2DD disk or a three-mode mechanism.

### Writing `0208h`

| Bit | Field | Effect |
|---:|---|---|
| 7, 3 | Reserved | Write zero |
| 6 | External motor | Motor control for the external 5-inch drive on the extended interface |
| 5 | CLKSEL | 0 selects 2 MHz for 2HD or fast positioning, 1 selects 1 MHz for 2D or 2DD transfers |
| 4 | MOTOR | 1 requests rotation |
| 2 | HD1SEL | Physical side select |
| 1 | DDEN | 1 selects MFM, 0 selects FM |
| 0 | IRQMSK | 1 passes the FDC interrupt to IRQ6, 0 blocks it |

On the 1F family and the measured Marty 2, bit 2 clear selects side 0 and set selects side 1. The original Model 1/2 side convention is less certain. A drive connector can carry the inverse electrical level. To establish the relation on a particular unit, read the identifications on both faces of a known double-sided disk and compare their H bytes. This check also separates the physical head select from the side comparison in the sector command.

### Reading `0208h`

Bit 1 is FREADY. It reads one when the selected mechanism is ready. This is the opposite sense to bit 7 of the controller status. The remaining fields depend on the machine.

| Interface | Bit 0 | Upper fields |
|---|---|---|
| Original Model 1/2 | Treat as fixed one | Bit 2 distinguishes a 3½-inch external drive (1) from a 5¼-inch drive (0) |
| Extended interface from the 1F family | DSKCHG on drives with a disk-change line | Bit 7 set for two internal drives, clear for one. Bits 4–2 identify the external type |
| HG and HR three-mode interface | DSKCHG | Bits 4–2 can identify the selected internal drive as well |
| Marty 2 | DSKCHG | Bits 7–2 measured zero, entire byte zero with no drive selected |

On the extended interface the type codes include `101` for the FMFD-322 dual-density 3½-inch drive, `110` for the FMFD-521/801 5-inch family and `111` for the FMFD-321 3½-inch 2HD drive. The 5-inch family can use bit 0 for side capability instead of change detection. Code `011` identifies a three-mode 3½-inch drive. Read `020Dh` bit 7 before interpreting these bits for an internal unit. Zero indicates extended identification, as on HG and HR. One leaves the older identification scheme in effect. The low seven bits read one.

**Disk changed** and **disk ready** answer different questions. On a change-capable drive, DSKCHG set means the medium may have been replaced. On the Marty 2 an eject set the bit. It persisted through insertion, a motor start, status reads, Force Interrupt and a Restore that found the head already at track zero. A seek to cylinder 2 with the disk inserted cleared it. The distinguishing event is an actual step with a disk present. Check the flag before positioning, while it can still warn that a remembered directory or track belongs to another disk.

## The command byte

The FDC divides its commands into four types. The table gives a base byte with every option clear. Combine the base with the required option bits. Wait for BUSY, bit 0 of `0200h`, to clear before changing the command, track or sector registers, with Force Interrupt as the exception. A master reset aborts the current operation and starts a Restore automatically. The resulting status has the type I positioning meanings.

| Type | Base | Command | Operation |
|---|---|---|---|
| I | `00h` | Restore | Move outward to TR00 and establish count zero |
| I | `10h` | Seek | Move from the track register to the value previously written to the data register |
| I | `20h` | Step | Repeat the most recent direction once |
| I | `40h` | Step In | Move one position toward the center |
| I | `60h` | Step Out | Move one position toward the rim |
| II | `80h` | Read Sector | Find an identification and read its data |
| II | `A0h` | Write Sector | Find an identification and replace its data |
| III | `C0h` | Read Address | Return the next six identification bytes including the CRC |
| III | `E0h` | Read Track | Deliver the decoded stream from index to index |
| III | `F0h` | Write Track | Format the track from index to index |
| IV | `D0h` | Force Interrupt | Terminate or arm interrupt conditions |

### Positioning and verification

Type I uses bit 3, h, to request head loading at the start. Bit 2, V, requests verification after the move. Bit 4, U, on the three single-step commands asks the controller to update its track register too. Leaving U clear allows the mechanism and the register to move by different amounts. Restore and Seek have their own rules for updating the register.

Bits 1–0 select the wait per step. The controller counts clock cycles, so changing CLKSEL changes the wait.

| Rate code | FDC cycles | At 2 MHz | At 1 MHz |
|---|---:|---:|---:|
| `00` | 6,000 | 3 ms | 6 ms |
| `01` | 12,000 | 6 ms | 12 ms |
| `10` | 20,000 | 10 ms | 20 ms |
| `11` | 30,000 | 15 ms | 30 ms |

For example, Seek from 0 to 10 at rate 2 takes ten waits of 10 ms at 2 MHz. The small fixed overhead on a Marty 2 was of the order of 75 controller clocks. Restore over an equal distance took about 0.49 ms extra at 2 MHz and 0.98 ms extra at 1 MHz. This change with clock frequency identifies a delay of roughly 1,000 controller cycles.

Verification introduces two more waits. The head must settle and the correct identification must rotate into view. The controller compares the recorded cylinder with its track register and checks the identification CRC. A successful verify still leaves the choice of sector open. With the head initially unloaded, measured five-step verified moves at 2 MHz took 84.25 ms inward and 76.69 ms back. Only about 15 ms went into the steps. The first readable identification was consistent with a head engagement delay around 51–55 ms, plus a variable fraction of the interval between identifications.

Head load is a logical controller state. A 3½-inch mechanism can bring the heads to the medium at insertion. A 5-inch mechanism may physically load them under control of the head-load line. The controller also has a timing input to indicate when reading can begin. Its head-engaged status therefore need not change at the instant a load is requested. After about 15 idle revolutions the MB8877 can release the head-load request.

### Sector operations

Type II bit 4, M, selects multiple records. After a successful record the FDC increments the sector number and looks for that number on the same track. It does not automatically step to the next cylinder or change heads. A DMA count of eight sectors does not limit the FDC search to eight. If the last requested number was 8, the next search is for 9. A single-record command avoids this extra search.

Bit 1 enables comparison of the recorded H field with bit 3 of the command. Bits 1 and 3 have no effect on which head is connected. For example, `8Ah` requests one read with H equal to 1. Selecting the wrong physical face can produce a long search even though the recorded sector numbers are correct. Write Sector uses bit 0 to choose a normal (0) or deleted (1) data mark. Leave bit 0 clear for reads.

Bit 2, E, inserts a settling interval before the search on types II and III. At 2 MHz its 30,000 clocks take 15 ms. With the head already engaged, a Read Address begun at index returned the first identification at 2.93 ms with E clear. With E set, it returned the second at 21.86 ms. Waiting 15 ms cost a whole record interval because the first mark had already passed.

### Address and track operations

Read Address accepts the next identification, regardless of the record number requested earlier. It puts the recorded **cylinder** into the sector register. Reload the desired sector before a subsequent Read Sector. Repeating Read Address reveals the actual order and lengths on a track, including any repeated numbers.

Read Track passes the data separator’s output over a revolution. It is possible to see unstable bytes before synchronization and still obtain identical sector reads. On the Marty 2, repeated scans sometimes produced `14 E8 A1 A1 FE` around an identification mark and groups of `FFh` where the synchronization pattern would suggest zeros. The identification and data bytes following synchronization were intact. A decoded track stream cannot recover every transition time or omitted clock bit.

Write Track replaces the layout. The controller interprets special input values during MFM formatting. `F5h` generates an `A1h` with an omitted clock and sets up the CRC calculation. `F6h` produces a special `C2h`. `F7h` emits the two accumulated CRC bytes. Thus one input byte can occupy two byte times, and a stream obtained from Read Track cannot simply be played back into Write Track. Ordinary sector writes leave the identification structure in place and treat payload bytes as data.

### Force Interrupt

The low nibble selects conditions. Bit 3 requests an immediate interrupt, bit 2 each index pulse, bit 1 a transition from ready to unavailable and bit 0 a transition to ready. `D0h` leaves no condition armed. `D8h` requests immediate service. Ending a busy command clears BUSY while retaining the interrupted class of status. Issuing Force Interrupt while idle gives the positioning class of status, with search errors cleared. Terminating a write cannot undo material already recorded.

## Reading the result

Bit 0 of `0200h` is BUSY. Bit 7 reports not ready. The last command determines the middle six bits. A dash means that the field does not report that condition for this command.

| Bit | Positioning | Read Sector | Write Sector | Read Address | Read Track | Write Track |
|---:|---|---|---|---|---|---|
| 6 | Write protected | — | Write protected | — | — | Write protected |
| 5 | Head engaged | Deleted mark | Write fault | — | — | Write fault |
| 4 | Seek error | Record missing | Record missing | Record missing | — | — |
| 3 | CRC error | CRC error | CRC error | CRC error | — | — |
| 2 | At track zero | Lost data | Lost data | Lost data | Lost data | Lost data |
| 1 | Index | Data request | Data request | Data request | Data request | Data request |

For instance, `24h` after a verified Restore means the head is engaged at track zero. After Read Sector the same byte means a deleted mark and lost data. Record the command along with its status.

A **data request** (DRQ) concerns one byte. When reading, the data register must be emptied before the next byte replaces it. During a write, the first request primes the data register before the write begins. Missing that initial window of about eight byte times can prevent the write. Once recording is under way, a missed byte can cause a zero to be written and set lost data. A CRC generated over what actually went to disk can then be correct even though the intended contents were lost.

The **interrupt request** (INTRQ) concerns the command or a Force Interrupt condition. The board gate at `0208h` bit 0 and the interrupt controller’s IRQ6 mask operate at separate points. With the gate open and IRQ6 masked, the request could still be seen in bit 6 of the master interrupt request register on the Marty 2. Reading `0200h` removed the FDC request. Polling status can therefore consume the indication that an interrupt handler expects.

## Following one read from rest to memory

Consider record 4 from the identification above. This example uses a two-mode Marty 2 drive, the normal drive mapping, DMA for the data and polling for completion.

1. Write `50h` then `51h` to `020Ch`. Drive 0 captures the high-speed and in-use settings.
2. Write `16h` to `0208h`. The motor is on, side 1 is connected, MFM is selected and the controller runs at 2 MHz. The IRQ6 gate is closed. Read the drive status, retain the change indication and wait for bit 1. Allow for a missing disk.
3. Issue Restore at `0200h` and wait for it to complete. Confirm track zero and check for a seek error. The track count now has a mechanical reference. Write `04h` to `0204h`.
4. Mask main DMA channel 0 and set it to receive bytes in increasing memory addresses. Mode `44h` selects single transfers into memory. For 1,024 bytes the count is `03FFh`. Unmask the channel before the sector arrives.
5. Write `8Ah` to `0200h`. Once the FDC finds C = 0, H = 1 and R = 4 it reads N = 3 and waits for the data mark. The 1,024 requests then occupy about 16.384 ms. Each acknowledged request moves one byte from the data register into memory.
6. Wait for BUSY to clear. Check both the DMA count and FDC status. The last DMA transfer precedes the final CRC decision. Discard a short transfer or a record with lost data or a bad CRC. Release the drive when finished.

A practical time budget separates starting, searching and transferring. With a disk already in place, the measured Marty 2 drive became ready 361.5–364.8 ms after motor start. Its first visible index edge came another 54–76 ms later. The index pulse itself lasted about 4.8 ms, or 2.9% of a revolution. With the motor already requested, inserting a disk gave ready after 374–530 ms across five changes. Use the ready signal and a bounded wait. None of these measured intervals is a guaranteed delay for every drive.

If the requested record is absent, most of the time goes into searching. Two searches for `FEh` on the eight-sector track ended with `10h` after 949 and 996 ms. Six index edges, the first anywhere in a turn, account for a delay between five and six revolutions. In contrast, with the motor off for 1.5 s, a new read ended after only 75 µs with `80h`. The preceding missing-record indication had cleared. A fast failure here points to readiness. A delay close to a second invites a check of side, encoding, speed and recorded addresses before examining the DMA buffer.

### The same read through firmware

The disk BIOS at `INT 93h` accepts a device number in `AL` and a function in `AH`. Floppy drives 0 through 3 are devices `20h` through `23h`. With the drive mode already set, the same request takes `AX = 0520h` for a read from drive 0, `CX = 0000h` for cylinder 0, `DH = 01h` for head 1, `DL = 04h` for record 4 and `BX = 0001h` for one sector. The destination is at `DS:DI`. The caller specifies a sector count even though the DMAC needs a byte count minus one.

The firmware converts the result as well. On an incomplete read, `BX` gives the remaining sectors. For a device error, `AH = 80h` and bits 0 through 7 of `CX` report, in order, not ready, write protection, a deleted mark, record missing, CRC error, lost data, timeout and DMA error. These bit positions differ from the FDC status at `0200h`. A missing record, for example, moves from bit 4 of the hardware result to bit 3 of the firmware error word.

---

[← The compact disc drive](FM-Towns-Hardware-Guide-14) · [Guide contents](FM-Towns-Hardware-Guide) · [The SCSI bus and hard disks →](FM-Towns-Hardware-Guide-16)
