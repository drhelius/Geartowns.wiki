# 17. Removable IC memory cards

Consider the first byte of a file stored on a removable card. The operating system may ask for the sector containing it. At the connector, the computer simply selects an address and reads a byte. A second read can go straight to the same address. There is no spindle, no search for a sector mark and no command sent across a disk bus.

An **IC memory card** contains integrated circuits for data storage. A common Towns card uses static random-access memory (SRAM). Each cell holds its state as long as it receives enough power. The cells need no periodic refresh. The card’s backup battery supplies a small holding current while the card is away from the computer. Power loss can therefore destroy data even when the write-protect switch has been set.

The removable slot is distinct from a machine’s main memory expansion. In particular, the Marty’s internal RAM card indication at `05E8h` concerns working memory. The removable card has its own status port, address range and, on equipped machines, its own bank selector.

## Contacts, power and protection

Two **card-detect contacts** at the connector let the computer distinguish three situations. Both have made contact, neither has made contact, or only one has made contact. The last case matters during insertion and removal. A partly seated card can have a valid address on some wires and no connection on others. Treat the slot as accessible only when both detect inputs agree that the card is fully seated.

Read one byte at `048Ah`. Keep a copy of that byte for all the decisions which follow. Reading it acknowledges the change indication even if the only information wanted was write protection.

| Bit | Name | Meaning |
|---:|---|---|
| 7 | CHANGE | One or more insertions or removals have occurred since the last acknowledgment. Reading the port clears this bit |
| 6 | — | Undefined |
| 5 | RED | The battery can no longer guarantee retention |
| 4 | YELLOW | The battery needs replacement |
| 3 | RDY | On cards with a programming cycle, one permits the next write. Ordinary SRAM does not use this handshake |
| 2–1 | CD | `00` fully inserted, `01` or `10` incomplete contact, `11` absent |
| 0 | WP | One for write protection, zero for writable memory |

The pair of detect bits has priority in interpreting the rest. With no card in a Marty 2 the port returned `07h` on consecutive reads. Both detect bits and WP were set. This describes an empty slot. It does not imply the presence of protected data.

Imagine a first sample of `91h`. The detect bits say present. Bit 7 records a change, bit 4 warns of low battery and bit 0 reports write protection. If everything remains steady, the next read gives `11h`. A routine which first checks presence and then reads again for CHANGE would miss the event. The same loss can occur if a firmware routine checks for a card before a later routine asks about changes.

A **change latch** remembers that an event occurred. It cannot count replacements or identify the current card. A removal followed by an insertion can leave CD at `00` both before and after the operation. Any previously remembered volume identity, directory or address range is now suspect. Discard old information before writing. A change during a long transfer can also make the beginning and the end belong to different media. A final status check can reveal the event, although it cannot repair a partial write.

The battery indicators describe retention. YELLOW is a reason to copy the contents to another medium while the card is still readable. RED means that some data may already be unreliable. Preserve any readable contents independently before changing the battery. WP prevents ordinary writing, but does nothing to keep a bit in an unpowered cell. RDY has a different purpose again. An electrically erasable programmable read-only memory (EEPROM) can take time to finish programming a byte. A card which implements this signal can hold RDY low during that interval. Waiting for RDY on a standard SRAM card can leave the processor waiting indefinitely.

## Why one slot has several addresses

The early slot follows the JEIDA memory-card convention. JEIDA 4 adds a way to address a larger card and select its descriptive information. These features also appear on machines accepting thin PC Card memory devices. Physical fit by itself does not make an arbitrary modem or other I/O card behave like memory.

The processor reaches the slot through a **window**, a range of physical addresses reserved for the card. The card can be much smaller than the window. It can also be larger, in which case a register supplies address bits that the window cannot express. A **bank** is the part of the card selected by those extra bits. Switching banks changes what an address means without moving a single byte.

| Address map | Physical window, inclusive | What the address selects |
|---|---|---|
| Original Model 1/2, 1F and 10F families | `C0000000h–C0FFFFFFh` | First 16 MiB directly |
| CX and compatible 32-bit maps, including HG and HR | `C0000000h–C0FFFFFFh` | Original fixed window retained |
| Same 32-bit maps with JEIDA 4 | `C1000000h–C1FFFFFFh` | One of four 16 MiB quarters |
| UX and the 24-bit Marty map | `D00000h–DFFFFFh` | A 1 MiB window, with a bank selector on the extended interface |

