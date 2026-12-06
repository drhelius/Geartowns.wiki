The **Video** menu controls how the FM Towns picture is shown in the window: its size and shape, the sync with your monitor, the picture effects of the [shaders](#shaders) and the colors.

## Window and Fullscreen

- **Full Screen** switches to fullscreen. The hotkey is `Alt+Enter`.
- **Fullscreen Mode**, on Windows, Linux and BSD, chooses **Borderless**, the default, or **Exclusive**. Borderless covers the desktop without changing the display mode. Exclusive takes over the display.
- **Always Show Menu** keeps the menu bar visible in fullscreen. Without it, the menu bar hides in fullscreen. `Ctrl+Shift+M` turns it on and off. With the debugger enabled, the menu bar is always visible.
- **Resize Window to Content** sizes the window to fit the picture and the menu bar.

## Scale

**Scale** decides how the picture grows to fill the window:

- **Integer Scale (Auto)**, the default: the largest whole multiple of the picture, with its aspect ratio, that fits the window. Whole multiples keep the pixels sharp and even. The smallest is 1x, so a very small window crops the picture.
- **Integer Scale (Manual)**: a fixed multiple, from 1x to 20x, that you set with a slider.
- **Scale to Window Height**: fills the height of the window and keeps the shape of the picture.
- **Scale to Window Width & Height**: stretches the picture to fill the whole window, ignoring its shape.

## Aspect Ratio

FM Towns pixels aren't always square, so the picture needs a shape to look right. **Aspect Ratio** chooses it. In its choices, PAR, the pixel aspect ratio, is the shape of each pixel, and DAR, the display aspect ratio, is the shape of the whole picture:

- **Standard (4:3 DAR)**, the default: the shape of a 4:3 monitor, as on the real machine.
- **Square Pixels (1:1 PAR)**: every FM Towns pixel is square.
- **Wide (16:9 DAR)** and **Wide (16:10 DAR)**: stretched to a wide screen.

## Native Resolution

Many FM Towns video modes enlarge their pixels, drawing each one two or more times. **Native Resolution** decides how Geartowns outputs such a picture:

- **On**, the default: one output pixel for each game pixel, where the video mode allows it. This gives shaders the original grid of pixels, which is what they expect.
- **Off**: the picture keeps the enlarged pixels that the emulated video hardware draws.

## Vertical Sync

Vertical sync times each frame to your monitor's refresh, which avoids tearing.

On Windows, **Vertical Sync** has three choices:

- **Disabled**.
- **Fixed Vertical Sync**, the default: frames follow the fixed refresh of your display.
- **Variable Refresh Rate (VRR)**: the display follows the frame rate of the emulator. It needs fullscreen, a VRR display, and G-SYNC, FreeSync or Adaptive Sync turned on in the monitor and the graphics driver.

On macOS and Linux, the choices are **Disabled** and **Enabled**, which is the default.

## Show FPS

**Show FPS** draws the number of frames per second over the picture.

## Shaders

A **shader** is a small program that the graphics card runs on each frame. Geartowns uses shaders to imitate how the picture looked on a CRT or an LCD monitor, or to smooth it.

**Video → Shader** lists the shader presets:

- **Pixel Perfect**, the default, shows the picture with sharp pixels and no effect.
- **Bilinear**, **Sharp Bilinear** and **Sharp Bilinear 2x** smooth the picture. Sharp Bilinear keeps the pixels crisp while it scales.
- **Scanlines** draws the dark lines between the rows of a CRT. Some presets combine it with Bilinear or Sharp Bilinear.
- **Ghosting** imitates the trails of a slow monitor.
- **NTSC Composite** imitates a composite video signal.
- **MMPX** and **MMPX Enhanced** smooth the edges of pixel art.
- **CRT Consumer**, **CRT Lottes** and **Zfast CRT** imitate a CRT monitor. Each one has versions that add NTSC artifacts or ghosting.
- **CRT Guest Sonkun** imitates a CRT with several video signals: RGB, S-Video, Composite, Composite Rainbows and RF.

Some presets have **variants**, which appear as a submenu. The CRT Guest Sonkun presets, for example, offer slot mask, shadow mask and aperture grille masks for 1080p, 1440p and 4K screens.

When the active preset has settings, such as the strength of the scanlines, **Parameters...** opens a window with them. Ctrl+click a slider (Cmd+click on macOS) to type a value. **Restore Defaults** brings back the values of the preset, or of its variant. Your changes are saved for each preset.

Shaders aren't used while the [debugger](Debugger) is enabled.

### Adding Your Own Presets

Shader presets are `.gshader` files in the `shaders` folder that comes with Geartowns. On macOS, the folder is inside the app bundle, in `Contents/Resources/shaders`.

To add a preset, copy its `.gshader` file and the shader files it uses into that folder, then restart Geartowns. Up to 64 presets are listed.

The format of presets and shaders is documented in the [shaders readme](https://github.com/drhelius/Geartowns/blob/main/platforms/shared/desktop/shaders/README.md).

## Monitor Controls

**Video → Monitor Controls** adjusts the colors of the picture, like the controls of a monitor:

| Control | Range | Default |
|---|---|---|
| Brightness | -100 to 100 | 0 |
| Contrast | 50% to 200% | 100% |
| Saturation | 0% to 200% | 100% |
| Hue | -60 to 60 | 0 |
| Temperature | 4000 K to 12000 K | 6500 K |
| Gamma | 0.50 to 2.00 | 1.00 |

The adjustment runs before the shader preset. **Restore Defaults** sets every control back to its default. Monitor Controls aren't used while the debugger is enabled.

## Theme and Background

- **Theme** chooses the **Dark** or **Light** look of the menus and windows. Dark is the default.
- **Background Color** sets the color around the picture, and the background of the debugger, for each theme.

## While Recording

While a [video recording](Screenshots-and-Recording#video-recording) runs, Full Screen, Fullscreen Mode and Resize Window to Content are disabled, and the window can't be resized.

## RetroArch

In the RetroArch core, the core draws the FM Towns picture, and its options offer **Aspect Ratio** and **Native Resolution**. RetroArch handles the scaling, the shaders and the sync. See [Libretro Core](Libretro-Core#core-options).
