# Appendix A. Connector reference

Begin with the function of the connector and the machine on which it is fitted. The assignments here describe the original tower and its options. Later cases can use different shells and omit entire interfaces. These tables use contact numbers. They do not assume that a view from the cable side has the same left-to-right order as the mating face. The two views are mirror images. Locate the molded numbers before interpreting a row.

**In** means toward the computer. **Out** means away from it. `#` marks a low-true logic line. A supply voltage, an analog signal and a logic high are different electrical quantities even when they share the same connector. A reserved contact has no general-purpose function.

## Desktop controls

| Keyboard contact | Circuit | Direction |
|---|---|---|
| 1, 2 | Digital return | Ground |
| 3 | KSD, serial key data | In |
| 4 | CTLR, host control | Out |
| 5, 6 | Open | — |
| 7, 8 | VCC | Supply |

| Pad or mouse contact | Circuit | Use |
|---|---|---|
| 1, 2, 3, 4 | FWD, BACK, LEFT, RIGHT | Direction switches or mouse data bits 0, 1, 2, 3 |
| 5 | VCC | Peripheral supply |
| 6, 7 | TRIG1, TRIG2 | Button inputs with host output control |
| 8 | COM | Host-controlled common or strobe |
| 9 | GND | Ground |

COM can be driven high or low. Treating contact 8 as a second permanent ground would remove the mouse's timing signal. The [input chapter](FM-Towns-Hardware-Guide-18) explains the output latch that drives both sockets.

## Serial and printer connectors

The RS-232C port uses a 25-contact D-sub. It has separate returns for the frame and signal circuits. Pin 11 has a system function beyond ordinary serial traffic.

| Function | Outputs | Inputs |
|---|---|---|
| Data | 2 SD | 3 RD |
| Flow | 4 RS | 5 CS |
| Equipment ready | 20 ER | 6 DR |
| Line monitoring | — | 8 CD, 22 CI |
| Timing | 24 ST1 | 15 ST2, 17 RT |
| Power control | — | 11 ONOF2 |

Contact 1 is frame ground and 7 is signal ground. Contacts 9, 10, 12–14, 16, 18, 19, 21, 23 and 25 are open.

The printer connector has 24 contacts. The data direction is fixed even when using DMA. The optional status contacts depend on the printer.

| Contacts | Circuit | Direction |
|---|---|---|
| 1 | PSTB#, data strobe | Out |
| 2–9 | PD1–PD8 in order, least significant bit first by pin number | Out |
| 10, 11 | ACK#, BUSY | In |
| 12, 13 | PE, SLCT | In |
| 14–16 | RINF1–RINF3, printer-specific information | In |
| 17 | +5 V indication from printer | In |
| 18, 19 | INPRM#, EXPRM#, normal and forced initialization | Out |
| 20–22 | FAULT#, FUSE#, THSN | In |
| 23, 24 | Return | Ground |

The [communications chapter](FM-Towns-Hardware-Guide-19) connects these signals to the status bits. The logic value returned to the processor can already include inversion or latching.

## External floppy and SCSI

The external floppy port is a 50-contact PCS connector. Several select and ready signals appear twice. These are control and raw recording signals for a drive mechanism. A SCSI connector with the same contact count carries a completely different protocol.

| Floppy function | Computer outputs | Computer inputs |
|---|---|---|
| Select | 18 and 20 DS2#, 19 and 21 DS3# | 4 and 24 RDY2#, 23 and 25 RDY3# |
| Spindle | 26 LOWSPD#, 50 MOTORON# | 6 INDEX# |
| Head and position | 1 HSEL#, 15 STEP#, 16 DIR#, 17 HLD# | 12 TR0# |
| Recording | 7 WD#, 9 WG#, 14 LCR#, 22 SFLT# | 3 RD#, 11 WP# |
| Media and unit type | — | 5 DSKSNS#, 8 DRVSNS# |
| Activity and unsafe state | 2 INUSE#, 13 USRST# | 10 FUN# |
| Returns | 27–49 ground | Shared |

For the original 50-contact SCSI option the assignments are grouped below by bus operation. Signal names follow the bus functions described in [Chapter 16](FM-Towns-Hardware-Guide-16). The data, parity, phase and handshake signals assert low. TERMPWR is power for termination circuitry. Its presence and protection depend on the adapter and the attached devices.

| SCSI function | Contacts |
|---|---|
| Data and parity | 26–33 DB0–DB7, 34 DBP |
| Arbitration and selection | 43 BSY, 47 SEL |
| Message request and reset | 41 attention (ATN), 45 RST |
| Phase | 46 MSG, 48 C/D, 50 I/O |
| Handshake | 49 REQ, 44 ACK |
| Termination supply | 38 TERMPWR |
| Returns | 1–12, 14–25, 35–37, 39, 40, 42 |
| Open | 13 |

## Monitor and video option

The main analog RGB output and the original video option both have 15 contacts. Their extra functions differ. The option outputs the combined picture. Signal levels below refer to the normal loaded connection.

| Contacts | Main output | Video option output |
|---|---|---|
| 1, 3, 5 | Red, green, blue, each 0.7 V peak to peak into 75 Ω | Combined red, green, blue at the same levels |
| 2, 4, 6, 8, 12 | Video return | Video return |
| 7 | Composite sync, 1 V peak to peak into 75 Ω | Composite sync |
| 9 | YS, picture source selection | Unassigned |
| 10 | AVCONT, digital audiovisual control | AVCONT |
| 11 | Unassigned | Unassigned |
| 13 | SCLK, dot-clock reference | Unassigned |
| 14, 15 | HSYNC#, VSYNC#, TTL | HSYNC#, VSYNC#, TTL |

