# Silakka54 wireless – ZMK config

ZMK firmware config for my [Silakka54](https://github.com/Squalius-cephalus/silakka54) split keyboard: 54 keys, a Corne-style layout with a number row and 3 thumb keys per side. It runs on nice!nano v2 controllers with nice!view displays.

The keyboard is built as the `lily58` shield, so the keymap lives in [`config/lily58.keymap`](config/lily58.keymap).

## Keymap

![Keymap](keymap-drawer/lily58.svg)

This drawing is redrawn automatically by [keymap-drawer](https://github.com/caksoylar/keymap-drawer) every time the keymap changes. Keys with two legends are tap/hold: the big legend is the tap and the small one is the hold.

| Layer | How to get there |
| --- | --- |
| **Base** | Default. Home row mods on A S D F / J K L ; (GUI, Ctrl, Alt, Shift). |
| **HRM-off** | Press F + J together to toggle home row mods off and on, or hold Tab for HRM-off while held. |
| **Symbols** | Hold Esc or ' (quote). |
| **Numpad** | Hold G (right hand). |
| **Nav** | Hold H (left hand). |
| **Control** | Hold the Delete thumb key: Bluetooth, media, brightness, Caps Lock. See [Fixing Bluetooth connection problems](#fixing-bluetooth-connection-problems). |

## Printable cheatsheets

Print these at 100% (actual size). They're redrawn automatically whenever the keymap changes.

- [**Landscape (A4)**](cheatsheet/silakka54-cheatsheet.pdf): Symbols, Nav and Numpad
- [**Portrait (A4)**](cheatsheet/silakka54-cheatsheet-portrait.pdf): Base, Symbols, Nav and Numpad
- One image per layer: [Base](cheatsheet/layers/1-base.png) · [HRM off](cheatsheet/layers/2-hrm-off.png) · [Symbols](cheatsheet/layers/3-symbols.png) · [Numpad](cheatsheet/layers/4-numpad.png) · [Nav](cheatsheet/layers/5-nav.png) · [Control](cheatsheet/layers/6-control.png)

## Getting the firmware

Every push builds new firmware with GitHub Actions.

1. Open the **Actions** tab and select the latest **Build** run.
2. Download the `firmware` file at the bottom of the run summary and unzip it.
3. Flash each half: plug it in by USB, double-tap the reset button so it appears as a drive, then copy across that half's `.uf2` file (`lily58_left…` or `lily58_right…`).

## Fixing Bluetooth connection problems

### Reading the screen

The left half's nice!view shows the five Bluetooth profiles, numbered **1–5**.

| On screen | Meaning |
| --- | --- |
| Filled dot | The profile you're on |
| Solid circle | Saved pairing, connected |
| Dashed circle | Saved pairing, not connected |
| No circle | Empty profile, ready to pair |

The icon in the top-left corner is for the profile you're on: **Wi-Fi symbol** = connected, **✕** = has a saved pairing but isn't connected, **gear** = empty and ready to pair.

### Bluetooth keys

Hold the **Del** thumb key (Control layer), then press:

| Key | Action |
| --- | --- |
| **1** – **5** | Switch to that profile (same numbers as the screen) |
| **`** (top-left) | Clear the saved pairing on the profile you're on |
| **=** (top-right) | Clear **all** profiles. Every computer will need pairing again. Avoid unless everything is broken. |

### A computer won't connect, or keeps connecting and disconnecting

This usually means the keyboard and the computer disagree about their saved pairing: one side still has it and the other has lost or replaced it. Clear it on **both** sides, then pair fresh:

1. **On the computer:** remove or forget every "Lily58" entry in its Bluetooth settings.
2. **On the keyboard:** hold Del + the profile's number to select it, then hold Del + **`** to clear it. The circle disappears and the top-left icon becomes a gear.
3. If a failed attempt left a circle on another profile you don't use, select it and clear it the same way.
4. Select the profile you want to use for this computer again (hold Del + its number).
5. **On the computer:** turn Bluetooth off and on, then pair with "Lily58".

Other computers on other profiles aren't affected. Don't use Del + **=** for this.

### If that doesn't work

- **Windows:** restart, then try again. If the keyboard still won't pair, open Device Manager, choose *View → Show hidden devices*, delete any "Lily58" entries under *Bluetooth*, and pair again. Some work-managed Windows PCs only pair with passkey entry (`CONFIG_ZMK_BLE_PASSKEY_ENTRY=y` in `config/lily58.conf`).
- **macOS:** remove the keyboard in Bluetooth settings, clear the profile on the keyboard, then pair again.
- **Linux:** in a terminal, `bluetoothctl devices` lists the keyboard's address. Run `bluetoothctl remove <address>`, then pair again.
- **Intel or Realtek Bluetooth (common in laptops), or older Intel Macs:** ZMK suggests adding `CONFIG_BT_CTLR_PHY_2M=n` to `config/lily58.conf` if pairing or connections stay unreliable.

### Last resort: the halves won't talk to each other

If the two halves stop connecting to each other, both need their saved settings wiped with ZMK's `settings_reset` firmware. This erases **all** Bluetooth profiles, so every computer will need pairing again.

1. Add a reset build to `build.yaml` (it isn't built at the moment):
   ```yaml
     - board: nice_nano_v2
       shield: settings_reset
   ```
2. Flash `settings_reset` to **both** halves, then flash the normal left and right firmware again.
3. Remove "Lily58" from every computer and pair again.

More detail: [ZMK connection troubleshooting](https://zmk.dev/docs/troubleshooting/connection-issues).

## Changing the keymap

Edit [`config/lily58.keymap`](config/lily58.keymap), on GitHub with the pencil button or locally, and commit. Two workflows then run:

- **Build** ([`build.yml`](.github/workflows/build.yml)) makes the firmware.
- **Draw keymap and cheatsheets** ([`draw-keymaps.yml`](.github/workflows/draw-keymaps.yml)) redraws the picture above and the printable cheatsheets, and commits them.

Keymap reference: [ZMK docs](https://zmk.dev/docs).

### Using ZMK Studio

[ZMK Studio](https://zmk.dev/docs/features/studio) is **switched off** in this config, so it can't connect to the keyboard. To turn it back on:

1. In [`config/lily58.conf`](config/lily58.conf), uncomment `CONFIG_ZMK_STUDIO=y` and `CONFIG_ZMK_STUDIO_LOCKING=n`.
2. In [`build.yaml`](build.yaml), uncomment `snippet: studio-rpc-usb-uart` under the left half.
3. Flash the new firmware to the left half.

Changes saved in Studio are stored on the keyboard, not in this repo. While they're there, the keyboard ignores changes to `config/lily58.keymap` until you choose "Restore Stock Settings" in Studio.

ZMK is pinned to `v0.3` in [`config/west.yml`](config/west.yml), so upstream changes don't arrive until the version there is changed.

### Drawing setup

- [`keymap_drawer.config.yaml`](keymap_drawer.config.yaml): legends and styling for the drawing.
- [`keymap-drawer/silakka54_layout.json`](keymap-drawer/silakka54_layout.json): the silakka54's physical layout in the lily58 shield's key order. The lily58 has 4 key positions the silakka54 doesn't, and the config hides them. The cheatsheets use this file too.
- [`cheatsheet/render.py`](cheatsheet/render.py): draws the printable cheatsheets. Layer titles, the help text and which layers go on the one-page sheets are set at the top of the file. Which key you hold for each layer is read from the keymap.
