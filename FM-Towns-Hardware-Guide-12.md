# 12. Sample memory and PCM conversion

Suppose a circuit measures a microphone voltage at equal intervals and assigns each measurement a number. The list of numbers describes the changing air pressure that reached the microphone. Playing the numbers back at the original rate can reproduce the sound. Playing twice as fast raises every frequency by an octave and halves the duration.

This way of representing a signal is called **pulse-code modulation**, or PCM. Two quantities matter. The sample rate says how often the voltage is measured. The sample width says how many bits distinguish levels at each instant. An eight-bit sample has 256 possible codes. A sixteen-bit sample has 65,536. Doubling the width increases the number of levels by a factor of 256 while doubling the storage required.

The original FM Towns plays eight independent streams of samples from a shared memory. Later models also have a converter that transfers a continuous stream of words between the sound circuit and main memory. The two facilities have different controls, data formats and timing.

## The RF5C68 and its memory

The RF5C68 has eight playback channels and 64 KiB of **wave RAM**, memory that holds the sample bytes. Each channel keeps a position in this memory. Two channels may read the same bytes with different starting times, speeds or levels. One may even repeat a small part of a recording while another travels through it from the start.

For this chip the byte is a sign and a magnitude. Bit 7 set means positive. The other seven bits give the distance from zero. One pattern has a special meaning.

| Byte | Interpretation during playback |
| --- | --- |
| `80h` | Zero, the usual code for silence |
| `81h` through `FEh` | +1 through +126 |
| `01h` through `7Fh` | −1 through −127 |
| `00h` | Zero magnitude with the negative sign, best avoided in stored audio |
| `FFh` | Jump to the loop address |

An ordinary unsigned eight-bit recording often uses `80h` for zero too. The similarity ends below zero. In such a recording `7Fh` is only one step below center. In wave RAM it is the largest negative excursion. First remove the original bias to obtain a signed amplitude. For a negative amplitude store its magnitude, limited to 127. For a nonnegative amplitude add `80h`, limiting the magnitude to 126. A maximum positive sample accidentally encoded as `FFh` can cause an entire passage to repeat.

The CPU sees just 4 KiB of the 64 KiB at a time. On the 32-bit memory map this window starts at `C2200000h`. On the 24-bit map, including the Marty, it starts at `F80000h`. The top four bits of the desired wave address select one of sixteen **banks**. The remaining twelve give the offset inside the window.

