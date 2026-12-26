# 6. Identifying the board and controlling its speed

A clock rating of 20 MHz tells us how long a processor tick lasts. It leaves out the number of bytes fetched in a transfer, the chance of finding an instruction in the cache and any delays the firmware has deliberately selected. How can a program find out which machine it is running on?

Begin with three separate questions. What processor is executing the instruction? Which system board supplies the registers and windows? Which options and speed settings are active at this moment? An upgrade can change the first answer without changing the second. A single port write can change the third.

## The family at a glance

The model names below identify hardware families. Suffixes often distinguish drive and memory packages. The ID column gives representative **board words**, as read at ports `0030h` and `0031h` with the low byte first. A dash means that the table makes no identification claim. Clocks refer to ordinary configurations before upgrades.

| Family | ID | CPU clock | What distinguishes the board |
|---|---|---|---|
| Model 1, Model 2 | `0101h` | 386DX, 16 MHz | Original wide map, optional hard-disk interface, one or two floppy drives |
| 1F, 2F, 1H, 2H | `0201h` | 386DX, 16 MHz | Revised memory slots, drive status, installed memory indication and SCSI |
| 10F, 20F, 40H, 80H | `0401h` | 386DX, 16 MHz | Microsecond wait, Interval Timer II and general expansion slots |
| II CX | `0501h` | 386DX, 16 MHz | Selectable faster bus timing, wide card window and SCSI word DMA |
| II UX | `0303h` | 386SX, 16 MHz | Integrated display, 24-bit map, 1 MiB card window |
| II UG | `0603h` | 386SX, 20 MHz | Faster compact machine, free-running timer and added display readback |
| II HG | `0801h` | 386DX, 20 MHz | Wide map, three-mode internal floppy drives and extra power controls |
| II HR | `0702h` | 486SX, 20 MHz | Cache control, 4 MiB base RAM and a CD cache control |
| II UR | `0902h` | 486SX, 20 MHz | Compact machine with a 32-bit physical map, cache control and 2 MiB base RAM |
| Marty, Marty 2 | `4A03h` on Marty 2 | 386SX, 16 MHz | 2 MiB base RAM, television timing, extra ROM and backup RAM |
| II ME | `0D02h` | 486SX, 25 MHz | Double-speed CD, serial buffers, 16-bit sampled sound and full DMA carry |
| II MA | `0B02h` | 486SX, 33 MHz | High-resolution controller and 1 MiB of video memory |
| II MX | `0C02h` | 486DX2, 66 MHz | High-resolution controller and integrated floating point |
| II MF, original Fresh and Fresh TV | `0F02h` family | 486SX, 33 MHz | Standard 512 KiB display. TV configuration adds a tuner. |
| II EA, Fresh T | `1302h` provisional | 486SX, 33 MHz | Later standard-display line |
| Fresh E, ES, ET | `1402h` provisional for E | 486DX2, 66 MHz | Faster processor and integrated floating point |
| Fresh FS, FT and related education units | — | 486DX4 class, up to 100 MHz | Later compact packages. Check the actual processor and drives. |
| II HA | — | 486DX2, 66 MHz | Desktop with CPU expansion options |
| II HB | — | Pentium, 60 MHz | First Pentium desktop generation |
| II HC | `1102h` observed configuration | Pentium, 90 MHz | Higher clock, wide memory path and high-resolution display |
| II SN | — | 486DX2, 66 MHz | Portable education machine with a built-in flat panel |

The Marty trades desktop expansion for a compact controller-and-disc system. The television picture follows a fixed output rhythm even when software programs a computer-monitor mode. The in-vehicle Car Marty places the disc system in a different installation, with external display connections, navigation options and provision for an external floppy drive. A matching processor alone gives no assurance that desktop slots, the same video connectors or the same firmware services exist.

Some education machines use related boards with different drive packages. On the desktop, a model with a magneto-optical drive can have another removable storage device on the disk bus. Magneto-optical media use a laser to heat a small spot for magnetic writing and read the polarization of reflected light. This is a rewritable block device, quite distinct from the built-in compact-disc drive.

The later **FMV-Towns** combines a PC-compatible system board with additional Towns functions on a card. It belongs to a different motherboard architecture. The physical maps and expansion wiring in this book describe the native FM Towns, FM Towns II and Marty designs.

