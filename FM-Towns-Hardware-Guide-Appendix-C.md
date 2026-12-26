# Appendix C. Clocks, units and calculations

The word *cycle* can mean one crystal period, a complete bus transaction, a loop through all the sound channels or one turn of a disk. Name the event before using its frequency. The tables give nominal rates unless a particular machine or measurement is identified.

## Periods that recur throughout the machine

| Circuit or event | Rate | Time for one event | Where it matters |
|---|---:|---:|---|
| Original 386 clock | 16 MHz | 62.5 ns | [Instruction and bus timing](FM-Towns-Hardware-Guide-03) |
| Original expansion clock | 8 MHz | 125 ns | [Wait and ownership signals](FM-Towns-Hardware-Guide-21) |
| Serial timer input | 1.2288 MHz | 813.802 ns | [Serial divisors](FM-Towns-Hardware-Guide-19) |
| System counters 0–2 | 307.2 kHz | 3.255208 µs | [Timeouts and buzzer](FM-Towns-Hardware-Guide-05) |
| Later free-running counter | 1 MHz | 1 µs | [Elapsed time](FM-Towns-Hardware-Guide-05) |
| Calendar reference | 32,768 Hz | 30.518 µs | [Update pulses](FM-Towns-Hardware-Guide-05) |
| Calendar D0 output | 1,024 Hz | 976.5625 µs | [Update phase](FM-Towns-Hardware-Guide-05) |
| Standard 640 × 480 dot | 25.175 MHz | 39.722 ns | [800-clock line](FM-Towns-Hardware-Guide-07) |
| Television line, nominal | 15.734 kHz | 63.56 µs | [Marty output](FM-Towns-Hardware-Guide-07) |
| Television field, nominal | 59.94 Hz | 16.683 ms | [Page exchange](FM-Towns-Hardware-Guide-09) |
| FM operator pass | 8 MHz / 144 | 18 µs | [Pitch and timer A](FM-Towns-Hardware-Guide-11) |
| FM timer B tick | 8 MHz / 2,304 | 288 µs | [Longer intervals](FM-Towns-Hardware-Guide-11) |
| Wave playback interval | 8 MHz / 384 | 48 µs | [One position advance per channel](FM-Towns-Hardware-Guide-12) |
| Original mono input at maximum rate | 19.2 kHz | 52.083 µs | [Sampling queue](FM-Towns-Hardware-Guide-13) |
| CD stereo sample frame | 44.1 kHz | 22.676 µs | [Two 16-bit values](FM-Towns-Hardware-Guide-14) |
| Single-speed CD sector | 75 Hz | 13.333 ms | [588 stereo frames or one data sector](FM-Towns-Hardware-Guide-14) |
| 2HD floppy revolution at 360 rpm | 6 Hz | 166.667 ms | [Rotational delay](FM-Towns-Hardware-Guide-15) |
| 2DD revolution at 300 rpm | 5 Hz | 200 ms | [Track capacity](FM-Towns-Hardware-Guide-15) |
| Keyboard wire bit | 9,600 bit/s | 104.167 µs | [Eleven bits per frame](FM-Towns-Hardware-Guide-18) |
| MIDI wire bit | 31,250 bit/s | 32 µs | [Ten bits per byte](FM-Towns-Hardware-Guide-20) |

The two 8 MHz sound calculations give an exact ratio of eight FM passes to three wave advances over 144 µs. A ratio gives the rate at which event counts catch up. It does not establish that the circuits start together or that a register write will affect both on the same edge.

## Which count goes in the register?

| Quantity wanted | Value to program | Frequent error |
|---|---|---|
| `N` main DMA units | `N − 1` | Counting bytes when word mode is active |
| `N` binary PIT clocks | `N`, with zero for 65,536 | Using the DMA convention |
| `N` microseconds on Timer II | `N`, with zero for 65,536 | Treating the readback as time remaining |
| `N` dot clocks on a standard line | `HST = N − 1`, subject to valid parity and range | Using visible pixels as the whole line |
| `N` half-lines on the standard display | `VST = N − 1` | Entering whole lines |
| `N` sprite records | First index `1024 − N` for 1 through 1,024 records | Writing zero to request an empty list |
| `N` FM timer A ticks | `1024 − N` | Entering a countdown value in an up-counter |
| `N` FM timer B ticks | `256 − N` | Applying the 18 µs unit instead of 288 µs |
| `N` CD sectors starting at block `L` | First `L`, last `L + N − 1`, then convert both to the required disc addresses | Sending the first block after the range |
| `N` bytes at a constant bit rate `R` using 8N1 | Allow at least `10 × N / R` seconds | Ignoring start and stop bits |