![Bank selection, a playback address crossing a boundary and the interrupt regions](https://raw.githubusercontent.com/wiki/drhelius/Geartowns/hardware-guide/figures/audio-wave.svg)

*Figure 12.1. The CPU sees one bank, the channel can play through all sixteen, and each interrupt flag covers a pair.*

To store a sample at wave address `3A25h`, select bank 3 and write the byte at offset `0A25h`. On the 32-bit map that is `C2200A25h`. A copy that begins at `3FF0h` has room for sixteen bytes in this bank. Continue by selecting bank 4 and returning to offset zero. A playback channel crosses the same boundary without any help. Its address already has all sixteen bits.

Use **byte accesses** to this window. On a Marty 2 an aligned word write updated the even byte and left the odd position unreliable. A doubleword went over the 16-bit bus as two such transfers. The high byte of a word read varied between measurements. Neither a wide read nor a wide fill is equivalent to individual byte accesses.

## Selecting a channel and starting it

Ports `04F0h` through `04F8h` are byte outputs. Keep a copy of the intended settings when several channels are in use. Reading the ports cannot recover the current settings.

| Port | Name | Action |
| --- | --- | --- |
| `04F0h` | ENV | Set the selected channel level, 0–255 |
| `04F1h` | PAN | Set right gain in bits 7–4 and left gain in bits 3–0 |
| `04F2h`, `04F3h` | FD | Set the low and high bytes of the playback step |
| `04F4h`, `04F5h` | LS | Set the low and high bytes of the loop address |
| `04F6h` | ST | Set the upper byte of the starting address, low byte zero |
| `04F7h` | Control | Set the common run switch and select either a channel or a CPU bank |
| `04F8h` | Channel switches | One bit per channel, 0 on and 1 off |

Every write to `04F7h` sets bit 7, the common run switch, to the value supplied. A one runs the chip. A zero stops playback for all channels. Bit 6 chooses what the low bits mean. Clear bit 6 to select a wave bank with bits 3–0. Set it to select channel 0–7 with bits 2–0. Leave unused bits zero.

For example, `83h` keeps the chip running and maps bank 3. The next write of `C2h` keeps it running and selects channel 2 for the seven channel registers. The addresses in this chapter use channel numbers 0–7 to match the bits at `04F8h`. Writing `FBh` there enables only channel 2. A bit set to one holds that channel off and allows a new start position to be established.

Turn off the channel being set up before writing the two halves of its step and loop address. Otherwise an intermediate value can be used between the writes. To restart at a new position, set ST while the channel is off and then clear its switch bit. Changing the level to zero merely makes the advancing channel silent.

For reliable inspection, stop the chip and allow the memory interface to settle. On a Marty 2, reads during playback commonly returned `FFh`. A read 5 or 10 µs after stopping could still do so. In timed reads from 20 µs onward the stored bytes were visible.

Byte writes with the chip running worked in some sequences and appeared lost in others. An immediate readback can itself fall in a busy interval. For a known starting waveform, load the bytes with the chip stopped. During continuous playback, direct new data to a bank that no channel is currently reading.

## How speed comes from an address

The circuit visits every channel once per 384 clocks of an 8 MHz signal. This gives one **output interval** every 48 µs, or 20,833⅓ intervals per second. Eight active channels still get this rate each.

The position is a 27-bit number. Bits 26–11 select the byte. Bits 10–0 hold a fraction of a byte in units of 1/2048. Such a number is called **fixed point** because the boundary between the whole and fractional parts stays in one place. The 16-bit FD value has five whole bits and eleven fractional bits. After a normal sample fetch the channel adds FD to its position.

```text
advance per interval = FD / 2048 bytes
source bytes per second = (8,000,000 / 384) × FD / 2048
FD for a recording = round(recording rate × 2048 × 384 / 8,000,000)
```

| FD | Advance | First six byte offsets from zero |
| --- | ---: | --- |
| `0000h` | 0 | 0, 0, 0, 0, 0, 0 |
| `0400h` | 0.5 | 0, 0, 1, 1, 2, 2 |
| `0800h` | 1 | 0, 1, 2, 3, 4, 5 |
| `0C00h` | 1.5 | 0, 1, 3, 4, 6, 7 |
| `1000h` | 2 | 0, 2, 4, 6, 8, 10 |

The fractional part controls when the next address is taken. It does not blend adjacent bytes. To play a 19,200 Hz recording choose FD = 1887, or `075Fh`. This advances at about 19,195.6 bytes per second. The slight error is the cost of rounding the step.

If a stream advances without a marker it wraps from the top of wave RAM to the bottom. There is no separate length register. An `FFh` encountered by a channel redirects the fetch to its LS address. ST must be a multiple of 256, but LS can point anywhere. The first part of a sound can therefore play once, followed by a shorter repeated part.

A marker can only act if the chip actually fetches it. In the last row of the table, a marker at offset 9 is never seen. A run of marker bytes covering every possible landing position is useful at higher speeds. To finish a one-shot sound, a loop can lead to a small area of silence until the channel is switched off. Place markers at the end of that area too.

### A repeating pulse

Put twenty bytes of `C0h` followed by twenty bytes of `40h` at address `2000h`. They represent +64 and −64. Put `FFh` just after them at `2028h`. With a one-byte step, forty intervals make one cycle. The result is a square wave of about 520.83 Hz.

1. With all channels off, select bank 2 with `04F7h = 02h` and write the 41 bytes through the window.
2. Write `FFh` to `04F8h` and `C0h` to `04F7h` to run the circuit with channel 0 selected for adjustment.
3. Write `80h` to ENV and `88h` to PAN. Write `00h`, `08h` to the step ports and `00h`, `20h` to the loop ports. Write `20h` to ST.
4. Permit the PCM and final outputs at the mixer. Write `FEh` to `04F8h`. Only channel 0 starts. Restore `FFh` to stop it.

Changing the step to `0400h` doubles the time for a cycle. Moving LS to `200Ah` instead shortens all cycles after the first to thirty bytes and changes the proportion spent above zero.

## Level, stereo and the limiter

ENV is a scale factor held until another write. A fade needs successive writes. PAN has two independent four-bit multipliers. `0Fh` is full left, `F0h` full right, `88h` gives a moderate centered signal and `FFh` gives maximum on both sides. A full signal on both sides can produce twice the voltage of one side alone when summed to mono.

For each side the magnitude, ENV and corresponding PAN field form a product of up to nineteen bits. Discard its low five bits, then add or subtract according to the sign of the byte. In the pulse example each side receives `64 × 128 × 8 / 32 = 2048` units of either sign. The calculation is repeated for all eight channels.

The sum has a limited range. A **limiter** holds an overlarge excursion at an endpoint so that a large positive sum does not turn into a large negative voltage. The upper ten bits of the limited sum drive each side's converter. Eight channels with large gains can easily reach a limit. Halving ENV on each channel costs about 6 dB but leaves room for twice as many coincident peaks.

The voltage after conversion still contains steps. A low-pass filter passes slow changes more readily than rapid ones, smoothing those steps. The original PCM path rolls off around 4 kHz. A square wave contains many higher frequencies, so its sharp edges are rounded by the time the signal reaches the output.

## Keeping longer sounds moving

When playback crosses a 4 KiB boundary the sound hardware can request service. Eight cause bits describe sixteen banks because each bit covers **two** adjacent banks. The bit identifies the memory region just used. The channel number has no part in this choice.

| Cause bit | Wave addresses | Cause bit | Wave addresses |
| ---: | --- | ---: | --- |
| 0 | `0000h`–`1FFFh` | 4 | `8000h`–`9FFFh` |
| 1 | `2000h`–`3FFFh` | 5 | `A000h`–`BFFFh` |
| 2 | `4000h`–`5FFFh` | 6 | `C000h`–`DFFFh` |
| 3 | `6000h`–`7FFFh` | 7 | `E000h`–`FFFFh` |

Set a bit at `04EAh` to enable that region. A corresponding event sets a bit at `04EBh` and raises the PCM indication at `04E9h` bit 3. This shares IRQ13 with FM. Read `04E9h` first. If PCM is pending, read `04EBh` **once** and keep the result. The read clears every cause bit, including any from other regions. Check for an FM request as well before completing interrupt service.

At FD = `0800h`, 4096 intervals take 196.608 ms. Measured intervals on a Marty 2 clustered around 196.607 ms. A pass through successive banks gave the same bit twice before moving to the next bit. Two events that occur before the cause is read can leave just one bit set. The flags cannot count missed boundaries.

A practical arrangement uses two 4 KiB halves. While one plays, the CPU replaces the contents of the other. Keep track of which half is due and arrange a return to the start at the end of the second half.

Consider a buffer at `0000h`–`1FFFh` with LS set to zero. At a one-byte step, an `FFh` marker at `1FFFh` can end the second block and return the channel to zero. That leaves 8,191 bytes for audio. At a two-byte step starting at zero, the last fetch in the block is at `1FFEh`. The channel skips the marker and advances to `2000h`.

If two extra bytes are available, reserve `2000h` and `2001h` for markers. A step of up to two bytes crossing the boundary must land on one of them. The channel leaves the second block before it encounters a marker, and both halves hold a full 4 KiB. At twice normal speed each half lasts 2,048 output intervals, or 98.304 ms. Disk latency, transfer time and any delay before the interrupt can be serviced must all fit, or extra data must already be waiting in main memory.

## The later recording and playback circuit

The ME, MA, MX, MF and Fresh generation adds a separate analog-to-digital and digital-to-analog circuit, abbreviated **AD/DA**. Read `0510h` bit 7. A zero indicates its presence. It handles one mono or stereo stream, with its own transfer buffer and DMA address and count. The RF5C68 remains available.

A **sample frame** contains all channels at a single instant. In 16-bit stereo a frame is two words, one left and one right. In eight-bit mono a 16-bit transfer word holds two successive samples. Confusing frames with words can change a transfer length by a factor of two.

### Clock and format

Write one to bit 7 of `051Ah` to reset this circuit. The bit clears itself, normally in about 2 µs. Wait for it to clear before setting other controls. Select the rate with the low nibble of `0518h`. The code is an index, so a larger number need not mean a slower clock.

| Code | Frames/s | Code | Frames/s | Code | Frames/s |
| --- | ---: | --- | ---: | --- | ---: |
| `00h` | 48,000 | `04h` | 19,200 | `08h` | 8,000 |
| `01h` | 44,100 | `05h` | 16,000 | `09h` | 5,512.5 |
| `02h` | 32,000 | `06h` | 11,025 | `0Ah` | 24,000 |
| `03h` | 22,050 | `07h` | 9,600 | `0Bh` | 12,000 |

Avoid codes `0Ch`–`0Fh`. A reset selects `04h`. The older 19.2 kHz sampling path shares clock resources. Restore that setting after use. This clock is separate from the 48 µs playback interval of the RF5C68.

At `0519h`, bit 5 selects the older sign-and-magnitude format, called SND, forcing eight-bit mono. With bit 5 clear, bit 4 selects stereo when set and bit 3 selects sixteen bits when set. These linear formats are called WAV8 and WAV16. The ports carry the sample values themselves.

| Format | Negative end | Zero | Positive end | Transfer order |
| --- | --- | --- | --- | --- |
| SND | `7Fh` | `80h` | `FEh` | Two mono samples per word |
| WAV8 | `00h` | `80h` | `FFh` | Two mono samples, or left low and right high |
| WAV16 | `8000h` | `0000h` | `7FFFh` | Mono word, or left word followed by right word |

WAV16 uses two’s complement. For example, `FFFFh` is −1. WAV8 uses a bias of 128. For an odd number of eight-bit mono samples, pad the last word with `80h`.

The order of the two eight-bit mono samples within a word is uncertain. A useful way to determine it on a particular unit is to play the WAV8 word `40C0h` between words of silence. Its low byte is above center and its high byte is below center. With the output polarity known, the direction of the first excursion reveals which byte played first.

For eight-bit recording the low three bits of `0519h` select the least significant input bit retained. Code 0 starts at bit 1 and code 7 at bit 8, counting from bit 0. Decreasing the code one step doubles the converted amplitude until it clips. Reset selects 7. The usual startup selection for compatibility is 5. Mono recording adds the left and right inputs. Two strong, identical inputs can overload the result.

## Buffers, monitors and interrupts

Register `051Ah` selects direction and routing. Bit 4 set means record, clear means play. Bit 5 set assigns the word port `051Eh` to software transfers. Clear it to read live levels there. Bits 2–0 route requests to IRQ4, IRQ5, IRQ10, IRQ14 or IRQ15 for codes 0–4 respectively. Codes 5–7 disable routing. Reset selects 7. Leave bit 7 clear during regular control writes.

The buffer is a **first-in, first-out queue**, or FIFO. Words leave in the order they enter. The converter keeps regular time even when the bus is temporarily occupied. The queue absorbs short differences between these two schedules.

| Port | Read | Write |
| --- | --- | --- |
| `051Bh` | Bit 7 error interrupt enable, bit 5 overrun, bit 4 underrun, bits 3–0 occupied words from 0 to 15 | Set bit 7 to enable error interrupts, write ones to clear individual errors, write `0Fh` in the low nibble to initialize the queue |
| `051Ch` | Bits 7 and 6 high while input and output converters respectively are unready, bit 4 input event, bits 1 and 0 masks | Bit 5 controls input interrupts, bit 4 clears the event on a one, bit 1 blocks DMA requests, bit 0 blocks buffer operation |
| `051Dh` | Bit 7 overload, bits 6–0 highest absolute level since clear | Bit 7 set clears the peak and overload, otherwise bits 6–0 program the input threshold |
| `051Eh`, `051Fh` | Left and right levels, or a recording word at `051Eh` | Playback word at `051Eh` in transfer mode |

An **overrun** loses new input because the queue is full. An **underrun** leaves the output holding the last sample because the queue is empty. Acknowledge these separately from DMA completion. After reset or a rate change, wait for the applicable ready bit to fall. Allow for converter settling, but stop waiting if it remains high for five seconds.

In level mode each side reports overload in bit 7 and absolute level in bits 6–0. Level monitoring starts after reset and continues independently of recording. Clear the peak, let the input run, then read the highest magnitude. If overload is set, reduce the input or conversion gain and measure again. A magnitude at least equal to the threshold sets `051Ch` bit 4. A threshold of zero can immediately trigger again after clearing. The polarity of the interrupt control in bit 5 is uncertain. Polling bit 4 avoids depending on that polarity.

The request summary at `0510h` has separate bits for input level (6), buffer error (5) and DMA completion (4). It reports enabled requests. Read the local flags to find events whose interrupts are masked.

For direct playback, choose software transfer and playback at `051Ah`, initialize the queue with `051Bh = 3Fh` and wait for `051Ch` bit 6 to clear. Set `051Ch = 02h`. This enables the queue while holding off DMA. Send words at `051Eh` whenever occupancy is below 15. At 48 kHz stereo with 16-bit samples, even fifteen buffered words cover just 156.25 µs. Keep both halves of each frame in order. Let the final words drain, then set both masks.

## DMA and the next block

The converter has two copies of its transfer registers. The **current** pair moves as words cross the bus. The **base** pair holds a future transfer.

| Port | Purpose |
| --- | --- |
| `0510h` bit 0 | Zero reads current and writes both copies. One selects base alone for reads and writes |
| `0511h` | Bit 4 automatic reload, bit 1 completion interrupt enable, bit 0 completion flag cleared by writing one |
| `0512h`–`0513h` | Sixteen-bit word count minus one, low byte first |
| `0514h`–`0517h` | Physical byte address, low byte first, bit 0 forced clear |

After each word the address increases by two and the count decreases by one. A transfer made with count zero completes the block. The count then wraps to `FFFFh`. As an initial value `FFFFh` means 65,536 words. Reading a changing address or count one byte at a time can mix parts of different values.

For example, record 4096 stereo frames at 44,100 Hz and sixteen bits. Each block contains 8192 words, takes 16 KiB and lasts about 92.88 ms. Load count `1FFFh`. A first address of `00100000h` leaves the next block starting at `00104000h`, assuming this memory is available.

1. Keep both masks set. Select recording, clock `01h` and format `1Fh`. With `0510h` bit 0 clear, load the first address and count. Set that bit and load the second pair into base.
2. Write `11h` to `0511h` for automatic reload with completion polling and a cleared old flag. Initialize the buffer, wait for input readiness and check the peak.
3. Clear both masks at `051Ch`. The converter now fills the queue and DMA moves words to memory. At the end of the first block, the second pair becomes current automatically.
4. When `0511h` bit 0 is high, install the following base pair and clear the flag while preserving automatic reload. This must finish before the active block ends. Otherwise an old address may be used again.
5. For a clean stop, disable automatic reload, let the current transfer finish and set both masks. Without automatic reload, completion itself blocks further DMA requests.

A DMA completion marks the last word transferred across the memory bus. In playback, some words can still be waiting for conversion. In recording, the level monitor can continue to report input after memory transfers have ended. The bus, queue and converter each describe a different point in the path.

---

[← FM synthesis](FM-Towns-Hardware-Guide-11) · [Guide contents](FM-Towns-Hardware-Guide) · [The mixer, buzzer and recording input →](FM-Towns-Hardware-Guide-13)
