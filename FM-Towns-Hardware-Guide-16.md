# 16. The SCSI bus and hard disks

A floppy controller tells a drive which way to step. The Towns can ask a hard disk to read two blocks starting at block 1,000. The disk itself decides where those blocks are, positions the heads, checks the recording and presents a stream of bytes. This division of labor allows the same computer interface to serve drives with very different internal mechanisms.

**SCSI** stands for Small Computer System Interface. The Towns interface uses eight parallel data lines and an asynchronous handshake. **Asynchronous** means that the two ends agree on the completion of each byte by exchanging signals. They need no common byte clock. A slow mechanical operation and a brisk burst of data can take place during the same command.

## One cable, several addresses

The computer’s interface is the **host adapter**. The device that begins an operation is the **initiator**, normally the Towns. A device selected to perform it is the **target**. The eight data lines serve two purposes. During selection, one line identifies each participant. During information transfer, all eight together carry one byte.

The Towns normally takes SCSI ID 7, leaving IDs 0 through 6 for targets. An ID is a number from 0 to 7, while its **selection bit** is `1 << ID`. Selecting target 2 puts `80h + 04h = 84h` on the lines. Selecting target 0 puts `81h` there. Each attached participant needs its own ID, regardless of physical order on the cable. A pair of devices sharing one ID might both answer a selection.

A target can serve several independent units. A **logical unit number** (LUN) picks one of them after selection. A typical single hard disk answers to LUN 0. A **logical block address** (LBA) then identifies a block within that unit, counting from zero. The first block on ID 2, LUN 0, and the first block on ID 3, LUN 0, both have LBA 0. A disk partition, in turn, is an interval of block addresses chosen by the system software. The partition letter never appears on the bus.

### The electrical path

The single-ended parallel bus measures each signal with respect to a common return. The usual bus signals are **active low**. Pulling a wire low asserts the signal. Releasing it lets the termination network bring it back to its inactive level. A one in the status register for an asserted signal describes its logical state.

A cable carries a traveling electrical wave. If the impedance changes sharply, part of the wave returns toward the sender. A **terminator** presents a load at an end of the cable to reduce these reflections and establish idle levels. The bus is a chain with termination at the two physical ends. An adapter with both internal and external devices may be in the middle of the chain. The highest ID need not be at either end. TERMPWR provides power for termination circuitry and carries no information bits.

Alongside the eight data lines DB0 through DB7 is DBP, the parity line. **Odd parity** makes the number of asserted lines among the nine odd. For example, `81h` has two one bits, so its parity bit must be one. A single inverted bit changes the count from odd to even. Two errors can escape this check. Parity covers a bus transfer. A disk can return perfectly transmitted bytes and still report trouble recovering the requested recording.

### Which machines have an adapter?

| Family | Interface and transfer width |
|---|---|
| Model 1/2 | Optional FMT-121 SCSI card, byte transfers |
| 1F, 2F, 1H, 2H and 10F, 20F, 40H, 80H | Built-in adapter, byte transfers |
| UX | Built-in adapter, byte DMA only |
| CX | Built-in adapter, byte or word DMA, special case for capability detection |
| UG, HG and later machines with the word transfer indication | Use the capability bit to choose the host transfer width |
| Marty and Marty 2 | No standard SCSI host interface |

An installed adapter with no targets can report an idle bus. An empty expansion slot can instead return `FFh` on a port read. The difference matters during power-on. On Model 1/2 and UX, the startup sequence asserts reset with `81h` at `0C32h`, waits, then releases reset with `80h`. It checks whether BUSY is clear and records the result in configuration memory at byte `0562h`, reached through port `3AC4h`. An unconnected port returning all ones fails that check. Passing the check establishes neither a responding target nor a bootable disk.

## How a bus transaction proceeds

When neither BUSY (BSY) nor SELECT (SEL) is asserted the bus can become free. General SCSI permits multiple initiators to compete for it. In this **arbitration** each contender asserts its own ID bit, and the highest ID wins. The simple Towns boot sequence uses a single initiator and proceeds from a free bus to selection.

