# 20. The musical interface

An external instrument can sustain a sound for several seconds after receiving only a few bytes. Those bytes describe an action. The instrument supplies its own oscillators, samples, envelopes and output circuit. If a cable is unplugged after the start command, a sustained sound may continue because the matching release never arrives.

The **Musical Instrument Digital Interface** (MIDI) carries these messages. On the Towns, a dedicated card can provide the serial links and a timer to schedule the messages. An instrument can also be present on the card itself. It is useful to trace three independent paths through such a system.

1. The timer tells the program *when* to queue the next action.
2. A serial transmitter decides when a byte can actually leave.
3. The receiving instrument produces audio. Its line output must reach a listening or recording path.

A board that supplies only the second path cannot add another sound source to the internal mixer by itself.

## The link and its time budget

A conventional MIDI cable carries a one-way current-loop signal. The sender switches current in a pair of wires. At the receiver a light-emitting diode passes pulses to a light sensor. This optical isolation lets the two circuits work without a shared signal ground. A separate return link is needed for replies. An OUT connector sends the local stream. An IN connector receives a stream. A THRU connector, if provided, repeats incoming data for another receiver. It does not merge them with local output.

The wire rate is 31,250 bit/s in 8N1 format. One bit lasts 32 µs, a character 320 µs. A three-byte message takes 960 µs. The absolute limit on a single link is 3,125 bytes per second. Eight such messages queued on one link occupy 7.68 ms. A second independent transmitter can reduce the time taken to send a large group of messages, provided the receivers are split between the outputs.

