The FM Towns has its own keyboard, with a Japanese layout and several keys that a PC keyboard doesn't have. Geartowns sends the keys you press to this emulated keyboard while its window has the focus. While a menu or a dialog is open, it takes the keys instead.

This page explains how your keys reach the FM Towns, which keys Geartowns keeps for itself, and how to type the Towns keys your keyboard lacks. To change what a key does, see [Keyboard Mapper](Keyboard-Mapper).

## Hotkeys

A few key combinations control Geartowns itself instead of the FM Towns. These are the **hotkeys**. They use `Ctrl` together with `Shift` or with an F-key, so they rarely get in the way of a game.

On macOS, `Cmd` replaces `Ctrl` and `Option` replaces `Alt` in every hotkey. The one exception is Quit, which is `Cmd+Q` on macOS.

These are the defaults:

| Hotkey | Action |
|---|---|
| `Ctrl+F10` | Game Focus on and off |
| `Ctrl+F11` | Capture Mouse on and off |
| `Ctrl+F1` | Open and close the Keyboard Mapper |
| `Ctrl+F2` | Key Mapping off and on |
| `Ctrl+F4` | Show or hide the [virtual keyboard](#virtual-keyboard) |
| `Alt+Enter` | Fullscreen |
| `Ctrl+Shift+M` | Show or hide the menu bar in fullscreen |
| `Ctrl+Shift+O` | Insert a CD-ROM image |
| `Ctrl+F9` | Quit (`Cmd+Q` on macOS) |
| `Ctrl+Shift+N` | Power on |
| `Ctrl+Shift+K` | Power off |
| `Ctrl+Shift+R` | Reset |
| `Ctrl+Shift+P` | Pause |
| `Ctrl+Shift+F` | Fast forward |
| `Ctrl+Shift+B` | Rewind, while held |
| `Ctrl+Shift+S` | Save state |
| `Ctrl+Shift+L` | Load state |
| `Ctrl+1` to `Ctrl+5` | Select save state slot 1 to 5 |
| `Ctrl+Shift+X` | Screenshot |
| `Ctrl+Shift+V` | Paste as Keystrokes |
| `Ctrl+Shift+C` | Start and stop video recording |
| `Ctrl+Shift+U` | Mute all audio |

You can change every hotkey in **Emulator → Hotkeys**. Click the button next to an action and press the new combination. It must include `Ctrl`, `Alt` or the system key, which is `Cmd` on macOS and `Win` or `Super` on other systems. It can include `Shift` too. If another hotkey already uses that combination, the other one is cleared. Click the **X** next to an action to leave it without a hotkey. **Reset to Defaults** brings back the table above.

Many hotkeys can also be assigned to a gamepad button. See [Controllers and Mouse](Controllers-and-Mouse#gamepad-shortcuts).

The debugger has its own hotkeys, in **Emulator → Debug Hotkeys**. See [Debugger](Debugger#debug-hotkeys).

## Game Focus

Some programs use key combinations that are also Geartowns hotkeys, such as `Ctrl+Shift` with a letter. **Game Focus** lets those combinations reach the FM Towns.

Turn it on with `Ctrl+F10` or with **Input → Game Focus**, while the machine is on. While it is on:

- Every hotkey is off, except Game Focus (`Ctrl+F10`), Fullscreen (`Alt+Enter`), the Keyboard Mapper (`Ctrl+F1`), Key Mapping (`Ctrl+F2`) and the virtual keyboard (`Ctrl+F4`).
- If a mouse is plugged into a port, it is locked inside the window.
- Gamepad shortcuts keep working.
- The window title shows that Game Focus is on, and the hotkey that leaves it.

Press `Ctrl+F10` again to leave Game Focus. In fullscreen, if a port has a mouse, you go back to the captured mouse described in [Controllers and Mouse](Controllers-and-Mouse#capture-mouse).

Switching to another window, opening a menu or the Keyboard Mapper, and leaving fullscreen also turn Game Focus off.

### System Keyboard Shortcuts

Your operating system can intercept a key combination before it reaches Geartowns, even with Game Focus on. For example, if you hold `Ctrl` to fire and press an arrow key to move, macOS may switch desktops instead.

On macOS, open **System Settings → Keyboard → Keyboard Shortcuts** and check these categories.

- **Keyboard** for `Ctrl+F1` and other function key shortcuts.
- **Mission Control** for `Ctrl` with the arrow keys.
- **Input Sources** for `Ctrl+Space`.

Disable or reassign any shortcut that conflicts with the game.

## Virtual Keyboard

Press `Ctrl+F4` (`Cmd+F4` on macOS) or choose **Input → Virtual Keyboard → Show Keyboard**. The game keeps running while you type. You can also open the keyboard with a [gamepad shortcut](Controllers-and-Mouse#gamepad-shortcuts) or in [RetroArch](Libretro-Core#virtual-keyboard).

Click or tap a key to send it directly to the FM Towns. For example, you can type `A` even if your physical A key controls the gamepad. The virtual keyboard uses the Towns layout, including `PF1` through `PF20`, `Execute` (実行) and `Can` (取消). `Brk` and `ESC` are separate keys.

### Pressing and Holding Keys

A key stays down for as long as you press it. This includes `CTRL` and `SHIFT`. Both Shift keys operate the same Towns key.

To keep a key down while you select another one, right-click it or choose **Hold** above the numeric keypad and then tap the key. It turns blue with a double border. Press it again to release it. For example, to send `Ctrl+C`, choose **Hold**, press `CTRL`, press `C`, then press `CTRL` again to release it.

The arrow above the numeric keypad moves the keyboard to the other edge of the picture. **Input → Virtual Keyboard → Position** offers **Bottom** (the default) and **Top**. Geartowns remembers your last choice.

**Input → Virtual Keyboard → Opacity** offers 50%, 65%, 85% (the default) and 100%. Lower values show more of the game through the keys. At 100% the keyboard is opaque.

Click **X** above the numeric keypad or press the hotkey again to close the keyboard. Closing it releases all virtual keys. Switching to another window releases the keys and leaves the keyboard open.

### Using a Gamepad

The gamepad that opened the keyboard controls it. If you opened it with the menu or hotkey, use gamepad 1. Your physical keyboard and a second gamepad can still control the game. If you share one gamepad between both ports, it stops driving both while it operates the keyboard.

| Control | Action |
|---|---|
| D-pad or left stick | Move the selection |
| Bottom face button | Press the selected key until you release the button |
| Left face button | Keep the selected key down or release it |
| Right face button | Close the keyboard |
| Top face button | Backspace |
| Left shoulder | Hold Shift |
| Right shoulder | Move the keyboard to the opposite edge |
| Start | Return |
| Back or Select | Space |

These controls take priority while the keyboard is open. If the bottom face button opens the keyboard, pressing it again types the selected key. Use the right face button to close it.

## Keys Used by the Gamepads

Geartowns lets you play with the keyboard as if it were a gamepad. By default, some keys drive the gamepad in port 1 instead of typing. These are the arrow keys, `A`, `S`, `Z` and `X`.

These keys still type while you hold `Ctrl`, `Shift`, `Alt` or `Cmd`. To type with them normally, for example in MS-DOS, set **Input → FM Towns Ports → Port 1 → Keyboard Mode** to **FM Towns Keyboard**. See [Controllers and Mouse](Controllers-and-Mouse#playing-with-the-keyboard).

## Keyboard Layout

Your keyboard and the FM Towns keyboard don't have the same characters on the same keys. **Input → Keyboard → Layout** chooses how Geartowns matches them. It has two modes.

### Host Layout

**Host Layout** is the default. Each key types the character it shows on your keyboard, as long as the FM Towns keyboard has that character.

Sometimes the FM Towns has the character with `SHIFT` where your keyboard has it without, or the other way around. Geartowns then presses or lifts the Towns `SHIFT` key for you. For example, on a US keyboard `Shift+2` types `@`, and `'` types `'`, even though the Towns keyboard has them in other places.

On Spanish, German, French and similar layouts, `AltGr` types what your layout has there, such as `@`, `#`, `[` and `]`. On macOS, `Option` does the same.

On those layouts, `AltGr` still reaches the Towns かな漢字 key. Tapping `AltGr` alone sends かな漢字. Holding it with a key that has no character in that position also sends かな漢字. On macOS, the left `Option` key sends the Towns `ALT` key in the same way.

When a character doesn't exist on the FM Towns, such as `ñ`, `ç` or `´`, the key types the Towns key in the same place.

By default, the `` ` `` key types the Towns `ESC` key. This means that `` ` `` and `~` can't be typed on a US keyboard, unless you change that key with the [Keyboard Mapper](Keyboard-Mapper).

On a Japanese keyboard, Host Layout works the same as Japanese Positions, except that its `]` key types `]`.

### Japanese Positions

With **Japanese Positions**, each key types the Towns key in the same place on a Japanese (JIS) keyboard. Use it to type kana by key position.

On other keyboards, some keys type a different character from the one printed on them:

| Your key | FM Towns key |
|---|---|
| `=` | `^` |
| `[` | `@` |
| `]` | `[` |
| `\` | `¥` |
| `'` | `:` |
| `\` (ISO), left of `Z` | `_` |

The Towns `]` key is on the extra key next to `Enter` of ISO keyboards. Keyboards without it, such as US keyboards, can't type it in this mode, unless you bind a key with the [Keyboard Mapper](Keyboard-Mapper).

## FM Towns Keys a PC Keyboard Lacks

The FM Towns has keys that a PC keyboard doesn't. By default, Geartowns places them on these keys, both in the desktop app and in RetroArch:

| Your key | FM Towns key |
|---|---|
| `F1` to `F12`, `F13` to `F20` | `PF1` to `PF12`, `PF13` to `PF20`. RetroArch passes only up to `F15` |
| `Escape`, `Pause` | `BREAK` |
| `` ` `` | `ESC` |
| `Print Screen` | `COPY` |
| `Page Up`, `Page Down` | 前行, 次行 |
| `Menu` | ひらがな |
| Left `Win`, right `Win` (`Super` on Linux, `Cmd` on macOS) | 無変換, 変換 |
| Right `Alt` (`Option` on macOS) | かな漢字 |

On a Japanese keyboard, its own カタカナ/ひらがな, 変換, 無変換, `¥` and `_` keys drive the Towns keys of the same name.

A few Towns keys have no default host key at all, such as 実行, 取消 and the dictionary keys. Press them on the [virtual keyboard](#virtual-keyboard) or bind them with the [Keyboard Mapper](Keyboard-Mapper).

## Paste as Keystrokes

**Input → Keyboard → Paste as Keystrokes** (`Ctrl+Shift+V`, or `Cmd+Shift+V` on macOS) types the text in your clipboard on the FM Towns keyboard, one key at a time. It is handy for long commands or file names.

- It types letters, digits, spaces, tabs, line breaks and the symbols on the Towns keyboard.
- Kana, kanji and other characters the keyboard can't type are skipped, and a notification tells you how many.
- It pastes up to 4096 characters. Longer text isn't pasted.
- Each key is held for a few frames, so the speed follows the emulation speed.

While it types, the menu item becomes **Stop Pasting**.

## RetroArch

The **Keyboard Layout** core option has two modes, **Host (US)** and **Japanese positions**. RetroArch reports keys by their place on the keyboard, not by what they show. Because of this, its host layout types what a US keyboard shows, without `AltGr`.

RetroArch uses many keys as its own hotkeys. Turn on RetroArch's **Game Focus** (`Scroll Lock` by default) so those keys reach the FM Towns. See [Libretro Core](Libretro-Core#keyboard).