## Reading the machine identity

First check bits 7–3 of the low byte at `0030h`. The standard Towns pattern is zero. This matters when sharing low-level routines with older FM-R machines, where the high byte might have another meaning. Bits 2–0 give a processor class. In the early encoding, 0 denotes a 286, 1 a 386DX, 2 the 486 class and 3 a 386SX. The 286 code is part of the shared convention. The original FM Towns starts with a 386.

On boards with a settling interval, including the UG generation, bit 7 of `0031h` starts high and falls after roughly 300 µs. Wait for it to clear before combining the bytes. Use a time limit, since an absent port can keep returning all ones. The word `0702h` identifies the HR family. It cannot say whether a processor upgrade is fitted. Even the value `1102h` associated with an HC has a low field of 2 despite its Pentium. The exact identification words of some late machines, especially the EA and Fresh variants, remain uncertain. Confirm the board facilities individually.

The processor itself supplies a signature in `DX` at reset. Startup code must save it before reusing the register. Several later firmware versions put the high and low bytes at retained offsets `612h` and `613h` respectively. Thus `23h` at port `3C24h` followed by `08h` at `3C26h` represents `2308h`, as on a Marty 2 with an Am386SX. The original Model 1/2 firmware does not provide this copy. The byte order is a firmware convention here.

On a processor that allows `EFLAGS.ID` (bit 21) to change, `CPUID` provides a more direct identification method. Preserve the flags while testing for the ability to change that bit. Function 0 returns the highest standard function and a vendor string. Function 1, where available, gives a signature and feature bits. Check the floating-point feature separately. A failure to change ID on an early processor is a reason to use older identification methods, not a reason to execute `CPUID` anyway.

### Reading the serial identity

The board also has a 256-bit serial ROM. Port `0032h` drives its control pins. Write bit 5 low to select, bit 6 for the clock and bit 7 for address reset. Read bit 0 for the data. A useful way to understand this circuit is to imagine an address counter that advances by one bit on a rising clock edge.

