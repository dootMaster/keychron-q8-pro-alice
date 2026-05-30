# Keychron Q8 Pro (Alice) — Documentation

Personal documentation, configuration, and keymaps for my **Keychron Q8 Pro** — the Alice-layout, fully wireless QMK/VIA board with a rotary knob.

## Board specs

| | |
|---|---|
| Model | Keychron Q8 Pro (ANSI, knob version) |
| Layout | Alice (split-spacebar, ergonomic angled rows) |
| Vendor / Product ID | `0x3434` / `0x0680` |
| Firmware | QMK |
| Configurator | VIA / Vial |
| Connectivity | Bluetooth 5.1 (3 devices) + 2.4GHz + USB-C wired |
| Lighting | South-facing RGB (QMK RGB Matrix) |
| Knob | Rotary encoder (default: volume / press to mute) |

## Repo layout

```
.
├── README.md
└── via/
    └── q8_pro_ansi_encoder.json   # VIA keyboard definition (load into VIA for the Q8 Pro ANSI Knob)
```

## The VIA file

`via/q8_pro_ansi_encoder.json` is the **VIA keyboard definition** for the Q8 Pro ANSI Knob (not a layer keymap — it describes the matrix, layout, and lighting menus so VIA can talk to the board).

To use it:

1. Open [usevia.app](https://usevia.app) in a Chromium-based browser (WebHID required).
2. If the board isn't auto-detected, go to **Settings → Show Design tab**, then under the **Design** tab load this JSON, or use **Authorize device** and select the Q8 Pro.
3. Once connected, edit layers/knob/lighting under the **Configure** tab.

> Note: Keychron's Q8 Pro is supported in VIA, but the bundled web app sometimes needs this definition loaded manually if firmware/VID-PID isn't recognized.

## Layers

_Document your layer setup here as you finalize it._

- **Layer 0 (base):** Mac/Win base Alice layout
- **Layer 1:** _TODO_
- **Layer 2:** _TODO_
- **Layer 3:** _TODO_

## Knob behavior

- **Default:** rotate = volume up/down, press = mute
- _Document any per-layer knob overrides here._

## Notes

- Mac/Win toggle switch lives on the back; affects base layer mapping.
- Wireless pairing: `Fn` + `1/2/3` (hold ~3s) to pair Bluetooth slots; toggle on the side switch.