The internal video option uses two rows of 32 contacts. The digital component bus uses DB for blue, DR for red and DG followed by a number for green. **DG without a number** is digital ground. VG is the video return. Keep these functions distinct.

| Circuit | Row A | Row B |
|---|---|---|
| Blue | 1 DB0, 2 DB2, 3 DB4 | 1 DB1, 2 DB3 |
| Red | 4 DR0, 5 DR2, 6 DR4 | 4 DR1, 5 DR3 |
| Green | 7 DG0, 8 DG2, 9 DG4 | 7 DG1, 8 DG3 |
| Timing and field | 10 SFTCKAD, 11 SCLKA, 15 FIELD | 16 HSYNC# |
| Switching | 12 YS, 13 VCRDEN, 14 FR2 | 12 YM, 13 SCEN, 14 FR3, 15 SC5V |
| Sync | 17 VSYNC#, 18 EHSYNC#, 25 ESYN# | 18 ECSYNC# |
| Video | — | 19 CVVIDEO, 20 EVIDEO, 21 PCROUT, 22 PCGOUT, 23 PCBOUT |
| Returns | 16 VG, 19–24 VG | 3, 6, 9–11 DG and 17, 24–28 VG |
| Power | 30 digital +5 V, 32 +12 V | 29 +12 V, 30 digital +5 V, 32 −12 V |
| Unassigned | 26–29, 31 | 31 |

The digital bus carries component samples for the capture path. The analog computer signals PCROUT, PCGOUT and PCBOUT make the computer picture available for mixing. The clock and sync lines determine which sample belongs at each point. The [layer and color chapter](FM-Towns-Hardware-Guide-08) explains how YS, YM and external sync interact.

## Original 72-contact memory modules

The data contacts alternate between the low and high halves of the dword. To follow a data bit from the CPU to the module, find the row for its byte lane and count along the list. Each list gives the contact numbers in **increasing data-bit order**.

| Bits | Module contacts |
|---|---|
| D0–D7 | 2, 4, 6, 8, 20, 22, 24, 26 |
| D8–D15 | 49, 51, 53, 55, 57, 61, 63, 65 |
| D16–D23 | 3, 5, 7, 9, 21, 23, 25, 27 |
| D24–D31 | 50, 52, 54, 56, 58, 60, 62, 64 |
| MA0–MA8 | 12–18, 28, 31 |
| CAS0#–CAS3# | 40, 43, 41, 42 |
| Memory write MWTCB1# | 47 |
| MP0–MP3, unused parity positions | 36, 37, 35, 38 |
| ID0, ID1, unused identification | 67, 68 |
| +5 V | 10, 30, 59 |
| Ground | 1, 39, 70, 72 |
| Open | 11, 19, 29, 32, 46, 48, 66, 69, 71 |

The remaining four contacts depend on the slot. The ranges in the signal names refer to the corresponding megabyte bank on the original tower. Tied-high contacts do not select a bank.

| Slot | 33 and 45 | 34 and 44 |
|---|---|---|
| 1 | Both held high | RAS# for 1–2 MiB |
| 2 | RAS# for 3–4 MiB | RAS# for 2–3 MiB |
| 3 | RAS# for 5–6 MiB | RAS# for 4–5 MiB |

## Original 96-contact expansion connector

Row A primarily carries byte addresses and row C the data. The row letters form part of every contact number. `A11` below means row A, contact 11. The address line on that contact is address bit 8.

| Group | Contact assignment |
|---|---|
| Address bits 0–7 | A2–A9 |
| Address bits 8–15 | A11–A18 |
| Address bits 16–23 | A20–A27 |
| Data bits 0–7 | C2–C9 |
| Data bits 8–15 | C11–C18 |
| High byte enable | A29 BHE# |
| I/O group selects | B4 IOS6#, B5 IOS7# |
| Memory reads and writes | B13 MRDC#, B14 MWTC# |
| I/O reads and writes | B16 IORC#, B17 IOWC# |
| Transfer extension | B18 WAITR# |
| Expansion DMA | B19 DRQ3, B20 DACK3# |
| Interrupts | B7 NMI#, B10 INT3#, B12 INT4#, B26 INT5#, C30 INT8#, C22 INT10#, C21 INT14# |
| Interrupt acknowledge | B23 INTA# |
| Arbitration | C24 BSRQO#, C25 BSRQI#, C26 BSAKI#, C27 BSAKO# |
| Clocks | B25 CLK#, C29 LINECK, B27 RFADS# for refresh timing |
| System | B31 RST#, B32 MEMINH# |
| +5 V | A31, A32, C31, C32 |
| +12 V and −12 V | A1 and B1 positive, C1 negative |
| Returns | A10, A19, A28, B6, B15, B24, B30, C10, C19, C28 |
| Reserved or unassigned | A30, B2, B3, B8, B9, B11, B21, B22, B28, B29, C20, C23 |

IOS7# covers the `0E00h–0FFFh` group. Use individual address bits to distinguish registers inside a group. The upper limit of IOS6# is less certain. Do not rely on an assumed mirror to address an expansion device. For byte steering, clock rates and the pass-through links on a non-master card, see [Chapter 21](FM-Towns-Hardware-Guide-21).

---

[← One turn over the coast](FM-Towns-Hardware-Guide-23) · [Guide contents](FM-Towns-Hardware-Guide) · [Port and event index →](FM-Towns-Hardware-Guide-Appendix-B)