![The serial identity port resets the bit position and clocks the first three bits out](https://raw.githubusercontent.com/wiki/drhelius/Geartowns/hardware-guide/figures/identity.svg)

*Figure 6.1. The address advances after each sample in this example. The data row labels positions, independent of the stored zeros and ones.*

With select active, pulse reset high and back low while the clock is high, for example `40h, C0h, 40h`. Bring the clock low with `00h`. Read bit zero, then write `40h` and `00h` for each advance. Sample each bit before advancing again. End with select inactive. Assemble each group of eight with the earliest bit at the least significant position. In the original identity format, bit positions 0–19 are the programmed marker `00000h`, 20–55 contain the serial number and 56–71 carry the board word. Higher positions include fixed and manufacturer data. Avoid treating unused read bits of the port as serial data.

## Which facilities are present?

Many capability bits are **active low**. A zero says the facility exists. First establish that the board defines the register. A write to find out whether something responds might reset a device, change a bank or switch off the computer.

| Read port | Field | Interpretation |
|---|---|---|
| `0024h` | Bit 7 clear | The power capability in bit 3 is defined |
| `0024h` | Bits 6, 5, 4 clear individually | Additional display register readback, monitor power control, free-running timer respectively |
| `0024h` | Bit 3 clear when valid | Software main power-off available |
| `0024h` | Bit 2 clear on boards defining the field | DMA address carries across 16 MiB |
| `0025h` | Bit 7 clear | NMI delivery mask exists |
| `020Dh` | Bit 7 clear | The selected internal floppy drive can report its type |
| `0470h` | Bit 7 clear | Built-in high-resolution display |
| `0491h` | Bit 7 clear | Extended memory-card registers |
| `04B0h` | Bits 7–4 clear individually | Compressed audio, double speed, multiple sessions and software tray control |
| `04C8h` | Bit 7 clear | CD cache control |
| `0510h` | Bit 7 clear | Separate 16-bit recording and playback path |
| `05ECh` | Bit 7 clear | High-speed selection |
| `05EDh` | Bit 7 clear | Bits 6–0 report maximum processor MHz |
| `05EEh` | Bit 7 clear | Video cache control |
| `0A0Dh` | Bit 7 clear | Buffered serial interface |
| `0C34h` | Bit 7 clear | SCSI word DMA supported. CX can support it even with this bit high. |

Consider the Marty 2 value `2Fh` at `0024h`. It has bits 7, 6 and 4 clear. The power indicator is meaningful, the display readback facility exists and the microsecond counter runs. Bit 3 is high, so ordinary software main power-off is unavailable. The same machine can return `10h` at `05EDh` and `FFh` at `05ECh`. It reports 16 MHz without offering a high-speed switch.

Port `05E8h` reports installed MiB on the 1F family and many descendants. The early field has five bits. The ME/MA/MX generation extends it to seven. The original machines lack this indication. A stock 2 MiB Marty 2 reads `FFh` there. On a Marty with extra RAM the expansion hardware can supply the reading. Masking every response with `7Fh` would turn a missing device into a fictitious 127 MiB machine.

## Memory modules and the cost of speed

The first tower has three RAM sockets with different row-select wiring. With 1 MiB on the board, the first socket fills the next megabyte, and the next two can extend memory to 4 and 6 MiB. On the 1F and 2F generation the controller can pack a mixture of 1 and 2 MiB modules above the built-in memory, even across a vacant slot. A 2 MiB board with 1, 2 and 2 MiB installed therefore presents 7 MiB in sequence.

Available physical address space, installed capacity and supported module combinations are different limits. A UX with 2 MiB on the board and an 8 MiB expansion reaches 10 MiB. Above that the first video window begins. On later wide machines, more address lines permit larger banks. A Pentium's 64-bit data path can require matched pairs of narrower modules to fill a full bank. With 8 MiB built in and four 32 MiB modules, a fully expanded HB or HC can reach 136 MiB. Seven bits cannot represent that number directly. The encoding of such large configurations at `05E8h` is uncertain. Avoid computing an upper memory address from this field alone.

Early boards use fixed or board-specific delay controls. The original generation has a wait register at `05E0h`. The 10F family has separate main and video wait controls at `05E2h` and `05E6h`. These are configuration registers for particular memory hardware. A delay value copied from another board may violate the access time of its RAM. On UX, **writing** bit 0 at `0030h` controls the low-speed memory facility. This is independent of the ID returned on reads. The low-speed setting permits external memory inhibit and imposes two-wait RAM access.

The CX and several later systems provide a single speed choice at `05ECh`. With the feature present, write bit 0 clear for compatibility or set for high speed. On CX, the compatibility figures of three waits for main RAM and six for video become zero and three. The SCSI DMA period also falls from about 2.0 to 1.65 µs. The FAST lamp can therefore change without changing the nominal 16 MHz processor clock.

## What changes inside a 486

A 386 can overlap instruction fetch with execution, yet even a small loop can continually need external instruction bytes. The original 486 places an 8 KiB unified cache on the processor. Both instructions and data use it. A common arrangement has four possible locations, or **ways**, for each group of addresses. With a 16-byte **line**, the unit of refill, there are `8,192 / (4 × 16) = 128` sets. In a simple physical index, bits 3–0 choose the byte in the line and bits 10–4 choose the set. Higher address bits form the identifying tag.

Addresses `00001000h` and `00001800h` differ by 2,048 bytes. They select the same set but can occupy different ways. Five frequently read lines at this spacing can continually displace one another even though their combined data occupy only 80 bytes. A fast sequential loop and a slower strided loop can therefore use the same total storage.

The early write-through cache sends a changed value to memory as well as updating a matching cached copy. A write buffer can let the CPU proceed before the external cycle finishes. Reading an ordinary RAM byte again is safe if all bus owners observe the cache rules. Reading a device register again may need a fresh peripheral operation on every access. The board controls which memory is eligible for fills.

### Processor and board controls

In `CR0`, bit 30 is cache disable (`CD`) and bit 29 is not-write-through (`NW`). Normal caching uses both clear. Setting CD prevents new fills. Lines already present can still supply hits, which is why a change of policy can need an explicit cache operation. `INVD` discards contents. `WBINVD` writes back modified lines where required before invalidating. Discarding dirty data loses changes on a write-back design. Page attributes add write-through and cache-disable choices. An external cache-enable input also qualifies transfers.

The HR adds another set of conditions.

| Control | Effect in high-speed operation |
|---|---|
| `00C0h` bit 0, CMEN | Allow processor caching of eligible memory |
| `00C0h` bit 1, RPINH | Inhibit replacement |
| `00C2h` bit 3, SDMOD | Diagnostic data-cache use with instruction fetches from main memory |
| `05EEh` bit 0, VCMEN | Permit eligible video accesses to use the cache |
| `04C8h` bit 0 | Enable CD cache on equipped systems. This is a separate drive facility. |

Switching speed can change these linked enables. The UR shares the processor and video cache controls but lacks the HR's CD cache facility. Check the state again after a speed change. A compatibility startup can leave a perfectly functional 486 running without cache fills.

Consider what happens when the CPU has cached RAM at `000F8000h` and the board switches that address back to ROM. Without invalidation a cache hit would still return RAM. The HR purges cached data on switching back to the ROM or graphics overlays, when the relevant cache or high-speed enables are removed, and for certain changes between alternate VRAM views. Sprite drawing and video capture can change VRAM without stores by the CPU. The board excludes conflicting video caching during that work. This is a practical example of **coherence**, the requirement that different paths to a byte agree about its latest value.

### A faster core behind a slower bus

The 486 pipeline can finish many simple instructions at one per clock after filling, provided there are no dependencies or stalls. `BSWAP` reverses the four bytes of a register. `XADD` exchanges and adds, and `CMPXCHG` compares with an accumulator and conditionally replaces a destination. These instructions can shorten common sequences. A locked update to shared memory can still occupy the external bus.

A 66 MHz DX2 uses about 33 MHz externally. A 100 MHz DX4 uses roughly three core cycles per external cycle. Multiplication helps most when the working set is already inside the processor. A string of uncached reads from a controller cannot run at the multiplied core rate.

A first-generation Pentium has separate 8 KiB instruction and data caches, a 64-bit external data path and two integer pipelines. The first, U, handles the full range of operations. The second, V, can take a suitable independent instruction beside the first. A dependency, a branch prediction miss or a cache miss can prevent pairing. The 90 MHz version uses a 60 MHz external clock. Its time-stamp counter, read with `RDTSC` into `EDX:EAX`, measures processor ticks. A counter difference depends on instruction ordering and interrupt time as well as the operation being measured. Compare it with a board timer when a real duration matters.

## Reset is a board operation

On a full system reset, mapping controls and peripherals return to their startup arrangements. A processor reset has a smaller scope. A drive can still be active and an interrupt controller can still have an input in service. Firmware distinguishes several paths by reading `0020h` once and saving the result.

| Read bit | Cause |
|---:|---|
| 0 | Software processor reset. Clears on read. |
| 1 | CPU shutdown reset. Clears on read. |
| 2 | On boards such as the UX, a software power-off reset. This indication survives the read. |

The low two bits are clear after power-on or system reset. A write has a different layout. Bit 7 controls NMI-vector protection. Bit 0 requests processor and numeric-unit reset. Bit 6 is the power-off request on supporting systems. A second power register at `0022h` uses bit 6 for system power and, on equipped models, bit 7 to turn off a compatible monitor. A UX power-off reset also restores the low memory selectors. Do not expect every chassis to respond to a power request in the same way.

For a controlled processor restart, finish device transactions first, ensure no DMA is active and mask ordinary interrupts at their controllers. Preserve any information the next startup will need outside the changing mappings. The reset request is followed immediately by `HLT` so that no unrelated program work runs in the short interval before reset. Startup returns the reset control to zero. An ordinary far jump to ROM alone would leave the processor in its old mode, with old page tables and old interrupt state. That is why the reset circuit matters.

When the firmware takes control, one of its first visible jobs is to put a picture on the monitor. To do that it must establish a clock, a line length and a sequence of pulses. The next chapter follows those signals to a single bright dot.

---

[← Measuring time](FM-Towns-Hardware-Guide-05) · [Guide contents](FM-Towns-Hardware-Guide) · [The raster and the display clock →](FM-Towns-Hardware-Guide-07)
