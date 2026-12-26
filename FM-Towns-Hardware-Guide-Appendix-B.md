# Appendix B. Port and event index

An address alone is an incomplete description of an operation. Check the board, the width, the direction and any earlier selector write. The tables group related addresses. A range need not decode every byte, and a pair of byte registers need not accept a single word access. A dash indicates no ordinary operation described here. The chapter links give the timing and programming sequence.

## The system board

| Port | Read | Write | Chapter |
|---|---|---|---|
| `0000h`, `0010h` | Master or slave requests or service bits, or poll with acknowledgment | PIC commands | [4](FM-Towns-Hardware-Guide-04) |
| `0002h`, `0012h` | Interrupt masks | Initialization data or masks | [4](FM-Towns-Hardware-Guide-04) |
| `0020h` | Reset cause, low two causes clear | NMI vector protect, power request, CPU reset | [6](FM-Towns-Hardware-Guide-06) |
| `0022h` | — | Main and monitor power where available | [6](FM-Towns-Hardware-Guide-06) |
| `0024h`, `0025h` | Board facilities, NMI capability | — | [6](FM-Towns-Hardware-Guide-06) |
| `0026h` | Microseconds, one 16-bit read including `0027h` | — | [5](FM-Towns-Hardware-Guide-05) |
| `0028h` | NMI mask | NMI gate, bit 0 | [4](FM-Towns-Hardware-Guide-04) |
| `0030h`, `0031h` | Machine identity | UX memory timing at `0030h` | [6](FM-Towns-Hardware-Guide-06) |
| `0032h` | Serial identity bit | Select, reset and clock | [6](FM-Towns-Hardware-Guide-06) |
| `0040h`, `0042h`, `0044h` | PIT 0–2 counts | Period, timeout and buzzer counts | [5](FM-Towns-Hardware-Guide-05) |
| `0046h` | — | First timer block mode or latch | [5](FM-Towns-Hardware-Guide-05) |
| `0050h`, `0052h`, `0054h` | Second timer block | Serial clock at `0052h`, outer positions reserved | [19](FM-Towns-Hardware-Guide-19) |
| `0056h` | — | Second timer block mode or latch | [5](FM-Towns-Hardware-Guide-05) |
| `0060h` | Timeout and enable state | Periodic acknowledge, sound, interrupt enables | [5](FM-Towns-Hardware-Guide-05) |
| `0068h` | Interval Timer II flags, clears pending and overrun | Disable or start | [5](FM-Towns-Hardware-Guide-05) |
| `006Ah`, `006Bh` | Programmed interval | Low and high interval bytes | [5](FM-Towns-Hardware-Guide-05) |
| `006Ch` | Presence bit | Microsecond delay | [5](FM-Towns-Hardware-Guide-05) |
| `0070h`, `0080h` | RTC ready and data at `0070h` | Address or data, then strobes at `0080h` | [5](FM-Towns-Hardware-Guide-05) |
| `00A0h–00AFh` | Main DMA registers, status at `00ABh` clears completion bits | Four-channel controller | [4](FM-Towns-Hardware-Guide-04) |
| `00B0h–00BFh` | Expansion DMA, completion clear at `00BBh` where present | Same register offsets | [4](FM-Towns-Hardware-Guide-04) |
| `00C0h`, `00C2h` | Board cache state on equipped systems | Enable, replacement and diagnostics | [6](FM-Towns-Hardware-Guide-06) |

## Storage, memory selection and video

