# 18. The keyboard, hand controllers and mouse

Hold down a key, hold a pad to the right, then move the mouse to the right and stop. All three actions can move a cursor. The computer learns about them in three different ways.

The keyboard sends a message when the key goes down, more messages if it repeats and a final one when it comes up. The pad presents a steady electrical level for as long as it is held. The mouse reports how far it has moved. The next report from a motionless mouse can be zero even though the cursor is now far from its starting point.

These are examples of an **event**, a **state** and a **displacement**. Missing one keyboard release can leave a key apparently held. Missing a pad sample can hide a short press. Counting the same mouse report twice makes the cursor travel too far. The difference begins at the connector.

## From a key switch to the processor

A keyboard with a separate wire for every key would need a very large cable. Instead, the contacts form a **matrix**. One group of wires runs along rows and another along columns. Closing a switch connects one row to one column. A small processor in the keyboard scans the matrix by selecting rows in sequence and sensing the columns. It compares successive scans to recognize changes. A mechanical contact can bounce between open and closed as it settles. A scanner can reject these short reversals before reporting a firm change.

In the original design an 8049 in the keyboard handles scanning. An 8042 in the computer receives the serial traffic, holds bytes and presents them to the main processor. KSD carries data from the keyboard on connector pin 3. CTLR on pin 4 carries control toward the keyboard. The link can accommodate devices with two-way traffic. In ordinary typing the keyboard initiates the flow of information.

The serial rate is 9,600 bits/s. **Asynchronous serial transmission** places timing information at the beginning of each byte. A start bit announces the byte. Eight data bits follow, then an even parity bit and one stop bit. Even parity means the eight data bits and the parity bit together contain an even number of ones. For `1Eh` the four one bits already form an even count, so parity is zero.

A single bit lasts about `1 / 9,600 = 104.17 µs`. A full frame of eleven bit times takes about 1.146 ms. Two bytes sent back to back take about 2.292 ms on the wire. This calculation gives a transmission time. The scan interval, the time already spent in a queue and the time until the CPU accepts an interrupt are separate contributions to the delay experienced at the keyboard.

