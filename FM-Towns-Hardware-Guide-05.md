# 5. Measuring time

A disk operation needs a deadline. A buzzer needs a repeating wave. A calendar must advance while the computer is off. All three jobs involve counting clocks, but each needs a different answer. For the disk, one bit indicating a missed deadline may be enough. For the buzzer, the exact spacing between edges matters. For the calendar, the count must survive a loss of main power.

## Counters and their outputs

The original Towns contains two programmable interval timer (PIT) blocks of the 8253 type. Each has three counters and one control port. A counter accepts a starting value called the **reload count**. Input clocks advance it. The selected mode determines when the output pin, called OUT, rises and falls. Software can read a counter even when its output is connected to another circuit.

| Channel | Count port | Control port | Clock and job |
|---:|---|---|---|
| 0 | `0040h` | `0046h` | 307.2 kHz, periodic interrupt |
| 1 | `0042h` | `0046h` | 307.2 kHz, I/O timeout |
| 2 | `0044h` | `0046h` | 307.2 kHz, buzzer |
| 3 | `0050h` | `0056h` | Reserved |
| 4 | `0052h` | `0056h` | 1.2288 MHz, serial interface clock |
| 5 | `0054h` | `0056h` | Reserved |

The two control ports each select *local* counter 0, 1 or 2. Thus overall channel 4 is counter 1 of the second block. The board does not offer a general external gate input for software to pulse. Keep at least 1.3 µs between successive PIT accesses, including the two bytes of a reload.

A control write has four fields.

| Bits | Meaning |
|---|---|
| 7–6 | Local counter number. `11` has no counter and is not a three-counter readback command here. |
| 5–4 | `00` latch, `01` low byte, `10` high byte, `11` low then high |
| 3–1 | Operating mode |
| 0 | Zero selects binary, one selects four decimal digits encoded one per four-bit nibble |

Binary zero as a full reload represents 65,536 ticks. Decimal zero represents 10,000. For a two-byte count write, send the low and high byte to **the same port**. Writing the high byte to the next counter's port would leave the first count incomplete.

### One deadline and one repeating wave

In **mode 0**, programming the mode brings OUT low. After the new count loads, the counter descends to zero, then OUT rises and remains high. The count can continue through zero while OUT stays high. A new count starts another timeout. A 10 ms deadline on channel 1 needs `307,200 × 0.010 = 3,072` clocks. Send `70h` to `0046h`, then `00h` and `0Ch` to `0042h`. The physical timeout also includes the alignment of the count load to the input clock.

In **mode 3**, OUT begins high. For an even count `N` it is high for `N/2` clocks and low for `N/2`. An odd count gives the high half one extra clock. With five it stays high for three clocks and low for two. The full period is still five clocks. Channel 0 with `36h` at `0046h` and count `0C00h` produces 100 complete periods per second. The same count on channel 1 in mode 0 expires just once.