| Port | Read | Write | Chapter |
|---|---|---|---|
| `0200h` | Floppy status, acknowledges controller interrupt | Command | [15](FM-Towns-Hardware-Guide-15) |
| `0202h`, `0204h`, `0206h` | Track, sector and data | Track, sector and data. A data transfer services a pending byte request. | [15](FM-Towns-Hardware-Guide-15) |
| `0208h` | Drive status on equipped machines | Motor, side, density, clock and interrupt | [15](FM-Towns-Hardware-Guide-15) |
| `020Ch`, `020Dh`, `020Eh` | Type capability at `020Dh` and pair mapping at `020Eh` | Select and rotation at `020Ch`, pair map at `020Eh` | [15](FM-Towns-Hardware-Guide-15) |
| `0400h` | Legacy resolution indication, bit 0 zero on original board | — | [8](FM-Towns-Hardware-Guide-08) |
| `0404h` | Low memory selection | Main RAM or compatibility view | [3](FM-Towns-Hardware-Guide-03) |
| `0440h`, `0442h–0443h` | Selected raster register where readable | Byte selector, then data word | [7](FM-Towns-Hardware-Guide-07) |
| `0448h`, `044Ah` | Limited readback | Output selector and data | [8](FM-Towns-Hardware-Guide-08) |
| `044Ch` | Drawing state, page and digital palette change. Clears the change indication. | — | [9](FM-Towns-Hardware-Guide-09) |
| `0450h`, `0452h` | Sprite register access | Selector and byte data | [9](FM-Towns-Hardware-Guide-09) |
| `0458h`, `045Ah–045Bh` | Video write mask access | Half selector and mask word | [8](FM-Towns-Hardware-Guide-08) |
| `0470h–0477h` | High-resolution presence, capacity and register access | First extended selector and data | [10](FM-Towns-Hardware-Guide-10) |
| `0479h–047Fh` | Additional video facilities and register access | Second extended selector and data | [10](FM-Towns-Hardware-Guide-10) |
| `0480h`, `0484h` | Boot and dictionary selection, dictionary bank | Same controls | [3](FM-Towns-Hardware-Guide-03) |
| `0486h` | Marty block protection | Protect three 8 KiB blocks | [3](FM-Towns-Hardware-Guide-03) |
| `048Ah` | Card state, clears change indication | — | [17](FM-Towns-Hardware-Guide-17) |
| `0490h`, `0491h` | Bank and interface state where available | Bank and attribute selection | [17](FM-Towns-Hardware-Guide-17) |
| `04B0h` | Drive capabilities | — | [14](FM-Towns-Hardware-Guide-14) |
| `04C0h`, `04C2h` | CD master status, next reply byte | Interrupt control, command | [14](FM-Towns-Hardware-Guide-14) |
| `04C4h`, `04C6h` | Data at `04C4h` | Parameters and transfer start | [14](FM-Towns-Hardware-Guide-14) |
| `04C8h`, `04CCh`, `04CDh` | Cache facility, subcode status and symbol | Cache selection at `04C8h` | [14](FM-Towns-Hardware-Guide-14) |
| `FD90h`, `FD92h`, `FD94h`, `FD96h` | Palette access | Index, blue, red, green | [8](FM-Towns-Hardware-Guide-08) |
| `FD98h–FD9Fh` | Digital palette | Eight assignments | [8](FM-Towns-Hardware-Guide-08) |
| `FDA0h` | Live sync | Layer output gates | [7](FM-Towns-Hardware-Guide-07) |
| `FDA2h`, `FDA4h` | Extended gate readback and enable | Readback enable at `FDA4h` | [8](FM-Towns-Hardware-Guide-08) |

A Marty 2 can also return `00h`, `01h`, `03h` and `00h` at `0487h`, `0488h`, `0494h` and `0496h` respectively after startup. These are observed values after software writes, not identified controls for general use. Leave them undisturbed. The older `0400h` status does not replace the high-resolution check at `0470h`.

## Sound, controls and configuration