1. The host puts the two ID bits on the data bus and asserts SEL.
2. The addressed target asserts BSY. An absent target never supplies that response. The host must abandon the selection after a bounded wait.
3. The host releases SEL. The target holds BSY and directs the information transfer.
4. The target requests a command. It may then request or supply data. It reports a status byte, sends a completion message and releases BSY in a simple successful transaction.

A **phase** is a stretch of the transaction for which the type of information and its direction are fixed. The target drives three phase signals. I/O is one for input to the initiator. C/D is one for control information. MSG is one for a message. The host samples them when the target asserts REQ, the request for a byte. A transition between phases can take place while REQ is inactive.

### Four transitions per byte

![One Data In byte crosses the bus in four transitions. REQ and ACK overlap until both ends have seen the transfer.](https://raw.githubusercontent.com/wiki/drhelius/Geartowns/hardware-guide/figures/io-scsi-handshake.svg)

*Figure 16.1. Each end can make the other wait. The target controls the start of the exchange and the host controls how soon the byte is accepted.*

For input, the target establishes the data and parity before it asserts REQ. The host accepts the byte and asserts ACK, short for acknowledge. The target sees ACK and releases REQ. The host sees REQ inactive and releases ACK. This returns both wires to the starting condition. The target can now request another byte or select another phase.

For output, the target still starts the exchange by asserting REQ. The host supplies the byte and parity before asserting ACK. The target accepts the byte and releases REQ. The host can then release ACK. The direction of data has reversed while the owners of REQ and ACK have stayed the same.

On the Towns, a byte access to `0C30h` performs the host part of this handshake during an information phase. The adapter handles ACK. Reading the port an extra time to see whether its contents are stable can consume a second byte. During selection the port has a different purpose. A write loads the participant bits before the host asserts SEL.

## Reading and driving the adapter

Port `0C32h` has two independent meanings. A read samples the bus and local status. A write programs the control latch. Copying a status byte back to this port can assert entirely unrelated outputs.

| Bit | Read `0C32h` | Write `0C32h` |
|---:|---|---|
| 7 | REQ, a byte transfer is requested | WEN, enable the host’s bus drivers |
| 6 | I/O, 1 toward host | IMSK, set for the ordinary interrupt-driven sequence |
| 5 | MSG, message phase | RMSK, data-phase interrupt control where available |
| 4 | C/D, control phase | ATN, request an opportunity to send a message |
| 3 | BSY, bus occupied | W/B, 1 for word DMA where available |
| 2 | EX, low indicates the extended interface convention | SEL, assert selection |
| 1 | INT, local interrupt indication | DMAE, permit DMA for the data phases |
| 0 | PERR, parity error, cleared by a status read | RST, assert reset across the bus |

Keep WEN set while intentionally driving selection, attention or reset. Reset affects every attached target. Hold RST asserted for at least 25 µs and then clear it. A reset can interrupt a pending command and can leave units reporting a change of state. It is a bus-wide operation. A single absent ID normally calls for releasing SEL and timing out that selection.

Keep the first sample of PERR. A second read used to confirm the phase can already show a zero there. Conversely, an idle read of the data port has no defined use in identifying a target.

### Decoding a request

With BSY and REQ both asserted, mask the status byte with `70h` to remove everything except the phase bits. The order in the register is I/O, MSG, C/D from bit 6 to bit 4.

| Masked value | I/O | MSG | C/D | Phase | Host action at `0C30h` |
|---|---:|---:|---:|---|---|
| `00h` | 0 | 0 | 0 | Data Out | Supply payload |
| `10h` | 0 | 0 | 1 | Command | Supply next command byte |
| `20h` | 0 | 1 | 0 | Reserved | No ordinary transfer |
| `30h` | 0 | 1 | 1 | Message Out | Supply message byte |
| `40h` | 1 | 0 | 0 | Data In | Receive payload |
| `50h` | 1 | 0 | 1 | Status | Receive target status |
| `60h` | 1 | 1 | 0 | Reserved | No ordinary transfer |
| `70h` | 1 | 1 | 1 | Message In | Receive message byte |

For example, `DAh` at the status port has REQ, I/O, C/D, BSY and INT set. Its phase is `50h`. Read one byte from the data port to find out whether the disk succeeded. The value `DAh` itself is a report from the adapter. The status obtained at `0C30h` is a report from the disk.

### Interrupt or polling?

The ordinary interrupt path goes to IRQ8, input 0 of the secondary interrupt controller. Command, Status and Message requests can signal it. Repeated requests within one command can each need service. Data bytes normally travel through main DMA channel 1 instead.

There are two useful control sequences. The polling startup path selects with `86h` and drops SEL with `82h`. The interrupt-driven Towns OS path uses `C6h` and `C2h`. Both leave WEN and DMAE set. The difference is IMSK, bit 6. The interrupt-driven sequence uses one to permit service. Avoid assuming that the local INT indication disappears whenever delivery to the CPU is disabled. A polling sequence can follow BSY, REQ and the phase field directly.

UX reads EX low even though RMSK and W/B are fixed at zero. CX also fixes RMSK low but implements W/B. Thus EX alone cannot establish the transfer width or promise an interrupt on each data byte.

## What the hard disk understands

The command is a **command descriptor block** (CDB), a short sequence beginning with an operation code. The name READ(6) means a six-byte command. It can transfer far more than six bytes. The target interprets the operation, determines the next phase and may return an error without entering a data phase.

SCSI command and response fields with several bytes generally send the most significant byte first. This **big-endian** order differs from the low-byte-first order of a Towns integer in RAM. The bytes belonging to a file travel in their original order. Applying a byte swap to the whole sector would corrupt it.

| Operation | Opcode | Normal data phase | Purpose for a disk |
|---|---|---|---|
| TEST UNIT READY | `00h` | None | Ask whether media access can proceed |
| REZERO UNIT | `01h` | None | Request a return to the reference position on older disks |
| REQUEST SENSE | `03h` | In | Obtain details of a reported condition |
| FORMAT UNIT | `04h` | Optional Out | Initialize the medium, potentially destroying existing contents |
| READ(6), WRITE(6) | `08h`, `0Ah` | In, Out | Transfer a run of blocks with a short address |
| SEEK(6), SEEK(10) | `0Bh`, `2Bh` | None | Request positioning without a payload |
| INQUIRY | `12h` | In | Ask for the type and identity of the unit |
| MODE SELECT(6), MODE SENSE(6) | `15h`, `1Ah` | Out, In | Set or inspect device parameters |
| RESERVE, RELEASE | `16h`, `17h` | None in simple use | Control access by other initiators |
| START STOP UNIT | `1Bh` | None | Request a change in operating state |
| SEND DIAGNOSTIC | `1Dh` | Optional Out | Request a device diagnostic |
| PREVENT ALLOW MEDIUM REMOVAL | `1Eh` | None | Control removal on a suitable unit |
| READ CAPACITY(10) | `25h` | In | Read the highest block address and bytes per block |
| READ(10), WRITE(10) | `28h`, `2Ah` | In, Out | Transfer a run with a 32-bit block address |
| VERIFY(10) | `2Fh` | None or Out | Check blocks, optionally against supplied bytes |

The adapter transfers these bytes without interpreting the disk operation. The attached unit determines which commands and options it accepts.

### Reading a command byte by byte

| Byte index | READ(6) or WRITE(6) | READ(10) or WRITE(10) |
|---:|---|---|
| 0 | Opcode | Opcode |
| 1 | LUN in bits 7–5 on older units, high five address bits in 4–0 | LUN on older units and command options |
| 2–3 | Remaining 16 address bits | High 16 address bits |
| 4 | Block count | Next address byte |
| 5 | Control | Low address byte |
| 6 | — | Reserved in the basic form |
| 7–8 | — | Block count, high byte first |
| 9 | — | Control |

READ(6) and WRITE(6) have 21 address bits. With 512 bytes per block the address space covers `2²¹ × 512 = 1 GiB`. A count of zero in these commands means **256 blocks**. A count of zero in READ(10) or WRITE(10) means **no blocks**. Changing command length while preserving a zero count can change the intended transfer by 128 KiB.

A request such as INQUIRY has a different length convention. The **allocation length** is the number of response bytes for which the initiator has provided space. The target can return fewer. For example, `12 00 00 00 24 00` requests up to 36 bytes for LUN 0. The low five bits of response byte 0 identify the peripheral type, zero for a direct-access disk. In a standard 36-byte response, bytes 8–15 identify the vendor, 16–31 the product and 32–35 the revision. MODE SENSE can report write protection in bit 7 of response byte 2 and a block descriptor length in byte 3.

READ CAPACITY returns two four-byte quantities. Suppose the eight bytes are `00 03 1F FF 00 00 02 00`. The highest valid address is `00031FFFh`, or 204,799. Adding one gives 204,800 blocks of 512 bytes, a capacity of 100 MiB. The distinction between a count and a last address matters at both ends of a transfer. For a nonempty read the final requested address is `first LBA + block count − 1`.

## DMA between the adapter and memory

During Data In or Data Out, DMAE permits the host adapter to feed channel 1 with transfer requests. Turn off competing CPU access to the data port while the channel owns the transfer. A DMA acknowledgment serves the same byte exchange that a programmed port access would otherwise perform.

| Data direction | Byte mode | Word mode | Count for a 512-byte block |
|---|---|---|---|
| Device to RAM | `44h` | `45h` | `01FFh` in bytes or `00FFh` in words |
| RAM to device | `48h` | `49h` | `01FFh` in bytes or `00FFh` in words |

These mode bytes select single transfers with increasing addresses. Program the DMAC bus width as well as the channel mode. For word transfers the adapter must also have W/B set. A 16-bit memory cycle moves a pair of successive bytes. The cable still uses two eight-bit handshakes. Use an even memory address and an even byte length for the word path.

For the later capability check, bit 7 of `0C34h` clear indicates word DMA. CX is the exception. Its machine ID high byte is `05h` and it supports word DMA even when this test fails. The CX interrupt-driven control byte during transfer can therefore be `CAh`, with W/B added to `C2h`. In the high-speed setting on CX, the nominal SCSI DMA cycle falls from 2.0 µs to about 1.65 µs. A cycle time alone does not give the file transfer rate. Bus acquisition, the handshake at the target, command overhead and mechanical delays all contribute.

**Terminal count** tells the host that a programmed span of memory has been transferred. The disk has its own count. A host may split a single data phase into several DMA spans. The Towns boot path divides its buffers at 64 KiB boundaries. If the target still requests data after terminal count, the next span can continue the same command. If the target enters Status first, a wait for terminal count alone can last forever.

### A complete two-block read

Take ID 2, LUN 0, LBA 1,000 and two 512-byte blocks. The destination begins at physical address `0010FE00h`. Assume byte transfers and a working adapter.

1. Mask main DMA channel 1 before selection. This prevents a request from using a previous transfer address when DMAE is set. Wait for BSY to clear. Place `84h` at `0C30h`. Write `86h` at `0C32h` to select. When the target asserts BSY, write `82h` to drop SEL while keeping DMA enabled.
2. For six successive Command requests send `08 00 03 E8 02 00`. The address `03E8h` is decimal 1,000. A fresh request authorizes each byte.
3. When the phase becomes Data In, set up channel 1 for the first 512 bytes at `0010FE00h` with count `01FFh` and mode `44h`. Unmask the channel. The final byte arrives at `0010FFFFh`.
4. Check for terminal count on channel 1, bit 1 of `00ABh`, while watching the phase. On terminal count, keep the channel masked while preparing the next span. If the data phase continues, load address `00110000h` and count `01FFh`, then unmask the channel again. No new selection or CDB is needed.
5. On a Status request read the disk status. On the following Message In request read the message. A normal result is `00h` twice. Wait for the target to release BSY and confirm the expected data length.

The first zero means GOOD status. The second means COMMAND COMPLETE. A completion message can also follow a failing status. Discarding the first byte would lose the result of the operation.

At the disk BIOS interface, the corresponding read uses `INT 93h`, function `05h` in `AH`. Device numbers `B0h` through `B6h` in `AL` select targets 0 through 6. For target 2 and block 1,000, set `AX = 05B2h`, `CX = 0000h`, `DX = 03E8h` and `BX = 0002h`. The standard service uses the low byte of `CX` followed by `DX` for the 24-bit block number, with `CH` zero. Supply a suitable buffer at `DS:DI`. On an incomplete read, `BX` returns the number of blocks still outstanding. This service hides selection and individual handshakes from the caller.

## Messages and error recovery

The initiator can assert ATN to request a Message Out phase. The target then gives the host a chance to send information outside the ordinary command. An IDENTIFY message has bit 7 set and carries the LUN in its low three bits. Bit 6 can grant permission to disconnect. With that permission a target may release the bus during a long operation and later select the initiator again to resume it. This **reselection** is different from ending a command. The simple polling sequence above lets the target stay connected throughout.

Other useful message values include `04h` for DISCONNECT, `06h` for ABORT, `07h` for MESSAGE REJECT, `08h` for NO OPERATION and `0Ch` for BUS DEVICE RESET. The last is addressed to the selected device. Asserting RST on the cable reaches all devices.

A status of `08h` means the target is busy and cannot accept the work now. This result byte is distinct from the BSY wire used throughout an occupied transaction. Status `02h` means CHECK CONDITION. Finish the message exchange and obtain **sense data**, the target’s description of the condition, before another ordinary command can replace it. A six-byte REQUEST SENSE of `03 00 00 00 12 00` asks for up to 18 bytes.

In the common fixed response, the low seven bits of byte 0 give the response code, often `70h` for a current error. Its high bit marks valid information in bytes 3–6. Byte 2 low nibble is a **sense key**, a broad category. Byte 7 gives the additional length beyond byte 7. When present, bytes 12 and 13 are the additional sense code and its qualifier. Older targets can return shorter responses. Never interpret a field beyond the number of bytes received.

| Sense key | Meaning | Example |
|---|---|---|
| `02h` | Not ready | Unit still starting |
| `03h` | Medium error | Additional code `11h`, unrecovered read error |
| `04h` | Hardware error | Internal device failure |
| `05h` | Illegal request | `20h` unsupported operation, `21h` address outside medium, `24h` bad command field, `25h` unsupported LUN |
| `06h` | Unit attention | Reset or change of medium needs acknowledgment |
| `07h` | Data protect | `27h` write protected |
| `0Eh` | Miscompare | A comparison found different data |

A selection timeout produces no such sense record from the missing target. A parity error is local evidence about a byte on the cable. A medium error is a report from a selected disk. These three failures belong to different stages of the transaction.

## From disk blocks to a Towns volume

On a typical Towns OS hard disk, LBA 0 contains the initial program loader, identified by `IPL4`. LBA 1 contains the partition table. The first partition commonly starts at LBA 3. The table has room for ten entries of `30h` bytes beginning at offset `20h`. The arithmetic fills the sector exactly, `32 + 10 × 48 = 512`.

| Offset within an entry | Meaning |
|---|---|
| `00h` | Boot flag, `FFh` for the system partition |
| `01h` | Partition type, `01h` for the DOS type |
| `02h` | Starting LBA, four bytes |
| `06h` | Size in 512-byte blocks, four bytes |
| `10h` | System name |
| `20h` | Volume label |

Here the four-byte integers use the processor’s low-byte-first convention. A starting block stored as `03 00 00 00` becomes the address `00 00 00 03` in READ(10). The target sees only the resulting block address.

The file system can group several of these blocks into one **logical sector**. For 2,048-byte logical sectors, each logical sector spans four 512-byte disk blocks. If a partition begins at block 3, logical sector 7 begins at `3 + 7 × 4 = 31` and occupies LBAs 31 through 34. A file allocation unit can in turn contain several logical sectors. This is how three sizes can apply to the same byte of a file without any change in the disk’s hardware block size.

---

[← Floppy disks and the MB8877 controller](FM-Towns-Hardware-Guide-15) · [Guide contents](FM-Towns-Hardware-Guide) · [Removable IC memory cards →](FM-Towns-Hardware-Guide-17)
