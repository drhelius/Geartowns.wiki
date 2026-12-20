The **Keyboard Mapper** changes which of your keys drive which FM Towns keys. Use it to fix a key that your keyboard can't type, or to move a game's controls to keys that suit you.

Before you read this page, it helps to know how keys normally reach the FM Towns. See [Keyboard](Keyboard).

## Opening the Mapper

Press `Ctrl+F1` (`Cmd+F1` on macOS), or use **Input → Keyboard → Keyboard Mapper...**. The machine must be on.

The FM Towns stops while the mapper is open, and the mapper shows the FM Towns keyboard on screen. To press a key while the game runs, use the [virtual keyboard](Keyboard#virtual-keyboard).

To go back to the game, press the same hotkey again or click **Close**.

## Binding Keys

In this page, a **host key** is a key of your own keyboard.

1. Click a Towns key on the screen keyboard. It stays selected.
2. Press and release the host key that should drive it, on its own.
3. Press more host keys if you want several of them to drive the same Towns key.
4. Click the Towns key again to deselect it.

Each Towns key lists the host keys that drive it, with the built-in ones first.

When the [layout](Keyboard#keyboard-layout) is **Host Layout**, the host keys that type a character are tagged *(layout)*. They also show the `Shift` or `AltGr` they need. For example, on a US keyboard, the Towns `2` key lists `2` and `Shift+'`.

## Removing Bindings

Click the **x** next to a host key to remove it from a Towns key.

- Removing the last binding you added to a host key gives that key back its usual job. That is its **All Games** binding, if it has one, or its default.
- Removing a built-in or layout binding leaves the host key with no job. A layout key then types nothing, with or without `Shift` and `AltGr`.

Right click a Towns key to remove all its bindings except the built-in ones.

## Checking a Key

With no Towns key selected, press any host key. The mapper shows what it types right now. Hold `Shift` or `AltGr` too to see what it types with them. Host keys are named after what they show on your keyboard.

Keys shown in red are Towns keys that no host key reaches, such as 実行, 取消 and the dictionary keys. Bind a host key to them to use them.

## This Game and All Games

Your changes can apply to one game or to all of them. **This Game** and **All Games**, at the bottom of the mapper, choose which set of changes you are editing.

- **This Game**: the changes apply only to the game you are running. The mapper opens on this side.
- **All Games**: the changes apply to every game. Use it to fix things about your own keyboard. When a game has its own change for the same key, the game's change wins.

When there is no game to save changes for, only **All Games** is available.

**Reset All**, clicked twice, drops every change on the side that is shown.

## Turning a Game's Changes Off

Press `Ctrl+F2` (`Cmd+F2` on macOS), or use **Input → Keyboard → Key Mapping**, to turn the current game's changes off and on. This is useful when you need to type a name in a game whose letter keys you moved.

The **All Games** changes stay on. Every game starts with its changes on.

Both hotkeys can be changed in **Emulator → Hotkeys**. The mapper can also have a gamepad shortcut. See [Controllers and Mouse](Controllers-and-Mouse#gamepad-shortcuts).

## Key Files

Geartowns writes your changes to small text files when the mapper closes:

- A game's changes go to a `.keys` file named after the game. The name comes from the image of the CD, floppy disk or hard disk the game started from. Changing discs from a playlist keeps the game's file. So does a disc inserted on its own while the game runs, unless it has settings of its own or the game database knows it.
- **All Games** changes go to `FM Towns.keys` in the desktop app and to `geartowns.keys` in RetroArch.

In the desktop app, both are in the `Save Files` folder. See [Files and Folders](Files-and-Folders#the-save-files-folder). In RetroArch, they are in the save directory.

You can edit a key file by hand. Each line binds one host key. Host keys without a line in a game's file use their **All Games** binding, or their usual job:

```ini
[keys]
up = kp_8
f13 = ctrl + pf1
grave = none
```

- The left side is a host key. The right side is one to four Towns keys joined with `+`, which are pressed in that order. `none` makes the host key do nothing.
- With Host Layout, a line for a letter, digit or symbol key replaces what that key types at every `Shift` and `AltGr` level.

These are the host key names. Names that start with `kp_` are keys of the numeric keypad, and `left_gui` and `right_gui` are the `Win`, `Super` or `Cmd` keys:

`a`-`z`, `0`-`9`, `f1`-`f24`, `return`, `escape`, `backspace`, `tab`, `space`, `minus`, `equals`, `left_bracket`, `right_bracket`, `backslash`, `non_us_hash`, `semicolon`, `apostrophe`, `grave`, `comma`, `period`, `slash`, `non_us_backslash`, `caps_lock`, `print_screen`, `scroll_lock`, `pause`, `insert`, `home`, `page_up`, `delete`, `end`, `page_down`, `up`, `down`, `left`, `right`, `num_lock`, `kp_0`-`kp_9`, `kp_00`, `kp_000`, `kp_divide`, `kp_multiply`, `kp_minus`, `kp_plus`, `kp_enter`, `kp_period`, `kp_equals`, `kp_comma`, `menu`, `help`, `sysreq`, `international1`-`international5`, `lang1`-`lang5`, `left_ctrl`, `left_shift`, `left_alt`, `left_gui`, `right_ctrl`, `right_shift`, `right_alt`, `right_gui`.

These are the FM Towns key names:

`a`-`z`, `0`-`9`, `pf1`-`pf20`, `escape`, `minus`, `caret`, `yen`, `backspace`, `tab`, `at`, `left_bracket`, `return`, `semicolon`, `colon`, `right_bracket`, `comma`, `period`, `slash`, `underscore`, `space`, `kp_0`-`kp_9`, `kp_000`, `kp_multiply`, `kp_divide`, `kp_plus`, `kp_minus`, `kp_equals`, `kp_enter`, `kp_period`, `insert`, `delete`, `home`, `up`, `down`, `left`, `right`, `ctrl`, `shift`, `caps`, `alt`, `hiragana`, `katakana`, `kana_kanji`, `convert`, `no_convert`, `half_full`, `kanji_dictionary`, `delete_word`, `add_word`, `previous`, `next`, `cancel`, `execute`, `break`, `copy`.

## RetroArch

The mapper hotkeys work in the RetroArch core too. RetroArch keeps `F1` and `F2` for itself, so turn on RetroArch's **Game Focus** first (`Scroll Lock` by default). Geartowns reminds you of this when a game loads.

Click the keys of the screen keyboard with the mouse or a touch screen. The `.keys` files go to the save directory.
