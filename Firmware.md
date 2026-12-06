Geartowns needs the firmware of the FM Towns it emulates. The firmware is the software stored in the ROM chips of the real machine. It is not included with Geartowns. Dump it from your own machine.

This page explains which files each model needs, where to put them and how Geartowns recognizes them.

## What the Firmware Is

Geartowns needs four ROMs from the machine:

- **System ROM**: the boot code and the BIOS.
- **OS ROM**: a version of DOS that the machine runs from ROM.
- **Font ROM**: the 16-dot kanji font.
- **Dictionary ROM**: the dictionary used to convert kana to kanji.

Some machines have a few more, such as a 20-dot font or a small serial ROM with the machine's ID. These are optional in Geartowns. The FM Towns Marty also has an extension ROM, which it needs to boot.

The ROMs of one machine form a **set**. Some models have a set of their own. Others run on the set of a close sibling, because no dump of their own exists or because they shipped with the same firmware.

You copy the ROMs from your machine into files, a process called **dumping**. Keep each complete set in its own folder or zip file.

## Quick Start

1. Put each set in its own subfolder or MAME zip, all inside one folder. For example, a folder holding `fmtowns/`, `fmtownsux.zip`, `fmtownshr/` and `fmtmarty.zip`.
2. Open **Emulator → Firmware...**, click **Browse...** next to **Default Folder**, and choose that folder.

If you only have the Model 1/2 firmware, the four files `FMT_SYS.ROM`, `FMT_DOS.ROM`, `FMT_FNT.ROM` and `FMT_DIC.ROM` placed directly in the folder are enough.

In RetroArch, put the same subfolders or zips in a `geartowns` folder inside the frontend's system directory. See [Libretro Core](Libretro-Core) and the [libretro documentation](https://docs.libretro.com/library/geartowns/).

## Models and Sets

| Model | Runs on | Notes |
|---|---|---|
| FM Towns (Model 1/2) | Model 1/2 set | Or the Free FM Towns Project ROMs |
| FM Towns 1F/2F | UX set | No dump of its own |
| FM Towns 10F/20F | UX set | No dump of its own |
| FM Towns II CX | UX set | No dump of its own |
| FM Towns II UX | UX set | |
| FM Towns II UG | UX set | No dump of its own |
| FM Towns II HG | HR set, or else the V10 set | No dump of its own |
| FM Towns II HR | HR set | |
| FM Towns II UR | HR set, or else the V10 set | No dump of its own |
| FM Towns II ME | V10 set | No dump of its own |
| FM Towns II MA | V10 set | No dump of its own |
| FM Towns II MX | V10 set | |
| FM Towns II MF / Fresh | V10 set | |
| FM Towns II EA / Fresh T | V10 set | No dump of its own |
| FM Towns II Fresh E / ES / ET | V10 set | No dump of its own |
| FM Towns II HC | V10 set | No dump of its own |
| FM Towns II Fresh FS / FT | V10 set | No dump of its own |
| FM Towns Marty | Marty set or Marty 2 set | |

The **V10 set** is the firmware of the last generation of machines. Two MAME sets hold it: the FM Towns II FreshTV set (`fmtownsftv`) and the MX set (`fmtownsmx`). They have the same ROMs, except for the serial ROM, so either one works as the V10 set.

## How a Set Is Chosen

Geartowns recognizes a set by the contents of its system ROM. The name of the folder or zip doesn't matter. The files inside must use the names listed in [Files](#files), directly in the folder or at the root of the zip.

A folder or zip is skipped when one of its required ROMs is missing or has the wrong size.

For each model, Geartowns looks for firmware in this order:

1. The set made for that model.
2. A set the model runs on, as listed in the table above.
3. ROMs that Geartowns doesn't recognize.
4. A set made for another model.

The last two load with a warning, because the machine may not behave as it should.

When **Emulator → Machine → Model** is on **Auto**, Geartowns doesn't pick a model whose only firmware is a set made for another model. If a game in the [Game Database](Game-Database) needs a model that has no firmware, Auto picks another model and warns that the game needs that model.

A model can also have a folder of its own, set with **Own Folder** in the Firmware window. That folder is used as it is, even with ROMs Geartowns doesn't recognize.

## The Firmware Window

Open **Emulator → Firmware...** in the desktop app. It has these controls:

- **Model**: the model whose firmware the window shows. The list shows the status of every model.
- **Default Folder**: the folder searched for every model. Geartowns also searches the subfolders and the MAME zips directly inside it. Click **Browse...** to choose it.
- **Own Folder**: a folder for the selected model only. It is used instead of the default folder. **Use Default** goes back to the default folder.
- **Refresh**: searches the folders again, after you add or remove files.

Below these, the window shows where the firmware of the model comes from, and lists its ROMs in **Components**. A red message there tells you when required ROMs are missing or have the wrong size.

The status of each model reads *Ready* with the set in use, or *Own folder*. Its color tells you how good the match is:

