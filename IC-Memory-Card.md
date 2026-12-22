Every FM Towns model has a slot for an IC memory card. It is a card with battery-backed static RAM (SRAM), used to carry data between machines or to boot the computer. Towns OS uses the card as a disk drive.

## Card Images

An IC memory card image is a raw file with the `icm` extension. It holds the bytes of the card, and its size must be a whole number of KB, up to 64 MB.

Geartowns writes changes directly into that file. It writes them a few seconds after the machine stops writing, and when you eject or replace the card or quit. A read-only file is inserted write protected.

## Using a Card in the Desktop App

**Drives → IC Memory Card** has these items:

- **Insert...** opens a card image.
- **New Blank Card...** creates an empty card and inserts it. The sizes go from 64 KB to 64 MB, and the default is 1 MB. Format a new card in Towns OS before you use it as a drive.
- **Eject** removes the card.
- **Write Protected** protects the card from writes.
- **Keep with This Game** puts the card back each time the loaded game is opened. See [Per-Game Settings](Per-Game-Settings#keeping-disks-with-a-game).
- **Save Changes** writes the changes now.
- **Recent** lists the last 10 cards.

You can also drag and drop a card image on the window, or give it on the command line with `--card`.

Not every model can use a whole 64 MB card. The menu tells you how much of a card the running model can reach:

- Most models have a slot that follows the JEIDA 4 standard for memory cards, which reaches cards up to 64 MB.
- The Model 1/2, 1F/2F, 10F/20F and UR reach the first 16 MB of a card.
- The UG reaches the first 1 MB.

## Using a Card in Towns OS

Towns OS needs a driver to use the card. These steps give the card a drive letter and format it:

1. Add `DEVICE=\SYS\TICM.SYS /U0` to `CONFIG.SYS`.
2. Reset. At boot, the driver shows the card's drive letter, for example E:.
3. Format the card. For a 1 MB card at E:, run `TICMFMT E: /S1024`. Use the drive letter the driver shows, and the size of your card in KB. Formatting erases the card.

The `TICM.SYS` of Towns OS V2.1 has two limits:

- It uses at most 8 MB of a card.
- On the UX and the Marty, it misplaces transfers that cross from the second 1 MB of the card into the third. On those models, keep cards to 2 MB.

## Booting From a Card

A card can hold boot software, like a boot floppy. A card that starts with an `IPL4` boot sector boots before the CD, on every model. A new blank card has no boot software.

**Geartowns → Reset and Boot From → IC Memory Card** resets and holds the I, C and M keys. The UX and HR system ROMs read these keys and boot from the card before any device they remember. See [Machine Settings](Machine-Settings#boot-device).

## Save States

[Save states](Save-States-Rewind-and-Run-Ahead), rewind and run-ahead don't hold the card's data. Keep the same card inserted when you load a state, or the slot empty if it was empty when the state was saved. A state doesn't load with a card of another size.

When you load a state, Geartowns undoes the card writes made since then. If it can't, the state still loads, and Geartowns warns you that the card changed.

## RetroArch

The RetroArch core has an **IC Memory Card (restart)** core option:

- **Off**, the default: no card.
- **Per Game**: each game gets its own card, named after the content.
- **Shared**: one card, `geartowns.icm`, for all content.

The core keeps cards in the save directory. **IC Memory Card Size (restart)** sets the size of a new card. Existing cards keep their size. After changing either option, close the content and load it again. See [Libretro Core](Libretro-Core#boot-storage-and-performance).
