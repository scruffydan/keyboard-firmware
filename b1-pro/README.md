# Q1 key bindings on the Keychron B1 Pro

The B1 Pro uses the Q1's typing shortcuts on both the Mac and Win layouts.
Use the physical **Mac/Win** switch to select the layout and the connection
switch to select Cable, Bluetooth, or 2.4 GHz.

| Key | Output in both layouts |
| --- | --- |
| Caps Lock | Tap for Escape. Press another key while holding it for Left Ctrl, or hold it alone for 10 seconds. |
| Right Shift | Single tap or hold for Right Shift. Double-tap within 200 ms for Caps Lock. |
| Fn + Left | Single tap for Home. Double-tap within 200 ms for End. |

**Fn + Right** sends End. The keymap uses the function rows and wireless
pairing shortcuts for the selected B1 Pro revision.

Caps Lock gives Ctrl only once you press another key, so Ctrl + mouse click
does not work with it. Use Left Ctrl instead. After a single tap of
**Fn + Left**, Home is sent 200 ms later. If you release Fn and press Left
again before then, the keyboard sends Left first and then Home.

## Identify the keyboard

Connect the keyboard directly over USB in Cable mode. In
[Keychron Launcher](https://launcher.keychron.com/), open **Settings → Device
Info** and read the PID. Use the PID to select the shield, since multiple
hardware revisions share the B1 Pro name. Keychron's
[B Pro firmware guide](https://www.keychron.com/blogs/archived/how-to-use-the-launcher-web-app-or-manually-flash-firmware-for-your-b-pro-series-keyboard)
lists the stock firmware for each PID.

| USB PID | Layout | Shield |
| --- | --- | --- |
| `0x0711` | ANSI | `keychron_b1_us` |
| `0x0712` | ISO | `keychron_b1_uk` |
| `0x0713` | JIS | `keychron_b1_jis` |
| `0x071a` | ANSI | `keychron_b1_usn` |
| `0x071b` | ISO | `keychron_b1_ukn` |
| `0x071c` | JIS | `keychron_b1_jisn` |

The generator supports the six PIDs in this table. Keychron also lists
`0x0714` and `0x0716`, which have no matching target in the source used here.

## Build

Use Python 3, West, CMake, Ninja, and a toolchain compatible with Zephyr 3.2.
Zephyr SDK 0.15.2 works on Apple Silicon macOS. You can install West and the
Python dependencies in a virtual environment. For a fresh build, clone the
Keychron fork and apply its bundled 2.4 GHz patch as shown in
[Keychron's build instructions](https://github.com/Keychron/zmk/tree/c284513085c005edf5f9a52b28c8090cc6ed01d2#readme).

```sh
git clone --branch keychron_bpro https://github.com/Keychron/zmk.git keychron-zmk
cd keychron-zmk
git checkout --detach c284513085c005edf5f9a52b28c8090cc6ed01d2
west init -l app/
west update
git -C zephyr am "$PWD/0001-esb-nrf-fix.patch"
```

From the root of this repository, set `zmk` to the absolute path of your
Keychron checkout and apply the Launcher patch once. It assigns a stable
numeric code to each Q1 behavior so Launcher can save and restore it.

```sh
zmk=/absolute/path/to/keychron-zmk
git -C "$zmk" apply "$PWD/b1-pro/launcher-bindings.patch"
```

Set `pid` to the USB PID you read from the keyboard. The generator selects
the shield and produces its keymap. The build passes that exact file to West.
Run these commands together in the same shell.

```sh
pid=0x0711
config=$(mktemp -d)
keymap=$(python3 b1-pro/prepare-keymap.py --pid "$pid" --zmk "$zmk" --output "$config") &&
    (cd "$zmk" && west build -s app -d "$config/build" -b keychron -- \
        -DSHIELD="$(basename "$keymap" .keymap)" -DKEYMAP_FILE="$keymap" -DZMK_CONFIG="$config")
```

The build produces `$config/build/zephyr/zmk.uf2`.

## Install and recover

1. Save the stock UF2 for your PID and use **Keymap → Export** in Launcher to
   save your current layers. Export macros separately if you use them.
2. With USB connected and the switches set to **Cable** and **Win**, hold
   **Fn + minus** for three seconds to enter the bootloader. If the current
   keymap lacks this shortcut, use Launcher's bootloader command over USB.
3. Copy the matching UF2 to the `NRF52BOOT` volume. The volume ejects as the
   keyboard reboots. Use the matching stock UF2 in the same way for recovery.
   After restoring stock firmware, import the keymap backup for stock firmware.
   [Keychron's flashing guide](https://www.keychron.com/blogs/archived/how-to-use-the-launcher-web-app-or-manually-flash-firmware-for-your-b-pro-series-keyboard)
4. Reconnect in Launcher and export the active keymap. The keyboard can load
   saved layers from before the flash, even if you haven't imported anything.
   Check the seven positions below before relying on the recovery shortcut.

| Layer | Key | Export code | Launcher may show |
| --- | --- | --- | --- |
| Mac and Win | Caps Lock | `0x7E40` | `CUSTOM(64)` |
| Mac and Win | Right Shift | `0x7E41` | `CUSTOM(65)` |
| Mac Fn and Win Fn | Left | `0x7E42` | `CUSTOM(66)` |
| Win Fn | Minus | `0x7E03` | — |

If any codes are missing, choose how to restore them.

- **Keep personal remaps.** Edit a copy of the export that contains your remaps.
  Set the seven positions above and import the copy. A full import replaces
  all four layers. Keep the original backup for stock firmware.
- **Use the compiled defaults.** After backing up, reset the keymap in Launcher.
  This discards saved key assignments and restores the shortcuts, including
  **Fn + minus** on `0x0711` and `0x0712`, where Keychron's source leaves
  that position transparent.

Wait at least two seconds after the last change so the firmware can save it.
Then power-cycle the keyboard and check the codes again. Test the typing
shortcuts in both layouts.

## Verified hardware

On the ANSI `0x0711` model, all three shortcuts work over USB in both layouts
and over Bluetooth in the Mac layout. The four Launcher layers, including
the saved recovery shortcut, persist across a power cycle. Physical 2.4 GHz
operation and the other hardware revisions remain unverified.

## Test Launcher persistence

With Python packages `pyelftools` and `unicorn` installed, run the following
from the root of this repository. The test runs the built firmware’s Launcher
reset, save, and restore routines with emulated flash storage.

```sh
python3 b1-pro/tests/launcher-roundtrip.py "$config/build/zephyr/zmk.elf"
```
