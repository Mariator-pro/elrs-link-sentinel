# Usage

What Link Sentinel shows and says during a flight. Setting it up is described in the [README](../README.md#-install), the settings in the [Flight Bag guide](https://github.com/Mariator-pro/edgetx-flight-wingman/blob/main/docs/flightbag.md). The pages belong to the widget; the function script has the same warnings and announcements without a display.

## How it measures

Every ExpressLRS RF mode has a sensitivity limit, the weakest signal a receiver can still use. At 250 Hz on 2.4 GHz it is -108 dBm, at 50 Hz -115 dBm. Link Sentinel reads the current mode from the telemetry and measures the signal against that limit.

With two antennas the **stronger** one counts. One shaded antenna is no reason to turn back while the other still receives well.

## Pages

The widget changes its page on its own.

| Page | When |
|---|---|
| **Waiting** | No link to the model. |
| **Preflight** | The link is up, the model has not flown yet. |
| **Flight** | As soon as you arm, or after `LINK OK` has shown for 15 s without a break. It stays when you disarm between two take-offs. |
| **Post-flight** | After the flight page, for 30 s once the link is gone or until a model connects again. |

If the link is lost on the preflight page, the widget goes straight back to waiting. The warnings work on the preflight page too. The TX module and its firmware show on the waiting page and in the header of the other pages, as soon as the module has answered. A red dot in the top right corner pulses while telemetry arrives. A dropout shorter than 1.5 s changes nothing else on the page.

### Preflight

<p align="center">
  <img src="img/widget-preflight.png" width="340" alt="Preflight page with link quality, RF mode, signal of both antennas, TX power, LINK OK and countdown">
</p>

| Value | Meaning |
|---|---|
| Big percentage, `LQ` | Link quality: the share of packets that arrive. The red mark on the bar is the limit for *link quality critical*. |
| `MODE` | The RF mode. |
| `RSSI` | The signal of both antennas, the inactive one in grey. If there is no room for both, only the stronger one. |
| `TX` | TX power. `DYN`: dynamic power, the module can still go higher. `MAX`: it is at its maximum or the power is fixed. |

The last line is the verdict:

- `LINK OK`: the bar beside it counts down to the flight page.
- `LINK WARNING`, `LINK CRITICAL`: the same levels as the warnings. There is no countdown, but arming still opens the flight page.
- `MODE UNKNOWN`: Link Sentinel does not know the limit of this RF mode, see [Troubleshooting](troubleshooting.md#the-warning-never-stops). No countdown either.

The big percentage and its bar show link quality only: green from 70 %, yellow below that, red below the limit for *link quality critical*. So they can be yellow while the last line says `LINK OK`.

### Flight

<p align="center">
  <img src="img/widget-flight.png" width="340" alt="Flight page with RANGELIMIT, bar, RF mode, signal, antenna, link quality, TX power and flight mode">
</p>

| Value | Meaning |
|---|---|
| Big percentage, `RANGELIMIT` | How much of the signal reserve is used up: 0 % at -50 dBm or stronger, 100 % at the limit of the RF mode. |
| Bar | The same as a bar, with `OK`, `WARNING` or `CRITICAL`. The yellow mark is where *link quality low* begins. |
| Paler end of the bar | Only with dynamic power: the part that goes away once the module sends at full power. |
| `RSS`, `ANT` | Signal of the active antenna, and which one it is. |
| `LQ` | Link quality, with its own small bar. |
| `TX`, `FM` | TX power and the flight mode from the flight controller. |

`RANGELIMIT` is not a distance. The signal drops quickly close to the model and slowly far away, so the last 20 % reach much further than the first.

The big percentage and the bar are green, yellow or red together with the warning. The small values stay in the text color and turn yellow or red only when they pass a limit: `LQ` below 70 % and below the limit for *link quality critical*, `RSS` yellow while the signal is weak. A missing `TX` or `FM` shows `--`. Without the sensor `ANT` the widget assumes antenna 1. Small zones leave out the less important rows, the percentage always stays.

### Post-flight

<p align="center">
  <img src="img/widget-end.png" width="340" alt="Post-flight page with lowest link quality, highest RANGELIMIT, highest TX power and RF mode">
</p>

The lowest link quality, the highest RANGELIMIT, the highest TX power and the last RF mode of the flight. The first three are recorded only while the model is **armed**, so carrying it back does not spoil them. If the radio does not know whether the model is armed (see [Compatibility](compatibility.md#setup)), they are always recorded.

### When the link drops in flight

If the link is lost while the model is **armed**, the post-flight page appears. When the link is back within 30 s, the same flight goes on with its values. If the armed state is unknown, every loss of more than 1.5 s ends the flight and a new one starts with the link.

## Warnings

| Warning | When | File | Vibration |
|---|---|---|---|
| **Link quality low** | The signal is within 10 dB of the limit of the RF mode. | `stage1.wav` | one pulse |
| **Link quality critical** | The signal is that weak **and** link quality is below 42 %. | `stage2.wav` | two pulses |

- A warning starts after 2 s and ends after 2 s, so short dips stay silent.
- It repeats every 5 s. A change between the two plays without waiting for the 5 s.
- Lost packets with a strong signal, for example from interference nearby, do not warn. You see them in the color of `LQ`.
- Every warning lights up a dimmed display.

## More announcements

| Announcement | When | File |
|---|---|---|
| **Link connected** | The link is up for a new flight. | `linkconn.wav` |
| **Link lost** | A flight ends because the link is gone for 1.5 s, unless the model was disarmed. | `linklost.wav` |
| **Link recovered** | The link is back within 30 s after it was lost while armed. | `linkrec.wav` |
| **Sensors missing** | Telemetry arrives, but a required sensor is missing for 10 s. Repeats every 30 s. | `cfgerr.wav` |

The first three are **off** until you pick a sound for them. If the radio does not know whether the model is armed, *Link lost* also plays when you unplug the battery after landing. `telelost.wav` is a second recording for *Link lost*. The tone for missing sensors is always on, only **Sounds** `Off` silences it. None of the four vibrates.

## Sounds and vibration

- Change the thresholds on Flight Bag's **Warnings** page: 10 to 30 dB for *link quality low* (default 10), 30 to 70 % for *link quality critical* (default 42). Higher values warn earlier.
- Choose the sound per announcement on the **Alerts** page: `Default` (the supplied one), your own or `Off`. For your own, copy a `.wav` file to `/SOUNDS/en/SCRIPTS/SNTNL/`. If it goes missing, the two warnings play the supplied sound, the optional announcements stay silent.
- **Sounds** `Off` silences every announcement at once, vibration stays.
- **Vibration** is off by default and works without sound too. **Strength** sets how long the pulses are.
- **Sounds**, **Vibration** and **Strength** apply to all apps in Flight Bag.
- While Flight Bag or another tool is open, there are **no warnings**: EdgeTX pauses widgets and function scripts until you close it.

## Warnings in the SD log

Link Sentinel sets a telemetry sensor `LSst` that EdgeTX writes into its SD logs:

| Value | Meaning |
|---|---|
| `0` | OK |
| `1` | *Link quality low* |
| `2` | *Link quality critical* |
| `-1` | No level: no link, or a required sensor is missing |

EdgeTX adds the sensor only while it searches: with the model linked, run **Discover new** once on its telemetry page. EdgeTX writes logs only while the special function **SD Logs** is active.

## Good to know

- The limits come from ExpressLRS. Trees, buildings and interference can break a link earlier.
- The announcements are a backup. Keep the model in sight and come back when the controls feel wrong, whatever the percentage says.