![Keyboard switches feed the scanner, which sends serial bytes to the interface. An interrupt allows the processor to read them and form key events.](https://raw.githubusercontent.com/wiki/drhelius/Geartowns/hardware-guide/figures/io-keyboard.svg)

*Figure 18.1. The electrical frame surrounds one byte. An ordinary key message takes two such frames. The keyboard controller and the system’s character buffer work at different levels.*

### The host side of the 8042

| Port | Read | Write |
|---|---|---|
| `0600h` | One byte from the controller output buffer | Parameter or data byte to the controller |
| `0602h` | Buffer status and flags | Command |
| `0604h` | Interrupt cause | Keyboard interrupt enable |

The names **input buffer** and **output buffer** are from the point of view of the 8042. Its input receives what the main processor writes. Its output supplies what the main processor reads. This accounts for a reversal that can otherwise make the status names confusing.

| Bit of `0602h` | Meaning |
|---:|---|
| 7–4 | Defined by controller firmware. Avoid treating them as general buffer flags |
| 3 | Undefined |
| 2 | General controller flag |
| 1 | IBF, input buffer full. Wait for zero before writing |
| 0 | OBF, output buffer full. Wait for one before reading |

Reading `0600h` accepts one byte and clears the output-full indication for that byte. Another byte may follow. Test OBF again before taking it. A write while IBF is one can be ignored. Check IBF before each byte, including the final command byte.

Writing bit 0 of `0604h` to one enables ordinary keyboard interrupts on IRQ1. Zero disables them at the interface. A read of the same port reports a normal keyboard interrupt in bit 0 and a keyboard-interface non-maskable interrupt (NMI) in bit 1. The returned bits identify the cause. Keep the intended enable setting separately.

Reading a data byte services the keyboard side of the request. The interrupt controller has its own end-of-interrupt procedure. An interrupt handler should retain the first byte of an unfinished message if the second is still on its way. The status bits give no reliable count of how many more events can wait behind the visible byte. In particular, the size of the BIOS character buffer is a poor estimate of how long the hardware can go without service.

## The language of the keyboard

A key press is called a **make** and a release a **break**. The first byte of a key message has bit 7 set. The second has bit 7 clear and carries a seven-bit **key address**, also called a scan code. This is a label for a key position. The letter eventually displayed can depend on Shift, a language mode and the selected character encoding.

| First-byte bits | Ordinary key message |
|---|---|
| 7 | One marks the beginning |
| 6–5 | `00` thumb-shift, `01` JIS, `10` new JIS, `11` special traffic |
| 4 | Zero for make, one for break |
| 3 | Control held |
| 2 | Shift held, or a half-voiced sound combination on an appropriate layout |
| 1 | Left thumb-shift combination |
| 0 | Right thumb-shift combination |

**JIS** refers to the Japanese Industrial Standards keyboard layout. A thumb-shift keyboard has two large keys within reach of the thumbs. Pressing one together with a character key forms a **chord**, a combination interpreted as one input. The two thumb bits tell the receiver which combination occurred. On an ordinary JIS keyboard they remain zero.

**Typematic** is the generation of repeated messages while a key remains down. The repeat header has its top four bits set, `F0h` through `FFh` according to the low modifier bits. Its keyboard family is the one already established. The second byte still carries the address. Decode this header before using bit 4 to classify an ordinary release.

### Following a held key

On a JIS keyboard, A has address `1Eh`. With no modifiers the first message is `A0 1E`. If A remains down long enough, a repeat is `F0 1E`. Releasing A gives `B0 1E`. Press and hold Shift first and the A messages become `A4 1E`, `F4 1E` and `B4 1E`. The A address stays the same throughout. Shift itself also has make and break messages.

A character reader may want every repeat. A routine displaying which switches are closed can set a bit on the make, leave it set through any repeats and clear it on the break. This second use exposes an important property of serial input. If the break goes missing, an unlimited number of later samples of the software state can be wrong.

### Key addresses by position

The table gives successive addresses in order within each range. The basic JIS and thumb-shift keyboards were available both with and without a numeric keypad. The keypad versions include additional programmable function (PF) keys. A key’s existence and its legend can differ between layouts.

| Address or range | Keys in order |
|---|---|
| `01h`, `02h–0Bh` | Escape, then 1 2 3 4 5 6 7 8 9 0 |
| `0Ch–0Fh` | Minus, caret, yen, Backspace |
| `10h`, `11h–1Ah` | Tab, then Q W E R T Y U I O P |
| `1Bh–1Dh` | At sign, left bracket, Return |
| `1Eh–26h` | A S D F G H J K L |
| `27h–29h` | Semicolon, colon, right bracket |
| `2Ah–30h` | Z X C V B N M |
| `31h–35h` | Comma, period, slash, the extra key beside slash, Space |
| `36h–39h` | Keypad multiply, divide, plus, minus |
| `3Ah–3Dh` | Keypad 7 8 9 and equals |
| `3Eh–40h` | Keypad 4 5 6 |
| `42h–47h` | Keypad 1 2 3, Enter, 0 and decimal point |
| `48h`, `4Ah`, `4Bh` | Insert, keypad 000, Delete |
| `4Dh–51h` | Up, Home, Left, Down, Right |
| `52h`, `53h` | Control, Shift. Both ordinary Shift positions use `53h` |
| `55h–5Ah` | Caps, Hiragana, nonconversion, conversion, Kana/Kanji, Katakana |
| `5Bh`, `5Ch` | PF12, Alt where fitted |
| `5Dh–66h` | PF1 through PF10 |
| `67h`, `68h`, `69h` | Left thumb, right thumb, PF11 |
| `6Bh–6Dh` | Dictionary and word registration controls |
| `6Eh`, `70h` | Previous line, next line, with Home between them physically |
| `71h–73h` | Editing or width key according to layout, Cancel, Execute |
| `74h–7Bh` | PF13 through PF20 |
| `7Ch`, `7Dh` | Break key, Copy key |

The **Break key** at `7Ch` is a physical key. Its make and break are ordinary transitions of that key. The release of every other key is also called a break, but none needs to send address `7Ch`.

Several thumb-shift positions differ from the familiar JIS rows. The far right of the number row has `29h`. The rows beginning with Q and A have additional controls `6Ah` and `6Fh` at their left. Control and Tab move to the bottom row near the two thumb keys. Return remains `1Dh`. A reader that keeps the keyboard family along with the address can account for such differences.

### Other messages on the same link

An extension can identify itself and send information without having its data mistaken for a sequence of ordinary key presses. The first two bytes have the following forms, with binary bits shown from 7 to 0.

| Information | First byte | Next byte |
|---|---|---|
| Device attributes | `111010ii` | `0jjsssss` |
| Extended data | `111011ii` | `0jjnnnnn` |

Join the two-bit fields ii and jj to obtain a four-bit device number, `4 × ii + jj`. In an attribute message the low five bits of the second byte hold status. In a data message they supply a count which includes the second byte itself. Zero denotes 32. For example, `ED 43` has ii equal to 1, jj equal to 2 and a count of 3. It belongs to device 6 and two more data bytes follow the count byte. The controller passes the extension information through.

The leading one and continuation zero also provide a way to regain byte alignment. A new leading byte during an unfinished ordinary pair gives the receiver a place to start again. Record that the earlier message was incomplete. A replacement header cannot reconstruct a lost key release.

## Commands, repeat rates and reset

For the common one-byte commands, wait until IBF is clear and write the command to `0602h`. When a command takes parameters, load the parameter bytes through `0600h` first. The command written last tells the controller what to do with them.

| Command | Effect |
|---|---|
| `A1h` | Reset to defaults, taking priority over ordinary activity |
| `A4h`, `A5h` | Enable or disable thumb-shift chord monitoring. Disabled at reset |
| `A9h`, `AAh`, `ABh` | Delay before first repeat of 400, 500 or 300 ms. Default 400 ms |
| `ACh`, `ADh`, `AEh` | Interval between repeats of 50, 30 or 20 ms. Default 30 ms |
| `B0h`, `B1h` | Enable or disable alternating cursor codes for a diagonal. Enabled at reset |
| `B2h` | Acknowledge a confirmed keyboard NMI |
| `B3h–BFh` | Reserved for extensions |

The two repeat settings have different effects. With the defaults, a key held from 0 to 495 ms can generate a make and repeats near 400, 430, 460 and 490 ms before its release. The nominal steady rate is `1,000 / 30 ≈ 33.3` repeats/s. The fastest interval gives 50 repeats/s in isolation. Other controller traffic can delay delivery.

An outgoing extension command uses a leading pattern `110riiii` with a reserved bit r and four device bits. Its count has seven available bits, `0nnnnnnn`, and the data bytes have their top bit clear. This count format differs from the five-bit incoming form. The controller’s parameter-first port convention still matters.

Reset sequences can generate incoming bytes of their own. An MX with a JIS keyboard returned `B0 7F E8 25` after `A0h` followed by `A1h` at the command port. Two successive `A1h` commands gave the shorter `B0 7F` response. Writes of `A1h` or `A2h` to the data port also produced the longer sequence on that equipment. This is a reason to drain reset responses using OBF and recognize them in context. A fixed number of blind data reads can consume the first real key on one unit or leave a response pending on another.

### Where characters appear

The keyboard BIOS at `INT 90h` takes the stream a step further. It keeps key states, converts according to the chosen mode and can place the results in a 128-entry **ring buffer**, a block of memory whose read and write positions wrap back to the beginning. With buffering enabled, unread entries remain until consumed and new input is discarded if the ring is full. With buffering disabled, the next entry can overwrite an unread one.

In BIOS scan mode, bit 7 of the returned **single scan byte** marks a release. Thus A can return `1Eh` on press and `9Eh` on release. The raw hardware pair for the latter was `B0 1E`. In encoded mode the service can instead return a character, using seven-bit ASCII or Japanese encoding. The main-row 1 and keypad 1 can produce the same character while retaining distinct key addresses. None of these conversions takes place on the serial wire.

## Two nine-pin controller ports

The controller sockets use direct parallel signals. Read `04D0h` for connector 1 or `04D2h` for connector 2. A single write to `04D6h` controls both. Each connector has four direction inputs, two trigger lines and a common line, COM, whose level the computer can change. Pin 5 supplies power (VCC). Pin 9 is ground (GND).

| Connector pin | Input bit | Ordinary meaning | Output bit at `04D6h` for connector 1 / 2 |
|---:|---:|---|---|
| 1 | 0 | FWD, Up | — |
| 2 | 1 | BACK, Down | — |
| 3 | 2 | Left | — |
| 4 | 3 | Right | — |
| 6 | 4 | TRIG1, A | 0 / 2 |
| 7 | 5 | TRIG2, B | 1 / 3 |
| 8 | 6 | COM sense, dependent on the device | 4 / 5 |

Leave bits 7–6 of the output byte zero. Keep a working copy of the other bits. A write intended to poll the mouse on connector 2 can change up to three lines on connector 1 if that copy is lost.

The six ordinary pad inputs are **active low**. A released switch gives one and an asserted switch gives zero. Set the two trigger outputs high to let the external buttons determine the readings. On the Marty pad, holding a trigger output low makes the corresponding input read low regardless of the switch. This behaves like the logical AND of the output setting and the released-switch level. A controller with active electronic outputs can use the lines differently.

Write `0Fh` for both COM lines low and all four trigger outputs released. This is also the ordinary setting for reading an MSX-style two-button control. A resting pad gives `3Fh` in the low six bits. A press of A clears bit 4, leaving `2Fh`. Right plus A clears bits 3 and 4, giving `27h`. Inverting just the low six bits gives `18h`, a convenient positive indication of the two active inputs.

### Opposite directions as extra buttons

The mechanics of a direction rocker make certain combinations unavailable. The Towns pad uses them for two extra controls. Run pulls both horizontal lines low. Select pulls both vertical lines low.

| Control alone | Direction bits 3–0 | Low six bits with A and B released |
|---|---|---|
| Rest | `1111` | `3Fh` |
| Up | `1110` | `3Eh` |
| Down | `1101` | `3Dh` |
| Left | `1011` | `3Bh` |
| Right | `0111` | `37h` |
| Up and Right | `0110` | `36h` |
| Run | `0011` | `33h` |
| Select | `1100` | `3Ch` |

Decode the opposing pair before treating its members as motion. Run held with Up gives `32h`. Bits 3 and 2 still announce Run, while bit 0 announces Up. If a separate switch or adapter can actually close Left and Right at once, the receiver cannot distinguish that closure from Run. Combining the raw active-low bytes from two sockets by AND can produce the same ambiguity when one control points left and the other right.

A pad has no keyboard-style queue. A press and release wholly between two reads is invisible. To detect a new press, keep the previous active-high button mask and take the bits set in the current mask that were clear in the old one. A held key then produces one transition and many identical states.

## What COM changes

On the standard Towns pad, bit 6 normally follows COM. A different peripheral can return information on this line or use COM as a selector. A **multiplexer** connects one of several inputs to a shared output. With one selector line, two independent groups of switches can use the same six input bits.

### Marty pad and Zoom

The Marty pad keeps the directions and two main buttons available in either COM state. Bit 6 is high only while COM is high **and** Zoom is pressed. It does not simply follow COM. The same behavior appeared at both sockets of a Marty 2.

| Switches | COM low | COM high | COM low with both trigger outputs low | COM high with both trigger outputs low |
|---|---|---|---|---|
| Released | `3Fh` | `3Fh` | `0Fh` | `0Fh` |
| A | `2Fh` | `2Fh` | `0Fh` | `0Fh` |
| Zoom | `3Fh` | `7Fh` | `0Fh` | `4Fh` |
| Zoom and A | `2Fh` | `6Fh` | `0Fh` | `4Fh` |

In the last column the A state is lost while the Zoom state remains visible. This separates the path through the trigger lines from the COM path. It also shows why inverting all seven bits as one group would reverse the meaning of Zoom.

### Six-button controls

The six-button Towns pad puts the ordinary directions and Run/Select combinations on the low COM selection. On the high selection it substitutes four more buttons while retaining A and B. The Power Stick Fighter (CPSF) uses a related but distinct assignment. Read each group with its own interpretation.

| Device and COM setting | Bit 0 | Bit 1 | Bit 2 | Bit 3 | Bit 4 | Bit 5 |
|---|---|---|---|---|---|---|
| Towns six-button, low | Up | Down | Left | Right | A | B |
| Towns six-button, high | Z | Y | X | C | A | B |
| CPSF, low | Up | Down | Left | Right | A | B |
| CPSF, high | R | Y | X | Select | L | Start |

For example, read the low six bits at connector 1 after writing `0Fh`, then after writing `1Fh`, with connector 2 kept at COM low. Suppose these samples are `3Fh` and `37h`. Only bit 3 changed. On the six-button Towns pad this reports C. On the CPSF it reports Select. The original passive pad could report Right on both reads. The interpretation depends on the peripheral. There is no separate eighth switch wire on the nine-pin plug. Treat bit 7 of a port read as device- or interface-specific and decode the switch groups from the six signal bits.

## Reading relative movement

The Towns mouse uses the four direction lines as a four-bit data bus. A group of four bits is a **nibble**. The computer changes COM to ask for each nibble, so one horizontal byte and one vertical byte require four edges. A transition that requests or captures information is called a **strobe**. Repeating a read without changing COM only samples the lines again.

Start with COM high. Its first falling edge requests the high nibble of X. The next rising edge requests the low nibble of X. A second falling and rising pair gives the high and low nibbles of Y. TRIG1 and TRIG2 continue to report the two buttons, active low. The movement nibbles are numerical values. Do not invert them as if they were pad switches.

![Mouse transaction showing the falling, rising, falling and rising COM edges with a useful sample time after each edge.](https://raw.githubusercontent.com/wiki/drhelius/Geartowns/hardware-guide/figures/io-mouse.svg)

*Figure 18.2. One workable schedule in microseconds. The dots show when the processor samples the lines. The first sample leaves the mouse twice as much time to respond as the others.*

| Event | Interval from previous edge | Output delay after this edge | Sample after this edge |
|---|---|---:|---:|
| Falling, X high | At least 300 µs after previous packet’s last edge | Up to 80 µs | Between 80 and 100 µs |
| Rising, X low | 100–150 µs | Up to 40 µs | Between 40 and 50 µs |
| Falling, Y high | 50 to less than 150 µs | Up to 40 µs | Between 40 and 50 µs |
| Rising, Y low | 50–150 µs | Up to 40 µs | Between 40 and 50 µs |

The delays in the last column are measured from the **edge**, independently of the time remaining before the next edge. The mouse needs longer to prepare the first value. The interval from the second to the third edge is particularly sensitive. At 150 µs or more the mouse can time out and clear its coordinate information. Choose an interval well inside the allowed range. A long interrupt routine in the middle of a packet can turn a valid pair of X nibbles into part of a failed transaction. Discard an incomplete sample and return to the idle interval before trying again.

### A packet at connector 2

Take connector 1 at COM low with its triggers released. Place `2Fh` on `04D6h` to start connector 2 at COM high. Read each sample from `04D2h`. The following times are measured from the first falling edge.

| Edge time | Write `04D6h` | Sample time | Example input | Low nibble |
|---:|---|---:|---|---|
| 0 µs | `0Fh` | 90 µs | `3Fh` | `Fh` |
| 120 µs | `2Fh` | 165 µs | `74h` | `4h` |
| 200 µs | `0Fh` | 245 µs | `30h` | `0h` |
| 280 µs | `2Fh` | 325 µs | `75h` | `5h` |

The next first edge can come at 580 µs or later. Combine each pair by multiplying the high nibble by 16 and adding the low nibble. The two bytes are `F4h` and `05h`. Both button inputs stayed high.

Movement is in **two’s complement**. For an eight-bit value below 128 keep the number. For a value of 128 or more subtract 256. Thus `F4h` represents `244 − 256 = −12` and `05h` represents +5. The Towns convention gives **negative X to the right and negative Y down**. This packet means twelve counts right and five up. For a display whose coordinates grow rightward and downward, subtract the signed mouse deltas from the accumulated coordinates. Perform that calculation in a wider signed quantity because the opposite of −128 cannot fit in a signed eight-bit result.

### Counts, distance and speed

A resolution of 100 counts per inch gives `25.4 / 100 = 0.254 mm` per count. At 200 counts per inch each count represents 0.127 mm. The horizontal displacement in the example is therefore 3.048 mm on the first mouse or 1.524 mm on the second.

The largest positive signed eight-bit value is 127. At ten reports per second a single packet can express only 127 positive counts per 100 ms. At fifty reports per second the same range permits 6,350 positive counts/s. For a 200-count-per-inch mouse this is about 0.806 m/s. This calculation concerns the range of the report. It does not specify whether a given mouse retains, clips or loses excess movement. The gap between packets has a minimum for the electronics and a practical maximum set by speed and resolution.

The native mouse service normally samples about every 20 ms. The short strobe timings above apply **inside** that sampling operation. The service can then accumulate movement counts, keep the last button transitions and position a cursor. Its initial scale is eight pulses per pixel on each axis. A simple scale of eight gives one pixel and a remainder of four from twelve counts. Retaining the remainder lets two later pairs of counts produce the next pixel. Without this accumulation, slow motion in small packets could disappear. Hiding the cursor can leave the position and transition counters running.

## A controller that sends its own clock

An analog stick reports **position**. A lever held halfway to the right should continue reporting that displacement from center in every sample. The mouse, after moving the same distance and stopping, would report no further motion. The computer’s nine-pin input need only sense digital levels in either case. An analog-to-digital converter inside an intelligent controller can turn the lever voltage into a number first.

In the computer mode of the Cyber Stick family, a falling edge on COM requests a report. The controller then sets the pace. Pins 1–4 carry data bits 0–3. Pin 6 supplies an alternating phase indication and pin 7 an acknowledgment pulse. Leave the host trigger outputs released so these signals are visible. The host watches for the expected phase and a valid data interval on the acknowledgment line. It does not send one COM edge per nibble as it does with a mouse.

The analog report has twelve nibble positions. The button fields use active-low levels. Axis fields are numerical. Some members of the family have fewer axes or use different names for the fourth control.

| Nibble, counting from 1 | Meaning |
|---:|---|
| 1 | Main group of four button indications |
| 2 | Additional switches including Start and Select |
| 3, 4 | High nibbles of Y, then X |
| 5, 6 | High nibbles of throttle and fourth channel |
| 7, 8 | Low nibbles of Y, then X |
| 9, 10 | Low nibbles of throttle and fourth channel |
| 11 | Separate indications for the two pairs of A and B switches where fitted |
| 12 | Reserved end position |

The high and low parts of one axis are four positions apart. If nibble 4 is `Ah` and nibble 8 is `3h`, the X sample is `A3h`. With a nominal center of `80h` this gives a displacement of `163 − 128 = 35` counts. A practical center measurement can account for a spring that returns a few counts away from the nominal value. A small interval about that center, called a **dead band**, keeps those variations from producing unwanted motion.

A controller in digital mode can instead drive direction switches and choose a second group with COM. The connector has stayed the same through all these examples. What matters at the instant of a read is which end has just changed a signal, how long the lines have had to settle and whether the four low bits represent four switches or part of a number.

---

[← Removable IC memory cards](FM-Towns-Hardware-Guide-17) · [Guide contents](FM-Towns-Hardware-Guide) · [Serial links, modems and printers →](FM-Towns-Hardware-Guide-19)
