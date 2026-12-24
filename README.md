# Link Sentinel _(elrs-link-sentinel)_

![Link Sentinel: EdgeTX Lua script that warns before the ExpressLRS link breaks down](docs/banner.png)

EdgeTX Lua script that warns you by voice before your ExpressLRS link breaks down.

[![License: GPL v2](https://img.shields.io/badge/License-GPL_v2-blue.svg)](LICENSE)
[![EdgeTX](https://img.shields.io/badge/EdgeTX-%E2%89%A5%202.11-brightgreen)](https://edgetx.org)
[![ExpressLRS](https://img.shields.io/badge/ExpressLRS-%E2%89%A5%204.0-orange)](https://www.expresslrs.org)
[![GitHub issues](https://img.shields.io/github/issues/Mariator-pro/elrs-link-sentinel)](../../issues)
[![GitHub last commit](https://img.shields.io/github/last-commit/Mariator-pro/elrs-link-sentinel)](../../commits/main)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20me%20a%20coffee-support-yellow?logo=buy-me-a-coffee&logoColor=white)](https://www.buymeacoffee.com/mariatorpro)

---

## 📚 Table of Contents

- [🎯 What it does](#-what-it-does)
- [📋 Compatibility](#-compatibility)
- [🧰 Requirements](#-requirements)
- [📥 Install](#-install)
- [✨ Usage](#-usage)
- [⚙️ Configuration](#️-configuration)
- [🛠️ Troubleshooting](#️-troubleshooting)
- [💾 Your data](#-your-data)
- [📖 More documentation](#-more-documentation)
- [💡 Credits](#-credits)
- [🤝 Contributing](#-contributing)
- [⚠️ Disclaimer](#️-disclaimer)
- [📄 License](#-license)

---

## 🎯 What it does

How far an ExpressLRS link reaches depends on the RF mode (packet rate): each one has its own sensitivity limit. Without watching the telemetry all the time, you usually notice a weak link only when it is too late. Link Sentinel compares the signal with the limit of the mode you fly and speaks up on its own, so you can keep your eyes on the model.

<p align="center">
  <img src="docs/img/widget-flight.png" width="340" alt="Flight page: 32 % RANGELIMIT, bar with status and warning mark, RF mode, signal, antenna, link quality, TX power and flight mode">
</p>

- **Link quality low:** the signal is close to the limit of the current RF mode. Time to turn back.
- **Link quality critical:** the signal is weak and packets are getting lost. Come back now.
- **Fits every mode by itself:** change the packet rate and the threshold follows, nothing to set.
- **Tells you when it cannot warn:** if a required sensor is missing, it plays its own tone instead of staying silent.
- **Optional announcements** when the link is up, lost in flight or back again.
- **Shows how much is left:** the widget turns the signal into one number, 100 % is the limit. With dynamic power it also shows what the TX module can still win back.

The widget switches pages on its own, no button needed:

<table>
  <tr>
    <td align="center"><img src="docs/img/widget-waiting.png" width="260" alt="Waiting page: no receiver connected"></td>
    <td align="center"><img src="docs/img/widget-preflight.png" width="260" alt="Preflight page: link quality, RF mode, signal of both antennas, TX power and LINK OK"></td>
    <td align="center"><img src="docs/img/widget-end.png" width="260" alt="Post-flight page: lowest link quality, highest RANGELIMIT, highest TX power and RF mode"></td>
  </tr>
  <tr>
    <td align="center"><b>Waiting</b><br>no receiver connected</td>
    <td align="center"><b>Preflight</b><br>is the link good to go?</td>
    <td align="center"><b>Post-flight</b><br>how close it got</td>
  </tr>
</table>

There are two variants with the same warnings. **Use exactly one of them:**

| | Function script | Widget |
|---|---|---|
| Voice warnings and vibration | ✅ | ✅ |
| Link display | ❌ | ✅ |
| Warns while another screen is showing | ✅ | ✅ |
| Radios | all EdgeTX radios | radios with a color display |
| Settings in Flight Bag | color display only | ✅ |

---

## 📋 Compatibility

| Component  | Minimum Version | Tested On | Test Hardware |
|------------|-----------------|-----------|---------------|
| EdgeTX     | v2.11           | v2.12.6   | Radiomaster TX15, Radiomaster TX16S MK3 |
| ExpressLRS | v4.0.0          | v4.1.0    | Radiomaster RP1 V2, RP3 V2, RP4TD |

> The warnings come from ExpressLRS alone and need nothing from the flight controller. Tested on real hardware with Betaflight; INAV and ArduPilot were only checked in the source code. The [compatibility page](docs/compatibility.md) lists what works and which settings they need.
>
> Do you fly one of them? A short report helps a lot, working or not: please [open an issue](../../issues).

---

## 🧰 Requirements

- A radio running **EdgeTX 2.11 or newer**, with a **color display** for the widget.
- A receiver running **ExpressLRS 4.0 or newer** with telemetry switched on.
- The telemetry sensors on the model: power it up, then run **Model Settings → Telemetry → Discover new** once.

| Sensor | Needed for |
|---|---|
| `1RSS`, `RQly`, `RFMD` | the warnings (**required**) |
| `2RSS` | the second antenna, if the receiver has one |
| `ANT`, `TPWR` | active antenna and TX power on the widget |
| `FM` | flight mode on the widget, and whether the model is armed. Comes from the flight controller. |

---

## 📥 Install

### 1. Copy the files to the SD card

Copy these folders 1:1 into the root of the SD card. It does no harm to have both variants on the card, you choose one in step 2.

```
SCRIPTS/
├── SNTNL/                  ← warning logic and Flight Bag settings
├── FUNCTIONS/
│   └── sntnl.lua           ← function script
├── FLIGHTBAG/              ← Flight Bag pages
└── TOOLS/
    └── FLIGHTBAG.lua       ← Tools menu entry
WIDGETS/
└── SNTNL/
    └── main.lua            ← widget
SOUNDS/
└── en/
    └── SCRIPTS/
        └── SNTNL/          ← the announcements (.wav)
```

The sound files always live under `/SOUNDS/en/SCRIPTS/SNTNL/`, no matter which language your radio is set to. Restart the radio afterwards.

> **Updating from 2.x?** Your settings are kept. Flight Bag removes the old "Link Sentinel" entry from the Tools menu on its first start. If it is still there, delete `/SCRIPTS/TOOLS/SNTNL.lua` and `SNTNL.luac` by hand.

### 2. Choose your variant

**Widget** (color display)

1. Open the model's screen settings and add the widget **Sentinel** to a zone. Zones of **half the screen width** suit it best, above all the layout `2×2`. The shorter the zone (`2×3`, `2×4`), the more of the less important rows it leaves out.
2. *(Optional)* Adjust the look in the widget settings:
   - **Theme**: `Dark` or `Light`.
   - **Transparency**: how much of the radio theme shows through (light theme only): `0%` opaque, `100%` no overlay.
   - **Accent**: color of the headings: `Default` (green), `Theme` (the focus color of your EdgeTX theme) or `Custom` (the color under **AccentColor**).

**Function script** (any radio)

1. Open **Model Settings → Special Functions** and pick a free slot.
2. Set the switch to `On`, the action to `Lua Script`, the script to `sntnl`, repeat to `On`, and enable it.

> ⚠️ Use **one variant only**, put the widget on **one screen only**, and use neither on a model that flies with [Flight Wingman](https://github.com/Mariator-pro/edgetx-flight-wingman), which has Link Sentinel built in. Otherwise every announcement plays twice.

### 3. Test it on the ground

1. Power the model. The radio must show values for `1RSS` and `RQly`.
2. Weaken the link: walk away from the model, or cover its antenna. *Link quality low* plays after about 2 seconds and repeats every 5 seconds.

---

## ✨ Usage

1. **Power the model** and check the link: `LINK OK` means there is enough reserve. The flight page comes when you arm, or after `LINK OK` has shown for 15 s.
2. **Fly.** Turn back at *link quality low*, come back at once at *link quality critical*.
3. **Unplug the battery:** the post-flight page shows for 30 s how close the link got to its limit.

With the function script you only hear the warnings. If the telemetry is lost completely, both variants stay silent by default, because EdgeTX announces that itself.

Every page, value and announcement is explained in the [usage guide](docs/usage.md).

---

## ⚙️ Configuration

All settings are made in **Flight Bag**, the settings tool shared by Lipo Nanny, Link Sentinel, GPS Homer and Flight Wingman (**SYS → Tools → Apps → Flight Bag**, on EdgeTX 2.11 **SYS → Tools → Flight Bag**). On a new installation, press **Create** there first. Thresholds, sounds, vibration and the language of Flight Bag are set there; after **Save** they apply within a few seconds, no restart needed. The look of the widget is set in its widget settings. Every page and row is described in the [Flight Bag guide](https://github.com/Mariator-pro/edgetx-flight-wingman/blob/main/docs/flightbag.md).

Flight Bag needs a color display. On other radios the function script runs with the default settings: both warnings on, vibration and the optional announcements off.

---

## 🛠️ Troubleshooting

- **"Configuration error / Please check Tool Flight Bag":** a required sensor is missing or the settings file is damaged. Open Flight Bag and tap the Link Sentinel icon, its popup names the problem.
- **"Core missing / Reinstall Link Sentinel":** the folder `/SCRIPTS/SNTNL/` is not on the card. Copy the folders again.
- **Every announcement plays twice:** both variants are active, the widget is on two screens, or Flight Wingman runs on the same model. Keep one.
- **The warning never stops, although the link is good:** your RF mode has no known limit yet. Please [open an issue](../../issues).

All messages and their fixes: [Troubleshooting](docs/troubleshooting.md).

---

## 💾 Your data

The settings are kept in one file, `/SCRIPTS/SNTNL/config.lua` on the SD card, written by Flight Bag when you save. An update never replaces it. If you add the sensor `LSst` to the model, EdgeTX also writes the warning level into its SD logs. Nothing leaves the radio.

---

## 📖 More documentation

- [Usage guide](docs/usage.md): pages, warnings, announcements and the log sensor.
- [Compatibility](docs/compatibility.md): flight controllers with the settings they need.
- [Troubleshooting](docs/troubleshooting.md): every message and its fix.
- [Flight Bag guide](https://github.com/Mariator-pro/edgetx-flight-wingman/blob/main/docs/flightbag.md): every page and row of the settings tool.

---

## 💡 Credits

The idea for this script comes from the RC Video Reviews video ["Express LRS Link Telemetry • How-to Setup Your Radio Correctly"](https://www.youtube.com/watch?v=sl68I-MoJ9Q).

---

## 🤝 Contributing

Found a bug, have an idea for an improvement, or fly an RF mode that is not covered yet? Please [open an issue](../../issues) on GitHub. Pull requests are welcome too. Changes to Flight Bag belong in [edgetx-flight-wingman](https://github.com/Mariator-pro/edgetx-flight-wingman), this project ships a copy.

---

## ⚠️ Disclaimer

This project is provided **as is** and is meant as an additional aid only. It does **not** replace careful flying within visual range, your own judgement, or the safety mechanisms of your radio and receiver. Always be ready to react yourself. Use at your own risk.

---

## 📄 License

GPL-2.0-only, © Mariator-pro. See [LICENSE](LICENSE).
