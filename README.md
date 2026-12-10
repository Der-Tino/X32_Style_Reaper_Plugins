# X32-style REAPER Plugins

JSFX plugins for REAPER modeled on the classic Behringer X32 / M32 effects. Made for practicing and mixing offline with the same controls you know from FOH.

| Plugin | X32 effect | What it does |
|---|---|---|
| **X32-style Combinator** | Combinator | 5-band multiband compressor (without SBC): global threshold, ratio, attack and release, per-band threshold/gain offsets, band lock and solo, mix |
| **X32-style Precision Limiter** | Precision Limiter | Limiter with 1.5 ms lookahead, squeeze and autogain. No threshold control, just like on the console: input gain drives into the ceiling, output gain sets the maximum level |
| **X32-style Tube Stage** | Tube Stage / Overdrive | Tube saturation with separate even and odd harmonics, 4x oversampling, lo/hi cut and bass/treble shelving |

The plugins follow the controls and parameter ranges of the X32 effects. They are **not clones of the original DSP** and not affiliated with Behringer or Music Tribe.

## Install

### Via ReaPack (recommended, updates automatically)

1. Install [ReaPack](https://reapack.com) if you don't have it yet.
2. In REAPER: *Extensions → ReaPack → Import repositories…* and paste:

   ```
   https://github.com/Der-Tino/X32_Style_Reaper_Plugins/raw/main/index.xml
   ```
3. *Extensions → ReaPack → Browse packages*, search **X32-style**, right-click → *Install*, then *Apply*.

### Manually

Download the `.jsfx` files from the [`FX`](FX) folder and copy them into REAPER's `Effects` folder
(*Options → Show REAPER resource path…* → `Effects`). On Windows that's usually `%APPDATA%\REAPER\Effects`.
Then rescan in the FX browser (F5) or restart REAPER.

## Usage

Add the plugin like any other FX and search for "X32-style". All controls are drawn as X32-style knobs and faders:

- **Drag** up/down to change a value
- **Shift** or **Ctrl** while dragging for fine adjustment
- **Double-click** to reset to default
- **Mouse wheel** for steps

All controls are regular JSFX sliders behind the scenes, so automation and presets work as usual.

## More tools

- [Der-Tino Reaper Scripts](https://github.com/Der-Tino/Reaper-Scripts) – Setlist Manager and MIDI Velocity Ramp
- [MIDI-ArtNet-Bridge](https://github.com/Der-Tino/MIDI-ArtNet-Bridge-Plugin) – control DMX lights from REAPER MIDI

## License

GPL-3.0-or-later. Free to use and modify; see [LICENSE](LICENSE).

## Support

[GitHub Sponsors](https://github.com/sponsors/Der-Tino) · [Ko-fi](https://ko-fi.com/dertino)