- **Green**: the model's own set or its own folder.
- **Amber**: a sibling's set (*compatible*), unrecognized ROMs (*unknown ROMs*) or a set made for another model (*for another model*).
- **Red**: there is no firmware for the model (*Not found*).

Content doesn't start until the model has all its required ROMs. An own folder shows *Own folder* even when ROMs are missing, so check **Components** after you choose one.

## RetroArch

Place the files in a `geartowns` folder inside the frontend's system directory. They can be in a subfolder, such as `geartowns/fmtowns/`, or in a MAME zip, such as `geartowns/fmtowns.zip`.

The core looks for suitable firmware in the `geartowns` folder first, and then in the system directory itself, searched the same way. Suitable means a set the model can run on, as in the table above. When neither has one, it accepts any set it finds, in the same order.

The core picks one of these places when the content loads, before it knows the game. Keep all your sets together in the `geartowns` folder, so the model a game needs finds its firmware there.

Content doesn't load without firmware, and the message names the model.

## Files

| File | Contents | Size | Needed |
|---|---|---|---|
| `FMT_SYS.ROM` | System ROM: boot code and BIOS | 256 KB | Required |
| `FMT_DOS.ROM` | OS ROM: the DOS in ROM | 512 KB | Required |
| `FMT_FNT.ROM` | Font ROM: the 16-dot kanji font | 256 KB | Required |
| `FMT_DIC.ROM` | Dictionary ROM: the kana to kanji dictionary | 512 KB | Required |
| `FMT_F20.ROM` | 20-dot font ROM | 512 KB | Optional. A blank ROM is used without it |
| `MYTOWNS.ROM` | Serial ROM: the machine's ID and serial number | 32 bytes | Optional. One is generated without it |
| `MAR_EX0.ROM` to `MAR_EX3.ROM` | Marty extension ROM | 4 x 512 KB | Marty only. Needed to boot |

File names are accepted in any case.

MAME's file names are accepted too:

- `fmt_sys_a.rom` and `fmthr_sys.rom` for the system ROM.
- `fmt_dos_a.rom` for the OS ROM.
- `fmt_f20_a.rom` for the 20-dot font.
- `mytownsux.rom`, `mytownsm2.rom`, `mytownsftv.rom`, `mytownshr.rom` or `mytownsmx.rom` for the serial ROM.
- MAME's Marty `mrom.m36` and `mrom.m37`, which hold the whole Marty firmware in two files.
- MAME's MX `fmtownsiimxbios.m79`, which holds the whole V10 firmware in one file.

MAME zips need to be **non-merged** sets. In split sets, `fmtownshr.zip` and `fmtownsftv.zip` lack `fmt_dos.rom`, because they share it with the Model 1/2 set. Add it from `fmtowns`. A merged `fmtowns.zip` loads as the Model 1/2 set only.

The Marty firmware loads without its extension ROM, but the machine then stops at its logo.

## Checksums

These tables list the CRC32 and md5 of each file. Files with no md5 here are known only by their CRC32.

### Model 1/2 Set (MAME `fmtowns`)

| File | Description | Size | CRC32 | md5 |
|---|---|---|---|---|
| fmt_sys.rom | System ROM. Required | 256 KB | 53319E23 | feaf8c5675151e00cfe3ad27673bff29 |
| fmt_dos.rom | OS ROM. Required | 512 KB | 112872EE | 0585b19930d4a7f4c71bcc8a33746588 |
| fmt_fnt.rom | Font ROM. Required | 256 KB | 955C6B75 | eb44f2093f51eb7159f03e170b13af76 |
| fmt_dic.rom | Dictionary ROM. Required | 512 KB | B314C659 | 34847786d7de94b5d1133c956ab1d75d |

This set has no 20-dot font and no serial ROM. Geartowns uses a blank font and a generated serial ROM.

The replacement ROMs of the Free FM Towns Project are recognized too, and they run the Model 1/2.

### UX Set (MAME `fmtownsux`)

The 1F/2F, 10F/20F, CX and UG run on this set too.

| File | Description | Size | CRC32 | md5 |
|---|---|---|---|---|
| fmt_sys_a.rom | System ROM. Required | 256 KB | 92F3FA67 | 90b5e01d42aaa93e8f4503a5e94e120b |
| fmt_dos_a.rom | OS ROM. Required | 512 KB | 22270E9F | 03c8fac9a5f5f5f35fb5de5a5d0d018f |
| fmt_fnt.rom | Font ROM. Required | 256 KB | DD6FD544 | b91300e55b70227ce98b59c5f02fa8dd |
| fmt_dic.rom | Dictionary ROM. Required | 512 KB | 82D1DAA2 | 8fa4e553f28cfc0c30a0a1e589799942 |
| mytownsux.rom | Serial ROM. Optional | 32 bytes | 5CC7E6BC | 1a15f6c1b58ec7e5f850118610a787a7 |

