# 19. Serial links, modems and printers

A program has sent the last byte of a page. May it switch off the transmitter? May it reuse the page buffer? Has the printer actually printed the page? The three answers can be different. The distinction between a byte accepted by a register and a job completed at the far end of a cable is central to both communications interfaces.

## A byte in time

The built-in serial circuit is an 8251-compatible **universal synchronous/asynchronous receiver/transmitter** (USART). It accepts a parallel value from the CPU and shifts the bits out over time. A separate path receives bits and collects them into a parallel value. This permits simultaneous transmission and reception.

In asynchronous operation the line rests at a logical one. A zero **start bit** marks the beginning of a character. The data bits follow, least significant first. An optional parity bit adds a simple error check. The line then returns to one for the stop interval. A receiver can use the start transition to align its own timing to each new character. A clock at sixteen times the bit rate gives it several chances to examine the line within a bit period.

![The start bit, eight bits of 53h starting at bit zero, and one stop bit with sampling marks](https://raw.githubusercontent.com/wiki/drhelius/Geartowns/hardware-guide/figures/serial.svg)

*Figure 19.1. The byte `53h` in eight-bit asynchronous format without parity. The diagram shows logic values. The RS-232C line driver changes voltage levels and polarity at the connector.*

With eight data bits, no parity and one stop bit, often written **8N1**, each byte takes ten bit periods. At 9,600 bit/s the fastest continuous stream is 960 bytes/s. If an unbuffered receiver has one character waiting when the next character finishes, it can lose data after little more than a millisecond of delay.

In synchronous operation both ends have continuous bit timing. The receiver searches for a designated pattern of one or two synchronization characters to establish the byte boundary. When the transmit data run out, the transmitter can send synchronization characters to keep the stream going. The optional internal modem uses the asynchronous path.

## From the timer to the connector

The serial block can use the output of the board's second timer or external timing signals. Channel 4 of the board timers has a 1,228,800 Hz input. For an internal clock and a USART multiplier `M`, the count is

`N = 1,228,800 / (M × bit rate)`.

| Bit/s | Count for ×16 | Count for ×64 where commonly used |
|---:|---:|---:|
| 300 | 256 | 64 |
| 600 | 128 | 32 |
| 1,200 | 64 | 16 |
| 2,400 | 32 | 8 |
| 4,800 | 16 | — |
| 9,600 | 8 | — |
| 19,200 | 4 | — |

For 9,600 bit/s, choose a square wave with count 8. Channel 4 is local counter 1 of the second timer. Write `76h` to `0056h`, then `08h` and `00h` to `0052h`, observing the timer access spacing. The USART now receives 153,600 clocks each second on a path set to use that output. The same count with a ×64 receiver would produce a fourfold error.

**RS-232C** defines an electrical interface for serial data and control. The computer acts as a data terminal (DTE). A modem, the device that modulates and demodulates a signal for the communications line, normally acts as data communications equipment (DCE). With two terminals connected directly, a crossover cable must route each transmit output to the other receive input. The handshake connections must also match the flow control in use.

| Circuit | Name on the connector | Meaning from the computer's side |
|---|---|---|
| Transmit and receive | SD, RD | Outgoing and incoming serial data |
| Request to send | RS or RTS | Output requesting use of the link |
| Clear to send | CS or CTS | Input permitting transmission |
| Terminal ready | ER or DTR | Output indicating the terminal is ready |
| Data set ready | DR or DSR | Input indicating remote equipment readiness |
| Carrier detect | CD | Input indicating a carrier at the modem |
| Calling indicator | CI | Input reporting a call |
| Timing | ST1, ST2, RT | Transmit clock out, transmit clock in, receive clock in |

There is one built-in USART. The internal modem card and external connector share it. Read `0A0Ah` bit 5, where zero indicates an installed modem. Writing bit 7 clear leaves hardware selection to card detection. With bit 7 set, bit 6 clear selects the external connector and bit 6 set selects the modem. Thus `80h` forces external routing and `C0h` chooses the internal path. Keep the low six bits clear. Finish the current transmission before changing the route.

## Programming a stateful control port

Port `0A00h` reads a received byte or writes a byte to send. Reading `0A02h` gives status. Writing `0A02h` can mean three different things depending on the preceding writes.

1. After reset the next write is a **mode** byte.
2. Synchronous mode consumes one or two synchronization bytes next. Asynchronous mode skips this step.
3. Further writes are **commands** until an internal reset returns the port to step 1.

When taking ownership of an idle but unknown interface, three zero writes followed by `40h` at `0A02h` bring it back to mode selection. The zeros cover even a mode byte and two synchronization positions. The `40h` command resets the control sequence. This procedure discards the previous configuration. It is inappropriate on a live connection.

### Mode and command fields

| Mode bits | Asynchronous meaning |
|---|---|
| 7–6 | `01` one stop bit, `10` one and a half, `11` two. Avoid `00`. |
| 5, 4 | Bit 4 enables parity. Bit 5 selects even when one, odd when zero. |
| 3–2 | `00` through `11` select five through eight data bits. |
| 1–0 | `00` selects synchronous mode. `10` and `11` select asynchronous ×16 and ×64. The chip's ×1 asynchronous setting `01` is outside the normal Towns serial configuration. |

For synchronous operation set bits 1–0 to zero, bit 6 to zero for internal character synchronization and bit 7 to one for a single synchronization character or zero for two. The parity and length fields keep their meanings.

| Command bit | Effect when set |
|---:|---|
| 7 | Hunt for synchronization in synchronous receive mode |
| 6 | Internal reset, return to mode selection |
| 5 | Assert RTS |
| 4 | Reset parity, overrun and framing error indications |
| 3 | Send break, holding the data output at logical zero |
| 2 | Enable receiver |
| 1 | Assert DTR |
| 0 | Enable transmitter |

The mode for 8N1 at ×16 is `4Eh`. Command `37h` requests transmission and reception, asserts the handshake outputs and clears errors. A later error-reset command should include the ongoing enables and handshake levels. Sending `10h` alone also clears the other control bits. Keep the desired command in memory so it can be reconstructed without reading status as if it were the command.

## Following a character through the USART

The transmitter has a holding register in front of a shift register. While one byte is leaving bit by bit, the next may wait in the holding register. This gives two distinct indications at `0A02h`.

| Bit | Read meaning |
|---:|---|
| 0 | TxRDY. Space in the transmit holding register. |
| 1 | RxRDY. A received character is available at `0A00h`. |
| 2 | TxEMPTY. Transmit holding and shift stages are empty. |
| 3 | Parity error |
| 4 | Overrun, a new character arrived before the earlier one was collected |
| 5 | Framing error, the stop level was wrong |
| 6 | Synchronization detected in synchronous mode or break detected in asynchronous mode |
| 7 | DSR state |

A write consumes the ready space. Once the holding byte moves into the shifter, TxRDY can return while most of the character is still on its way. The status bit describes space even when CTS is blocking output. The external ready signal used by interrupt logic also depends on the transmit controls. For a final line change, wait for TxEMPTY with a deadline. A cable that never asserts CTS can otherwise hold the program forever.

An arriving character sets RxRDY. Reading `0A00h` clears it when no further character is waiting. The short data widths use the low bits of the byte. Parity, overrun and framing indications persist until error reset. A synchronous detection indication clears on a status read. An asynchronous break can persist until the input goes high again. Save the first status alongside the data when diagnosing a damaged character.

### Events and external clocks

Read `0A04h` bits 3–0 for DSR, carrier detect, CTS and calling indicator respectively. A one denotes the asserted condition. The interrupt-cause port `0A06h` identifies a calling event in bit 2, CTS in bit 1 and a USART cause in bit 0. For the latter, inspect the saved USART status.

The control byte at `0A08h` selects the timing and interrupt sources.

| Bits | Function |
|---|---|
| 7, 6 | One selects an external clock for transmit or receive respectively. Zero uses the internal source. |
| 5 | One forces DTR active. Zero lets the command register control it. |
| 4–0 | Set the desired enables for calling indicator, CTS, synchronization detect, receive ready and transmit ready, in that order. |

IRQ2 reaches master input 2. A receive handler should read ready data promptly and defer lengthy character processing. A transmit handler should feed a waiting character or disable the ready interrupt when its software queue becomes empty. Otherwise the transmitter can be continuously ready with nothing to send.

### Buffered machines

The ME, MA, MX and related boards add first-in, first-out buffers (FIFOs). An eight-entry buffer holds a short burst in arrival order. At 19,200 bit/s with 8N1, eight complete characters occupy about 4.17 ms. This gives the processor more freedom to service another device, at the cost of more outstanding data when a connection must be closed.

Check `0A0Dh` bit 7 for zero before using the extension. Write `0A0Ch` bit 7 high for FIFO operation or low for the original interface. Read `0A0Eh` bit 7 for overall transmit completion, bits 6 and 5 for transmit full and empty, and bits 3 and 2 for receive full and empty. A partially filled buffer is neither full nor empty. Bit 5 can become one while the shifter is still busy. Bit 7 waits until even the final stop bit has gone out for its full duration. To clear a buffer, assert write bit 4 for transmit or bit 1 for receive for at least 1 µs, then write zero. This discards queued bytes.

## Eight wires to a printer

The printer interface moves eight bits at once. The parallel data path goes outward, while separate status wires bring information back. The computer puts a byte on PD1 through PD8, then pulses a **strobe** to tell the printer that the data are stable. The printer can assert BUSY while accepting the byte and pulse ACK low to acknowledge it. The Towns supplies the strobe automatically with a data write.

![The data settle before the active-low strobe. The printer becomes busy and later pulses acknowledge.](https://raw.githubusercontent.com/wiki/drhelius/Geartowns/hardware-guide/figures/printer.svg)

*Figure 19.2. One possible sequence, with the time between events expanded for clarity. The control pulses occupy much less time than a mechanical print operation.*

In the original timing, the data-valid interval is at least 1.5 µs and the negative strobe is at least 0.5 µs wide. The normal exchange allows up to 1 ms for the processing interval shown by the interface timing and an acknowledgment pulse up to 5 µs wide. A printer that has gone offline need never respond. The input latch lets software detect a short pulse after it has ended.

The original outputs use buffered digital drivers. On a typical input, a 10 kΩ pull-up sets the idle level, a 100 Ω series resistor and 100 pF capacitor suppress fast disturbances, and a Schmitt receiver uses different rising and falling thresholds to recover a clean transition. A separate digital latch remembers the pulse for software.

### Status, control and faults

Port `0800h` accepts one print byte on write. Read it first for the following status.

| Bit | Meaning when one |
|---:|---|
| 7 | Printer busy |
| 6 | Paper empty or low |
| 5, 4, 3 | Optional fuse fault, print-head temperature fault and power present respectively |
| 2 | Acknowledgment remembered |
| 1 | Fault or offline event remembered |
| 0 | Ready for a programmed byte transfer |

Use bit 0 to decide whether to write in polled operation. A missing optional signal has no reliable meaning. When bit 1 reports a fault, read `0802h` to obtain online status in bit 3 and the three printer-specific RINF lines in bits 2–0. That read also clears the ACK and FAULT latches. Save the first status before doing so. Treat the second status as diagnostic information only in the fault condition.

Port `0804h` write bit 1 enables acknowledgment interrupts and bit 0 enables fault interrupts. They share IRQ12. Disable unwanted interrupts when the printer is idle. A user changing paper should not produce a stream of unexpected work.

Port `0802h` has a separate write function. Bit 1 requests initialization after pending work finishes. Bit 2 requests forced interruption on printers supporting it. Return the selected line to zero after the printer's required pulse interval to initiate the reset action. Keep unsupported output bits clear.

For a long page, program main DMA channel 2 for bytes from memory to the printer. For instance, 132 bytes require count `0083h` and single-transfer mode `48h`. Clear bit 2 of the DMA mask at `00AFh` and write bit 0 at `0802h` to start printer DMA. Leave the control register alone until DMA ends and this bit clears automatically. The buffer may be reusable once the bytes have left memory. The final acknowledgment belongs to the interface. Even that acknowledgment says nothing about whether the last sheet has emerged.

---

[← The keyboard, hand controllers and mouse](FM-Towns-Hardware-Guide-18) · [Guide contents](FM-Towns-Hardware-Guide) · [The musical interface →](FM-Towns-Hardware-Guide-20)
