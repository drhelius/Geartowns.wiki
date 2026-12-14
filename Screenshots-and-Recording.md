Geartowns can save screenshots, record video with sound, and record the music of the FM and PCM chips. These features are in the **Geartowns** and **Audio** menus.

## Screenshots

**Geartowns → Screenshots** has two items:

- **Save** saves a screenshot with an automatic name. The hotkey is `Ctrl+Shift+X`.
- **Save As...** asks for a file name first.

Screenshots are PNG files of the emulated picture, before the window scaling and the shaders. Their size follows the video mode, and the **Native Resolution** setting. The automatic name is the name of the CD-ROM image, or `Geartowns` without one, followed by the date and time.

**Emulator → Directories → Screenshots** chooses where they go: the Geartowns folder, next to the CD-ROM image, or a folder you choose. See [Files and Folders](Files-and-Folders).

## Video Recording

Geartowns records the game's picture and its sound mix to an AVI file. MIDI music sent to an external synth isn't in the recording.

**Geartowns → Video Recording** has these items:

- **Start Recording** starts a recording with an automatic name. The hotkey is `Ctrl+Shift+C` (`Cmd+Shift+C` on macOS), and pressing it again stops the recording.
- **Start Recording As...** asks for a file name first.
- **Stop Recording** ends the recording.

While a recording runs, the menu bar shows *REC VIDEO*.

These settings apply to the next recording, when no shader preset is active. With a shader preset active, the recording keeps the shader effect, at the size of the picture in the window.

- **Scale**: the size of the video, from 1x to 20x the FM Towns picture. The default is 2x.
- **Aspect Ratio**: **Follow Screen**, the default, uses the aspect ratio of the **Video** menu. The other choices are **Square Pixels (1:1 PAR)**, **Standard (4:3 DAR)**, **Wide (16:9 DAR)** and **Wide (16:10 DAR)**.
- **Quality**:
  - **Low** and **Medium** halve the color resolution. They work best at 2x or higher.
  - **High**, the default.
  - **Lossless (Uncompressed)** keeps every pixel, and makes very large files.
  - **Lossless (Compressed)** keeps every pixel in PNG frames. It needs a player that reads them, such as VLC or mpv.

While a recording runs, these settings are locked, and so is the size of the window. A recording stops on its own when the file reaches its size limit, or when it can't be written. A notification tells you.

**Emulator → Directories → Video Recordings** chooses where recordings go.

## VGM Recorder

VGM is a file format for the sound of video game chips. A VGM file stores the commands the game sends to the chips, so a VGM player can reproduce the music and sound effects with the same sound.

**Audio → VGM Recorder → Start Recording...** asks for a file name and starts recording. **Stop Recording** ends it. While it records, the menu bar shows *REC VGM*.

The recording holds the [FM and PCM chips](Audio-and-MIDI#sound-sources), the YM3438 and the RF5C68. It doesn't hold CD audio, the buzzer, the 16-bit PCM or MIDI music.

Run-ahead is off while the VGM recorder runs. See [Save States, Rewind and Run-Ahead](Save-States-Rewind-and-Run-Ahead#run-ahead).

## RetroArch

In the RetroArch core, screenshots and video recording are RetroArch's own features. The VGM recorder is only in the desktop app.
