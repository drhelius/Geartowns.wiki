# 4. Interrupts and direct memory access

A controller has just received the last byte of a disk sector. Two independent pieces of work may be outstanding. The byte must reach memory, and the program waiting for the sector must learn whether the operation succeeded. The Towns has one circuit for deciding who can use the bus and another for deciding who can interrupt the CPU. They have separate priorities and separate completion signals.

## From an interrupt wire to a vector

An 8259A-compatible **programmable interrupt controller** (PIC) accepts eight input requests and presents one interrupt line to the processor. The Towns joins two of them in a **cascade**. The second controller, called the slave, feeds input 7 of the first, the master. That leaves seven direct inputs and eight more on the slave. There is no independent Towns peripheral at IRQ7.

Each controller contains three eight-bit registers. For each input, the interrupt request register (IRR) records a request. The interrupt mask register (IMR) excludes that input from selection when its bit is one. The in-service register (ISR) identifies work that has been accepted and still holds a priority level. Masking a line does not tell its device to stop requesting service.

In the standard **level-triggered** arrangement the electrical level matters. A device commonly sets a latch on an event and holds its line active until software clears the cause. The PIC chooses the highest eligible request. In fixed priority, local input 0 ranks first and 7 last. A request normally has to outrank the highest priority already in service. Under this rule a floppy interrupt can take precedence over every slave device because the whole slave enters at master input 7.

The master asserts the CPU's `INTR` input. When `IF` and the current instruction boundary allow it, the CPU responds with interrupt acknowledge cycles. The controllers resolve the input and the selected controller supplies a vector byte. The CPU obtains the handler from its own vector table. The PIC never needs to know where the handler resides.

The following assignments use vector bases `40h` and `48h`. The **IRQ number** describes wiring. The **vector number** depends on the initialization bytes.

| IRQ | Controller input | Vector | Normal assignment |
|---:|---|---|---|
| 0 | Master 0 | `40h` | Periodic timer and I/O timeout, also Interval Timer II when fitted |
| 1 | Master 1 | `41h` | Keyboard |
| 2 | Master 2 | `42h` | Built-in serial interface |
| 3 | Master 3 | `43h` | Expansion serial interface |
| 4, 5 | Master 4, 5 | `44h`, `45h` | Expansion, including musical interface data and timer |
| 6 | Master 6 | `46h` | Floppy controller |
| 7 | Master 7 | — | Cascade |
| 8 | Slave 0 | `48h` | SCSI, the bus used for external storage and hard disks |
| 9 | Slave 1 | `49h` | Internal compact-disc controller |
| 10 | Slave 2 | `4Ah` | Expansion |
| 11 | Slave 3 | `4Bh` | Display vertical synchronization |
| 12 | Slave 4 | `4Ch` | Printer |
| 13 | Slave 5 | `4Dh` | FM and PCM sound |
| 14 | Slave 6 | `4Eh` | Expansion |
| 15 | Slave 7 | `4Fh` | Reserved on the original system |

Several signals can share an input. An interrupt at `40h` means at least one timer needs attention. It does not identify a particular timer or count how many intervals passed. A driver must inspect the contributing devices. Later boards allow additional sound hardware to use selected lines.

## Programming the pair

The master has a command port at `0000h` and a data port at `0002h`. The slave uses `0010h` and `0012h`. Both accept bytes. The two-byte spacing comes from the address line used to select command or data. Sending a word to the command port does not program the two registers.

The first initialization command word (ICW1) puts a controller into a sequence in which the next data writes have special meanings. Here is a complete example for an original machine with fixed priority and explicit completion. Each column gives the bytes for one controller, in order.

| Write | Master | Slave | Meaning |
|---|---|---|---|
| ICW1 to command | `19h` | `19h` | Start, level sensitive, cascaded, four initialization words |
| ICW2 to data | `40h` | `48h` | Vector base, aligned to eight |
| ICW3 to data | `80h` | `07h` | Master has a slave at bit 7. Slave identifies itself as input number 7. |
| ICW4 to data | `0Dh` | `09h` | Buffered master or slave, x86 vector delivery, explicit end of interrupt |
| Mask to data | `FFh` | `FFh` | Initially exclude all inputs |

Reinitialization discards priority and service state. Reserve it for a point where the program owns the whole interrupt system. To add one handler to a running system, save the existing mask, install the handler, clear stale device causes and enable just the required inputs. For IRQ11, clear bit 3 of the slave mask and bit 7 of the master mask. Leaving master bit 7 set makes every change to the slave mask appear ineffective.

ICW4 bit 4 on the master selects **special fully nested mode**. A value of `1Dh` is common on later machines. In ordinary mode the active cascade input blocks another interrupt from the same slave. In the special mode the slave can pass a higher priority request while a lower one is being served. The CPU must also permit nesting. On the way out, release the slave input first and check the slave ISR. Release the master's cascade only when no slave service remains.

