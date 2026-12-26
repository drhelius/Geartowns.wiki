# 21. Expansion buses and connectors

A storage card has to solve two problems before it can move a single byte. It must recognize the cycles intended for it, and it must know when it may drive the wires. A mistake in the first can make two devices answer at once. A mistake in the second can make an otherwise correct bus appear dead several connectors away.

## Three different kinds of expansion

A **dedicated connector** carries signals for one function. A RAM module gets row and column timing. A video board gets pixel timing, analog color and synchronization. A modem can borrow a serial channel that already exists. These arrangements save circuitry on the option card.

A **general expansion bus** has addresses, data and transfer controls. An option identifies its own cycles, keeps local registers and can interrupt the CPU. Some cards can take ownership of the bus themselves. An expansion card installed at a fixed port also has to agree with every other card on the use of interrupts, DMA and address ranges. There is no universal assignment negotiation implied by the connector.

A **peripheral bus** such as SCSI sits on the far side of a host adapter. It has its own arbitration, device numbers and cable timing. The processor sees the local adapter's registers. Disk units on the external cable share the adapter's interrupt and host data path, even if they have different target numbers.

The original tower has internal positions for a numeric unit, main-memory modules and specialized options. Its external I/O expansion unit supplies three general slots. The 1F family revises the internal options, including the dedicated musical interface position. The 10F generation puts two general positions and a video position at the rear and dispenses with the original external expansion-unit connector. Later desktop and integrated systems vary again. Always distinguish the expansion-unit bus described here from a connector that merely occupies a similar position on another case.

## The original expansion-unit bus

The 96-contact connector has three rows, A, B and C, numbered 1 to 32. The bus has 24 byte-address bits and a 16-bit data path. At any given moment a **master** drives the address and operation. A selected **responder** accepts the write data or supplies read data. The processor normally originates a cycle, but an authorized card can become master.

The local card sees at most 16 MiB of byte addresses at once. The much larger CPU expansion allocation in Chapter 3 is a system-side decode region. It does not imply 30 separate address lines at a card. A card decoding only part of the 24-bit address will repeat its registers at multiple places unless a higher-level select restricts it.

The bus clock is 8 MHz, so a period is 125 ns. A separate LINECK reference is 1.2288 MHz. It supplies convenient communications timing without tying serial speed to the instruction rate. The card's active-low WAITR signal lets a responder extend a transaction. It must change in step with the bus clock.

### Which byte is active?

`BHE#` enables the high eight bits. Address line A0 distinguishes an even starting address from an odd one. Together they select the lanes. The table gives **electrical levels**, so zero in the first column means asserted.

| BHE# | A0 | Data carried |
|---:|---:|---|
| 0 | 0 | Both bytes at an even address |
| 0 | 1 | Upper lane D8–D15, one byte at an odd address |
| 1 | 0 | Lower lane D0–D7, one byte at an even address |
| 1 | 1 | No lane, an invalid transfer |

An aligned word `1234h` uses `34h` on D0–D7 and `12h` on D8–D15. The same word beginning at an odd address needs two cycles. The first places `34h` on D8–D15. The second places `12h` on D0–D7 at the next even address. A byte-wide device that listens only to the lower lane naturally has registers two port numbers apart. A card that accepts adjacent byte ports must also deal with the odd lane.

The separate active-low read and write commands are MRDC and MWTC for memory, IORC and IOWC for I/O. During an I/O read, a card checks the address and qualifying select, drives only the requested data lane while IORC is active and releases it after the read. On a write it samples the selected lanes. A card that leaves its outputs enabled after a read can fight the very next bus master, even if it decodes addresses correctly.

## Requests, grants and ownership

Interrupt service, DMA and bus mastering traverse different signals. The expansion unit carries several active-low interrupt inputs and an interrupt acknowledge. Its NMI input responds to a falling edge. The expansion DMA request identified as DRQ3 is asserted high with a low DACK3 response. The external unit has the separate DMA controller introduced in Chapter 4. DRQ3 is a signal name on the connector, not a complete description of its internal routing. It does not give a card permission to use main controller channel 3, which serves the internal CD drive.

A master-capable board requests a grant along a chain of connectors. The request travels toward the system, while the grant travels toward the requesting board. The position closest to the head of the chain has first choice. CN1 is the leftmost position viewed from the front of the expansion unit.

