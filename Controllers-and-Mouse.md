The FM Towns has two game ports, where you plug gamepads or a mouse. Geartowns emulates the devices in these ports, and drives them with your gamepads, your keyboard and your mouse.

## FM Towns Devices

Geartowns emulates these devices:

- **Original Gamepad**: the FM Towns gamepad, with a direction pad, two buttons named A and B, and the RUN and SELECT buttons.
- **6 Button Gamepad**: a gamepad with six buttons, A, B, C, X, Y and Z, plus RUN and SELECT. Fighting games such as Super Street Fighter II use it.
- **Marty Gamepad**: the gamepad of the FM Towns Marty. It is the Original Gamepad with an extra **Zoom** button.
- **Mouse**: the FM Towns mouse, with two buttons.
- **None**: nothing plugged in.

## Choosing the Devices

**Input → FM Towns Ports → Port 1** and **Port 2** choose the device in each port. It is best to leave them on **Auto**.

On **Auto**, each port gets the device the [Game Database](Game-Database#controller-ports) names for the game. When the database names none for a port, port 1 gets an Original Gamepad, and port 2 gets a Mouse, unless port 1 already has one.

On a Marty, an Original Gamepad chosen by Auto becomes a Marty Gamepad.

Put the mouse in one port only. If both ports have a mouse, your mouse drives the first one.

This setting is saved for each game. See [Per-Game Settings](Per-Game-Settings).

### When a Game Doesn't Respond

Games read the ports expecting a certain device. If the wrong one is plugged in, the game may ignore your input, or menus may move the wrong way. If that happens, check **Input → FM Towns Ports**:

- Some games expect a gamepad in port 2 and don't work with the mouse that Auto puts there by default. Set port 2 to **Original Gamepad**.
- Some games expect a mouse only in port 2. Don't put the mouse in port 1.
- Some games ask which device you use in their own options. Super Street Fighter II, for example, gets a **6 Button Gamepad** in both ports on **Auto**. Its own configuration screen must also be set to a six-button pad for each player.

## Playing With a Gamepad

Two things work together here. **Input → FM Towns Ports** decides which device the game sees in each port. **Input → Host Gamepads** assigns your gamepads and chooses what each one controls.

Gamepads connected to your computer are assigned to the ports on their own, the first one to port 1 and the second to port 2. A notification tells you when a gamepad connects or disconnects.

**Input → Host Gamepads → Port 1** and **Port 2** set up each gamepad:

- **Device** chooses which of your gamepads to use.
- **Use As** starts on **Gamepad**, which controls the device in the matching FM Towns port. Choose [Keyboard and Mouse](#using-a-gamepad-as-a-keyboard-and-mouse) to send keystrokes and mouse input instead.
- **Directional Controls** chooses **D-pad**, **Left Analog Stick**, or **D-pad + Left Analog Stick**. The default is the D-pad.
- **Button Configuration** binds the FM Towns buttons to your gamepad's buttons. Click a button, then press the gamepad button you want. The analog triggers can be bound too.
- **Shortcut Configuration** binds Geartowns actions to gamepad buttons. See [Gamepad Shortcuts](#gamepad-shortcuts).

**Input → Allow Shared Gamepads** lets one gamepad drive both ports at the same time. Choose it in the **Device** menu of each port.

### Default Gamepad Buttons

The defaults below name the buttons by their position, with the Xbox label in parentheses:

| FM Towns button | Your gamepad |
|---|---|
| SELECT | Back |
| RUN | Start |
| A | Right face button (B) |
| B | Bottom face button (A) |
| A, on a 6 Button Gamepad | Left face button (X) |
| B, on a 6 Button Gamepad | Bottom face button (A) |
| C | Right face button (B) |
| X | Left shoulder |
| Y | Top face button (Y) |
| Z | Right shoulder |
| Zoom, on a Marty Gamepad | Right shoulder |

## Using a Gamepad as a Keyboard and Mouse

In the desktop app, open **Input → Host Gamepads → Port 1** or **Port 2** and set **Use As** to **Keyboard and Mouse**. Both gamepads can use this mode, each with its own bindings.

The left stick now moves the pointer, and the bottom and right face buttons click. The gamepad uses the first port set to **Mouse** in **Input → FM Towns Ports**. For example, the gamepad assigned to port 1 can move the mouse in port 2. If neither port has a mouse, the keyboard bindings still work.

### Default Bindings

| Gamepad control | FM Towns action |
|---|---|
| Left stick | Move the mouse |
| Bottom face button (A) | Left click |
| Right face button (B) | Right click |
| Left face button (X) | `Space` |
| Top face button (Y) | `Ctrl` |
| D-pad | Arrow keys |
| Left shoulder (L1) | `Alt` |
| Right shoulder (R1) | `Shift` |
| Back | `Esc` |
| Start | `Return` |

The triggers, stick buttons and right stick start unassigned.

### Changing the Bindings

Open **Key Mapping** in the same gamepad menu. Click the binding beside a button or direction, then press a key on your keyboard, choose an FM Towns key from the list, or select **Left Click** or **Right Click**. The list includes keys such as **Execute** that may be missing from your keyboard.

The [Keyboard Mapper](Keyboard-Mapper) applies to gamepad keys too. For example, if you remap the space bar to `Return`, the gamepad button assigned to `Space` also sends `Return`.

Click **X** beside a binding to clear it. **Reset to Defaults** restores the general bindings for this gamepad when a game is loaded. With nothing loaded, it restores the table above. It leaves the mouse settings alone.

### Moving the Pointer

In the gamepad's **Mouse** menu, **Move Mouse With** offers **Left Stick**, **Right Stick**, **D-Pad** and **Off**. The selected directions show **Mouse** in **Key Mapping**. Their bindings become available again when you switch to another control. **Off** leaves the click buttons working.

- **Speed** sets the maximum speed from 1 to 15. The default is 5. Move the stick a little for fine adjustments, or hold the D-pad to accelerate.
- **Dead Zone** sets how far the stick must move before the pointer starts moving. It ranges from 0% to 50% and defaults to 15%. Raise it if the pointer drifts.

### Sharing One Gamepad

To use one controller for both a Towns gamepad and a mouse, turn on **Input → Allow Shared Gamepads** and select the same **Device** for both ports. Leave port 1 on **Gamepad**. Set port 2 to **Keyboard and Mouse**, choose **Right Stick** for pointer movement and assign the triggers to the two clicks. Clear any key or click bindings that overlap with the gamepad controls you use in port 1.

Changes to **Use As**, **Key Mapping** and the gamepad's **Mouse** settings apply to the loaded game. With nothing loaded, they set the defaults for all games. See [Per-Game Settings](Per-Game-Settings).

## Controller Database

Geartowns recognizes most gamepads on its own. The `gamecontrollerdb.txt` file that comes with the app adds mappings for many more. It is a community database of gamepad mappings. If your gamepad isn't recognized, you can add its mapping to that file. On macOS, the file is inside the app bundle, in `Geartowns.app/Contents/Resources`.

## Playing With the Keyboard

The keyboard can drive the gamepads too. Each port has a **Keyboard Mode**, in **Input → FM Towns Ports → Port 1** and **Port 2**:

- **Gamepad**: the keys bound to that port drive its gamepad, and they don't type on the FM Towns keyboard.
- **FM Towns Keyboard**: the keys bound to that port type on the FM Towns keyboard as usual.

By default, port 1 is in **Gamepad** mode and port 2 is in **FM Towns Keyboard** mode. Keys that aren't bound to a port in Gamepad mode always type.

To type with the bound keys, for example in MS-DOS, set port 1 to **FM Towns Keyboard**. The bound keys also type while you hold `Ctrl`, `Shift`, `Alt` or `Cmd`.

**Input → Keyboard → Port 1 Mapping** and **Port 2 Mapping** change the keys. These are the defaults:

| FM Towns button | Port 1 | Port 2 |
|---|---|---|
| Directions | Arrow keys | `I` up, `J` left, `K` down, `L` right |
| SELECT | `A` | `G` |
| RUN | `S` | `H` |
| A | `X` | `Y` |
| B | `Z` | `T` |
| A, on a 6 Button Gamepad | `Z` | `T` |
| B, on a 6 Button Gamepad | `X` | `Y` |
| C | `C` | `U` |
| X | `V` | `6` |
| Y | `B` | `7` |
| Z | `N` | `8` |
| Zoom, on a Marty Gamepad | `M` | `9` |

Only the keys the device in the port uses are taken. With an Original Gamepad in port 1, these are the arrow keys, `A`, `S`, `X` and `Z`. With a mouse, only the keys of its two buttons are taken.

## Opposite Directions

A real direction pad can't press left and right at the same time. By default, Geartowns does the same: when both are pressed, the first one wins. If both arrive at the same moment, up or left wins.

**Input → Allow Up+Down / Left+Right** lets both directions through. Some games glitch with it.

## The Mouse

When a port has a mouse, moving your mouse over the game picture moves the FM Towns mouse. The game gets the movement, not the position, so its own pointer may not line up with yours. Capture the mouse to avoid this. The left button is the mouse's left button, and the right button is its right button.

**Input → Mouse → Sensitivity** sets how fast it moves. The range is 1 to 15, and the default is 5.

### Capture Mouse

**Capture Mouse** locks the pointer inside the window, so it can't leave the game. Turn it on with `Ctrl+F11` (`Cmd+F11` on macOS) or **Input → Capture Mouse**. It needs a mouse in one of the ports.

While the mouse is captured, every hotkey keeps working, so save states and rewind stay at hand. The window title shows the hotkey that releases it.

Going fullscreen with `Alt+Enter` while a game runs captures the mouse too.

These release the mouse:

- Pressing `Ctrl+F11` again.
- Switching to another window.
- Opening a menu or the Keyboard Mapper.
- Leaving fullscreen.

**Game Focus** also locks the mouse, and turns most hotkeys off as well. It is for software that uses the same key combinations as Geartowns. See [Keyboard](Keyboard#game-focus).

## Gamepad Shortcuts

Many Geartowns actions can be bound to a gamepad button, in **Input → Host Gamepads → Port 1** or **Port 2** → **Shortcut Configuration**. They have no button by default.

These actions can have a gamepad shortcut: Game Focus, Capture Mouse, Keyboard Mapper, Virtual Keyboard, Fullscreen, Show Main Menu, Power On, Power Off, Reset, Pause, Fast Forward, Rewind, Save State, Load State, Save State Slot 1 to 5, Screenshot, Video Recording and Mute All Audio.

Choose **Virtual Keyboard** to open the [on-screen keyboard](Keyboard#using-a-gamepad) with that gamepad. This works in both **Gamepad** and **Keyboard and Mouse** modes.

Gamepad shortcuts keep working while Game Focus is on.

## RetroArch

In the RetroArch core, choose the device of each port in **Quick Menu → Controls**. Port 1 starts with an **Original gamepad** and port 2 with a **Mouse**. The core doesn't pick the devices from the game database, so set them by hand. For a second player, choose a gamepad for port 2.

The mouse follows RetroArch's mouse. The core options also offer a mouse driven by an analog stick. See [Libretro Core](Libretro-Core#controllers).