### Finishing an interrupt

An **end-of-interrupt** command (EOI) retires an in-service bit. It has no direct effect on the peripheral. Consider vertical synchronization, the timing mark between successive vertical sweeps of the display. The display remembers the mark long after the electrical pulse has ended.

![IRQ11 travels through slave input 3 to master input 7. The service routine clears the display request, then the two service bits.](https://raw.githubusercontent.com/wiki/drhelius/Geartowns/hardware-guide/figures/irq.svg)

*Figure 4.1. An isolated IRQ11 with explicit completion. No other slave input is in service.*

1. Save the registers the handler will use. A byte write to `05CAh` resets the display request latch.
2. Do the work that must be synchronized to the display. Queue slower work for the interrupted program.
3. Send `63h` to `0010h`. This is a specific EOI for local input 3.
4. With the cascade ready to retire, send `67h` to `0000h`. Restore registers and return with the appropriate interrupt return.

If the handler gives only the two EOIs, the still-active level can cause immediate re-entry. If it clears only the device, the ISR can block later interrupts. If it gives a master EOI while a nested slave handler is still active, the master loses track of the priority it should enforce.

### Commands during normal operation

After initialization, a data-port write is operation command word 1 (OCW1), the mask. Read the data port to get that mask. Command-port writes select the following operations. In the table `n` is a local input from 0 to 7.

| Command | Action |
|---|---|
| `20h` | Non-specific EOI, release the highest-priority input in service |
| `60h + n` | Release a particular input |
| `A0h`, `E0h + n` | As above and rotate the released input to lowest priority |
| `C0h + n` | Make input `n` lowest priority directly |
| `00h`, `80h` | Stop or start rotation with automatic EOI |
| `0Ah`, `0Bh` | Select IRR or ISR for subsequent command-port reads |
| `0Ch` | Poll. The next command-port read can acknowledge a pending input and return bit 7 set with its local number. |
| `68h`, `48h` | Enter or leave special mask mode |

In special mask mode, masking an in-service input lets it cease blocking lower priorities. This differs from rotating priorities. Automatic EOI, selected by ICW4 bit 1, releases service at acknowledge time and changes the nesting assumptions. On the original system, restrict automatic EOI to the master. The examples here use explicit EOI. Keep CPU interrupt acceptance disabled during a PIC poll transaction. Reading IRR is preferable when the intention is just to observe requests.

## The separate non-maskable path

An NMI reaches processor vector 2 independently of the PIC masks and `IF`. The keyboard's special system request and the expansion interface can use this path. The board can gate the signal before it reaches the CPU.

- Port `05C0h` bit 3 enables the expansion NMI source when one. At `05C2h`, bit 3 identifies an expansion-bus cause.
- On boards with port `0025h` bit 7 clear, port `0028h` bit 0 is an additional mask. One blocks delivery. Preserve the other bits on a write. Re-enabling can deliver a cause that remained pending.
- Port `0020h` write bit 7 protects the four bytes of the standard real-mode NMI vector, `00008h–0000Bh`. The vector number explains the range, since `2 × 4 = 8`.

On a Marty 2 the protection applies byte by byte, including to DMA. A dword store at `00006h` can change the first two bytes and leave the last two untouched. A read of `0020h` returns reset causes. It cannot tell whether vector protection is on. Keep track of the intended control state separately.

## Giving a device the bus

The main µPD71071 DMA controller (DMAC) has four channels. A channel remembers where its next transfer will go, how many units remain and which direction data travel. A device asserts its request (`DREQ`). The controller chooses an eligible channel and requests the bus. The CPU finishes the necessary bus work and grants ownership. The controller supplies a memory address, acknowledges the selected device (`DACK#`) and generates the read and write strobes. The CPU can resume bus use after release.

For an input transfer the device supplies data and memory accepts them. For an output transfer memory supplies data and the device accepts them. No CPU register holds the byte between those actions. The transfer still consumes bus time. A long transfer can therefore delay a processor access even though it saves a large number of instructions.

| Main channel | Device | Usual direction |
|---:|---|---|
| 0 | Floppy | Either |
| 1 | SCSI | Either, matching the current data phase |
| 2 | Printer | Memory to device |
| 3 | CD-ROM | Device to memory |

Priority normally runs from channel 0 down to channel 3. The original expansion arrangement provides a second controller at `00B0h–00BFh`, with channel 0 for expansion and the same register offsets. The main controller does not need to be reprogrammed for every other circuit that can master memory. Later sound hardware, for instance, has local address and length registers.

### The two copies of a transfer

The **current** address and count change after every unit. The **base** pair remembers the starting values. In automatic initialization mode the controller reloads the current pair at completion. This can repeat a buffer. It does not switch automatically between two different buffers. The high address extension on early boards is shared between the two copies of a channel.

| Main port | Function |
|---|---|
| `00A0h` | Write bit 1 set for the 16-bit register interface. Bit 0 resets the controller and clears itself. |
| `00A1h` | Write bits 1–0 for the channel. Bit 2 clear selects current reads and writes to both copies. Bit 2 set accesses just the base pair. |
| `00A2h–00A3h` | 16-bit count, low byte first |
| `00A4h–00A6h` | Low 24 address bits, least significant byte first |
| `00A7h` | High address byte of the selected channel |
| `00A8h–00A9h` | Device control word. Normal board setting `0020h`, with extended write timing. Set bit 2 to disable DMA globally. |
| `00AAh` | Selected channel's mode |
| `00ABh` | Read hardware requests in bits 7–4 and completion latches in bits 3–0. The read clears the completion latches for all channels. |
| `00ACh–00ADh` | Temporary register for a memory-copy function outside normal Towns operation |
| `00AEh` | Software request bits 3–0 |
| `00AFh` | Hardware request masks 3–0. A one blocks that channel. |

The channel selector has different read and write layouts. Read bits 3–0 are one-hot, with just the selected channel's bit set. Read bit 4 identifies base access. For example, writing `06h` selects channel 2, base only. The meaningful read bits then give `14h`. Restoring a saved raw read byte with `OUT` would select the wrong channel.

Access to the selector and its dependent registers must be serialized. A disk handler can redirect a half-written address to another channel if it changes the selector in mid-sequence. Masking the first channel keeps its device quiet but does not stop that handler.

### One mode byte

| Bits in `00AAh` | Encodings |
|---|---|
| 7–6 | `00` demand, hold the bus while requested. `01` single, release after each unit. Avoid block and cascade modes on this board. |
| 5 | Zero increments the memory address, one decrements it. |
| 4 | One reloads the base pair at completion. Zero stops and masks the completed channel. |
| 3–2 | `01` device to memory, `10` memory to device. Use neither verify nor memory-to-memory modes. |
| 1 | Write zero. |
| 0 | Zero for bytes, one for words on a compatible device path. |

A word transfer needs an even address and agreement at both ends. The register-interface width set at `00A0h` does not make an eight-bit device accept words. In single mode the device can keep its request up and win another grant, but the boundary between units allows arbitration.

## Counting the last byte

For `N` transfer units, load `N − 1`. A transfer **beginning** with current count zero completes the block. The count can thus describe 1 to 65,536 units. Address movement is one byte for byte mode and two for word mode.

![Four transfers with the count at 3, 2, 1 and 0 and a completion after the fourth](https://raw.githubusercontent.com/wiki/drhelius/Geartowns/hardware-guide/figures/dma.svg)

*Figure 4.2. An incrementing byte transfer without automatic reload. The values above the arrows are the state used for each transfer.*

A request for 2,048 bytes needs `07FFh` in byte mode. A compatible word interface needs `03FFh` for the same amount of data. If a device ends a transfer early, the controller can record completion even though the count never ran out. Read the peripheral's result as well. If automatic reload is enabled the current registers may already describe the next block.

On early systems the address consists of a 24-bit running counter and a separate high byte. Starting at `00FFFFFEh`, four byte addresses are `00FFFFFEh`, `00FFFFFFh`, `00000000h` and `00000001h`. A later board with carry support reaches `01000000h` and `01000001h` for the last two bytes. Port `0024h` bit 2 clear identifies the carry facility on the generation that defines it. Split a transfer at the boundary when the capability is unknown. A 64 KiB count limit and a 16 MiB address boundary are two different restrictions.

### Example of a single-sector destination

Assume a quiescent controller, a free physical RAM buffer at `00060000h` and the CD interface set up to deliver 2,048 bytes. During system initialization `03h` to `00A0h` selects the register width and resets all channels. The board control word is `0020h`. A driver joining an active system must preserve that shared setup.

1. With channel 3 masked at `00AFh` and software requests inactive, write `03h` to `00A1h`.
2. Write `FFh` and `07h` to `00A2h` and `00A3h`. Write `00 00 06 00` to `00A4h` through `00A7h`.
3. Write `44h` to `00AAh` for single, increasing, byte input without reload. The automatic reload variant is `54h`.
4. Clear bit 3 of the request mask, preserving the other channels. When the drive has a sector available, enable its DMA transfer.
5. The final destination byte is `000607FFh`. With no reload, the next address is `00060800h`. Check the drive result and account for channel 3's completion bit before reusing the buffer.

If two drivers read `00ABh` independently, the first can consume the other's completion bit. A shared service routine can read the byte once and distribute all four results. This is the same principle that will govern several sound and timer registers.

---

[← Memory, ROM and the bus](FM-Towns-Hardware-Guide-03) · [Guide contents](FM-Towns-Hardware-Guide) · [Measuring time →](FM-Towns-Hardware-Guide-05)