| Port | Read | Write | Chapter |
|---|---|---|---|
| `04A0h–04ADh` | Early musical interface | Dedicated slot layout | [20](FM-Towns-Hardware-Guide-20) |
| `04D0h`, `04D2h`, `04D6h` | Two controller inputs at `04D0h` and `04D2h` | Shared lines at `04D6h` | [18](FM-Towns-Hardware-Guide-18) |
| `04D5h` | Gate bits 1–0 | FM and PCM gates | [13](FM-Towns-Hardware-Guide-13) |
| `04D8h`, `04DAh`, `04DCh`, `04DEh` | Live FM status at `04D8h`, also captures a status copy | Two address and data pairs | [11](FM-Towns-Hardware-Guide-11) |
| `04E0h–04E3h` | Mixer settings | Even data ports, odd selectors. Write the selector first. | [13](FM-Towns-Hardware-Guide-13) |
| `04E7h`, `04E8h` | Remove the oldest mono sample at `04E7h`, check availability at `04E8h` | Clear queue at `04E8h` | [13](FM-Towns-Hardware-Guide-13) |
| `04E9h–04EBh` | Sound causes, region enables and PCM region flags. Reading `04EBh` clears all region flags. | Region enables at `04EAh` | [12](FM-Towns-Hardware-Guide-12) |
| `04ECh` | Control bits 7–6 | Output and level display | [13](FM-Towns-Hardware-Guide-13) |
| `04F0h–04F8h` | — | Wave channels, memory bank, run control | [12](FM-Towns-Hardware-Guide-12) |
| `0510h–0517h` | Later converter presence, interrupt causes and DMA state | DMA bank, control, count and address | [12](FM-Towns-Hardware-Guide-12) |
| `0518h–051Fh` | Format, buffer, level and sample access | Clock, converter, transfer, threshold and samples | [12](FM-Towns-Hardware-Guide-12) |
| `05C0h`, `05C2h` | Expansion NMI gate and cause | Gate at `05C0h` | [4](FM-Towns-Hardware-Guide-04) |
| `05C8h`, `05CAh` | Text-write indication clears at `05C8h` | Vertical interrupt clear at `05CAh` | [7](FM-Towns-Hardware-Guide-07), [8](FM-Towns-Hardware-Guide-08) |
| `05E0h`, `05E2h`, `05E6h` | Model-specific wait settings | Original or separate wait controls | [6](FM-Towns-Hardware-Guide-06) |
| `05E8h` | Installed memory on equipped boards | — | [6](FM-Towns-Hardware-Guide-06) |
| `05ECh–05EEh` | Speed facility, maximum MHz and video cache | Speed at `05ECh`, video cache at `05EEh` | [6](FM-Towns-Hardware-Guide-06) |
| `0600h`, `0602h`, `0604h` | Consume one keyboard byte, check status or read interrupt cause | Parameter, command, interrupt enable | [18](FM-Towns-Hardware-Guide-18) |
| `0606h` | Tuner buffer state where fitted | — | [21](FM-Towns-Hardware-Guide-21) |
| `0800h`, `0802h`, `0804h` | Printer status 1 and 2. Status 2 clears both latches. | Byte and strobe, initialization or DMA, interrupt enables | [19](FM-Towns-Hardware-Guide-19) |
| `0A00h–0A0Ah` even | Data at `0A00h` consumes one byte, status at `0A02h` clears synchronous detection. Modem lines, cause and route follow. | Data, mode or command, clocks, enables and route | [19](FM-Towns-Hardware-Guide-19) |
| `0A0Ch–0A0Eh` | FIFO mode, presence and state | Mode and queue reset | [19](FM-Towns-Hardware-Guide-19) |
| `0C30h`, `0C32h`, `0C34h` | SCSI data with automatic handshake, bus status with parity clear, word capability | Selection or data, control | [16](FM-Towns-Hardware-Guide-16) |
| `0E50h–0E6Fh` | Musical serial groups at eight-port spacing | Two transmitters per populated group | [20](FM-Towns-Hardware-Guide-20) |
| `0E70h–0E77h` | Serial requests low, timer requests high, counter data | Shared masks and timer | [20](FM-Towns-Hardware-Guide-20) |
| `3000h–3FFEh` even | Retained byte `(port − 3000h) / 2` | Same byte | [3](FM-Towns-Hardware-Guide-03) |

## When an observation changes the device

A read can answer a question and consume the evidence at the same time. Three habits help when several pieces of software share the board.

- **Save one snapshot.** A read of `00ABh` or `04EBh` can report several channels. Give each interested handler its part of that snapshot. Reading separately can make a later handler miss the only indication.
- **Distinguish a latch from a queue.** Two changes to the card socket can produce one change bit. Two keyboard bytes must be read twice, each time with data available. Four bytes of a CD reply have an order. Polling a data port is itself a transfer.
- **Keep a copy of write controls.** A read of `0020h`, `0060h`, `04C0h`, `0C32h` or `FDA0h` cannot be treated as a saved control byte. Read the status once and construct the next command from the defined write fields.

The other important controls are **memory addresses**. The FM-R registers around `000CFF80h` are reached with memory instructions while the compatibility view is active. For example, a read at `000CFF98h` can start the buzzer. Some functions also have I/O aliases. The matching low digits alone do not guarantee an alias. For the buzzer, use the memory address above.

| FM-R I/O positions | Corresponding memory locations | Function |
|---|---|---|
| `FF81h–FF83h` | `000CFF81h–000CFF83h` | Plane mask, display mode and CPU page |
| `FF94h–FF95h` | `000CFF94h–000CFF95h` | Character code high and low. The low byte resets the row. |
| `FF96h–FF97h` | `000CFF96h–000CFF97h` | Left and right pattern bytes. The right-byte access advances the row. |
| `FF99h` | `000CFF99h` | Character RAM or font window selection |

---

[← Connector reference](FM-Towns-Hardware-Guide-Appendix-A) · [Guide contents](FM-Towns-Hardware-Guide) · [Clocks, units and calculations →](FM-Towns-Hardware-Guide-Appendix-C)
