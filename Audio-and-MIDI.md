The FM Towns has several sound sources, and Geartowns lets you set the volume of each one. It also emulates the FMT-402 MIDI card, and has built-in MT-32 and General MIDI synths to play its music.

## Sound Sources

The **Audio** menu has a volume item for each sound source of the FM Towns:

- **FM Volume**: the YM3438 FM synthesis chip, used for most game music.
- **PCM Volume**: the RF5C68 chip, which plays sampled sounds.
- **CD-DA Volume**: the audio tracks of the CD.
- **Buzzer Volume**: a simple beeper, driven by a timer.
- **16-bit PCM Volume**: the 16-bit sample playback of the ME and every later model.

It also has **Built-in MT-32 Volume** and **Built-in General MIDI Volume**, for the synths of Geartowns that play MIDI music. See [MIDI Music](#midi-music).

## Volume

- **Mute All Audio** silences everything. The hotkey is `Ctrl+Shift+U`.
- **Master Volume** sets the overall volume, from 0% to 200%. Above 100%, loud passages may sound distorted.
- Each sound source has its own submenu, with a **Mute** checkbox and a volume from 0% to 200%. All start at 100%.

These volumes don't reach an external MIDI synth. Set its volume on the synth itself.

## Buffer Size

Geartowns keeps a few buffers of sound ready for your sound card. **Buffer Size** sets how many, from 2 to 5. The default is 3.

Fewer buffers reduce the audio latency, the delay between the game and what you hear. More buffers prevent crackles when your computer is busy. The tooltip shows the latency in milliseconds. Vertical sync may need more buffers.

## MIDI Music

MIDI is a standard way to send music as notes instead of sound. A synth turns the notes into sound. A few FM Towns games and music programs play their music through a MIDI card, on a Roland MT-32 or on a General MIDI module, such as a Roland GS module.

### The MIDI Card

**Emulator → Machine → MIDI Card** fits the FMT-402 MIDI card, and a reset applies it. On **Auto**, the card is fitted only for the software that needs it.

Other games with MIDI music offer it in their own options once a card is fitted. With a card fitted, many games also take their music tempo from it, even without MIDI music. The Marty has no slot for the card.

### The MT-32 Synth

The Roland MT-32 was a popular MIDI synth with its own sounds. Geartowns has a built-in MT-32, but it needs two ROMs of a real one, copied from your own MT-32 or CM-32L: the control ROM, which holds its program, and the PCM ROM, which holds its sound samples.

Put them in the `mt32` folder next to `config.ini`. See [Files and Folders](Files-and-Folders). You can also choose another folder in **Audio → Built-in Synths → MT-32 → ROMs**, with **Custom Location**.

Geartowns recognizes the ROMs by their contents, so their file names don't matter. The menu shows which ones it found.

**Audio → Built-in Synths → MT-32 → Model** chooses which unit to emulate:

- **Auto**, the default: the CM-32L if its ROMs are found, otherwise the MT-32.
- **MT-32 (old)**: an MT-32 with the 1.0x ROMs.
- **MT-32 (new)**: an MT-32 with the 2.0x ROMs.
- **CM-32L**.

A model without its ROMs plays as Auto.

### The General MIDI Synth

General MIDI is a standard set of instruments, which any General MIDI module can play. Geartowns has a built-in General MIDI synth, and it needs a **sound bank**, a file with the sounds of the instruments. Sound banks are SoundFont files, with the `.sf2` or `.sf3` extension.

Put one in the `soundfonts` folder next to `config.ini`. Geartowns also looks in the usual places of your system:

- **macOS**: `~/Library/Audio/Sounds/Banks`.
- **Windows**: the `soundfonts` folder next to the app.
- **Linux**: `/usr/share/soundfonts`, `/usr/share/sounds/sf2` and `/usr/local/share/soundfonts`.

When a folder has several sound banks, the first one by name is used. You can also choose a file in **Audio → Built-in Synths → General MIDI → Sound Bank**, with **Custom Location**.

### MIDI Out

**Audio → MIDI Out** has a submenu for each kind of MIDI music, **General MIDI** and **MT-32**. Each one chooses where that music plays:

- **Built-in General MIDI** or **Built-in MT-32**, the default: the synth inside Geartowns. When its sound bank or ROMs are missing, the menu says so.
- **External Port**: a synth outside Geartowns. It can be a software synth on your computer or a real module connected to it. Choose the port in the **Port** submenu, and start the synth before you open that menu.
- **None**: this kind of music has no output of its own.

When one kind of music has no output, for example because its ROMs are missing or it is set to **None**, it plays on the output of the other kind. On Windows, when neither has one, General MIDI music can play on the Microsoft GS Wavetable Synth of the system. If you chose an external port, make sure it is available.

The bottom of the **MIDI Out** menu shows where the music is playing, or why it isn't. For example, it tells you when no MIDI card is fitted.

MIDI music is silent while fast forwarding and rewinding. Loading a state sends the instruments again, and the music goes on from the next note.

### Game Music

**Audio → MIDI Out → Game Music** tells Geartowns which kind of MIDI music the game sends:

- **Auto**, the default: from the [Game Database](Game-Database#midi-music), or detected from what the game sends.
- **General MIDI**.
- **MT-32**.

Choose one by hand for a game that Auto gets wrong. This setting is saved for each game. See [Per-Game Settings](Per-Game-Settings).

## Recording Music

The VGM recorder saves the music of the FM and PCM chips to a file. See [Screenshots and Recording](Screenshots-and-Recording#vgm-recorder).

## RetroArch

In RetroArch, each source has a volume from 0 to 200 in steps of 10, with a default of 100. The [MIDI options](Libretro-Core#midi-settings) include **MIDI Out**, **MIDI Game Music** and **Built-in MT-32 Model**. After changing **MIDI Card (restart)**, close the content and load it again. **MIDI Out** chooses **Built-in Synth** or **External Port** for all MIDI music.

Put the MT-32 ROMs in `<system>/geartowns/mt32`, or directly in `<system>`, RetroArch's system directory. Put the sound banks in `<system>/geartowns/soundfonts`. **External Port** uses RetroArch's MIDI output, set in RetroArch's **Settings → Audio → MIDI**. See [Libretro Core](Libretro-Core#midi).