A 24-bit physical address reaches only 16 MiB in total. Assigning the whole of it to the card would leave no room for main memory or the display. Reserving 1 MiB instead leaves 20 address bits within the window. A 64 MiB card needs 26 address bits. The six missing bits come from port `0490h`. The larger window on the 32-bit machines supplies 24 bits directly and needs only two more.

### The two extension registers

Read `0491h` bit 7 to check for the JEIDA 4 interface. This is an active-low capability indication. A zero indicates support. An older machine with no extension registers can return `FFh`. This check is separate from looking at the detect contacts. A Marty 2 with an empty slot read `00h` at `0491h`. It also read back `01h` after selecting attribute space. The same empty machine accepted a bank change from zero to one at `0490h`. The registers belong to the computer.

| Port | 1 MiB window | 16 MiB banked window |
|---|---|---|
| `0490h` | Bits 5–0 select bank 0 through 63. Keep bits 7–6 zero | Bits 5–4 select quarter 0 through 3. Use `00h`, `10h`, `20h` or `30h` |
| `0491h` | Bit 0 selects attribute space when set, common memory when clear | Same selection on the extended interface |

Write only the defined selection bits. Bit 0 of `0491h` can be read back. The normal reset selections are bank zero and common memory. Do not infer the presence of the bank register from the CPU alone. In particular, the existence of the 24-bit window on UG does not establish that it has the full UX bank controls. The low bits read back from `0490h` on a 32-bit machine are also a poor way to identify its window size.

