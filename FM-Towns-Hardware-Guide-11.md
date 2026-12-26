# 11. FM synthesis

A steady tone and a bright, changing sound can come from exactly the same circuit. What changes is the point at which one signal enters another. Feed two sine waves into a mixer and both frequencies reach the output. Use one wave to move the other forward and backward in its cycle and new frequencies appear. This second operation is at the heart of the FM Towns synthesizer.

## From a clock to a tone

A waveform is a graph of signal level against time. For a repeating waveform, one trip around the pattern is a cycle. The number of cycles per second is its frequency in hertz. The position within one cycle is its **phase**. A sine wave starts at zero, rises to its positive peak after a quarter cycle, crosses zero halfway through, reaches its negative peak after three quarters and returns to zero.

A digital oscillator can keep phase in a counter. Add a constant number at regular intervals and let the counter wrap around at its limit. The count makes a ramp, but the sound comes from using the count as the angle of a sine. Doubling the number added at each step doubles the rate of travel around the cycle. The counter can continue running even when its output is silent.

The YM3438 has six channels. Each channel has four **slots**, each with its own phase and level state. The calculation performed for a slot is called an **operator**. It takes the phase, adds an optional offset from another operator, evaluates a sine and adjusts its amplitude. Amplitude means the size of the excursion away from zero. A changing amplitude control is an **envelope**.

The chip shares arithmetic circuits in time. Its 8 MHz clock supplies 144 clocks for a complete pass through 24 slots. One pass takes 18 µs. Each slot therefore produces about 55,555.56 results per second. These results are samples, individual values of a waveform at successive instants. This rate is independent of CPU speed.

