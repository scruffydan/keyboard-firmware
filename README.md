# keyboard-firmware

Firmware keymaps for two Keychron keyboards and a Karabiner-Elements profile for macOS.

| Configuration | Files and setup |
| --- | --- |
| Keychron Q1 | [QMK keymap and build instructions](q1/README.md) |
| Keychron B1 Pro | [ZMK keymap generator, Launcher support, build and recovery instructions](b1-pro/README.md) |
| Karabiner-Elements | [macOS profile](karabiner/karabiner.json) and [installation instructions](#install-the-profile) |

## Firmware typing shortcuts

Both keyboards support these bindings in their Mac and Win layouts.

| Action | Q1 | B1 Pro |
| --- | --- | --- |
| Escape | Tap Caps Lock | Tap Caps Lock |
| Left Ctrl | Hold Caps Lock and press another key, or hold Caps Lock alone for 10 seconds | Hold Caps Lock and press another key, or hold Caps Lock alone for 10 seconds |
| Right Shift | Tap or hold Right Shift | Tap or hold Right Shift |
| Caps Lock | Double-tap Right Shift | Double-tap Right Shift |
| Home | Tap Home | Press Fn + Left |
| End | Double-tap Home | Hold Fn and double-tap Left, or press Fn + Right |

Double-taps use a 200 ms window.

## Keychron Q1

This keymap covers the Q1 v1 and v2 ANSI models with a knob. The physical
Mac/Win switch selects the layout. **Fn + Right Shift** switches layouts in
software until you move the switch or restart the keyboard.

### Function row

| Key | Mac | Win | Win + Fn |
| --- | --- | --- | --- |
| F1 / F2 | Display brightness down / up | F1 / F2 | Display brightness down / up |
| F3 / F4 | Mission Control / Launchpad | F3 / F4 | F3 / F4 |
| F5 / F6 | Keyboard backlight brightness down / up | F5 / F6 | Keyboard backlight brightness down / up |
| F7 / F8 / F9 | Previous track / Play or pause / Next track | F7 / F8 / F9 | Previous track / Play or pause / Next track |
| F10 / F11 / F12 | Mute / Volume down / Volume up | F10 / F11 / F12 | Mute / Volume down / Volume up |

In the Mac layout, hold Fn to send F1–F12. The bottom row before the arrow
keys reads **Ctrl, Option, Command, Space, Command, Fn, Option** in Mac
and **Ctrl, Win, Alt, Space, Alt, Fn, Ctrl** in Win.

### Knob and Fn controls

| Key | Action in both layouts |
| --- | --- |
| Turn knob | Adjust volume |
| Press knob | Mute or unmute audio |
| Fn + turn knob | Adjust keyboard backlight brightness |
| Fn + press knob or Fn + Tab | Toggle keyboard backlight |
| Fn + Q / A | Next / previous lighting effect |
| Fn + W / S | Increase / decrease backlight brightness |
| Fn + E / D | Increase / decrease backlight hue |
| Fn + R / F | Increase / decrease backlight saturation |
| Fn + T / G | Increase / decrease lighting effect speed |
| Fn + Caps Lock | Reset the lighting effect, color, and speed |
| Fn + N | Toggle N-key rollover |
| Fn + left Option (Mac) or left Win (Win) | Toggle the GUI key lock |

See the [Q1 firmware keymap](q1/keymap.c) for all four layers.

## Keychron B1 Pro

The B1 Pro generator applies the typing shortcuts above to the stock keymap
for the selected hardware revision. The physical Mac/Win switch selects the
layout, and the function row and wireless pairing shortcuts follow that
revision's stock keymap. See the [B1 Pro guide](b1-pro/README.md#identify-the-keyboard)
to match your keyboard's USB PID to its revision and layout.

- A single **Fn + Left** tap sends Home after 200 ms. If you release Fn and
  press Left again during that window, Left is sent before Home.
- For recovery, connect over USB, set the switches to **Cable** and **Win**,
  and hold **Fn + minus** for three seconds to enter the bootloader. This
  binding is built into the keymap for all six supported PIDs, and a Launcher
  keymap reset restores it. See [Install and recover](b1-pro/README.md#install-and-recover).

## Karabiner-Elements

| Key | Output |
| --- | --- |
| Caps Lock | Tap for Escape. Hold as a modifier for Left Ctrl. |
| Right Shift | Tap or hold for Right Shift. Double-tap within 200 ms for Caps Lock. |
| F3 | Mission Control |
| Ctrl + C / V / X | The optional Command-key mappings for copy, paste, and cut are disabled. |

The Caps Lock rule skips the Q1 v1 and v2 ANSI models with a knob (vendor ID
13364, product IDs 257 and 263) and all six
[supported B1 Pro models](b1-pro/README.md#identify-the-keyboard).
This lets double-tapping Right Shift in firmware send Caps Lock without
Karabiner turning it into Escape. The exclusions also apply to matching
keyboards running stock firmware. The Right Shift rule applies across devices.

### Install the profile

Installing the [macOS profile](karabiner/karabiner.json) replaces all active
Karabiner-Elements profiles on the Mac.

1. Back up your existing `~/.config/karabiner/karabiner.json` if present.
2. Copy `karabiner/karabiner.json` from this repository to that path.
