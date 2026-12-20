Geartowns can load media and set up the machine from the command line. This is handy for shortcuts, frontends and scripts.

## Usage

```
geartowns [options] [media_file] [symbol_file]
```

- **`media_file`** can be an image, a playlist or a folder. Geartowns picks the drive as it does with drag and drop.
  - A [CD-ROM image](CD-ROM#image-formats): `.cue`, `.chd` or `.iso`, an `.m3u` playlist, or a `.zip` with a cue sheet.
  - A [folder](CD-ROM#folders) to insert as a read-only data CD.
  - A [floppy image](Floppy-Disks#image-formats): `.d77`, `.d88`, `.hdm`, `.xdf`, `.img`, `.mfm`, a raw `.bin`, or a `.zip` with floppy images.
  - A [hard disk image](Hard-Disks#image-formats): `.hdd`, `.h0` to `.h6`, a hard disk `.chd`, or an `.hdm` over 8 MB.
  - An [IC memory card image](IC-Memory-Card#card-images): `.icm`.
- **`symbol_file`** is an optional file of debug symbols, which names addresses in the debugger. See [Debugger](Debugger#debug-symbols).

On macOS, the executable is inside the app bundle, at `Geartowns.app/Contents/MacOS/geartowns`.

## Media

These options put media in a given drive:

| Option | Does |
|---|---|
| `--cd PATH` | Inserts a CD-ROM image, a folder as a read-only data CD, or an `.m3u` playlist |
| `--fd1 FILE` | Inserts a floppy image in drive 1 |
| `--fd2 FILE` | Inserts a floppy image in drive 2 |
| `--hd0 FILE` to `--hd6 FILE` | Attaches a hard disk image at that [SCSI ID](Hard-Disks#scsi-and-disk-ids) |
| `--card FILE` | Inserts an IC memory card image |
| `--load-state SLOT` | Loads save state slot 1 to 5, or a state file given instead of the slot number, once the media is loaded |

Disks given with these options win over the disks kept with a game and over **Remember Drives**. See [Per-Game Settings](Per-Game-Settings).

## Machine

These options set the machine for this run only. They win over the saved and per-game settings, and they aren't saved. See [Machine Settings](Machine-Settings).

| Option | Values |
|---|---|
| `--model MODEL` | `auto`, `model1_2`, `1f_2f`, `10f_20f`, `cx`, `ux`, `ug`, `hg`, `hr`, `ur`, `me`, `ma`, `mx`, `mf_fresh`, `ea`, `fresh_e`, `hc`, `fresh_fs`, `marty` |
| `--cpu-mhz MHZ` | `auto`, `16`, `20`, `25`, `33`, `40`, `50`, `66`, `100` |
| `--ram MB` | `auto`, or one of these sizes in MB: `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `10`, `12`, `14`, `16`, `18`, `20`, `22`, `24`, `26`, `28`, `30`, `32`, `34`, `36`, `38`, `40`, `42`, `44`, `46`, `48`, `50`, `52`, `54`, `56`, `60`, `64`, `66`, `68`, `70`, `72`, `76`, `80`, `84`, `88`, `96`, `100`, `104`. If the model doesn't have that size, Geartowns uses its next larger size, or its largest |
| `--fpu FPU` | `auto`, `none`, `80387`. `80387` fits the optional FPU of the model, which is a 487SX on the 486 models |
| `--speed-mode MODE` | `auto`, `compatible`, `high` |
| `--midi-card CARD` | `auto`, `none`, `fitted` |
| `--boot-device DEVICE` | `auto`, `cdrom`, `floppy1`, `floppy2`, `hard_disk0` to `hard_disk4`, `memory_card`. The Model 1/2 and Marty ignore it. See [Boot Device](Machine-Settings#boot-device) |

## Other Options

The [MCP server](MCP-Server-and-Agent-Skills) lets AI agents drive and debug Geartowns. The `--mcp` options start it.

| Option | Does |
|---|---|
| `-f`, `--fullscreen` | Starts in fullscreen |
| `-w`, `--windowed` | Starts in a window with the menu visible |
| `--portable` | Stores the configuration and user data next to the application. See [Files and Folders](Files-and-Folders#portable-mode) |
| `--mcp-stdio` | Starts the MCP server, talking through standard input and output |
| `--mcp-http` | Starts the MCP server, talking over HTTP |
| `--mcp-router` | Groups the advanced MCP tools behind a few discovery tools |
| `--mcp-pretty` | Indents MCP results as readable JSON |
| `--mcp-http-address A` | The address the HTTP server listens on. The default is `127.0.0.1`. Other addresses need a token, see the [MCP readme](https://github.com/drhelius/Geartowns/blob/main/MCP_README.md) |
| `--mcp-http-port N` | The port of the HTTP server. The default is `7777` |
| `--headless` | Runs without a window. It needs `--mcp-stdio` or `--mcp-http` |
| `-v`, `--version` | Shows the version |
| `-h`, `--help` | Shows the help |

Use either `--mcp-stdio` or `--mcp-http`, not both. See [MCP Server and Agent Skills](MCP-Server-and-Agent-Skills).

## Examples

Boot a CD-ROM game:

```
geartowns "Game.cue"
```

To boot Towns OS from a hard disk with a folder in the CD-ROM drive, use

```
geartowns --hd0 "Towns OS.hdd" --cd "Transfer"
```

Insert a CD-ROM together with the floppy disk that came with it:

```
geartowns --cd "Game.cue" --fd1 "Game Boot Disk.d77"
```

Start Towns OS from a hard disk on an HR with 8 MB of RAM:

```
geartowns --hd0 "TownsOS.hdd" --model hr --ram 8 --boot-device hard_disk0
```

Start a game and load its save state in slot 2:

```
geartowns "Game.cue" --load-state 2
```