![The low 20 or 24 bits come from the processor address. Port 0490h supplies the remaining bits to form a 26-bit card address.](https://raw.githubusercontent.com/wiki/drhelius/Geartowns/hardware-guide/figures/io-card-banks.svg)

*Figure 17.1. Both machines can form the same card address. The point at which the bank register takes over differs by four bits.*

### The same byte on two machines

Take byte offset `01234567h` on a card large enough to contain it. Work in **card offsets**, where the first byte on the card is zero.

On UX, divide by `100000h`, the size of the window. The quotient is `12h` and the remainder is `34567h`. Write `12h` to `0490h` and use physical address `D00000h + 34567h = D34567h`. The memory cycle supplies the bottom 20 bits and the register supplies bits 25–20. In the reverse direction,

`card offset = (bank × 100000h) + (physical address − D00000h)`.

On CX, divide by `01000000h`. The quotient is 1 and the remainder is `234567h`. Write `10h` to `0490h` because the selector occupies bits 5–4. Address `C1234567h` in the banked window now selects the required byte. In the reverse direction,

`card offset = (quarter × 01000000h) + (physical address − C1000000h)`.

The older window at `C0000000h` still selects the beginning of the card. With quarter zero selected, addresses `C0234567h` and `C1234567h` refer to the same byte of common memory. With quarter one selected, they are 16 MiB apart on the card. Such a pair of different physical addresses for one byte is called an **alias**.

The 24-bit machines also translate the older high card addresses used by DMA into the low card window. An address inside the high compatibility range is therefore insufficient to select a bank by itself. A bank change affects any transfer that is still using the window.

### Crossing a boundary

Suppose a 1,024-byte transfer begins at card offset `001FFE00h` on UX. The entire transfer fits in the card, yet no single stretch of processor addresses within the window can cover it.

| Part | Card offsets | Bank | Processor addresses | Size |
|---|---|---:|---|---:|
| First | `001FFE00h–001FFFFFh` | 1 | `DFFE00h–DFFFFFh` | 512 bytes |
| Second | `00200000h–002001FFh` | 2 | `D00000h–D001FFh` | 512 bytes |

The next physical address after `DFFFFFh` is `E00000h`. It belongs to another part of the machine. The correct second operation returns to the bottom of the window with the next bank selected.

For any window size W, first divide the card offset by W. The quotient selects the bank. Call the remainder r. The largest safe copy is the smaller of the remaining byte count and `W − r`. Advance the **card offset** by the length just copied and divide again. This remains correct when a transfer crosses several boundaries.

The bank and space selectors apply to the whole slot. If an interrupt routine changes the bank halfway through a copy, the CPU can silently read the right address in the wrong bank. Keep the two selectors together with the transfer they control. A routine borrowing the slot saves the previous selections, prevents a competing change during its copy and restores them on exit. This is especially important when a firmware service temporarily selects the first bank.

## Common memory and attribute space

**Common memory** holds ordinary user bytes. **Attribute space** can contain information about the card itself. Selecting attribute space with REG, bit 0 of `0491h`, gives a different meaning to addresses in the card window. A table of descriptive records can then occupy offset zero without taking space away from user data at offset zero.

A **card information structure** (CIS) is a sequence of short records called tuples. An ordinary tuple begins with a type byte and a link byte giving the number of following data bytes to skip to the next tuple. A null tuple, `00h`, occupies a single byte. An end marker, `FFh`, terminates the chain. Useful types include `01h` for device information, `40h` for version information and `41h` for format information.

The spacing between successive description bytes can differ from that of common memory. Some layouts place them at even addresses. A reader must distinguish that layout from a packed array before it follows the link counts. For example, a link of four skips four description bytes after the link. At even addresses those four bytes span eight processor address steps. The Towns OS card driver recognizes both layouts and can use defaults if it finds no usable description.

An all-ones read is ambiguous. With no card in the Marty 2, the first bytes of the window returned `FFh` in several banks and also in attribute space. A card can itself contain `FFh` or lack a description. A smaller card may ignore some high address bits and repeat its contents at another offset. Neither a read of `FFh` nor identical data in two banks establishes capacity. A write to find an alias can damage the very bytes being investigated.

## The card as a boot device

The disk BIOS in Towns OS presents the card as a set of numbered sectors. The transfer itself is a memory copy. The caller places the device number in `AL` and the function in `AH` before invoking `INT 93h`.

| Device number | Selection |
|---|---|
| `42h` | Prefer the card when fully inserted, otherwise use the ROM drive |
| `49h` | ROM drive entry on later firmware, with some shared routing on 386SX machines |
| `4Ah` | Explicit card entry |

The later card service returns an absent-device result of `AH = 80h` with `CX = 0004h` if either detect input is high. The earliest Model 1/2 firmware has less checking on the explicit card path. A protected write gives `AH = 80h` and `CX = 0100h`. The ordinary service functions include parameters at `AH = 02h`, ready checks at `03h` or `0Eh`, read at `05h` and write at `06h`.

The parameter record describes `0200h` sectors of 1,024 bytes each. That is a fixed 512 KiB description. The transfer routine calculates the starting byte as `LBA × 1,024` and the byte count as `BX × 1,024`. The later firmware selects common memory, copies in protected mode using 32-bit transfers and restores the previous space selection. On 386SX it temporarily chooses bank zero. On the wide map it uses the fixed `C0000000h` window. Neither route is a general large-card sizing procedure.

At startup the loader can copy the first four such sectors to `B000:0000`. It checks for an `IPL4` identification at the beginning or at offset 3. With the identification at offset zero, execution can enter at `B000:0004`. The normal startup search gives a suitable card a chance before the compact disc.

The I, C and M key combination can select the card on machines with the corresponding keyboard startup path, including UX and HR. On UX this selection takes effect only when bit 7 of the configuration byte at CMOS port `3C10h` is set. The original Model 1/2 and the Marty do not offer that same key selection.

### Four meanings of capacity

A card can have several apparently conflicting sizes. The number of memory cells fixes the physical capacity. The address wiring determines the maximum **addressable** capacity. Firmware can return a fixed size in response to a parameter request. A file system driver can impose a fourth bound.

For example, the `TICM.SYS` V1.1 L12A driver supplied with Towns OS V2.1 uses 512-byte sectors. Its upper sector number is `3FFFh`, so it reaches `4000h × 512 = 8 MiB`. A larger declared volume does not remove that limit. The hardware selector can still describe 64 MiB.

This driver also illustrates why the crossing calculation matters. On its 386SX path, the low byte used to advance a bank can instead contain the low byte of a transfer length. For a multiple of 512, that byte is zero. Incrementing it always chooses bank 1. This happens to work from bank 0 into bank 1. For the `001FFE00h` example it sends the last 512 bytes to card offset `00100000h` instead of `00200000h`. The difference is exactly one bank. Such a displacement can occur with a healthy battery, correct contacts and a fully functional bank selector.

---

[← The SCSI bus and hard disks](FM-Towns-Hardware-Guide-16) · [Guide contents](FM-Towns-Hardware-Guide) · [The keyboard, hand controllers and mouse →](FM-Towns-Hardware-Guide-18)