![A mode 3 count of five and a separate example of a second timer expiry before acknowledgment](https://raw.githubusercontent.com/wiki/drhelius/Geartowns/hardware-guide/figures/counters.svg)

*Figure 5.1. Above, the odd reload divides one period unequally. Below, two events can leave a single active request. The two examples have independent time scales.*

An 8253 in mode 3 counts roughly twice as fast as the input clock during each half. With odd reload 5 the classic 8253 sequence is `5, 4, 2` while high and `5, 2` while low. It subtracts one first in the high half and three first in the low half. Compatible implementations can differ in the count visible during an odd period. The output duty cycle is the useful guarantee. A count read without information about the half-cycle can be ambiguous.

Other 8253 encodings describe a hardware-triggered one-shot (1), a periodic rate generator with a short low pulse (2), and software- and hardware-triggered strobes (4 and 5). A strobe is a pulse lasting one input clock at the end of the count. The chip also accepts encodings 6 and 7 for modes 2 and 3. On the Towns, use the board assignments above and program the expected mode explicitly. Hardware trigger modes need a suitable gate signal, and a reserved channel is not a spare system timer.

### Reading a moving counter

Suppose the count descends from `0100h` to `00FFh` between two reads. The earlier low byte and the later high byte would give `0000h`. Request a **latch** instead. This captures the count in a temporary register without stopping the clock. Write the channel selection with bits 5–4 zero to its control port, then read the byte or pair in the configured format. For channel 1 programmed as above, write `40h` to `0046h`, then read `0042h` twice. Finish both reads before requesting another latch. Keep other readers away from the same byte sequence.

## The timeout latches

A rising edge on OUT0 or OUT1 can set a separate board latch. It stays set even when that source is masked. Port `0060h` lets software distinguish the remembered event from the permission to interrupt. The port uses different bit layouts in the two directions.

| Read bit | State | Write control |
|---:|---|---|
| 0 | Channel 0 elapsed | Write bit 7 as one to clear this latch |
| 1 | Channel 1 elapsed | Reload channel 1 or reprogram it to bring OUT1 low |
| 2 | Channel 0 interrupt enabled | Write bit 0 |
| 3 | Channel 1 interrupt enabled | Write bit 1 |
| 4 | Sound output selected | Write bit 2 |

The contribution to IRQ0 is `(elapsed0 AND enable0) OR (elapsed1 AND enable1)`. The sound bit gates the buzzer independently. A programming change can itself raise an output. After establishing a new periodic mode, clear any stale event before admitting it to the processor.

For example, read value `0Dh` has both enables set, sound off and channel 0 elapsed. Copying that byte back would lose the channel 1 enable, switch on sound and leave the elapsed bit pending. To clear channel 0 and retain the three controls, form `80h OR ((status >> 2) AND 07h)`, giving `83h`. Keep this operation together if another handler can change sound or timers.

A Marty 2 can reach startup software with `07h` in this register. Both elapsed bits are then set and only channel 0 is enabled. Enabling channel 1 without initializing it can expose a timeout that predates the operation being timed.

## Interval Timer II

The 10F generation introduced a second periodic source with a 1 µs unit. It shares IRQ0 with the earlier timer latches. **Interval Timer II** is separate from PIT channel 2, which still makes sound.

- Port `006Ah` holds the low byte of the interval and `006Bh` its high byte. The value is in microseconds, with zero encoding 65,536 µs. Reads give the programmed interval.
- At `0068h`, write `80h` to disable or `00h` to enable. Read bit 7 shows disable, bit 6 pending and bit 5 overrun. A read clears pending and overrun.
- An overrun means at least one more interval elapsed while pending was already set. It cannot say whether the processor missed one interval or fifty.

On a Marty 2, disabling stops the count and discards a pending event. Enabling from that state starts a full interval. Writing enable again while running does not restart the countdown. Changing the interval while it runs affects the next reload. If a timeout occurs between the two byte writes, that reload could use a mixed number. Disable before programming when a new time origin is wanted.

Consider a 1,000 µs interval enabled at time zero. At 1,000 µs the timer sets pending. At 2,000 µs it sets overrun. A read at 2,300 µs returns `60h` in the defined event bits and releases this source. A second read will miss both indications. The next event still belongs at 3,000 µs. Clearing a report and starting a new interval are separate operations.

A shared IRQ0 handler can take one snapshot of `0060h` and, on equipped machines, one of `0068h`. Save the latter before calling other code. Service all causes, clear the original timer latches appropriately and then retire the interrupt at the PIC. A handler that acknowledges only the old timer can enter again immediately.

## Short waits and elapsed time

Port `006Ch` is a hardware delay on the 10F generation and many later boards. Write a zero byte for the nominal 1 µs wait cycle. On equipped boards a read returns bit 7 clear with the other bits undefined. It does not impose the write delay. On a Marty 2 a write takes about 0.62 µs more than a write to an unused port. The port transaction already consumes time. Adding a full microsecond to an ordinary instruction timing would overestimate the delay. A loop also costs instruction fetch, counting and branching.

Where bit 4 of `0024h` is clear, the board supplies a free-running 16-bit microsecond clock at `0026h`. Read it with one word `IN`. Two byte reads at `0026h` and `0027h` can straddle a carry. The counter wraps every 65.536 ms. For an interval known to be shorter than that, compute

`elapsed = (end − start) AND FFFFh`.

From `FFF0h` to `0020h` the result is `0030h` or 48 µs. The same pair can also describe 65,584 µs. For a disk seek, accumulate differences between successive short samples. A single interrupt that holds the CPU for more than a wrap can defeat this method. A longer independent time base is then necessary.

## The battery-backed clock

The MSM58321 family real-time clock (RTC) stores the calendar in a chain of decimal counters. Its low-frequency reference continues while the CPU is off. The host sees one four-bit **nibble** at a time through port `0070h`. The control lines are at `0080h`. Bit 7 of the data port is READY. It goes low for about 427 µs around a one-second update.

| Internal address | Low nibble |
|---|---|
| `0h`, `1h` | Seconds, units then tens |
| `2h`, `3h` | Minutes, units then tens |
| `4h`, `5h` | Hours, units then tens. Bit 3 of address 5 selects 24-hour mode. In 12-hour mode bit 2 selects PM. |
| `6h` | Weekday, 0 to 6 |
| `7h`, `8h` | Day, units then tens. Bits 3–2 of address 8 select the leap-year phase. |
| `9h`, `Ah` | Month, units then tens |
| `Bh`, `Ch` | Year within the century, units then tens |
| `Dh` | A write resets the divider |
| `Eh`, `Fh` | Reference signals on read |

The clock cannot infer a century. The two leap-phase bits select which remainder of the displayed year divided by four counts as a leap year. Values `00`, `01`, `10` and `11` select remainders 0, 3, 2 and 1 respectively. This allows different year numbering systems. The circuit has no 100- or 400-year calendar rule.

### Reading a digit

1. Wait for READY high at `0070h`. Write `80h` to `0080h` to select the chip.
2. Place the four-bit address on `0070h`. Write `81h`, then `80h` to `0080h`. The pulse on bit 0 captures the address.
3. Write `84h` to `0080h` to raise the read line. Wait at least 2 µs and read `0070h`. Keep bits 3–0.
4. Write `00h` to `0080h` to release the chip. For another independent digit begin with selection again.

A write uses the same address pulse. Then put the new nibble on `0070h`, assert write with `82h` at `0080h` for at least 2 µs, return to `80h` and deselect. Bits outside the nibble are zero on data writes. Preserve the hour mode and leap phase when changing their shared digits.

Keep an access within 244 µs of the ready check or check again. For a coherent snapshot, read the seconds, take the other digits and recheck the seconds and READY. Retry across an update. A careless read could pair 23 hours and 59 minutes with the next day's zero seconds. A partially completed write near a carry can also change the higher digits. Start again at the least significant digit if interrupted by an update.

### Watching the divider

A 32,768 Hz reference divides by 32 to give 1,024 Hz. At the reference addresses D0 carries this square wave. D1 pulses low once a second. D2 pulses on the carry from 59 seconds to the next minute, and D3 on the corresponding hour carry. Changing the time changes when those last two pulses occur.

![READY goes low before the second changes. At a minute boundary D1 and D2 pulse together and end at a rising edge of D0.](https://raw.githubusercontent.com/wiki/drhelius/Geartowns/hardware-guide/figures/rtc.svg)

*Figure 5.2. The last fraction of a second on a Marty 2, enlarged. D2 stays high in this interval when the old seconds count is below 59.*

The low pulses begin about 244 µs after READY falls and last about 122 µs, four reference periods. D0 rises at their end. About 61 µs later the update completes. These narrow pulses explain how a slow polling loop can see a working clock yet miss every minute indication. Keep the calendar for civil time and use an interval counter for short deadlines.

---

[← Interrupts and direct memory access](FM-Towns-Hardware-Guide-04) · [Guide contents](FM-Towns-Hardware-Guide) · [Identifying the board and controlling its speed →](FM-Towns-Hardware-Guide-06)