![Two independent transmit paths convert parallel writes into serial frames while a separate timer requests work](https://raw.githubusercontent.com/wiki/drhelius/Geartowns/hardware-guide/figures/midi.svg)

*Figure 20.1. The lower timeline compares two output schedules. Simultaneous queue insertion does not mean simultaneous reception.*

Most messages begin with a **status byte** with bit 7 set. Following data bytes keep bit 7 clear. A channel message puts its operation in the high nibble and a logical channel from 0 to 15 in the low nibble. A user interface usually calls these channels 1 through 16. The channel number chooses a part inside the receiving system. The physical output chooses which cable receives it.

| Status high nibble | Data bytes | Action |
|---|---:|---|
| `8h` | 2 | Release a key, with a release velocity |
| `9h` | 2 | Start a key with a velocity. Velocity zero acts as release. |
| `Ah` | 2 | Pressure on one key |
| `Bh` | 2 | Change a numbered controller |
| `Ch` | 1 | Select an instrument program |
| `Dh` | 1 | Pressure for a whole channel |
| `Eh` | 2 | Pitch wheel, least significant seven bits first |

A pitch-wheel value illustrates why byte packing matters. The center is 8,192 in a 14-bit range. Its two data bytes are `00h 40h`, since `0 + 128 × 64 = 8,192`. The receiving instrument sets the amount of pitch change represented by the end values.

Successive events with the same channel status can omit the repeated status on a live link. The receiver remembers the last one. This **running status** saves one byte or 320 µs per repetition. Keep that state per output. A receiver on cable B has no knowledge of the last status sent on cable A.

Status bytes `F0h–F7h` concern whole-system functions and cancel channel running status. A system-exclusive transfer opens with `F0h` and normally ends with `F7h`. Its contents can configure one family of instruments. Real-time messages in the `F8h–FFh` range can appear between other message bytes without canceling the partial message. For example, `F8h` is a synchronization clock, `FAh` starts, `FBh` continues and `FCh` stops. A parser that blindly takes the next two bytes after every channel status can turn a clock pulse into a data value.

## Which interface is fitted?

The FMT-401 belongs to the dedicated slot of the 1F, 2F, 1H and 2H generation. The FMT-40x family also includes general expansion interfaces and the FMT-403 and 403A with sound generation on the board. A dedicated slot and the general expansion bus use different address assignments. A device offering the same round connectors may implement an entirely different host protocol.

The general interface organizes ports in groups of eight. Each populated group supplies two transmit paths and one input. Up to four groups fit the layout, for eight outputs and four inputs. This is the address capacity. The cabinet, expansion unit and installed cards determine how many are actually present.

| Function | First general group | Early dedicated layout |
|---|---|---|
| A data, A status/control | `0E50h`, `0E51h` | `04A8h`, `04A9h` |
| Receive queue, queue status/control | `0E52h`, `0E53h` | `04AAh`, `04ABh` |
| B data, B status/control | `0E54h`, `0E55h` | `04ACh`, `04ADh` |
| Shared output requests and enables | `0E70h` | `04A0h` |
| Input and pedal requests and enables | `0E71h` | `04A1h` |
| Timer requests and enables | `0E73h` | `04A3h` where provided |
| Three counters and timer control | `0E74h–0E77h` | `04A4h–04A7h` where provided |

For the next general group add `08h` to the first three rows only. Output C therefore takes data at `0E58h` and output D at `0E5Ch`. The request and timer ports remain shared. Leave the two unused positions at the end of each group alone.

An alternative **RS-MIDI** adapter uses the computer's serial interface with suitable timing and electrical conversion. The ordinary 1.2288 MHz timer source cannot produce exactly 31,250 bit/s with an integer divisor at ×16. The required divisor would be 2.4576. An adapter with its own clock solves that problem and supplies the required line interface. A passive change of plug cannot do either job. The built-in USART is then occupied, just as when using a modem.

## Sending and receiving on the card

The two card ports follow the 8251 programming sequence. In the first group the data and status/control ports are adjacent bytes, unlike the even spacing at the motherboard USART. Starting from an unknown, idle state, write `00 00 00 40` to the desired control port, then mode `4Eh`. Command `37h` enables receive and transmit on A. Command `33h` on B leaves its receiver disabled. With ×16 timing a 500 kHz reference gives exactly the desired 31,250 bit/s.

An idle initialized transmitter can show `05h`, holding register ready and transmitter empty. Test the bits needed for the operation. An unconnected port returning `FFh` has both those bits set too. Confirm the board and plausible status first. To send a byte by polling, wait for the interface's transfer-in-progress indication to clear and for TxRDY at the selected transmitter. Write one byte. Apply a timeout to the wait.

The input buffer at `0E52h` is a different path from the transmit holding register. Bit 0 written to `0E53h` controls the FIFO. On read, bit 0 is used as a transfer-busy indication and bit 1 high indicates an empty receive FIFO. A typical idle value is `02h`. Input handling treats bit 2 as an exceptional condition requiring recovery. Its exact electrical cause is less certain. Preserve the status before draining available input and resynchronize at a suitable status byte after a loss of framing.

### Using IRQ4 without a continuous interrupt

At `0E70h` a one **written** enables a transmitter request. A zero **read** identifies a requesting output. The low bit belongs to A. `0E71h` has the same polarity for the four inputs in the low nibble and four pedal indications in the upper nibble. A pedal is an independent switch input to the card. Do not interpret that bit as a byte already received over the serial cable.

Keep a software copy of both enable bytes. Intersect the inverted status with that copy. This works even if a particular revision exposes a ready condition while it is masked. For each enabled, ready output, put its next queued byte into the holding register. When the queue is empty, turn off its enable. A constantly empty transmitter is constantly ready. Sending an EOI alone can produce another IRQ4 as soon as the handler returns.

When software queues new data, arrange for a first write or re-enable ready service. A producer and the interrupt handler must agree on who changes the enable bits. Otherwise the handler may see an empty queue, the producer may insert a byte, and the handler may then turn off the only interrupt that could send it. Protect the brief queue and mask update together.

## The timer on IRQ5

The card supplies an 8253-style counter block separate from the six system counter positions. The programmed intervals fit a 500 kHz input, or 2 µs per tick. The exact timer address decoding on the earliest dedicated card remains uncertain. The first two outputs feed timer service. In contrast with the active-low serial request bytes, bits 0 and 1 of `0E73h` are active-high timer indications. Writing these bits enables the corresponding timer interrupts. Check both indications in a single handler.

A common use is to rearm a mode 0 counter for every deadline. Write `30h` to `0E77h` for counter 0, then the low and high count bytes to `0E74h`. For counter 1 use `70h` and `0E75h`. At expiry the output rises. Reprogramming mode 0 brings it down. A driver can service the request by rearming the counter before the EOI. A read of the request byte alone should not be relied on to rearm anything.

A **sequencer** is a program that releases events on a musical time grid. Its internal time unit can be much finer than the synchronization pulses sent on a cable. Suppose it wants 96 ticks per quarter note at 120 quarter notes per minute. One quarter lasts 0.5 s. One tick is about 5.20833 ms.

`count = 500,000 × 60 / (120 × 96) = 2,604⅙`

A reload of 2,604 is `0A2Ch`. Five intervals of 2,604 clocks and one of 2,605 use exactly 15,625 clocks. This spreads the rounding error over six periods. It does not compensate for time spent reaching the handler. If a new count always starts 50 µs late, that extra delay adds 4.8 ms per quarter. A latched mode 0 counter can show how far past zero it has gone. Reduce the next wait accordingly, allowing for the time spent programming it. Keep the intended deadlines separate from the time of each interrupt.

The MIDI synchronization stream uses 24 clocks per quarter. In this example one cable clock belongs every fourth internal tick. Queueing it must respect message ordering, and the wire still takes 320 µs to carry it. The timer gives the intended instant. The transmitter determines the earliest possible instant at the receiving end.

---

[← Serial links, modems and printers](FM-Towns-Hardware-Guide-19) · [Guide contents](FM-Towns-Hardware-Guide) · [Expansion buses and connectors →](FM-Towns-Hardware-Guide-21)