## Units that change at an interface

**Page.** A 386 page is normally 4 KiB. A video page is a region that can supply a picture. An FM-R page selection and a sprite drawing half each have their own mapping. Identify the selecting register before multiplying a page number by a size.

**Address.** A program pointer, a physical byte, a CRTC fetch group and a sector number can all identify the same eventual data at different stages. A 386 selector index uses eight-byte entries. A standard split video start uses four-byte groups. A combined start uses eight-byte groups. The calendar uses nibble addresses. None of these units follows automatically from the CPU's bus width.

**Frame.** A monitor frame can take one or two fields. A sound frame holds all channels at one sample time. A compact disc time address has 75 frames per second, each containing 98 physical recording frames. An asynchronous serial frame has a start bit, data, optional parity and a stop interval. Always include which device supplies the rate.

**Ready.** A transmit register may have space while a byte is still on the wire. A drive can accept a new command while a previous reply remains unread. A sector can be ready while its destination in RAM is still untouched. Name the producer, the buffer and the consumer before deciding what can happen next.

**Active.** A low-true connector signal can become a one in a status register. A control field called a mask can use one to enable or one to disable. PIT channels 0 and 1 have separate enables at bits 0 and 1 of `0060h`. Both reach IRQ0. Either one needs the same master PIC mask bit, bit 0, cleared for delivery.

## A quick route from a symptom to a circuit

| Question | Start here | Then check |
|---|---|---|
| Why did execution return to ROM? | [Exception delivery](FM-Towns-Hardware-Guide-02) | [Reset causes](FM-Towns-Hardware-Guide-06) |
| Why does a buffer move when a register changes? | [Low windows and SX mapping](FM-Towns-Hardware-Guide-03) | [Card banks](FM-Towns-Hardware-Guide-17) |
| Why does an interrupt repeat or disappear? | [Request, mask and service state](FM-Towns-Hardware-Guide-04) | [Reads that consume state](FM-Towns-Hardware-Guide-Appendix-B) |
| Why is a picture steady but shifted? | [Timing and fetch origin](FM-Towns-Hardware-Guide-07) | [Row step and pixel format](FM-Towns-Hardware-Guide-08) |
| Why does only every second picture change? | [Drawing and page exchange](FM-Towns-Hardware-Guide-09) | [A complete field schedule](FM-Towns-Hardware-Guide-23) |
| Why is the pointer separate from the page? | [High-resolution controller](FM-Towns-Hardware-Guide-10) | [Standard sprite drawing](FM-Towns-Hardware-Guide-09) |
| Why does a voice change pitch or become quiet? | [FM operators](FM-Towns-Hardware-Guide-11) or [sample steps](FM-Towns-Hardware-Guide-12) | [Mixer and output gates](FM-Towns-Hardware-Guide-13) |
| Why does a read finish with missing bytes? | [DMA units and completion](FM-Towns-Hardware-Guide-04) | [CD](FM-Towns-Hardware-Guide-14), [floppy](FM-Towns-Hardware-Guide-15) or [SCSI](FM-Towns-Hardware-Guide-16) |
| Why does the system skip a disk that can be read later? | [Startup search and first record](FM-Towns-Hardware-Guide-22) | [Controller and drive type](FM-Towns-Hardware-Guide-15) |
| Why does a cable carry the right data but fail to work? | [Serial and parallel handshakes](FM-Towns-Hardware-Guide-19) | [Contact assignments](FM-Towns-Hardware-Guide-Appendix-A) |

---

[← Port and event index](FM-Towns-Hardware-Guide-Appendix-B) · [Guide contents](FM-Towns-Hardware-Guide)