![Two operators connected through the phase input of the second](https://raw.githubusercontent.com/wiki/drhelius/Geartowns/hardware-guide/figures/audio-operators.svg)

*Figure 11.1. A changing phase offset alters the timing of the carrier. Each slot still has its own phase counter.*

The operator that reaches the mixer is called a **carrier**. The one that changes its phase is a **modulator**. The modulation signal can be positive or negative. A constant phase offset moves the whole wave along the time axis without changing its pitch. A changing offset speeds up and slows down its progress. This explains the name *frequency modulation*, or FM, for a circuit that actually adds signals to phase.

For a simple pair, let the carrier make 400 cycles per second and the modulator 100. As modulation increases, frequencies appear on both sides of 400 Hz at intervals of 100 Hz. The first pair is 300 and 500 Hz. Further pairs lie at 200 and 600 Hz, 100 and 700 Hz, and so on. These components are called sidebands. Their levels change with the modulator amplitude. A rapidly fading modulator can make the start of a tone bright even if the carrier stays at a steady level.

## Choosing a signal path

An **algorithm** is a choice of connections inside a channel. In this table an arrow feeds a phase input, a plus sign adds outputs and parentheses show which values are added together. The final column identifies the slots whose level controls act directly on the audible sum.

| Algorithm | Connections | Carriers |
| ---: | --- | --- |
| 0 | 1 → 2 → 3 → 4 | 4 |
| 1 | (1 + 2) → 3 → 4 | 4 |
| 2 | (1 + (2 → 3)) → 4 | 4 |
| 3 | ((1 → 2) + 3) → 4 | 4 |
| 4 | (1 → 2) + (3 → 4) | 2, 4 |
| 5 | 1 feeds 2, 3 and 4 separately | 2, 3, 4 |
| 6 | (1 → 2) + 3 + 4 | 2, 3, 4 |
| 7 | 1 + 2 + 3 + 4 | 1, 2, 3, 4 |

Slot 1 also has **feedback**. Part of its own recent output returns to its phase input. With feedback off, slot 1 alone makes a sine. Increasing feedback bends this waveform even without a second slot. Levels 1 through 7 increase the nominal phase excursion in powers of two from π/16 through 4π radians. One complete turn is 2π radians.

The arrows describe signal paths. The operations take time. In particular, slots are serviced in the order 1, 3, 2, 4. In algorithm 0, by the time slot 2 has produced a new value, slot 3 has already had its turn. A stored result carries the modulation to the next pass. Feedback also uses past values. Solving all four equations as if each input came from the same instant would miss this timing.

Parallel carriers share a limited output range. When a sum exceeds the largest available value, the result stops at the limit. This is **clipping**. It changes the wave shape and introduces extra frequency components. Leave level in reserve when combining several carriers, especially if their peaks can coincide.

## Two port pairs and one status register

Internal register numbers are distinct from I/O addresses. Send a register number to an address port, then its byte to the corresponding data port. Keep each pair together. If an interrupt routine selects a different register in between, the data can go to the wrong destination.

| I/O port | Write | Read |
| --- | --- | --- |
| `04D8h` | Bank 0 address, global functions and channels 1–3 | Current status |
| `04DAh` | Bank 0 data | No register readback |
| `04DCh` | Bank 1 address, channels 4–6 | No live status |
| `04DEh` | Bank 1 data | No register readback |

Read `04D8h` and wait for bit 7, BUSY, to clear before starting a new write. Allow time for the address to settle before writing data. A data write occupies the chip for about 192 input clocks, or 24 µs. An address write alone does not give the same busy interval. Use the actual status for pacing, particularly when the CPU runs faster than the original machines.

Status bits 1 and 0 are the timer B and timer A flags. Mask out bits 6–2. A read of `04D8h` also captures a copy of the status. On a Marty 2 with timer A flagged, a read captured `01h`. After timer B was also flagged the other three ports still gave `01h`. The next read at `04D8h` gave `03h`. The copied timer bits survived 10 seconds and were gone by 30 seconds. Unused bits can change independently. A polling loop on `04DCh` can therefore see an old busy bit long after a write has finished.

For a channel register, add 0, 1 or 2 to its base number according to the channel within its bank. For a slot register add a second offset.

| Slot | Offset | Example total-level register on channel 2 |
| ---: | --- | --- |
| 1 | `00h` | `41h` |
| 2 | `08h` | `49h` |
| 3 | `04h` | `45h` |
| 4 | `0Ch` | `4Dh` |

For example, slot 2 of channel 5 uses the same `49h` through bank 1. Addresses whose low two bits are both set have no channel in these groups. Keep unused control bits clear. Leave the chip test controls at `21h` and `2Ch` at zero.

## Pitch and tuning

The pitch controls give each channel an 11-bit number, called the **F-number**, and a three-bit exponent called the **block**. Raising the block by one doubles the frequency. Within a block the spacing between successive F-numbers is constant in hertz.

Write the high part first at `A4h` plus the channel offset. Bits 5–3 contain the block, bits 2–0 the top three F-number bits. Then write the low eight bits at `A0h` plus the channel offset. This second write commits the pitch. The high part is held temporarily, so finish the pair before starting another channel.

With multiplier 1, no detune and no modulation, one cycle occupies 1,048,576 phase units. The step per 18 µs pass and the frequency are

```text
step = floor(F-number × 2^block / 2)
frequency = step × (8,000,000 / 144) / 1,048,576
```

Here floor means discarding the fraction. At block 4 a target of 440 Hz gives an ideal F-number of 1038.09. Choose 1038, or `040Eh`. Write `24h` to the high register and `0Eh` to the low register. The step is 8304 and the result is 439.962 Hz. One F-number step here is about 0.424 Hz. Block 5 and F-number 519 give the same pitch with twice the tuning interval between adjacent numbers.

Each slot can change this base step at `30h` plus its offsets. Bits 3–0 select a multiplier. Values 1–15 give those integer ratios. Value 0 halves the step. Ratios determine where sidebands fall. If a carrier has multiplier 1 and a modulator has multiplier 2, the sideband spacing is twice the base pitch.

Bits 6–4 select **detune**, a small pitch offset applied before multiplication. Bits 5–4 give strength from 0 to 3. Bit 6 selects addition when clear and subtraction when set. The actual change depends on pitch. Two carriers at slightly different frequencies periodically reinforce and cancel one another. The rate of this rise and fall, called beating, equals their frequency difference.

The chip uses a coarse pitch index called the **key code** for both detune and envelope speed. Take the four highest bits of the F-number, bits 10–7, as a number from 0 to 15. Values 0–6 give note group 0, 7 gives 1, 8 gives 2 and 9–15 give 3. The key code is four times the block plus this group. The 440 Hz example gives 18.

## Level and time

The chip specifies levels by **attenuation**, the reduction from the available maximum. A decibel, abbreviated dB, measures a ratio on a logarithmic scale. A voltage change of −6 dB gives about half the amplitude. Another −6 dB brings it to about one quarter. This makes it possible to add level reductions instead of multiplying amplitudes.

A normal envelope starts when a key turns on. During **attack** the level rises toward a peak. During **decay** it falls to a selected threshold. During **sustain** it either stays there or falls at a second rate. Turning the key off starts **release** from the current level, even in the middle of attack. The key is a control bit and need not correspond to a physical switch.

![An operator rises to a peak, falls to a threshold and then fades until the key is released](https://raw.githubusercontent.com/wiki/drhelius/Geartowns/hardware-guide/figures/audio-envelope.svg)

*Figure 11.2. The sustain level sets the change of slope. The sustain rate determines what happens after that point. With a zero rate the level follows the dashed line until key-off.*

| Slot base | Field | Effect |
| --- | --- | --- |
| `40h` | Bits 6–0, total level | Each unit adds about 0.75 dB of attenuation to the whole envelope |
| `50h` | Bits 7–6, key scale | Selects how strongly pitch speeds up the envelope |
| `50h` | Bits 4–0, attack rate | 0 gives no advance, 31 gives the fastest attack |
| `60h` | Bit 7, amplitude modulation | Permits periodic level variation on this slot |
| `60h` | Bits 4–0, decay rate | Controls the first fall |
| `70h` | Bits 4–0, sustain rate | Zero holds the level, larger values fade faster |
| `80h` | Bits 7–4, sustain level | Values 0–14 add 0–42 dB in 3 dB steps, 15 selects about 93 dB |
| `80h` | Bits 3–0, release rate | Values 0–15 select increasingly fast release |
| `90h` | Bits 3–0, special envelope | Bit 3 enables repeated or held shapes |

A total level of 8 reduces amplitude to about half. On a carrier this lowers the sound. On a modulator it reduces the phase excursion. To fade a channel without deliberately changing its tone color, adjust the carriers together. An abrupt level change at a nonzero sample can make a click.

The envelope uses a rate index with a ceiling of 63. For attack, decay and sustain, a field of zero stays zero. For release, first convert the four-bit field to twice its value plus one. For each nonzero rate, double it and add a contribution from the key code. Key scale settings 0, 1, 2 and 3 contribute the integer part of the key code divided by 8, 4, 2 and 1 respectively. At key code 18 a decay field of 12 thus gives rates 26, 28, 33 and 42. Rate numbers specify the speed of a changing level. They do not measure durations in milliseconds.

In special envelope mode, often called **SSG-EG**, the attenuation counter can start a new ramp, change direction or hold an endpoint. This is an envelope function inside the FM chip. The machine needs no separate square-wave generator for it. The shapes below describe amplitude while the key remains on, with a fast attack and rates high enough to reach the turning point.

| Code | First motion | At the end |
| --- | --- | --- |
| `08h` | Fall | Jump high and repeat |
| `09h` | Fall | Stay low |
| `0Ah` | Fall | Rise, then alternate |
| `0Bh` | Fall | Jump high and hold |
| `0Ch` | Rise | Jump low and repeat |
| `0Dh` | Rise | Stay high |
| `0Eh` | Rise | Fall, then alternate |
| `0Fh` | Rise | Drop low and hold |

Select attack rate 31 to see the basic shapes clearly. The two rates on either side of the sustain threshold still matter. A zero rate can prevent a ramp from reaching its endpoint.

## Movement and stereo placement

At channel base `B0h`, bits 5–3 select feedback and bits 2–0 select the algorithm. At base `B4h`, bit 7 connects the channel to the left output and bit 6 to the right. Thus `80h`, `40h`, `C0h` and `00h` give left, right, both and neither when the other fields are zero. Selecting both sends the same signal to each side. If they are later summed to mono, two identical contributions can add 6 dB.

A slow periodic control shared by all six channels is the **low-frequency oscillator**, or LFO. Set bit 3 of bank 0 register `22h` to run it. Bits 2–0 select the rate. The channel determines how far the pitch and amplitude move with this common cycle. An octave is a doubling of frequency. A cent is one of 1,200 equal pitch intervals in an octave.

| Code | Approximate LFO rate in Hz at `22h` | Approximate peak pitch change in cents at `B4h` bits 2–0 |
| ---: | ---: | ---: |
| 0 | 3.98 | 0 |
| 1 | 5.56 | 3.4 |
| 2 | 6.02 | 6.7 |
| 3 | 6.37 | 10 |
| 4 | 6.88 | 14 |
| 5 | 9.63 | 20 |
| 6 | 48.1 | 40 |
| 7 | 72.2 | 80 |

These are separate choices. Register `22h` can select rate 1 while a channel selects pitch depth 4. Periodic pitch movement is *vibrato*. Periodic amplitude movement is *tremolo*. Bits 5–4 at base `B4h` give amplitude depths of about 0, 1.4, 5.9 and 11.8 dB. Only slots with bit 7 set at base `60h` take part. Applying this movement to the modulator alone changes the tone color periodically.

## Keys and a complete tone

Register `28h` in bank 0 controls keys for **both** banks. Bits 2–0 select channels 1 through 6 with codes `00h`, `01h`, `02h`, `04h`, `05h` and `06h`. Leave bit 3 clear. Bits 4, 5, 6 and 7 control slots 1, 2, 3 and 4 respectively. Each write specifies all four key states on the chosen channel. A slot already on needs an off transition before another ordinary attack.

Consider a quiet channel 1, with the FM and final output gates open as described in Chapter 13. The following internal writes make the 440 Hz example audible. Use bank 0 throughout.

1. Write `00h` to `28h` to release all four keys. Allow any previous sound to finish.
2. Select algorithm 7 with `B0h = 07h`. Connect both outputs with `B4h = C0h`.
3. Give slot 4 multiplier 1 and moderate level with `3Ch = 01h` and `4Ch = 10h`. Set `5Ch = 1Fh`, `6Ch = 00h`, `7Ch = 00h`, `8Ch = 0Fh` and `9Ch = 00h`. These give a fast attack, steady level, fast release and ordinary envelope.
4. Write `A4h = 24h`, then `A0h = 0Eh`.
5. Write `28h = 80h` to key slot 4 alone. End the sound with `28h = 00h`.

For a second experiment, write `B0h = 04h` for algorithm 4. Give slot 3 the same envelope at `54h`, `64h`, `74h`, `84h` and `94h`. Set `34h = 02h` and `44h = 20h`. Start slots 3 and 4 with `28h = C0h`. Slot 3 now moves the phase of slot 4 at twice the carrier frequency. Increasing `44h` reduces the sidebands and brings the sound closer to the first tone.

## Timers and channel 3

The chip has two repeating counters. Each counts upward from a preset value and reloads at overflow. Timer A uses ten bits. Write the high eight at `24h` and the low two at `25h`. Timer B uses the eight bits at `26h`. At 8 MHz their steady intervals are

```text
A period = (1024 − A) × 18 µs
B period = (256 − B) × 288 µs
```

For a preset of zero the expected periods are 18.432 ms and 73.728 ms. These were also the mean periods measured over eight cycles of each timer on a Marty 2.

Timer B receives every sixteenth timing pulse. Its divider can already be partway through a group of sixteen when counting starts. Use successive overflows to measure the steady period.

| Bank 0 register `27h` | Function |
| --- | --- |
| Bits 7–6 | Channel 3 mode |
| Bits 5, 4 | Write 1 to clear B, A flags respectively |
| Bits 3, 2 | Allow B, A overflows to set flags |
| Bits 1, 0 | Load and run B, A on a transition to 1, stop at 0 |

For a 1.8 ms interval, A must count 100 steps. Its preset is 924, or `039Ch`. With both timers initially stopped and normal channel mode, write `E7h` to `24h`, `00h` to `25h`, then `05h` to `27h`. The flag appears at `04D8h` bit 0. Acknowledge it with `27h = 15h` to leave counting and flag generation enabled. Simply writing `10h` clears the flag and stops the timer. Changing a preset while counting normally affects the next reload.

Either timer flag can hold the common sound interrupt IRQ13 active. Read `04E9h` bit 0 for the combined FM cause. Then read `04D8h` to distinguish the timers. The sampled-sound circuit can be asking for service at the same time through bit 3 of `04E9h`.

Channel 3 normally shares one pitch among four slots. Set bit 6 alone in the mode field for independent pitches. Bit 7 alone selects composite sine mode, where timer A produces automatic key pulses on channel 3. Leave both bits clear for ordinary operation. In independent operation, write each pair high first.

| Slot | High register | Low register |
| ---: | --- | --- |
| 1 | `ADh` | `A9h` |
| 2 | `AEh` | `AAh` |
| 3 | `ACh` | `A8h` |
| 4 | `A6h` | `A2h` |

With algorithm 7 these four pitches can sound together. In a series algorithm they instead allow modulation frequencies that cannot be obtained with small integer multipliers alone.

## Direct samples on channel 6

The YM3438 also accepts a direct amplitude byte. A **digital-to-analog converter**, or DAC, turns a digital level into an electrical signal. Write `80h` for the center level at bank 0 register `2Ah`, then set bit 7 of `2Bh` to substitute direct data for the sixth FM channel. Values below and above `80h` drive opposite sides of center. The left and right connections still belong to channel 6 at bank 1 register `B6h`.

The last value persists until another arrives. The CPU must pace the writes for a changing waveform. Returning the data to center before clearing `2Bh` reduces a possible step at the changeover. This chip facility is separate from the eight channels with their own sample memory described next.

---

[← The high-resolution display controller](FM-Towns-Hardware-Guide-10) · [Guide contents](FM-Towns-Hardware-Guide) · [Sample memory and PCM conversion →](FM-Towns-Hardware-Guide-12)