### HR Set (MAME `fmtownshr`)

The HG and UR run on this set too.

| File | Description | Size | CRC32 | md5 |
|---|---|---|---|---|
| fmthr_sys.rom | System ROM. Required | 256 KB | 8AEFF982 | ecc8c37735e591a878d750d5976d7f52 |
| fmt_dos.rom | OS ROM. Required | 512 KB | 112872EE | 0585b19930d4a7f4c71bcc8a33746588 |
| fmt_fnt.rom | Font ROM. Required | 256 KB | DD6FD544 | b91300e55b70227ce98b59c5f02fa8dd |
| fmt_dic.rom | Dictionary ROM. Required | 512 KB | 82D1DAA2 | 8fa4e553f28cfc0c30a0a1e589799942 |
| mytownshr.rom | Serial ROM. Optional | 32 bytes | C52F0E89 | 72a96dabf0f9e5fe0bb47b08fa456815 |

### V10 Set (MAME `fmtownsftv`)

This is MAME's FM Towns II FreshTV set. The ME, MA, MX, MF / Fresh, EA, Fresh E, HC and Fresh FS run on it. The HG and UR run on it too when there is no HR set.

| File | Description | Size | CRC32 | md5 |
|---|---|---|---|---|
| fmt_sys.rom | System ROM. Required | 256 KB | AFE4EBCF | 86fb6f7280689259f0ca839dd3dd6cde |
| fmt_dos.rom | OS ROM. Required | 512 KB | 112872EE | 0585b19930d4a7f4c71bcc8a33746588 |
| fmt_fnt.rom | Font ROM. Required | 256 KB | DD6FD544 | b91300e55b70227ce98b59c5f02fa8dd |
| fmt_dic.rom | Dictionary ROM. Required | 512 KB | 82D1DAA2 | 8fa4e553f28cfc0c30a0a1e589799942 |
| fmt_f20.rom | 20-dot Font ROM. Optional | 512 KB | 9F55A20C | ac0c7021e9bf48ca84b51ab651169a88 |
| mytownsftv.rom | Serial ROM. Optional | 32 bytes | A961AAE7 | 8a1fcc2c90b207d194a0f02b3093722e |

### V10 Set (MAME `fmtownsmx`)

This is MAME's FM Towns II MX set. It holds the same ROMs in one file, with the MX's serial ROM.

| File | Description | Size | CRC32 | md5 |
|---|---|---|---|---|
| fmtownsiimxbios.m79 | OS, font, system, 20-dot font and dictionary ROMs. Required | 2 MB | F3FC636E | 2f7d2e474054889bd1e7524f06dd0467 |
| mytownsmx.rom | Serial ROM. Optional | 32 bytes | 16E78766 | b49dbab8ab2bfa387bf81ad519ea0cdf |

### Marty Set (MAME `fmtmarty`)

| File | Description | Size | CRC32 | md5 |
|---|---|---|---|---|
| mrom.m36 | OS ROM and extension ROMs 0 to 2. Required | 2 MB | 9C0C060C | 6618519b2c104cf9b7e71a48381b44a9 |
| mrom.m37 | Extension ROM 3, fonts, dictionary and system ROM. Required | 2 MB | FB66BB56 | 75a5c7afb4bc8221bab8cf24db417950 |

### Marty 2 Set (MAME `fmtmarty2`)

This set holds the same ROMs as the Marty set, as separate files.

| File | Description | Size | CRC32 | md5 |
|---|---|---|---|---|
| fmt_sys.rom | System ROM. Required | 256 KB | 937311F6 | 8053958d759487f7765d740ef3fd529f |
| fmt_dos.rom | OS ROM. Required | 512 KB | 2BC2AF96 | 3f3dde5dd766b4921e5c7265df14f93d |
| fmt_fnt.rom | Font ROM. Required | 256 KB | DD6FD544 | b91300e55b70227ce98b59c5f02fa8dd |
| fmt_dic.rom | Dictionary ROM. Required | 512 KB | 82D1DAA2 | 8fa4e553f28cfc0c30a0a1e589799942 |
| mar_ex0.rom | Extension ROM 0. Required | 512 KB | F67540F6 | 4f43e0a04fa5eb609ad93d6498fc3ee1 |
| mar_ex1.rom | Extension ROM 1. Required | 512 KB | 99938A4B | 62c7f3fe1827af995d0c82c664611954 |
| mar_ex2.rom | Extension ROM 2. Required | 512 KB | C6783422 | a260bc140b96ee43445ca026d0cb452b |
| mar_ex3.rom | Extension ROM 3. Required | 512 KB | 4AA43E16 | 655fc5f6f661c6b28c8b877dd2e26ad1 |
| mytownsm2.rom | Serial ROM. Optional | 32 bytes | 44F2F076 | |

Unlike the Marty set, this set has no 20-dot font. Geartowns uses a blank one.
