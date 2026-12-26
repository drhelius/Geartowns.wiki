# 13. The mixer, buzzer and recording input

A tone can be present at the recording input while the loudspeaker is silent. The reason is the position of a branch in the signal path. To understand which controls affect a recording, follow the signal from its source to this branch.

## Following the signal

A **mixer** combines signals by adding scaled copies of their voltages. There are two main sums, left and right. Stereo sources have a separate path to each sum. A mono source can enter both. A **gate** lets a signal through or cuts it off. An **attenuator** can also select intermediate levels.

![The final gate affects listening after the mono recording branch has separated](https://raw.githubusercontent.com/wiki/drhelius/Geartowns/hardware-guide/figures/audio-mix.svg)

*Figure 13.1. The diagram shows the original mono recording branch. The extra pair of playback inputs on volume 1 belongs to the later AD/DA circuit.*

The FM synthesizer and the RF5C68 have their own level controls and separate gates. The line input, internal CD audio, microphone and optional modem pass through electronic attenuators. On machines with the later AD/DA converter its left and right outputs have their own attenuators too. The buzzer joins the mono auxiliary signals that feed both sides.

On machines with an internal microphone, plugging an external microphone into the mono microphone jack disconnects the internal one. A microphone produces a much smaller voltage than a typical line source. A sensitivity of −55 dB relative to 1 volt per pascal corresponds to about 1.8 millivolts for a sound pressure of one pascal. A line input expects a stronger signal and has its own pair of level controls.

The main sums split before the final output gate. One branch adds left and right and supplies the original mono recording circuit. The other passes through the final gate to the listening outputs. The line output has a buffer with an output impedance of roughly 1 kΩ on the original design. A buffer allows the following equipment to take a signal without heavily loading the mixer. The front-panel volume sets the speaker or headphone level separately. Inserting headphones disconnects the internal speaker, which otherwise receives a mono sum.

## Six input levels, later eight

Two MB87078 circuits each handle four signals. Each circuit has a command port and a data port. A command selects one path and its operating mode. A data write then sets the amount of attenuation for that path. The selections on the two circuits are independent.

| Channel | Volume 1, command `04E1h`, data `04E0h` | Volume 2, command `04E3h`, data `04E2h` |
| ---: | --- | --- |
| 0 | Line left | CD left |
| 1 | Line right | CD right |
| 2 | Later AD/DA left, otherwise unused | Microphone |
| 3 | Later AD/DA right, otherwise unused | Modem |

Bits 1–0 in the command give the channel. The three bits above them control switches inside the attenuator. Work through them in priority order.

| EN, bit 2 | C32, bit 4 | C0, bit 3 | Signal passed |
| --- | --- | --- | --- |
| 0 | Either | Either | None |
| 1 | 1 | Either | Fixed −32 dB |
| 1 | 0 | 1 | Fixed 0 dB |
| 1 | 0 | 0 | Level from the six data bits |

A fixed level selects a different path through the attenuator. For example, selecting −32 dB with data zero still gives −32 dB. The data level is not added to it. Setting EN to zero is the way to silence a path completely.

For the variable path, take bits 5–0 of the data byte as an unsigned number D.

```text
level in dB = (D − 63) / 2
output voltage / input voltage = 10^(level in dB / 20)
```

| Data | Level | Voltage fraction |
| --- | ---: | ---: |
| `3Fh` | 0 dB | 1.000 |
| `39h` | −3 dB | 0.708 |
| `33h` | −6 dB | 0.501 |
| `27h` | −12 dB | 0.251 |
| `17h` | −20 dB | 0.100 |
| `00h` | −31.5 dB | 0.0266 |

To halve the CD voltage on both outputs, write `04h` to `04E3h` and `33h` to `04E2h`. Then write `05h` and `33h` to the same pair. A subsequent data write affects only the right channel until another command changes the selection. A command also changes the mode, so selecting a channel just to examine its data can disturb the sound. Keep the intended mode bits in the selection.

Write zeros to the unused bits. When reading, mask a data byte with `3Fh` and a command with `1Fh`. On a Marty 2, writing command `07h` and data `15h` returned `E7h` and `D5h` respectively. The upper bits read high even though the writes left them clear.

## Source gates, final gate and indicators

At `04D5h` bit 1 permits FM and bit 0 permits the original PCM. Leave bits 7–2 zero. A write of `03h` lets both through. A write of `01h` removes FM and keeps PCM. Neither setting acts on the CD input or the buzzer. A gate interrupts the signal path. The FM timers and the wave addresses can keep advancing behind it.

At `04ECh` bit 6 permits the final output, including CD audio and the buzzer. Bit 7 disables the level display when set. Write ones in bits 5–0. Read back bits 7–6 here and bits 1–0 at `04D5h` to check the settings. The four combinations are useful when following the path.

| Write to `04ECh` | Listening outputs | Display |
| --- | --- | --- |
| `3Fh` | Muted | Enabled |
| `7Fh` | Enabled | Enabled |
| `BFh` | Muted | Disabled |
| `FFh` | Enabled | Disabled |

The final gate starts closed after reset. Set the input levels and gates before opening it. Closing it before removing power helps prevent a sudden voltage change from reaching the speaker.

On the original front panel, five light-emitting diodes (LEDs) form a bar. Their drive is active low. In order from the first lamp to the fifth, `11111` leaves all dark, `01111` lights one, `00111` lights two, and so on down to `00000`. The 1F, 2F, 1H and 2H use a ten-LED bar driven by an LB1410.

The usual display follows the signal level. Pressing a volume button temporarily shows the manual volume setting. A steady indication for a few seconds after pressing a button can therefore coexist with silence.

## A timer as a sound source

Channel 2 of the first programmable interval timer receives 307,200 pulses per second. In square-wave mode it divides this clock by a count N. Its output changes between two levels. After amplification, the changes drive the speaker. Even counts give equal high and low times. For an odd count the high part lasts one clock longer.

For a 1,200 Hz tone choose `N = 307,200 / 1,200 = 256`. Write `B6h` to timer control port `0046h`. This selects channel 2, low byte followed by high byte, mode 3 and binary counting. Write `00h` followed by `01h` to `0044h`. Allow at least 1.3 µs between timer accesses. The result is high for 128 clocks and low for 128 clocks, for a full period of about 833.33 µs. A count of 128 gives 2,400 Hz.

Two controls can connect this signal to the mixer.

- In timer control port `0060h`, write bit 2 high to set SOUND. The readback of SOUND is **bit 4**. The timeout interrupt enables read in bits 3–2 and write in bits 1–0. Preserve them when changing the sound.
- With the FM-R compatibility registers mapped, a read at memory address `000CFF98h` enables the buzzer and a write disables that enable. The data value is immaterial.

Either enable can keep the signal connected. Clearing SOUND alone leaves a previous compatibility enable in place. A read intended merely to inspect the compatibility address can start a tone. The effect of the access itself is called a **strobe**.

For example, if `0060h` reads `0Ch`, both timeout enables are present and SOUND is off. Write `07h` to retain the enables and add SOUND. To remove SOUND write `03h`. Avoid writing back a raw status byte. Its low bits describe pending timeouts, and bit 7 on a write can acknowledge timer 0.

A useful check on the wiring is to compare three changes while the timer is running. Muting the CD channels leaves the tone. Closing the FM and PCM gates also leaves it. Closing the final gate removes it. These results were observed at the Marty 2 audio output.

## The original mono converter

An **analog-to-digital converter**, or ADC, turns a voltage into a number. The original sampling circuit takes the stereo mix, adds its two sides and filters the result before conversion. Its maximum rate is 19,200 samples per second, one every 52.08 µs.

For unambiguous recovery the input frequencies must stay **below** half the sampling rate, here 9.6 kHz. At exactly 9.6 kHz a sine wave completes half a cycle between samples. If the first sample falls on a zero crossing, every sample will be zero. A component above the limit can appear as a lower frequency. For example, a 10 kHz tone sampled at 19.2 kHz can appear at 9.2 kHz. This effect is called **aliasing**.

The input low-pass filter begins rolling off around 4 kHz. Well above the corner, doubling the frequency reduces the amplitude by about another 12 dB. Filtering before conversion matters because once a high frequency has appeared as a lower one, a later filter cannot distinguish it from a genuine low component.

| Operation | Effect |
| --- | --- |
| Write `00h` to `04E8h` | Empty the sampling queue |
| Read `04E8h` bit 0 | One means at least one sample is ready |
| Read `04E7h` | Take the oldest available byte out of the queue |

Clear the queue before starting a recording, wait for ready, read one byte and repeat. If several samples are waiting, ready can remain high. A full queue has no room for another conversion. There is no separate lost-sample count in this interface. Simply taking bytes more slowly can lose timing information. For a lower rate, acquire regularly and filter before discarding samples.

### Finding the center level

A silent analog input has a small offset and some noise. On a Marty 2, a series of 256 reads spaced 100 µs apart showed ready on every read. One series ranged from `77h` to `81h`. Another ranged from `6Dh` to `88h` during settling, then stayed close to `7Dh`. A fixed comparison with `80h` would have reported a signal through much of the silence.

For a level measurement, establish a quiet center first. Treat each raw sample as an unsigned number and subtract that center using a wider signed value. The absolute value of the difference measures distance from the quiet level. For example, with center `7Dh`, samples `6Dh` and `8Dh` both give a distance of 16. A threshold above the observed noise can distinguish a sustained signal from idle variation. A single high sample may just be a switching transient.

Keep these raw converter readings separate from the sign-and-magnitude bytes in wave RAM. A reading near `7Dh` is near the observed quiet center. Playing that byte directly through the RF5C68 requests almost full negative amplitude. When converting centered samples to wave bytes use the sign and magnitude rule in Chapter 12 and protect the loop code.

### Choosing what to record

The original ADC hears the sum. There is no input selector at `04E7h`. To isolate the microphone, turn down the line and CD paths, disable the modem path, close the FM and PCM gates and silence the buzzer. Set the microphone level with channel 2 of volume 2. On a later machine, check both AD/DA playback levels as well.

Two identical stereo signals add in the mono branch. Two equal signals of opposite polarity cancel. Thus a source can sound clear through headphones and give a weak recording. Attenuating one side alone can reveal cancellation. Closing the final gate, by contrast, quiets the speaker while leaving the recording branch available. This also helps prevent sound from travelling from the speaker back into a live microphone.

---

[← Sample memory and PCM conversion](FM-Towns-Hardware-Guide-12) · [Guide contents](FM-Towns-Hardware-Guide) · [The compact disc drive →](FM-Towns-Hardware-Guide-14)