![Request and grant propagate in opposite directions through three slots. A non-master must pass both paths through.](https://raw.githubusercontent.com/wiki/drhelius/Geartowns/hardware-guide/figures/chain.svg)

*Figure 21.1. CN3 requests ownership. An idle card in front of it must allow the request inward and the grant outward.*

A card that never takes the bus still has two jobs. It links C24 to C25 for the request path and C26 to C27 for the grant path. Omitting either link can leave the card's own registers readable while a downstream master fails. This is why swapping two cards can alter behavior without any change of address or interrupt.

When a master receives the grant, it takes over the address and cycle controls. A data transfer can then travel in either direction. A master reading motherboard RAM drives addresses and read strobes while the motherboard supplies data. On completion the master releases the bus and passes control back through the arbitration logic.

## Expanding dynamic RAM

A memory module needs many data pins but can share address pins between two phases. During **row address strobe** (RAS), the memory captures the row number. During **column address strobe** (CAS), it captures the column. A write command determines whether the selected cells receive new data. **Refresh** periodically restores charge in the dynamic cells even when no program reads them.

The original 72-pin Towns module interface has nine multiplexed address lines. Two nine-bit selections distinguish `512 × 512 = 262,144` positions. At four bytes per position this gives 1 MiB per full-width bank. Another row selection can address a second bank. The four column strobes let the controller select byte lanes. This also explains the slot-specific row signals in the connector table. Counting connector contacts alone cannot establish module compatibility.

![A row is selected before a column. Four byte lanes then supply an aligned doubleword.](https://raw.githubusercontent.com/wiki/drhelius/Geartowns/hardware-guide/figures/dram.svg)

*Figure 21.2. An illustrative read of one bank. The column strobes select which byte lanes participate. Refresh uses the same storage array between ordinary accesses.*

Some expansion configurations use MEMINH to inhibit the normal system ROM or RAM response. An expansion memory board must establish its own decode in time to keep the onboard memory from driving the same cycle. The low-speed control on UX accommodates the extra delay. An inhibit signal left asserted at the wrong time can mask a region of working RAM.

## Extending the picture

A video card needs information that a slow sequence of processor writes could never deliver for every dot. Its connector carries five digital lines per primary color, together with clock and field signals. It also has analog paths for the computer's own image and external video. The digital red, green and blue groups contain 15 bits altogether. A single set of samples therefore has `2¹⁵ = 32,768` possible color values.

The card can synchronize to an external picture, use the computer image as an overlay and supply the combined output through its own RGB connector. The computer's normal monitor socket still carries its own path. For example, a title may be visible on a monitor connected to the main unit but the background video may appear only at the card output. To investigate, trace the external sync, the pixel switching decision, the selected output and the monitor in that order. The capture case also requires a writable destination in VRAM.

Some configurations include a television tuner. Tuning a radio-frequency channel, selecting the matching sound and supplying video to a display are jobs of the tuner. They are distinct from drawing pixels into VRAM. A tuner can give a picture without requiring the CPU to sample a frame. For the FMT-416 interface, read `0606h` bit 0 before sending control data. Zero means the serial control buffer can accept data. One means full. This indication has no general keyboard or video meaning on machines without that option.

## Analog output and the monitor

The original main RGB socket has 15 contacts. Red, green and blue each use an analog signal of about 0.7 V peak to peak into 75 Ω. Adjacent return conductors provide short current paths. Composite sync has a nominal 1 V peak-to-peak signal into 75 Ω. Separate horizontal and vertical signals use transistor-transistor logic (TTL) levels, with separate thresholds for digital low and high. The two forms of synchronization differ electrically as well as in waveform.

For a nominal 0.7 V across 75 Ω, the change in load current is about 9.3 mA. With a source having a matching series impedance, adding a second parallel 75 Ω termination reduces the voltage. This can make a correctly programmed white area look gray. An unconnected high-impedance input can show too much voltage instead. The expected level is specified **at the intended load**.

A cable can carry the right red, green and blue values while delivering a line rate that the monitor cannot follow. Check the horizontal frequency, vertical frequency, sync type and pin assignment separately. A rearrangement of contacts cannot convert a 15 kHz picture into a 31 kHz picture. The television converter in the Marty performs a timing operation as well as an electrical one.

The [connector tables](FM-Towns-Hardware-Guide-Appendix-A) collect the original contact assignments by circuit. Connector design, viewing direction and installed options are all part of interpreting those numbers.

---

[← The musical interface](FM-Towns-Hardware-Guide-20) · [Guide contents](FM-Towns-Hardware-Guide) · [From power-on to the first program →](FM-Towns-Hardware-Guide-22)
